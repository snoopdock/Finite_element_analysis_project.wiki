# Part 4 — The Semantic Scholar Problem and the Origin of R8

## 1. Introduction

R8 wasn't planned as the next scheduled expansion of the architecture. It showed up because an ordinary implementation problem turned out to be hiding a much bigger design question underneath it.

The practical trigger was retrieval providers — specifically, what happens when an external provider fails outright, becomes temporarily unavailable, or returns results that are incomplete. On the surface, this looks like a completely standard engineering problem:

```
Provider failure
        ↓
Retry
        ↓
Try another provider
```

That's a perfectly normal thing to build. But while reviewing the architecture around this, a more interesting question came up:

> What does a retrieval failure actually *mean* inside a system that's supposed to be reasoning about science?

The answer turned out to be less obvious than it first looked. A retrieval failure is information about the research process. It is not, by itself, information about science. That distinction is the whole foundation R8 is built on.

------------------------------------------------------------------------

## 2. The original situation: a retrieval provider problem

Any research system that depends on external services — academic search engines, indexing services, APIs, databases — is going to run into failures sooner or later, for reasons that have nothing to do with the underlying science: temporary outages, rate limiting, network issues, incomplete indexing on the provider's side, or a query that just doesn't match how the provider expects things to be phrased.

Take "Semantic Scholar request fails" as the concrete example. There are two very different ways you could read that:

**Interpretation A — operational:** the provider couldn't complete the request.

**Interpretation B — scientific:** the literature doesn't support the topic.

These two readings are not close to each other. Only the first one is actually justified by what happened — a failed API call. The second one is a leap that the data doesn't support at all.

------------------------------------------------------------------------

## 3. The shortcut that had to be avoided

Before R8 existed, it would have been fairly easy to accidentally wire things up like this:

```mermaid
flowchart TD

A[Retrieval Failure]

B[Scientific Evidence Problem]

C[Lower Confidence]

D[Change Scientific State]


A --> B
B --> C
C --> D
```

The problem with this chain is the missing reasoning step between the first box and the second. A failed retrieval attempt doesn't prove that literature is lacking, that evidence is weak, that claims are wrong, or that there's genuine scientific disagreement. It's entirely possible for "provider unavailable" to happen at the exact same time as "100 relevant papers exist and are just temporarily unreachable." The failure tells you something went wrong with the *acquisition process* — nothing more.

------------------------------------------------------------------------

## 4. The question that actually created R8

Once that distinction was clear, the real architectural question became:

> How can the system use information about its own research process without confusing that information with actual scientific knowledge?

```mermaid
flowchart LR

A[Research Process]

B[Scientific Reasoning]


A --> C[Operational Information]

B --> D[Scientific Information]


C -. must not directly become .-> D
```

What was needed wasn't a way to block the connection entirely — operational information genuinely can be useful for planning future research — but a *controlled* path between the two, not a direct one.

------------------------------------------------------------------------

## 5. Why "attention" entered the picture

R7 (covered in the previous part) had already introduced the idea that some process situations deserve to be noticed — a provider repeatedly failing, for instance. But noticing something happening is not the same as deciding what it means. That gap is what the concept of attention is for.

```mermaid
flowchart TD

A[Process Event]

B[Attention Proposal]

C[Evaluation]


A --> B
B --> C
```

The key thing an attention proposal says is: "something happened that might be worth considering." It deliberately does *not* say: "this is scientifically important." Those are different claims, and only one of them is justified by a process event on its own.

------------------------------------------------------------------------

## 6. The first real boundary: attention is not scientific attention

Another tempting shortcut would have been to connect these two directly:

```mermaid
flowchart TD

A[AttentionProposal]

B[ScientificAttention]

A --> B
```

That mixes two meanings that need to stay apart. A retrieval problem might reasonably deserve operational attention without deserving any scientific priority at all. So R8 introduced an intermediate step instead of a direct link:

```mermaid
flowchart TD

A[Retrieval Event]

B[Attention Proposal]

C[Research Planning Signal]

D[Scientific Planning Evaluation]


A --> B
B --> C
C --> D
```

The translation step in the middle matters because information genuinely changes meaning as it moves between domains — you can't just pass the same object through and assume it still means the same thing on the other side.

------------------------------------------------------------------------

## 7. R8.0 — establishing what's actually allowed

The very first R8 decision wasn't an implementation choice at all — it was a decision about permissions: what's allowed to influence what.

The rule that was settled on:

Retrieval conditions are allowed to feed into research planning *consideration*. They are not allowed to make scientific truth judgments.

A handful of direct paths were explicitly ruled out:

```text
RetrievalEvent → ScientificAttention

AttentionProposal → EvidenceStrength

AttentionProposal → EpistemicState

AttentionProposal → Ranking

AttentionProposal → Convergence
```

None of these were rejected because they'd be technically hard to build. They were rejected because they mix concepts that belong to different domains — evidence strength and epistemic state are scientific concepts, and a retrieval event has no business deciding them.

------------------------------------------------------------------------

## 8. R8.1 and R8.2 — building an actual planning signal

