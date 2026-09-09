# State of LaTeX: Where We Are and Where This Is Headed

## Status

This is a planning document, not a finished design. It's my attempt to write down, honestly, where the LaTeX-generation part of the project stands right now, what's being proposed to change, and — as with the other wiki pages in this series — where I'm not yet sure the plan is right. Nothing here has been built yet beyond what's already described as "current." Treat the roadmap sections as a proposal I'm testing against reality one step at a time, not a schedule.

## 1. Why This Document Exists

The immediate trigger was a simple question: does the plan for the LaTeX output layer need to change? The short answer I landed on is **no, not the direction — but the scope and the order matter a lot.**

The LaTeX layer doesn't exist by itself. It's the last stop in a longer pipeline that the rest of this project is built around:

```mermaid
flowchart TD
    A["Retrieval"] --> B["Evidence"]
    B --> C["Audit"]
    C --> D["Dependency / knowledge relationships"]
    D --> E["Semantic knowledge"]
    E --> F["LLM generation"]
    F --> G["Semantic document"]
    G --> H["LaTeX"]
```

I don't need to understand every implementation detail of retrieval or the audit engine to reason about this pipeline — and that's actually the point in favor of making the semantic layers explicit, instead of letting Python data structures and renderer behavior quietly become the architecture by default. If I don't write down what "evidence," "proposition," and "document" mean on their own terms, those concepts end up defined implicitly by whatever a particular Python class or LaTeX macro happens to do, which makes them hard to change later without breaking something downstream.

For this phase, the scope is: **follow everything that leads into LaTeX, but don't redesign unrelated upstream architecture.** The upstream systems (retrieval, audit, the dependency graph work described in the earlier semantic-graph wiki pages) are treated as authorities I consume here, not things I need to repair right now.

**A note worth reading.** Scoping a project by "what leads into the thing I'm actually changing" is a reasonable and common way to keep a refactor from ballooning, but it's worth naming the risk plainly: I'm choosing to trust the upstream systems' outputs without re-verifying them, which means any bug in retrieval or evidence-scoring will flow straight through this pipeline and show up as a LaTeX-layer symptom, even though the actual defect lives upstream. That's a fine trade to make deliberately, but it means debugging a bad citation or a wrong equation later will sometimes require stepping back out of this document's scope, and it's worth remembering that going in.

## 2. Old Model vs. New Model

There are currently two ways of representing a document on the way to LaTeX: an older, LaTeX-shaped intermediate representation (`latex_ir`), and a newer, more semantic document model (`document_model`, referred to below as `core.document_model`).

**The older model (`latex_ir`)** looks roughly like this:

```mermaid
flowchart TD
    Doc1["Document"] --> Sec1["Section"]
    Sec1 --> Block["Block"]
    Block --> Text1["text"]
    Block --> Math1["math"]
    Block --> Cite1["citation"]
    Block --> Legacy["legacy LaTeX"]
```

In Python terms, something like:

```python
from dataclasses import dataclass
from enum import Enum, auto

class BlockKind(Enum):
    TEXT = auto()
    MATH = auto()
    CITATION = auto()
    LEGACY_LATEX = auto()

@dataclass
class Block:
    kind: BlockKind
    content: str          # e.g. raw text, a LaTeX math string, a source_id, or raw LaTeX
```

**The newer model (`document_model`)** looks like this:

```mermaid
flowchart TD
    Doc2["Document"] --> Sec2["Section"]
    Sec2 --> Para["Paragraph"]
    Para --> PText["Text"]
    Para --> PCite["CitationOccurrence"]
    Para --> PRef["CrossReferenceOccurrence"]
    Sec2 --> EqOcc["EquationOccurrence"]
    Sec2 --> EqPropRef["EquationProposalReference"]
    Sec2 --> Fig["Figure"]
    Sec2 --> Tab["Table"]
```

In Python terms, something closer to:

```python
from dataclasses import dataclass, field

@dataclass
class Text:
    value: str

@dataclass
class CitationOccurrence:
    source_id: str
    locator: str | None = None   # e.g. a page number or section within the source

@dataclass
class CrossReferenceOccurrence:
    target_id: str               # id of an EquationOccurrence, Figure, Table, etc.

@dataclass
class Paragraph:
    items: list[Text | CitationOccurrence | CrossReferenceOccurrence] = field(default_factory=list)

@dataclass
class EquationOccurrence:
    equation_id: str
    occurrence_id: str
    label: str | None = None
    caption: str | None = None
```

