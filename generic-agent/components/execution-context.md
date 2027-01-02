# Execution context and access

**Agreed MVP design · 2 January 2027** · [ADR-006](../decisions/ADR-006-execution-context-and-access.md)

## Trusted execution context

The launcher derives the business user from the authenticated application session. For a later invocation it restores the trusted assignment owner and checks that the assignment may still run. Never accept the user ID from the model, a workbook, a chat message or a child creation payload.

```json
{
  "executionContext": {
    "userId": "USER123",
    "rootAssignmentId": "ASG001",
    "correlationId": "COR001"
  },
  "agentInstanceId": "AGT003",
  "parentAgentInstanceId": "AGT001",
  "assignmentId": "ASG003"
}
```

The inner object stays unchanged across the entire hierarchy. The outer fields describe this particular child. The runtime stores a private set of credential bindings alongside the immutable fields. It can add or refresh those bindings without changing the initiating identity. This metadata belongs to the executor. It is separate from the [model context](context-manager.md).

```mermaid
flowchart TD
    Login[Authenticated application] --> Root[Root execution context]
    Root --> Parent[User agent]
    Parent --> Child[Discovery agent]
    Child --> Worker[Investigation agent]
    Parent --> Check[Tool executor]
    Child --> Check
    Worker --> Check
    Check -->|Authorised call| Resolve[Resolve service credential]
    Resolve --> Bind[Bind trusted user ID]
    Bind --> Provider[Provider checks row entitlements]
    Provider --> Result[Scoped result]
```

## Credential and connection lifecycle

| Stage | Runtime behaviour |
|---|---|
| Launch | Restore the trusted identity and approved connection configuration. No eager credential retrieval for registered tools. |
| Delegate | Propagate the root fields and a scoped view of credential bindings. Never copy secret values to child messages. |
| First protected operation | Check the grant and resolve the service credential through the configured provider. Register the protected binding lazily. |
| Reuse | Recheck current permission on each invocation. Reuse a valid binding or connection only within compatible identity and session boundaries. |
| Expiry or recovery | Revalidate the run and current grants. Refresh or resolve credentials again as needed. Deny if resolution fails. |
| Termination | Release scoped connections and discard temporary credentials. Preserve only the non-secret evidence needed for audit. |

An authenticated discovery handshake counts as a protected operation. Prefer local catalogue metadata where possible. A child can be the first caller of a delegated connection even if its parent has never opened it. A child running on another host uses that host's approved resolver. Possession of a binding reference alone never grants access.

## Example data connection

The following illustrates a platform binding for a controlled query operation. The adapter sends the business user ID as a protected field in the provider request.

```json
{
  "toolId": "client.query",
  "connection": "snowflake",
  "authentication": "service-identity",
  "contextBindings": {
    "businessUserId": "executionContext.userId"
  }
}
```

The model supplies only business filters. Reject attempts to set reserved fields before dispatch. Resolve the credential, inject only the trusted fields required by the operation and execute through the approved interface. Never expose a general query path that can omit the entitlement check.

For Snowflake, the session identity remains the service account. The deployment must supply a query interface that consumes the trusted business user ID and applies row entitlements. A field in the request alone does not provide impersonation. Verify the integration with two users who have different entitlements before enabling it.

For pooled connections, isolate request state across users and clear any session-bound values before reuse. On a scheduled run, resolve current entitlements again. Never reuse the original result as evidence of continuing access.

## Persistence and retrieval

| Resource | MVP boundary |
|---|---|
| Business records | Source provider applies current entitlements. |
| Conversation and generated output | Storage enforces initiating user ownership on create, list, search, read and update. |
| Working notebook | Limit to the assignment and authorised recovery attempts. Return selected findings through the result contract. |
| Execution evidence | Restrict to authorised operational readers. Record run, user and service identity, operation, decision and correlation ID without secrets or credential handles. |

Bind ownership on the trusted write path. An object ID never proves permission. Apply the same controls when loading history, resolving references or serving cached results. Use storage-native policies or an existing controlled storage interface. If neither can enforce isolation, leave that operation unavailable.

For example, keep a user's saved report definition and source references. When reopened, run the query with current entitlements. If the user has lost access, do not show a stale copy in the report, notebook, conversation preview or cache. Keep sensitive values out of durable transcripts when source access cannot be rechecked.

## Acceptance scenarios

| Scenario | Expected evidence |
|---|---|
| Root delegates twice | Three distinct instances share the immutable root fields. Each has its own grant. |
| No protected tools used | No provider credential lookup or connection for those tools. |
| First call in a grandchild | The resolver supplies the permitted binding. Neither model requests nor traces contain credentials or handles. |
| Child requests a non-delegated tool | Deny before resolving credentials, even if the parent has a valid connection. |
| Model supplies a different user ID | Reject the call without contacting the data provider. |
| Two users alternate identical queries on one pool | Each sees only their permitted rows. No prior user scope survives. |
| Access changes during suspension | On resume the provider applies current entitlements. Stale results cannot restore access. |
| Another user supplies a valid output ID | Storage rejects retrieval, including through search and previews. |
| Credential refresh fails | Report the unavailable operation without falling back to an unrestricted identity. |
