# Part 6 — Lessons Learned From R8: Moving From Patching Toward Context-First Problem Solving

## 1. Introduction

One of the more useful things to come out of R8 wasn't the architecture itself — it was a better sense of how to approach complex changes in general.

A few things kept happening during R8 where the first visible problem turned out not to be the real problem: a failing audit didn't always mean the contract was wrong, an existing component wasn't always the right place to put new functionality, adding more fields wasn't always an improvement, and copying information between domains kept creating hidden problems that weren't obvious until later.

That pattern led to a more general question worth asking on any future change:

> How can architectural problems get solved by understanding what they actually mean first, instead of applying one local fix after another?

**Further reading:** Meadows, Donella H. *Thinking in Systems: A Primer.* Chelsea Green Publishing, 2008 — a good general treatment of why understanding a system's structure tends to matter more than reacting to its symptoms one at a time.

------------------------------------------------------------------------

## 2. What's wrong with patch-driven development

A common pattern looks like this:

```mermaid
flowchart TD

A[Problem appears]

B[Quick fix]

C[New issue]

D[Another fix]

E[More complexity]


A --> B
B --> C
C --> D
D --> E
```

For an urgent bug, this is sometimes exactly the right call — you fix the thing on fire and figure out the rest later. But for architecture, doing this repeatedly tends to cause trouble, because a patch usually answers "how do we make this specific case work?" while architecture actually needs someone to ask "why does this case exist in the first place?" Those are different questions, and only one of them prevents the same problem from showing up again in a slightly different form next month.

------------------------------------------------------------------------

## 3. A concrete example from R8: the audit that failed

During R8.7.2, the acquisition adapter contract audit failed on the first run. The tempting immediate reaction would have been to just reword the contract until it matched whatever the audit was checking for. That would have been the wrong move.

The better question was: why did the audit actually fail? There were two real possibilities:

```mermaid
flowchart TD

A[Audit Failure]

B[Contract missing requirement]

C[Audit cannot recognize existing requirement]


A --> B
A --> C
```

Only after figuring out which of these was actually true should any change get made. In this particular case, the real issue turned out to be the audit's implementation — the contract already expressed the required architecture correctly, but the audit was looking for the wrong wording. The fix belonged in the audit, not in the architecture it was checking.

------------------------------------------------------------------------

## 4. A rule that came out of this: classify the failure first

Every failure is worth sorting into a category before touching anything:

```mermaid
flowchart TD

A[Failure]

B{What is wrong?}

C[Architecture gap]

D[Implementation defect]

E[Audit recognition problem]


A --> B

B --> C
B --> D
B --> E
```

The right response depends entirely on which category it falls into.

**Architecture gap** — for example, no object exists yet to represent acquisition execution provenance. The fix here is to create a new boundary or concept, not to bend an existing one to fit.

**Implementation defect** — for example, the translator is producing incorrect output. The fix is straightforward: fix the implementation.

**Audit recognition problem** — for example, the contract already contains the rule, but the audit is searching for the wrong phrasing. The fix is to improve the audit logic, not to change the contract to match a brittle check.

Skipping this classification step and just reacting to whichever failure is loudest tends to produce the wrong kind of fix — usually one that patches the symptom in the wrong layer.

------------------------------------------------------------------------

## 5. The context-first method, roughly

The main takeaway from R8 boils down to: don't start with code, start with meaning. The improved process looks like this:

```mermaid
flowchart TD

A[Problem]

B[Understand the context]

C[Identify concepts]

D[Find ownership]

E[Define boundaries]

F[Implement minimal solution]

G[Audit]


A --> B
B --> C
C --> D
D --> E
E --> F
F --> G
```

------------------------------------------------------------------------

## 6. Step 1 — understand the context

The first question worth asking about any problem is simply: what kind of problem is this? Take "Semantic Scholar failure" as an example again — it could be read as a provider problem or as a scientific evidence problem, and the context determines which reading is correct. As covered in the earlier parts of this series, R8 concluded it was a retrieval process problem, not a scientific one, and that determination shaped everything that followed.

------------------------------------------------------------------------

## 7. Step 2 — identify concepts before writing code

Before creating anything, it helps to name the objects actually involved, rather than jumping straight to "which file needs to change." The early, tempting version of R8 would have connected `AttentionProposal` straight to `ScientificAttention` — but those represent genuinely different meanings, so a two-object model wasn't enough. The better model ended up being three separate objects — `AttentionProposal`, `ResearchPlanningSignal`, and `ScientificAttention` — each with its own role and its own boundary around it.

