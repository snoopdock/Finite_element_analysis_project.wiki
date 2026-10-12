# Finite Element Analysis Project — Revised Roadmap

**Baseline:** 2026-10-12 | Active implementation branch: `stage1/section-uuids` | Workflow controller: `main`  
**Last CI milestone confirmed in conversation:** G3.4.20 | **Next intended patch:** G3.4.21 (pending application and CI)  
**Delivery strategy:** substantial, integrated patches; GitHub Actions `workflow_dispatch` only; no push-triggered tests.

## 1. North-star and first finish line

The repository should become an **autonomous, evidence-backed FEM scientific-document system**:

1. Accept a topic or a change objective.
2. Acquire and deduplicate relevant scientific sources.
3. Extract structured claims, equations, assumptions, and provenance.
4. Maintain a universal **observation graph** and separate **domain scientific-knowledge graph**.
5. Generate candidate decisions using graph context, verified evidence, previous decisions and outcomes, and applicable bounded/formal checks.
6. Execute permitted research, writing, review, and correction actions under a resource/risk budget.
7. Audit claims and generated scientific text; distinguish structural provenance, empirical support, mathematical validity and formal proof.
8. Replan after failed checks rather than incorrectly marking a cycle complete.
9. Generate validated semantic document/LaTeX IR and LaTeX/PDF output.
10. Persist an auditable, appropriately reviewed decision/action/outcome ledger usable in the *next* run.

**First autonomous-system acceptance gate:** One manually initiated GitHub run completes steps 1–10 for a representative FEM section, with reproducible evidence references, graph identities, a bounded revision cycle, a retained state transition, and a reviewable publication artifact. It must never claim scientific proof merely because tests or a SAT encoding passed.

"Autonomous" here means autonomous operation **inside a controlled run**; it does not imply unsupervised GitHub triggers, unrestricted repository mutations, or unapproved scientific publication.

## 2. Verified status and remaining gaps

| Area | Established by prior architecture / CI | Gap to the finish line |
|---|---|---|
| Scientific pipeline | `RESEARCH → EXTRACT → WRITE → ASSEMBLE`, section UUIDs, evidence/citation checks, LaTeX integration exist in archived repository snapshot | Validate one integrated loop with real graph-informed planning, structured claim correction, and reliable publication outputs |
| Semantic observation graph | `SemanticGraph`, graph builder/serializer, NetworkX/SciPy backends, query/traversal/path, evolution/invalidation/reverification modules exist in archived snapshot | Canonical integration into research/writing; persistent delta/version model; validated graph-dependent behavior |
| Domain scientific knowledge | Scientific concept/equation/evidence models exist | Clean semantic bridge from observation to domain graph and scientific constraints; no graph-layer conflation |
| Audit/formal verification | G3.x architecture, solver/proof handling and G3.4.8–20 evidence/decision work tested | Unified assurance API and explicit scopes of each kind of verification |
| Decision memory | Decisions → links → actions → outcomes → rule candidates → retrieval → text audit → claim-review dossier | Provenance-aware real policy inputs, durable approved state across runs, explicit authorization boundaries |
| End-to-end autonomy | Planning/orchestration components exist | Integrate as one replayable, bounded, failure-handling runtime; GitHub-only operating interface |
| Published artifacts | LaTeX/document IR, validation artifacts exist | CI-validated representative FEM publication from the integrated autonomous loop |

The October 10 repository snapshot is not a live audit of the October 12 branch: **all scope and estimates must be reconciled against a fresh branch snapshot at the next integration gate**.

## 3. Fixed patch budget and acceptance gates

Estimates **after** G3.4.21. Each patch should deliver an integrated vertical slice, tests, docs, a real GitHub validation profile, and a reversible branch-separated installation map.

| Workstream | Expected large patches | Required exit gate |
|---|---:|---|
| **A. Close G3 assurance and memory** | 1–2 | A single unified assurance API returns typed findings, support limits, formal-proof status, citation/context links and approved review status; demo from generated text to finding to action proposal; no auto-authorizing candidate rules |
| **B. Operational graph engine** | 3–4 | Identities, evolution/diff, persistent snapshots, typed relationships, graph queries and impact propagation work together across the document/evidence pipeline; backend interchange tested |
| **C. Autonomous decision/execution loop** | 3–4 | Goal → observe → graph query → choose action → execute within budget → verify → retry or stop; failures and outcomes persisted; review gates enforced |
| **D. Scientific authoring / publication integration** | 2–3 | Real representative FEM section passes research/extract/write/audit/correction → semantic document → LaTeX IR → PDF pipeline with provenance and equation/citation checks |
| **E. Reliability and acceptance pilot** | 1–2 | End-to-end scenario matrix with failure injection, interruption/restart, stable ledger, controlled cost and deterministic replay of recorded decisions where possible |
| **Total** | **10–15** | First practical bounded autonomous FEM documentation system |

Planning range: **11–15 substantial patches**; risk is principally integration complexity, not writing schemas. After G3.4.21, transition to graph in approximately **1–2 patches**.

### A. G3 closure (1–2)

**G3.5-A — Unified assurance & decision interface:** consolidate the current retrieval, proposal trace, claim review and action/rule gates into one typed API. Translate observations into `supported`, `contradicted`, `unverified`, `formal_proved`, or `needs_human_review` only when warranted; separate scientific support from SAT proofs.

**G3.5-B (only if needed) — Audit-to-action end-to-end contract:** a generated paragraph and its sources yield traceable findings and constrained correction proposals, with negative tests for fabricated support, missing IDs, contradictory memory and unsafe approvals.