I prefer the newer model as the eventual direction — not because it's newer, but because its concepts sit closer to the actual problem. The older model's `Block.kind == MATH` and `Block.content: str` collapse "this is an equation," "this equation has an identity that might be referenced elsewhere," and "this is how the equation happens to be typeset" into one string field. The newer model keeps those three ideas separate, which is exactly the distinction between **what something is** and **how LaTeX happens to render it**.

There's already a deterministic assembler that turns semantic markers — `[[CITE:...]]`, `[[EQ:...]]`, `[[REF:...]]`, and `[[NEW_EQ:...]]` — into instances of the newer model, before rendering happens:

```python
import re
from dataclasses import dataclass

MARKER_PATTERN = re.compile(r"\[\[(CITE|EQ|REF|NEW_EQ):([^\]]+)\]\]")

@dataclass
class Marker:
    kind: str    # "CITE", "EQ", "REF", or "NEW_EQ"
    value: str   # the id inside the marker

def extract_markers(writer_output: str) -> list[Marker]:
    return [Marker(kind=m.group(1), value=m.group(2))
            for m in MARKER_PATTERN.finditer(writer_output)]

# extract_markers("As shown in [[EQ:mass_energy]], see also [[CITE:einstein1905]].")
# -> [Marker(kind='EQ', value='mass_energy'), Marker(kind='CITE', value='einstein1905')]
```

**A note worth reading.** This distinction — separating "what something is" from "how it's rendered" — is a well-worn idea in document and publishing systems, not something specific to this project. It's the same reasoning behind separating content from presentation in HTML/CSS, and behind the general idea of a Document Object Model that different renderers (screen, print, screen reader) can all consume differently. The risk worth watching for here isn't the direction — it's scope creep in what counts as "semantic." `EquationOccurrence.caption` and `.label`, for example, are genuinely about identity and reference, so they belong in the semantic model. But it would be easy to let rendering concerns (font size, column width, whether a caption goes above or below a figure) sneak into the semantic model too, under the excuse that "captions are semantic." Every field added to `Paragraph`, `EquationOccurrence`, or `Figure` is worth a quick gut check: is this a fact about the document's meaning, or a fact about how it should look on a page? Only the first belongs here.

## 3. The Layered Semantic Architecture

The proposal organizes the whole pipeline around five questions, each owned by one layer:

```mermaid
flowchart TD
    K["Knowledge layer — what do we know?"] --> Ev["Evidence layer — where did we get it?"]
    Ev --> P["Proposition layer — what claim does the evidence support?"]
    P --> D["Document layer — what do we choose to publish, and where?"]
    D --> R["Renderer layer — how do we represent that in LaTeX?"]
```

The LaTeX renderer is meant to own only the last question. Everything above it — what's true, what supports it, what we're claiming, and where it goes in the document — is decided before LaTeX ever enters the picture.

**A note worth reading.** This is a clean idea on paper, and it echoes the same "structure first, interpretation later" principle from the G1 semantic-graph work. The place I'd want to watch closely in practice is the seam between the Proposition layer and the Document layer — "what claim does the evidence support" and "what do we choose to publish, and where" sound cleanly separable, but editorial choices (which claims are interesting enough to include, how strongly to state them, which ones get a full paragraph versus a footnote) blur the line between "what we're saying" and "what we're choosing to say and how." That's not a flaw in the layering, just a reminder that the boundary between these two layers will need real judgment calls, not just a type system, to hold up in practice.

## 4. Migration Philosophy: A Bridge, Not a Rewrite

The instinct to replace `latex_ir` with `core.document_model` right away is understandable, since the newer model is clearly a better fit for the problem. But the recommendation — and the one I'm accepting here — is not to do that. Instead:

> Do not delete `latex_ir`. Do not rewrite the pipeline around `core.document_model` yet. Instead, prove that the newer model can represent everything the current LaTeX path needs.

```mermaid
flowchart LR
    Writer1["writer"] --> IR1["latex_ir (current path, in production)"]
    IR1 --> Out1["LaTeX output"]
    Writer1 -.->|"emerging, unproven path"| DM1["document_model"]
    DM1 -.->|"not yet wired in"| Out1
```

