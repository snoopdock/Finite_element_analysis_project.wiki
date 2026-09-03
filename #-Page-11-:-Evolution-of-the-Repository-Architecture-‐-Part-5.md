# Part 5 — R8 Architectural Evolution in Detail

## 1. Introduction

R8 wasn't built as one big feature drop. It came together through a series of smaller decisions, and each implementation step tended to reveal the next question that needed answering.

```mermaid
flowchart TD

A[R8.0 Permission Boundary]

B[R8.1 Planning Signal Contract]

C[R8.2 Translation]

D[R8.3 Planning Boundary]

E[R8.4 Planning Decision]

F[R8.5 Receiver Investigation]

G[R8.6 Acquisition Request]

H[R8.7 Acquisition Adapter]


A --> B
B --> C
C --> D
D --> E
E --> F
F --> G
G --> H
```

The thing worth noticing here is that each step answered a genuinely different question — R8 wasn't mainly about bolting on more functionality. It was about making sure different meanings didn't get mixed together as the system grew.

------------------------------------------------------------------------

## 2. R8.0 — establishing the permission boundary

**The question:** can information from retrieval processes influence research planning at all?

**The answer:** yes, but only within a limited scope. A retrieval problem can tell the system "something about the acquisition process needs consideration." It cannot tell the system "the scientific knowledge here is weaker than we thought."

**Shortcuts that were rejected:**

```text
RetrievalEvent → ScientificAttention

AttentionProposal → EpistemicState

AttentionProposal → EvidenceStrength

AttentionProposal → Ranking

AttentionProposal → Convergence
```

The reasoning behind rejecting all of these wasn't about difficulty — none of them would have been hard to build. It was about ownership. Evidence strength, epistemic state, ranking, and convergence are all concepts that belong to scientific reasoning, not to retrieval operations, and letting a retrieval-side object reach into them directly would blur that ownership.

**Result:**

```mermaid
flowchart LR

A[Retrieval Process]

B[Planning Process]

C[Scientific Reasoning]


A --> B

A -. no direct authority .-> C
```

**Further reading:** Evans, Eric. *Domain-Driven Design: Tackling Complexity in the Heart of Software.* Addison-Wesley, 2003 — the concept of "who owns this concept" maps closely onto Evans's discussion of bounded contexts and ubiquitous language.

------------------------------------------------------------------------

## 3. R8.1 — the ResearchPlanningSignal contract

**The problem.** With the permission boundary in place, the next question was mechanical: how does retrieval information actually get *into* planning, given that a direct link is off the table? The simplest option — just copy the AttentionProposal straight into planning — would have kept too much implementation detail attached and created coupling that would be hard to undo later.

**The decision.** A separate object was introduced. `AttentionProposal` and `ResearchPlanningSignal` are deliberately not the same type, and the move between them is an explicit translation step, not a cast or a copy:

```mermaid
flowchart TD

A[AttentionProposal]

B[Explicit Translation]

C[ResearchPlanningSignal]


A --> B
B --> C
```

**Lossy by design.** The underlying principle here: a translation doesn't need to preserve everything from the source. It needs to preserve whatever the *receiving* domain actually needs, and nothing more.

For example, the retrieval domain might track a provider response code, network details, and full query execution details. The planning domain only needs to know that a provider limitation occurred — the rest stays owned by retrieval and doesn't get carried across.

------------------------------------------------------------------------

## 4. R8.2 — actually implementing the translation

**The problem.** Having a contract that says "translate, don't copy" doesn't automatically stop accidental coupling from sneaking in later. The implementation itself needed to enforce the boundary, not just describe it.

The translator was built to create an independent planning signal, preserve provenance links back to where the information came from, and deliberately avoid touching scientific fields, lifecycle changes, or retrieval execution.

**Validation rules.** The translator explicitly rejects fields like confidence, evidence strength, epistemic status, ranking score, and convergence — not because they're irrelevant in general, but because they belong to a different part of the system, and letting them leak into a planning signal would defeat the entire point of R8.0.

**Why this matters.** Without these restrictions in place, the system could drift — slowly and without anyone deciding it should — from "operational problem" toward "scientific judgment." That drift is exactly the failure mode R8 exists to prevent, and it's the kind of thing that tends to happen gradually through small, individually-reasonable-looking changes rather than one obvious mistake.

------------------------------------------------------------------------

## 5. R8.3 — finding who should actually receive planning signals

**The question:** once planning signals exist, who should receive them? A few existing components looked like plausible candidates on the surface, so each one got investigated properly rather than picking whichever one seemed closest.

------------------------------------------------------------------------

## 6. Why the obvious existing components weren't reused

**CorrectionPlanner.** Its existing job is scientific verification — specifically, deciding whether a claim needs additional evidence. R8's question is different: did a *process condition* require planning consideration? Those aren't the same question, so `CorrectionPlanner` isn't the right receiver.

**GapDetector.** Its job is finding missing scientific topics in the knowledge base and turning them into search queries — detecting content gaps. It has no concept of "provider unavailable," so it isn't the right receiver either.

