# Part 7 — Context-First Semantic Restructuring Method

## 1. Introduction

During R8, the repository ran into a type of problem that shows up a lot in complex software systems: a visible technical issue was actually hiding a deeper architectural question underneath it.

The original problem, on the surface, looked like this: a retrieval provider failed. The obvious reaction would have been to add retry logic, add a fallback, and move on. But the more useful question turned out to be:

> What does this event actually mean inside the whole system?

That difference — between reacting to what's in front of you and asking what it means in context — is basically the line between a local fix and an architectural solution. The method described in this part grew directly out of that experience.

To be clear upfront: this doesn't mean every problem needs a full redesign. It means that *before* changing architecture, it's worth taking the time to understand what the problem actually is.

------------------------------------------------------------------------

## 2. The core idea

Stated plainly:

> Solve the meaning problem before solving the implementation problem.

A typical implementation-first approach looks like this:

```mermaid
flowchart TD

A[Requirement]

B[Find existing code]

C[Modify code]

D[Fix failures]


A --> B
B --> C
C --> D
```

A context-first approach looks like this instead:

```mermaid
flowchart TD

A[Problem]

B[Understand context]

C[Identify concepts]

D[Define ownership]

E[Design boundary]

F[Implement]


A --> B
B --> C
C --> D
D --> E
E --> F
```

The second approach spends more time up front understanding the problem before touching anything, which tends to reduce how many corrections are needed afterward.

------------------------------------------------------------------------

## 3. Step 1 — describe the problem without implementation terms

A common mistake in complex systems is defining the problem in code terms far too early. Compare these two ways of stating the same underlying issue:

"Add a fallback for the Semantic Scholar failure" already assumes a specific solution before the problem has really been described.

"The research process is receiving incomplete acquisition information" just describes the situation, without jumping to how it should be fixed.

The second framing leaves room to actually figure out what's going on before committing to an approach.

------------------------------------------------------------------------

## 4. Step 2 — identify which domain owns the problem

A lot of architecture problems happen because information crosses from one domain into another without anyone noticing it happened. A useful first question to ask: which domain actually owns this piece of information?

A provider failure belongs to the retrieval domain. A claim's confidence belongs to the scientific reasoning domain. They can interact with each other, but they are not the same thing, and treating them as interchangeable is where trouble starts:

```mermaid
flowchart LR

A[Retrieval Domain]

B[Planning Domain]

C[Scientific Domain]


A --> B

B --> C

A -. no direct scientific authority .-> C
```

------------------------------------------------------------------------

## 5. Step 3 — identify concepts before classes

A common mistake is starting with "which Python file should I change?" A better starting question is "what concept is actually missing here?"

During R8, the initial instinct was something like "just modify retrieval." Digging deeper revealed that what was actually missing were several concepts that didn't exist yet: `ResearchPlanningSignal`, `ResearchPlanningDecision`, `AcquisitionRequest`, and an execution receipt. The architecture got better specifically because these missing concepts were named explicitly, instead of getting folded into whatever code happened to be nearby.

------------------------------------------------------------------------

## 6. Step 4 — identify ownership

Every concept should have a clear owner. A useful question to ask is: who actually has the authority to create, modify, or interpret this object?

| Object | Owner |
|---|---|
| Evidence interpretation | Scientific reasoning |
| Retrieval execution | Retrieval system |
| Planning decision | Planning layer |
| Lifecycle transition | Lifecycle system |

Problems tend to show up exactly when ownership isn't clear — for instance, if a retrieval failure ends up changing scientific confidence, the retrieval layer has quietly taken on authority over scientific meaning that it was never supposed to have.

------------------------------------------------------------------------

## 7. Step 5 — define the boundary

Once ownership is settled, the next question is what actually crosses the boundary between domains. The right question here is "what does the receiving domain actually need?" — not "how do we copy everything over just to be safe?"

A retrieval system might track the provider, network status, response details, query execution data, and timing. A planning system generally only needs to know that a provider limitation occurred. Everything else stays behind:

```mermaid
flowchart LR

A[Retrieval Information]

B[Translation Boundary]

C[Planning Information]


A --> B
B --> C
```

------------------------------------------------------------------------

## 8. Step 6 — use controlled lossy translation

"Lossy" sounds like a negative word, but uncontrolled completeness is usually worse in practice. Copying everything across a boundary tends to introduce unwanted coupling, unclear ownership, and accidental authority that nobody intended to grant.