**A note worth reading.** This is essentially the same idea as the Strangler Fig pattern from general software architecture — a name coined by Martin Fowler for gradually replacing a legacy system by building the new system alongside it, routing more and more responsibility to the new path over time, rather than doing a risky all-at-once rewrite. The pattern's own documentation is honest about its trade-offs, which apply here too: it avoids a risky "big bang" rewrite and lets old and new code coexist safely, but it also adds real complexity at the boundary between old and new, and it takes real discipline not to end up permanently maintaining two systems instead of successfully retiring one. The plan below builds in explicit checkpoints (after L3 and after L4, described later) specifically to guard against that failure mode — but it's worth saying plainly that "migrate gradually" is not automatically safer than "rewrite," it just fails differently, and slower, if the discipline slips.

## 5. The Phased Plan

### Phase A — Stabilize what already exists

The current `latex_ir` already validates unknown citations and reference IDs, and there's an established invariant:

```mermaid
flowchart LR
    RefId["Reference identity"] --> RefModel["ReferenceModel"]
    RefModel --> CiteKey["citation_key"]
    CiteKey --> CiteCmd["cite{} command"]
    CiteKey --> BibCmd["bibitem{} command"]
```

That invariant is worth keeping as-is. The first implementation step (**A1**) is to move only reference-related responsibilities out of `latex_builder.py` — bibliography entry formatting, URL escaping, source-type display normalization, retrieval-timestamp formatting, and provenance-row formatting — into their own module. Nothing semantic changes in this step. No new citation model, no new document model, no AST, no upstream modifications.

**A note worth reading.** Starting with a pure extraction, with no behavior change, is a good instinct — it's the smallest possible first commit, and it gives me a clean rollback point if anything downstream (existing LaTeX output, existing tests) breaks. The thing worth double-checking during A1 itself is whether "formatting" and "validation" are actually as separable as this phase assumes. URL escaping, for instance, is formatting, but it's also a place where malformed input could produce broken or dangerous LaTeX (see the escaping and security discussion later in this document) — so this extraction is a good moment to also write down, explicitly, what each formatting function assumes about its input, rather than just moving the code and trusting it still works the same way in a new location.

### Phase B — Make the builder conceptually boring

The goal for `latex_builder.py` after Phase A is a shape like:

```mermaid
flowchart TD
    Build["build_latex_document()"] --> DocRepr["construct / obtain document representation"]
    Build --> RenderBody["render body"]
    Build --> RenderRefs["render references"]
    Build --> RenderAppendix["render graph appendices"]
    Build --> Assemble["assemble document shell"]
```

The current builder does all of these jobs in one place. The plan is not to split it up arbitrarily — splitting happens only where a semantic or rendering responsibility has a genuinely clear boundary.

**A note worth reading.** "Split only where the boundary is clear" is easy to agree with and a little vague to act on. A concrete test that might help: if two people working on this independently would draw the boundary in the same place without discussing it first, the boundary is probably real. If they'd draw it differently, it's premature to split there yet, and it's worth waiting for another data point (like the A1 extraction, or the equation-occurrence work in Phase F) before committing to a shape.

### Phase C — Investigate document-model convergence

Right now:

```mermaid
flowchart TD
    W2["writer"] --> IR2["latex_ir"]
    W2 --> DM2["document_model"]
    IR2 --> LaTeX2["LaTeX"]
```

The target shape, once the newer model is proven out, is:

```mermaid
flowchart LR
    W3["writer"] --> SM3["semantic markers (CITE, EQ, REF, NEW_EQ)"]
    SM3 --> Asm3["document assembler"]
    Asm3 --> Doc3["Document"]
    Doc3 --> Proj3["LaTeX projection"]
    Proj3 --> Render3["LaTeX renderer"]
```

This is also where an earlier question about needing a LaTeX AST gets resolved: I don't think a LaTeX-specific abstract syntax tree is needed. What's needed is a semantic document tree — and there's already one in progress.

**A note worth reading.** It's worth being precise about why an AST isn't the right tool here, since "AST vs. semantic tree" can sound like a matter of taste. An AST for a language like LaTeX would represent *how the source text parses as LaTeX syntax* — commands, arguments, groups — which is a rendering-layer concern. What this project actually needs answered are questions like "does this citation refer to a source that exists" and "is this equation the authoritative one or a proposed alternative," which are questions about meaning, not about LaTeX syntax. A LaTeX AST could theoretically be built on top of the document model later, purely as an implementation detail of the LaTeX projection step, but it isn't the thing that should hold the project's semantic decisions.

### Phase D — Preserve semantic authority

