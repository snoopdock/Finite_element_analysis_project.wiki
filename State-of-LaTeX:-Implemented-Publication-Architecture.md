
## Status

**Implementation checkpoint — October 2026**

The LaTeX/publication subsystem has reached a stable implementation checkpoint.

This page supersedes the earlier **“State of LaTeX: Where We Are and Where This Is Headed”** planning document. That document described a proposed migration from a LaTeX-shaped document pipeline toward a semantic-document architecture. The major publication-side parts of that migration have now been implemented and exercised through repeated repository and CI runs.

The current decision is therefore:

> **The LaTeX subsystem is sufficiently mature to freeze as a completed infrastructure phase and allow development effort to move to other repository subsystems.**

“Completed” here does not mean that the renderer can never be improved. It means that the LaTeX path now has the architectural boundaries, deterministic behavior, integrity checks, traceability, and compilation behavior required to stop treating it as an active blocker.

---

# 1. Why the LaTeX Work Was Undertaken

The original LaTeX path mixed several responsibilities:

- scientific/document meaning;
- rendering preparation;
- citation handling;
- identity;
- escaping;
- bibliography generation;
- LaTeX syntax;
- compilation behavior.

The architectural problem was not simply that some LaTeX output could be malformed.

The deeper problem was that renderer-oriented objects could gradually become accidental authorities for semantic information.

The target architecture was therefore:

```text
Scientific / Semantic State
            ↓
Canonical Document Model
            ↓
Renderer-Facing Projection
            ↓
LaTeX IR
            ↓
LaTeX Renderer
            ↓
Generated .tex
            ↓
Publication Integrity
            ↓
pdfLaTeX
            ↓
Validated PDF Artifact
```

The governing principle is:

```text
Before the LaTeX boundary:
    What should be published?

After the LaTeX boundary:
    How should LaTeX express it?
```

LaTeX is therefore a **projection and publication technology**, not an authority for scientific meaning.

---

# 2. Semantic Authority and Renderer Authority Are Separated

The repository now preserves the distinction between semantic identity and LaTeX representation.

Semantic objects own things such as:

```text
document identity
section identity
occurrence identity
equation identity
citation/source identity
relationships
ordering
publication intent
```

The LaTeX side owns things such as:

```text
commands
environments
escaping
labels
citation keys
package selection
TikZ syntax
layout
compilation
```

A LaTeX label is therefore a deterministic representation of an upstream identity.

It is not itself the identity.

Likewise:

```text
source_id
    ↓
LaTeX citation-key projection
    ↓
\cite{...}
```

The bibliography key is not allowed to replace the authoritative source identifier.

This separation is one of the central architectural outcomes of the LaTeX work.

---

# 3. Document-to-LaTeX Projection Is an Explicit Boundary

The publication path no longer depends on the renderer reconstructing document meaning from arbitrary prose.

The intended flow is now:

```text
Document
   ↓
structured publication objects
   ↓
LaTeX IR / renderer-facing representation
   ↓
LaTeX syntax
```

Publication-relevant objects can retain their upstream identities while being converted into renderer-specific representations.

This is particularly important for:

```text
Section
Equation
Citation
Cross-reference
Graph/publication view
Source
```

The LaTeX representation is downstream from those objects.

The renderer should not decide whether an equation is scientifically authoritative, whether a citation is relevant, or whether a claim is correct.

Those questions belong upstream.

---

# 4. Stable Semantic Identity Reaches the Artifact

Section identity is retained into generated LaTeX through deterministic labels.

Conceptually:

```text
Semantic Section UUID
        ↓
Renderer projection
        ↓
LaTeX label
```

For example, generated sections use labels of the form:

```latex
\section{...}
\label{sec:<semantic-uuid>}
```

The important property is not the exact label syntax.

The important property is:

> changing a section title does not need to redefine the section's semantic identity.

The same architectural rule applies to other publication objects where stable identity is required.

---

# 5. Mathematical Content Has a Controlled Rendering Path

Mathematical content is no longer treated as unrestricted plain text that may inject arbitrary LaTeX into the final artifact.

Typed mathematical content is the authoritative route for mathematical LaTeX.

