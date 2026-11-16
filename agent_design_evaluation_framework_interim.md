# Agent Design, Execution and Evaluation Framework

**Status:** Interim working specification (v0.1)  
**Date:** 2026-11-16  
**Audience:** Human designers, coding agents (Claude Code, Codex and equivalents), implementers and reviewers  
**Scope:** A technology-agnostic method for specifying, implementing, observing and evaluating software agents.  
**Authority:** This document captures agreed principles and explicitly labels open design questions. It is not a mandate to build a shared agent runtime or universal evaluation platform.

---

## 1. Purpose and operating model

The framework creates a **common design language between humans and coding agents**. It supports both greenfield agents and changes to existing systems. Each agent may use a different language, framework, database, model provider, hosting environment and integration stack.

**Core principle:** *Specify intended behaviour, data and architecture; implement against those specifications; capture actual execution as evidence; evaluate independently; use findings to guide reviewed improvements.*

The framework comprises:

1. **Definition graph** — intended behaviour, workflow, decisions, constraints and acceptance criteria.
2. **Data graph** — logical data, schemas, provenance, transformations, permissions and artifact contracts.
3. **Architecture graph** — collaboratively agreed components, infrastructure, interfaces, dependencies and design decisions.
4. **Execution graph** — observed runtime events and causal links, with references to controlled artifacts.
5. **Evaluation process** — a separately executed capability that orchestrates tests, inspects execution evidence, analyses historical behaviour and produces reports.

The first three are **design specifications stored with the agent's code**. The fourth is **runtime evidence**, not a manually maintained prediction of what happened. Evaluation is a first-class specification and independent process, but not necessarily a fifth graph.

### 1.1 Roles

| Role | Responsibility | Initial operating mode |
|---|---|---|
| Human designer / owner | Establish requirements, constraints, architecture, decision authority and acceptance criteria; approve material changes | Design conversation and review |
| Coding agent | Read specifications and repository; identify gaps and conflicts; propose implementation; implement approved changes; supply verification evidence | Manually invoked Claude Code / Codex session |
| Runtime agent | Perform the domain task; emit agreed events and controlled artifacts | Running application or service; may be long-lived |
| Evaluation agent | Provision isolated test runtime, execute test cases, inspect evidence, compare with baselines, produce actionable reports | Independent, on-demand process built for the individual agent |

**Initial deployment model:** two distinct running processes when evaluating (runtime-under-test and evaluator), plus a manually invoked coding agent. A production runtime may run continuously and must remain independent of evaluation.

### 1.2 End-to-end flow

```mermaid
flowchart TD
  DEF[Definition graph] --> DEV[Collaborative design and coding agent review]
  DATA[Data graph] --> DEV
  ARCH[Architecture graph] --> DEV
  REPO[(Agent repository: specs + code)] <--> DEV
  DEV --> PROD[Production runtime]
  DEV --> TEST[Isolated runtime under test]
  PROD --> OBS[Production execution graphs + artifacts]
  TEST --> TOBS[Test execution graphs + artifacts]
  EVALSPEC[Evaluation specification in repository] --> EVAL[Independent evaluation agent]
  EVAL -->|provisions and invokes| TEST
  TOBS --> EVAL
  OBS -->|read-only analysis| EVAL
  HIST[(Historical runs, validated cases and baselines)] --> EVAL
  EVAL --> REPORT[Structured and human-readable evaluation reports]
  REPORT -->|manual handoff| DEV
```

---

## 2. Design principles and boundaries

**Agreed principles**

- **No mandated implementation stack.** Choose per agent and its constraints.
- **Specifications live with code in the agent's Git repository.** Version together; historical specifications are available from Git history.
- **One architecture graph per current design version.** The graph represents the agreed architecture for the current or next intended version. The repository is evidence of actual implementation. Do not maintain separate current-state and target-state architecture graphs by default.
- **Architecture is collaboratively designed.** Human and coding agent may propose and challenge choices; agreed fixed decisions are not silently overridden.
- **Definition and data are independent of physical implementation.** Existing Excel files, APIs and databases can map into a logical model without forcing users to reorganise their information.
- **Runtime execution is evidence.** Do not confuse an intended path in the definition graph with an observed path in the execution graph.
- **Artifact capture is explicit and proportionate.** Persist selected inputs and outputs as controlled artifacts where defined; execution events reference them.
- **Evaluation is independent of production.** Active evaluation uses a separate runtime with test data and simulated external effects. Inspection of production traces is read-only.
- **Evaluation does not edit code or approved specifications.** It reports findings and recommendations for manual coding-agent handoff and human review.
- **Historical behaviour is evidence, not automatically truth.** A repeated incorrect output does not become a correctness baseline.
- **Start small.** Do not require event sourcing, a graph database, an LLM evaluator or shared infrastructure unless justified.

