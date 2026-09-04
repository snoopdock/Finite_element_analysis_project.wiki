## 1. Introduction

When people hear "semantics" in a software context, they often think of it as a soft, documentation-adjacent concern — something you write up after the real work is done, mostly for the benefit of new developers. In this repository, semantics ended up meaning something more specific and more load-bearing than that. It's the mechanism that keeps the *meaning* of every artifact intact as that artifact moves through the system — claims, evidence, planning decisions, process events, contracts, and the software components that implement all of the above.

The repository reached a point where technical correctness on its own stopped being a reliable signal that things were okay. A component could pass every test, execute without a single error, and still be quietly representing the wrong concept — doing the right thing for the wrong reason, or answering a question nobody actually asked. This is a distinct and more insidious kind of failure than a crash or a wrong output, because nothing about it shows up in a stack trace. It has a name worth using precisely: **semantic drift**. The term isn't unique to this repository — it shows up in data engineering and knowledge representation research to describe exactly this pattern, where changes in the meaning of data occur while the structure of that data stays the same, which makes the problem easy for automated checks to miss because nothing about the schema or the code actually looks wrong.

Because of this, the repository needs an explicit semantic layer — not a wiki page describing intentions, but something closer to a set of standing questions every important object has to be able to answer:

1. What does this object actually represent?
2. Which domain owns this meaning — who's allowed to define or change it?
3. What relationships to other objects are valid, and which ones are nonsensical even if they'd type-check?
4. What transformations of this object preserve its meaning, and which ones quietly change it?
5. What information gets lost when this object is translated into a different representation, and is that loss visible or hidden?

The internal lessons from R8, covered across earlier parts of this wiki series, are the clearest illustration the repository has produced of why this matters. R8 didn't start as a modeling exercise — it started as an ordinary provider-failure bug. It only became a modeling exercise once it became clear that fixing the bug required first deciding what a "retrieval failure" actually *meant*, and to whom. The repository moved, over the course of that work, from simply implementing capabilities toward explicitly modeling concepts, boundaries, ownership, and contracts, and this document is an attempt to explain why that shift was necessary in more general terms, and to connect it to research outside the repository that's been working on closely related problems.

**Further reading:** for the specific internal history this section draws on, see Part 6, "Lessons Learned From R8," and Part 10, "Why Semantics, Boundaries, and Contracts Became Important," earlier in this series.

------------------------------------------------------------------------

## 2. Semantics Versus Syntax

Most day-to-day software validation is built around a fairly narrow definition of "working":

```mermaid
flowchart TD
A[Code]
B[Compilation]
C[Execution]
D[Runtime Tests]

A --> B
B --> C
C --> D
```

This pipeline answers one question well: does the code do what it was written to do, mechanically? It does not, and structurally cannot, answer a different and arguably more important question: does the code represent the *right concept*? A retrieval component can return data successfully, pass every unit test written against it, and still cause the wider system to misread a provider failure as scientific uncertainty — not because any function raised an exception, but because a downstream reader interpreted a perfectly valid return value the wrong way. Nothing in the pipeline above is built to catch that, because nothing in that pipeline is asking about meaning at all.

To catch this class of problem, the repository needs a different pipeline, one where implementation is treated as an expression of an already-established meaning rather than the source of meaning:

```mermaid
flowchart TD

A[Concept]
B[Semantic Model]
C[Contract]
D[Implementation]
E[Audit]

A --> B
B --> C
C --> D
D --> E
E --> B
```

The loop back from audit to semantic model at the end is deliberate, not decorative. An audit that finds a mismatch shouldn't just fail a build — it should, at minimum, raise the question of whether the semantic model itself needs revisiting, the same way a failing test can sometimes mean the test was wrong rather than the code. This distinction — and the discipline of asking which one it actually is before reacting — is covered in more depth in Part 6 of this series.

------------------------------------------------------------------------

## 3. Evidence From Program Semantics Research