Plain textual content is escaped separately.

This prevents accidental mixing of:

```text
semantic prose
```

with:

```text
LaTeX commands
```

The publication integrity layer also detects mathematical LaTeX that has leaked into places where semantic plain text was expected.

This is important because syntactically valid mathematics and scientifically valid mathematics are different problems.

The renderer is responsible for the first.

The scientific/audit system must eventually be responsible for the second.

---

# 6. Context-Specific Escaping Replaced Global Compatibility Hacks

The publication path was hardened so that escaping is handled deliberately rather than through broad global LaTeX overrides.

Obsolete compatibility mechanisms were removed from the canonical builder, including mechanisms that globally changed core LaTeX behavior.

The retained principle is:

```text
semantic content
      ↓
context-appropriate escaping
      ↓
valid LaTeX representation
```

rather than:

```text
generate unsafe LaTeX
      ↓
globally modify LaTeX until it accepts it
```

A conservative `\emergencystretch` allowance remains for line breaking, but broad paragraph relaxation such as global `\sloppy` is not part of the canonical publication path.

---

# 7. Citation Rendering Is Deterministic

Citation handling was changed so that authoritative source identity remains upstream.

The LaTeX citation key is a deterministic projection of `source_id`.

Its generation is independent of source retrieval order.

The relationship is:

```text
Authoritative source_id
          ↓
deterministic renderer mapping
          ↓
LaTeX citation key
          ↓
\cite{...}
          +
\bibitem{...}
```

Static publication validation verifies that bibliography and citation mappings remain internally valid.

It rejects conditions such as unresolved or duplicate bibliography keys.

---

# 8. Semantic Markers Must Be Fully Consumed Before Publication

Intermediate semantic markers are not permitted to leak into final `.tex`.

Publication integrity checks reject unresolved markers such as:

```text
[[CITE:...]]
[[REF:...]]
[[EQ:...]]
[[NEW_EQ:...]]
```

This gives the repository an important invariant:

> The final LaTeX artifact cannot silently contain unfinished semantic-processing instructions.

If a semantic transformation has not been completed, publication fails instead of treating the marker as ordinary prose.

---

# 9. Publication Integrity Is a Separate Gate

Generating `.tex` is not treated as sufficient evidence that publication succeeded.

The repository has an explicit publication-integrity stage.

Conceptually:

```text
Semantic document
      ↓
LaTeX IR
      ↓
Generated .tex
      ↓
Static publication audit
      ↓
Compilation
      ↓
Final log audit
      ↓
Validated artifact
```

Static validation checks for publication defects including:

```text
unconsumed semantic markers
invalid raw mathematical LaTeX in plain text
unresolved bibliography keys
duplicate bibliography keys
unresolved LaTeX labels
duplicate LaTeX labels
raw source identifiers leaking into prose
retired compatibility mechanisms
unresolved mathematical Unicode after projection
```

Validation is deliberately **fail-closed**.

The publication integrity layer rejects invalid output.

It does not silently rewrite invalid output and pretend that the generation succeeded.

---

# 10. LaTeX Compilation Uses Bounded Convergence

The original publication gate assumed that two `pdfLaTeX` passes were always sufficient.

Real documents demonstrated that this assumption was too rigid, particularly when tables of contents, references, labels, and citations required another pass to stabilize.

The compilation model now uses bounded convergence:

```text
minimum passes = 2
maximum passes = 5
```

After the minimum number of passes, additional compilation is permitted only when the remaining condition is genuinely convergence-related.

The system monitors the relevant auxiliary state, including files such as:

```text
.aux
.toc
.out
.lof
.lot
```

Successful completion requires both:

```text
stable auxiliary state
+
clean final LaTeX log
```

If legitimate convergence does not occur within the configured maximum, publication fails with a convergence error instead of looping indefinitely.

Non-convergence warnings are not simply retried until they disappear.

Real errors still fail immediately.

---

# 11. Final Compilation Is Strict

The final publication state rejects defects such as:

```text
fatal LaTeX errors
undefined references
undefined citations
remaining rerun requirements
overfull boxes
underfull boxes
other prohibited final warnings
```

The distinction is therefore:

