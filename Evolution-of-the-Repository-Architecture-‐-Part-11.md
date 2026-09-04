# Part 11 — When the Repository Became Semantic but the Audits Stayed Syntactic

## 1. Introduction

R8 started out as a fairly contained architectural problem. The chain it was meant to fix looked like this:

```text
Research planning
        ↓
Acquisition
        ↓
Retrieval
        ↓
Evidence
```

But partway through solving that, a second, quieter problem surfaced — one that turned out to matter just as much as the original architecture work. It can be stated plainly:

> The repository was becoming more semantic, while the tools used to validate it were still mostly checking syntax.

That mismatch is the real subject of this part. R8 had already taught the repository to think in terms of meaning, ownership, and boundaries, as covered across the earlier parts of this series. What hadn't caught up yet was the machinery used to *check* that those boundaries were actually being respected. An audit script that searches for a specific string in a file is, underneath the surface, still asking the same kind of question a compiler asks — "is this text arranged the way I expect?" — even when the rule it's trying to enforce is a genuinely semantic one, like "planning must never gain execution authority."

This part is organized around five threads that came out of working through that mismatch: what R8 taught about diagnosing failures, the different failure modes an audit itself can have, why "audit the audit" risks becoming an infinite loop, how to move from word-search audits toward audits based on structured invariants, and a rough roadmap for what comes after R8.

**Further reading:** Part 6, "Lessons Learned From R8: Moving From Patching Toward Context-First Problem Solving," and Part 10, "Why Semantics, Boundaries, and Contracts Became Important," earlier in this series — both feed directly into the material here.

------------------------------------------------------------------------

## 2. What R8 taught about diagnosing a failure

**Lesson — a failure does not, by itself, tell you which artifact is actually broken.**

The early, instinctive reaction to a failing audit looked like this:

```text
Audit fails
     ↓
Change code
     ↓
Run audit again
```

This loop feels productive because it produces motion — something changes, something gets re-run — but it's genuinely dangerous, because the thing that's actually broken could be sitting in any of several different places:

```text
Architecture
Implementation
Test
Audit
Repository state
```

Patching the implementation on reflex, without first figuring out which of these five is actually at fault, risks "fixing" perfectly correct code just to satisfy an audit that was checking the wrong thing in the first place — which is exactly the audit failure covered in Part 6's discussion of R8.7.2. The improved process that came out of R8 inserts a diagnosis step before any change gets made:

```text
Audit failure
      ↓
Do not immediately patch implementation
      ↓
Inspect invariant source
      ↓
Determine ownership of failure
      ↓
Modify only the incorrect artifact
```

This is, candidly, probably the single most reusable lesson to come out of the entire R8 effort — more reusable than any specific class or contract it produced, because it applies to essentially every failure the repository will ever encounter, not just the ones related to acquisition or planning.

------------------------------------------------------------------------

## 3. A five-way classification for audit and test failures

The two-way split used early in R8 — "semantic defect" versus "recognition defect" — turned out to be too coarse once this was examined closely. A finer model, with five categories instead of two, does a much better job of routing a failure to the right fix:

```mermaid
flowchart TD

A[Audit / Test Failure]

B{What actually failed?}

C[Architecture]
D[Implementation]
E[Test logic]
F[Audit logic]
G[Repository state]

A --> B
B --> C
B --> D
B --> E
B --> F
B --> G
```

### A. Architecture failure

This means the underlying concept itself is wrong, not just its expression in code. As an example: if a `ResearchPlanningDecision` is designed such that a provider preference automatically becomes an execution constraint, the boundary between planning and execution — the exact boundary R8 exists to protect, described in Part 4 and Part 5 — has been drawn in the wrong place. The fix here isn't a code patch; it's revisiting the decision or the contract itself.

### B. Implementation failure

Here the architecture is fine, but the code doesn't actually follow it. For example, if the architecture decision states that `AcquisitionAdapter` must not execute lifecycle changes, but somewhere in the code there's a call like:

```python
adapter.create_lifecycle_event()
```

then the fix is straightforward: change the implementation so it actually respects the boundary the architecture already correctly defines.

### C. Test failure

