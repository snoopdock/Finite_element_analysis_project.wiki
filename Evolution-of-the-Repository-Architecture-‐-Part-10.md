# Part 10 — Why Semantics, Boundaries, and Contracts Became Important

## 1. Introduction

Semantics, boundaries, and contracts weren't added to the repository because they're fashionable terms in software architecture writing. They became necessary because the repository kept reaching situations where the code technically worked, but what the system actually *meant* had quietly become unclear.

Early development was mostly about capability — getting a pipeline to actually run:

```text
retrieve information
        ↓
analyze information
        ↓
compare knowledge
        ↓
store results
```

As the repository grew, a different set of questions started mattering more than "does this run":

```text
Who owns this information?

What does this object mean?

Which component is allowed to modify this state?

Where should this responsibility stop?
```

Those four questions are basically what this part is about, and they map onto three ideas: **semantics** (what an object or action actually means), **boundaries** (who's responsible for what), and **contracts** (explicit rules governing how components are allowed to talk to each other).

------------------------------------------------------------------------

## 2. The same word can hide different concepts

A recurring source of complexity was a single word being used to mean genuinely different things depending on where it showed up. "Priority" is the clearest example that comes up repeatedly across this series:

```mermaid
flowchart TD

A[Priority]

A --> B[Scientific Priority]
A --> C[Execution Priority]
A --> D[Retrieval Priority]

B --> E[Scientific reasoning]
C --> F[Process control]
D --> G[Acquisition system]
```

The word itself isn't the problem — there's nothing wrong with reusing a familiar term in different contexts. The actual problem shows up when one meaning starts quietly controlling a domain it doesn't belong to — for instance, if something set as an execution priority ends up being read somewhere as if it were a scientific priority.

**Further reading:** Evans, Eric. *Domain-Driven Design: Tackling Complexity in the Heart of Software.* Addison-Wesley, 2003 — this is essentially the "ubiquitous language" problem Evans describes: the same term meaning different things in different bounded contexts is expected, as long as each context is explicit about its own meaning.

------------------------------------------------------------------------

## 3. Why semantics needed attention on its own

A field name doesn't automatically tell you what it means. Take something as ordinary-looking as:

```yaml
confidence: 0.8
```

The immediate question this raises is: confidence in *what*? It could be confidence in a scientific claim, confidence in a piece of retrieved information, confidence that an execution step completed correctly, or confidence in some prediction the system made. Those are four different concepts that happen to share a name and a numeric type.

A short way to make the difference concrete in code — again, illustrative rather than pulled from the actual repository:

```python
# A field name alone doesn't disambiguate meaning:
record = {"confidence": 0.8}  # confidence in *what*, exactly?

# Making the meaning explicit instead of implicit:
class ScientificConfidence:
    def __init__(self, value, claim_id):
        self.value = value
        self.claim_id = claim_id  # confidence is meaningless without this


class RetrievalConfidence:
    def __init__(self, value, source_id):
        self.value = value
        self.source_id = source_id  # a different kind of confidence entirely


# These two objects should never be interchangeable, even though
# both just "hold a float between 0 and 1" on the surface.
```

This is the reasoning that pushed the repository toward objects representing meanings, not just storing values. A bare float doesn't carry enough information to be safely reused across the system — it needs to be attached to something that says what it's actually confidence *about*.

**Further reading:** Davis, Shrobe, Szolovits. "What Is a Knowledge Representation?" *AI Magazine*, 1993 — a good general treatment of why raw values without explicit structure tend to lose meaning as soon as they move between contexts.

------------------------------------------------------------------------

## 4. Why boundaries turned out to be necessary

The clearest example of this whole problem, covered in detail in earlier parts of this series, showed up during R8. The initial problem looked simple: a provider fails. A purely local fix would be to add a retry, add a fallback, or otherwise patch the retrieval code and move on.

But the deeper question that actually mattered was: what does this event *mean*? A retrieval failure can plausibly point toward two very different domains:

```mermaid
flowchart LR

A[Retrieval Failure]

A --> B[Operational Domain]
A --> C[Scientific Domain]

B --> D[Provider unavailable]
B --> E[Rate limit]

C --> F[Insufficient evidence]
C --> G[Conflicting claims]
```

These two domains genuinely do interact with each other — a retrieval failure can legitimately influence what gets researched next. But interacting is different from merging. If the two domains are allowed to become the same thing, a rate limit on an API can end up looking, to some downstream reader, indistinguishable from a real scientific disagreement.

------------------------------------------------------------------------

## 5. R8 and the case for explicit boundaries

R8's central finding, described in more depth in the earlier parts of this series, was that retrieval problems needed their own dedicated representation in the process, rather than being folded into whatever domain happened to be nearby:

```mermaid
flowchart TD

A[Retrieval Condition]

B[Research Planning Signal]

C[Research Planning Decision]

D[Acquisition Request]

E[Execution]

F[Evidence Record]


A --> B
B --> C
C --> D
D --> E
E --> F
```

Each stage in that chain carries a different responsibility, and none of them are allowed to reach past their own scope. A retrieval system is allowed to know that a provider is unavailable. It is not allowed to decide, on its own, that scientific confidence should change as a result — that decision belongs somewhere else entirely, several steps further down the chain, after actual evaluation has happened.

------------------------------------------------------------------------

## 6. Why contracts became necessary on top of boundaries

Having an object exist in code isn't enough on its own to keep a boundary intact — the object also needs a contract that spells out who's allowed to create it, what it actually represents, which fields are allowed on it, which fields are explicitly forbidden, and just as importantly, what it does *not* mean.

For example, `AcquisitionRequest` means "a request for acquisition work to happen." It specifically does not mean a scientific conclusion, an evidence evaluation, or a lifecycle command — even though, without a contract spelling that out, it would be easy for someone to eventually add a field to it that quietly implies one of those things.

------------------------------------------------------------------------

## 7. Contracts are what stop meaning from drifting over time

Software evolves, and without something written down to hold a concept in place, meanings tend to drift gradually rather than change all at once. A concrete example of how this can happen without anyone deciding it should:

Initially, `priority` might mean execution order — which task runs first. Later, without any single deliberate decision, it starts being read as scientific importance instead — which claim matters more. The code can keep running the entire time without a single test failing, while the architecture quietly becomes ambiguous underneath it. Contracts are what catch this kind of drift, because they give you something explicit to check a new usage against, instead of relying on everyone remembering what a field was originally supposed to mean.

**Further reading:** Meyer, Bertrand. *Object-Oriented Software Construction.* Prentice Hall — the original source for "Design by Contract," the general idea that objects and methods should have explicit, checkable obligations rather than implicit, assumed ones.

------------------------------------------------------------------------

## 8. Writing code is not automatically the same as deciding architecture

R8.7.4, covered in an earlier part of this series, introduced an important process change. The safer sequence that came out of it was:

```mermaid
flowchart TD

A[Problem]

B[Context]

C[Meaning]

D[Ownership]

E[Boundary]

F[Contract]

G[Implementation]

H[Audit]


A --> B
B --> C
C --> D
D --> E
E --> F
F --> G
G --> H
```

Later, an additional checkpoint got added between the contract and the actual implementation:

```mermaid
flowchart LR

A[Contract]

B[Implementation Boundary Decision]

C[Implementation]

D[Audit]


A --> B
B --> C
C --> D
```

The point of this extra step is to stop small, reasonable-looking implementation decisions from quietly becoming de facto architecture just because nobody explicitly signed off on them. It's easy for a convenient shortcut taken while writing code to end up setting a precedent that shapes the architecture, without anyone having actually decided that on purpose.

------------------------------------------------------------------------

## 9. Lossy translation and keeping meaning intact

R8 also made it clear that transferring *all* available information across a boundary isn't automatically the correct move — sometimes it actively works against you.

A newer, richer object might carry a query scope, provider preferences, constraints, priority, and provenance information. An older part of the system it needs to talk to might only be able to accept something as plain as:

```python
List[str]
```

The way to bridge that gap correctly is an explicit translation layer, rather than trying to cram the richer object's full structure into the older interface:

```mermaid
flowchart LR

A[Acquisition Request]

B[Semantic Projection]

C[Legacy Representation]

D[Retrieval]


A --> B
B --> C
C --> D
```

The rule this leads to: the representation on the other side of the boundary is allowed to be incomplete. What it's not allowed to do is falsely represent something as preserved when it wasn't. If a piece of information genuinely can't survive the translation, that gap needs to stay visible rather than getting silently dropped.

------------------------------------------------------------------------

## 10. What audit failures actually taught

R8 also made it clear that an audit failing can mean several different things, and treating all failures the same way tends to produce the wrong fix. The possible causes are: the architecture itself is wrong, the implementation is wrong, or the audit simply doesn't understand the architecture correctly.

A more useful audit design checks the underlying semantic representation of a rule, rather than matching against one specific phrasing of it:

```mermaid
flowchart TD

A[Architecture Rule]

B[Semantic Representation]

C[Audit Check]


A --> B
B --> C
```

rather than the more fragile version:

```
Architecture rule
        ↓
exact sentence matching
```

An audit built around exact wording will break the moment someone rephrases a correct rule in a slightly different way. An audit built around the underlying semantic representation won't.

------------------------------------------------------------------------

## 11. The general method this all adds up to

Across R8 and the work that followed it, the repository settled into a fairly consistent workflow:

```text
Understand the problem.

Identify the meaning.

Find ownership.

Define boundaries.

Write contracts.

Implement.

Audit.
```

This is worth using deliberately when multiple systems interact with each other, when terminology overlaps between them, when provenance genuinely matters, or when future restructuring is a realistic expectation rather than a remote possibility. It's overkill for a lot of smaller, self-contained changes — the point isn't to apply this to everything, just to the situations where meaning is genuinely at risk of getting tangled.

------------------------------------------------------------------------

## 12. Why this keeps mattering going forward

These three ideas — semantics, boundaries, and contracts — are going to keep coming up as the repository extends into new areas: scientific reasoning, ontology, epistemology, provenance, architecture memory, and the automatic timeline generation work covered in the previous part of this series.

The core questions stay the same no matter what area is being worked on: what does this actually represent, who owns it, where is it allowed to move, and where does it have to stop?

------------------------------------------------------------------------

## References and further reading

- Evans, Eric. *Domain-Driven Design: Tackling Complexity in the Heart of Software.* Addison-Wesley, 2003.
- Martin, Robert C. *Clean Architecture: A Craftsman's Guide to Software Structure and Design.* Prentice Hall, 2017.
- Nygard, Michael. "Documenting Architecture Decisions." https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions
- Meyer, Bertrand. *Object-Oriented Software Construction.* Prentice Hall — source for Design by Contract.
- W3C. *PROV-DM: The PROV Data Model.* https://www.w3.org/TR/prov-dm/
- Meadows, Donella H. *Thinking in Systems: A Primer.* Chelsea Green Publishing, 2008.

------------------------------------------------------------------------

## Summary

Semantics, boundaries, and contracts became important because the repository reached a point where simply adding more features stopped being enough on its own. A system can be technically working — tests passing, code running — while becoming conceptually incorrect underneath, in ways that don't show up until something downstream misreads what a piece of data was actually supposed to mean.

Semantics is what protects meaning. Boundaries are what protect responsibility. Contracts are what protect the communication happening between components. All three exist for the same underlying reason: to stop a working system from quietly becoming a confusing one.