**The question.** Once the boundary existed, the next problem was practical: how should retrieval information actually get *into* planning, given that it's not allowed to go in directly?

The easy-but-wrong answer would have been to just copy the AttentionProposal object into the planning layer wholesale. Instead, the decision was to translate — carry over only what planning actually needs.

**Lossy translation.** This is a term worth being precise about, because "lossy" sounds like a downside but here it's the whole point. It doesn't mean careless or sloppy translation — it means the target domain doesn't need every detail the source domain has.

For example, a retrieval event might contain the provider name, network details, response metadata, timing information, and full query execution details. A planning signal, on the other hand, might only need to know: "a provider limitation occurred." Everything else stays where it came from, owned by the retrieval side, and doesn't need to travel any further.

------------------------------------------------------------------------

## 9. Why lossy translation turned out to matter

A common instinct in system design is to assume more copied information automatically means a better, more complete architecture. In practice, copying everything tends to create problems instead:

```mermaid
flowchart TD

A[Retrieval Object]

B[Scientific Object]


A -->|copy everything| B

B --> C[Meaning confusion]
```

A cleaner approach puts an explicit translation step in between, rather than a straight copy:

```mermaid
flowchart TD

A[Retrieval Object]

B[Explicit Translation]

C[Planning Object]


A --> B
B --> C
```

The translation step is where you decide, deliberately, what actually crosses the boundary — instead of letting everything cross by default and hoping nobody misuses the extra fields later.

------------------------------------------------------------------------

## 10. R8.3 and R8.4 — planning without execution authority

Another important decision: a planning system shouldn't automatically go and *do* things just because it decided something was worth considering.

```mermaid
flowchart LR

A[ResearchPlanningSignal]

B[ResearchPlanningDecision]

C[Acquisition Request]

D[Retrieval Execution]


A --> B
B --> C
C --> D
```

Each of these steps has a distinct job. Planning answers "what should be considered?" Execution answers "what should actually be performed?" Scientific reasoning answers a separate question again: "what does the result mean?" Keeping those three questions in three different places, rather than letting one component answer all of them, is what prevents the whole chain from collapsing back into the shortcut this section started by rejecting.

------------------------------------------------------------------------

## 11. R8.5–R8.7 — finding the missing acquisition boundary

While planning this out, another gap became visible. The repository already had a way to actually run a retrieval:

```
List[str]
        ↓
retrieve_evidence_parallel()
```

But a plain list of query strings isn't a planning abstraction — it can't explain why the query exists, who asked for it, what planning decision produced it, or what constraints apply to it. So another boundary was needed to carry that context along:

```mermaid
flowchart TD

A[ResearchPlanningDecision]

B[AcquisitionRequest]

C[AcquisitionAdapter]

D[Retrieval Execution]

E[Evidence Records]


A --> B
B --> C
C --> D
D --> E
```

------------------------------------------------------------------------

## 12. The bigger lesson from what started as a small provider bug

What began as "a provider failed" turned into a much broader question: how should a complex system reason about information *about itself*, without letting that information quietly take on authority it hasn't earned?

The answer that emerged was that different types of information need different owners:

```mermaid
flowchart LR

A[Scientific Domain]

B[Process Domain]

C[Planning Domain]

A --- B
B --- C
```

And communication between those owners needs to go through an explicit translation step every time — never a direct, implicit copy.

------------------------------------------------------------------------

## 13. What we observed vs. what the literature says

**What we actually ran into:** the Semantic Scholar / provider issue made it obvious that retrieval failures, scientific uncertainty, and research priorities were related concepts, but not the same concept — and the architecture needed an actual boundary between them, not just a convention everyone was supposed to remember.

**Where this connects to existing ideas:** this is a specific instance of a pattern that shows up constantly in software architecture — the same-looking information meaning different things in different contexts. It connects to bounded contexts in Domain-Driven Design, anti-corruption layers, provenance tracking, and event-based system design generally.

**Further reading:**
- Evans, Eric. *Domain-Driven Design: Tackling Complexity in the Heart of Software.* Addison-Wesley, 2003. https://www.domainlanguage.com/ddd/
- Evans, Eric — on anti-corruption layers specifically, as a way to keep one domain model from corrupting another.
- Fowler, Martin. "Event Sourcing." https://martinfowler.com/eaaDev/EventSourcing.html
- Nygard, Michael. "Documenting Architecture Decisions." https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions

------------------------------------------------------------------------

## Summary

R8 started life as a retrieval problem, but the fix that mattered wasn't another retry mechanism — it was recognizing that operational knowledge and scientific knowledge needed to stay separated, with a deliberate, explicit path between them:

```
Retrieval Event
        ↓
Attention Proposal
        ↓
Research Planning Signal
        ↓
Research Planning Decision
        ↓
Acquisition Request
        ↓
Execution
```

The lesson worth carrying forward: information needs to be accurate, but it also needs to stay in the right context. Getting the facts right doesn't help if the facts end up being interpreted by the wrong part of the system.

The next part goes through how R8 itself unfolded in detail — the smaller decisions (R8.0 through R8.7) that built up to this chain, and what each one was actually responding to.
