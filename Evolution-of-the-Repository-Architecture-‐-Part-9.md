# Evolution of the Repository Architecture

# Part 9 --- Automatic Architecture Timeline and Decision Map System (Future Proposal)

## 1. Introduction

During R8, one important difficulty became visible:

The repository contained many valuable decisions, but understanding
their history required manually connecting:

-   discussions;
-   commits;
-   contracts;
-   audit scripts;
-   implementation changes;
-   design decisions.

Git provides a history of code changes.

However, architecture requires a history of **reasons and meanings**.

A commit can tell us:

    File changed.
    Lines added.
    Lines removed.

But architecture questions are different:

    Why was this change needed?

    What problem was it solving?

    What alternatives were rejected?

    What rule should future developers preserve?

This motivates a possible future project:

> Build an automatic architecture timeline and decision map that
> connects repository changes with their architectural meaning.

This is not intended to replace engineering judgment. It is intended to
preserve and organize architectural memory.

------------------------------------------------------------------------

# 2. The Difference Between Git History and Architecture History

## Git history

Git answers:

    What changed?

Example:

    commit 3370a90

    modified:

    analysis/research_planning_decision.py

Useful, but incomplete.

------------------------------------------------------------------------

## Architecture history

Architecture history answers:

    Why did it change?

Example:

    Problem:

    Provider failures were being confused with scientific uncertainty.


    Decision:

    Create a bounded research planning evaluator.


    Implementation:

    research_planning_decision.py


    Validation:

    20 tests + architecture audit.


    Lesson:

    Process state should not directly modify scientific state.

The difference:

``` mermaid
flowchart LR

A[Git History]

B[Architecture History]


A --> C[Code Changes]

B --> D[Problems]
B --> E[Decisions]
B --> F[Tradeoffs]
B --> G[Lessons]
```

------------------------------------------------------------------------

# 3. The Concept of Architecture Memory

A mature repository does not only store code.

It stores reasoning.

A possible architecture memory model:

``` mermaid
flowchart TD

P[Problem]

D[Architecture Decision]

C[Commit]

F[Files Changed]

A[Audit/Test]

L[Lesson Learned]


P --> D
D --> C
C --> F
C --> A
A --> L
L --> D
```

This creates a connected history:

    Problem
       ↓
    Decision
       ↓
    Implementation
       ↓
    Validation
       ↓
    Lesson

------------------------------------------------------------------------

# 4. Why Automatic Generation Is Useful

Manually creating architecture timelines has problems:

-   it is slow;
-   information is forgotten;
-   relationships are missed;
-   older decisions become difficult to discover.

Automation can help collect:

-   commit metadata;
-   changed files;
-   decision documents;
-   contracts;
-   audit results.

The goal is not:

    AI decides architecture.

The goal is:

    AI helps recover and organize architecture knowledge.

------------------------------------------------------------------------

# 5. Possible Future Architecture

A future system could contain several extractors.

``` mermaid
flowchart LR

A[Git Repository]

B[Commit Extractor]

C[Decision Extractor]

D[Contract Extractor]

E[Audit Extractor]

F[Architecture Knowledge Graph]

G[Timeline Visualization]


A --> B
A --> C
A --> D
A --> E

B --> F
C --> F
D --> F
E --> F

F --> G
```

------------------------------------------------------------------------

# 6. Core Data Model

A simple first model could contain:

## Problem

``` yaml
problem_id:
description:
context:
date:
```

Example:

``` yaml
problem_id: R8-provider-failure
description: Retrieval failures were not separated from scientific uncertainty.
```

------------------------------------------------------------------------

## Architecture Decision

``` yaml
decision_id:
title:
rationale:
alternatives_rejected:
```

Example:

``` yaml
decision_id: R8.7.1.2
title: Acquisition execution provenance decision
```

------------------------------------------------------------------------

## Commit

``` yaml
commit_hash:
date:
author:
files_changed:
message:
```

------------------------------------------------------------------------

## Artifact

Represents:

-   contracts;
-   code;
-   tests;
-   audit scripts.

``` yaml
artifact_type:
path:
related_decision:
```

------------------------------------------------------------------------

## Audit

``` yaml
audit_name:
result:
checks:
```

------------------------------------------------------------------------

# 7. Python Example: Extracting Git History

A simple first version could use GitPython.

Install:

``` bash
pip install GitPython
```

Example:

``` python
from git import Repo

repo = Repo(".")

for commit in repo.iter_commits():
    print(commit.hexsha)
    print(commit.committed_datetime)
    print(commit.message)
```

This provides basic history.

------------------------------------------------------------------------

# 8. Extracting Changed Files

Architecture relationships require knowing what each commit modified.

Example:

``` python
from git import Repo

repo = Repo(".")

commit = repo.commit("HEAD")

for file_name in commit.stats.files:
    print(file_name)
```

