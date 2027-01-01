# Generic agent

**In development · 1 January 2027**

The agent advances one assignment through repeated model calls. Every role uses the same responsibilities.

| Component | Responsibility |
|---|---|
| Agent manager | Commission and monitor immediate children within delegated authority |
| Connection registry | Resolve the process's authorised provider connections |
| Lifecycle manager | Own state transitions, cancellation, budgets and recovery |
| Skill | Supply expertise and reusable guidance for the objective |
| Context manager | Assemble each model request |
| Execution loop | Interpret model responses and dispatch actions |
| Tool registry | Resolve permitted capabilities and their input contracts |
| Working memory | Retain observations, references and revisable notes |
| Event publisher | Publish durable transitions and causal references |

## First implementation

Spring Boot hosts one logical agent per process. Spring AI supplies model clients, message representations and tool callbacks. The generic runtime owns context selection, notebook revisions, event publication and the decision to resume execution. Keep persisted definitions, messages and results independent of Java classes and framework session objects.

## Run contract

AgentDefinition describes a reusable role, selected skill versions and embedded execution settings. Assignment records a specific objective, inputs, deliverables and success criteria. The runtime stores both with resolved settings and effective grants as immutable evidence for the run. See [the three artefacts](skills-and-assignments.md).

AgentInstance holds the evolving state, revision, memory references, child IDs, usage and outstanding operations. AgentResult records the terminal outcome, output, evidence, unresolved items and usage. A suspended run retains its instance until it resumes or terminates.

## Advancing a run

Illustrative Java pseudocode for a single turn. The scheduler invokes it when a run becomes ready.

```java
void advance(AgentInstance run) {
    lifecycle.checkReadyAndReserveBudget(run);
    Context context = contextManager.build(run);
    ModelResponse response = model.call(context);
    events.recordExchange(run, context, response);

    switch (response) {
        case ToolRequest request -> tools.scheduleChecked(run, request);
        case Completion result -> lifecycle.validateOutcome(run, result);
        case InformationRequest question -> lifecycle.awaitInput(run, question);
        case Failure failure -> lifecycle.fail(run, failure);
    }
}
```

For a tool request, validate arguments and effective access before dispatch. Persist the request ID before performing an external action. On return, associate the observation with that ID and schedule the next turn. Preserve call and result pairs when the provider requires them. Multiple calls need distinct IDs. Dependent writes must respect their ordering.

For completion, check the output contract and verifiable criteria. Return specific omissions to the next turn while budget remains. Semantic correctness can require independent evaluation. A service failure follows the [lifecycle](lifecycle.md) recovery rules.

## Acceptance

Run a data investigation and a build with the same loop. Verify that a read-only run cannot invoke a build tool, that a missing evidence reference prevents acceptance when required, and that an exhausted budget prevents another model request.