```text
intermediate convergence warning
    may justify another bounded pass

final publication warning
    fails publication
```

This distinction was necessary to avoid both extremes:

```text
fail prematurely after exactly two passes
```

and:

```text
keep recompiling despite real defects
```

---

# 12. Publication Artifacts Carry a Machine-Readable Receipt

Successful publication produces a machine-readable publication manifest.

The manifest records publication provenance such as:

```text
source Git commit
pipeline cycle / iteration
state schema
semantic document identity/version
LaTeX IR contract version
TeX hash and size
PDF hash and size
static-audit result
compilation receipt
compilation/convergence information
```

The artifact is therefore not merely:

```text
output.pdf
```

It is closer to:

```text
validated publication artifact
+
machine-readable production receipt
```

This is important for future autonomous auditing.

---

# 13. Bibliography and Source Provenance Are Distinct Publication Views

The renderer supports both a normal bibliography and a provenance representation.

These serve different purposes.

The bibliography answers:

> Which sources are cited in the publication?

The provenance view answers:

> Which source records were retained by the document/evidence pipeline, and what retrieval metadata is associated with them?

The generated publication can therefore carry retrieval metadata such as:

```text
source identifier
title
source type/provider
retrieval time
```

The LaTeX renderer is capable of producing the provenance appendix and handling long source identifiers without breaking the document.

Whether every retained source **should** appear in provenance is an upstream evidence-policy question and is not a LaTeX renderer responsibility.

---

# 14. Graph / Conceptual Views Can Be Rendered

The publication path can receive graph-oriented publication objects and render them through TikZ.

This includes concept nodes and graph relationships when those relationships are present in the upstream semantic representation.

The current boundary is intentional:

```text
Semantic graph/view
        ↓
publication projection
        ↓
TikZ representation
```

TikZ does not determine the semantic relationships.

It only renders them.

If the semantic layer supplies nine concepts but zero relationships, the correct renderer behavior is to render the available concepts without inventing relationships.

That distinction will become important as graph development resumes elsewhere in the repository.

---

# 15. Feature-Driven LaTeX Construction

The LaTeX document shell is built according to the publication features required by the document instead of allowing arbitrary semantic content to decide package-level behavior.

Current generated artifacts demonstrate support for publication features such as:

```text
mathematics
tables
long tables
TikZ
citations
hyperlinks
UUID-backed labels
provenance appendices
```

Package decisions belong downstream of semantic publication intent.

This keeps LaTeX-specific dependencies from leaking upward into the canonical document model.

---

# 16. CI Treats Publication Failure as Pipeline Failure

Publication validation occurs before generated state is accepted as a successful autonomous pipeline result.

Conceptually:

```text
LLM / pipeline generation
        ↓
semantic assembly
        ↓
LaTeX projection
        ↓
publication integrity
        ↓
bounded compilation
        ↓
validated artifact
        ↓
successful generated-state commit
```

A broken publication is therefore not allowed to become a normal successful autonomous repository cycle.

This provides an important future foundation for autonomous audit and agent accountability.

---

# 17. Current Verification Checkpoint

The most recent continuation run established the current operational checkpoint:

```text
356 tests passed

13 semantic sections assembled

publication integrity passed

pdfLaTeX converged in 3 passes

generated publication completed successfully

branch commit:
1d7aa40
```

This run also exercised the citation/static-audit fixes introduced after false positives had been discovered around mathematical parenthetical notation.

Those fixes prevent ordinary mathematical expressions such as:

```text
(u_h, v_h)
(v_h)
```

from being misclassified as unresolved citation syntax.

The important conclusion is:

> The publication subsystem can now receive imperfect upstream scientific content without converting that imperfection into malformed LaTeX or an unstable compilation process.

---

# 18. What the LaTeX Subsystem Now Guarantees

Within its responsibility boundary, the subsystem is expected to provide:

1. deterministic semantic-to-renderer projection;
2. preservation of stable semantic identities where required;
3. controlled mathematical rendering;
4. context-sensitive escaping;
5. deterministic citation-key generation;
6. bibliography consistency;
7. semantic-marker consumption;
8. UUID-backed section labeling;
9. graph/TikZ publication support;
10. provenance rendering;
11. static `.tex` integrity checks;
12. strict final compilation auditing;
13. bounded multi-pass convergence;
14. machine-readable publication receipts;
15. CI enforcement of publication validity.