This is when the implementation's actual behavior doesn't match its intended behavior, and a test is what surfaced the gap. For example, the intended behavior might be that a retry creates a new `execution_id`, but the test observes the same `execution_id` reused after a retry. Depending on which one — the code or the test — was written to match the real intent, the fix belongs to one or the other; figuring out which is exactly the "determine ownership" step from the previous section.

### D. Audit failure

This is the category this part is mostly about. The audit doesn't correctly understand the architecture it's supposed to be checking. A concrete example: the architecture specifies that origin information should be recorded as:

```text
origin:
    research_planning_decision_id
```

but the audit checks for it like this:

```python
"origin.research_planning_decision_id" in source
```

The problem here is specific and worth naming precisely: the audit is checking writing style, not meaning. Any code that expresses the same rule with slightly different syntax — a different variable name, a different data structure, a different language construct — will fail this check even though it's perfectly correct. The fix belongs to the audit, not to whatever code it happens to be complaining about.

### E. Repository state failure

This category was a genuine surprise during R8 — a failure mode that doesn't fit neatly into "the rule is wrong" or "the code is wrong" at all. The fix for a known problem might already exist, sitting in a specific commit, while the audit is simply running against a branch that doesn't contain that commit yet. Nothing about the architecture, the implementation, the test, or the audit logic is actually wrong — the audit is just looking at the wrong point in history. The fix here is neither a code change nor an architectural one; it's a git state problem, and treating it as anything else wastes time chasing a bug that isn't really there.

**Further reading:** for a broader treatment of the general challenge of deciding "correct" versus "incorrect" outputs in software testing — a problem with a long research history under a related name — see Barr, E. T., Harman, M., McMinn, P., Shahbaz, M., & Yoo, S. "The Oracle Problem in Software Testing: A Survey." *IEEE Transactions on Software Engineering*, vol. 41, no. 5, 2015, pp. 507–525. This is usually referred to as the "test oracle problem" — deciding what a correct result should even look like is, in general, one of the harder open problems in testing, and category D above is really a specific instance of it: the audit's notion of "correct" was itself wrong.

------------------------------------------------------------------------

## 4. Why word-based audits became a problem in the first place

Early in the repository's life, "does the code exist?" was genuinely a sufficient check:

```python
def retrieve():
    pass
```

At that stage of complexity, a simple presence check was proportionate to the risk — there wasn't much meaning riding on any individual function yet. But the concepts the repository grew to depend on — authority, provenance, lifecycle, semantic ownership, translation loss, boundaries — are not properties of text. They're properties of *behavior and relationships*, and the same underlying behavior can be written in a wide range of surface forms.

Take the invariant "`AcquisitionRequest` preserves planning origin" as an example. Here are three different ways of expressing the exact same rule, all equally correct:

```python
# Version A
request.origin.research_planning_decision_id = decision.id

# Version B
request = {
    "origin": {
        "research_planning_decision_id": decision_id
    }
}

# Version C
origin = DecisionOrigin(decision_id)
```

All three satisfy the same semantic rule. But a word-search audit like this:

```python
"origin.research_planning_decision_id" in source
```

only recognizes exactly one of the three, and would incorrectly fail the other two — even though nothing about the actual architecture is being violated in either case. This is the mismatch stated plainly:

```text
Architecture language:

meaning


Audit language:

words
```

An audit written at the level of "words" is fundamentally checking a different, narrower thing than what the architecture actually cares about, and the gap between the two only gets wider as the repository's concepts get richer.

------------------------------------------------------------------------

## 5. The audit itself needs a semantic layer

This is the core idea this whole part is building toward. The current audit pipeline looks roughly like this:

```mermaid
flowchart TD

A[Decision]
B[Text]
C[Search strings]
D[PASS / FAIL]

A --> B
B --> C
C --> D
```

Meaning gets lost at exactly the step between "text" and "search strings" — that's the point where a rich architectural rule gets collapsed down into a specific pattern that only recognizes one way of writing it.

A better pipeline inserts a normalization step that operates on meaning, rather than jumping straight from a decision document to a literal string match:

```mermaid
flowchart TD

A[Architecture Decision]
B[Structured Invariants]
C[Normalization Layer]
D[Audit Engine]
E[PASS / FAIL]

A --> B
B --> C
C --> D
D --> E
```

