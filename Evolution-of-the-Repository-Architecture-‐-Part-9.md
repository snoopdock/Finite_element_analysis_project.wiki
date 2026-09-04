# Part 9 — Automatic Architecture Timeline and Decision Map System (Future Proposal)

## 1. Introduction

During R8, one real difficulty became obvious: the repository contained a lot of genuinely valuable decisions, but actually understanding their history meant manually connecting discussions, commits, contracts, audit scripts, and implementation changes by hand. That's slow, and it's exactly the kind of thing that quietly stops happening once people get busy.

Git gives you a history of code changes — what changed, when, and by whom. But architecture needs something a bit different: a history of *reasons and meanings*. A commit can tell you a file changed and how many lines were added or removed. It can't tell you why the change was needed, what problem it was solving, what alternatives got rejected along the way, or what rule future developers are supposed to preserve going forward.

That gap is the motivation for a possible future project:

> Build an automatic architecture timeline and decision map that connects repository changes to their architectural meaning.

To be clear about scope: this isn't meant to replace engineering judgment. It's meant to preserve and organize architectural memory that would otherwise just fade over time.

------------------------------------------------------------------------

## 2. Git history vs. architecture history

**Git history** answers "what changed?" For example:

```
commit 3370a90

modified:

analysis/research_planning_decision.py
```

That's useful, but incomplete on its own.

**Architecture history** answers "why did it change?" For example:

```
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
```

The difference between the two:

```mermaid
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

## 3. Architecture memory as a concept

A mature repository ends up storing more than just code — it needs to store reasoning too. A rough model for what that could look like:

```mermaid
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

This creates a chain that's actually traceable end to end:

```
Problem
   ↓
Decision
   ↓
Implementation
   ↓
Validation
   ↓
Lesson
```

------------------------------------------------------------------------

## 4. Why doing this automatically is worth the effort

Building architecture timelines by hand has some fairly obvious problems — it's slow, information gets forgotten between the event and when someone writes it down, relationships between decisions get missed, and older decisions become genuinely hard to rediscover once enough time has passed.

Automation can help by collecting commit metadata, changed files, decision documents, contracts, and audit results in one place. Worth being clear about what the goal is *not*: the goal isn't "the AI decides the architecture." The goal is closer to "the AI helps recover and organize architecture knowledge that a human already produced but that would otherwise get lost."

------------------------------------------------------------------------

## 5. A rough shape for a future system

A future version of this could involve several extractors feeding into a shared structure:

```mermaid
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

## 6. A simple starting data model

A first version doesn't need to be elaborate. A few basic record types would go a long way.

**Problem:**

```yaml
problem_id:
description:
context:
date:
```

For example:

```yaml
problem_id: R8-provider-failure
description: Retrieval failures were not separated from scientific uncertainty.
```

**Architecture Decision:**

```yaml
decision_id:
title:
rationale:
alternatives_rejected:
```

For example:

```yaml
decision_id: R8.7.1.2
title: Acquisition execution provenance decision
```

**Commit:**

```yaml
commit_hash:
date:
author:
files_changed:
message:
```

**Artifact** (contracts, code, tests, audit scripts):

```yaml
artifact_type:
path:
related_decision:
```

**Audit:**

```yaml
audit_name:
result:
checks:
```

------------------------------------------------------------------------

## 7. A basic Python example: pulling git history

A first version of the commit extractor could be built with GitPython.

Install it with:

```bash
pip install GitPython
```

A minimal example:

```python
from git import Repo

repo = Repo(".")

for commit in repo.iter_commits():
    print(commit.hexsha)
    print(commit.committed_datetime)
    print(commit.message)
```

That gives basic history — nothing structured yet, but a starting point.

------------------------------------------------------------------------

## 8. Extracting which files each commit touched

Architecture relationships depend on knowing what each commit actually modified, not just that a commit happened:

```python
from git import Repo

repo = Repo(".")

commit = repo.commit("HEAD")

for file_name in commit.stats.files:
    print(file_name)
```

Which might output something like:

```
analysis/research_planning_decision.py
tests/test_research_planning_decision.py
```

------------------------------------------------------------------------

## 9. Turning this into structured timeline objects

The extracted information can be shaped into something more usable downstream:

```python
timeline_event = {
    "commit": commit.hexsha,
    "date": str(commit.committed_datetime),
    "message": commit.message,
    "files": list(commit.stats.files.keys())
}
```

A timeline renderer, built separately, could then take a list of these objects and turn them into an actual visual timeline.

------------------------------------------------------------------------

## 10. Connecting commits back to decisions

A reasonably simple approach here is matching on identifiers already present in commit messages. If a commit message reads:

```
R8.7.2 define AcquisitionRequest contract
```

the system could search a `specs/decisions/` directory for files matching `R8.7.2*`, and link them:

```mermaid
flowchart LR