These are publication guarantees.

They are not scientific truth guarantees.

---

# 19. What the LaTeX Subsystem Does Not Guarantee

Several problems visible in generated documents are explicitly outside the renderer's responsibility.

The LaTeX subsystem does **not** decide whether:

```text
a scientific claim is correct;
an equation is mathematically correct;
a citation actually supports a claim;
a retrieved source is relevant;
a source is sufficiently authoritative;
a section is scientifically necessary;
two sections are semantically redundant;
a document outline is pedagogically well ordered;
a concept relationship is scientifically valid;
an LLM-generated explanation is an overgeneralization.
```

For example:

```text
Semantically poor section title
        ↓
valid \section{...}
```

is a successful renderer operation even though it may represent a failed upstream semantic decision.

Likewise:

```text
scientifically incorrect equation
        ↓
syntactically valid equation environment
```

is not evidence that the scientific statement is correct.

These distinctions are deliberate.

They prevent publication infrastructure from becoming a hidden scientific reasoning engine.

---

# 20. Remaining Issues Belong Upstream

The latest generated documents reveal issues such as:

```text
semantic repetition
weak document ordering
duplicate scientific explanations
source/evidence contamination
missing concept relationships
insufficient claim-to-evidence discipline
scientific overgeneralization
```

These should not trigger another LaTeX redesign.

They belong to future work in:

```text
semantic graphs
evidence architecture
scientific audit
content audit
claim/evidence relationships
autonomous quality control
```

This is an important milestone conclusion.

The fact that malformed scientific structure can now produce **valid and traceable LaTeX** means the renderer boundary is doing its job.

The next subsystem must improve the structure and meaning being supplied to it.

---

# 21. Frozen LaTeX Responsibility Boundary

For future development, the current publication boundary should be treated as stable.

The LaTeX subsystem may be reopened when evidence demonstrates a genuine renderer/publication defect, for example:

```text
valid IR produces invalid LaTeX
semantic identity is lost during projection
escaping corrupts content
citation mapping becomes nondeterministic
valid references cannot converge
publication integrity misses malformed output
renderer mutates semantic meaning
compilation behavior becomes nondeterministic
```

It should **not** be reopened merely because:

```text
the prose is repetitive
the science is weak
the evidence is irrelevant
the outline is poor
the graph has missing relationships
a claim is unsupported
```

Those are upstream defects.

---

# 22. Relationship to the Next Repository Phase

The LaTeX work established a useful pattern for the rest of the autonomous repository:

```text
explicit semantic input
        ↓
deterministic transformation
        ↓
machine-readable validation
        ↓
artifact
        ↓
traceable receipt
```

The next major direction can apply the same philosophy to **graphs and autonomous auditing**.

Two future audit families are particularly relevant:

```text
LLM-generated code
        ↓
Code Audit
```

and:

```text
LLM-generated scientific/document content
        ↓
Scientific Content Audit
```

The graph layer can eventually provide the traceability backbone connecting:

```text
generation
change
dependency
evidence
claim
test
audit
finding
decision
publication
```

The completed LaTeX subsystem becomes a downstream consumer of those audited semantic structures rather than the place where their correctness is determined.

---

# 23. Final State

The original objective was to move from:

```text
LLM/content
    ↓
LaTeX-oriented structures
    ↓
hope the document works
```

toward:

```text
Semantic document
      ↓
explicit renderer projection
      ↓
deterministic LaTeX
      ↓
static integrity validation
      ↓
bounded compilation convergence
      ↓
strict final audit
      ↓
traceable publication artifact
```

That publication architecture is now sufficiently implemented and validated to serve as the repository's stable LaTeX foundation.

The appropriate next action is therefore:

> **Freeze the LaTeX/publication subsystem as the current validated baseline and move active architecture work to graphs and autonomous auditing.**

Future LaTeX changes should be driven by demonstrated publication-boundary defects or genuinely new publication capabilities, not by upstream scientific-content problems.