------------------------------------------------------------------------

## 8. Step 3 — find ownership

A recurring question throughout R8 was: which existing component actually owns this responsibility?

`CorrectionPlanner` owns scientific verification feedback — it does not own provider failure planning.

`GapDetector` owns missing scientific topics — it does not own acquisition problems.

`phase_research` owns retrieval execution — it does not own planning decisions.

None of these boundaries were arbitrary; each one reflects what the component was actually built to reason about.

------------------------------------------------------------------------

## 9. Step 4 — define boundaries before integrating anything

A common mistake looks like this: find an existing component that seems roughly related, then force the new behavior into it because it's already there and mostly works. A better approach flips the order — first understand what the component is actually responsible for, then decide honestly whether it truly owns the new problem. If it doesn't, the right move is to create a new boundary rather than stretch an old one to cover something it wasn't built for:

```mermaid
flowchart LR

A[Planning]

B[Acquisition]

C[Retrieval]

D[Evidence]


A --> B
B --> C
C --> D
```

------------------------------------------------------------------------

## 10. Step 5 — prefer meaning over completeness

One of the stronger lessons from R8 was the value of controlled lossy translation, covered in more detail in the previous part. The common assumption — that preserving everything is automatically better design — turns out to create coupling more often than it creates value.

A retrieval system might track a provider timeout, an HTTP status, a retry count, and network details. A planning system usually only needs to know that a provider access limitation occurred — nothing more. The right design puts a deliberate translation boundary between the two:

```mermaid
flowchart LR

A[Source Domain]

B[Translation Boundary]

C[Target Domain]


A --> B
B --> C
```

The translation should be optimized to preserve meaning, not to preserve every field that happens to exist on the source side.

------------------------------------------------------------------------

## 11. Step 6 — record what gets lost

Lossy translation only works if it's honest about what didn't make it across. The system should be able to say plainly "this information was not transferred," rather than silently implying it was preserved when it wasn't.

For example, if a request specifies a provider preference that the execution layer can't actually support, the wrong thing to record is simply "provider preference applied" — because it wasn't. The right thing to record is "provider preference requested but unsupported," so nothing downstream ends up assuming a constraint was honored when it wasn't.

------------------------------------------------------------------------

## 12. How this changes future work on the repository

Before R8, a new problem tended to lead straight to modifying existing code, running the tests, and fixing whatever broke. After R8, the preferred sequence looks a bit different:

```mermaid
flowchart TD

A[New requirement]

B[Context analysis]

C[Semantic model]

D[Ownership analysis]

E[Boundary decision]

F[Implementation]


A --> B
B --> C
C --> D
D --> E
E --> F
```

It's a bit slower up front, but it tends to avoid the kind of rework that comes from discovering halfway through implementation that the wrong component was chosen to own the new behavior.

------------------------------------------------------------------------

## 13. How this connects to established engineering ideas

**Domain-Driven Design.** Different parts of a system often use the same word to mean different things — "priority" can mean scientific priority, execution priority, or retrieval priority depending on where you are. Context determines the actual meaning, and pretending otherwise is where confusion creeps in.

**Clean Architecture.** Responsibilities should stay separated — a retrieval layer shouldn't be deciding scientific meaning, and a scientific reasoning layer shouldn't be managing network failures.

**Anti-Corruption Layers.** When two domains need to talk to each other, the translation between them should be explicit rather than implicit. This is exactly what `ResearchPlanningSignal` does, and later what `AcquisitionAdapter` does as well.

**Further reading:**
- Evans, Eric. *Domain-Driven Design: Tackling Complexity in the Heart of Software.* Addison-Wesley, 2003.
- Martin, Robert C. *Clean Architecture: A Craftsman's Guide to Software Structure and Design.* Prentice Hall, 2017.
- Nygard, Michael. "Documenting Architecture Decisions." https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions
- Meadows, Donella H. *Thinking in Systems: A Primer.* Chelsea Green Publishing, 2008.

------------------------------------------------------------------------

## Summary

The most reusable thing that came out of R8 isn't any specific class or contract — it's a method:

Understand before modifying. Separate meanings before connecting components. Create boundaries before integrations. Audit the architecture itself, not just the code that implements it.

R8 turned what started as a fairly narrow provider problem into a broader, repeatable way of approaching future architectural decisions — which is the subject of the next part.
