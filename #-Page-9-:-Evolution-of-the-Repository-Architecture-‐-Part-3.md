# Part 3 — Process Awareness Evolution (R6–R7)

## 1. The system started generating its own information

The early stages of the repository, covered in the previous part, focused entirely on scientific information: papers, claims, evidence, perspectives, scientific interpretation. That was the whole world the system dealt with.

But as the research pipeline got more complex, a different kind of information started showing up — one that had nothing to do with science at all. The system itself began producing meaningful events during its own operation. A few examples:

- a provider couldn't be reached;
- a query came back with no results;
- a retrieval attempt succeeded, but only partially;
- a workflow step needed someone to review it before continuing;
- a process got interrupted and needed to pick back up later.

None of these are scientific claims. They describe the condition of the research *process itself* — what was happening while the system was trying to find things out, not what was found.

This created a real split that hadn't existed before:

```mermaid
flowchart TD

A[Scientific Domain]

B[Process Domain]


A --> C[Claims]
A --> D[Evidence]
A --> E[Scientific Interpretation]


B --> F[Retrieval Events]
B --> G[Workflow State]
B --> H[Operational Conditions]
```

So the repository needed to be able to answer two genuinely different questions, and keep the answers from bleeding into each other: "what do we know?" and "what happened while we were trying to find out?"

**Further reading:** Fowler, Martin. "Event Sourcing." https://martinfowler.com/eaaDev/EventSourcing.html — a good general reference for treating operational history as its own first-class thing rather than folding it into whatever data model happens to be closest.

------------------------------------------------------------------------

## 2. R6 — Retrieval history and process memory

**The problem.** A lot of retrieval systems treat searching as something temporary — you search, you get results, and then the search itself is forgotten:

```
Query
 |
 v
Results
 |
 v
Done
```

That's fine for a lot of use cases, but scientific workflows need actual memory of what was tried. Consider two situations that look identical if all you store is the final outcome:

A search comes back empty because the query was badly worded, because the provider was temporarily down, because the provider doesn't index that particular topic, or because the topic genuinely doesn't have much published literature yet. If the only thing recorded is "no papers found," all four of these collapse into the same message — even though they mean completely different things and call for completely different next steps.

**What the system needed to remember.** What was searched, when it was searched, which provider handled it, what actually happened, and what came back (if anything). This pushed the architecture toward treating a retrieval attempt as something with its own record, rather than a one-off action that leaves no trace:

```mermaid
flowchart LR

A[Retrieval Attempt]

B[Execution Information]

C[Retrieved Results]

D[Future Decisions]


A --> B
A --> C
B --> D
C --> D
```

**Further reading:** on the general practice of keeping historical process state rather than overwriting it, see Fowler, Martin. "Event Sourcing." https://martinfowler.com/eaaDev/EventSourcing.html

------------------------------------------------------------------------

## 3. A retrieval outcome is not a scientific conclusion

Probably the single most important lesson from R6 is this: a retrieval outcome describes the search process. It does not, on its own, describe scientific reality.

Take the example of "Semantic Scholar unavailable." What that actually means is:

> The acquisition process ran into a limitation.

What it does **not** mean:

- that the literature on the topic doesn't exist;
- that the claim in question lacks support;
- that confidence in a claim should go down.

None of those follow from a provider being unreachable. The distinction is worth drawing explicitly, because it's easy to accidentally skip it:

```mermaid
flowchart TD

A[Retrieval Outcome]

B[Process Information]

C[Scientific Interpretation]


A --> B

A -. incorrect direct assumption .-> C
```

That dotted arrow — treating a retrieval outcome as if it directly told you something scientific — is exactly the shortcut that later became a central problem R8 was built to solve.

------------------------------------------------------------------------

## 4. Why retrieval history needed its own identity

Once history started to matter, another question came up:

> How should individual process occurrences actually be represented?

A single rolled-up summary usually isn't enough. If all you're told is "search performed today: failed," you can't answer basic follow-up questions: was this the first attempt or a retry? Did switching providers eventually work? Did the system change its approach along the way?

This pushed toward giving each process occurrence its own identity, rather than overwriting a single "last known status" field:

```mermaid
flowchart TD

A[Research Activity]

B[Retrieval Attempt 1]

C[Retrieval Attempt 2]

D[Retrieval Attempt 3]


A --> B
A --> C
A --> D
```

Each attempt can carry its own timestamp, status, context, and outcome. This idea turns out to matter a lot more later, once R8 introduces the concept of execution provenance — being able to say exactly which acquisition attempt caused a given piece of evidence to show up.