C[Commit]

D[R8.7.2 Decision]

F[Contract File]


C --> D
D --> F
```

A slightly more thorough version of that matching logic in Python might look like:

```python
import re
from pathlib import Path

def find_decision_id(commit_message):
    # Looks for something like "R8.7.2" at the start of a commit message
    match = re.match(r"^(R\d+(?:\.\d+)*)", commit_message.strip())
    return match.group(1) if match else None


def find_related_decision_files(decision_id, decisions_dir="specs/decisions"):
    pattern = f"{decision_id}*"
    return list(Path(decisions_dir).glob(pattern))


decision_id = find_decision_id("R8.7.2 define AcquisitionRequest contract")
related_files = find_related_decision_files(decision_id)
```

This is a starting point, not a finished tool — real commit messages won't always be this tidy, so a production version would need to handle messages that don't follow the convention.

------------------------------------------------------------------------

## 11. Moving from a timeline to a knowledge graph

A timeline shows order — what happened, and when. A graph shows relationships — what caused what, and what depends on what:

```mermaid
graph TD

Problem --> Decision

Decision --> Commit

Commit --> File

Decision --> Audit

Audit --> Lesson
```

A graph database could represent problems, decisions, commits, files, contracts, and audits as nodes, connected by edges like `solved_by`, `implemented_by`, `validated_by`, and `depends_on`.

------------------------------------------------------------------------

## 12. The ideas this project builds on

**Architecture Decision Records (ADRs)** exist specifically to preserve *why* a decision was made — without them, the code survives but the reasoning behind it tends to disappear.

**Event sourcing** treats changes as meaningful historical events rather than just overwritten state, which maps closely onto how architecture history should probably be modeled too.

**Provenance models** answer "where did this piece of information come from?" — the same basic idea applies just as well to a design decision as it does to a piece of evidence.

**Knowledge graphs** are a natural fit for representing chains like decision → commit → file → test, where the relationships matter as much as the individual pieces.

**Software archaeology** is the practice of studying how a system evolved over time, and is useful for exactly the question this whole project is trying to make easier to answer: why does this strange-looking component exist?

**Further reading:**
- Nygard, Michael. "Documenting Architecture Decisions." https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions
- Fowler, Martin. "Event Sourcing." https://martinfowler.com/eaaDev/EventSourcing.html
- W3C. *PROV-DM: The PROV Data Model.* https://www.w3.org/TR/prov-dm/
- Evans, Eric. *Domain-Driven Design: Tackling Complexity in the Heart of Software.* Addison-Wesley, 2003.

------------------------------------------------------------------------

## 13. A possible rollout, phase by phase

**Phase 1 — basic timeline.** Just get from git to a JSON timeline: commits, dates, files touched. Nothing fancy yet.

**Phase 2 — decision linking.** Start connecting commits to the ADRs they relate to.

**Phase 3 — contract and audit linking.** Extend the chain to decision → contract → audit.

**Phase 4 — knowledge graph.** Bring all of this together into an actual architecture memory graph.

**Phase 5 — visualization.** Generate timelines, decision trees, and dependency maps that people can actually browse.

------------------------------------------------------------------------

## 14. What this can't do

Automation has real limits here. A system built this way can't know *why* a developer chose a particular design unless that reasoning was written down somewhere in the first place — it can't infer intent from a diff alone.

So automation can extract and organize information, but it can't replace actual architecture discussions, design reviews, or engineering judgment. The most realistic split of responsibility is: a human creates the reasoning, and automation preserves and connects it so it doesn't get lost.

------------------------------------------------------------------------

## References and further reading

- Nygard, Michael. "Documenting Architecture Decisions." https://cognitect.com/blog/2011/11/15/documenting-architecture-decisions
- Fowler, Martin. "Event Sourcing." https://martinfowler.com/eaaDev/EventSourcing.html
- W3C. *PROV-DM: The PROV Data Model.* https://www.w3.org/TR/prov-dm/
- Evans, Eric. *Domain-Driven Design: Tackling Complexity in the Heart of Software.* Addison-Wesley, 2003.

------------------------------------------------------------------------

## Summary

This future project starts from a fairly simple observation: a repository holds more than code. It holds decisions, assumptions, alternatives that got rejected along the way, and lessons that were learned the hard way.

The goal is to turn plain git history into actual architecture memory, by connecting problem → decision → commit → implementation → audit → lesson into one traceable chain.

If it works, future restructuring gets safer, because the architectural reasoning behind a piece of code stays connected to the code itself, instead of living only in someone's memory or in a chat thread that's hard to find again later.
