# Tool catalogue and progressive activation

**Proposed · 1 January 2027**

The commissioning agent needs to find capabilities across the organisation. A child may need only a handful of them. Keep catalogue size independent of the number of connections opened at launch and the number of tool definitions sent to a model.

[ADR-005](../decisions/ADR-005-tools-and-business-context.md) establishes engineering ownership. Parent-managed expansion is the first policy to test. The final choice remains open.

## Publishing a tool

Engineering teams maintain versioned definitions in Git alongside their services or in a shared repository. Each team owns the contract, guidance, compatibility tests, support contact and retirement plan. Group entries by domain and task. A tool can belong to multiple groups without duplicating its definition. Groups help discovery and selection. Group membership alone grants no access.

1. Register a stable ID, version, owner, lifecycle state, purpose, groups, schema references, provider binding and side effects. Store credentials separately.
2. Validate unique IDs, schema compatibility, provider mappings, response filtering and permission tests in CI. Reject conflicting definitions for the same ID and version.
3. Publish a versioned metadata snapshot. Preserve earlier revisions for audit. Signal deprecation with a successor where possible. A historical reference never permits use of a retired operation.
4. For the MVP, load a reviewed JSON snapshot from the release into an in-memory index. No live Git lookup or database dependency is required per run. If scale, refresh frequency or search latency warrants it, publish the same Git definitions into a searchable database such as Snowflake. Keep the discovery interface stable and the index rebuildable.

REST and MCP are first-class integrations. For an existing API, select approved OpenAPI operation IDs and derive schemas where possible. For MCP, reconcile advertised operations with approved mappings under the effective identity. A newly advertised operation remains unavailable pending approval. Local implementations can use the same contract. Engineers choose whether to expose individual operations, a deterministic composite or both for each workflow.

Illustrative metadata for an existing API operation:

```json
{
  "toolId": "client.search",
  "version": "1.2.0",
  "owner": "client-platform",
  "state": "active",
  "groups": ["client-investigation"],
  "description": "Find clients within the caller's portfolio.",
  "effect": "read",
  "provider": {
    "type": "REST",
    "connection": "client-service",
    "operationId": "searchClients"
  },
  "inputSchema": "client-search.schema.json",
  "outputSchema": "client-results.schema.json"
}
```

## Discovery and commissioning

Expose a small set of authorised management operations. The names below are illustrative. Scope search results, counts, descriptions and caches to the caller's security context. Distinguish permission to invoke from permission to delegate.

| Operation | Result |
|---|---|
| list_tool_groups | Visible group names and short descriptions |
| search_tools | Ranked, paginated summaries filtered by purpose, domain or effect |
| describe_tool | Authorised contract, version, limitations and guidance for one candidate |
| agent.create | A run ID after the parent selects capabilities and the agent manager validates the request |

```mermaid
flowchart TD
    Git[Engineering repositories] --> CI[Validate and publish]
    CI --> Index[Catalogue index]
    Index --> Search[Scoped discovery]
    Search --> Parent[Commissioning agent]
    Parent --> Check[Validate delegation]
    Check --> Grant[Run grant]
    Grant --> Dormant[Dormant tools]
    Grant --> Active[Active tools]
    Dormant -->|Activate within grant| Active
    Active --> Context[Per-call selection]
    Context --> Model[Model]
    Model --> Executor[Checked invocation]
    Grant --> Executor
```

For example, the parent finds client search and historical transaction lookup. It delegates both for a single portfolio, with only search initially active. Record the exact tools, versions and resource scopes in the run snapshot. If the parent instead delegates search alone, historical lookup requires expansion.

| Stage | Illustrative count | Meaning |
|---|---:|---|
| Registered | 5,000 | Entries in the organisation's catalogue |
| Visible | 800 | Entries discoverable by this identity |
| Delegable | 200 | Candidates the parent can pass on for this assignment |
| Delegated | 8 | Explicit operations within the child grant |
| Active | 5 | Operations the child has activated |
| Presented | 4 | Definitions supplied in a particular inference |
| Invoked | 2 | Distinct operations called during the run |

Keep dormant metadata searchable within the grant. The context manager selects relevant active definitions per call. The executor checks active status, current permissions, input and resource scope on every invocation. A model seeing a description never authorises a call.

## Activation and expansion

**Activation** changes readiness within an existing grant. A child can activate a dormant operation without asking the parent again. Revalidate scope and version. Resolve connections lazily where possible. Some providers need a handshake for discovery or contract validation. Restrict that work to selected providers and record failures separately from access denials.

**Expansion** changes the grant. Under the first policy to test, the child sends a capability request to its immediate parent with the purpose, minimum scope, affected deliverable and request ID. The parent selects a delegable operation or declines. The manager rechecks current user, parent, host and provider permissions. Persist an approved amendment against the expected grant revision before activation. A request for wider data scope on an existing operation also counts as expansion.

```mermaid
flowchart TD
    Need[Capability needed] --> Within{Within current grant?}
    Within -->|Yes| Activate[Activate after checks]
    Within -->|No| Ask[Request from parent]
    Ask --> Decision{Parent agrees and policy permits?}
    Decision -->|Yes| Record[Record grant revision]
    Record --> Activate
    Decision -->|No| Gap[Report capability gap]
```

An unanswered request confers no access. Continue independent work or checkpoint the blocked step. A root agent without a parent reports the gap to its launcher. Deduplicate retries, reject conflicting requests and recheck grants on recovery. A revocation takes precedence over a prior approval. Catalogue refresh and group changes must never widen a running grant.

## Evaluation before choosing a default

Compare three policies on the same tasks, catalogue revision, model and permission boundaries. Keep ordinary activation available in every arm.

| Policy | Behaviour when a task needs more than its starting grant |
|---|---|
| Fixed | Report the gap and finish the work still possible. |
| Parent-managed, initial preference | Ask the parent for a scoped amendment and record its decision. |
| Dynamic, experimental | Allow a policy service to approve an amendment only inside an explicitly pre-authorised expansion scope. Record it like any other grant change. |

Test a sufficient starting grant, a dormant tool, an unexpected historical query, a denied scope increase, an unavailable parent, duplicate requests, revocation and a changed provider schema. Check the actual executor decision and provider traffic, not just the model's explanation.

Measure task success, discovery quality, number of connections opened, startup latency, tool-description tokens, parent interventions, time waiting and unused grants. Verify that increasing the number of unrelated entries does not open additional provider connections or insert their schemas into model context. Treat any unauthorised invocation or disclosure as a failure regardless of throughput. Record results before adopting a default or adding a database index.
