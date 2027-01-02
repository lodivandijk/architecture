# Connecting tools to a generic agent

**Proposed · 2 January 2027**

A parent commissioning a duplicate-client investigation can ask for business definitions and client lookups. The platform maps those capabilities to approved operations. The same assignment can work across environments with different endpoints.

## Catalogue and runtime

The [catalogue](tool-catalogue.md) indexes metadata. The connection registry resolves provider bindings and the tool registry tracks the operations available to this run. Registering a definition need not initialise a provider. Defer connections until needed for discovery, validation or invocation. Keep dormant grants separate from the active set and pass only relevant active definitions to the model.

## Two registries

| Component | Question it answers | Example |
|---|---|---|
| Connection registry | How does this environment reach the provider? | The catalogue uses Streamable HTTP and a service identity |
| Tool registry | Which operation implements this capability? | context.search maps to the catalogue's search operation |
| Agent manager | Which operations can this run use? | The child can read client records and search definitions |
| Tool executor | Can this request run now, and under whose identity? | Recheck the child scope and bind the initiating user where required |

```mermaid
flowchart TB
    Config[Approved configuration] --> Connections[Connection registry]
    Connections -->|Discovered and mapped operations| Registry[Tool registry]
    Registry --> Scope[Run-specific tool set]
    Parent[Assignment and delegation scope] --> Scope
    Scope -->|Selected active definitions| Context[Context manager]
    Context --> Model[Model]
    Model -->|Tool request| Executor[Tool executor]
    Scope -->|Allowed operations| Executor
    Executor --> Connections
    Connections --> Local[Spring bean]
    Connections --> Stdio[Local MCP process]
    Connections --> Remote[Remote MCP server]
    Connections --> HTTP[REST service]
```

## Register connections

The following YAML illustrates a platform-owned configuration format. Spring would need to bind it to the relevant clients. Endpoint values are examples. Authentication profiles refer to separately managed identity configuration.

```yaml
connections:
  notebook:
    type: LOCAL
    bean: notebookTool
  analysis:
    type: MCP
    transport: STDIO
    command: python
    arguments: ["/opt/tools/analysis_server.py"]
  catalogue:
    type: MCP
    transport: STREAMABLE_HTTP
    endpoint: https://context.internal/mcp
    authentication: corporate-service
  snowflake:
    type: MCP
    transport: STREAMABLE_HTTP
    endpoint: ${SNOWFLAKE_MCP_ENDPOINT}
    authentication: snowflake-service
  clients:
    type: REST
    endpoint: https://client.internal/api
    authentication: corporate-service
```

At startup validate the configuration, resolve local beans and prepare client factories. A local MCP client can launch an approved process over standard input and output. HTTP clients can reach local or remote services. Resolve credentials lazily at the first protected operation, including authenticated discovery when necessary. See [execution context](execution-context.md). Reuse transports only where credentials, sessions and provider state stay isolated.

## Map operations and groups

For MCP, discover operations using tools/list under the effective identity. Bind approved provider operations to stable platform names. For REST, supply the method, route, parameter mapping and guidance. An OpenAPI document could supply initial mappings for review.

```yaml
tools:
  context.search:
    connection: catalogue
    operation: search
  context.read:
    connection: catalogue
    operation: read
  client.get:
    connection: clients
    description: Retrieve one client by its identifier.
    method: GET
    path: "/clients/{clientId}"
    contextBindings:
      businessUserId: executionContext.userId
    parameters:
      clientId:
        type: string
        location: path
        required: true
toolGroups:
  business-knowledge: [context.search, context.read]
  client-investigation: [client.get]
```

Keep the provider identifier, original operation, guidance, input and output contracts, side-effect classification and available versions on each registered tool. Reject ambiguous identifiers. A Spring implementation could wrap local methods and MCP callbacks using ToolCallback, with a configured REST adapter for HTTP routes.

## Follow one assignment

```json
{
  "definition": "data-investigation-agent@1.0.0",
  "assignment": {
    "objective": "Check whether client C002 violates the current-record rule."
  },
  "toolGroups": ["business-knowledge", "client-investigation"]
}
```

1. Expand both groups and deduplicate the three operations. Intersect them with user entitlements, the parent's delegable scope, platform policy and provider access. Report missing required operations before starting.
2. Record the effective tool set and contract revisions. Pass descriptions and input schemas to the model. Keep credentials and connection configuration inside the runtime.
3. The model searches for the current-record rule, reads the approved revision and requests client.get with clientId C002.
4. Resolve client.get from this run's authorised set. Recheck permissions and validate arguments. Encode C002 as a path segment, call GET /clients/C002 using the service identity and a trusted business user ID binding and check the response contract.
5. Record the operation, provider, correlation ID, available versions and controlled result reference. Return the observation to the next model call. If the endpoint supplies only a current summary, request supporting history through an authorised capability or report insufficient evidence.

Two agents using the clients connection may act for different users. Scope discovery caches to the relevant identity and permissions. A child can receive narrower access than its parent. Enforce that additional restriction at the executor even when both use the same upstream identity.

## Configuration and evidence

Keep reviewed provider definitions, authentication profile references, group membership and REST mappings in Git. Maintain discovered operations, health and effective permissions at runtime. Snowflake could hold historical catalogue snapshots and [execution evidence](../graphs/graph-integration.md). Reconcile refreshed contracts before invoking changed operations.

## Deployment choice and evaluation

[ADR-002](../decisions/ADR-002-agent-processes.md) selects independent processes. Each process builds its own registries from the approved catalogue and effective assignment. Re-establish identity and permissions on recovery. Measure cold startup, idle memory, connection counts and recovery time across hosts.

Test two users with different access, a narrower child, revocation after discovery, an unavailable provider and a changed input schema. Verify both the definitions shown to the model and the actual execution decision.

Further reading · [Tool ownership](tools.md) · [Spring AI MCP transports](https://docs.spring.io/spring-ai/reference/mcp/client/transports.html) · [Spring AI tool callbacks](https://docs.spring.io/spring-ai/reference/tools/reference.html)
