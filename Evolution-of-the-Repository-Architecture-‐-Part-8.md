# Part 8 — Future Architecture Review Method

## 1. Introduction

The previous parts covered how the repository moved from a purely scientific information system into one with explicit boundaries between scientific reasoning, retrieval processes, planning, execution, and provenance.

There's a natural question left over after all of that:

> How should the repository keep evolving without running into the same architectural problems again?

This part isn't about defining what comes after R8. It's a review method — something to actually use when future changes are being considered, so the same category of mistake doesn't quietly reappear in a new form.

The main lesson carried over from R8 is simple to state: before adding new capability, take the time to understand the meaning structure of the system as it already exists.

------------------------------------------------------------------------

## 2. Why architecture review becomes necessary as things grow

As any repository grows, a fairly predictable set of problems tends to show up: multiple components start solving similar problems without anyone planning it that way, concepts start overlapping, responsibilities get fuzzy at the edges, old decisions get forgotten, and new developers end up with no way to know why a particular boundary exists in the first place.

None of this stops the system from working day to day — it can keep functioning fine while quietly accumulating hidden complexity underneath. A review process is what catches this early, before it becomes expensive to untangle.

------------------------------------------------------------------------

## 3. Reviewing architecture by asking questions, not reading files

Instead of starting with a list of files and classes, it's more useful to start with a short set of questions about each component.

**Question 1 — what problem does this component actually solve?** Take `CorrectionPlanner` as an example: does it solve scientific verification problems, or retrieval planning problems? The answer determines who should own it and what it's allowed to touch.

**Question 2 — what information does this component own?** `EvidenceRecord`, for instance, owns source-level provenance. It shouldn't automatically become responsible for execution history too, just because the two are related.

**Question 3 — what authority does this component actually have?** A retrieval component might legitimately know that a provider is unavailable. It shouldn't be the one deciding that scientific confidence should drop as a result — that's a different kind of authority entirely.

------------------------------------------------------------------------

## 4. A workflow for future reviews

```mermaid
flowchart TD

A[Identify Change]

B[Understand Existing Concepts]

C[Map Ownership]

D[Find Existing Boundaries]

E[Identify Possible Coupling]

F[Design Minimal Change]

G[Audit]


A --> B
B --> C
C --> D
D --> E
E --> F
F --> G
```

------------------------------------------------------------------------

## 5. Building an architecture timeline

One useful improvement for the future would be generating a timeline of architectural decisions automatically, rather than relying on people remembering them. The point isn't just "what changed" — it's "why did it change," which is the part that's usually lost first.

A timeline entry should connect a problem to a decision, to an implementation, to an audit, and to whatever lesson came out of it:

```mermaid
flowchart LR

A[Problem]

B[Decision]

C[Implementation]

D[Audit]

E[Lesson]


A --> B
B --> C
C --> D
D --> E
```

As a concrete example, drawn from earlier parts of this series:

```
Problem:
Retrieval failures lacked proper ownership.

Decision:
Create a planning boundary.

Implementation:
ResearchPlanningSignal.

Audit:
Verify scientific isolation.

Lesson:
Process information should not become scientific state.
```

------------------------------------------------------------------------

## 6. Architecture memory

Large repositories need some form of memory around their own decisions — architecture decisions, alternatives that were rejected and why, contracts, audit rules, and the reasoning that led to each of them. Without this, future changes tend to accidentally recreate mistakes that were already worked through once before, just because nobody could find the earlier reasoning.

```mermaid
flowchart TD

A[Architecture Decision]

B[Implementation]

C[Audit]

D[Future Review]


A --> B
B --> C
C --> D
D --> A
```

Keeping this loop closed is what makes a repository stay maintainable as it grows — decisions remain discoverable instead of getting buried in old commit messages nobody reads anymore.

------------------------------------------------------------------------

## 7. Where automation could help

Some parts of a review process are realistic to automate, at least partially.

**Concept duplication detection** — finding cases where similar names are being used with different meanings. "Priority" showing up as scientific priority, execution priority, and retrieval priority in different places is exactly the kind of thing this could catch automatically.

**Boundary violation detection** — flagging cases where, for example, a retrieval module is directly modifying scientific confidence, which should never happen given the boundaries described earlier in this series.

**Provenance checks** — verifying that important objects still maintain proper traceability back to where they came from, rather than that link quietly getting dropped somewhere along the way.

------------------------------------------------------------------------

## 8. Using the context-first method going forward

```mermaid
flowchart TD

A[New Problem]

B[Context]

C[Concepts]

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

The goal here was never to avoid all future changes — it's to make sure changes happen for the right reasons, with the reasoning behind them actually written down somewhere.

------------------------------------------------------------------------

## 9. What this method is not

This isn't a claim that every small bug needs a brand-new abstraction, that every feature needs a long design phase before anyone writes code, or that existing code should never be touched again. It's most useful specifically when multiple domains interact with each other, when meaning is genuinely ambiguous, when provenance matters, or when the thing being built is expected to stick around and get maintained for a while.

------------------------------------------------------------------------

## 10. How this connects to established practice

**Architecture Decision Records** preserve the reasoning behind a decision, not just its outcome — so a future developer can understand *why* a boundary exists, not only that it does.

**Domain-Driven Design** points out that different contexts can legitimately use the same word differently. The fix for that isn't always renaming things — sometimes it's just making the boundary between the contexts explicit instead.

**Software evolution** in general is the result of a long sequence of accumulated decisions. Understanding those decisions, rather than rediscovering them the hard way each time, is what reduces unnecessary redesign work later.

**Further reading:**
- Nygard, Michael. "Documenting Architecture Decisions." https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions
- Evans, Eric. *Domain-Driven Design: Tackling Complexity in the Heart of Software.* Addison-Wesley, 2003.
- Bass, Len; Clements, Paul; Kazman, Rick. *Software Architecture in Practice.* Addison-Wesley.

------------------------------------------------------------------------

## Summary

The lasting outcome of R8 wasn't just a set of new components — it was a repeatable way to approach whatever complexity shows up next.

The repository can keep evolving in a healthy way by repeatedly asking a small set of questions: what does this information actually mean, who owns it, where is it allowed to travel, where does it have to stop, and how do we know the boundary is still holding up over time?

That's what turns architecture growth into something driven by understanding, rather than an accumulation of patches nobody fully remembers the reasons for.

The final part of this series looks at one specific way to support this process going forward: an automatic architecture timeline and decision map.