**Terminology:** A *graph* is a model of identifiable nodes and typed relationships. It may be stored as YAML/JSON/Markdown and rendered as Mermaid; no graph database is implied.

---

## 3. Definition graph — intended behaviour

**Question answered:** *What must the agent do, under what conditions, and what counts as success?*

A definition graph specifies tasks/steps, permitted transitions, branches, retries, failure paths, constraints and expected outputs. It does **not** prescribe which class, service or programming language implements a step.

### 3.1 Minimum information per step

| Field | Meaning |
|---|---|
| `id` | Stable identifier across specification, execution and evaluation |
| `purpose` | Human-readable responsibility |
| `inputs` / `outputs` | References to data-contract IDs |
| `transitions` | Allowed next steps and conditions |
| `failure_policy` | Error behaviour, bounded retries or escalation |
| `constraints` | Relevant operational, security, infrastructure or business constraints |
| `acceptance` | Observable conditions required for success |

Example (illustrative, not a mandatory schema):

```yaml
id: DEF-INTERPRET-REQUEST
purpose: Resolve a user's request into a supported reporting intent
inputs: [DATA-USER-REQUEST]
outputs: [DATA-REPORT-QUERY]
behaviour:
  - Try deterministic interpretation first
  - Use an LLM fallback only for unrecognised or ambiguous requests
  - Validate the resulting intent and parameters
transitions:
  - when: valid_intent
    to: DEF-QUERY-REPORTS
  - when: cannot_interpret
    to: DEF-REQUEST-CLARIFICATION
constraints:
  - No reporting deadlines are calculated by the LLM
acceptance:
  - Recognised requests do not invoke the LLM
  - Invalid parameters cannot reach the reporting service
```

A constraint can apply at agent, workflow or step level. An infrastructure constraint (e.g., must run on an existing workstation, must function offline, cannot contact a cloud provider) is recorded here as a requirement and addressed by an explicit architecture decision.

---

## 4. Data graph — information and artifact contracts

**Question answered:** *What information exists, where does it originate, what may happen to it, and where does it go?*

Model **logical entities**, **JSON contracts**, **relationships**, **transformations**, **source ownership**, **access rules**, **provenance**, and **artifact retention**. Distinguish:

- **Source data:** Authoritative external or user-maintained information.
- **Derived data:** Outputs computed from source data by defined transformations.
- **Operational state:** Information created or updated during operation; specify its authority explicitly.
- **Controlled artifacts:** Captured, identifiable inputs/outputs needed for traceability, replay or evaluation.

### 4.1 Data node contract

Recommended attributes:

```yaml
id: DATA-REPORT-RESULT
name: Reports due result
schema: schemas/reports-due.schema.json
source_of_truth: derived
produced_by: [DEF-QUERY-REPORTS]
consumed_by: [DEF-FORMAT-RESPONSE]
operations: [read, filter, format]
artifact_policy:
  capture: required       # required | optional | none
  immutable: true
  access: restricted
  retention: policy-defined
provenance:
  required_refs: [source_dataset_version, definition_step_id]
```

**Artifact policy is not a universal instruction to store everything.** Define retention, privacy, encryption, redaction and replay permissions for each artifact class. Secrets and sensitive personal information should not be copied into traces or evaluation reports by default.

### 4.2 Example logical lineage

```mermaid
flowchart LR
  X[Excel workbook v12] --> P[Validated dataset v12]
  P --> Q[Reports-due result]
  Q --> M[Slack message artifact]
  Q -. future .-> S[Signal weekly message artifact]
```

A coding agent must not assume that logical entities map one-to-one to database tables, Excel tabs or services. Physical mappings belong in the architecture/implementation design and should be traceable to logical data-contract IDs.

### 4.3 JSON Schema example