------------------------------------------------------------------------

## 5. R7 — Attention and lifecycle management

**The problem.** Retrieval history tells you what happened. It doesn't tell you what the system should *do* about it. Take a case like "provider repeatedly fails" — the system probably needs to notice that pattern, but noticing something and deciding what it means scientifically are two very different steps. This gap is what created the need for something like an attention mechanism.

------------------------------------------------------------------------

## 6. Attention doesn't mean scientific importance

The word "attention" is a bit of a trap here, because in everyday use, "this deserves attention" usually just means "this is important." But in a research system, importance splits into different kinds depending on context.

Operational attention looks like: "provider unavailable — investigate the process issue."

Scientific attention looks like: "this claim needs deeper analysis."

These are not interchangeable, and treating them as the same thing is exactly the kind of mistake that causes a retrieval hiccup to accidentally get treated as a scientific red flag. So the repository kept them separate:

```mermaid
flowchart TD

A[Process Event]

B[Attention Proposal]

C[Scientific Interpretation]


A --> B

B -. requires separate evaluation .-> C
```

------------------------------------------------------------------------

## 7. Lifecycle management

Noticing something wasn't enough on its own — the system also needed a controlled way to move an issue through states. An issue might start out as "identified," move to "under review," and eventually reach "resolved" (or get reopened if it turns out the fix didn't hold).

```mermaid
stateDiagram-v2

[*] --> Identified

Identified --> Reviewed

Reviewed --> Resolved

Reviewed --> Reopened

Resolved --> [*]
```

The key point: a lifecycle state describes where the *process* stands. It says nothing about whether a scientific claim is true or false — those are tracked separately.

**Further reading:** Harel, David. "Statecharts: A Visual Formalism for Complex Systems." *Science of Computer Programming*, 1987 — the classic reference for explicit states and controlled transitions, which is essentially what this lifecycle model is doing in miniature.

------------------------------------------------------------------------

## 8. The boundary R7 established

By the end of R7, the repository had two genuinely separate kinds of state.

**Scientific state** covers things like confidence, evidence relationships, and claim interpretation.

**Process state** covers things like retrieval status, lifecycle status, and workflow progress.

```mermaid
flowchart LR

A[Process State]

B[Scientific State]


A -. must not directly modify .-> B
```

This boundary is the foundation everything in R8 is built on. Without it, a retrieval failure could quietly turn into lower scientific confidence somewhere downstream — which would be flat-out wrong, since a failed retrieval attempt tells you nothing reliable about whether the underlying science is solid.

------------------------------------------------------------------------

## 9. Why R7 had to come before R8

The Semantic Scholar / provider problem that eventually triggered R8 (covered in the next part) couldn't have been handled properly without R7 already in place.

Before R7 existed, "something went wrong during retrieval" had no proper place to live in the system — it would have had to either get silently ignored or get shoved into whatever field was closest, which usually meant the scientific side.

After R7, "something happened in the research process" could be represented on its own terms, with its own identity and its own lifecycle.

That set up the actual question that leads into R8:

> If a process event deserves attention, how can it influence future research planning without turning into a scientific conclusion along the way?

------------------------------------------------------------------------

## 10. What we observed vs. what the literature says

**What we actually ran into:** the repository needed separate representations for scientific meaning, process history, and workflow control, because the same words kept meaning different things depending on which of those three contexts you were in.

**Where this connects to existing ideas:** this maps fairly directly onto Domain-Driven Design's bounded contexts, event sourcing (treating process history as a sequence of events rather than overwritten state), workflow and state-machine modeling, and provenance systems generally.

**Further reading:**
- Evans, Eric. *Domain-Driven Design: Tackling Complexity in the Heart of Software.* Addison-Wesley, 2003. https://www.domainlanguage.com/ddd/
- Fowler, Martin. "Event Sourcing." https://martinfowler.com/eaaDev/EventSourcing.html
- Harel, David. "Statecharts: A Visual Formalism for Complex Systems." *Science of Computer Programming*, 1987.

------------------------------------------------------------------------

## Summary

R6 and R7 mark a real shift in what the repository was doing. It moved from purely understanding scientific information toward also understanding the process used to obtain and manage that information.

The central lesson carried forward from this part: process events are real information, but they are not automatically scientific knowledge, and treating them as such is a mistake even when it's tempting to take the shortcut.

That distinction is exactly the foundation the next part builds on — the Semantic Scholar problem, and how it became the origin of R8.
