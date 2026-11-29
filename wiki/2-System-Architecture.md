2-System Architecture
# System Architecture

The stable core interface is a conversation event log, not an HTTP request that blocks until an agent finishes. The controller owns orchestration, the agent chooses actions, and the runtime owns side effects. User interfaces and persistence consume events without needing to implement the agent loop.

```mermaid
flowchart LR
    W["Web session"] --> E["Event stream"]
    H["CLI or headless runner"] --> E
    E --> C["Agent controller"]
    C --> A["Agent"]
    A --> L["LLM services"]
    C --> E
    E --> R["Runtime adapter"]
    R --> S["Execution environment"]
    R --> E
    E --> M["Workspace memory"]
    M --> E
    E --> F["File store"]
```

## Composition and boundaries

[core/setup.py](../openhands/core/setup.py) provides `create_runtime`, `create_agent`, `create_memory`, and `create_controller`. [core/main.py](../openhands/core/main.py) uses those factories for direct runs; [AgentSession](../openhands/server/session/agent_session.py) uses the components in Web sessions. The optional action execution service separates the control process from workspace files, shells, and browser processes. Not all runtime implementations provide isolation.

## Core pages

- [Agent Controller](2.1-Agent-Controller.md)
- [Event Stream and Protocol](2.2-Event-Stream-and-Protocol.md)
- [State, Recovery, and Replay](2.3-State-Recovery-and-Replay.md)
- [Security and Confirmation](2.4-Security-and-Confirmation.md)

- [Action and Observation Types](2.5-Action-and-Observation-Types.md)

## Configuration

Defaults are defined by [OpenHandsConfig](../openhands/core/config/openhands_config.py) and [SecurityConfig](../openhands/core/config/security_config.py) and illustrated in [config.template.toml](../config.template.toml).

| Key | Default | Effect |
| --- | --- | --- |
| `core.max_iterations` | `500` | Bounds controller iterations. |
| `core.runtime` | `docker` | Selects the action execution environment. |
| `security.confirmation_mode` | `false` | Enables the confirmation gate for applicable actions when set. |

Treat a model parsing error, a controller stop condition, and an execution observation with an error as distinct outcomes. The action and its cause-linked observation show whether a valid proposal reached the runtime.

## Follow a single turn

1. An entry point resolves settings and constructs the conversation's model registry, execution adapter, memory and controller. Web session hosting can add user identity and repository selections; a benchmark constructs its own task input.
2. User intent enters the stream as an action. Workspace context can be recorded as a separate, correlated observation before the first normal decision.
3. The controller hands an up-to-date state to the agent. The agent can call a model, produce a scripted decision or request condensation. Some actions change controller state; others are sent to the runtime.
4. After execution, an observation becomes new evidence. The controller correlates the result with the outstanding operation; the conversation UI can process the same event separately.
5. The run can end, wait for human input/approval, or take another step. Persisted event data supports replay-to-UI and analysis; neither persistence nor a model response proves workspace success.

The key extension rule is to change the lowest layer that owns the behavior. A new operator backend belongs behind the runtime or store interface; a new task policy belongs in an agent/prompt; a new Web presentation belongs in route or event consumers. [Configuration](11-Configuration-and-Extension.md) explains how selections reach these components. When debugging, check the last durable event, agent state and runtime status independently.
