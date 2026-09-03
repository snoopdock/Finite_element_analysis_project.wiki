# Part 6 --- Lessons Learned From R8: Moving From Patching Toward Context-First Problem Solving

## 1. Introduction

One of the most valuable outcomes of R8 was not only the new
architecture.

The more important result was discovering a better way to approach
complex changes.

During R8, several situations appeared where the first visible problem
was not the real problem.

Examples:

-   a failing audit did not always mean the contract was wrong;
-   an existing component was not always the correct place for new
    functionality;
-   adding more fields was not always better;
-   copying information between domains could create hidden problems.

These experiences led to a more general question:

> How can architectural problems be solved by understanding their
> meaning first, instead of repeatedly applying local fixes?

------------------------------------------------------------------------

# 2. The Problem With Patch-Driven Development

A common development pattern is:

``` mermaid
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

This approach is sometimes necessary for urgent bugs.

However, for architecture, it can create problems.

A patch usually answers:

    How do we make this case work?

but architecture requires asking:

    Why does this case exist?

------------------------------------------------------------------------

# 3. Example From R8: Audit Failures

During R8.7.2, the acquisition adapter contract audit initially failed.

The first reaction could have been:

    Make the contract wording match the audit.

That would have been the wrong approach.

The correct investigation was:

    Why did the audit fail?

Two possibilities existed:

``` mermaid
flowchart TD

A[Audit Failure]

B[Contract missing requirement]

C[Audit cannot recognize existing requirement]


A --> B
A --> C
```

Only after determining the cause should a change be made.

In this case, the problem was mainly the audit implementation.

The contract already expressed the required architecture.

The fix belonged in the audit, not the architecture.

------------------------------------------------------------------------

# 4. The New Failure Classification Rule

A useful rule emerged:

Every failure should first be classified.

``` mermaid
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

The response depends on the category.

## Architecture gap

Example:

    No object exists to represent acquisition execution provenance.

Solution:

    Create a new boundary or concept.

------------------------------------------------------------------------

## Implementation defect

Example:

    Translator creates incorrect output.

Solution:

    Fix implementation.

------------------------------------------------------------------------

## Audit recognition problem

Example:

    Contract contains the rule, but audit searches the wrong wording.

Solution:

    Improve audit logic.

------------------------------------------------------------------------

# 5. The Context-First Method

The main lesson from R8 was:

Do not begin with code.

Begin with meaning.

The improved process:

``` mermaid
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

# 6. Step 1 --- Understand the Context

The first question should be:

> What kind of problem is this?

For example:

Semantic Scholar failure.

Possible interpretations:

    A provider problem

or:

    A scientific evidence problem

The context determines the answer.

R8 showed that the correct interpretation was:

    A retrieval process problem.

------------------------------------------------------------------------

# 7. Step 2 --- Identify Concepts

Before creating code, identify the objects involved.

Example:

The early temptation:

    AttentionProposal
            ↓
    ScientificAttention

The problem:

These objects represent different meanings.

The better model:

    AttentionProposal

    ResearchPlanningSignal

    ScientificAttention

Each has its own role.

------------------------------------------------------------------------

# 8. Step 3 --- Find Ownership

A recurring R8 question was:

> Which existing component owns this responsibility?

Examples:

## CorrectionPlanner

Owns:

    Scientific verification feedback

Does not own:

    Provider failure planning

------------------------------------------------------------------------

## GapDetector

Owns:

    Missing scientific topics

Does not own:

    Acquisition problems

------------------------------------------------------------------------

## phase_research

Owns:

    Retrieval execution

Does not own:

    Planning decisions

------------------------------------------------------------------------

# 9. Step 4 --- Define Boundaries Before Integration

A common mistake is:

    Find existing component

    ↓

    Force new behavior into it

A better approach:

    Understand responsibility

    ↓

    Decide whether the component truly owns the problem

If not:

Create a boundary.

Example:

``` mermaid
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

# 10. Step 5 --- Prefer Semantic Fidelity Over Data Completeness

One of the strongest lessons from R8 was the idea of controlled lossy
translation.

A common assumption:

    Preserve everything = better design

But this can create coupling.

Example:

A retrieval system knows:

    provider timeout
    HTTP status
    retry count
    network details

A planning system may only need:

    provider access limitation occurred

The correct design:

``` mermaid
flowchart LR

A[Source Domain]

B[Translation Boundary]

C[Target Domain]


A --> B
B --> C
```

The translation should preserve meaning, not every field.

------------------------------------------------------------------------

# 11. Step 6 --- Record What Is Lost

Lossy translation requires honesty.

The system should know:

    This information was not transferred.

It should not pretend:

    This information was preserved.

Example:

Unsupported constraint:

Bad:

    Constraint applied

when it was ignored.

Good:

    Constraint requested but unsupported.

------------------------------------------------------------------------

# 12. How This Changes Future Repository Work

Before R8:

A new problem might lead to:

    Modify existing code

    ↓

    Run tests

    ↓

    Fix failures

After R8:

The preferred approach becomes:

``` mermaid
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

------------------------------------------------------------------------

# 13. Relationship to Existing Engineering Ideas

The lessons from R8 connect with established software engineering ideas.

## Domain-Driven Design

Different areas of a system may use similar words with different
meanings.

Example:

    priority

can mean:

-   scientific priority;
-   execution priority;
-   retrieval priority.

The context determines meaning.

------------------------------------------------------------------------

## Clean Architecture

Responsibilities should remain separated.

A retrieval layer should not decide scientific meaning.

A scientific reasoning layer should not manage network failures.

------------------------------------------------------------------------

## Anti-Corruption Layers

When two domains communicate, translation should be explicit.

This is exactly what happened with:

    ResearchPlanningSignal

and later:

    AcquisitionAdapter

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

## Systems Thinking

Meadows, Donella H.

*Thinking in Systems: A Primer.*

Chelsea Green Publishing, 2008.

------------------------------------------------------------------------

# Summary

The most reusable lesson from R8 is not a specific class or contract.

It is a method:

    Understand before modifying.

    Separate meanings before connecting components.

    Create boundaries before integrations.

    Audit architecture, not only code.

R8 turned a specific provider problem into a broader improvement in how
future architectural decisions can be approached.