This isn't just an internal intuition specific to this repository — it connects to an active area of software engineering research on how to represent programs in ways that actually capture what they *do*, not just what they *say*.

Siow et al. ran a fairly large empirical study specifically to compare different ways of representing source code for machine understanding, and grouped the field into four broad families of approach: feature-based representations, sequence-based representations, tree-based representations, and graph-based representations. Their study evaluated these four categories of code representation technique across three different code-intelligence tasks — code classification, vulnerability detection, and clone detection — using publicly released benchmarks. The headline finding is worth sitting with: graph-based representations outperformed the other techniques across all three tasks, and the textual information carried by individual nodes in a graph turned out to matter more for learning genuine program semantics than the structural type information of those nodes. The paper also found that different downstream tasks tend to need task-specific aspects of semantics, but combining several dimensions of program semantics — such as control dependency and data dependency together — still tends to produce strong results overall.

The relevance to this repository isn't about code representation for machine learning specifically — it's the underlying pattern. Their result is a fairly direct, empirically grounded version of a claim this repository has been making from a completely different angle: representing something by its surface tokens (a variable name, a filename, a field label) captures far less of its actual meaning than representing it by its relationships — what it connects to, what depends on it, what it's used for. A software artifact in this repository shouldn't be represented as just:

```
filename
+
code
```

It should be represented as something closer to:

```
artifact
+
purpose
+
relationships
+
constraints
+
history
+
evidence
```

That's a heavier representation to maintain, and it's worth being honest that it costs more upfront than just tracking a file path. The research above is one reason to believe that cost is worth paying: representations that only capture surface form tend to systematically underperform representations that capture structure and relationships, on tasks where getting the *meaning* right is actually the point.

**Further reading:** Siow, J. K., Liu, S., Xie, X., Meng, G., & Liu, Y. "Learning Program Semantics with Code Representations: An Empirical Study." Presented at the IEEE International Conference on Software Analysis, Evolution and Reengineering (SANER), 2022. https://arxiv.org/abs/2203.11790

------------------------------------------------------------------------

## 4. Semantic Errors and Why Meaning Must Be Explicit

A recent and fairly striking piece of evidence for why semantic correctness deserves to be treated as its own category, separate from "does it run," comes from research on LLM-generated code. Wang et al.'s SemGuard project set out to measure how often AI-generated code that compiles and runs is still *wrong* in a way that has nothing to do with syntax. Their empirical analysis of representative code-generating models found that semantic errors — programs that compile but behave incorrectly — make up the majority of the faults observed, with more than 60% of faults falling into this category for models like DeepSeek-Coder-6.7B and QwenCoder-7B. That's a striking number: for these models, most bugs are not the kind a compiler or a linter would ever catch, because there's nothing syntactically wrong with the code — it's just doing the wrong thing.

Their paper also makes a point that lines up closely with what R8 discovered independently, from a completely different direction: catching this class of error late is expensive. Traditional post-hoc repair pipelines only detect these semantic faults after execution, which adds latency, depends on test suites that are often incomplete, and frequently mis-locates where the actual defect is. Their proposed fix — a semantic evaluator embedded directly in the model's decoding process, providing real-time, line-level semantic supervision that flags a deviation as soon as it appears and rolls back to the exact faulty line rather than waiting for the whole program to run — is built around training data called SemDiff, which is itself worth mentioning: it's constructed by comparing near-identical pairs of correct and incorrect implementations to pinpoint the exact line where their meaning diverges, rather than just labeling entire programs as right or wrong.

The parallel to this repository's own auditing story, told in Part 6, is close enough to be worth stating directly. A brittle audit that checks for exact wording in a contract is doing the software-architecture equivalent of a compiler check — it verifies structure, not meaning. What SemGuard's SemDiff approach is really arguing for, in the code-generation context, is auditing that's anchored to *where meaning changes*, not to superficial form. Translated into architecture-review terms, a future audit in this repository shouldn't just ask:

    Does this module work?