Output example:

    analysis/research_planning_decision.py
    tests/test_research_planning_decision.py

------------------------------------------------------------------------

# 9. Creating Timeline Objects

The extracted information can become structured data.

Example:

``` python
timeline_event = {
    "commit": commit.hexsha,
    "date": str(commit.committed_datetime),
    "message": commit.message,
    "files": list(commit.stats.files.keys())
}
```

A timeline renderer can later consume these objects.

------------------------------------------------------------------------

# 10. Connecting Commits to Decisions

A common approach is using identifiers.

Example:

Commit message:

    R8.7.2 define AcquisitionRequest contract

The system searches:

    specs/decisions/

    R8.7.2*

and creates:

``` mermaid
flowchart LR

C[Commit]

D[R8.7.2 Decision]

F[Contract File]


C --> D
D --> F
```

------------------------------------------------------------------------

# 11. Moving From Timeline to Knowledge Graph

A timeline shows order.

A graph shows relationships.

Example:

``` mermaid
graph TD

Problem --> Decision

Decision --> Commit

Commit --> File

Decision --> Audit

Audit --> Lesson
```

A graph database could represent:

Nodes:

-   problems;
-   decisions;
-   commits;
-   files;
-   contracts;
-   audits.

Edges:

-   solved_by;
-   implemented_by;
-   validated_by;
-   depends_on.

------------------------------------------------------------------------

# 12. Important Concepts Behind This Project

## Architecture Decision Records (ADR)

ADRs preserve why decisions were made.

Without them:

    code survives
    reason disappears

Reference:

Michael Nygard.

"Documenting Architecture Decisions."

https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions

------------------------------------------------------------------------

## Event Sourcing

Event sourcing treats changes as meaningful historical events.

The concept is useful because architecture history is also a sequence of
decisions.

Reference:

Martin Fowler.

"Event Sourcing."

https://martinfowler.com/eaaDev/EventSourcing.html

------------------------------------------------------------------------

## Provenance Models

Provenance answers:

    Where did this information come from?

The same idea applies to architecture:

    Where did this design decision come from?

Reference:

W3C PROV Data Model.

https://www.w3.org/TR/prov-dm/

------------------------------------------------------------------------

## Knowledge Graphs

Knowledge graphs represent entities and relationships.

Useful for:

    Decision → Commit → File → Test

------------------------------------------------------------------------

## Software Archaeology

Software archaeology studies how systems evolved.

It helps answer:

    Why does this strange-looking component exist?

------------------------------------------------------------------------

# 13. Possible Development Roadmap

## Phase 1 --- Basic timeline

Goal:

    Git → JSON timeline

Extract:

-   commits;
-   dates;
-   files.

------------------------------------------------------------------------

## Phase 2 --- Decision linking

Add:

    Commits → ADRs

------------------------------------------------------------------------

## Phase 3 --- Contract and audit linking

Add:

    Decision
       ↓
    Contract
       ↓
    Audit

------------------------------------------------------------------------

## Phase 4 --- Knowledge graph

Create:

    Architecture Memory Graph

------------------------------------------------------------------------

## Phase 5 --- Visualization

Generate:

-   timelines;
-   decision trees;
-   dependency maps.

------------------------------------------------------------------------

# 14. Important Limitations

Automation has limits.

A system cannot always know:

    Why did a developer choose this design?

unless that information exists somewhere.

Therefore:

Automation can extract and organize.

It cannot replace:

-   architecture discussions;
-   design reviews;
-   engineering judgment.

The best approach is:

    Human creates reasoning.

    Automation preserves and connects it.

------------------------------------------------------------------------

# References and Further Reading

## Architecture Decision Records

Nygard, Michael.

"Documenting Architecture Decisions."

https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions

------------------------------------------------------------------------

## Event Sourcing

Fowler, Martin.

"Event Sourcing."

https://martinfowler.com/eaaDev/EventSourcing.html

------------------------------------------------------------------------

## PROV Data Model

W3C.

https://www.w3.org/TR/prov-dm/

------------------------------------------------------------------------

## Domain-Driven Design

Evans, Eric.

*Domain-Driven Design: Tackling Complexity in the Heart of Software.*

Addison-Wesley, 2003.

------------------------------------------------------------------------

# Summary

The future architecture timeline project is based on a simple
observation:

A repository contains more than code.

It contains:

-   decisions;
-   assumptions;
-   rejected alternatives;
-   lessons.

The goal is to transform:

    Git history

into:

    Architecture memory

by connecting:

    Problem
     ↓
    Decision
     ↓
    Commit
     ↓
    Implementation
     ↓
    Audit
     ↓
    Lesson

This would make future restructuring safer because architectural
knowledge would remain connected to the code that created it.
