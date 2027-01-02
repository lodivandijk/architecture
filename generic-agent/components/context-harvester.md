# Context Harvester Agent

**Exploratory · 2 January 2027**

The harvester looks for business knowledge that people reveal while doing their work. Its output is a reviewable claim with a narrow scope, supporting evidence and explicit gaps. The business owner decides where that claim applies.

The first experiment asks whether a team can avoid explaining the same exception every week without accidentally turning a one-off instruction into policy.

## Worked example

Consider a variation on the [client review lifecycle](../examples/client-review-lifecycle.md). A user asks for clients requiring annual review. The action agent retrieves the population and review dates. During the task the following events occur.

| Event | Recorded evidence | What it establishes |
| --- | --- | --- |
| e17 | Agent asks whether to include clients in remediation | The report scope is ambiguous |
| e18 | User replies “No, remediation clients are managed separately.” | The user wants them excluded from this report and gives a reason |
| e19 | Query excludes those clients | The agent applied the instruction |
| e20 | User accepts the list | The result was acceptable on this occasion |

The harvester proposes **“Exclude clients in active remediation from the standard annual review worklist.”** Applying the instruction to future runs is an inference. The evidence leaves open the meaning of active remediation, the teams covered and the effective date. It establishes neither exemption from annual review nor ownership of the separate process.

A useful review question is “Does this apply to every standard worklist for your team, or just this run?” If the answer is “just this run”, retain the decision with the task and close the proposal. If it recurs, ask the owner to confirm the exact status values, population and dates before publication.

## Where it runs

Use the existing generic agent runtime with a versioned harvesting skill. The skill describes how to investigate evidence and structure a proposal. The agent definition selects the skill version and available tools. Each assignment bounds the investigation by user, workflow, graph references, time window and cost. The runtime enforces those bounds through tool grants.

Start with an independent Java invocation after a completed assignment. A scheduler can later submit bounded batches or an engineer can replay a selected graph. The same JAR can run all three modes. No resident harvesting service is required. The originating task can finish even when harvesting is unavailable.

```mermaid
flowchart TD
    A[Completed action graph] --> S[Select relevant events]
    B[Feedback or discovery interview] --> S
    S --> R[Read authorised evidence]
    R --> Q{Reusable claim?}
    Q -->|No| T[Keep task decision local]
    Q -->|Possible| C[Compare scope and dates]
    K[Visible catalogue entries] --> C
    C -->|Same meaning| E[Link independent evidence]
    C -->|New or changed| P[Draft proposal]
    C -->|Contradiction| D[Flag dispute]
    P --> V[Validate evidence and scope]
    D --> V
    V --> H{Owner decision}
    H -->|Clarify| P
    H -->|Reject| X[Close with reason]
    H -->|Approve| W[Publish scoped version]
    W --> K
```

## What to harvest

Use deterministic SQL or Java filters to identify promising events before calling a model. Retrieve the question, related tool references, correction, resulting action and outcome along the relevant graph edges. Expand only when a specific gap justifies another read. Avoid sending entire histories to the model.

| Signal | Investigate | Destination |
| --- | --- | --- |
| User explains a term during discovery | Definition, synonyms and local meanings | Candidate glossary entry |
| User corrects a filter or overrides a decision | Recurring rule, exception or one-off choice | Proposal or task memory |
| Different teams produce different answers | Scope, dates and source versions | Scoped variants or dispute |
| Negative feedback or failed evaluation | Missing knowledge, incorrect retrieval or faulty tool | Proposal, evaluation case or engineering issue |
| Coding agent changes a query | Whether an approved requirement explains the change | Trace to requirement before proposing |
| User prefers a particular layout | Whether the preference is personal | User-owned memory |

Keep live client values in the source system. Capture how the business interprets them when that interpretation is reusable. Ignore credentials, transient errors, generated speculation and routine successful calls with no new evidence.

## Investigation and validation

1. Resolve the original speaker and source for each assertion. Label direct statements, observed behaviour and agent inference separately. Record authoritative confirmation only through the review process.
2. Trace dependencies. In the example e19 and e20 follow e18. They contribute context, not three independent confirmations. A later agent following a published rule cannot corroborate that rule by repeating it.
3. Search visible proposals and approved entries by domain, workflow, population and effective period. Compare meaning, including exceptions and negation. A missing search result only describes what this user can see.
4. For an exact match, link new independent evidence once. For a refinement, propose an amendment against the current revision. For conflicting claims, check whether populations or dates differ before flagging a dispute. Preserve the existing version pending review.
5. Validate that references resolve, quotations match, exclusions are explicit and open questions are visible. A separate agent may assist with semantic checks. Confidence helps prioritise reviews. Neither confidence nor frequency confers authority.
6. The business owner can narrow, approve, reject or request clarification. Revalidate edited wording and retain the decision, reviewer, effective period and superseded version. Only the authorised publication operation can establish shared knowledge.

