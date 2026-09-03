# Part 10 --- Why Semantics, Boundaries, and Contracts Became Important

## 1. Introduction

The concepts of semantics, boundaries, and contracts were not added to
the repository because they were popular software architecture terms.
They became necessary because the repository reached situations where
the code could function while the meaning of the system became unclear.

The early development focus was mainly capability:

``` text
retrieve information
        ↓
analyze information
        ↓
compare knowledge
        ↓
store results
```

As the repository grew, deeper questions appeared:

``` text
Who owns this information?

What does this object mean?

Which component can modify this state?

Where should this responsibility stop?
```

These questions led to three important concepts:

-   semantics: the meaning of an object or action;
-   boundaries: separation of responsibility between components;
-   contracts: explicit rules that define communication between
    components.

------------------------------------------------------------------------

# 2. Similar Words Can Hide Different Concepts

One important source of complexity was that the same word could
represent different meanings.

Example:

``` text
priority
```

could mean:

``` mermaid
flowchart TD

A[Priority]

A --> B[Scientific Priority]
A --> C[Execution Priority]
A --> D[Retrieval Priority]

B --> E[Scientific reasoning]
C --> F[Process control]
D --> G[Acquisition system]
```

The problem was not the word itself.

The problem appeared when one meaning controlled another domain.

------------------------------------------------------------------------

# 3. Why Semantics Became Important

A field name does not automatically define meaning.

Example:

``` yaml
confidence: 0.8
```

Questions immediately appear:

    Confidence in what?

It could represent:

-   confidence in a scientific claim;
-   confidence in retrieved information;
-   confidence in execution;
-   confidence in a prediction.

These are different concepts.

The repository therefore moved toward the idea that objects should
represent meanings, not only store values.

------------------------------------------------------------------------

# 4. Why Boundaries Became Necessary

The strongest example appeared during R8.

The initial problem appeared as:

    A provider fails.

A local solution might be:

    add retry
    add fallback
    modify retrieval

However, the deeper question was:

    What does this event mean?

A retrieval failure may represent:

``` mermaid
flowchart LR

A[Retrieval Failure]

A --> B[Operational Domain]
A --> C[Scientific Domain]

B --> D[Provider unavailable]
B --> E[Rate limit]

C --> F[Insufficient evidence]
C --> G[Conflicting claims]
```

These domains interact, but they should not become the same.

------------------------------------------------------------------------

# 5. R8 and the Need for Explicit Boundaries

The R8 work showed that retrieval problems required their own process
representation.

The architecture moved toward:

``` mermaid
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

Each stage has a different responsibility.

A retrieval system can know:

    provider unavailable

but it should not directly decide:

    scientific confidence changed

------------------------------------------------------------------------

# 6. Why Contracts Became Necessary

An object existing in code is not enough.

A contract answers:

    Who creates it?

    What does it represent?

    What fields are allowed?

    What fields are forbidden?

    What does it not mean?

For example:

    AcquisitionRequest

means:

    request for acquisition work

It does not mean:

    scientific conclusion
    evidence evaluation
    lifecycle command

------------------------------------------------------------------------

# 7. Contracts Prevent Meaning Drift

Software evolves.

Without explicit rules, concepts can slowly change.

Example:

Initial:

    priority = execution order

Later:

    priority = scientific importance

The code may still work, but the architecture has become ambiguous.

Contracts help preserve intended meaning.

------------------------------------------------------------------------

# 8. Implementation Is Not Automatically Architecture

R8.7.4 introduced an important process improvement.

The safer sequence became:

``` mermaid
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

Later, an additional checkpoint was added:

``` mermaid
flowchart LR

A[Contract]

B[Implementation Boundary Decision]

C[Implementation]

D[Audit]


A --> B
B --> C
C --> D
```

This prevents hidden implementation decisions from silently becoming
architecture.

------------------------------------------------------------------------

# 9. Lossy Translation and Semantic Preservation

R8 also showed that transferring all information is not always correct.

A newer semantic object may contain:

    query scope
    provider preferences
    constraints
    priority
    provenance

while an older system may only accept:

``` python
List[str]
```

The solution is an explicit translation layer:

``` mermaid
flowchart LR

A[Acquisition Request]

B[Semantic Projection]

C[Legacy Representation]

D[Retrieval]


A --> B
B --> C
C --> D
```

The rule:

    Representation can be incomplete.

    Meaning should not be falsely represented.

Unsupported translation should be visible.

------------------------------------------------------------------------

# 10. Lessons From Audit Failures

R8 also showed that audits can fail for different reasons.

Possible causes:

    Architecture is wrong.

    Implementation is wrong.

    Audit does not understand the architecture.

A better model:

``` mermaid
flowchart TD

A[Architecture Rule]

B[Semantic Representation]

C[Audit Check]


A --> B
B --> C
```

rather than:

    Architecture rule
            ↓
    exact sentence matching

------------------------------------------------------------------------

# 11. General Method Learned From R8

The repository gradually developed this workflow:

``` text
Understand the problem.

Identify the meaning.

Find ownership.

Define boundaries.

Write contracts.

Implement.

Audit.
```

This method is especially useful when:

-   multiple systems interact;
-   terminology overlaps;
-   provenance matters;
-   future restructuring is expected.

------------------------------------------------------------------------

# 12. Future Importance

These concepts will become increasingly important for future repository
areas:

-   scientific reasoning;
-   ontology;
-   epistemology;
-   provenance;
-   architecture memory;
-   automatic timeline generation.

The main questions remain:

    What does this represent?

    Who owns it?

    Where can it move?

    Where must it stop?

------------------------------------------------------------------------

# References and Further Reading

## Domain-Driven Design

Eric Evans.

*Domain-Driven Design: Tackling Complexity in the Heart of Software.*

Addison-Wesley, 2003.

## Clean Architecture

Robert C. Martin.

*Clean Architecture: A Craftsman's Guide to Software Structure and
Design.*

Prentice Hall, 2017.

## Architecture Decision Records

Michael Nygard.

"Documenting Architecture Decisions."

https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions

## Design by Contract

Bertrand Meyer.

*Object-Oriented Software Construction.*

Prentice Hall.

## Provenance

W3C PROV Data Model.

https://www.w3.org/TR/prov-dm/

## Thinking in Systems

Donella Meadows.

*Thinking in Systems: A Primer.*

Chelsea Green Publishing, 2008.

------------------------------------------------------------------------

# Summary

The importance of semantics, boundaries, and contracts emerged because
the repository reached a point where adding features was not enough.

A system can work technically while becoming conceptually incorrect.

Semantics protects meaning.

Boundaries protect responsibility.

Contracts protect communication between components.