This is where the layered architecture from Section 3 becomes load-bearing, rather than just a diagram: the renderer should only ever answer "how do we represent this in LaTeX," never "is this citation valid" or "which equation is authoritative."

**A note worth reading.** I don't have a new critique to add here beyond what's already in Section 3 — this phase is really just the layered architecture being applied as a rule for where code is allowed to live, not a new idea on its own. The value of calling it out as its own phase is that it gives me something concrete to check code changes against later: "does this change belong in the renderer, or did it just get added there because that's where the bug surfaced?"

### Phase E — Citation relevance

The current citation model is structurally simple:

```python
@dataclass
class CitationBlock:
    source_id: str
```

The desired semantics are richer — not "citation → source exists," but a chain of support:

```mermaid
flowchart LR
    Prop["proposition"] -->|"supported by"| Evid["evidence"]
    Evid -->|"drawn from"| Src["source"]
    DocOcc["document citation occurrence"] -->|"points to"| Evid
```

A sketch of what that might look like:

```python
from dataclasses import dataclass

@dataclass
class Source:
    id: str
    title: str
    url: str | None = None

@dataclass
class Evidence:
    id: str
    source_id: str
    excerpt: str
    confidence: float | None = None   # how strongly this excerpt supports the claim

@dataclass
class Proposition:
    id: str
    claim: str
    supported_by: list[str]           # list of Evidence.id

@dataclass
class CitationOccurrence:
    proposition_id: str               # points at the Proposition, not directly at the Source
```

The plan is to postpone building this out until the boundary between the document layer and the renderer layer (Phase D) is stable, and to build the citation/evidence relationship *before* rendering, not bolted onto the LaTeX renderer afterward.

**A note worth reading.** This richer model directly addresses a gap flagged in the earlier semantic-graph architecture wiki page — the `Claim SUPPORTED_BY Paper` relationship there was noted as too thin for real scientific provenance work, missing exactly the confidence, directionality, and passage-level detail that `Evidence.excerpt` and `Evidence.confidence` add here. It's worth treating these as the same modeling problem rather than two separate ones, since keeping them in sync (or explicitly deciding they're allowed to diverge, and why) will matter once both parts of the project are active. This is also a natural fit for the PROV-O-style provenance modeling discussed in that earlier document — `Evidence` closely maps onto what PROV-O calls an entity generated by an activity (the retrieval step) associated with an agent (the retriever), and reusing that vocabulary instead of inventing new terms might save some duplicated design work later.

### Phase F — Equations

Currently:

```python
@dataclass
class MathBlock:
    expression: str
```

The newer model distinguishes a **proposed** equation from an **authoritative** one:

```python
from dataclasses import dataclass

@dataclass
class EquationProposal:
    id: str
    expression: str            # LaTeX math, e.g. "E = mc^2"
    proposed_by: str           # e.g. "llm" or a specific model/run identifier

@dataclass
class EquationProposalReference:
    proposal_id: str           # points at an EquationProposal, not yet accepted

@dataclass
class EquationOccurrence:
    equation_id: str           # the *accepted*, authoritative equation
    occurrence_id: str
    label: str | None = None
    caption: str | None = None
```

An example of what an accepted equation might look like once projected to LaTeX:

```latex
\begin{equation}
  \label{eq:mass_energy}
  E = mc^2
\end{equation}

As derived above, Equation~\ref{eq:mass_energy} shows the mass-energy equivalence.
```