The audit, in this version, consumes something closer to meaning rather than prose — which is a similar move, at the architecture-review level, to what the SemDiff approach covered in Part 10 does for code review: checking against the actual point where behavior diverges from intent, rather than against surface phrasing.

------------------------------------------------------------------------

## 6. What a structured invariant actually looks like

Right now, an architecture decision typically reads as a sentence:

```yaml
"The AcquisitionAdapter remains the downstream execution boundary."
```

A human reads that and immediately understands the underlying relationship:

```text
Planning
   ≠
Execution
```

But a machine — or a brittle audit script — just sees a string of characters with no structure to check against.

A structured version of the same rule carries the meaning explicitly, in a form that can actually be checked programmatically:

```yaml
invariant:

  id: R8.8.I001

  type: boundary_ownership

  source:
    AcquisitionRequestFormulator

  allowed_dependencies:
    - AcquisitionRequest

  forbidden_dependencies:
    - retrieval_runtime
    - lifecycle_manager

  authority:
    execution:
      owner: AcquisitionAdapter
```

With this structure in place, the audit engine now has answers to the questions that actually matter: what is being checked, who owns it, what's explicitly forbidden, and what's explicitly allowed. None of that was recoverable from the plain-sentence version — a human could infer it, but a script couldn't.

This idea — expressing a rule in a declarative, structured, machine-checkable form, separate from the code that will eventually be checked against it — isn't unique to this repository. It's essentially the same underlying pattern behind "policy as code" tools used widely in infrastructure and security engineering, where governance rules are written in a declarative language and evaluated by a general-purpose engine, rather than being reimplemented as ad-hoc string checks scattered across a codebase. The structured invariant above is doing for architectural rules what a policy engine does for infrastructure rules — separating the *statement* of the rule from the *mechanism* that enforces it.

**Further reading:** for background on the general pattern of separating declarative rule definitions from the engine that enforces them, see documentation on Open Policy Agent and its Rego policy language, one of the most widely adopted implementations of this pattern: https://www.openpolicyagent.org/docs/latest/

------------------------------------------------------------------------

## 7. A sketch of a future audit architecture

Putting the pieces from the previous two sections together, a fuller audit architecture could look like this:

```mermaid
flowchart TD

A[Decision YAML]
B[Invariant Registry]
C[Semantic Audit Engine]
D[Code AST]
E[Configs]
F[Runtime Tests]
G[Normalized Result]
H[Report]

A --> B
B --> C
C --> D
C --> E
C --> F
D --> G
E --> G
F --> G
G --> H
```

The audit engine sits in the middle, consulting the invariant registry for what to check, and then reaching into multiple different sources of ground truth — the code's actual structure (not just its text), configuration files, and runtime test results — before producing a single normalized result. A small, illustrative sketch of what the "code AST" branch could look like in Python, using the standard library's `ast` module instead of a plain string search:

```python
import ast


def uses_forbidden_dependency(source_code: str, forbidden_names: list[str]) -> list[str]:
    """Parse the actual syntax tree instead of grepping for text, so
    the check survives renamed variables, different formatting, or a
    different but equivalent way of writing the same call."""
    tree = ast.parse(source_code)
    violations = []

    for node in ast.walk(tree):
        if isinstance(node, ast.Attribute):
            # crude example: flag any attribute access whose root name
            # matches a forbidden dependency, regardless of exact phrasing
            root = node
            while isinstance(root, ast.Attribute):
                root = root.value
            if isinstance(root, ast.Name) and root.id in forbidden_names:
                violations.append(ast.dump(node))

    return violations


# Instead of:
#   "lifecycle_manager" in source_code
# this actually understands the code's structure, and would still
# catch a call to lifecycle_manager even if it were aliased, wrapped,
# or reformatted in a way that a plain substring search would miss.
```

This is a simplified illustration, not the actual repository implementation, but it demonstrates the direction: checking the parsed structure of code, rather than its raw text, is a meaningfully closer approximation of "meaning" than a string search — though, as the next section covers, even AST-level checks aren't a complete solution on their own.

