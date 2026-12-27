# Creating an agent

**In development · 27 December 2026**

A parent calls the agent tool when it can assign a bounded question. The tool accepts a proposed definition. The platform assigns identity and parentage, validates the request and persists the effective definition before dispatch.

```json
{
  "skill": "data-investigation@1",
  "objective": "Explain repeated identifiers in the client index",
  "inputs": ["snapshot-42", "current-record-rule-v3"],
  "successCriteria": ["Classify every repeated identifier with evidence or mark it unresolved"],
  "tools": ["schema.describe", "query.read", "python.execute"],
  "environment": "data-analysis",
  "model": "reasoning",
  "outputContract": "investigation-result-v1"
}
```

The example uses a reusable skill. A parent can also supply task-specific instructions. New instructions carry no authority. Grant only capabilities within the initiating user's rights, the parent's delegable scope, environment policy and remaining budget. Reject missing required capabilities explicitly. Restrict input references and returned evidence to authorised readers.

```mermaid
sequenceDiagram
    participant P as Parent
    participant H as Harness
    participant C as Child
    P->>H: Create with assignment and request ID
    H->>H: Resolve permissions and applicable limits
    H-->>P: Run ID
    H->>C: Start with scoped context
    C-->>H: Findings and evidence references
    H-->>P: Result available
```

The parent can check status, wait, supply additional information or cancel. Repeating a creation request with the same parent and request ID returns the existing run. A changed payload under that ID is a conflict. When shared limits are configured, reserve child budgets atomically so parallel delegation cannot overspend the parent allocation.

## Requesting tool groups

A parent can propose named groups alongside individual tools. Resolve groups into explicit operations and record the effective set with the run. A group change must never silently expand a running child's access. See the [registry example](../components/connections.md).

## Acceptance

Check that two concurrent submissions produce one child, a child cannot expand its authority by changing instructions, and unresolved findings reach the parent. The [worked example](../examples/data-investigation.md) illustrates the result.