**Stop rule:** no additional G3.x infrastructure features unless a failing integration acceptance test demonstrates a need.

### B. Graph engine operationalization (3–4)

**GE-01:** Reconcile existing observation graph, domain knowledge model, document/section UUIDs and evidence provenance. Typed bridges, canonical identity mapping, negative identity tests.

**GE-02:** Incremental graph construction, persistence/versioning/diff and invalidation. Safe resume and reproducible graph state across manual runs.

**GE-03:** Query, traversal, dependency and impact analysis as consumable APIs for section prioritization, source provenance, equation dependencies, contradictions and audit explanations.

**GE-04:** Graph-to-orchestration interface and a complete worked FEM topic slice. Backends benchmarked with actual workloads; replace backend only if measured thresholds justify it.

**Note on historical naming:** the old graph proposal listed G1 Core → G2 NetworkX → G3 Auditor → G4 RDF → G5 OWL → G6 Benchmarks → G7 Rules. The codebase already contains much of Core/Backend/Analysis. RDF/OWL export is an *interoperability option*, not a prerequisite to autonomous graph operations. Preserve the old roadmap in documentation but adopt this delivery-oriented graph workstream.

### C. Autonomous orchestration and persistence (3–4)

**AU-01:** Goal and task graph, dependency-aware planner, resource/time budgets, step result contracts.

**AU-02:** Closed-loop execution controller; automated evidence gathering, model/tool invocation, bounded corrections and recovery from partial failure. Formal checkers remain explicitly invoked, budgeted and independently assessed.

**AU-03:** Cross-run state and memory policy. Append-only action/outcome ledger, authorized approvals and replayable snapshots. CI artifacts alone are NOT persistence; use durable versioned repository records/PRs or an explicitly configured durable store.

**AU-04:** Risk tiers and approvals. Routine bounded research/rewrite actions automated; materially consequential publication, policy changes, solver-trust changes or protected-branch mutations require human approval. Audit all outcomes; do not treat a learned candidate as executable authority.

### D. Real scientific-document vertical slice (2–3)

**SCI-01:** Connect evidence retrieval/extraction and two-layer graph ingestion; support cross-document concepts, equations, assumptions and provenance.

**SCI-02:** Integrate planning, writing, semantic review, correction and formal-if-applicable checks with structured Document → LaTeX IR → rendering.

**SCI-03 (as needed):** Cross-section coherence, equation referencing, update consistency, citations, and final publication gate on a realistic FEM case.

### E. End-to-end acceptance pilot (1–2)

Test an actual run starting with an FEM question. Acceptance matrix includes evidence unavailability, contradictory papers, stale graph memory, malformed LLM output, invalid source identifiers, invalid math, interrupted execution, budget exhaustion, unverifiable formal results and proposed unapproved changes. Artifacts include generated document, per-claim provenance, decision/action/outcome history and reproducible run summary.

## 4. Autonomy levels and explicit safeguards

- **Level 1: automatic diagnosis** — detect audit/graph/document issues and form plans.
- **Level 2: bounded action execution** — retrieve/rewrite/recheck automatically within budget.
- **Level 3: persistent self-correction** — continue safely across runs, use validated outcomes and request human review for high-risk changes.
- **Out of scope for first finish line:** unlimited self-modifying code, unattended push-triggered CI, automatically trusting old LLM assertions, and claiming SAT success proves physical/scientific truth.

GitHub-only operator experience:

`Actions → Manual Autonomous FEM Cycle → choose topic/branch/budget → start`.

Inside one manual run, automation performs its bounded cycle; outputs evidence, graph changes, decisions and publication artifacts. Persistent memory must be durable **outside temporary Actions artifacts**; a protected branch with reviewed pull requests is one feasible GitHub-native approach.

## 5. Engineering execution discipline

1. **Integration over scaffolding.** Each large patch must change actual runtime behavior and be exercised by a multi-module test, not merely add a YAML schema and a `assert True` test.
2. **Three lines of validation.** Contract/unit, integration/negative/failure-path and full CI regression with downloaded evidence.
3. **Do not confuse provenance with truth.** Hash verification, valid citations and SAT/UNSAT proofs attest narrowly scoped properties, not unrestricted scientific correctness.
4. **Keep universal graph separate from domain-scientific knowledge graph.** Observed relationships are not automatically true scientific assertions.
5. **No workflow sprawl.** Continue using `main` as stable manual workflow controller and the development branch for implementation, profiles and tests; add a workflow only for a genuinely distinct operator task.
6. **Merge only after defined acceptance gates.** Record a concise architectural decision and test evidence per large patch; avoid persisting massive raw logs as long-term decision memory.
7. **Use a fresh repository snapshot before G3 closure/GE-01** to reconcile evolving API signatures and avoid patches built against a stale October 10 tree.

## 6. Recommended immediate action

1. Complete and manually validate **G3.4.21** (claim adjudication/attestation) as planned.
2. Produce **one consolidated G3.5 assurance integration patch** with meaningful cross-component acceptance tests.
3. **Freeze feature expansion of the SAT/audit subsystem** except for integration defects.
4. Begin **GE-01 Graph Identity and Domain Bridge** promptly; treat RDF/OWL as optional if no interoperating consumer needs them.

**Planning checkpoint:** after GE-02, compare delivered capabilities and measured integration failures to this roadmap. Re-estimate the remaining patch budget, rather than creating indefinitely numbered patch milestones.
