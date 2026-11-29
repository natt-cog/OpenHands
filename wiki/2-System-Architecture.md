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