It should ask something closer to:

    Does this module still represent the concept it was built to represent?

That second question is much harder to automate fully, but it's the question that actually protects the architecture, and SemGuard is useful evidence that this problem — surface correctness masking deeper semantic error — isn't unique to hand-written code or to this repository specifically. It shows up wherever something is being generated or modified faster than a human can review every line for meaning, which increasingly includes AI-assisted development on this very repository.

**Further reading:** Wang, Q., Sun, Z., Wang, R., Huang, T., Jin, Z., Li, G., & Lyu, C. "SemGuard: Real-Time Semantic Evaluator for Correcting LLM-Generated Code." Accepted at the 40th IEEE/ACM International Conference on Automated Software Engineering (ASE), 2025. https://arxiv.org/abs/2509.24507

------------------------------------------------------------------------

## 5. Semantic Drift in Repository Architecture

Semantic drift, introduced briefly in the introduction, deserves a closer look because it's genuinely one of the harder failure modes to catch in a growing system — precisely because nothing about it looks like a failure while it's happening.

The clean, textbook description, drawn from research on data fidelity in software systems, distinguishes three separate kinds of drift that a running system can experience over time. Infrastructure drift happens when the environment underneath the software changes in ways that invalidate its configuration. Structural drift happens when a data schema itself changes shape, which can break anything relying on the old shape. And semantic drift is specifically when the meaning of data changes while its structure stays exactly the same — the field is still called `priority`, it's still a number between 0 and 1, nothing about the schema would flag anything, but what that number actually represents has quietly shifted underneath everyone using it. The same research notes that this tends to happen in exactly the setting this repository is trying to guard against: complicated applications where multiple independent developers introduce changes without full awareness of how those changes ripple into other parts of the system.

A concrete example from this repository's own history, covered in Part 10: the field `priority` initially meant execution order — which task in a queue runs first. Later, without any single deliberate decision to change its meaning, it started being read in some places as scientific importance instead — which claim matters more, scientifically. Every individual step in that drift was locally reasonable. Nobody sat down and decided "let's redefine priority." It just accumulated, one small addition at a time, the same way the data-engineering literature describes it happening: a field gets stretched slightly at each use site until its meaning no longer matches its name.

Contracts are the repository's primary defense against this. A contract for a given object should state its purpose, its owner, its allowed fields, and — just as importantly — the meanings it's explicitly forbidden from taking on. That last part is easy to skip when writing a contract, because it feels like documenting a negative, but it's often the most useful part: writing down what a field does *not* mean is what actually stops the slow reinterpretation this section is describing.

A small illustration of what "forbidding a meaning" can look like concretely, rather than just in prose:

```python
from dataclasses import dataclass
from enum import Enum, auto


class PriorityDomain(Enum):
    EXECUTION_ORDER = auto()
    SCIENTIFIC_IMPORTANCE = auto()
    RETRIEVAL_RELEVANCE = auto()


@dataclass(frozen=True)
class Priority:
    """A priority value that carries its own domain, so it can never
    be silently reinterpreted as meaning something it wasn't created
    to mean."""
    value: float
    domain: PriorityDomain

    def __post_init__(self):
        if not (0.0 <= self.value <= 1.0):
            raise ValueError("priority must be between 0 and 1")


def assert_same_domain(a: Priority, b: Priority):
    # This is the actual guard against semantic drift: comparing two
    # priorities is only meaningful if they were created for the same
    # reason. A plain float would let this comparison happen silently,
    # and correctly, even when it's conceptually meaningless.
    if a.domain is not b.domain:
        raise TypeError(
            f"cannot compare {a.domain} priority with {b.domain} priority"
        )
```

This is a small, toy example, not repository code, but it demonstrates the underlying pattern: the type system itself becomes one of the enforcement mechanisms for a contract, rather than relying entirely on developers remembering a rule that lives only in documentation.

