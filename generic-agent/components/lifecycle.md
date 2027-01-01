# Lifecycle

**In development · 1 January 2027**

A logical run can span several process attempts. Track the process separately through Starting, Running, Stopping and Terminated. The diagram describes the logical run. A parent waiting for a child normally has a running process and a waiting run.

Persist the [run snapshot](skills-and-assignments.md#resolving-a-run) reference, assignment revision, state revision, pending operation, memory pointers, child IDs, wait condition and any configured deadline or budget outside the process.

```mermaid
stateDiagram-v2
    [*] --> Created
    Created --> Initialising
    Initialising --> Running
    Initialising --> Failed
    Running --> Waiting
    Waiting --> Running
    Running --> Completed
    Running --> Failed
    Running --> Cancelled
    Waiting --> Cancelled
    Waiting --> Failed
    Running --> LimitReached
    Waiting --> LimitReached
```

Waiting carries a reason (tool, child or user), correlation ID and resume condition. For a 20-minute build, store the CI job ID and keep the process listening for events. On callback, verify the job ID and atomically advance the expected revision. A duplicate callback must produce one observation and at most one continuation. Late results can be retained as evidence without reopening a terminal run.

## Waiting for children

The parent may continue independent work or register a wait. For example, a Build Agent can wait for both implementation and test results.

```json
{
  "tool": "agent.wait",
  "arguments": {
    "children": ["AG-003", "AG-004"],
    "condition": "ALL_COMPLETED"
  }
}
```

Persist the wait and check results already recorded so a completion racing registration cannot be missed. Under ALL_COMPLETED the first success updates the register. The second makes the parent ready. ANY_CHILD_COMPLETED permits the first success to resume work. A failure, cancellation or request for clarification interrupts a wait that needs intervention. Heartbeats update health only. Call the model when a decision is required.

## Recovery and limits

On restart, acquire exclusive ownership of the logical run, reload the notebook and child register, then reconcile pending events and host status. One possible implementation uses a renewable lease and a generation number checked on every state change and launch request. Reject stale attempts. A process exit alone cannot establish the business outcome.

Use a durable operation ID for retries. If a worker crashes after submitting a write, reconcile the external outcome before retrying. Suspend for resolution if the effect cannot be established. Publish state changes through a durable event record committed with the transition. Consumers deduplicate by event ID.

When configured, apply time, iteration, model usage and descendant limits across the task. Cancel outstanding work where supported and record effects that already occurred. A completed investigation can report unresolved records when its contract allows that outcome.

## Ending and restarting an assignment

A waiting parent stays alive by default for the duration of its assignment. Before normal exit, reconcile outstanding children, persist the terminal result and completion event, and release local resources. A child can finish while its parent is offline. The restored parent reads durable outcomes before issuing further launches.

A failed root requires an external trigger, such as an operator rerunning the same logical ID or an infrastructure restart policy. Persisted state alone cannot restart a process. See [execution hosts](execution-hosts.md).

## Acceptance

Check that an idle parent makes zero model calls and that a child completing before wait registration is observed. Exercise restart while waiting, duplicate delivery, expiry while suspended and cancellation followed by a late callback. Check the terminal state, external effect count and [execution evidence](../graphs/graph-integration.md).