```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "$id": "urn:agent:data:report-query:1",
  "type": "object",
  "additionalProperties": false,
  "required": ["intent", "monthsAhead", "status"],
  "properties": {
    "intent": { "const": "GET_REPORTS_DUE" },
    "monthsAhead": { "type": "integer", "minimum": 1, "maximum": 12 },
    "reportType": { "type": ["string", "null"] },
    "status": { "enum": ["all", "outstanding", "completed"] }
  }
}
```

This is a **worked example**, not the final ORBAT contract. Time windows, identifiers and reporting semantics still require domain decisions.

---

## 5. Architecture graph — agreed technical design

**Question answered:** *What components and infrastructure should implement the specified behaviour and data flows?*

This graph is **a product of human–coding-agent discussion**, not merely a diagram reverse-engineered from code. It can specify existing infrastructure constraints, selected technologies, component responsibilities, interfaces, deployment choices, proposed changes and deliberately open decisions.

The repository represents the actual code. The coding agent inspects it and reports discrepancies against the architecture specification. **Do not create a second manually maintained 'current implementation' graph.** Git history preserves earlier architecture versions.

### 5.1 Decision authority

| Status | Meaning | Coding-agent behaviour |
|---|---|---|
| `fixed` | Approved requirement or decision | Implement as specified or raise a conflict; do not silently change |
| `preferred` | Chosen approach, open to challenge | Follow unless a justified alternative is proposed and approved |
| `open` | Unresolved design choice | Investigate, recommend and request decision when material |
| `deferred` | Explicitly out of scope for this increment | Do not implement without approval |

Example:

```yaml
architecture_decisions:
  - id: ADR-001
    topic: interactive_channel
    decision: Slack
    authority: fixed
    rationale: Existing user workflow
  - id: ADR-002
    topic: cached_data_storage
    decision: Relational database
    authority: preferred
  - id: ADR-003
    topic: implementation_language
    authority: open
  - id: ADR-004
    topic: signal_weekly_notifications
    authority: deferred
```

### 5.2 Required coding-agent architecture review

Before material implementation work, the coding agent should:

1. Read the design specifications and applicable decisions.
2. Inspect relevant source code, tests, build files, infrastructure-as-code and configuration.
3. Identify what is already implemented, what is missing and what conflicts with the specification.
4. Propose component changes, interfaces, migrations, tests and deployment impacts.
5. Surface risks and alternatives, respecting fixed/preferred/open/deferred authority.
6. Request approval for changes to fixed decisions or material architecture changes.
7. Implement approved changes; cite code locations and tests in its completion report.

**Do not change the specification simply to make existing code appear compliant.** Propose a specification change explicitly if the implementation exposes a better design.

---

## 6. Execution graph — observed runtime evidence

**Question answered:** *What actually happened, in what order, using which inputs, producing which outputs, and with what result?*

The execution graph is constructed from **runtime events**, not authored as an expected flow. It captures step attempts, decisions, branches, retries, external calls, timings, errors, artifact references and causal links. The definition graph gives stable step identifiers for mapping observed behaviour to intended behaviour.

A simple agent may implement this using structured logs and an artifact directory. A complex agent may use durable events, traces, databases and object storage. **The framework specifies evidence requirements, not a compulsory observability product.**

### 6.1 Minimum event envelope (proposed)

```json
{
  "schemaVersion": "1.0",
  "runId": "run-123",
  "eventId": "evt-456",
  "parentEventId": "evt-455",
  "stepId": "DEF-QUERY-REPORTS",
  "attempt": 1,
  "eventType": "step.completed",
  "timestamp": "2026-11-16T07:00:00Z",
  "durationMs": 42,
  "status": "success",
  "inputArtifactRefs": ["dataset-v12", "query-abc"],
  "outputArtifactRefs": ["report-result-def"],
  "attributes": {
    "sourceDatasetVersion": "12",
    "recordsReturned": 9
  }
}
```

**Recommended event identity:** `runId`, `eventId`, `stepId`, `attempt`, timestamp, outcome, correlation/parent reference, and declared input/output artifact references. Event names, timestamps, ordering and privacy policies must be documented. Failed steps must be represented, not just successful ones.

### 6.2 Artifact references and replay