**Further reading:**
- "Concept drift." *Wikipedia*, section on software engineering and data fidelity. https://en.wikipedia.org/wiki/Concept_drift
- Kenter, T., de Boer, V., & van den Bosch, A. "On the Semantics of Concept Drift: Towards Formal Definitions of Semantic Change." Proceedings of Drift-a-LOD, 2016. https://event.cwi.nl/drift-a-lod/2016/papers/Drift-a-LOD2016_paper_4.pdf
- Part 10, "Why Semantics, Boundaries, and Contracts Became Important," earlier in this series.

------------------------------------------------------------------------

## 6. Boundaries Preserve Meaning

Semantic drift, described above, is what happens when there's no boundary stopping a meaning from stretching. Boundaries are the architectural tool that prevents it — and the R8 work, covered across several earlier parts of this series, gave the clearest internal demonstration of why they matter.

The core discovery of R8 was that information that looks superficially similar can belong to entirely different domains depending on what caused it. Take a retrieval failure as the running example:

```mermaid
flowchart LR

A[Retrieval Failure]

A --> B[Operational Meaning]
A --> C[Scientific Meaning]

B --> D[Provider unavailable]
B --> E[Rate limitation]

C --> F[Insufficient evidence]
C --> G[Conflicting evidence]
```

A failure event, on its own, belongs entirely to the process domain on the left side of that diagram. It does not, and should not, automatically modify anything in the scientific domain on the right — not because the two domains are unrelated (they're not; a pattern of repeated failures is genuinely worth planning around), but because the failure event by itself doesn't carry the information needed to justify a scientific conclusion. Making that leap requires an actual evaluation step in between, which is exactly what R8's `ResearchPlanningSignal` and `ResearchPlanningDecision` objects exist to provide, as covered in Part 5.

For a scientific reasoning system specifically, this separation isn't a nice-to-have. If a system that's supposed to be reasoning about scientific claims lets its own operational hiccups quietly influence its scientific conclusions, the entire chain of reasoning downstream becomes untrustworthy in a way that's very hard to detect after the fact — the confidence numbers still look plausible, the citations still look real, but the process that produced them was contaminated by something that had nothing to do with the science.

------------------------------------------------------------------------

## 7. Semantic Contracts

Most software interfaces describe a fairly narrow thing:

```
input
output
function
```

That's enough to let two pieces of code call each other correctly. It's not enough to stop them from being *misused* correctly — calling a function with valid inputs, getting a valid output, and still ending up with the wrong architectural outcome, because the caller assumed the output meant something it didn't.

A semantic contract is broader on purpose. It describes:

```
meaning
ownership
responsibility
limitations
forbidden interpretation
```

A concrete example from R8, covered in earlier parts of this series:

```
Object:
AcquisitionRequest

Meaning:
A request to obtain information.

Owner:
Acquisition subsystem.

Does NOT mean:
- scientific conclusion
- evidence evaluation
- truth judgment
```

That "does not mean" section is doing real work, not just covering the obvious. Without it, it would be entirely plausible for a future contributor — human or AI — to look at `AcquisitionRequest`, see that it carries a query and some context, and reasonably assume it would be a fine place to also attach a confidence estimate, since confidence estimates are useful and this object is already carrying related information. The contract's explicit prohibition is what stops that reasonable-sounding addition from happening, by making the boundary a stated rule instead of an implicit expectation that only lives in the heads of whoever designed the object originally.

This idea — an interface described in terms of obligations and guarantees, not just types — has a name in the broader software engineering literature: Design by Contract, developed by Bertrand Meyer as part of the Eiffel programming language. Meyer's original framing is centered on preconditions, postconditions, and invariants for individual methods; what this repository does is extend that same instinct — make obligations explicit and checkable rather than implicit — up to the level of whole architectural concepts, not just function calls.

**Further reading:** Meyer, Bertrand. *Object-Oriented Software Construction.* 2nd ed. Prentice Hall, 1997. The original and still-standard reference for Design by Contract as a discipline.

------------------------------------------------------------------------

## 8. Semantic Translation Between Systems

Repositories that grow over any meaningful length of time end up containing systems built at different stages, with different assumptions baked in. A dangerous shortcut, and an easy one to reach for, is:

> "Both systems handle similar-looking data, so they should just share the same object."

The better question to actually ask is:

> "Do they share the same *meaning*, or do they just happen to look similar on the surface?"

R8 ran into exactly this while trying to connect its new planning layer to a much older retrieval interface. The older interface could only accept a plain list of query strings, while the newer, richer object carried far more structure — provenance, constraints, the reasoning that produced the query in the first place. Rather than either stripping the new object down permanently or bolting extra fields onto the old interface, R8 introduced an explicit translation boundary:

```mermaid
flowchart LR

A[Semantic Request]

B[Meaning Preserving Projection]

C[Legacy Interface]

D[Execution]

A --> B
B --> C
C --> D
```

The rule that came out of this, stated plainly: losing some representation on the way through a boundary is fine. Falsely representing something as if it survived the boundary intact is not. A translation that quietly drops a constraint and says nothing about it is far more dangerous than one that visibly can't support the constraint at all — the second one at least fails loudly, in a place where someone can notice and fix it.

------------------------------------------------------------------------

## 9. Semantic Context for AI-Assisted Development

This section matters more today than it would have a couple of years ago, because more of this repository's own maintenance is likely to involve AI agents working directly on the code — writing patches, extending contracts, and reviewing changes alongside human developers.

An AI agent working on a large, unfamiliar repository needs considerably more than the raw source code to make good decisions. It needs the architecture decisions that led to the current shape of things, the contracts that govern what each object is and isn't allowed to mean, the ownership rules that say which component is allowed to touch which state, and the historical reasoning behind why a particular boundary exists in the first place rather than some simpler alternative. Without that context, an agent is in exactly the position a new human contributor would be in on day one — capable of writing code that compiles and passes tests, while having no way to know that a particular field is off-limits for a particular kind of value, because that rule exists only as an unwritten convention.

The repository's proposed future architecture memory system, described in Part 9 of this series, is meant to directly address this by connecting the following into one traceable chain:

```mermaid
flowchart TD

A[Problem]

B[Decision]

C[Implementation]

D[Audit]

E[Lesson]


A --> B
B --> C
C --> D
D --> E
E --> B
```

If that chain is actually maintained, it turns the repository from a collection of code files into something closer to a reasoning-preserving system — one where an AI agent (or a new human contributor, for that matter) can look up not just what a component does, but why it's shaped the way it is, and what happened the last time someone tried to change it in a way that violated its intended meaning.

------------------------------------------------------------------------

## 10. Semantic Layer Proposed Architecture

Bringing the pieces from the sections above together, a semantic layer for the repository can be sketched as a loop rather than a one-way pipeline:

```mermaid
flowchart TD

A[Scientific Concepts]

B[Ontology]

C[Semantic Contracts]

D[Architecture Decisions]

E[Implementation]

F[Evidence and Provenance]

G[Semantic Audits]


A --> B
B --> C
C --> D
D --> E
E --> F
F --> G
G --> B
```

The loop back from audits to the ontology at the end is the same idea introduced in section 2 — a semantic audit isn't just a pass/fail gate sitting at the end of the pipeline. When it finds a mismatch, that finding is itself information that should feed back into how concepts are defined, not just a red flag on a single commit. Over time, that feedback loop is what keeps the ontology honest — grounded in what the system actually does, rather than drifting into an idealized description that stopped matching reality several changes ago.

------------------------------------------------------------------------

## 11. Practical Repository Implementation

None of the above is useful if it stays entirely conceptual. A concrete, if provisional, directory structure for actually housing this material inside the repository:

```
repository/

semantic/
    ontology/
    concepts/
    relationships/
    constraints/

architecture/
    decisions/
    contracts/
    boundaries/

knowledge/
    wiki/
    references/

implementation/

validation/
    semantic_audits/
```

The main point of laying it out this way is separation, mirroring the separation this whole document has been arguing for: semantic definitions live apart from architecture decisions, which live apart from the actual implementation, which is validated by a distinct semantic-audit layer rather than folding everything into a single sprawling `docs/` folder where meaning, decisions, and implementation notes all blur together over time.

------------------------------------------------------------------------

## 12. Relation to Query Semantics

The gap this document has mostly been discussing — between what an object's fields say and what they actually mean — has a close cousin in the gap between what a person *asks for* and what a system actually *searches for*. This shows up directly in code search research, and it's directly relevant to this repository's own acquisition pipeline.

Wang et al.'s QueCos project studied this gap specifically. Code search systems are typically trained on pairs of code and their written descriptions, under the assumption that the semantic gap between a formal description and an informal user query is small — but the paper found that models trained this way often perform noticeably worse on real user queries than on the descriptions they were trained against, revealing that the actual semantic distance between a casual query and a formal description is larger than assumed. Their fix, rather than trying to collect more matched query-description pairs (which are expensive and limited), was to train a model to generate a semantically enriched version of the user's query, using reinforcement learning where the reward signal comes directly from how well the enriched query performs in the actual search task.

This principle applies directly to this repository's acquisition pipeline, and in fact motivated part of the reasoning behind R8's `AcquisitionRequest` boundary, described in Part 4 and Part 5. A researcher's actual intent — "find evidence about X" — should not collapse directly into a bare search call:

```
search("X")
```

because a huge amount of context gets thrown away in that collapse: why X is being searched for, what's already been ruled out, what kind of evidence would actually be useful versus merely related. The fix mirrors QueCos's approach conceptually, even though the underlying mechanism in this repository is architectural rather than learned: a semantic intermediate representation sits between intent and execution, so that context isn't lost on the way down:

```
Research Intent
        |
        v
Semantic Query Model
        |
        v
Acquisition Request
        |
        v
Retrieval
```

**Further reading:** Wang, C., Nong, Z., Gao, C., Li, Z., Zeng, J., Xing, Z., & Liu, Y. "Enriching Query Semantics for Code Search with Reinforcement Learning." *Neurocomputing*, 2021. https://arxiv.org/abs/2105.09630

------------------------------------------------------------------------

## 13. Validation Philosophy

Given everything above, semantic validation shouldn't be positioned as a replacement for ordinary testing — it needs to run alongside it, answering a different question:

```mermaid
flowchart TD

A[Artifact]

B[Unit Tests]

C[Integration Tests]

D[Semantic Audit]


A --> B
A --> C
A --> D
```

Unit and integration tests answer "does it execute correctly?" — does the function return the right value for a given input, does the pipeline run end to end without crashing. A semantic audit answers a different question entirely: "does it mean what it's supposed to mean?" A component can pass every test in the first two categories and still fail the third, which is exactly the pattern both the SemGuard research (section 4) and this repository's own R8 audit story (Part 6) independently ran into. The two kinds of validation aren't in tension with each other — they're catching genuinely different classes of bug, and a mature validation strategy needs both running, not one standing in for the other.

------------------------------------------------------------------------

## 14. Conclusion

For this repository, semantics isn't documentation, and it isn't a formality layered on top of the "real" engineering work. It functions as an actual architectural control mechanism — something that actively shapes what gets built and how, in the same way a type system or a test suite does, just aimed at a different class of error.

What it protects, concretely: the meaning of scientific claims and the reasoning behind them; the provenance of information, so it's always possible to trace where something came from; the boundaries between domains that were established specifically to stop one kind of information from silently overriding another; the history behind architectural decisions, so future contributors don't have to rediscover the reasons for a boundary the hard way; the context an AI agent needs to work safely on the codebase; and, underneath all of that, the general maintainability of a system that's meant to keep growing for a long time.

The repository should keep moving toward a state where every important artifact carries, in some explicit and checkable form:

```
Meaning
Owner
Relationships
Constraints
Evidence
History
Validation
```

None of these are new ideas individually — ownership, meaning, and validation all show up throughout mainstream software engineering practice. What's specific to this repository is treating all seven of them as a single, connected requirement for anything that matters architecturally, rather than picking whichever one is convenient for a given piece of code. That connectedness — not any single piece of it — is what actually protects the repository from the kind of failure this whole document has been describing: a system that works perfectly well by every test it has, while quietly meaning something different from what everyone involved believes it means.

------------------------------------------------------------------------

## References and further reading

**External research referenced in this document:**

- Wang, Q., Sun, Z., Wang, R., Huang, T., Jin, Z., Li, G., & Lyu, C. "SemGuard: Real-Time Semantic Evaluator for Correcting LLM-Generated Code." Accepted at the 40th IEEE/ACM International Conference on Automated Software Engineering (ASE), 2025. https://arxiv.org/abs/2509.24507
- Siow, J. K., Liu, S., Xie, X., Meng, G., & Liu, Y. "Learning Program Semantics with Code Representations: An Empirical Study." IEEE International Conference on Software Analysis, Evolution and Reengineering (SANER), 2022. https://arxiv.org/abs/2203.11790
- Wang, C., Nong, Z., Gao, C., Li, Z., Zeng, J., Xing, Z., & Liu, Y. "Enriching Query Semantics for Code Search with Reinforcement Learning." 2021. https://arxiv.org/abs/2105.09630
- "Concept drift." *Wikipedia*, section on software engineering and semantic/structural/infrastructure drift. https://en.wikipedia.org/wiki/Concept_drift
- Kenter, T., de Boer, V., & van den Bosch, A. "On the Semantics of Concept Drift: Towards Formal Definitions of Semantic Change." Proceedings of Drift-a-LOD, 2016. https://event.cwi.nl/drift-a-lod/2016/papers/Drift-a-LOD2016_paper_4.pdf
- Meyer, Bertrand. *Object-Oriented Software Construction.* 2nd ed. Prentice Hall, 1997.
- Evans, Eric. *Domain-Driven Design: Tackling Complexity in the Heart of Software.* Addison-Wesley, 2003. https://www.domainlanguage.com/ddd/
- Martin, Robert C. *Clean Architecture: A Craftsman's Guide to Software Structure and Design.* Prentice Hall, 2017.
- Nygard, Michael. "Documenting Architecture Decisions." https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions
- Moreau, L., & Missier, P. *PROV-DM: The PROV Data Model.* W3C Recommendation, 2013. https://www.w3.org/TR/prov-dm/
- Davis, R., Shrobe, H., & Szolovits, P. "What Is a Knowledge Representation?" *AI Magazine*, 1993. https://doi.org/10.1609/aimag.v14i1.1029
- Meadows, Donella H. *Thinking in Systems: A Primer.* Chelsea Green Publishing, 2008.

**Internal series references:**

- Part 4, "The Semantic Scholar Problem and the Origin of R8."
- Part 5, "R8 Architectural Evolution in Detail."
- Part 6, "Lessons Learned From R8."
- Part 9, "Automatic Architecture Timeline and Decision Map System."
- Part 10, "Why Semantics, Boundaries, and Contracts Became Important."

Note on sourcing: this document draws on published, citable research for every external claim above. A few papers mentioned in earlier drafts of this material — specifically a paper on prompt paraphrasing for validating LLM-generated code and an exploratory study of LLM-generated code and comments in repositories — could not be independently verified with a working, citable source at the time of writing, so they've been left out of this version rather than included on faith. If you have working links or full citations for either, they're worth adding back in.