**A note worth reading.** The proposal/occurrence split matters more here than it might in the citation case, because equations are a place where an LLM could plausibly generate something that's syntactically valid LaTeX math but mathematically wrong, and a reader has no easy way to tell the difference just by looking at typeset output — a beautifully rendered equation looks exactly as authoritative whether it's correct or not. Keeping `EquationProposal` as a distinct, clearly-provisional type (rather than letting a proposed equation quietly become an `EquationOccurrence` the moment it's typeset) is a real safeguard, but only if something downstream actually enforces the distinction — a review step, a test, or at minimum a visibly different rendering for unaccepted proposals. The type distinction alone, sitting in a Python dataclass, doesn't stop a bad equation from reaching a PDF; only a process built around that distinction does.

### Phase G — LaTeX as the last projection

The target end state:

```mermaid
flowchart TD
    Prop4["propositions"] --> DocModel4["Document Model"]
    Evid4["evidence"] --> DocModel4
    DocModel4 --> Para4["paragraph"]
    DocModel4 --> Eq4["equation"]
    DocModel4 --> Fig4["figure"]
    Para4 --> Cite4["citation"]
    Eq4 --> Label4["label"]
    Fig4 --> Source4["source"]
    Cite4 --> Proj4["LaTeX projection"]
    Label4 --> Proj4
    Source4 --> Proj4
    Proj4 --> Final4["LaTeX"]
```

Once this is real, LaTeX is no longer where semantic decisions happen — it's the last projection, not a design surface.

**A note worth reading.** I don't have much to add to this phase specifically beyond flagging that it's the cumulative payoff of everything above it, and it's only as trustworthy as the weakest link feeding into it — which right now is Phase E and Phase F, since neither is built yet. It's worth resisting the temptation to treat this diagram as already true just because it's been drawn out clearly.

## 6. The Recommended Sequence

```mermaid
flowchart TD
    L0["L0 Freeze current invariants (done)"] --> L1["L1 Reference / bibliography / provenance formatter (start here)"]
    L1 --> L2["L2 Context-specific LaTeX escaping"]
    L2 --> L3["L3 Simplify latex_builder into orchestration"]
    L3 --> Check1{{"Stop and reassess"}}
    Check1 --> L4["L4 Map old latex_ir to core Document"]
    L4 --> Check2{{"Stop and reassess"}}
    Check2 --> L5["L5 Determine canonical publication model"]
    L5 --> L6["L6 Citation / evidence semantic relationship"]
    L6 --> L7["L7 Equation occurrence rendering"]
    L7 --> L8["L8 Cross references"]
    L8 --> L9["L9 Figures / tables"]
    L9 --> L10["L10 Actual LaTeX compilation tests"]
```

The two reassessment points, after L3 and after L4, are deliberate. The plan is to stop and check whether the direction still makes sense with the evidence gathered so far, rather than executing the whole roadmap on momentum alone.

**A note worth reading.** Putting the reassessment points explicitly on the diagram, rather than leaving them as a verbal aside, is a small thing but worth keeping — a roadmap that only shows forward motion quietly encourages just continuing to the next box. I'd also gently question whether L10, "actual LaTeX compilation tests," should really be last. Compilation is the cheapest, fastest kind of feedback this whole plan can get (either the `.tex` file compiles to a PDF or it doesn't), and waiting until L10 to run it means every earlier step (L1 through L9) accumulates risk without that basic check. A lightweight version of L10 — even something as simple as "does the current output still compile" — run continuously from L1 onward, costs little and would catch a broken projection immediately instead of at the end of the whole sequence.

## 7. LaTeX Escaping and a Security Note

Because content in this pipeline can originate from an LLM, and ultimately gets written into `.tex` source that a real LaTeX engine compiles, escaping deserves more attention than a footnote. LaTeX treats ten characters as special:

```
# $ % & ~ _ ^ \ { }
```

A minimal escaping function, as a starting point:

```python
LATEX_SPECIAL_CHARS = {
    "\\": r"\textbackslash{}",
    "&": r"\&",
    "%": r"\%",
    "$": r"\$",
    "#": r"\#",
    "_": r"\_",
    "{": r"\{",
    "}": r"\}",
    "~": r"\textasciitilde{}",
    "^": r"\textasciicircum{}",
}

def escape_latex(text: str) -> str:
    # backslash must be handled first, or its replacement gets re-escaped
    result = text.replace("\\", "\uE000")  # temporary placeholder
    for char, replacement in LATEX_SPECIAL_CHARS.items():
        if char == "\\":
            continue
        result = result.replace(char, replacement)
    return result.replace("\uE000", LATEX_SPECIAL_CHARS["\\"])
```

**A note worth reading, and this one is important.** Escaping the ten special characters correctly is necessary but not sufficient. LaTeX has a feature called `\write18` (also exposed as `--shell-escape`), which lets a `.tex` document run arbitrary shell commands during compilation, if the LaTeX engine is invoked with shell escape enabled. Security researchers and the TeX community have documented this repeatedly: one widely cited CVE (CVE-2016-10243) showed that even engines running in a "restricted" shell-escape mode could be tricked into arbitrary code execution through one of the allowed helper programs, and general write-ups on the topic describe straightforward proof-of-concept documents that run shell commands the moment a `.tex` file is compiled, if shell escape is on. This matters directly for this project, because the content entering the LaTeX layer isn't hand-written by a trusted author — it passes through an LLM. Character escaping protects against malformed or broken *typesetting*; it does not, by itself, protect against a compilation environment that allows arbitrary command execution. The practical mitigation is simple and well-documented: compile with `-no-shell-escape` (or the equivalent `-shell-restricted` mode with an explicit allow-list) as a hard default in this project's build pipeline, not as an opt-in setting someone has to remember. This is worth treating as a required part of Phase A or L2, not an afterthought bolted on once the renderer is otherwise finished.

