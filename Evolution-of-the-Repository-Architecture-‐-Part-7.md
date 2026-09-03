# Part 7 --- Context-First Semantic Restructuring Method

## 1. Introduction

During R8, the repository encountered a type of problem that appears
often in complex software systems:

A visible technical issue was hiding a deeper architectural question.

The original problem looked like:

    A retrieval provider failed.

The immediate reaction could have been:

    Add retry logic.
    Add fallback.
    Modify retrieval code.

However, the deeper question was:

    What does this event mean inside the whole system?

This difference separates local fixes from architectural solutions.

The context-first method developed from this experience.

It does not mean that every problem requires a large redesign.

It means that before changing architecture, the meaning of the problem
should be understood.

------------------------------------------------------------------------

# 2. The Main Idea

The central principle is:

> Solve the meaning problem before solving the implementation problem.

A typical implementation-first approach:

``` mermaid
flowchart TD

A[Requirement]

B[Find existing code]

C[Modify code]

D[Fix failures]


A --> B
B --> C
C --> D
```

A context-first approach:

``` mermaid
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

The second approach spends more time understanding before modifying.

This often reduces later corrections.

------------------------------------------------------------------------

# 3. Step 1 --- Describe the Problem Without Implementation Terms

The first mistake in complex systems is defining a problem too early in
terms of code.

Example:

Instead of:

    Add fallback to Semantic Scholar failure.

Start with:

    The research process receives incomplete acquisition information.

The first statement assumes a solution.

The second statement describes the situation.

------------------------------------------------------------------------

# 4. Step 2 --- Identify the Domain of the Problem

Many architecture problems happen because information crosses domains.

A useful first question:

> Which domain owns this information?

Example:

A provider failure belongs to:

    Retrieval domain

A claim confidence belongs to:

    Scientific reasoning domain

They may interact, but they are not the same.

``` mermaid
flowchart LR

A[Retrieval Domain]

B[Planning Domain]

C[Scientific Domain]


A --> B

B --> C

A -. no direct scientific authority .-> C
```

------------------------------------------------------------------------

# 5. Step 3 --- Identify Concepts Before Classes

A common mistake is starting with:

    Which Python file should change?

A better question:

    What concept is missing?

Example from R8:

Initial thought:

    Modify retrieval.

Discovery:

Missing concepts:

    ResearchPlanningSignal

    ResearchPlanningDecision

    AcquisitionRequest

    Execution Receipt

The architecture improved because the missing concepts became explicit.

------------------------------------------------------------------------

# 6. Step 4 --- Identify Ownership

Every concept should have an owner.

A useful question:

> Who has the authority to create, modify, or interpret this object?

Example:

  Object                    Owner
  ------------------------- ----------------------
  Evidence interpretation   Scientific reasoning
  Retrieval execution       Retrieval system
  Planning decision         Planning layer
  Lifecycle transition      Lifecycle system

Problems appear when ownership becomes unclear.

Example:

    Retrieval failure
            ↓
    Scientific confidence change

The retrieval layer would accidentally control scientific meaning.

------------------------------------------------------------------------

# 7. Step 5 --- Define the Boundary

Once ownership is clear, define what crosses the boundary.

The important question:

> What information does the receiving domain actually need?

Not:

> How do we copy everything?

Example:

Retrieval system:

    provider
    network status
    response details
    query execution data
    timing

Planning system:

    provider limitation occurred

The translation:

``` mermaid
flowchart LR

A[Retrieval Information]

B[Translation Boundary]

C[Planning Information]


A --> B
B --> C
```

------------------------------------------------------------------------

# 8. Step 6 --- Use Controlled Lossy Translation

Lossy translation sounds negative, but uncontrolled completeness can be
worse.

A complete copy can introduce:

-   unwanted coupling;
-   unclear ownership;
-   accidental authority.

The goal is:

    Preserve required meaning.

    Discard unnecessary implementation detail.

A translation should answer:

    What must survive this boundary?

------------------------------------------------------------------------

# 9. Step 7 --- Record What Is Not Transferred

A mature translation boundary should describe limitations.

Example:

A request contains:

    provider_preference = X

but the execution layer cannot support provider selection.

Incorrect:

    Provider preference applied.

Correct:

    Provider preference requested but unsupported.

This prevents false assumptions.

------------------------------------------------------------------------

# 10. Step 8 --- Audit the Invariants, Not the Wording

R8 exposed a weakness in early audit design.

A fragile audit:

``` python
if "exact sentence" not found:
    fail
```

A better audit:

``` python
if architectural invariant is not satisfied:
    fail
```

The difference:

``` mermaid
flowchart TD

A[Architecture Rule]

B[Possible expressions]

C[Semantic Check]


A --> B
B --> C
```

Audits should verify meaning.

------------------------------------------------------------------------

# 11. Step 9 --- Classify Failures Before Changing Anything

Every failure should be investigated.

Possible categories:

``` mermaid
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

The response differs.

## Architecture problem

Example:

    No object represents execution provenance.

Action:

Create a new boundary.

------------------------------------------------------------------------

## Implementation problem

Example:

    Translator creates incorrect output.

Action:

Fix implementation.

------------------------------------------------------------------------

## Audit problem

Example:

    Contract is correct but checker cannot recognize it.

Action:

Fix audit.

------------------------------------------------------------------------

# 12. When This Method Should Be Used

This method is especially useful when:

-   multiple subsystems are involved;
-   the same words have different meanings;
-   a new feature touches existing architecture;
-   provenance matters;
-   future maintenance is expected.

It may be unnecessary for:

-   simple bugs;
-   isolated UI changes;
-   straightforward calculations.

The method is for ambiguity, not for every change.

------------------------------------------------------------------------

# 13. Connection to Existing Engineering Ideas

This approach relates to several established concepts.

## Domain-Driven Design

A system may contain multiple models that use similar terms differently.

Example:

    priority

can mean:

-   scientific priority;
-   execution priority;
-   retrieval priority.

Context determines meaning.

------------------------------------------------------------------------

## Anti-Corruption Layers

When two domains communicate, translation prevents one domain from
controlling another.

Example:

    AcquisitionRequest

    through

    AcquisitionAdapter

    to

    Legacy Retrieval Interface

------------------------------------------------------------------------

## Architecture Decision Records

Important decisions should be recorded because future developers need to
know:

-   why a boundary exists;
-   what alternatives were rejected;
-   what assumptions were made.

------------------------------------------------------------------------

# 14. Applying the Method to Future Repository Work

The recommended workflow becomes:

``` mermaid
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

This is the process learned from R8.

------------------------------------------------------------------------

# References and Further Reading

## Domain-Driven Design

Evans, Eric.

*Domain-Driven Design: Tackling Complexity in the Heart of Software.*

Addison-Wesley, 2003.

------------------------------------------------------------------------

## Clean Architecture

Martin, Robert C.

*Clean Architecture: A Craftsman's Guide to Software Structure and
Design.*

Prentice Hall, 2017.

------------------------------------------------------------------------

## Architecture Decision Records

Nygard, Michael.

"Documenting Architecture Decisions."

https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions

------------------------------------------------------------------------

## Thinking in Systems

Meadows, Donella H.

*Thinking in Systems: A Primer.*

Chelsea Green Publishing, 2008.

------------------------------------------------------------------------

# Summary

The context-first method is not a promise that problems disappear.

It is a way to reduce unnecessary changes by asking better questions
before implementation.

The main sequence is:

    Understand meaning.

    Find ownership.

    Define boundaries.

    Translate explicitly.

    Implement carefully.

    Audit the architecture.

This method became one of the most reusable outcomes of the R8 work.
