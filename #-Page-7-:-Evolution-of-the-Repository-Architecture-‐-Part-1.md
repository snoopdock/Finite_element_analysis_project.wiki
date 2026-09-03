# Part 1 — Background and Origin of the Problem

## 1. What this series is for

This series is a write-up of how the repository's architecture actually came together, not how it would look if someone had drawn the whole thing on a whiteboard before writing any code. It didn't happen that way. Requirements showed up, something got built to satisfy them, and often that first attempt revealed a problem nobody had thought about yet. The pages that follow try to be honest about that process: what didn't work, what question that failure raised, and what got changed as a result.

The general shape of it, repeated many times, looked like this:

```mermaid
flowchart TD

A[New capability or requirement]

B[Implementation attempt]

C[Problem discovered]

D[Need for clearer meaning]

E[New architectural boundary]

F[Updated implementation]


A --> B
B --> C
C --> D
D --> E
E --> F
```

None of the later structure was planned upfront in this form. It's the result of running into the same kind of problem enough times that a pattern became visible.

**Further reading:** if you want a general reference on how software architecture tends to emerge through iteration rather than upfront design, Martin Fowler's writing on evolutionary architecture is a reasonable starting point: https://martinfowler.com/articles/enterprise-architecture-nonevolutionary.html

------------------------------------------------------------------------

## 2. The starting problem: finding papers isn't the same as understanding a topic

The repository began with a fairly ordinary problem in scientific information handling: there's a lot of literature out there, and being able to find documents about a topic doesn't mean you understand the topic.

A basic search system answers a narrow question:

> "Which documents contain these keywords?"

That's useful, but a scientific reasoning system needs to answer different, harder questions:

- What claims does a document actually make?
- Which other sources support or push back on those claims?
- Are two papers even talking about the same thing, or something that just sounds similar?
- If two sources disagree, what assumption or condition is causing the disagreement?
- How strong is the support behind a given statement?
- What's still genuinely unresolved?

None of that comes for free just because you retrieved the right document. A rough way to picture the gap:

```mermaid
flowchart LR

A[Scientific Documents]

B[Retrieved Text]

C[Structured Knowledge]

D[Evidence Relationships]

E[Scientific Reasoning]


A --> B
B --> C
C --> D
D --> E
```

So fairly early on, it became clear the repository had to do more than fetch and store text — it needed a layer that turned retrieved text into something with actual scientific structure.

**Further reading:** for background on why document retrieval and knowledge representation are different problems, see Davis, Shrobe, and Szolovits, "What Is a Knowledge Representation?", *AI Magazine*, 1993. https://doi.org/10.1609/aimag.v14i1.1029

------------------------------------------------------------------------

## 3. Finding a document is not the same as confirming a claim

One of the first design pressures came from a simple but easy-to-miss distinction: a search result tells you a document exists. It does not tell you that the document proves anything.

If a paper mentions "finite element stability," that alone tells you almost nothing about:

- which specific claim it actually supports;
- whether it agrees or disagrees with some other paper;
- whether it's even talking about the same conditions as the claim you're checking.

Every one of those questions requires an extra step of interpretation on top of "this document was found." So the repository ended up needing a chain like this, where each stage adds a bit more meaning than the one before it:

```mermaid
flowchart TD

A[Retrieved Source]

B[Scientific Content]

C[Claim / Proposition]

D[Evidence Interpretation]
```

A simple illustration of the difference in code — not the actual repository implementation, just enough to show the point — is the difference between treating a "hit" as evidence versus treating it as a candidate that still needs interpretation:

```python
# Naive approach: treats a search hit as if it were already evidence
def naive_check(claim, search_hits):
    return len(search_hits) > 0  # "found something" == "claim supported"


# Slightly more honest approach: a hit is just a candidate
class RetrievedCandidate:
    def __init__(self, source_id, snippet):
        self.source_id = source_id
        self.snippet = snippet
        self.interpreted = False  # nothing has been decided about it yet


def needs_interpretation(candidates):
    # Every candidate still needs a human or a downstream step to decide
    # whether it actually supports, contradicts, or is irrelevant to
    # the claim in question. Finding it is not the same as judging it.
    return [c for c in candidates if not c.interpreted]
```

This is a toy example, but it captures the actual mistake the repository was trying to avoid: collapsing "we found something" and "the claim is now supported" into a single step.

Because of this, the architecture needed explicit representations for each of these different meanings, rather than lumping everything under a generic label like "information."

**Further reading:** Toulmin's model of argument (claim, evidence, warrant) is a useful lens for thinking about why "a source exists" and "a claim is supported" are different layers. Toulmin, Stephen. *The Uses of Argument*. Cambridge University Press, 1958.

------------------------------------------------------------------------

## 4. Knowing when two things are actually the same thing

As the repository handled more scientific content, another question came up, and it turned out to matter a lot more than expected:

> How does the system know two pieces of text are talking about the same underlying concept?