## 8. How This Connects to the Rest of the Project

The broader project — retrieval problems, an audit engine, dependency graphs, and eventually an audit engine for LLM-generated code, all described in the earlier semantic-graph wiki pages — shares a philosophy with everything in this document: build increasingly explicit semantic representations of things that would otherwise stay implicit in code or LLM output.

```mermaid
flowchart LR
    LLMOut["LLM output"] --> Markers["explicit semantic markers"]
    Markers --> Valid["validated semantic objects"]
    Valid --> Structure["validated document structure"]
    Structure --> Renderer5["deterministic renderer"]
```

The LLM can propose content. It should not silently determine the final structure. That principle is meant to hold all the way to the PDF — the same way, in the semantic-graph documents, the LLM-generated code is meant to be checked against explicit architectural rules rather than trusted by default.

**A note worth reading.** Naming this shared philosophy explicitly is useful, but it's worth being honest that "the LLM can propose, it shouldn't decide" is a design goal, not yet an enforced guarantee, in either the LaTeX pipeline or the audit-engine work. In the audit-engine documents, the actual rule-checking (G7) hadn't been built yet at the time of that report. Here, the equivalent enforcement point is whatever reviews or accepts an `EquationProposal` into an `EquationOccurrence`, or a proposed citation into a validated `CitationOccurrence` — and that review step isn't described anywhere in this plan yet. The principle is sound; the mechanism that would actually make it true still needs to be designed, in both places.

## 9. Final Statement

The direction stays the same: build toward a semantic document model where LaTeX is the final projection, not the place where meaning gets decided. What changes, after this review, is the order and the caution:

- Don't delete `latex_ir` yet.
- Don't rewrite the pipeline around `core.document_model` yet.
- Prove the newer model can represent everything the current path needs, one deliberately small step at a time, with real checkpoints to stop and reassess.
- Treat shell-escape safety as a required part of the plan, not an afterthought.

This is closer to a bridge than a rewrite, and it's closer to a hope I'm testing than a decision I've already validated.

---

## Further Reading

**Migration strategy**
- Fowler, M., original description of the Strangler Fig pattern for incremental legacy system replacement: https://martinfowler.com/bliki/StranglerFigApplication.html
- A concept summary of the pattern, its steps, and its trade-offs: https://concepts.dsebastien.net/concept/strangler-fig-pattern

**Document models and separating meaning from rendering**
- W3C, Document Object Model (DOM) overview — the general precedent for separating a document's structure/meaning from how it's displayed: https://www.w3.org/TR/WD-DOM/introduction.html
- W3C PROV-O specification, relevant to the Evidence/Source/Proposition modeling in Phase E: https://www.w3.org/TR/prov-o/

**LaTeX escaping and security**
- Wikibooks, LaTeX/Special Characters — the full list of characters requiring escaping and how: https://en.wikibooks.org/wiki/LaTeX/Special_Characters
- Write-up on `\write18` and the risks of `--shell-escape` on untrusted LaTeX input: https://0day.work/hacking-with-latex
- Arch Linux bug tracker, CVE-2016-10243 — arbitrary code execution via a restricted-shell-escape helper program, illustrating that even "restricted" modes have had real vulnerabilities: https://bugs.archlinux.org/task/53188
- ContextGarden, documentation of the `\write18` mechanism and why it's disabled by default: https://contextgarden.net/Write18

**Carried over from earlier wiki pages in this series (still relevant here)**
- W3C RDF primer, relevant background for the citation/evidence graph: https://www.w3.org/TR/rdf11-primer/
- Yamaguchi, F. et al., on Code Property Graphs — relevant background for why "what something is" vs. "how it's rendered/executed" separations tend to hold up well in practice: https://en.wikipedia.org/wiki/Code_property_graph

**Python and LaTeX tooling referenced in the snippets above**
- Python `dataclasses` module docs: https://docs.python.org/3/library/dataclasses.html
- Python `re` module docs, for the semantic-marker parser: https://docs.python.org/3/library/re.html
- LaTeX2e unofficial reference manual, `\write18` and shell-escape command-line options: https://latexref.xyz/
