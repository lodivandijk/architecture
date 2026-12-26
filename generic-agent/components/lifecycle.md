# Lifecycle

**In development · 26 December 2026**

A run can outlive the process advancing it. Persist the definition reference, state revision, pending operation, memory pointers, deadline and remaining budget before releasing a worker.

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

Waiting carries a reason (tool, child or user), correlation ID and resume condition. For a 20-minute build, store the CI job ID and release the worker. On callback, verify the job ID and atomically advance the expected revision. A duplicate callback must produce one observation and at most one continuation. Late results can be retained as evidence without reopening a terminal run.

## Recovery and limits

Use a durable operation ID for retries. If a worker crashes after submitting a write, reconcile the external outcome before retrying. Suspend for resolution if the effect cannot be established. Publish state changes through a durable event record committed with the transition. Consumers deduplicate by event ID.

Apply time, iteration, model usage and descendant limits across the task. Cancel outstanding work where supported and record effects that already occurred. A completed investigation can report unresolved records when its contract allows that outcome.

## Acceptance

Exercise restart while waiting, duplicate delivery, expiry while suspended and cancellation followed by a late callback. Check the terminal state, external effect count and [execution evidence](../graphs/graph-integration.md).