The goal of a good translation is to preserve required meaning and deliberately discard unnecessary implementation detail. A useful question to ask when designing one: what actually has to survive this boundary for the receiving side to do its job?

------------------------------------------------------------------------

## 9. Step 7 — record what wasn't transferred

A mature translation boundary should be honest about its own limitations. If a request specifies `provider_preference = X`, but the execution layer has no way to actually honor provider selection, the wrong record is "provider preference applied" — because it wasn't. The right record is "provider preference requested but unsupported." This small distinction matters because it prevents anyone downstream from assuming a constraint was respected when it actually got silently dropped.

------------------------------------------------------------------------

## 10. Step 8 — audit the invariant, not the wording

R8 exposed a real weakness in how the early audits were written. A fragile audit looks something like this:

```python
if "exact sentence" not found:
    fail
```

A better audit checks the actual rule the system is supposed to follow, not a specific string:

```python
if architectural_invariant_is_not_satisfied():
    fail
```

The difference matters because there are usually several valid ways to express the same underlying rule:

```mermaid
flowchart TD

A[Architecture Rule]

B[Possible expressions]

C[Semantic Check]


A --> B
B --> C
```

An audit that only checks wording will break the moment someone rephrases something correctly — an audit that checks the actual invariant won't.

------------------------------------------------------------------------

## 11. Step 9 — classify failures before changing anything

Every failure deserves a bit of investigation before a fix gets written. It generally falls into one of three categories:

```mermaid
flowchart TD

A[Failure]

B{Classification}

C[Architecture Problem]

D[Implementation Problem]

E[Audit Problem]


A --> B

B --> C
B --> D
B --> E
```

**Architecture problem** — for example, no object exists to represent execution provenance. The fix is to create a new boundary.

**Implementation problem** — for example, a translator is producing incorrect output. The fix is to fix the implementation.

**Audit problem** — for example, the contract is correct but the checker can't recognize it. The fix is to fix the audit.

------------------------------------------------------------------------

## 12. When this method is actually worth using

This approach earns its keep when multiple subsystems are involved, when the same words are being used with different meanings in different places, when a new feature touches existing architecture, when provenance matters, or when future maintenance is genuinely expected.

It's probably overkill for simple bugs, isolated UI changes, or straightforward calculations — the method is for handling ambiguity, not for slowing down every single change.

------------------------------------------------------------------------

## 13. Connection to existing engineering ideas

**Domain-Driven Design.** A system may contain multiple models that use the same term to mean different things — "priority" can mean scientific priority, execution priority, or retrieval priority, and only the surrounding context tells you which.

**Anti-Corruption Layers.** When two domains need to talk, translation is what stops one domain from quietly taking control of another. This is exactly the role `AcquisitionRequest` plays as it moves through `AcquisitionAdapter` toward the legacy retrieval interface.

**Architecture Decision Records.** Important decisions are worth writing down, because future developers need to know why a boundary exists, what alternatives got rejected, and what assumptions were being made at the time — none of which is visible from the code alone.

**Further reading:**
- Evans, Eric. *Domain-Driven Design: Tackling Complexity in the Heart of Software.* Addison-Wesley, 2003.
- Martin, Robert C. *Clean Architecture: A Craftsman's Guide to Software Structure and Design.* Prentice Hall, 2017.
- Nygard, Michael. "Documenting Architecture Decisions." https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions
- Meadows, Donella H. *Thinking in Systems: A Primer.* Chelsea Green Publishing, 2008.

------------------------------------------------------------------------

## 14. Applying this to future work on the repository

```mermaid
flowchart TD

A[New Requirement]

B[Problem Description]

C[Context Analysis]

D[Concept Identification]

E[Ownership Analysis]

F[Boundary Design]

G[Contract]

H[Implementation]

I[Audit]


A --> B
B --> C
C --> D
D --> E
E --> F
F --> G
G --> H
H --> I
```

This is essentially the process R8 ended up teaching, written out as a repeatable sequence.

------------------------------------------------------------------------

## Summary

The context-first method doesn't promise that problems go away. What it does is reduce unnecessary changes by making sure better questions get asked before any implementation starts.

The rough sequence is: understand the meaning, find who owns it, define the boundaries around it, translate explicitly across those boundaries, implement carefully, and audit the architecture itself rather than just the code.

This turned out to be one of the most reusable things to come out of the entire R8 effort — more reusable, arguably, than any single class or contract it produced.
