# Part 2 — Scientific Pipeline Evolution (R1–R5)

## 1. Where this part picks up

Before the repository ran into process-level problems — retrieval failures, planning decisions, that whole side of things covered later in this series — the main challenge was much more basic: building something that could handle scientific information in a way that actually meant something, rather than just storing text.

The early stages (R1 through R5) were entirely about the scientific reasoning side of the system:

- representing scientific knowledge in a structured way;
- connecting sources to the specific claims they make;
- figuring out whether a source supports or disagrees with a claim;
- comparing different viewpoints on the same question;
- deciding what deserves closer attention.

These stages matter for the rest of the series because without them, R8 wouldn't have been possible. You can't tell the difference between "a problem with retrieving information" and "a problem with scientific understanding" unless you've already built a structured layer for the second one. R6–R8 depend on R1–R5 existing first.

**Further reading:** Kuhn, Thomas S. *The Structure of Scientific Revolutions.* University of Chicago Press, 1962 — useful background on why scientific understanding isn't just an accumulation of facts, which is part of why a flat "pile of documents" model doesn't work well.

------------------------------------------------------------------------

## 2. R1 — Getting past document-level thinking

**The problem.** A typical literature system starts and often stops here:

```
Search query
      |
      v
Documents
      |
      v
Text extraction
```

That's a reasonable starting point, but it's not enough for scientific reasoning, because a single document usually contains several different kinds of statements mixed together: observations, assumptions, the method used, the actual conclusions, limitations the authors admit to, and their own interpretation of what it means. If you treat the whole paper as one unit of "knowledge," you lose the distinctions between all of those.

As an example, one paper might contain:

- **Claim A:** a method improves convergence.
- **Claim B:** the improvement depends on mesh conditions.
- **Claim C:** the method has limitations for nonlinear cases.

It's the same paper, but three different scientific statements, each with its own scope and its own caveats. If the system only knows "paper X exists and is about convergence," it can't do anything useful with the fact that claim A is conditional on claim B, or that claim C limits how far A can be trusted.

**What changed.** The repository moved toward representing these smaller pieces directly, instead of treating the document as the smallest unit:

```mermaid
flowchart TD

A[Scientific Document]

B[Extracted Information]

C[Scientific Concepts]

D[Propositions]

E[Relationships]


A --> B
B --> C
C --> D
D --> E
```

In short: document-centered thinking became knowledge-centered thinking. The document is still tracked (for provenance, mainly), but it stops being the unit that reasoning operates on.

**Why it mattered later.** None of the things covered in R3–R5 — evidence relationships, disagreement analysis, epistemic state, convergence — would have been possible without breaking documents down to the proposition level first. You can't evaluate a claim if the system's only unit of knowledge is "this document exists."

**Further reading:** on breaking documents into smaller structured claims, see general work on information extraction and claim mining, e.g. Lippi & Torroni, "Argument Mining: A Machine Learning Perspective," IJCAI 2016.

------------------------------------------------------------------------

## 3. R2 — Identity, relationships, and provenance

**The problem.** Once the system has individual scientific objects (propositions, concepts) instead of whole documents, a new question shows up:

> How does the system know that two objects are actually referring to the same thing?

Scientific writing is inconsistent about terminology. These three phrases might describe the same idea, or might not:

- "adaptive mesh refinement"
- "adaptive finite element refinement"
- "AMR method"

You can't just string-match your way to an answer here. The repository needed a way to give things stable identities — a source has an identity, a proposition has an identity, and a relationship between two propositions has its own identity too.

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

**Why provenance mattered.** A scientific statement isn't very useful on its own if you don't know where it came from, how it was pulled out of the source, or what happened to it along the way (was it paraphrased? summarized? translated?). This idea of "keeping track of where something came from and what happened to it" turns out to be exactly the same idea that shows up again in R8, but applied to a completely different kind of object — there, it's about distinguishing where a piece of *evidence* came from versus which *acquisition attempt* actually caused it to be retrieved. Same underlying concept, different domain.

**A small concrete illustration.** Here's a simplified way to represent the idea of a stable identity that's separate from the raw text used to refer to it:

```python
class Proposition:
    """A stable scientific object. Multiple pieces of text (from
    different sources, using different wording) can point at the
    same proposition_id."""

    def __init__(self, proposition_id, canonical_statement):
        self.proposition_id = proposition_id
        self.canonical_statement = canonical_statement
        self.mentions = []  # raw text fragments that refer to this

    def add_mention(self, source_id, raw_text):
        self.mentions.append({"source_id": source_id, "text": raw_text})


# "adaptive mesh refinement", "AMR method", and "adaptive finite
# element refinement" might all get linked to the same proposition,
# after some process (manual or automated) decides they match:
amr = Proposition("P-0042", "Adaptive mesh refinement improves convergence under condition X")
amr.add_mention("paper-1", "adaptive mesh refinement")
amr.add_mention("paper-2", "AMR method")
```

This is a simplified sketch, not the actual repository code, but it shows the core idea: the identity (`proposition_id`) is separate from any specific piece of text used to talk about it.

**Further reading:** Moreau, Luc; Missier, Paolo. *PROV-DM: The PROV Data Model.* W3C Recommendation, 2013. https://www.w3.org/TR/prov-dm/ — a general standard for representing where information came from, relevant well beyond this repository.

------------------------------------------------------------------------

## 4. R3 — Separating evidence from epistemic interpretation

**The problem.** Here's a mistake that's easy to make without noticing: assuming that "a source exists that's relevant to this claim" means "the claim is supported." Those are not the same thing. A paper might support a claim, argue against it, just provide unrelated background, or describe a completely different situation that happens to use similar language.

So the system needed to separate:

- the source itself, from
- what the source actually means in relation to a specific claim.

