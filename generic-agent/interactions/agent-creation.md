# Creating an agent

**In development · 2 January 2027**

A parent calls the agent tool when it can assign a bounded question. The tool accepts a reusable definition reference or an inline definition together with an assignment. The platform assigns identity and parentage, validates access and persists the resolved run snapshot before dispatch. See [ADR-004](../decisions/ADR-004-skills-and-assignments.md) and the [launch contract](../components/skills-and-assignments.md#assignment-and-delegation).

```json
{
  "requestId": "investigate-42",
  "definition": {
    "definitionId": "data-investigation-agent",
    "version": "1.0.0",
    "skills": ["data-investigation@1.0.0"],
    "execution": {"mode": "assignment", "host": "data-analysis", "model": "reasoning"}
  },
  "assignment": {
    "assignmentId": "client-index-42",
    "revision": 1,
    "objective": "Explain repeated identifiers in the client index",
    "inputs": ["snapshot-42", "current-record-rule-v3"],
    "successCriteria": ["Classify every repeated identifier with evidence or mark it unresolved"],
    "deliverables": ["investigation-result-v1"]
  },
  "tools": ["schema.describe", "query.read", "python.execute"]
}
```

The example uses a reusable skill. A parent can also supply task-specific instructions. New instructions carry no authority. Grant only capabilities within the initiating user's rights, the parent's delegable scope, environment policy and remaining budget. Reject missing required capabilities explicitly. Restrict input references and returned evidence to authorised readers.

```mermaid
sequenceDiagram
    participant P as Parent
    participant H as Parent Agent Manager
    participant C as Child
    P->>H: Create with assignment and request ID
    H->>H: Resolve permissions and applicable limits
    H-->>P: Run ID
    H->>C: Start with scoped context
    C-->>H: Findings and evidence references
    H-->>P: Result available
```

The parent can check status, wait, supply additional information or cancel. Repeating a creation request with the same parent and request ID returns the existing run. A changed payload under that ID is a conflict. When shared limits are configured, reserve child budgets atomically so parallel delegation cannot overspend the parent allocation.

## Ownership and launch

The manager propagates the [trusted execution context](../components/execution-context.md) unchanged to every descendant. The child receives its own run identity and only the credential bindings permitted by its grant. Keep credentials and binding references out of the model-visible creation contract.

Every generic process contains an Agent Manager. The model chooses whether to delegate and proposes the assignment. The immediate parent's manager validates it, persists the child relationship and requests a launch from an authorised execution host. A root process starts through platform bootstrap. Each generation repeats the same pattern.

The host starts, reports on and stops processes. Its launch request should identify the approved runtime, logical child and launch attempt. Reconcile an uncertain launch by request ID before retrying. The child loads its own scoped definition and opens its own connections. The parent's durable child register links child ID, host, current attempt, status and result reference.

Candidate internal tools include agent.create, agent.list, agent.status, agent.message, agent.wait, agent.result and agent.cancel. Check ownership on every operation. The parent evaluates the returned evidence against the assignment. See [waiting and recovery](../components/lifecycle.md).

## Requesting tool groups

A parent can propose named groups alongside individual tools. Resolve groups into explicit operations and record the effective set with the run. A group change must never silently expand a running child's access. See the [registry example](../components/connections.md).

## Changes during a run

A child may activate a dormant tool within its existing grant. A new operation or wider resource scope requires a recorded grant change. Test parent-managed requests first. The [catalogue evaluation](../components/tool-catalogue.md#evaluation-before-choosing-a-default) compares alternatives before we commit to a default.

## Acceptance

Check that two concurrent submissions produce one child, a child cannot expand its authority by changing instructions, and unresolved findings reach the parent. The [worked example](../examples/data-investigation.md) illustrates the result.
