# Execution hosts

**In development · 30 December 2026**

[ADR-003](../decisions/ADR-003-runtime-distribution.md) defines the distribution unit. Host configuration belongs in Git. The examples below illustrate a proposed schema with placeholder addresses and paths. Actual host availability and access require environment-specific configuration.

## Where work runs

| Role | Responsibility | Example |
|---|---|---|
| Agent host | Execute the generic JAR and reach authorised services | Raspberry Pi |
| Model provider | Perform inference | Gemma on a Mac mini or an external API |
| Tool provider | Perform a specialist operation | Java workspace on a development host |

A Build Agent on the Pi can request a checkout and Maven build in a remote workspace. Only the workspace needs Maven. The agent host must be able to reach the workspace provider. Track workspace ownership and cleanup independently of the JVM lifetime.

## Host inventory and access

Keep a file per approved host under configuration/hosts/ in the implementation repository. Version model and tool provider definitions separately. Resolve authentication profiles outside Git. Record permitted runtime releases and access paths in Git. Check reachability, runtime availability and capacity at launch where the adapter supports it.

```yaml
hosts:
  local:
    enabled: true
    execution:
      type: LOCAL_PROCESS
      executable: java
      jar: /opt/agents/generic-agent-1.0.0.jar
    configuration: /etc/generic-agent/
  raspberry-pi-01:
    enabled: true
    execution:
      type: SSH
      hostname: pi-01.example.internal
      port: 22
      authentication: pi-agent-identity
      launcher: /opt/agents/start-agent
    runtime: generic-agent-1.0.0
    configuration: /etc/generic-agent/
```

The parent's Agent Manager filters eligible hosts by delegated scope, compatible release and required connectivity. An explicit host request goes through the same checks. Record the chosen host and inventory revision with the launch attempt.

## Launch examples

**Local JVM.** A user or existing application can invoke the entry point directly. For a child the parent can use Java ProcessBuilder with separate arguments. The flags below illustrate the proposed bootstrap contract.

```sh
java -jar /opt/agents/generic-agent-1.0.0.jar --agent.id=AG-002 --config.location=/etc/generic-agent/
```

**Remote JVM.** The SSH adapter invokes an approved one-shot launcher using the configured identity. The launcher resolves the approved release and starts the JVM independently of the SSH session. Return a durable attempt handle for status and cancellation.

**Infrastructure API.** A container or batch job can package the same JAR and compatible JVM. Map the launch attempt to the infrastructure job ID. Existing infrastructure handles placement and process status.

## Following a child

```mermaid
sequenceDiagram
    participant P as Parent Agent Manager
    participant S as Persistent storage
    participant H as Host adapter
    participant C as Child JVM
    P->>S: Persist assignment and attempt ID
    P->>H: Start approved release
    H->>C: Launch with logical identity
    C->>S: Claim attempt and load definition
    C->>S: Commit result and completion event
    P->>S: Reconcile child outcome
    S-->>P: Result and evidence
```

Reconcile an uncertain launch against its recorded attempt before retrying. Reject stale attempts. A successful process exit alone cannot prove that the task succeeded. See [lifecycle](lifecycle.md) and [connections](connections.md).

## Open choices

Preinstalling a release simplifies launch on disconnected hosts. Fetching an approved artefact on demand reduces provisioning work but adds a dependency at startup. In either case verify the selected release against the approved digest. The first adapter, selection policy and event delivery mechanism remain open.
