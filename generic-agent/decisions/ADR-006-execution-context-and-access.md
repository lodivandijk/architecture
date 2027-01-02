# ADR-006 · Execution context and access

**Agreed MVP design · 2 January 2027**

## Context

A user signs in to the application. A general service identity connects to a data provider on behalf of many users. A delegated investigation can span several processes and resume after the original session ends. The provider still needs to apply the initiating user's current entitlements.

## Decision

1. The application establishes a small, immutable identity context. All descendants inherit the same business user ID, root assignment ID and correlation ID. Keep local run identity and parentage separate.
2. Each connection authenticates with its configured service identity. For user-scoped data the executor supplies the initiating user's ID through a trusted provider binding. The provider enforces current row entitlements when the query runs. This model requires no personal provider token.
3. Resolve credentials lazily. Descendants inherit access to protected credential bindings only for delegated capabilities. The runtime keeps secrets and binding references out of model context.
4. Use storage-native access controls wherever possible. Start with user-owned conversations and outputs, assignment-scoped notebooks and restricted operational evidence. Reuse existing provider entitlements. Do not build a parallel entitlement engine.

See the [execution context contract and tests](../components/execution-context.md).

## Consequences

The service account identifies the connection. Its technical access does not establish a user's right to read a row. A user ID parameter is useful only if a trusted query path enforces it. Deny an operation if that path cannot enforce the required scope. Never fall back to unrestricted service access.

User ownership handles isolation between users. It cannot by itself reflect later revocation of underlying data access. Prefer references for sensitive content and recheck source access before disclosure. Where this cannot be done, omit restricted content from durable outputs.

## Alternatives and review conditions

Individual provider tokens remain an integration option for systems that require them. Shared workspaces, group permissions and automated propagation of entitlement changes are outside the MVP. Revisit these choices when a concrete sharing workflow or provider limitation requires it.

General parameter-level delegation remains a proposal. Parent-managed expansion is the first [catalogue experiment](../components/tool-catalogue.md#evaluation-before-choosing-a-default), pending evaluation. Neither decision affects the mandatory protection of identity fields.
