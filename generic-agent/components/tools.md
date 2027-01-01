# Tools and external capabilities

**Exploratory · 1 January 2027**

The generic agent needs to discover what a tool does, how to call it and how to interpret its result. The team maintaining a business catalogue can own its storage, search and release process independently. REST and MCP are first-class integrations alongside local tools. The [tool catalogue](tool-catalogue.md) describes how engineers register existing APIs and MCP operations, and how agents select a small working set.

```mermaid
flowchart TB
    Registry[Tool registry] -->|Authorised descriptions| Context[Context manager]
    Context --> Model[Model call]
    Model -->|Explicit request| Executor[Tool executor]
    Context -->|Resolve active reference| Executor
    Executor --> Local[Notebook and child runs]
    Executor --> MCP[MCP client]
    Executor --> API[API adapter]
    MCP --> Graph[Business catalogue provider]
    MCP --> Snow[Snowflake managed MCP]
    Snow --> Cortex[Cortex Agent]
```

## Engineering a new workflow

[ADR-005](../decisions/ADR-005-tools-and-business-context.md) establishes engineering ownership of tools and access. Engineers refine tools and skills as business workflows evolve. Start with the required outcome and identify which part of the current implementation prevents it.

| Finding | Engineering response |
|---|---|
| Existing tools and knowledge suffice | Reuse them and add the question to the evaluation suite. |
| The agent chooses the wrong method | Improve skill guidance and test tool selection. |
| The meaning of a business term is missing | Ask the domain owner for evidence and make the approved reference discoverable. |
| An operation exists but access is missing | Review the requested scope separately. Keep the denial in effect unless authorised. |
| A reusable operation is missing | Define a narrow contract, implement it and test successful and denied calls. |
| A workflow needs a guaranteed transactional outcome | Provide a process-specific operation that enforces the invariant. |

For example, a generic query tool could filter clients by an approved review rule. A domain tool could restrict the query to the caller's portfolio. A dedicated open-review operation could check eligibility and prevent duplicate cases in one transaction. Reuse the implementation where possible and grant only the operations and data required for the assignment.

Record capability gaps with the objective, available operations, applicable scope and evidence of failure. Never treat a denied operation as permission to seek the same data through a broader route. Retest representative assignments after changing tools, skills or grants.

## Connecting providers

The [connection registry](connections.md) holds provider configuration. The tool registry maps each logical operation to its provider. Both local and remote operations follow the same run-level authorisation and evidence path.

## From assignment to invocation

A parent requests logical capabilities. The following names and configuration are illustrative platform conventions.

```json
{
  "capabilities": [
    {"provider": "context-graph", "tools": ["search", "read", "related"]},
    {"provider": "snowflake-cortex", "tools": ["client-data-agent"]}
  ]
}
```

1. Resolve approved provider references without eagerly opening every connection. Intersect requested tools with the user's rights, the parent's delegation scope and provider permissions.
2. Resolve selected REST operations from their mappings or discover selected MCP providers under the effective identity. Map provider names to unique local names. Expose only permitted tools and report missing required operations.
3. Supply a short description, when to use the tool, the input contract and the expected result. Offer detailed examples and limitations through an optional versioned guide.
4. Validate arguments and recheck access at invocation. Send the call through the appropriate adapter. Capture the result, source identifiers and available provider telemetry. Return evidence to the next model call.

The registry handles connectivity. A catalogue entry or a tool description grants no access. Newly discovered operations remain subject to the same policy.

## Example — finding a business rule

Imagine a single Snowflake table holding a business catalogue. Its physical schema and relationship model remain open. A provider might expose the following operations.

| Operation | Guidance visible to the model |
|---|---|
| search | Find definitions, rules or datasets by business term. Results are candidate IDs and summaries. |
| read | Retrieve the authoritative text, approval status and revision for an ID. Check applicability before relying on it. |
| related | Follow a known definition to associated concepts or datasets where available. |
| browse | Discover available domains when the terminology is unfamiliar. |

In the [six-call investigation](../../blogs/what-the-agent-sees.md) the parent supplied the rule ID. Here the child begins with the phrase “duplicate clients”. It searches, reads CG-002 v3, checks approval and records that selection in its [notebook](memory.md). Spring resolves it on subsequent calls using the same authorised read path. The catalogue owner can change the search implementation while preserving the read contract. Publishing a new business rule requires a separate capability.

## Internal and external agents

An internal child runs under our lifecycle, notebook and event contracts. An external specialist such as a Cortex Agent can appear as one callable tool. Pass the scoped question and capture its answer, evidence and provider correlation ID when available. Its provider controls the internal loop. Evaluate the observable output at the integration boundary.

Snowflake can expose Cortex Agents, Analyst, Search, SQL and custom tools. Configure the relevant server, agent and underlying resource access for the effective role. See [Snowflake managed MCP](https://docs.snowflake.com/en/user-guide/snowflake-cortex/cortex-agents-mcp) and [MCP tool discovery and invocation](https://modelcontextprotocol.io/specification/2025-11-25/server/tools).

## Ownership and compatibility

The provider team owns implementation, input and output contracts, guidance, examples, release tests and deployment. Track protocol revision, deployed software, contract, guidance and underlying knowledge versions separately. A protocol version alone cannot select an old deployment. Where a provider cannot serve a requested revision, return that limitation. See [execution evidence](../graphs/graph-integration.md).

Test that an inaccessible operation stays hidden and fails on direct invocation, a revoked reference cannot be reloaded, and a changed description is observable even with identical code. Evaluate discovery separately from retrieval by giving an agent a question without a reference ID.

## Open design question

The business catalogue answers “What does a duplicate mean?” A capability catalogue could answer “Which authorised service can investigate it?” Compare separate catalogues with two views of a shared graph. Ownership, freshness, access filtering and discovery quality should inform that choice.