**pending_evidence_queries.** This one was the closest call. Its current meaning is "scientific verification requested additional research." R8's meaning is "a process condition may affect acquisition planning." Those sound adjacent, but reusing the same queue for both would quietly mix two different meanings under one name — exactly the kind of thing this whole series keeps warning against. So it wasn't reused either.

------------------------------------------------------------------------

## 7. R8.4 — ResearchPlanningDecision

**The next question.** A planning signal only says "something happened." The system still needs to actually evaluate what, if anything, should be done about it. That's what `ResearchPlanningDecision` is for:

```mermaid
flowchart LR

A[ResearchPlanningSignal]

B[Planning Evaluation]

C[ResearchPlanningDecision]


A --> B
B --> C
```

**An important limit.** The decision object doesn't execute anything on its own. It doesn't call providers, doesn't modify retrieval behavior, doesn't touch scientific state, and doesn't change lifecycle state. It only represents the outcome of the planning evaluation — what should happen next is a separate step, handled elsewhere.

------------------------------------------------------------------------

## 8. R8.5 — searching for the acquisition boundary

Once planning decisions existed, another gap showed up. The repository already had a way to run retrieval:

```
List[str]
        ↓
retrieve_evidence_parallel()
```

But a plain list of strings can't answer why a given query was created, who requested it, what constraints apply, or which decision produced it. That gap needed its own boundary.

------------------------------------------------------------------------

## 9. R8.6 — AcquisitionRequest

```mermaid
flowchart TD

A[ResearchPlanningDecision]

B[AcquisitionRequest]

C[Acquisition Execution]


A --> B
B --> C
```

An `AcquisitionRequest` is deliberately none of the following: it isn't evidence, it isn't scientific reasoning, and it isn't a retrieval result. It's a request to go do something — nothing more.

**The separation, before and after.**

Before: a query string goes straight into search.

After: a planning decision produces an acquisition request, which an adapter turns into an actual search.

The query itself becomes an execution detail — something the adapter needs to do its job — rather than the main object carrying meaning through the system.

------------------------------------------------------------------------

## 10. R8.7 — acquisition adapter and provenance

**The remaining problem.** How does a planning request actually turn into a real retrieval attempt? That's the adapter's job — it's the translation layer between planning intent and the legacy retrieval interface:

```mermaid
flowchart LR

A[AcquisitionRequest]

B[AcquisitionAdapter]

C[Legacy Retrieval Interface]

D[EvidenceRecord]

E[Execution Receipt]


A --> B
B --> C
C --> D

B --> E
```

------------------------------------------------------------------------

## 11. Why an AcquisitionExecutionReceipt was needed

While reviewing this, another provenance gap turned up. Evidence records already track source-level provenance — where the source came from, which provider, the query context, when it was retrieved. What they don't answer is: *which acquisition request actually caused this particular execution to happen?*

Adding an `acquisition_request_id` field directly onto evidence records seemed like the obvious fix, but it doesn't quite work, because a single source can end up being discovered by more than one request over time. So instead, the two kinds of provenance were kept separate:

```
EvidenceRecord           = source provenance
AcquisitionExecutionReceipt = execution provenance
```

------------------------------------------------------------------------

## 12. The main R8 architecture, end to end

Putting the whole chain together:

```mermaid
flowchart TD

A[Retrieval Event]

B[Attention Proposal]

C[Research Planning Signal]

D[Research Planning Decision]

E[Acquisition Request]

F[Acquisition Adapter]

G[Execution Receipt]

H[Retrieval]

I[Evidence Records]


A --> B
B --> C
C --> D
D --> E
E --> F
F --> G
G --> H
H --> I
```

------------------------------------------------------------------------

## 13. The main lessons from R8

**Lesson 1 — similar-looking information doesn't always mean the same thing.** The word "priority" alone could mean retrieval priority, scientific priority, or execution priority, depending on where it's used. Context decides the meaning; the word itself doesn't carry it.

**Lesson 2 — boundaries should exist before integrations, not after.** Several times during R8 the tempting move was to just wire a new signal into whatever existing component looked closest. The better question to ask first was whether that component actually owned the meaning of the new thing, not just whether it happened to be nearby in the code.

**Lesson 3 — translation is a real design decision, not busywork.** A good translation preserves the meaning that actually matters, deliberately drops details the receiving side doesn't need, records what got dropped so nobody assumes it survived, and never pretends to have information it doesn't actually have.

**Further reading:**
- Evans, Eric. *Domain-Driven Design: Tackling Complexity in the Heart of Software.* Addison-Wesley, 2003.
- Nygard, Michael. "Documenting Architecture Decisions." https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions
- Moreau, Luc; Missier, Paolo. *PROV-DM: The PROV Data Model.* W3C Recommendation, 2013. https://www.w3.org/TR/prov-dm/

------------------------------------------------------------------------

## Summary

R8 solved a specific retrieval-planning problem, but the deeper value was in how the solution was reached. The final architecture wasn't the result of adding more connections between existing pieces — it came from deciding, deliberately, where information should stop moving and where a translation step needed to happen instead.

The next part looks at what changed in *how* future problems get approached, based directly on what R8 exposed about the difference between patching and actually understanding the problem first.