- Events reference immutable artifact identifiers where the data graph requires capture.
- Artifact metadata should record schema version, content integrity information, source/provenance, access policy and retention.
- For model calls, capture model identity/version, prompt/template/config version, input/output references and relevant execution parameters **where permitted**.
- Replaying a run requires explicit authorization and an isolated environment; not all external effects or model outputs can be reproduced exactly.
- Never log credentials, tokens or unrestricted sensitive source material as event attributes.

---

## 7. Evaluation agent — independent quality control and diagnostics

**Question answered:** *Did the agent behave correctly and reliably, how does it compare with history, and what should be investigated or improved?*

### 7.1 Agreed initial architecture

- Each agent repository contains its **own evaluation specification**.
- For the first implementation, **each agent has its own evaluation implementation**, generated/maintained by a coding agent; do not build a universal evaluation platform prematurely.
- Evaluation runs as a **separate process** from the production runtime.
- Active tests run against an **isolated runtime instance** with controlled fixtures and simulated or sandboxed integrations. They must not send live messages, modify production databases or replace live source files.
- Evaluation can separately **read and inspect historical/production execution graphs**, subject to access policy, without changing the production system.
- The evaluator **orchestrates** test setup, runtime invocation, evidence collection, checking, reporting and teardown.
- The evaluator produces **machine-readable and human-readable reports** for **manual handoff** to Claude Code/Codex. It does not autonomously modify code or approved specifications.

### 7.2 Evaluation capabilities

| Capability | Input | Output |
|---|---|---|
| Release quality control | Candidate code, approved specification, controlled fixtures | Pass/fail per check, regressions, release recommendation with evidence |
| Operational diagnostics | Existing execution graphs and artifact references | Failures, missing evidence, unusual paths, retry/error analysis |
| Historical comparison | Comparable historical runs, versions and baselines | Trends, distributions, changes and uncertainty |
| Improvement analysis | Failed checks and recurring patterns | Prioritised findings, likely causes, proposed tests/changes |
| Coverage analysis (candidate) | Definition paths and observed/tested paths | Untested branches and failure paths |
| Failure reproduction (candidate) | Historical run with permitted artifacts | Isolated replay attempt and reproduction report |
| Test-case proposals (candidate) | Recurring failures and coverage gaps | Proposed new cases for review, not automatically trusted ground truth |

**Execution modes** are separate from capabilities: on-demand, pre-release, scheduled inspection, or event-triggered (future). Do not confuse a mode with a distinct evaluator implementation.

### 7.3 Orchestrated evaluation lifecycle

1. **Select** evaluation specification, candidate revision, cases and optional historical comparison cohort.
2. **Provision** isolated runtime, controlled fixtures and mock/sandbox integrations.
3. **Execute** test requests; record code/spec/model/config versions and environment.
4. **Capture** execution events and declared input/output artifacts.
5. **Check** contracts, process conformance, deterministic correctness, semantic quality where required, and operational constraints.
6. **Compare** with validated expected results and appropriately comparable historical distributions.
7. **Report** findings with run IDs, step IDs, artifact references, severity and reproducible evidence.
8. **Tear down** isolated runtime; retain evidence according to policy.
9. **Review** report manually with the coding agent; changes are proposed, approved and re-evaluated.

### 7.4 Evaluation dimensions

| Dimension | Example check | Evidence needed |
|---|---|---|
| Contract validity | JSON output matches declared schema | Output artifact and schema version |
| Behaviour/process | Recognised request bypasses LLM | Execution path and model-call events |
| Domain correctness | Correct report set and owners | Fixture, expected result, query result |
| Data lineage | Output is linked to correct source workbook | Artifact provenance and dataset version |
| Operational reliability | Errors, retries, missing steps, delivery failures | Event graph and outcomes |
| Performance/cost | Latency, model calls, token/resource usage | Timing and usage metadata |
| Semantic quality | Evidence-supported deduction, useful explanation | Controlled artifacts and independent rubric/judge/human review |

**A valid schema and normal-looking execution do not prove a correct answer.** Use independently established expected results or domain review when assessing correctness.

### 7.5 Example evaluation case (illustrative)

```yaml
id: EVAL-REPORTS-001
purpose: Reports due over the next three months
candidate_revision: supplied-at-runtime
fixture: fixtures/orbat-test-001.xlsx
clock: "2026-11-16T09:00:00Z"
request: "Which reports are due in the next 3 months?"
expected:
  report_ids: [REPORT-001, REPORT-004, REPORT-007]
  interpretation_method: deterministic
checks:
  - id: output_schema_valid
  - id: exact_report_ids
  - id: correct_reporting_officers
  - id: no_llm_call
  - id: source_dataset_version_recorded
```