Scientific writing is not consistent about terminology. The same idea can show up as:

- "adaptive mesh refinement"
- "adaptive finite element refinement"
- "AMR method"

These might be the same thing, related-but-distinct things, or just similar-sounding things depending on context — you can't assume they're identical just because the words overlap.

This pushed the repository toward giving things stable identities instead of comparing raw text: an identity for a source, an identity for a proposition, an identity for a relationship between propositions.

```mermaid
flowchart LR

A[Source]

B[Proposition]

C[Relationship]

D[Evidence]


A --> B
B --> C
C --> D
```

The shift, in short, was moving away from "a chunk of text" and toward "a specific, identifiable scientific object that the system can reference consistently, even if it's mentioned with different wording elsewhere."

**Further reading:** on identity and entity resolution as a general problem (not specific to this repository), see any standard introduction to ontology design, e.g. Noy & McGuinness, "Ontology Development 101," Stanford KSL, 2001.

------------------------------------------------------------------------

## 5. Why this eventually led to R1 through R8

None of the later stages (referred to throughout this series as R1 through R8) were built as independent features dropped in on their own. Each one showed up because the previous stage's capability exposed a new question that hadn't needed answering before.

```mermaid
flowchart TD

R1[Scientific knowledge representation]

R2[Identity and relationships]

R3[Evidence and epistemic state]

R4[Evaluation and ranking]

R5[Perspective and disagreement]

R6[Retrieval history and process memory]

R7[Attention and lifecycle]

R8[Research planning boundaries]


R1 --> R2
R2 --> R3
R3 --> R4
R4 --> R5
R5 --> R6
R6 --> R7
R7 --> R8
```

Roughly, the pattern of "this created a need for that" looked like:

| What made the current approach insufficient | What had to be added |
|---|---|
| Treating whole documents as a single unit lost too much detail | Structured knowledge representation |
| Similar-looking objects needed to be told apart or matched | Identity and relationships |
| A source existing didn't mean a claim was proven | Evidence modeling |
| Evidence needed some way to be weighed, not just listed | Epistemic structure |
| Multiple sources legitimately disagreed for good reasons | Perspective modeling |
| The retrieval process itself started generating meaningful events | Retrieval history |
| Those events needed some kind of controlled handling | Lifecycle and attention |
| Retrieval conditions started influencing what research got planned next | R8 boundaries |

Each row exists because the row above it stopped being sufficient on its own.

------------------------------------------------------------------------

## 6. The real shift underneath all of this

If there's one underlying change worth naming, it's this: the kind of question being asked changed over time.

Early on, the question was:

> How do we represent scientific information well?

Later, especially by the time R8 came around, the question became:

> How do different parts of the system talk to each other without quietly changing what the information means along the way?

That second question is a different kind of problem. By this point the repository wasn't just handling scientific information anymore — it was also handling operational information (did a search succeed?), planning information (should we look into this further?), and execution history (what actually happened, and because of what decision?). These categories can look superficially similar in code — they're all "just data" — but they mean very different things, and mixing them up silently is where real bugs and bad conclusions come from.

------------------------------------------------------------------------

## 7. What we observed vs. what the literature says

**What we actually ran into:** over time, the repository kept separating retrieval, knowledge, evidence, scientific reasoning, and process management into distinct pieces, because keeping them combined kept causing ambiguity — the same field or object would get used for two different purposes without anyone intending it.

**Where this connects to existing ideas:** this lines up with a few well-established concepts, even though none of them were followed as a blueprint:

- Domain-Driven Design's idea of bounded contexts — different parts of a system can use the same word to mean different things, and that's fine as long as the boundary is explicit.
- Clean Architecture's emphasis on keeping responsibilities separated.
- Knowledge representation research, which has long argued that concepts need explicit identity and relationships rather than being treated as flat data.

These aren't the reason the repository looks the way it does. They're just useful vocabulary for describing a problem that shows up in a lot of unrelated systems.

**Further reading:**
- Evans, Eric. *Domain-Driven Design: Tackling Complexity in the Heart of Software.* Addison-Wesley, 2003. https://www.domainlanguage.com/ddd/
- Martin, Robert C. *Clean Architecture: A Craftsman's Guide to Software Structure and Design.* Prentice Hall, 2017.
- Davis, Shrobe, Szolovits. "What Is a Knowledge Representation?" *AI Magazine*, 1993.

------------------------------------------------------------------------

## Summary

The short version of this whole part:

```mermaid
flowchart LR

A[Scientific documents]

B[Structured knowledge]

C[Evidence reasoning]

D[Process awareness]

E[Planning boundaries]


A --> B
B --> C
C --> D
D --> E
```

The architecture grew because every new capability created a new problem that the old structure couldn't quite handle. The later stages weren't extra features tacked on for their own sake — they were direct responses to specific things that broke or got confusing once the system could do more.

The next part covers R1 through R5 in more detail — the part of the story focused purely on scientific reasoning, before retrieval failures and planning decisions entered the picture.