------------------------------------------------------------------------

## 8. The "audit the audit" problem

This is worth addressing directly, because it's an obvious and reasonable question once structured invariants and a semantic audit engine enter the picture: if the audit engine itself can be wrong, doesn't it need its own audit? And doesn't *that* audit need one too?

Yes — left unchecked, this can genuinely become infinite:

```text
Audit code
     ↓
Audit audit code
     ↓
Audit audit-audit code
     ↓
...
```

The fix isn't "build more audits forever." It's establishing explicit layers of authority, so that validation flows in one direction and stops:

```mermaid
flowchart TD

L0[Level 0 — Architecture decisions]
L1[Level 1 — Invariant definitions]
L2[Level 2 — Audit engine]
L3[Level 3 — Implementation checks]
L4[Level 4 — Runtime tests]

L0 --> L1
L1 --> L2
L2 --> L3
L3 --> L4
```

The audit engine itself is expected to have version control, human review, and limited self-validation — the ordinary safeguards any piece of important software gets — but it is not expected to validate itself endlessly. A useful principle to state explicitly:

> Audits validate artifacts below their authority level. They do not endlessly validate themselves.

This is essentially the software-architecture version of a much older observation — the question of who watches the watchmen doesn't get resolved by adding an infinite chain of watchers, it gets resolved by establishing a level at which trust is granted through review and accountability rather than through yet another automated check. In practice, that means the audit engine's own correctness rests on things like code review, tests written by a human against known cases, and periodic manual inspection — not on a Level 3 audit checking a Level 2 audit checking a Level 1 audit, forever.

------------------------------------------------------------------------

## 9. Five failure modes of audits, named explicitly

Beyond the five-way classification in section 3, it's worth naming the specific ways an audit itself tends to go wrong, since these are the actual bugs a semantic audit engine needs to guard against.

**Failure Mode 1 — Textual brittleness.** A check like `"must not create request" in text` fails the moment the same rule gets expressed with different wording, even if the meaning is identical. The fix is moving toward structured invariants, as covered in section 6.

**Failure Mode 2 — False confidence.** An audit reports `provider isolation PASS`, but only because the word "provider" happens to appear somewhere in a comment, not because the actual behavior respects provider isolation. This is arguably worse than an outright failure, because it actively hides a real problem behind a green checkmark. The fix is checking actual structure and behavior — AST-level or semantic checks — rather than mere presence of a keyword.

**Failure Mode 3 — Overfitting.** Every time a new edge case causes a false failure, the tempting fix is to add another special-case exception to the audit script. Repeated enough times, this produces an audit file thousands of lines long that nobody fully understands anymore, and that nobody trusts to actually be checking what it claims to check. The fix is generalizing the invariant representation — spending the effort to express the *class* of rule properly, rather than patching around one specific instance of it.

**Failure Mode 4 — Missing ownership.** An audit correctly detects that something is wrong — say, a provider constraint issue — but has no way of knowing which team, component, or decision actually owns that problem. The result is often that the wrong artifact gets modified, because whoever's fixing the failure guesses at ownership rather than knowing it. The fix, covered in section 6's invariant schema, is requiring every invariant to explicitly declare its `owner`, `authority`, and `scope`.

**Failure Mode 5 — Repository drift.** This is the audit-side version of the "repository state failure" described in section 3E: an audit written and validated against one branch produces misleading results when run against a different one, out of sync with the code it's meant to check. The fix is attaching explicit version metadata to the audit itself — a `required_revision`, `audit_version`, and `decision_version` — so a mismatch is at least visible rather than silent.

------------------------------------------------------------------------

## 10. A roadmap for after R8

The recommendation coming out of this discussion was deliberately conservative about timing: don't interrupt R8 to chase this. Finish R8 using the methods already in place, and treat this as a distinct follow-on phase.

**Phase 1 — document the lessons learned.** Write up the failure classifications, the audit-specific failure modes, the branch-state failures, and the recognition defects — essentially, formalize what's in this wiki entry as a reference other contributors can build on.

**Phase 2 — create an invariant schema.** Introduce a dedicated location, something like `specs/invariants/`, holding files such as `R8.8.I001.yaml` and `R8.8.I002.yaml`, each following the structure introduced in section 6: an id, description, authority, owner, allowed and forbidden relationships, and a verification method.