The fixture, expected results and calendar semantics must be defined by the agent's domain owner. Do not derive expected answers solely from the implementation under test.

---

## 8. Statistical evaluation from historical execution graphs

**Purpose:** Move beyond pass/fail to detect abnormal runs, trends, regressions and possible improvements using historical execution evidence.

### 8.1 Three separate questions

1. **Correctness:** Does the result meet independently defined requirements?
2. **Statistical normality:** Is the observed behaviour unusual relative to *comparable* historical runs?
3. **Improvement/regression:** Is the candidate implementation measurably better or worse than the reference version?

A historically common failure is still a failure. **Never treat frequency of an output as proof of correctness.**

### 8.2 Two baseline classes

- **Operational baselines:** Derived from appropriately filtered production/test execution records; describe latency, error rate, retries, model-call frequency, execution paths, throughput and resource usage. A successful execution can contribute to operational statistics without being certified correct.
- **Validated quality baselines:** Derived from independently checked fixtures, reviewed historical cases or approved ground truth; describe accuracy, evidence quality, correct interpretation and other quality measures.

Baselines should be **versioned**, with provenance, cohort definition, sample size, time window, code/model/config versions, inclusion/exclusion rules and calculation method.

### 8.3 Start with interpretable methods

- Per-step and per-workflow counts, error rates, fallback rates, retry rates and path frequencies.
- Median, p90/p95/p99 latency, distributions and rolling trends.
- Grouped comparisons by intent, workload size, execution path, model and environment.
- Before/after comparisons on **matched cases** where feasible; include sample sizes and uncertainty.
- Thresholds and outlier detection as **diagnostic signals**, not automatic correctness verdicts.
- Repeated LLM trials for nondeterministic steps; record variability and judge limitations.

**Statistical safeguards:** Avoid mixing unlike workloads; avoid treating correlated/repeated runs as independent; distinguish small samples from strong evidence; prevent baseline contamination after releases; account for seasonality, workload shifts and changes to instrumentation. A p99 threshold should not be inferred from a tiny sample. A production baseline may change without a code change because the inputs changed.

### 8.4 Example baseline contract (proposed)

```json
{
  "baselineId": "baseline-interpret-v1",
  "kind": "operational",
  "stepId": "DEF-INTERPRET-REQUEST",
  "cohort": {
    "intentFamily": "reporting",
    "executionPath": "deterministic",
    "environment": "production"
  },
  "sampleSize": 500,
  "metrics": {
    "latencyMs": { "median": 40, "p95": 110 },
    "errorRate": 0.008
  },
  "sourceRunSetRef": "runs-cohort-2026-11",
  "calculationVersion": "stats-v1"
}
```

All numeric values above are **illustrative**, not actual ORBAT measurements.

### 8.5 Historical runs as test candidates

Historical execution graphs can provide inputs, paths and failure patterns for new tests. **Promoting a historical run into a correctness test requires validation** of expected outcomes; otherwise it remains an observational case or a regression-difference detector. Replay only retained, authorized artifacts in an isolated environment.

### 8.6 Evaluation report contract (proposed)

```json
{
  "evaluationRunId": "eval-001",
  "specRevision": "git-commit-or-tag",
  "candidateRevision": "git-commit-sha",
  "mode": "release_quality_control",
  "overallStatus": "failed",
  "summary": {
    "passed": 4,
    "failed": 1,
    "inconclusive": 0
  },
  "findings": [
    {
      "checkId": "EVAL-REPORTS-001/exact_report_ids",
      "severity": "high",
      "status": "failed",
      "stepId": "DEF-QUERY-REPORTS",
      "runId": "run-123",
      "expectedArtifactRef": "expected-001",
      "observedArtifactRef": "actual-001",
      "description": "One expected report is missing",
      "suggestedInvestigation": "Review date-window calculation"
    }
  ]
}
```

A report should distinguish **failure**, **warning/anomaly**, **inconclusive** and **not evaluated**. It should identify test coverage, limitations and baseline suitability; it must not present a statistical anomaly as a proven defect.

---

## 9. Repository integration and coding-agent instructions

