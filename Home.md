# FEA Knowledge Base Pipeline — Wiki

Welcome to the architectural and educational wiki for the FEA Knowledge Base Pipeline. 

## What This Project Does

This repository contains an automated system that builds a comprehensive Finite Element Method (FEM) guideline by continuously searching academic sources (arXiv, Wikipedia), extracting knowledge using Large Language Models (Cloudflare Workers AI), and synthesizing it into a LaTeX document.

While the end goal is an FEM textbook, the true engineering value of this repository lies in **two standalone, reusable modules** that solve the most common and frustrating problems in LLM application development.
## Documentation Map
# FEA Knowledge Base Pipeline — Documentation Map

> **Wiki index · 8 October 2026**  
> 32 linked articles plus this homepage. Pages are grouped by subject rather than by GitHub’s alphabetical sidebar.

This wiki documents the development of the **Finite Element Analysis / Scientific Reasoning Repository**: its early automated LLM-to-LaTeX pipeline, the evolution of its architecture, semantic integrity and auditing, scientific publication, and the G-series semantic graph work.

**Repository:** [Finite_element_analysis_project](https://github.com/snoopdock/Finite_element_analysis_project) · **Wiki:** [All pages](https://github.com/snoopdock/Finite_element_analysis_project/wiki) · **Code and setup:** [README](https://github.com/snoopdock/Finite_element_analysis_project#readme)

## Choose your reading path

| Goal | Recommended starting point |
| --- | --- |
| Understand the project and original workflow | [Architecture Overview](https://github.com/snoopdock/Finite_element_analysis_project/wiki/Architecture-Overview) |
| Learn the semantic design rationale | [Semantics as an Architectural Foundation for the Scientific Reasoning Repository](https://github.com/snoopdock/Finite_element_analysis_project/wiki/Semantics-as-an-Architectural-Foundation-for-the-Scientific-Reasoning-Repository) |
| Follow architectural development | [Evolution of the Repository Architecture ‐ Part 1](https://github.com/snoopdock/Finite_element_analysis_project/wiki/Evolution-of-the-Repository-Architecture-%E2%80%90-Part-1) |
| Understand the publication system | [State of LaTeX: Implemented Publication Architecture](https://github.com/snoopdock/Finite_element_analysis_project/wiki/State-of-LaTeX:-Implemented-Publication-Architecture) |
| Review completed semantic milestones | [Semantic Graph Architecture : G1 Completion Report](https://github.com/snoopdock/Finite_element_analysis_project/wiki/Semantic-Graph-Architecture-:-G1-Completion-Report) → [G2 Completion Report](https://github.com/snoopdock/Finite_element_analysis_project/wiki/G2-Completion-Report) |
| Explore G3 graph reasoning | [G3 : Semantic Networks and Graph Evolution](https://github.com/snoopdock/Finite_element_analysis_project/wiki/G3-:-Semantic-Networks-and-Graph-Evolution) → [G3.0 : Semantic Graph Reasoning Engine Foundation](https://github.com/snoopdock/Finite_element_analysis_project/wiki/G3.0-:-Semantic-Graph-Reasoning-Engine-Foundation) |

## Documentation map

```text
FEA Knowledge Base Pipeline
├── Foundation and original LLM pipeline
│   ├── Architecture, provider response extraction, JSON parsing
│   └── Troubleshooting and design audits
├── Repository evolution
│   └── Evolution of the Repository Architecture — Parts 1–11
├── Scientific publication
│   └── State of LaTeX → Implemented Publication Architecture
└── Semantic reasoning and graph systems
    ├── Semantic foundation and architectural decision
    ├── G1 → G2.5/G2.75 → G2 completion documentation
    └── G3: foundations, reasoning engine, research, integration
```

> **Reading note:** The pages span different development stages. Historical descriptions should not automatically be treated as the latest implementation contract. Prefer the relevant implementation/completion document and repository tests when determining current behavior.

## Complete wiki directory

### 1. Start here — system foundations

- [Architecture Overview](https://github.com/snoopdock/Finite_element_analysis_project/wiki/Architecture-Overview) — The original pipeline architecture and module boundaries.
- [Semantics as an Architectural Foundation for the Scientific Reasoning Repository](https://github.com/snoopdock/Finite_element_analysis_project/wiki/Semantics-as-an-Architectural-Foundation-for-the-Scientific-Reasoning-Repository) — Why explicit scientific semantics underpins the repository.
- [Design Decisions & Audits](https://github.com/snoopdock/Finite_element_analysis_project/wiki/Design-Decisions-%26-Audits) — Engineering decisions, reviews, and audit rationale.

### 2. Original LLM pipeline — reusable components and operations

- [The Response Extraction Problem](https://github.com/snoopdock/Finite_element_analysis_project/wiki/The-Response-Extraction-Problem) — Extracting model text from provider-specific response envelopes.
- [The JSON Parsing Problem](https://github.com/snoopdock/Finite_element_analysis_project/wiki/The-JSON-Parsing-Problem) — Parsing malformed or inconsistent LLM-produced JSON.
- [Troubleshooting Guide](https://github.com/snoopdock/Finite_element_analysis_project/wiki/Troubleshooting-Guide) — Diagnosing pipeline failures and operational problems.

### 3. Repository architecture evolution — chronological series

- [Evolution of the Repository Architecture ‐ Part 1](https://github.com/snoopdock/Finite_element_analysis_project/wiki/Evolution-of-the-Repository-Architecture-%E2%80%90-Part-1) — Chronological architecture history, part 1.
- [Evolution of the Repository Architecture ‐ Part 2](https://github.com/snoopdock/Finite_element_analysis_project/wiki/Evolution-of-the-Repository-Architecture-%E2%80%90-Part-2) — Chronological architecture history, part 2.
- [Evolution of the Repository Architecture ‐ Part 3](https://github.com/snoopdock/Finite_element_analysis_project/wiki/Evolution-of-the-Repository-Architecture-%E2%80%90-Part-3) — Chronological architecture history, part 3.
- [Evolution of the Repository Architecture ‐ Part 4](https://github.com/snoopdock/Finite_element_analysis_project/wiki/Evolution-of-the-Repository-Architecture-%E2%80%90-Part-4) — Chronological architecture history, part 4.
- [Evolution of the Repository Architecture ‐ Part 5](https://github.com/snoopdock/Finite_element_analysis_project/wiki/Evolution-of-the-Repository-Architecture-%E2%80%90-Part-5) — Chronological architecture history, part 5.
- [Evolution of the Repository Architecture ‐ Part 6](https://github.com/snoopdock/Finite_element_analysis_project/wiki/Evolution-of-the-Repository-Architecture-%E2%80%90-Part-6) — Chronological architecture history, part 6.
- [Evolution of the Repository Architecture ‐ Part 7](https://github.com/snoopdock/Finite_element_analysis_project/wiki/Evolution-of-the-Repository-Architecture-%E2%80%90-Part-7) — Chronological architecture history, part 7.
- [Evolution of the Repository Architecture ‐ Part 8](https://github.com/snoopdock/Finite_element_analysis_project/wiki/Evolution-of-the-Repository-Architecture-%E2%80%90-Part-8) — Chronological architecture history, part 8.
- [Evolution of the Repository Architecture ‐ Part 9](https://github.com/snoopdock/Finite_element_analysis_project/wiki/Evolution-of-the-Repository-Architecture-%E2%80%90-Part-9) — Chronological architecture history, part 9.
- [Evolution of the Repository Architecture ‐ Part 10](https://github.com/snoopdock/Finite_element_analysis_project/wiki/Evolution-of-the-Repository-Architecture-%E2%80%90-Part-10) — Chronological architecture history, part 10.
- [Evolution of the Repository Architecture ‐ Part 11](https://github.com/snoopdock/Finite_element_analysis_project/wiki/Evolution-of-the-Repository-Architecture-%E2%80%90-Part-11) — Chronological architecture history, part 11.

### 4. LaTeX and publication architecture

- [State of LaTeX](https://github.com/snoopdock/Finite_element_analysis_project/wiki/State-of-LaTeX) — Earlier status and design of the LaTeX output system.
- [State of LaTeX: Implemented Publication Architecture](https://github.com/snoopdock/Finite_element_analysis_project/wiki/State-of-LaTeX:-Implemented-Publication-Architecture) — Implemented publication structure and supporting architecture.

### 5. Semantic architecture — decisions, audits, and completed milestones

- [Semantic Graph Architecture Decision](https://github.com/snoopdock/Finite_element_analysis_project/wiki/Semantic-Graph-Architecture-Decision) — Foundational semantic-graph architectural decision.
- [Semantic Graph Architecture : G1 Completion Report](https://github.com/snoopdock/Finite_element_analysis_project/wiki/Semantic-Graph-Architecture-:-G1-Completion-Report) — G1 completion and its architectural baseline.
- [Semantic Audit Architecture After G2.5](https://github.com/snoopdock/Finite_element_analysis_project/wiki/Semantic-Audit-Architecture-After-G2.5) — Audit architecture following the G2.5 stage.
- [G2.75 ‐‐‐ Semantic Integrity Layer Completion Report](https://github.com/snoopdock/Finite_element_analysis_project/wiki/G2.75-%E2%80%90%E2%80%90%E2%80%90-Semantic-Integrity-Layer-Completion-Report) — Completion report for the semantic integrity layer.
- [G2 Completion Report](https://github.com/snoopdock/Finite_element_analysis_project/wiki/G2-Completion-Report) — Consolidated report on G2 completion.

### 6. G3 — graph architecture and reasoning

- [G3 : Semantic Networks and Graph Evolution](https://github.com/snoopdock/Finite_element_analysis_project/wiki/G3-:-Semantic-Networks-and-Graph-Evolution) — Direction and scope of semantic-network evolution.
- [G3: Semantic Graph Foundations](https://github.com/snoopdock/Finite_element_analysis_project/wiki/G3:-Semantic-Graph-Foundations) — Basic graph concepts, boundaries, and foundational contracts.
- [G3: Semantic Graph Foundations and G3 Evolution](https://github.com/snoopdock/Finite_element_analysis_project/wiki/G3:-Semantic-Graph-Foundations-and-G3-Evolution) — How the foundations connect to subsequent graph work.
- [G3: Neural‐Symbolic Graph Reasoning](https://github.com/snoopdock/Finite_element_analysis_project/wiki/G3:-Neural%E2%80%90Symbolic-Graph-Reasoning) — Neural-symbolic reasoning concepts and architectural boundaries.
- [G3.0 : Semantic Graph Reasoning Engine Foundation](https://github.com/snoopdock/Finite_element_analysis_project/wiki/G3.0-:-Semantic-Graph-Reasoning-Engine-Foundation) — G3.0 implementation foundation and contracts.

- [G3: Revised Roadmap](https://github.com/snoopdock/Finite_element_analysis_project/wiki/G3:-Revised-Roadmap)
- [G3: Completion Record](https://github.com/snoopdock/Finite_element_analysis_project/wiki/G3:-Completion-Record)

### 7. G3 — literature reviews and integration notes

- [G3: Graph Neural Networks Meet Neural‐Symbolic Computing — Review and Impact on G3](https://github.com/snoopdock/Finite_element_analysis_project/wiki/G3:-Graph-Neural-Networks-Meet-Neural%E2%80%90Symbolic-Computing-%E2%80%94-Review-and-Impact-on-G3) — Research review and implications for candidate knowledge and verification.
- [G3: Graph‐Theoretic Modeling of Large‐Scale Semantic Networks — Review and Impact on G3](https://github.com/snoopdock/Finite_element_analysis_project/wiki/G3:-Graph%E2%80%90Theoretic-Modeling-of-Large%E2%80%90Scale-Semantic-Networks-%E2%80%94-Review-and-Impact-on-G3) — Graph-theoretic literature review and implications for G3.
- [Neurosymbolic Code Auditing — Architectural Integration Notes for the Semantic Graph Engine](https://github.com/snoopdock/Finite_element_analysis_project/wiki/Neurosymbolic-Code-Auditing-%E2%80%94-Architectural-Integration-Notes-for-the-Semantic-Graph-Engine) — Integration guidance for graph reasoning and code auditing.

## Suggested sequential paths

**Architecture history:** [Evolution of the Repository Architecture ‐ Part 1](https://github.com/snoopdock/Finite_element_analysis_project/wiki/Evolution-of-the-Repository-Architecture-%E2%80%90-Part-1) → [Evolution of the Repository Architecture ‐ Part 2](https://github.com/snoopdock/Finite_element_analysis_project/wiki/Evolution-of-the-Repository-Architecture-%E2%80%90-Part-2) → [Evolution of the Repository Architecture ‐ Part 3](https://github.com/snoopdock/Finite_element_analysis_project/wiki/Evolution-of-the-Repository-Architecture-%E2%80%90-Part-3) → [Evolution of the Repository Architecture ‐ Part 4](https://github.com/snoopdock/Finite_element_analysis_project/wiki/Evolution-of-the-Repository-Architecture-%E2%80%90-Part-4) → [Evolution of the Repository Architecture ‐ Part 5](https://github.com/snoopdock/Finite_element_analysis_project/wiki/Evolution-of-the-Repository-Architecture-%E2%80%90-Part-5) → [Evolution of the Repository Architecture ‐ Part 6](https://github.com/snoopdock/Finite_element_analysis_project/wiki/Evolution-of-the-Repository-Architecture-%E2%80%90-Part-6) → [Evolution of the Repository Architecture ‐ Part 7](https://github.com/snoopdock/Finite_element_analysis_project/wiki/Evolution-of-the-Repository-Architecture-%E2%80%90-Part-7) → [Evolution of the Repository Architecture ‐ Part 8](https://github.com/snoopdock/Finite_element_analysis_project/wiki/Evolution-of-the-Repository-Architecture-%E2%80%90-Part-8) → [Evolution of the Repository Architecture ‐ Part 9](https://github.com/snoopdock/Finite_element_analysis_project/wiki/Evolution-of-the-Repository-Architecture-%E2%80%90-Part-9) → [Evolution of the Repository Architecture ‐ Part 10](https://github.com/snoopdock/Finite_element_analysis_project/wiki/Evolution-of-the-Repository-Architecture-%E2%80%90-Part-10) → [Evolution of the Repository Architecture ‐ Part 11](https://github.com/snoopdock/Finite_element_analysis_project/wiki/Evolution-of-the-Repository-Architecture-%E2%80%90-Part-11)  

**Semantic-graph program:** [Semantic Graph Architecture Decision](https://github.com/snoopdock/Finite_element_analysis_project/wiki/Semantic-Graph-Architecture-Decision) → [Semantic Graph Architecture : G1 Completion Report](https://github.com/snoopdock/Finite_element_analysis_project/wiki/Semantic-Graph-Architecture-:-G1-Completion-Report) → [Semantic Audit Architecture After G2.5](https://github.com/snoopdock/Finite_element_analysis_project/wiki/Semantic-Audit-Architecture-After-G2.5) → [G2.75 ‐‐‐ Semantic Integrity Layer Completion Report](https://github.com/snoopdock/Finite_element_analysis_project/wiki/G2.75-%E2%80%90%E2%80%90%E2%80%90-Semantic-Integrity-Layer-Completion-Report) → [G2 Completion Report](https://github.com/snoopdock/Finite_element_analysis_project/wiki/G2-Completion-Report) → [G3 : Semantic Networks and Graph Evolution](https://github.com/snoopdock/Finite_element_analysis_project/wiki/G3-:-Semantic-Networks-and-Graph-Evolution) → [G3.0 : Semantic Graph Reasoning Engine Foundation](https://github.com/snoopdock/Finite_element_analysis_project/wiki/G3.0-:-Semantic-Graph-Reasoning-Engine-Foundation)  

**Scientific publication:** [State of LaTeX](https://github.com/snoopdock/Finite_element_analysis_project/wiki/State-of-LaTeX) → [State of LaTeX: Implemented Publication Architecture](https://github.com/snoopdock/Finite_element_analysis_project/wiki/State-of-LaTeX:-Implemented-Publication-Architecture)

## Maintenance conventions

- Keep this homepage as a navigation map; put detailed technical arguments in their topic pages.
- Add each new wiki page to one topical section and update the page count and date.
- Preserve historical milestones; label planned capabilities separately from implemented and verified work.
- Cross-link milestone reports to architectural decisions, evidence reviews, and relevant tests.
- Use stable page titles or update their links here if a wiki page is renamed.

---

*This index reflects the 32 article links visible from the GitHub Wiki on 8 October 2026. It is an editorial navigation guide, not a claim that every historical page describes the current code.*





## Foundational Literature & References

The architecture of the parsing and extraction modules is heavily informed by academic research on LLM self-correction and industrial best practices for constrained generation. 

**Academic Papers:**
*   [Self-Refine: Iterative Refinement with Self-Feedback](https://arxiv.org/abs/2303.17651) (Madaan et al., NeurIPS 2023) — *Basis for feeding specific parser errors back to the LLM during retry.*
*   [Let Me Speak Freely? Impact of Format Restrictions on LLMs](https://arxiv.org/abs/2404.14394) (2024) — *Demonstrates that strict JSON formatting degrades reasoning, justifying our content-agnostic parser.*
*   [CRITIC: LLMs Can Self-Correct with Tool-Interactive Critiquing](https://arxiv.org/abs/2305.11738) (Gou et al., ICLR 2024) — *Inspiration for tool-augmented self-correction in our repair phase.*
*   [Reflexion: Language Agents with Verbal Reinforcement Learning](https://arxiv.org/abs/2303.11366) (Shinn et al., NeurIPS 2023) — *Foundational concepts for verbal self-reflection without weight updates.*
*   [Efficient Guided Generation for LLMs](https://arxiv.org/abs/2307.09702) (2023) — *The theory behind finite-state machine constrained decoding (implemented in tools like Outlines).*

**Libraries & Industry Standards:**
*   [Instructor](https://github.com/jxnl/instructor) — *Pydantic-based structured output extraction with retry logic.*
*   [Outlines](https://github.com/dottxt-ai/outlines) — *Constrained decoding using regex and grammars.*
*   [SGLang](https://github.com/sgl-project/sglang) — *Structured generation language and RadixAttention.*
*   [OpenAI Structured Outputs](https://platform.openai.com/docs/guides/structured-outputs) — *Industry standard for JSON schema enforcement.*

# Repository Structure — `stage1/section-uuids`

> **Source:** uploaded ZIP snapshot of the `stage1/section-uuids` branch. This page represents the contents of the supplied archive, **not a continuously synchronized view of GitHub HEAD**. No commit SHA was supplied in the archive.

**Repository:** [Finite_element_analysis_project](https://github.com/snoopdock/Finite_element_analysis_project)  
**Branch:** [`stage1/section-uuids`](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids)  
**Snapshot inventory:** **815 files** across **77 directories** (including nested directories).

## Contents

1. [Architectural overview](#architectural-overview)
2. [Repository tree — navigational view](#repository-tree--navigational-view)
3. [Directory responsibilities](#directory-responsibilities)
4. [Full file-by-file tree](#full-file-by-file-tree)
5. [Reproduce and maintain this page](#reproduce-and-maintain-this-page)

## Architectural overview

The branch is organized around a research-to-publication pipeline, with separate areas for semantic analysis, verification and auditing, specifications, formal reasoning, tests, and automation. **Folder descriptions below are architectural interpretations of the observed filenames**, not claims that every capability is fully integrated or operational.

```mermaid
flowchart LR
    R["Research & sources"] --> A["Analysis"]
    A --> C["Core models & state"]
    C --> P["Processing"]
    P --> W["Writing"]
    W --> O["Output & artifacts"]
    S["Specs & contracts"] -. "constrain" .-> A
    S -. "constrain" .-> P
    F["Formal verification"] -. "assess" .-> C
    V["Audit engine"] -. "inspect" .-> O
    T["Tests & CI"] -. "validate" .-> P
    T -. "validate" .-> A
```

This diagram is a conceptual orientation, **not an extracted runtime dependency graph**.

## Repository tree — navigational view

Below, each major directory is shown with its nested directory hierarchy and file count. The exhaustive listing follows in [Full file-by-file tree](#full-file-by-file-tree).

```text
Finite_element_analysis_project/  [branch: stage1/section-uuids]
├── .github/  (7 files)
│   └── workflows/
│       └── archive/
├── .gitignore
├── LICENSE
├── PR_STAGE_REPORT.md
├── README.md
├── STAGE5_STATUS.md
├── STAGE_REPORT.md
├── analysis/  (76 files)
├── artifacts/  (1 files)
├── audit_engine/  (88 files)
│   └── analyzers/
│   └── core/
│   └── semantic_audit/
│       └── analyzers/
│       └── core/
│       └── evolution/
│       └── extractors/
│       └── findings/
│       └── graph/
│           └── analysis/
│           └── backend/
│           └── queries/
│       └── promotion/
│       └── reports/
│       └── rules/
│       └── verification/
├── audits/  (3 files)
│   └── fixtures/
├── config/  (2 files)
├── config.semantic_verification.example.yaml
├── config.yaml
├── core/  (44 files)
│   └── __pycache__/
├── docs/  (134 files)
│   └── architecture/
│   └── decisions/
│       └── L1-L23-ADRs/
│   └── milestones/
│   └── schemas/
│   └── wiki/
├── formal/  (31 files)
│   └── certificates/
│   └── cpsat/
│       └── problems/
│   └── lean/
│       └── FEA/
│           └── FEM/
│           └── Pipeline/
│           └── Verification/
│       └── tests/
│   └── sat/
│       └── problems/
│   └── smt/
│       └── problems/
├── main.py
├── output/  (13 files)
│   └── formal/
│       └── cpsat_results/
│       └── lean_proofs/
│       └── sat_results/
│       └── smt_results/
├── processing/  (34 files)
├── providers/  (3 files)
├── pyproject.toml
├── requirements.txt
├── research/  (14 files)
├── scripts/  (159 files)
├── specs/  (77 files)
│   └── contracts/
│   └── decisions/
│   └── rules/
│       └── architecture/
│       └── provenance/
│       └── scientific/
│   └── schemas/
├── state/  (4 files)
│   └── iteration_history/
├── tests/  (94 files)
│   └── __pycache__/
│   └── semantic_domain_verification/
│   └── semantic_graph/
│   └── semantic_graph_evolution/
│   └── semantic_verification/
├── tools/  (6 files)
├── utils/  (4 files)
├── writing/  (10 files)
```

## Directory responsibilities

| Path | Files | Purpose / observed contents |
|---|---:|---|
| [`.github/`](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/.github) | 7 | GitHub Actions CI pipelines and workflow configuration. |
| [`analysis/`](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/analysis) | 76 | Semantic analysis, proposition and evidence lifecycle, retrieval attention, verification and planning. |
| [`artifacts/`](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/artifacts) | 1 | Artifact-related tracked files; see exact file inventory. |
| [`audit_engine/`](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/audit_engine) | 88 | Audit framework including semantic auditing and analyzers. |
| [`audits/`](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/audits) | 3 | Audit inputs and fixtures. |
| [`config/`](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/config) | 2 | Configuration modules and configuration support. |
| [`core/`](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/core) | 44 | Core domain and data structures. |
| [`docs/`](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/docs) | 134 | Architecture notes, decisions (ADRs), schemas, milestones and wiki source documents. |
| [`formal/`](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/formal) | 31 | Formal reasoning resources including Lean, SAT, SMT, CP-SAT and certificates. |
| [`output/`](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/output) | 13 | Output generation assets and formal output files tracked in the archive. |
| [`processing/`](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/processing) | 34 | Document and semantic processing components. |
| [`providers/`](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/providers) | 3 | Provider integrations and adapters. |
| [`research/`](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/research) | 14 | Research and collection modules. |
| [`scripts/`](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/scripts) | 159 | Operational, validation, migration, quality and tooling scripts. |
| [`specs/`](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/specs) | 77 | Normative specifications, contracts, rules and schemas. |
| [`state/`](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/state) | 4 | State management and iteration history. |
| [`tests/`](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/tests) | 94 | Unit and integration-style tests, including semantic verification and graph evolution. |
| [`tools/`](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/tools) | 6 | Development and operational tools. |
| [`utils/`](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/utils) | 4 | Shared helpers. |
| [`writing/`](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/writing) | 10 | Writing, composition and publication pipeline modules. |

### Entry points and root configuration

| File | Description |
|---|---|
| [`.gitignore`](https://github.com/snoopdock/Finite_element_analysis_project/blob/stage1/section-uuids/.gitignore) | Git ignore patterns |
| [`LICENSE`](https://github.com/snoopdock/Finite_element_analysis_project/blob/stage1/section-uuids/LICENSE) | License text |
| [`PR_STAGE_REPORT.md`](https://github.com/snoopdock/Finite_element_analysis_project/blob/stage1/section-uuids/PR_STAGE_REPORT.md) | Pull request stage report |
| [`README.md`](https://github.com/snoopdock/Finite_element_analysis_project/blob/stage1/section-uuids/README.md) | Project introduction |
| [`STAGE5_STATUS.md`](https://github.com/snoopdock/Finite_element_analysis_project/blob/stage1/section-uuids/STAGE5_STATUS.md) | Stage 5 status |
| [`STAGE_REPORT.md`](https://github.com/snoopdock/Finite_element_analysis_project/blob/stage1/section-uuids/STAGE_REPORT.md) | Stage report |
| [`config.semantic_verification.example.yaml`](https://github.com/snoopdock/Finite_element_analysis_project/blob/stage1/section-uuids/config.semantic_verification.example.yaml) | Semantic verification example configuration |
| [`config.yaml`](https://github.com/snoopdock/Finite_element_analysis_project/blob/stage1/section-uuids/config.yaml) | Primary YAML configuration |
| [`main.py`](https://github.com/snoopdock/Finite_element_analysis_project/blob/stage1/section-uuids/main.py) | Top-level Python entry point |
| [`pyproject.toml`](https://github.com/snoopdock/Finite_element_analysis_project/blob/stage1/section-uuids/pyproject.toml) | Python project metadata and tooling configuration |
| [`requirements.txt`](https://github.com/snoopdock/Finite_element_analysis_project/blob/stage1/section-uuids/requirements.txt) | Python dependency list |

## Full file-by-file tree

All **815 tracked archive files** are listed below, grouped by root directory. Directory headings link to the branch. Expand a section to browse its exact file names and nesting. Entries such as `__pycache__` are retained because they exist in the supplied ZIP; they are not endorsements of recommended version-control practice.

<details>
<summary><strong>.github/</strong> — 7 files</summary>

[Open `.github/` on GitHub](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/.github)

```text
.github/
    └── workflows/
        ├── archive/
        │   └── null.txt
        ├── 06_semantic_verification_validation.yml
        ├── 07_semantic_domain_verification_validation.yml
        ├── 08_semantic_graph_evolution_validation.yml
        ├── 09_semantic_incremental_reverification_validation.yml
        ├── FEA-pipeline.yml
        └── latex-audit.yml
```

</details>

<details>
<summary><strong>analysis/</strong> — 76 files</summary>

[Open `analysis/` on GitHub](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/analysis)

```text
analysis/
    ├── __init__.py
    ├── acquisition_adapter.py
    ├── acquisition_request_formulation.py
    ├── assertion_provenance.py
    ├── citation_validator.py
    ├── concept_relationship_analyzer.py
    ├── concept_relationship_autonomous_cycle.py
    ├── concept_relationship_cycle.py
    ├── concept_relationship_evidence.py
    ├── concept_relationship_ledger.py
    ├── concept_relationship_promotion_adapter.py
    ├── concept_relationship_queue.py
    ├── concept_relationship_service.py
    ├── concept_relationship_verification_cycle.py
    ├── concept_relationship_verifier.py
    ├── context_enrichment.py
    ├── correction_planner.py
    ├── document_semantic_review.py
    ├── epistemic_state.py
    ├── equivalence_checker.py
    ├── evidence_characterization.py
    ├── evidence_characterization_extractor.py
    ├── evidence_independence.py
    ├── evidence_locations.py
    ├── evidence_relation_identity.py
    ├── evidence_relation_integrity.py
    ├── evidence_relation_policy.py
    ├── evidence_relationships.py
    ├── evidence_relevance.py
    ├── evidence_support.py
    ├── fit_criteria.py
    ├── gap_detector.py
    ├── iteration_history.py
    ├── marking_strategy.py
    ├── negative_knowledge.py
    ├── oaa_loop.py
    ├── oaa_policy.py
    ├── perspective_analyzer.py
    ├── perspective_candidates.py
    ├── perspective_ledger.py
    ├── perspective_registry.py
    ├── perspective_service.py
    ├── perspective_signature.py
    ├── policy_oaa_loop.py
    ├── proposition_causal_status.py
    ├── proposition_lifecycle.py
    ├── proposition_lifecycle_store.py
    ├── proposition_temporal_status.py
    ├── provenance_trace.py
    ├── relationship_support.py
    ├── research_planning_decision.py
    ├── retrieval_attention_context.py
    ├── retrieval_attention_lifecycle.py
    ├── retrieval_attention_lifecycle_replay.py
    ├── retrieval_attention_pipeline.py
    ├── retrieval_attention_planning_signal.py
    ├── retrieval_attention_policy.py
    ├── retrieval_attention_replay.py
    ├── retrieval_attention_runtime.py
    ├── retrieval_coverage.py
    ├── retrieval_event.py
    ├── retrieval_replay.py
    ├── run_concept_relationship_analysis.py
    ├── scientific_attention.py
    ├── scientific_context.py
    ├── scope_aware_contradiction.py
    ├── scope_inheritance_policy.py
    ├── semantic_feedback.py
    ├── semantic_field_ownership.py
    ├── semantic_verifier.py
    ├── validity_context_mapping.py
    ├── validity_extractor.py
    ├── validity_scope.py
    ├── validity_scope_conflicts.py
    ├── writing_indicator.py
    └── writing_policy.py
```

</details>

<details>
<summary><strong>artifacts/</strong> — 1 files</summary>

[Open `artifacts/` on GitHub](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/artifacts)

```text
artifacts/
    └── quality_report.json
```

</details>

<details>
<summary><strong>audit_engine/</strong> — 88 files</summary>

[Open `audit_engine/` on GitHub](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/audit_engine)

```text
audit_engine/
    ├── analyzers/
    │   ├── ast_extractor.py
    │   └── symbol_classifier.py
    ├── core/
    │   └── models.py
    ├── semantic_audit/
    │   ├── analyzers/
    │   │   └── symbol_classifier.py
    │   ├── core/
    │   │   ├── models.py
    │   │   └── semantic_graph.py
    │   ├── evolution/
    │   │   ├── __init__.py
    │   │   ├── _freeze.py
    │   │   ├── delta.py
    │   │   ├── impact.py
    │   │   ├── incremental.py
    │   │   ├── invalidation.py
    │   │   ├── memory.py
    │   │   ├── memory_queries.py
    │   │   ├── propagation.py
    │   │   ├── reverification.py
    │   │   ├── serialization.py
    │   │   ├── service.py
    │   │   ├── snapshots.py
    │   │   └── topology.py
    │   ├── extractors/
    │   │   └── ast_extractor.py
    │   ├── findings/
    │   │   ├── __init__.py
    │   │   ├── factory.py
    │   │   ├── lifecycle.py
    │   │   └── models.py
    │   ├── graph/
    │   │   ├── analysis/
    │   │   │   ├── __init__.py
    │   │   │   ├── context.py
    │   │   │   ├── dependency.py
    │   │   │   ├── engine.py
    │   │   │   ├── evidence.py
    │   │   │   ├── helpers.py
    │   │   │   ├── identity.py
    │   │   │   ├── memory.py
    │   │   │   ├── models.py
    │   │   │   ├── observations.py
    │   │   │   ├── path.py
    │   │   │   ├── results.py
    │   │   │   ├── serialization.py
    │   │   │   ├── structural.py
    │   │   │   └── traversal.py
    │   │   ├── backend/
    │   │   │   ├── __init__.py
    │   │   │   ├── adapter_interface.py
    │   │   │   ├── artifact_metadata.py
    │   │   │   ├── backend_factory.py
    │   │   │   ├── backend_pipeline.py
    │   │   │   ├── backend_selector.py
    │   │   │   ├── capability_registry.py
    │   │   │   ├── execution_context.py
    │   │   │   ├── execution_result.py
    │   │   │   ├── networkx_adapter.py
    │   │   │   ├── provenance.py
    │   │   │   ├── provenance_artifact.py
    │   │   │   ├── provenance_serializer.py
    │   │   │   └── scipy_adapter.py
    │   │   ├── queries/
    │   │   │   ├── __init__.py
    │   │   │   ├── models.py
    │   │   │   ├── results.py
    │   │   │   └── validation.py
    │   │   ├── __init__.py
    │   │   ├── builder.py
    │   │   ├── serializer.py
    │   │   └── service.py
    │   ├── promotion/
    │   │   ├── __init__.py
    │   │   ├── models.py
    │   │   └── service.py
    │   ├── reports/
    │   │   └── json_report.py
    │   ├── rules/
    │   │   ├── __init__.py
    │   │   ├── domain_loader.py
    │   │   ├── domain_models.py
    │   │   ├── evaluator.py
    │   │   ├── execution.py
    │   │   ├── loader.py
    │   │   └── models.py
    │   ├── verification/
    │   │   ├── __init__.py
    │   │   ├── candidates.py
    │   │   ├── contract_verifier.py
    │   │   ├── corroboration.py
    │   │   ├── domain.py
    │   │   ├── models.py
    │   │   ├── receipts.py
    │   │   ├── registry.py
    │   │   ├── serialization.py
    │   │   ├── service.py
    │   │   └── verifier.py
    │   ├── __init__.py
    │   └── runner.py
    ├── __init__.py
    └── runner.py
```

</details>

<details>
<summary><strong>audits/</strong> — 3 files</summary>

[Open `audits/` on GitHub](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/audits)

```text
audits/
    ├── fixtures/
    │   └── h6_fem_literature_manifest.yaml
    ├── H0_repository_topology_2026-09-01.md
    └── H7_failure_analysis_matrix.yaml
```

</details>

<details>
<summary><strong>config/</strong> — 2 files</summary>

[Open `config/` on GitHub](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/config)

```text
config/
    ├── capability_registry.yaml
    └── README.md
```

</details>

<details>
<summary><strong>core/</strong> — 44 files</summary>

[Open `core/` on GitHub](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/core)

```text
core/
    ├── __pycache__/
    │   └── citation_syntax.cpython-313.pyc
    ├── __init__.py
    ├── authoring_integrity.py
    ├── authoring_scanner.py
    ├── branch_state.py
    ├── budget.py
    ├── citation_syntax.py
    ├── concept_branches.py
    ├── concept_linking.py
    ├── concept_relationship_candidates.py
    ├── convergence.py
    ├── decision_state.py
    ├── document_assembler.py
    ├── document_model.py
    ├── document_persistence.py
    ├── document_pipeline_integration.py
    ├── document_snapshot.py
    ├── domain_semantic_model.py
    ├── epistemic_state_store.py
    ├── evidence_state.py
    ├── graph_membership.py
    ├── graph_repository.py
    ├── graph_state.py
    ├── knowledge_graph.py
    ├── knowledge_graph_builder.py
    ├── perspective_signature_state.py
    ├── perspective_state.py
    ├── pipeline.py
    ├── proposition_history.py
    ├── publication_semantics.py
    ├── relationship_candidates.py
    ├── relationship_promotion.py
    ├── research_planning_application.py
    ├── research_planning_runtime.py
    ├── retrieval_attention_lifecycle_persistence.py
    ├── retrieval_attention_persistence.py
    ├── retrieval_history_state.py
    ├── scientific_attention_state.py
    ├── section_identity.py
    ├── semantic_document_pipeline.py
    ├── semantic_markers.py
    ├── state_manager.py
    ├── validity_state.py
    └── writer_orchestration.py
```

</details>

<details>
<summary><strong>docs/</strong> — 134 files</summary>

[Open `docs/` on GitHub](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/docs)

```text
docs/
    ├── architecture/
    │   ├── G3.0_semantic_graph_analysis_implementation_report.md
    │   ├── G3.1.0_implementation_report.md
    │   ├── G3.1.0_verification_foundation.md
    │   ├── G3.1.1_domain_verification_and_rule_execution.md
    │   ├── G3.1.1_implementation_report.md
    │   ├── G3.2.0_graph_evolution_foundation.md
    │   ├── G3.2.0_implementation_report.md
    │   ├── G3.2.1_implementation_report.md
    │   ├── G3.2.1_incremental_reverification_architecture.md
    │   ├── g3_semantic_analysis_runtime.md
    │   ├── neurosymbolic_auditing_integration_notes.md
    │   ├── R6_R7D_architecture_synthesis.md
    │   ├── scipy_sparse_projection_design.md
    │   ├── semantic_graph_contract.md
    │   └── semantic_graph_schema_v1.md
    ├── decisions/
    │   ├── L1-L23-ADRs/
    │   │   ├── 001 - ADR_L1_L23_L_Repository_Audit_Findings.md
    │   │   ├── 002 - ADR_L1_L23_L_Component_Mapping_Findings.md
    │   │   ├── 003 - ADR_L1_L23_L_LaTeX_Pipeline_Deep_Audit.md
    │   │   ├── 004 - ADR_L1_L23_L_Contract_Stabilization.md
    │   │   ├── 005 - ADR_L1_L23_L_Migration_Strategy.md
    │   │   ├── 006 - ADR_L1_L23_L_Implementation_Contracts.md
    │   │   ├── 007 - ADR_L1_L23_L_Contract_to_Code_Mapping.md
    │   │   ├── 008 - ADR_L1_L23_L_Schema_Prototype.md
    │   │   ├── 009 - ADR_L1_L23_L_Minimal_Implementation_Skeleton.md
    │   │   ├── 010 - ADR_L1_L23_L_First_Implementation_Phase.md
    │   │   ├── 011 - ADR_L1_L23_L_First_Repository_Modifications.md
    │   │   ├── 012 - ADR_L1_L23_L_Actual_Modification_Strategy.md
    │   │   ├── 013 - ADR_L1_L23_L_First_Coding_Sprint_Execution.md
    │   │   ├── 014 - ADR_L1_L23_L_First_Code_Task_Breakdown.md
    │   │   ├── 015 - ADR_L1_L23_L_First_Code_Structure.md
    │   │   ├── 016 - ADR_L1_L23_L_First_Code_Stub.md
    │   │   ├── 017 - ADR_L1_L23_L_First_Code_Prototype.md
    │   │   ├── 018 - ADR_L1_L23_L_Prototype_Integration.md
    │   │   ├── 019 - ADR_L1_L23_L_Repository_Integration_File_Mapping.md
    │   │   ├── 020 - ADR_L1_L23_L_First_Repository_Modification_Execution.md
    │   │   ├── 021 - ADR_L1_L23_L_First_Repository_Implementation_Tasks.md
    │   │   ├── 022 - ADR_L1_L23_L_Change_of_Implementation_Strategy.md
    │   │   ├── 023 - ADR_L1_L23_L_Repository_Reality_Findings.md
    │   │   ├── 024 - ADR_L1_L23_L_Architecture_Hardening.md
    │   │   ├── 025 - ADR_L1_L23_L_Test_Gap_Strategy.md
    │   │   ├── 026 - ADR_L1_L23_L_Test_Coverage_Strategy.md
    │   │   ├── 027 - ADR_L1_L23_L_First_Boundary_Test_Strategy.md
    │   │   ├── 028 - ADR_L1_L23_L_Boundary_Test_Execution.md
    │   │   ├── 029 - ADR_L1_L23_L_Test_Inventory_Execution.md
    │   │   ├── 030 - ADR_L1_L23_L_Actual_Test_Mapping.md
    │   │   ├── 031 - ADR_L1_L23_L_Test_Tree_Mapping.md
    │   │   ├── 032 - ADR_L1_L23_L_First_Gap_Selection.md
    │   │   ├── 033 - ADR_L1_L23_L_Document_Contract_Test_First.md
    │   │   ├── 034 - ADR_L1_L23_L_Test_Driven_Hardening.md
    │   │   ├── 035 - ADR_L1_L23_L_Document_LaTeX_IR_Boundary.md
    │   │   ├── 036 - ADR_L1_L23_L_Renderer_Boundary.md
    │   │   ├── 037 - ADR_L1_L23_L_Build_Reproducibility.md
    │   │   ├── 038 - ADR_L1_L23_L_Validation_Audit_Boundary.md
    │   │   ├── 039 - ADR_L1_L23_L_Validation_Implementation.md
    │   │   ├── 040 - ADR_L1_L23_L_Audit_Input_Boundary.md
    │   │   ├── 041 - ADR_L1_L23_L_Repository_Integration_Strategy.md
    │   │   ├── 042 - ADR_L1_L23_L_First_Repository_Commit_Strategy.md
    │   │   ├── 043 - ADR_L1_L23_L_File_Level_Audit_Process.md
    │   │   ├── 044 - ADR_L1_L23_L_Repository_As_Source_Of_Truth.md
    │   │   ├── 045 - ADR_L1_L23_L_Audit_Execution_Framework.md
    │   │   ├── 046 - ADR_L1_L23_L_Evidence_First_Repository_Workflow.md
    │   │   ├── 047 - ADR_L1_L23_L_First_Patch_Selection.md
    │   │   ├── 048 - ADR_L1_L23_L_First_Repository_Implementation_Decision.md
    │   │   └── README.md
    │   ├── ADR-005-semantic-graph-universal-core.md
    │   ├── ADR-006-semantic-graph-integrity-policy.md
    │   ├── ADR-008-semantic-graph-adapter-interface.md
    │   ├── ADR-009-networkx-official-adapter.md
    │   ├── ADR-010-scipy-sparse-projection-contract.md
    │   ├── ADR-011-scipy-adapter-hybrid-sparse-projection.md
    │   ├── ADR-012-semantic-graph-backend-capability-registry.md
    │   ├── ADR-013-semantic-graph-backend-selection-policy.md
    │   ├── ADR-014-semantic-graph-backend-factory-layer.md
    │   ├── ADR-015-lazy-backend-loading-refactor.md
    │   ├── ADR-016-backend-execution-context.md
    │   ├── ADR-017-backend-execution-result-contract.md
    │   ├── ADR-018-backend-pipeline-orchestrator.md
    │   ├── ADR-019-pipeline-result-integration.md
    │   ├── ADR-020-backend-provenance-transformation-tracking.md
    │   ├── ADR-021-result-provenance-integration.md
    │   ├── ADR-022-provenance-serialization-export-model.md
    │   ├── ADR-023-provenance-artifact-integration.md
    │   ├── ADR-024-artifact-metadata-versioning.md
    │   ├── ADR-027-Semantic-Identity-and-Representation-Boundary.md
    │   ├── ADR-028-Semantic-Projection-Boundary.md
    │   ├── ADR-029-Provenance-Transformation-Model.md
    │   ├── ADR-030-Semantic-Vocabulary-Governance.md
    │   ├── ADR-031-Semantic-Audit-Architecture.md
    │   ├── ADR-032-Semantic-Graph-Computation-Backend-Boundary.md
    │   ├── ADR-033-Graph-Query-Architecture.md
    │   ├── ADR-034-Graph-Analysis-Capability-Boundary.md
    │   ├── ADR-035-Graph-Visualization-Boundary.md
    │   ├── ADR-035-verification-boundary.md
    │   ├── ADR-036-evidence-state-machine.md
    │   ├── ADR-036-semantic-verification-boundary.md
    │   ├── ADR-037-candidate-knowledge-isolation.md
    │   ├── ADR-037-evidence-state-and-verification-decision.md
    │   ├── ADR-038-candidate-knowledge-isolation.md
    │   ├── ADR-038-verification-receipts.md
    │   ├── ADR-039-semantic-context-versioning.md
    │   ├── ADR-039-verification-receipts-as-immutable-artifacts.md
    │   ├── ADR-040-semantic-context-versioning.md
    │   ├── ADR-041-domain-rule-and-verifier-separation.md
    │   ├── ADR-042-guarded-candidate-promotion.md
    │   ├── ADR-043-semantic-graph-snapshot-and-evolution-boundary.md
    │   ├── ADR-044-impact-aware-invalidation-and-recheck-semantics.md
    │   ├── ADR-045-append-only-audit-memory-ledger.md
    │   ├── ADR-046-impact-propagation-model.md
    │   ├── ADR-047-incremental-reverification-boundary.md
    │   └── ADR-048-audit-memory-query-model.md
    ├── milestones/
    │   ├── milestone-06-ir-object-discovery.md
    │   └── milestone-06-semantic-rendering-plan.md
    ├── schemas/
    │   ├── audit_finding_schema.json
    │   ├── candidate_promotion_schema.json
    │   ├── semantic_domain_rule_schema.json
    │   ├── semantic_graph_analysis_schema.json
    │   ├── semantic_graph_schema.json
    │   └── semantic_verification_schema.json
    └── wiki/
        ├── Audit_Artifact_Invalidation_and_Long_Term_Memory.md
        ├── Audit_Memory_Query_and_Reverification_Lifecycle.md
        ├── Candidate_to_Canonical_Knowledge_Lifecycle.md
        ├── G3.1.1_Domain_Verification_and_Rule_Execution.md
        ├── G3.1.1_Domain_Verification_Completion_Report.md
        ├── G3.2.0_Graph_Evolution_and_Audit_Memory_Completion_Report.md
        ├── G3.2.0_Graph_Evolution_and_Audit_Memory_Foundation.md
        ├── G3.2.1_Incremental_Impact_and_Reverification.md
        ├── Graph_Neural_Networks_Meet_Neural_Symbolic_Computing_Review_and_Impact.md
        ├── Graph_Theoretic_Modeling_of_Large_Scale_Semantic_Networks_Review_and_Impact.md
        ├── Incremental_Semantic_Audit_Impact_Propagation.md
        ├── Semantic_Audit_Rules_Architecture.md
        ├── Semantic_Graph_Architecture_G2_75_Completion_Report.md
        ├── Semantic_Graph_Architecture_G2_Completion_Report.md
        ├── Semantic_Graph_Foundations_and_G3_Evolution.md
        └── Semantic_Graph_Snapshot_and_Delta_Architecture.md
```

</details>

<details>
<summary><strong>formal/</strong> — 31 files</summary>

[Open `formal/` on GitHub](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/formal)

```text
formal/
    ├── certificates/
    │   ├── __init__.py
    │   ├── optimizer_certificate.py
    │   └── sat_certificate.py
    ├── cpsat/
    │   ├── problems/
    │   │   └── __init__.py
    │   ├── __init__.py
    │   ├── model_builder.py
    │   └── solver.py
    ├── lean/
    │   ├── FEA/
    │   │   ├── FEM/
    │   │   │   ├── Convergence.lean
    │   │   │   ├── Galerkin.lean
    │   │   │   ├── Stiffness.lean
    │   │   │   └── WeakForm.lean
    │   │   ├── Pipeline/
    │   │   │   ├── Contracts.lean
    │   │   │   ├── Invariants.lean
    │   │   │   └── Segmentation.lean
    │   │   └── Verification/
    │   │       ├── OptimCert.lean
    │   │       └── SatCert.lean
    │   ├── tests/
    │   │   └── BasicTest.lean
    │   ├── lakefile.lean
    │   ├── lean-toolchain
    │   └── main.lean
    ├── sat/
    │   ├── problems/
    │   │   └── __init__.py
    │   ├── __init__.py
    │   ├── encoder.py
    │   └── solver.py
    ├── smt/
    │   ├── problems/
    │   │   └── __init__.py
    │   ├── __init__.py
    │   ├── encoder.py
    │   └── solver.py
    ├── __init__.py
    ├── budget_gate.py
    └── router.py
```

</details>

<details>
<summary><strong>output/</strong> — 13 files</summary>

[Open `output/` on GitHub](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/output)

```text
output/
    ├── formal/
    │   ├── cpsat_results/
    │   │   └── .gitkeep
    │   ├── lean_proofs/
    │   │   └── .gitkeep
    │   ├── sat_results/
    │   │   └── .gitkeep
    │   └── smt_results/
    │       └── .gitkeep
    ├── .gitkeep
    ├── document.semantic-candidate.json
    ├── evidence.json
    ├── guideline.log
    ├── guideline.tex
    ├── publication_manifest.json
    ├── research.json
    ├── sections.json
    └── validation_report.md
```

</details>

<details>
<summary><strong>processing/</strong> — 34 files</summary>

[Open `processing/` on GitHub](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/processing)

```text
processing/
    ├── __init__.py
    ├── artifact_issue.py
    ├── asset_policy.py
    ├── capability_contract.py
    ├── constraint_builder.py
    ├── contract_validator.py
    ├── document_model_to_latex_ir.py
    ├── document_quality_checks.py
    ├── document_quality_report.py
    ├── document_renderer.py
    ├── document_to_latex_ir.py
    ├── evidence_adapter.py
    ├── generation_constraint.py
    ├── label_registry.py
    ├── latex_artifact_diagnostics.py
    ├── latex_builder.py
    ├── latex_capabilities.py
    ├── latex_graph.py
    ├── latex_ir.py
    ├── latex_references.py
    ├── latex_renderer.py
    ├── latex_section_adapter.py
    ├── llm_parser.py
    ├── publication_integrity.py
    ├── publication_integrity_cli.py
    ├── quality_feedback_rule.py
    ├── quality_regression.py
    ├── quality_report.py
    ├── quality_report_builder.py
    ├── quality_report_cli.py
    ├── quality_report_serializer.py
    ├── quality_snapshot.py
    ├── reference_resolver.py
    └── response_extractor.py
```

</details>

<details>
<summary><strong>providers/</strong> — 3 files</summary>

[Open `providers/` on GitHub](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/providers)

```text
providers/
    ├── __init__.py
    ├── base.py
    └── cloudflare.py
```

</details>

<details>
<summary><strong>research/</strong> — 14 files</summary>

[Open `research/` on GitHub](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/research)

```text
research/
    ├── __init__.py
    ├── archive_org.py
    ├── article_sectioner.py
    ├── arxiv_fulltext.py
    ├── content_cache.py
    ├── diversity.py
    ├── evidence.py
    ├── ocr_engine.py
    ├── perspective_diversity.py
    ├── ranking.py
    ├── reading_tracker.py
    ├── retrieval_state.py
    ├── semantic_scholar.py
    └── wikipedia.py
```

</details>

<details>
<summary><strong>scripts/</strong> — 159 files</summary>

[Open `scripts/` on GitHub](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/scripts)

```text
scripts/
    ├── audit_acquisition_adapter_contract.py
    ├── audit_acquisition_request_contract.py
    ├── audit_code_integrity.py
    ├── audit_gap_detector_contract.py
    ├── audit_h1_scientific_object_composition.py
    ├── audit_h2_state_roundtrip.py
    ├── audit_h3_provenance_closure.py
    ├── audit_h4_writer_compatibility.py
    ├── audit_h5_graph_enrichment.py
    ├── audit_h6_fem_literature_fixture.py
    ├── audit_h7_5_evidence_independence.py
    ├── audit_h7_5_field_ownership.py
    ├── audit_h7_5_scope_aware_contradiction.py
    ├── audit_h7_5_scope_inheritance.py
    ├── audit_h7_5_semantic_consistency.py
    ├── audit_h7_failure_matrix.py
    ├── audit_h8_harness.py
    ├── audit_r8_2_planning_signal.py
    ├── audit_r8_4_research_planning.py
    ├── audit_r8_7_4_0_implementation_decision.py
    ├── audit_r8_7_4_acquisition_adapter.py
    ├── audit_r8_8_0_acquisition_request_formulation.py
    ├── audit_r8_8_0_acquisition_request_formulation_runtime.py
    ├── audit_r8_9_1_0_runtime_orchestration_decision.py
    ├── audit_r8_9_1_runtime_orchestration.py
    ├── audit_r8_9_2_application_integration.py
    ├── audit_retrieval_attention_context.py
    ├── audit_retrieval_attention_context_contract.py
    ├── audit_retrieval_attention_contract.py
    ├── audit_retrieval_attention_full_cycle.py
    ├── audit_retrieval_attention_full_cycle_contract.py
    ├── audit_retrieval_attention_lifecycle.py
    ├── audit_retrieval_attention_lifecycle_contract.py
    ├── audit_retrieval_attention_lifecycle_integration.py
    ├── audit_retrieval_attention_lifecycle_persistence.py
    ├── audit_retrieval_attention_lifecycle_persistence_contract.py
    ├── audit_retrieval_attention_lifecycle_replay.py
    ├── audit_retrieval_attention_lifecycle_runtime_boundary_contract.py
    ├── audit_retrieval_attention_live_integration.py
    ├── audit_retrieval_attention_persistence.py
    ├── audit_retrieval_attention_persistence_contract.py
    ├── audit_retrieval_attention_pipeline.py
    ├── audit_retrieval_attention_pipeline_contract.py
    ├── audit_retrieval_attention_policy.py
    ├── audit_retrieval_attention_policy_contract.py
    ├── audit_retrieval_attention_proposal_contract.py
    ├── audit_retrieval_attention_provenance_contract.py
    ├── audit_retrieval_attention_regression.py
    ├── audit_retrieval_attention_regression_contract.py
    ├── audit_retrieval_attention_replay.py
    ├── audit_retrieval_attention_runtime.py
    ├── audit_retrieval_attention_runtime_contract.py
    ├── audit_retrieval_attention_runtime_isolation.py
    ├── audit_retrieval_attention_runtime_isolation_contract.py
    ├── audit_retrieval_coverage.py
    ├── audit_retrieval_coverage_contract.py
    ├── audit_retrieval_event.py
    ├── audit_retrieval_history_contract.py
    ├── audit_retrieval_history_integration.py
    ├── audit_retrieval_history_persistence.py
    ├── audit_retrieval_history_state.py
    ├── audit_retrieval_replay.py
    ├── audit_retrieval_report_integrity.py
    ├── audit_retrieval_report_state.py
    ├── audit_runtime_text_handling.py
    ├── audit_scientific_attention.py
    ├── audit_scientific_attention_state.py
    ├── audit_semantic_scholar_runtime.py
    ├── audit_stage1_5.py
    ├── audit_stage1_5a_proposition_lifecycle.py
    ├── audit_stage1_5b_lifecycle_store.py
    ├── audit_stage1_graph.py
    ├── audit_stage1_identity.py
    ├── audit_stage1_sections.py
    ├── audit_stage1_state.py
    ├── audit_stage2.py
    ├── audit_stage2_decision_state.py
    ├── audit_stage2_oaa_decision.py
    ├── audit_stage2_oaa_policy.py
    ├── audit_stage2_policy.py
    ├── audit_stage3.py
    ├── audit_stage3_5.py
    ├── audit_stage3_5_final.py
    ├── audit_stage3_5a_evidence_characterization.py
    ├── audit_stage3_5b_evidence_state.py
    ├── audit_stage3_5c_characterization_extractor.py
    ├── audit_stage3_5d_evidence_relevance.py
    ├── audit_stage3_5e_evidence_relationships.py
    ├── audit_stage3_5f_evidence_locations.py
    ├── audit_stage3_5g_evidence_policy.py
    ├── audit_stage3_5h_integrity.py
    ├── audit_stage3_5i_identity.py
    ├── audit_stage3_diversity.py
    ├── audit_stage3_evidence.py
    ├── audit_stage3_ranking.py
    ├── audit_stage3_selection.py
    ├── audit_stage4.py
    ├── audit_stage4_5.py
    ├── audit_stage4_5c_validity_extractor.py
    ├── audit_stage4_5d_validity_state.py
    ├── audit_stage4_5e_validity_conflicts.py
    ├── audit_stage4_bridge.py
    ├── audit_stage4_context.py
    ├── audit_stage4_enrichment.py
    ├── audit_stage4_proposition_context.py
    ├── audit_stage5.py
    ├── audit_stage5_5.py
    ├── audit_stage5_5a_perspective_signature.py
    ├── audit_stage5_5b_signature_state.py
    ├── audit_stage5_candidates.py
    ├── audit_stage5_comparison.py
    ├── audit_stage5_final.py
    ├── audit_stage5_integration.py
    ├── audit_stage5_ledger.py
    ├── audit_stage5_provenance.py
    ├── audit_stage5_service.py
    ├── audit_stage5_state.py
    ├── audit_stage5_target_resolution.py
    ├── audit_stage5_targeted.py
    ├── audit_stage6.py
    ├── audit_stage6_5.py
    ├── audit_stage6_5a_assertion_provenance.py
    ├── audit_stage6_5b_assertion_identity.py
    ├── audit_stage6_5c_epistemic_type.py
    ├── audit_stage6_5d_temporal_status.py
    ├── audit_stage6_5e_causal_status.py
    ├── audit_stage6_concept_linking.py
    ├── audit_stage6_history.py
    ├── audit_stage6_membership.py
    ├── audit_stage6_state.py
    ├── audit_stage7_5.py
    ├── audit_stage7_5a_epistemic_state.py
    ├── audit_stage7_5b_epistemic_state_store.py
    ├── audit_stage7_5c_relationship_support.py
    ├── audit_stage7_5d_provenance_trace.py
    ├── audit_stage7_5e_negative_knowledge.py
    ├── audit_stage7_autonomous_cycle.py
    ├── audit_stage7_branch_state.py
    ├── audit_stage7_branches.py
    ├── audit_stage7_candidates.py
    ├── audit_stage7_concept_pairs.py
    ├── audit_stage7_concept_relationship_loop.py
    ├── audit_stage7_config.py
    ├── audit_stage7_cycle.py
    ├── audit_stage7_promotion.py
    ├── audit_stage7_promotion_adapter.py
    ├── audit_stage7_queue.py
    ├── audit_stage7_relationship_analyzer.py
    ├── audit_stage7_relationship_evidence.py
    ├── audit_stage7_relationship_ledger.py
    ├── audit_stage7_relationship_persistence.py
    ├── audit_stage7_relationship_semantics.py
    ├── audit_stage7_relationship_service.py
    ├── audit_stage7_runner.py
    ├── audit_stage7_state.py
    ├── audit_stage7_verification_cycle.py
    ├── audit_stage7_verifier.py
    ├── latex_escape_audit.py
    └── run_scientific_integration_audit.py
```

</details>

<details>
<summary><strong>specs/</strong> — 77 files</summary>

[Open `specs/` on GitHub](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/specs)

```text
specs/
    ├── contracts/
    │   ├── acquisition_adapter_contract.yaml
    │   ├── acquisition_request_contract.yaml
    │   ├── assemble_contract.yaml
    │   ├── audit_finding_contract.yaml
    │   ├── audit_long_term_memory_contract.yaml
    │   ├── audit_memory_query_contract.yaml
    │   ├── candidate_knowledge_contract.yaml
    │   ├── candidate_promotion_contract.yaml
    │   ├── citation_integrity_contract.yaml
    │   ├── cross_reference_integrity_contract.yaml
    │   ├── document_latex_ir_projection_contract.yaml
    │   ├── document_model_contract.yaml
    │   ├── evidence_contract.yaml
    │   ├── extract_contract.yaml
    │   ├── figure_table_projection_contract.yaml
    │   ├── incremental_reverification_contract.yaml
    │   ├── knowledge_graph_contract.yaml
    │   ├── publication_integrity_contract.yaml
    │   ├── research_contract.yaml
    │   ├── research_planning_boundary_contract.yaml
    │   ├── research_planning_signal_contract.yaml
    │   ├── retrieval_attention_context_contract.yaml
    │   ├── retrieval_attention_contract.yaml
    │   ├── retrieval_attention_full_cycle_contract.yaml
    │   ├── retrieval_attention_lifecycle_contract.yaml
    │   ├── retrieval_attention_lifecycle_integration_contract.yaml
    │   ├── retrieval_attention_lifecycle_persistence_contract.yaml
    │   ├── retrieval_attention_lifecycle_runtime_boundary_contract.yaml
    │   ├── retrieval_attention_persistence_contract.yaml
    │   ├── retrieval_attention_pipeline_contract.yaml
    │   ├── retrieval_attention_policy_contract.yaml
    │   ├── retrieval_attention_proposal_contract.yaml
    │   ├── retrieval_attention_provenance_contract.yaml
    │   ├── retrieval_attention_regression_contract.yaml
    │   ├── retrieval_attention_replay_contract.yaml
    │   ├── retrieval_attention_runtime_contract.yaml
    │   ├── retrieval_attention_runtime_isolation_contract.yaml
    │   ├── retrieval_coverage_contract.yaml
    │   ├── retrieval_history_contract.yaml
    │   ├── scientific_context_extraction.yaml
    │   ├── semantic_audit_invalidation_contract.yaml
    │   ├── semantic_audit_rule_contract.yaml
    │   ├── semantic_authoring_integrity_contract.yaml
    │   ├── semantic_domain_rule_contract.yaml
    │   ├── semantic_graph_analysis_contract.yaml
    │   ├── semantic_graph_evolution_contract.yaml
    │   ├── semantic_graph_snapshot_contract.yaml
    │   ├── semantic_impact_propagation_contract.yaml
    │   ├── semantic_publication_boundary_contract.yaml
    │   ├── semantic_reverification_plan_contract.yaml
    │   ├── semantic_verification_contract.yaml
    │   ├── validity_scope_contract.yaml
    │   ├── verifier_contract.yaml
    │   └── write_contract.yaml
    ├── decisions/
    │   ├── ARCH.1_context_first_semantic_restructuring_method.yaml
    │   ├── R7D.8_lifecycle_authority_decision.yaml
    │   ├── R8.0_retrieval_attention_research_planning_decision.yaml
    │   ├── R8.10.0_acquisition_execution_boundary_decision.yaml
    │   ├── R8.7.1.2_acquisition_execution_provenance_decision.yaml
    │   ├── R8.7.3_acquisition_adapter_translation_decision.yaml
    │   ├── R8.7.4.0_acquisition_adapter_implementation_decision.yaml
    │   ├── R8.8.0_acquisition_request_formulation_decision.yaml
    │   ├── R8.9.0_runtime_integration_boundary_decision.yaml
    │   ├── R8.9.1.0_research_planning_runtime_orchestration_decision.yaml
    │   └── R8.9.2_research_planning_application_integration_decision.yaml
    ├── rules/
    │   ├── architecture/
    │   │   └── no_production_to_experimental_dependency.yaml
    │   ├── provenance/
    │   │   └── evidence_requires_source_identity.yaml
    │   └── scientific/
    │       └── claim_requires_support_relationship.yaml
    ├── schemas/
    │   ├── semantic_audit_memory.schema.json
    │   ├── semantic_audit_memory_query.schema.json
    │   ├── semantic_graph_delta.schema.json
    │   ├── semantic_graph_snapshot.schema.json
    │   ├── semantic_impact_propagation.schema.json
    │   └── semantic_reverification_plan.schema.json
    ├── __init__.py
    ├── invariants.yaml
    └── objectives.yaml
```

</details>

<details>
<summary><strong>state/</strong> — 4 files</summary>

[Open `state/` on GitHub](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/state)

```text
state/
    ├── iteration_history/
    │   └── .gitkeep
    ├── .gitkeep
    ├── current_state.json
    └── reading_state.json
```

</details>

<details>
<summary><strong>tests/</strong> — 94 files</summary>

[Open `tests/` on GitHub](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/tests)

```text
tests/
    ├── __pycache__/
    │   └── test_citation_syntax_continuation.cpython-313.pyc
    ├── semantic_domain_verification/
    │   ├── conftest.py
    │   ├── test_candidate_promotion.py
    │   ├── test_domain_rule_execution.py
    │   ├── test_domain_rule_loader.py
    │   ├── test_domain_verifiers.py
    │   └── test_g311_architecture_boundaries.py
    ├── semantic_graph/
    │   ├── conftest.py
    │   ├── test_analysis_engine_service.py
    │   ├── test_analysis_identity.py
    │   ├── test_analysis_serialization.py
    │   ├── test_dependency_analysis.py
    │   ├── test_g3_architecture_boundaries.py
    │   ├── test_g3_models.py
    │   ├── test_path_analysis.py
    │   ├── test_query_validation.py
    │   └── test_traversal.py
    ├── semantic_graph_evolution/
    │   ├── conftest.py
    │   ├── test_contracts_and_boundaries.py
    │   ├── test_delta.py
    │   ├── test_g321_contracts_boundaries.py
    │   ├── test_impact_profiles.py
    │   ├── test_impact_propagation.py
    │   ├── test_incremental_service.py
    │   ├── test_invalidation.py
    │   ├── test_memory.py
    │   ├── test_memory_queries.py
    │   ├── test_reverification_plan.py
    │   ├── test_service.py
    │   ├── test_snapshots.py
    │   └── test_topology.py
    ├── semantic_verification/
    │   ├── conftest.py
    │   ├── test_architecture_boundaries.py
    │   ├── test_candidate_knowledge.py
    │   ├── test_contract_verifier.py
    │   ├── test_corroboration_verifier.py
    │   ├── test_findings.py
    │   ├── test_obligations.py
    │   ├── test_rules.py
    │   ├── test_semantic_context.py
    │   ├── test_serialization_contracts.py
    │   └── test_verification_service_receipts.py
    ├── test_acquisition_adapter.py
    ├── test_acquisition_request_formulation.py
    ├── test_authoring_math_integrity.py
    ├── test_authoring_scanner.py
    ├── test_capability_contracts.py
    ├── test_citation_syntax_continuation.py
    ├── test_cross_reference_integrity.py
    ├── test_document_assembler.py
    ├── test_document_model.py
    ├── test_document_model_to_latex_ir.py
    ├── test_document_persistence.py
    ├── test_document_pipeline_integration.py
    ├── test_document_quality.py
    ├── test_document_renderer_boundary.py
    ├── test_document_snapshot.py
    ├── test_document_to_latex_ir_projection.py
    ├── test_domain_semantic_model.py
    ├── test_evidence_adapter.py
    ├── test_figure_table_projection.py
    ├── test_generation_constraints.py
    ├── test_l23_document_latex_ir_contract.py
    ├── test_latex_artifact_diagnostics.py
    ├── test_latex_builder.py
    ├── test_latex_capabilities.py
    ├── test_latex_escaping.py
    ├── test_latex_ir.py
    ├── test_latex_ir_direct_validation.py
    ├── test_latex_ir_metadata_validation.py
    ├── test_latex_references.py
    ├── test_latex_section_adapter.py
    ├── test_milestone06_ir_objects.py
    ├── test_milestone06_repository_interfaces.py
    ├── test_pipeline_document_runner.py
    ├── test_publication_graph_boundary.py
    ├── test_publication_integrity.py
    ├── test_pure_functions.py
    ├── test_quality_regression.py
    ├── test_quality_report.py
    ├── test_quality_report_cli.py
    ├── test_quality_report_serializer.py
    ├── test_research_planning_application.py
    ├── test_research_planning_application_integration.py
    ├── test_research_planning_decision.py
    ├── test_research_planning_runtime.py
    ├── test_retrieval_attention_planning_signal.py
    ├── test_section_document_adapter.py
    ├── test_semantic_authoring_shadow.py
    ├── test_semantic_document_pipeline.py
    ├── test_semantic_markers.py
    ├── test_semantic_writer_boundary.py
    ├── test_state_domain_semantic_migration.py
    └── test_unicode_infinity_rendering.py
```

</details>

<details>
<summary><strong>tools/</strong> — 6 files</summary>

[Open `tools/` on GitHub](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/tools)

```text
tools/
    ├── run_pipeline_with_document_snapshot.py
    ├── validate_semantic_domain_verification.py
    ├── validate_semantic_graph_analysis.py
    ├── validate_semantic_graph_evolution.py
    ├── validate_semantic_incremental_reverification.py
    └── validate_semantic_verification.py
```

</details>

<details>
<summary><strong>utils/</strong> — 4 files</summary>

[Open `utils/` on GitHub](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/utils)

```text
utils/
    ├── __init__.py
    ├── latex.py
    ├── logging.py
    └── text.py
```

</details>

<details>
<summary><strong>writing/</strong> — 10 files</summary>

[Open `writing/` on GitHub](https://github.com/snoopdock/Finite_element_analysis_project/tree/stage1/section-uuids/writing)

```text
writing/
    ├── __init__.py
    ├── corrective_rewriter.py
    ├── dynamic_writer.py
    ├── output_validator.py
    ├── policy_dynamic_writer.py
    ├── section_document_adapter.py
    ├── section_merger.py
    ├── section_splitter.py
    ├── semantic_authoring_shadow.py
    └── semantic_writer_boundary.py
```

</details>

### Root-level files

```text
.gitignore
LICENSE
PR_STAGE_REPORT.md
README.md
STAGE5_STATUS.md
STAGE_REPORT.md
config.semantic_verification.example.yaml
config.yaml
main.py
pyproject.toml
requirements.txt
```

## Reproduce and maintain this page

To refresh against the actual remote branch, clone/fetch it and run:

```bash
git fetch origin stage1/section-uuids
git switch --detach origin/stage1/section-uuids
git rev-parse HEAD
git ls-tree -r --name-only HEAD > repository-files.txt
```

To create a directory tree from the working copy (requires `tree`):

```bash
tree -a -I ".git|__pycache__|.pytest_cache|.venv|venv" > repository-tree.txt
```

**Maintenance rules:** Update the file counts and inventory when the branch changes; record the corresponding commit SHA; keep generated/cache files distinct from intentional source files; retain exact path casing and names. Links to paths on GitHub resolve to the branch’s **current** state and therefore may drift from this archived snapshot.

---

*Source of truth for this edition: user-supplied ZIP archive; all listed paths were obtained from ZIP members, with no fabricated files or directories.*



## Getting Started

For installation, secret configuration (`CLOUDFLARE_API_TOKEN`), and execution instructions, please refer to the **[README.md](../)** in the root of the repository. This Wiki focuses strictly on the architectural, educational, and debugging aspects of the system.