**Phase 3 — build a common audit framework.** Replace a growing pile of one-off scripts — `audit_r8_7_4.py`, `audit_r8_8_0.py`, `audit_r9_x.py`, each reinventing similar logic — with a shared engine: an `invariant_loader`, a `normalizer`, dedicated checkers for Python source and for YAML configuration, and a shared reporting module.

**Phase 4 — add semantic normalization.** Teach the normalization layer to recognize that, for example, `request.origin["research_planning_decision_id"]` and other equivalent expressions all normalize down to the same underlying property — something like `request_origin_preserves_decision_identity` — regardless of the specific syntax used to write it.

**Phase 5 — add traceability.** Connect each invariant to everything downstream of it: the decision it came from, the implementation file that satisfies it, the test that verifies it, and the commit that introduced it — for example, `R8.8.I001` implemented by `analysis/acquisition_request_formulation.py`, verified by a specific test file, and introduced in a specific commit. This is the same traceability chain proposed more generally in Part 9's architecture timeline discussion, applied specifically to invariants and audits.

**Phase 6 — only then, consider automation.** Once the previous five phases exist, it becomes realistic to consider generating an invariant template and an audit skeleton automatically whenever a new architecture decision is written, leaving the actual implementation and verification to a developer, with the audit checking the result against the generated invariant.

------------------------------------------------------------------------

## 11. What we observed vs. what the literature says

**What we actually ran into:** as the repository's concepts got richer — authority, provenance, boundaries, lifecycle, translation loss — the audits meant to protect those concepts stayed anchored to surface text. That gap wasn't obvious until an audit failed for a reason that turned out to have nothing to do with the actual architecture being wrong.

**Where this connects to existing ideas:** the core tension here — deciding what "correct" actually means, and building something that can check it reliably — is a long-studied problem in software testing research under the name of the test oracle problem. The specific direction of the fix — separating a declarative statement of a rule from the engine that enforces it — mirrors the policy-as-code pattern used widely in infrastructure and security tooling. And the underlying philosophy, that surface-level correctness (compiles, executes, passes a keyword check) is a different and weaker guarantee than actual semantic correctness, is the same theme running through Part 10's discussion of LLM-generated code research.

**Further reading:**
- Barr, E. T., Harman, M., McMinn, P., Shahbaz, M., & Yoo, S. "The Oracle Problem in Software Testing: A Survey." *IEEE Transactions on Software Engineering*, vol. 41, no. 5, 2015, pp. 507–525.
- Open Policy Agent documentation, on separating declarative policy from the engine that enforces it. https://www.openpolicyagent.org/docs/latest/
- Wang, Q., et al. "SemGuard: Real-Time Semantic Evaluator for Correcting LLM-Generated Code." ASE 2025. https://arxiv.org/abs/2509.24507 (covered in more depth in Part 10)
- Meyer, Bertrand. *Object-Oriented Software Construction.* 2nd ed. Prentice Hall, 1997 — Design by Contract, the origin of treating obligations as checkable rather than assumed.
- Nygard, Michael. "Documenting Architecture Decisions." https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions

------------------------------------------------------------------------

## Summary

The biggest lesson from this part of R8's story isn't `AcquisitionAdapter`, or any specific invariant, or any single audit fix. It's this:

```text
Software complexity grows when meaning is implicit.
```

R8 forced the repository to make meaning explicit — authority, ownership, boundary, provenance, intent, translation — across several earlier parts of this series. What this part adds is the discovery that came right after: the audits meant to protect all of that were still operating purely on representation, not on meaning itself.

The direction this points toward is a shift from:

```text
Representation
        ↓
Meaning
        ↓
Invariant
        ↓
Verification
```

The goal after R8 isn't simply "write more audits." It's building an audit system that understands the same concepts the architecture is actually built around — ownership, boundaries, authority — rather than one that only understands the words used to describe them. That's the point where a repository stops being a pile of files that happen to pass their checks, and starts being something closer to a self-explaining architecture: one where the tools that verify it and the concepts it's built from are finally speaking the same language.