**Recommended minimal layout** (adapt to each existing repository; do not reorganise a mature codebase unnecessarily):

```text
agent-repository/
  specs/
    README.md
    definition.yaml
    data.yaml
    architecture.yaml
    evaluation.yaml
    schemas/
    decisions/
  src/                  # existing project structure may differ
  tests/
  evaluation/           # agent-specific evaluator code and fixtures
  README.md
```

Execution event **contracts** belong in `specs/`; generated runtime graphs and artifacts do not normally belong in Git. Store them in controlled runtime/evaluation storage with retention policies. Small, sanitized fixtures and expected results may be versioned in Git.

### 9.1 Instructions for a coding agent receiving this framework

1. **Read first:** This document, the agent-specific specifications, relevant ADRs and repository guidance.
2. **Do not infer that examples are approved domain requirements.** Distinguish `fixed`, `preferred`, `open` and `deferred` decisions; identify unresolved contracts.
3. **Inspect the repository** before proposing a rewrite. Existing code is implementation evidence; the current specification is intended design.
4. **Produce a concise design review** listing gaps, conflicts, risks, proposed changes, unresolved questions and relevant code paths.
5. **Request approval** before overriding fixed decisions, changing source-of-truth rules, adding production side effects or materially altering architecture.
6. **Implement incrementally** and keep identifiers consistent across definition steps, data contracts, architecture components, runtime events and evaluation checks.
7. **Instrument only what the spec requires**, with secure artifact handling and useful failure evidence.
8. **Implement isolated evaluation** and ensure no test can contact live messaging endpoints or mutate production state.
9. **Run the evaluation suite**, produce an evidence-backed report and state what was not tested.
10. **Update specifications intentionally** when design changes are approved; commit specs and code together when practical.

### 9.2 Expected coding-agent deliverables

- Proposed architecture/code change plan with affected specification IDs.
- Implementation and tests.
- Evidence mapping definition steps to code and tests.
- Execution/event/artifact examples from an isolated test run.
- Evaluation report (machine-readable + readable summary).
- Explicit unresolved issues and deviations, if any.

---

## 10. Worked example: ORBAT reporting agent

This example demonstrates the method; it is **not a complete ORBAT product specification**.

### 10.1 Agreed requirements and decisions

- Excel workbook is authoritative for personnel, organisational groupings, reporting assignments, standard dates, individual overrides and report completion status.
- Workbook upload is a **complete replacement**, never a row-level merge.
- Validate the entire new workbook before atomically activating the new dataset; retain prior workbook and imported versions for recovery.
- The application uses a queryable operational copy; do not independently edit authoritative ORBAT data in that copy.
- Standard reporting dates are defined centrally; individual date overrides are exceptional and take precedence when present.
- The agent supports reports due in a time period, with **all/completed/outstanding** filtering and responsible reporting officers.
- Interpret common requests deterministically; use an LLM only for unrecognised/ambiguous language; validate its structured output. Domain deadline calculations remain deterministic.
- **Slack** is the interactive channel.
- A **weekly one-way Signal group update** (reports due over the next three months and their owners) is **deferred**. It should consume the same reporting result contract, not duplicate business rules. Signal integration feasibility and approved delivery method remain open.
- The Excel workbook layout and column-to-JSON mapping are **deliberately unresolved** pending consultation with the officer who currently maintains the spreadsheet. Do not invent or impose a replacement workbook format.

### 10.2 Illustrative definition flow

```mermaid
flowchart TD
  A[Receive Slack request] --> B[Deterministic intent recognition]
  B --> C{Recognised?}
  C -->|Yes| D[Validate structured query]
  C -->|No| L[LLM interpretation]
  L --> D
  D -->|Valid| Q[Query active workbook version]
  D -->|Invalid| H[Clarify or reject]
  Q --> R[Apply reporting rules and status filters]
  R --> F[Format and return result]
```

### 10.3 Illustrative data contract boundaries

- `DATA-USER-REQUEST`: inbound channel message and requester context.
- `DATA-REPORT-QUERY`: validated intent, time window, report type, status filter.
- `DATA-WORKBOOK-VERSION`: original file identity, checksum, import time, validation status, activation status.
- `DATA-ORBAT-SNAPSHOT`: validated logical personnel and reporting data derived from one workbook version.
- `DATA-REPORT-RESULT`: report obligations, due dates, completion status, owners and source snapshot reference.
- `DATA-CHANNEL-RESPONSE`: channel-neutral content for formatting into Slack now, Signal later.