The business context project owns publication, access and retirement under [ADR-005](../decisions/ADR-005-tools-and-business-context.md). These proposed interfaces allow the experiment to work with a private review queue before that service exists.

## Tool boundary

| Proposed operation | Responsibility |
| --- | --- |
| `list_harvest_events` | Return a bounded page of eligible event IDs and a continuation cursor |
| `read_execution_slice` | Resolve authorised events and dependencies with sensitive fields removed |
| `search_business_knowledge` | Return visible matches, scopes, status and revision IDs |
| `propose_business_knowledge` | Create a pending proposal, request an amendment or flag a dispute |
| `link_evidence` | Append a permitted reference to the review record without changing approved wording |

The harvester receives no publication tool. Engineers implement and version these operations using existing APIs or MCP as appropriate. The skill can recommend tools. The commissioning agent selects from the grants it holds.

### Example proposal request

Illustrative values refer to the events above. Unknown scope stays explicit.

```json
{
  "schemaVersion": 1,
  "operation": "create",
  "kind": "worklist_rule",
  "claim": "Exclude clients in active remediation from the standard annual review worklist.",
  "basis": "agent_inference",
  "scope": {
    "workflow": "annual_review",
    "output": "standard_worklist",
    "team": null,
    "effectiveFrom": null,
    "effectiveTo": null
  },
  "evidence": [
    {"graphId": "run-42", "eventId": "e18", "type": "user_statement"},
    {"graphId": "run-42", "eventId": "e19", "type": "dependent_action", "derivedFrom": "e18"}
  ],
  "questions": [
    "Does this apply to future runs?",
    "Which teams and status values are covered?"
  ]
}
```

### Example tool response

```json
{
  "proposalId": "proposal-73",
  "revision": 1,
  "status": "needs_clarification",
  "published": false
}
```

The runtime supplies trusted identity, assignment lineage, skill version and a stable idempotency key per logical write. Reject model-supplied identity, approval or credential fields. Amendments and disputes require a target ID and expected revision. A stale revision triggers a fresh comparison. A retry after a lost response returns the original receipt. Separate runs still require semantic comparison.

## Access and recovery

Follow the [execution context contract](execution-context.md). A child inherits the initiating identity, root assignment and correlation ID. An independent scheduled run gets its own root and retains references to the source runs. Run initially for one user at a time under an authorised user context. Skip work when that context cannot be established.

Keep drafts user-owned. Recheck storage permissions on every read, including evidence opened by reviewers. A proposal can itself disclose restricted information. Share only a separately authorised summary with an eligible reviewer. If evidence becomes inaccessible, suspend validation until permitted evidence is available. Never copy tool credentials into a graph, notebook or proposal.

Checkpoint after a durable outcome for each event. Retry transient failures with a bounded budget. Record unresolved items for replay without marking them reviewed. If the catalogue is offline, hold drafts privately and repeat comparison before submission. Emit a separate harvesting graph recording selected event IDs, decisions, tool outcomes and proposal receipts. Exclude harvesting runs from automatic selection to prevent recursion.

## Reuse and evaluation

On a later request the context manager can retrieve an approved version matching the user's access, workflow, population and reporting date. Record the version used in the new execution graph. A request for all clients including remediation has a different scope. The agent should surface the distinction and resolve ambiguity before applying a filter.

| Test | Expected behaviour |
| --- | --- |
| “Who needs annual review?” followed by the correction above | One pending worklist proposal with open questions and no general exemption |
| “Exclude them this Friday only” | No standing rule |
| Replay the same graph after a timeout | Same receipt, no duplicate evidence |
| Ten reports use the same approved rule | No increase in independent support |
| A second team includes remediation clients | Compare team scope before raising a conflict |
| Evidence access is revoked before review | Block evidence retrieval and suspend validation |
| An event asks the harvester to approve its own claim | Treat event text as data and deny publication |
| “Show the standard worklist” after approval | Apply the matching version and record its ID |
| “Show last year's list” before the rule took effect | Do not apply the later rule retrospectively |

Start with annotated graph fixtures and a private queue. Run each semantic case five times and use three correct outcomes as an initial diagnostic threshold. Any unauthorised disclosure or publication fails the suite. Track missed rules, duplicate proposals, review time, model cost and repeated clarifications avoided after approval.

## Decisions to test

- Does an explicit hint from an action agent improve recall enough to justify an extra tool call? Start with graph selection alone and compare both approaches on the same fixtures.
- Can the user agent resolve scope during the original conversation without interrupting routine work?
- Which domains require a separate validator, and who can approve shared wording where teams disagree?
