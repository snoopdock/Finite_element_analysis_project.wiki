# Audit Engine — Initiation Charter, Research Framework, and Code-Auditing Roadmap

> **Project:** [Finite_element_analysis_project](https://github.com/snoopdock/Finite_element_analysis_project)  
> **Working branch:** `stage1/section-uuids`  
> **Document status:** **Initiation / design basis — not an implementation completion report**  
> **Issued:** 13 October 2026  
> **Review stage:** Pass 1 and Pass 2 completed; **Pass 3 not yet started**  
> **Primary focus:** Auditing **source code inside the repository**  
> **Future, deliberately deferred scope:** Evaluation of scientific extraction, writing, assembly, document quality, and autonomous corrective decisions

---

**Quick navigation:** [Mission and scope](#1-executive-summary) · [Five audit modes](#5-the-five-operating-modes) · [Current repository findings](#8-repository-baseline-and-findings-established-before-pass-3) · [Acceptance corpus](#9-minimum-acceptance-corpus-audit-the-auditor) · [Roadmap](#12-planned-investigation-and-implementation-sequence) · [References](#14-references) · [Further reading](#15-further-reading)

## 1. Executive summary

The repository has developed substantial capabilities in semantic graphs, graph backends, persistent graph states, formal and evidence-based verification, code and domain rules, audit orchestration, and historical decision records. These components are necessary but **not sufficient** to establish that its Audit Engine can reliably inspect real repository code, detect meaningful defects, explain failures, or evaluate software effectiveness.

The purpose of the new Audit Engine workstream is to create a **goal-driven software assurance and investigation system**, initially specialized for Python repository code, that can answer five kinds of questions:

1. **Failure investigation:** A patch or GitHub workflow failed. What failed, what evidence distinguishes symptoms from causes, and what experiment would confirm the cause?
2. **Runtime observation:** A workflow passed, but logs, graph coverage, timing, or other telemetry suggest a question worth investigating. What actually happened, and were the necessary checks completed?
3. **Implementation effectiveness:** Does a particular concept, class, algorithm, subsystem, or architecture achieve its documented purpose, under realistic and adverse conditions?
4. **Test effectiveness:** Are the existing tests meaningful; would they detect realistic defects; and what independently justified tests are missing?
5. **Repository-wide review:** Can a defined issue, policy, or portfolio of quality objectives be investigated across the entire repository, with explicit exclusions and traceable findings?

**Central principle:** *Observation says what was seen; analysis proposes what it means; verification establishes which claims the available evidence supports.* A passing workflow, a nonempty semantic graph, a SAT certificate, and an AI-generated explanation each have different evidential meaning. None may silently substitute for another.

This charter sets the conceptual and technical direction. It **does not claim those five modes have already been implemented**. Existing foundations are to be reused, and their gaps are to be verified through controlled evaluation before code is changed. The approach draws on systematic software inspections, goal-driven measurement, software quality models, security development practices, assurance cases, program-analysis platforms, fault isolation, test-oracle research, mutation testing, runtime observability, and standardized findings [R1–R15].

## 2. Scope and sequencing

### In scope now

- Python source discovery, source manifests, and syntax extraction.
- Module/package resolution, relative imports, aliases, symbol identity, call observations, and explicit unresolved cases.
- Semantic **code** graphs representing the source, not merely arbitrary graphs constructed in tests.
- Architectural and code-policy rules backed by source evidence and defined criteria.
- Static and, where permitted, isolated dynamic investigation of repository code.
- GitHub workflow failure investigation and non-failing runtime telemetry review.
- Test-quality analysis, known-fault cases, mutation sensitivity, and reference oracles.
- Repository-wide and incremental code audits; reproducible, reviewable evidence and findings.

### Out of scope for this workstream's initial acceptance

- Assessing truth or scientific merit of extracted research content.
- Automatically selecting, revising, or approving scientific claims.
- Evaluating prose quality, citation sufficiency in manuscripts, document assembly, or LaTeX publication as the primary audit target.
- Automatically editing/publishing protected repository state or running user-unapproved GitHub actions.
- Claiming general soundness or completeness for arbitrary dynamic Python programs.

These deferred capabilities are long-term consumers of the common assurance framework, **after** reliable code-level auditing has been demonstrated. Numerical FEM verification and validation require additional domain-specific reference solutions, convergence studies, mathematical invariants, and uncertainty treatment [R16].

## 3. Definitions: distinguish the tasks before building an engine

**Investigation:** An exploratory search for explanations or unknowns. It may start without a settled acceptance criterion and produce hypotheses or additional evidence requests.

**Technical code review:** Examination of software implementation and design to identify defects, risks, maintainability concerns, or opportunities for improvement.

**Conformance audit:** A bounded, documented evaluation of evidence against explicitly declared rules, requirements, architectural constraints, or acceptance criteria. The emphasis on criteria and verifiable evidence is adapted from established audit principles [R1, R2].

**Verification:** Determining whether an implementation or artifact satisfies a specified property under declared conditions. For example, proving an encoded property is not proof that the encoding fully describes Python's semantics.

**Validation / effectiveness assessment:** Determining whether the requirements and implementation are fit for their intended use. An extractor that passes its own unit tests may still fail at building a useful dependency graph for a real repository [R3, R16].

**Assurance case:** A structured claim–argument–evidence explanation of why a conclusion is justified; the existence of such an argument does not itself establish that its premises are true [R4].

### Proposed definition

> **A repository software audit is a scoped, reproducible, evidence-based evaluation of source code and/or execution against explicit behavior, correctness, architecture, security, reliability, or effectiveness criteria; it produces traceable conclusions, documented uncertainties, and verifiable follow-up actions.**

The broader **Audit Engine** supports both formal audits and exploratory investigations and promotes a hypothesis to a verified finding only after an appropriate check.

## 4. Research and industry foundations

| Foundation | Core insight | Application to this project |
| --- | --- | --- |
| Fagan code inspections [R5] and IEEE 1028 [R2] | Review needs a defined procedure, roles, defect taxonomy, and follow-up | Named audit objectives, classified findings, independent follow-up; IEEE 1028-2008 is historical/inactive, not presented as a current certification |
| ISO/IEC 25010:2023 [R3] | Product quality is multidimensional | Evaluate suitability, reliability, maintainability, security, performance, etc., with explicit operational criteria |
| Goal/Question/Metric (GQM) [R6] | Measurement should follow goals and questions | Do not collect arbitrary quality scores or count tests as a substitute for answering the audit question |
| NIST SSDF [R7] and OWASP [FR2] | Security review belongs in a disciplined development lifecycle | Security-specific policies, evidence, and remediation; separate from general correctness |
| Google Tricorder [R8] | Analyzer utility and developer workflow matter | Correlate multiple analyzers, manage noise and false positives, deliver actionable findings |
| SARIF 2.1.0 [R9] | Findings need portable identifiers, locations and result baselines | Export a standardized view while retaining richer internal evidence receipts |
| Delta debugging [R10] | A failure can be localized through controlled reduction | Reproduce and minimize failed workflows/fixtures before asserting a cause |
| Test oracle and mutation research [R11–R13] | Coverage and passing assertions alone do not establish test strength | Ground expected outcomes independently; use deliberate faults to evaluate sensitivity |
| OpenTelemetry and SRE [R14–R15] | Logs, traces, metrics, and trend comparisons illuminate behavior | Correlated runtime evidence, both for failures and suspicious successful runs |
| Assurance cases [R4] | A finding needs an argument linking claim and evidence | Source-bound, independently replayable finding dossiers and documented assumptions |

**Important qualification:** This table synthesizes literature into a proposed architecture. It does not mean that the repository currently implements every listed practice or is certified against any cited standard.

## 5. The five operating modes

### Mode A — Failure-driven investigation

**Input:** GitHub Actions log, traceback, failing test, erroneous artifact, source revision, and optional previous passing revision.

**Investigation:** Correlate the failing step with its producer/consumer APIs, workflow checkout, file paths, environment, dependencies, and nearby source changes. Generate candidate causes, assess competing explanations, and propose bounded reproduction or delta-debugging experiments [R10].

**Output:** Failure timeline; observed symptom; ranked *hypotheses* (not pseudo-probabilities); evidence links; verified cause if established; minimal reproduction; suggested regression test.

**Historical project example:** The earlier GE-03 workflow expected `.graph-state/scientific/latest.json`, whereas the persisted GE state actually used `HEAD.json` plus content-addressed objects. The failure was a contract/checkout-path mismatch, not merely an absent file. This example motivates producer–consumer and workflow graph edges.

### Mode B — Observation-driven runtime investigation

**Input:** A successful or failed workflow's structured events, log fragments, runtime counters, skipped checks, coverage information, and prior-run baselines.

**Investigation:** Ask whether the observed execution was complete and plausible, not only whether its exit code was zero. Track parsing, resolution, rule applicability, graph structure, verification outcomes, time budgets, and suppressed or skipped checks.

**Output:** Runtime observations, regression/anomaly hypotheses, missing evidence, comparison with a meaningful baseline, and recommended targeted experiments.

**Proposed instrumentation examples (not current measured values):** `files_in_scope`, `parse_failures`, `internal_imports_resolved`, `ambiguous_calls`, `rules_eligible`, `rules_executed`, `rules_skipped_by_reason`, `findings_confirmed`, `source_snapshot_sha`, `elapsed_ms`. Zero detected violations must never obscure zero applicable rules.

### Mode C — Implementation and architectural effectiveness review

**Input:** Named concept, requirement, method, algorithm, architecture boundary or subsystem.

**Investigation:** Construct a **requirement–implementation–test–evidence** trace: stated behavior → relevant code → graph relations → executed checks → evidence gaps. Test realistic inputs, edge cases, failure modes, and resource behavior.

**Output:** Conformity assessment, completeness gaps, effectiveness measurements, assumptions and limits, needed verification experiments.

**Historical project example:** “Does import dependency analysis discover downstream repository files?” Requires multi-file resolution, edge direction, transitive reachability and honest handling of dynamic or unresolved imports—not merely successful AST parsing.

### Mode D — Test-effectiveness review

**Input:** A component, expected behavior, tests, fixtures, changed code and known fault patterns.

**Investigation:** Check requirement relevance, strength and independence of the oracle, meaningful assertions, negative and boundary cases, mutation survival, integration fidelity, and flaky behavior. Mutation scores are useful *indicators*, not guarantees of real-fault detection [R11–R13].

**Output:** Test-strength assessment, uncovered behaviors, evidence for survivable defects, and reproducible **test proposals**; proposed tests require approval and isolated execution.

**Historical project example:** A previous RDFLib test returned a tuple even though pytest ignored return values. The correction required assertions on actual results rather than relying on an ignored return. This motivates checks for assertions that could pass vacuously or fail to check expected behavior.

### Mode E — Repository-wide audit

**Input:** Explicit scan scope, source commit, audit policy/profile, and resource budget.

Two variants must remain distinct:

- **Targeted repository audit:** A defined question (for example unresolved imports, prohibited dependencies, unsafe filesystem use, missing verifier execution) applied across the requested scope.
- **Broad repository assurance assessment:** A declared portfolio of narrower audits, each reporting its own results, exclusions and unknowns.

**Output:** Prioritized, deduplicated findings, impact paths, changed-versus-existing results, coverage summary, and unresolved obligations. A full scan is **not** a single prompt claiming to understand every line of the codebase.

## 6. Unified operating model: Goal → Question → Evidence → Verification → Finding → Follow-up

The Audit Engine should build each investigation from a declared objective instead of starting from whatever tool is easiest to run [R6]:

```mermaid
flowchart TD
    A[Audit goal and scope] --> B[Questions, acceptance criteria, hypotheses]
    B --> C[Source and runtime evidence collection]
    C --> D[Resolved code semantic graph]
    D --> E[Rules, graph queries and bounded experiments]
    E --> F[Independent checks and evidence receipts]
    F --> G{Supported conclusion?}
    G -->|Yes| H[Verified scoped finding or passed criterion]
    G -->|No| I[Unresolved hypothesis or incomplete audit]
    H --> J[Review disposition and regression plan]
    I --> J
    J --> K[Versioned outcome and future re-audit]
```

An audit request should fix its source commit, branch, file inclusion/exclusion policy, goal, required checks, tool versions, time/resource budget, and write authority **before** execution. A finding should preserve the exact inputs and state from which it was derived.

### Suggested conceptual contracts (design targets, not implemented API schemas)

| Contract | Minimum responsibility |
| --- | --- |
| `AuditRequest` | Goal, mode, scope, criteria, source revision, budgets, permitted actions |
| `RepositorySourceManifest` | File paths, hashes, exclusions, language/package roots, symlink handling |
| `ResolvedCodeSemanticGraph` | Canonical module/symbol identities, source spans, explicit resolution status |
| `AuditObservation` | Source/runtime measurement, analysis method, evidence reference |
| `VerificationObligation` | Checkable property, verifier, assumptions and applicable model |
| `VerificationReceipt` | Execution/result evidence and content-addressed integrity reference |
| `AuditFinding` | Criterion, expectation, observation, support, limitations, impact, recommendation |
| `AuditDossier` | Overall scope, statuses, covered/uncovered checks, linked findings and replay data |
| `DispositionRecord` | Authorized resolution, recheck outcome, waiver rationale where applicable |

This is a **proposed interface vocabulary**, not permission to replace existing verified services. Implementation should adapt and reuse the present `SemanticGraph`, `VerificationService`, rule evaluator, findings factory, graph evolution services and G3/GE evidence systems.

## 7. Evidence and conclusion policy

### Distinguish evidence classes

- **Direct source evidence:** AST, exact source bytes, commit, file location, resolved symbol or module path.
- **Execution evidence:** Error trace, event, observed timing, test/JUnit outcome, environment and run identifier.
- **Derived graph evidence:** Edges or witness paths reconstructed from source; unsupported or ambiguous resolutions remain labeled.
- **Verification evidence:** Independently checked test property, proof under explicit assumptions, receipt, replay or comparison with oracle.
- **Review evidence:** Human conclusion and its provenance, which must not be confused with machine proof.

### Conclusion statuses

| Status | Meaning |
| --- | --- |
| `observed` | Direct observation; no causal conclusion implied |
| `hypothesized` | Plausible explanation or defect requiring an oracle/check |
| `verified_within_scope` | Declared, checkable property established for identified inputs/assumptions |
| `refuted_within_scope` | A proposed claim failed its relevant check |
| `inconclusive` | Insufficient evidence, ambiguity or a missing oracle |
| `incomplete` | Required scan/check skipped, failed or exceeded a budget |
| `reviewed_disposition` | Human-accepted/rejected/deferred/waived status, separately authorized |

**Do not invent a numerical confidence such as “93%”** without a calibrated model and reference outcomes. Severity, confidence, review priority and evidential status are separate dimensions.

**Fail-safe rule:** If mandatory inputs, source resolution, rules, verifiers or artifact checks are missing, the audit is **incomplete or inconclusive**, even when all executed tests passed. An absence of findings is never a clean audit without adequate scope coverage.

**Proof boundary:** SAT evidence establishes claims about its encoded logical model and assumptions; graph reachability establishes paths in the constructed graph; source-linked findings establish only what their criteria and verifiers justify. None independently proves complete correctness of arbitrary Python execution or the scientific truth of FEM calculations.

## 8. Repository baseline and findings established before Pass 3

**Source of observations:** Pass 1 and Pass 2 of the user-supplied `Repository for audit engine review.zip` snapshot, with development tree `stage1/section-uuids`. The Pass 2 archive comment identified snapshot commit `34ed834431d24f54ea30473f5eee98e84a172cd2`. This single archive did **not** include a separate `main` checkout or full Git history. Counts and defects below are **snapshot-specific** [I1, I2].

### Snapshot inventory

| Inventory | Observed value |
| --- | ---: |
| Repository files | 1,230 |
| Audit-engine files | 150 |
| Test-related files | 189 |
| Documentation files | 237 |
| Python files AST-parsed in Pass 2 | 725 |
| AST import records | 3,474 |
| Call-use observations | 31,699 |
| Relative `from` import statements | 288 |
| AST parse failures | 0 |

The counts are not software quality scores. Parsing 725 files demonstrates syntactic coverage of those files, **not** complete dependency resolution or successful code review.

### Verified integration problems requiring attention

| Priority | Pass 2 finding | Implication for audit reliability |
| --- | --- | --- |
| **P0** | `from . import backend_benchmark as bb` produced an empty import module ID and stopped full graph construction | Real repository source can prevent any graph audit from beginning |
| **P0** | Internal module imports did not resolve to their Python file nodes in a three-file fixture | Transitive dependency conclusions from the extracted graph are unreliable |
| **P0/P1** | Existing rule expects `Module` plus `lifecycle` attributes, while actual builder emits `SoftwareModule`/`SoftwareDependency` without those attributes | Rule-engine tests on hand-built graphs do not demonstrate real-code policy enforcement |
| **P1** | Call observations collapse different `obj.save()`/`Service.run()` call targets into terminal `.save`/`.run` symbols | Source call graph is not resolved interprocedurally |
| **P1** | Relative import levels and aliases are not preserved | Import/call linking loses semantics and ambiguity cannot be properly assessed |
| **P1** | Legacy `SemanticFinding` classifications are not verified `AuditFinding` rule violations | Reporting must not elevate syntactic labels into confirmed defects |
| **P1/P2** | Source scope, exclusions and byte/commit provenance are weak in the legacy runner | Scan claims and comparisons can be incomplete or untraceable |

**Concrete source paths from Pass 2:** `audit_engine/semantic_audit/extractors/ast_extractor.py`, `graph/builder.py`, `runner.py`, `graph/analysis`, `verification/service.py`, `rules/execution.py`, and `specs/rules/architecture/no_production_to_experimental_dependency.yaml`.

### Capabilities to preserve and reuse

- `audit_engine/semantic_audit/core/semantic_graph.py` and five computational graph backends: NetworkX, SciPy, igraph, graph-tool, and SNAP.
- `audit_engine/semantic_audit/graph/analysis/`: graph structure, dependency and path analyses.
- `audit_engine/semantic_audit/verification/`: obligations, verifier registry and sealed receipts.
- `audit_engine/semantic_audit/rules/` and `findings/`: explicit policies and finding lifecycle.
- `audit_engine/semantic_audit/orchestration/`: bounded execution and replanning.
- `audit_engine/semantic_audit/evolution/`: snapshots, deltas, impact and re-verification.
- `audit_engine/semantic_audit/high_assurance/`: explicitly scoped high-assurance static checks and proof services.
- G3, GE, G4–G7 and RI decision/evidence, RDF provenance and reasoning services — **completed infrastructure, not proof of an operational code-auditing entrypoint**.

The legacy `audit_engine/semantic_audit/runner.py` currently performs AST extraction, basic classifications and JSON graph/report emission; it does not connect all these advanced services in its code-review path. Pass 2 verified **36 targeted component tests** (14 graph/orchestration, 22 verification/rule/findings), but not end-to-end real-repository audit accuracy [I2].

### Workflow governance observation

Pass 1 found `.github/workflows/FEA-pipeline.yml` with a six-hour schedule and `.github/workflows/latex-audit.yml` with a push trigger in the development snapshot. Those differ from the user's current **manual-only validation** practice. Their continued existence is a review issue, not permission to alter them now. The current `main` branch dispatcher was not contained in this snapshot [I1].

## 9. Minimum acceptance corpus: audit the auditor

Before productionizing the Audit Engine, assemble a versioned collection of positive and negative fixtures. Label source facts and expected findings *independently of the implementation*. Include real historical regressions and preserved-correct controls. Suggested initial matrix:

| ID | Scenario | Required outcome |
| --- | --- | --- |
| C01 | Bare `from . import x` | Graph builds; target resolved or explicitly unresolved with reason; never an empty node ID |
| C02 | Nested relative import, alias and `__init__.py` package | Correct module/source identity and import semantics |
| C03 | `app → service → db` multi-file chain | Transitive closure reaches actual in-repository files |
| C04 | Same terminal method name on distinct receiver types | Separate source call sites; no invented definite callee when ambiguous |
| C05 | Dynamic imports/unsupported constructs | Scope or resolution marked `unknown`; not silently considered clean |
| C06 | Prohibited production-to-experimental dependency | True positive, cited graph path, applicable rule, verification receipt |
| C07 | Permitted production dependency | No violation; verifies false-positive behavior |
| C08 | Incorrect workflow artifact path, missing producer, wrong checkout | Correlate failure with code/workflow contract; reproduce actual cause |
| C09 | Workflow passes but rules silently skip | Audit status `incomplete`, not `passed` |
| C10 | Weak unit test checks only non-null graph | Flag inadequate behavior oracle; propose stronger expected graph assertions |
| C11 | Inject reversed edge, dropped import, bypassed assertion | Meaningful tests detect mutants/faults; report survivors and invalid/equivalent mutants honestly |
| C12 | Change removes or adds forbidden dependency | Stable finding baseline, resolved/introduced states, scoped re-verification |
| C13 | Tamper with source bytes or rehash a forged report | Reject stale source bindings and invalid evidence |
| C14 | Requested full scan omits generated/external/failed sources | Report explicit scope exclusions and incompleteness |
| C15 | Unchanged source and toolchain rerun | Stable identities and equivalent supported findings |

The corpus must be evaluated using **true negatives as well as injected defects**. Do not define arbitrary precision/recall thresholds until measured baselines and an adequately representative corpus exist [R11–R13, FR1].

## 10. Evaluation metrics and exit conditions

Use Goal/Question/Metric to define a small measurement set [R6]. Proposed dimensions:

| Dimension | Example measure | Interpretation safeguard |
| --- | --- | --- |
| Source-model fidelity | Labeled imports/calls/edges correctly represented | Separate confirmed, ambiguous, external and unsupported cases |
| Audit completeness | Required files and rules completed / planned | Report all exclusions and reason codes |
| Finding precision and recall | True/false positives on labeled fixtures | Avoid computing over self-labeled outputs |
| Root-cause accuracy | Reproduced failures whose stated cause survived experiment | “Matched error message” is not root-cause verification |
| Evidence accuracy | Findings with valid commit/span/receipt/reference | Independently replay and reject tampered records |
| Test oracle effectiveness | Requirement-bearing assertions, injected fault detection | Mutation score is not a proof of general correctness |
| Baseline stability | Correct same/new/resolved finding classifications | Bind comparisons to exact commits and policy revisions |
| Efficiency | Wall time, CPU/memory, scan/query latency by corpus size | Compare like environments and report variations |
| Operational usefulness | Actionable, reviewer-accepted findings; time to reproduction | Review quality and false positives, not raw finding volume |

**Initial quality gates** should require, without asserting unmeasured percentage targets:

1. All C01–C15 acceptance cases have separately recorded ground truth and check results; expected unresolved cases are explicitly classified.
2. Mandatory source-to-graph extraction does not crash on the assessed source scope.
3. Rule applicability and graph-node schema are reconciled for at least one **real-source** architecture violation and a corresponding correct control.
4. Findings reference real source spans and valid evidence; stale/tampered evidence fails verification.
5. No “clean” result is issued when critical analyzers, source files, or rules were skipped.
6. The evaluator records false positives, false negatives, mutation survivors, known limitations and tool versions.
7. A complete manual GitHub acceptance run and full regression produce detached, source-bound evidence; write permissions remain denied by default.

## 11. Execution and security governance

- All **new validation workflows** must use `workflow_dispatch` only, unless the user explicitly changes this policy. Preserve the existing `main` dispatcher and its separate main/development checkout strategy.
- Code review is **read-only by default**. New experiment execution, fault injection, generated tests or fuzzing must run in an isolated temporary working copy with restricted filesystem, network and repository permissions.
- New analyses must not silently publish fixes, commit persistent graph state, mutate original test fixtures, approve scientific claims, or merge code.
- Do not execute untrusted repository-supplied instructions without a controlled execution policy. Runtime investigation may be budgeted or unsupported for unsafe code.
- Capture hashes of sources, configuration, graph state and reports; retained project history must not depend solely on expiring GitHub Actions artifacts.
- Prefer append-only findings/decision outcomes linked to evidence; protect privileged dispositions with explicit human authorization.
- An AI-assisted analyzer may propose a diagnosis or test, but **not self-certify its own hypotheses or generated oracles**.
- External tools and scanners may contribute observations, but their own limitations, rule versions and result provenance must remain visible.

## 12. Planned investigation and implementation sequence

This is **proposed work**, not completed implementation.

### Pass 3 — Operational contract and controlled evaluation (next, only upon authorization)

1. Trace the existing source→graph→rule→verification→finding execution contracts, including actual call sites and exception paths.
2. Execute representative C01–C15 cases against the unchanged repository and label **present / partially connected / missing / unreliable**.
3. Identify shared interfaces that can be reused without duplicating G3/GE/G7/high-assurance functionality.
4. Measure the initial source-resolution, finding/evidence and test-effectiveness baselines; record false positives and unknown cases.
5. Deliver an exact design and acceptance contract for the first substantial code-audit implementation patch, with no code changes during Pass 3.

### AE-01 — Reliable source model and end-to-end architecture audit (future)

Fix source discovery, module identity, relative and aliased imports, uncertainty-aware call observations, schema alignment, and a real-code architecture rule path from source to verified finding. Require reproducible source manifests and meaningful positive/negative tests.

### AE-02 — Failure and runtime investigation (future)

Integrate GitHub execution evidence, producer–consumer workflow relationships, meaningful structured telemetry, fault reproduction, bounded experiments and stable incident-to-finding correlation.

### AE-03 — Test-effectiveness and implementation assessment (future)

Use independent behavioral contracts, mutation/reference fixtures, differential/metamorphic relations where appropriate, and traceable test improvement proposals. Do not treat auto-generated tests as their own independent validation.

### AE-04 — Repository-wide and incremental auditing (future)

Compose validated audit policies into a bounded full-repository portfolio; track source and rule changes, findings across revisions, SARIF-compatible export, budgets and explicitly unresolved coverage. Require an end-to-end reproducible acceptance pilot before describing the system as an operational code auditor.

**Only after the code-auditing acceptance phase** should we design separate criteria for extraction, scientific writing, assembly and publication quality. Those future modes may reuse the evidence lifecycle but require their own criteria and independent scientific or document oracles.

## 13. Responsibilities and completion semantics

**Current state:** Pass 1 and Pass 2 are examination reports; the historical G3/GE/G4–G7/RI infrastructures are separate closed milestones. The new Audit Engine workstream is **initiated, not delivered**.

**Short-term decision:** Adopt this charter as the design basis for Pass 3; refrain from implementation until the existing engine has been evaluated against the proposed operational contract.

**Definition of code-auditor readiness:** The engine reliably takes a declared repository source scope and audit policy, constructs an evidence-linked source semantic graph, runs applicable checks, distinguishes findings from hypotheses, reports missing coverage, and produces replayable, reviewable results on real code. Passing its own component unit tests alone does not satisfy this definition.

**Human authority:** Audit recommendations are advisory until reviewed. Verification evidence supports specific conclusions within scope; it never grants autonomous code publication or scientific approval.

---

## 14. References

The following are **external research, standards and industry sources** used to inform the *proposed design*. Their inclusion does not imply certification or full compliance. Proprietary standards may provide only a public abstract without the full text.

- **[R1] ISO (2026).** *ISO 19011:2026 — Guidelines for auditing management systems*. Evidence-based, criteria-driven audit principles (adapted here, not claimed as software-specific certification). https://www.iso.org/standard/19011
- **[R2] IEEE (2008).** *IEEE 1028-2008 — Standard for Software Reviews and Audits*. Historical review taxonomy; inactive/reserved status should be noted. https://standards.ieee.org/standard/1028-2008.html
- **[R3] ISO/IEC (2023).** *ISO/IEC 25010:2023 — Product quality model*. https://www.iso.org/standard/78176.html
- **[R4] Software Engineering Institute, Carnegie Mellon University (2013).** *Assurance Cases and Confidence*. https://www.sei.cmu.edu/blog/assurance-cases-and-confidence/
- **[R5] Fagan, M. E. (1976).** “Design and code inspections to reduce errors in program development.” *IBM Systems Journal*, 15(3), 182–211. https://doi.org/10.1147/sj.153.0182
- **[R6] Basili, V. R. (1992).** *Software Modeling and Measurement: The Goal/Question/Metric Paradigm*. University of Maryland technical report. https://drum.lib.umd.edu/items/8119803a-362b-42ec-b6ce-2311713e7236
- **[R7] Souppaya, M., Scarfone, K., & Dodson, D. (2022).** *NIST SP 800-218 — Secure Software Development Framework (SSDF) v1.1*. https://csrc.nist.gov/pubs/sp/800/218/final
- **[R8] Sadowski, C., van Gogh, J., Jaspan, C., Söderberg, E., & Winter, C. (2015).** “Tricorder: Building a Program Analysis Ecosystem.” *ICSE*. https://research.google/pubs/tricorder-building-a-program-analysis-ecosystem/
- **[R9] OASIS (2020, with 2023 errata).** *Static Analysis Results Interchange Format (SARIF) 2.1.0*. https://www.oasis-open.org/standard/sarifv2-1-os/
- **[R10] Zeller, A., & Hildebrandt, R. (2002).** “Simplifying and Isolating Failure-Inducing Input.” *IEEE Transactions on Software Engineering*, 28(2), 183–200. https://doi.org/10.1109/32.988498
- **[R11] Barr, E. T., Harman, M., McMinn, P., Shahbaz, M., & Yoo, S. (2015).** “The Oracle Problem in Software Testing: A Survey.” *IEEE Transactions on Software Engineering*, 41(5), 507–525. https://doi.org/10.1109/TSE.2014.2372785
- **[R12] Jia, Y., & Harman, M. (2011).** “An Analysis and Survey of the Development of Mutation Testing.” *IEEE Transactions on Software Engineering*, 37(5), 649–678. https://doi.org/10.1109/TSE.2010.62
- **[R13] Just, R., Jalali, D., Inozemtseva, L., Ernst, M. D., Holmes, R., & Fraser, G. (2014).** “Are Mutants a Valid Substitute for Real Faults in Software Testing?” *FSE*, 654–665. https://homes.cs.washington.edu/~mernst/pubs/mutation-effectiveness-fse2014-abstract.html
- **[R14] OpenTelemetry.** *Documentation: Traces, metrics and logs*. https://opentelemetry.io/docs/
- **[R15] Google SRE.** *Monitoring Distributed Systems*, especially measurement and the four golden signals. https://sre.google/sre-book/monitoring-distributed-systems/
- **[R16] ASME (2019; reaffirmed 2025).** *V&V 10 — Standard for Verification and Validation in Computational Solid Mechanics*. Future FEM-specific extension, outside initial code-auditing scope. https://www.asme.org/codes-standards/find-codes-standards/standard-for-verification-and-validation-in-computational-solid-mechanics/2019

### Internal repository review sources

- **[I1]** `Audit_Engine_Repository_Review_Pass_1.md` — 13 October 2026; repository structural inventory, subsystem map, workflow policy observations.
- **[I2]** `Audit_Engine_Repository_Review_Pass_2_Code_Auditing.md` — 13 October 2026; AST scan, reproduced source-model failures, rule-schema mismatches and current code-auditing maturity.
- **[I3]** `AE-00_Audit_Engine_Architecture_Assessment.md` — early architecture inventory; its original scientific-document implementation proposal is **superseded in sequencing** by this code-first charter.

These are project work products, not independently peer-reviewed publications. File names are provided for repository/wiki cross-reference; their availability as GitHub Wiki pages must be established separately.

---

## 15. Further Reading

These resources are **recommended for deeper study** and are not claims that their techniques are already implemented in this repository.

1. **NIST Software Assurance Reference Dataset (SARD)** — A corpus and methodology for evaluating analyzers on known weaknesses and correct controls. Useful inspiration for an independently labeled Audit Engine evaluation corpus. https://www.nist.gov/itl/csd/secure-systems-and-applications/software-assurance-reference-dataset-sard-manual
2. **OWASP Code Review Guide** — Practical secure-review methodology and code-level control checks. Relevant when adding security-specific audit policies after source-resolution reliability. https://owasp.org/projects/code-review-guide
3. **NASA Software Engineering Handbook — Goal/Question/Metric** — Operational examples of goal-driven software measurement and evidence collection. https://swehb.nasa.gov/spaces/SWEHBVB/pages/32604343/7.14%2B-%2BImplementing%2BMeasurement%2BRequirements%2Band%2BAnalysis%2Bfor%2BProjects
4. **Defects4J** — Reproducible historical software faults; useful experimental methodology, although its Java corpus is not a drop-in benchmark for this Python audit system. https://defects4j.org/
5. **OASIS SARIF 2.1.0 full specification** — Detailed result identity, locations, provenance and baseline-state structures for portable code-audit results. https://docs.oasis-open.org/sarif/sarif/v2.1.0/sarif-v2.1.0.html
6. **Google SRE — Monitoring Distributed Systems** — How to turn successful and failed execution signals into useful investigations rather than raw log volume. https://sre.google/sre-book/monitoring-distributed-systems/
7. **ASME VVUQ resource hub** — Further mathematical and engineering verification references for the later, explicitly separate FEM numerical-assurance phase. https://www.asme.org/codes-standards/vvuq-standards