The precise JSON schemas, stable personnel identifiers, reporting period semantics, workbook mappings and privacy controls require further domain design.

### 10.4 Initial evaluation cases

1. A recognised query uses no LLM and returns expected report IDs.
2. A paraphrased query uses the fallback and yields valid parameters, or requests clarification safely.
3. Standard dates and rare individual overrides resolve correctly.
4. Completed and outstanding filters return independently verified results.
5. An invalid workbook cannot replace the active version.
6. Every returned report identifies its source workbook version and responsible officers.
7. Evaluation runs cannot send Slack/Signal messages or mutate production data.
8. Historical comparisons flag abnormal latency/error behaviour without equating abnormality with incorrectness.

---

## 11. Adoption plan for the first real repository

**Phase 0 — Establish the specification**
- Commit this framework and a small agent-specific spec.
- Mark decisions fixed/preferred/open/deferred.
- Create stable IDs for a single end-to-end workflow and its data contracts.

**Phase 1 — Implement one observable vertical slice**
- Implement one workflow, controlled fixtures, validation and structured execution events.
- Capture only the artifacts needed to demonstrate traceability and correctness.

**Phase 2 — Implement independent evaluation**
- Build an agent-specific evaluation runner that provisions an isolated runtime.
- Run deterministic checks and produce a JSON report with evidence references.
- Demonstrate manual report handoff to Claude Code/Codex and re-evaluation after a fix.

**Phase 3 — Add historical diagnostics**
- Retain selected run evidence; inspect errors, retries, paths and artifact completeness.
- Compute basic operational baselines and version comparisons with adequate cohort metadata.

**Phase 4 — Extend quality and statistical analysis**
- Add validated quality baselines, repeated LLM evaluation, uncertainty and trend detection where warranted.
- Consider coverage-driven test proposals and historical replay, with human validation.

No phase requires a central orchestration service or shared graph database.

---

## 12. Open questions and future design iterations

The following are **not yet agreed standards**:

1. **Evaluation schema and policy:** Exact test-case schema, check plugin mechanism, severity definitions, release gates and evaluator self-tests.
2. **Statistical methods:** Cohort selection, minimum sample sizes, confidence/uncertainty treatment, drift thresholds, change-point detection and baseline promotion rules.
3. **Artifact governance:** Default retention periods, redaction, encryption, access controls, deletion and reproducible replay policy.
4. **Runtime evidence contract:** Exact event taxonomy, causal ordering, correlation IDs, clock conventions and handling of parallel/long-running work.
5. **Semantic evaluation:** Independent judges, rubric calibration, human review and handling disagreement or evaluator drift.
6. **Evaluator deployment:** Per-agent CLI/container conventions, lifecycle and whether to adopt shared libraries after several implementations.
7. **Operational monitoring:** When to schedule inspections or trigger evaluations automatically; how to report findings without changing production.
8. **ORBAT workbook mapping:** Existing officer-maintained format, stable person identity, exact report status semantics and date-window rules.
9. **Signal delivery:** Feasible, compliant one-way automation method and recipient/data governance.

**Rule for coding agents:** Do not treat open questions as permission to introduce substantial unapproved infrastructure or silently make domain decisions. Propose the smallest viable option, document assumptions and request review when the choice is material.

---

## 13. Definition of done for a framework-based increment

An increment is ready for review when:

- [ ] The intended behaviour and relevant constraints are documented with stable IDs.
- [ ] Required logical data contracts and artifact policies are documented.
- [ ] Architecture decisions, including authority and unresolved items, are explicit.
- [ ] The implementation can be mapped to the specification without rewriting the specification to fit the code.
- [ ] Runtime evidence links meaningful steps to input/output artifacts as defined.
- [ ] An isolated evaluator can execute the agreed checks and generate a reproducible report.
- [ ] Results distinguish correctness, statistical anomaly and uncertainty.
- [ ] Production state and live integrations are protected from evaluation side effects.
- [ ] Failures and deviations are reported with evidence and actionable next steps.
- [ ] Any approved design changes are committed alongside implementation changes.

**Framework summary:** *Define → Model data → Agree architecture → Implement → Observe execution → Evaluate independently → Review and improve.*
