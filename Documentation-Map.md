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