**What changed.** The reasoning chain became a series of explicit steps, each one adding interpretation rather than assuming it:

```mermaid
flowchart TD

A[Source]

B[Extracted Statement]

C[Proposition]

D[Evidence Relationship]

E[Epistemic Interpretation]


A --> B
B --> C
C --> D
D --> E
```

**A quick before/after.** The naive shortcut looks like:

```
Paper found
     |
     v
Claim confirmed
```

The more honest version looks like:

```
Paper found
     |
     v
Paper contains a relevant statement
     |
     v
Statement provides support / contradiction / context
     |
     v
Scientific interpretation
```

Every arrow in that second version is a place where a real decision has to be made — it doesn't happen automatically just because a document turned up in a search.

**Why this mattered for R8.** This section is where the rule that later drives R8 was really first established: operational information must never directly modify scientific state. A failed retrieval attempt cannot become "lower confidence" in a claim, because a retrieval outcome and a scientific interpretation are simply different things, produced by different parts of the reasoning chain above.

**Further reading:** Toulmin, Stephen. *The Uses of Argument.* Cambridge University Press, 1958 — the classic reference on separating a claim from the evidence and reasoning that backs it.

------------------------------------------------------------------------

## 5. R4 — Evaluation, ranking, and attention

**The problem.** As the volume of information grew, the system needed some way to decide what mattered most: what's relevant, what should be looked at first, what needs more work. The tricky part is that "important" doesn't mean one single thing. Something can score highly as a *search* result without being scientifically significant at all, and vice versa.

**What changed.** Rather than collapsing everything into one ranking number, the repository kept different kinds of relevance separate:

```mermaid
flowchart TD

A[Information]

B[Retrieval relevance]

C[Scientific relevance]

D[Writing relevance]


A --> B
A --> C
A --> D
```

**The lesson here** is fairly simple to state but easy to get wrong in practice: a single combined score is dangerous the moment it's quietly mixing unrelated concepts. A document with a high retrieval score (it matched the search terms well) isn't necessarily scientifically important. Treating those as interchangeable is exactly the kind of shortcut that causes real problems downstream — and it's a direct preview of the mistake that R8 was built to prevent in the retrieval-versus-planning context.

**Further reading:** for general background on the pitfalls of combining unrelated signals into a single ranking metric, see any standard information retrieval text, e.g. Manning, Raghavan, Schütze. *Introduction to Information Retrieval.* Cambridge University Press, 2008.

------------------------------------------------------------------------

## 6. R5 — Perspectives, disagreement, and scientific context

**The problem.** Scientific literature disagrees with itself fairly often, and a naive system might treat that as an error to be resolved:

```
Source A says X
Source B says not X
Therefore one of them is wrong
```

But disagreement in science is frequently not a mistake at all — it can come from different assumptions, different experimental conditions, different models, or different definitions of the same term. Flattening all of that into "one side is right" throws away exactly the information that would let someone understand *why* the disagreement exists.

**What changed.** The repository needed a way to represent perspectives explicitly, rather than forcing every disagreement toward a single resolved answer:

```mermaid
flowchart TD

A[Scientific Question]

B[Perspective A]

C[Perspective B]

D[Context Comparison]

E[Interpretation]


A --> B
A --> C

B --> D
C --> D

D --> E
```

**Why this mattered.** The system's job shifted from "find the answer" toward "understand why different answers exist in the first place." That distinction turned out to matter a lot for planning later on — you can't sensibly decide whether more research is needed on a topic if you've already flattened away the fact that there was a real, structured disagreement rather than a simple factual gap.

**Further reading:** Kuhn, Thomas S. *The Structure of Scientific Revolutions.* University of Chicago Press, 1962 — on competing frameworks and why disagreement in science isn't automatically a defect.

------------------------------------------------------------------------

## 7. What R1–R5 actually got the repository to

Put together, the first five stages built up to this:

```mermaid
flowchart LR

A[Documents]

B[Knowledge Objects]

C[Evidence]

D[Epistemic Understanding]

E[Scientific Interpretation]


A --> B
B --> C
C --> D
D --> E
```

By the end of R5, the repository could represent scientific meaning in a reasonably structured way. But a new question was left over, one that had nothing to do with the science itself:

> What about the information the research process generates on its own?

Things like: a provider fails, a query comes back empty, a retrieval attempt partially succeeds, a workflow step needs someone to look at it. None of these are scientific claims — they're events that happened while trying to do science. That gap is what R6 and R7 exist to address.

------------------------------------------------------------------------

## 8. What we observed vs. what the literature says

**What we actually ran into:** the early stages kept separating "document," "knowledge," "evidence," and "interpretation" into distinct layers, because leaving them combined created ambiguity almost every time — the same object would end up being asked to represent two different things.

**Where this connects to existing ideas:** this lines up with established work on knowledge representation, ontology design, provenance modeling, and scientific argumentation systems, even though none of these were used as a direct blueprint — they're just useful frameworks for describing the same underlying problem.

**Further reading:**
- Davis, Shrobe, Szolovits. "What Is a Knowledge Representation?" *AI Magazine*, 1993. https://doi.org/10.1609/aimag.v14i1.1029
- Toulmin, Stephen. *The Uses of Argument.* Cambridge University Press, 1958.
- Kuhn, Thomas S. *The Structure of Scientific Revolutions.* University of Chicago Press, 1962.

------------------------------------------------------------------------

## Summary

R1 through R5 built the scientific reasoning foundation the rest of the system depends on. The repository moved from just finding documents toward actually representing and weighing scientific meaning.

That foundation is what later made it possible to separate a completely different class of problem:

not "what does the literature say?"

but "how should the system manage the *process* of discovering and evaluating that literature?"

That transition is where R6 begins, covered in the next part.
