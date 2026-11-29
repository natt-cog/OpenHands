2-System Architecture
# System Architecture

OpenHands is an **event-sourced agent loop**. Components do not call each other for the main work. Each component subscribes to a shared `EventStream` and reacts to events:

| Subscriber (`EventStreamSubscriber`) | Component | Reacts to | Produces |
|---|---|---|---|
| `AGENT_CONTROLLER` | `AgentController` | user messages, observations | agent actions, state changes |
| `RUNTIME` | `Runtime` | runnable actions (`CmdRunAction`, `FileEditAction`, `MCPAction`, ...) | observations |
| `MEMORY` | `Memory` | `RecallAction` | `RecallObservation` |
| `SERVER` | `WebSession` | every event | Socket.IO `oh_event` messages to the UI |
| `MAIN` | CLI / `run_controller` | agent state changes | user input, console output |
| `RESOLVER` | issue resolver | events | logs |
| `TEST` | tests | events | — |

# Layers

```mermaid
flowchart TB
    subgraph Entry["Entry points"]
        A1["openhands.server.listen:app (web)"]
        A2["openhands.cli.entry:main (CLI)"]
        A3["openhands.core.main (headless)"]
        A4["openhands.resolver.resolve_issue"]
    end
    subgraph Orchestration
        B1[AgentSession / run_controller]
        B2[core.setup factories]
    end
    subgraph Loop["Agent loop"]
        C1[AgentController]
        C2[Agent]
        C3[LLMRegistry / LLM]
        C4[Memory]
        C5[Condenser]
    end
    subgraph Bus
        D1[(EventStream)]
        D2[(FileStore)]
    end
    subgraph Exec["Execution"]
        E1[Runtime client]
        E2[Action Execution Server in sandbox]
    end
    Entry --> Orchestration --> Loop
    Orchestration --> Exec
    C1 <--> D1
    C4 <--> D1
    E1 <--> D1
    D1 --> D2
    C1 --> C2 --> C3
    C2 --> C5
    E1 <--> E2
```

# Main components

- **Configuration** (`openhands/core/config`): Pydantic models (`OpenHandsConfig`, `LLMConfig`, `AgentConfig`, `SandboxConfig`, `SecurityConfig`, `MCPConfig`, `CondenserConfig`, `KubernetesConfig`, `ModelRoutingConfig`). See 3.1.
- **Agent** (`openhands/controller/agent.py`): stateless policy. `step(state) -> Action`. See 4.
- **AgentController** (`openhands/controller/agent_controller.py`): runs the loop. It decides when to step, handles confirmation, delegation, limits and errors. See 4.1.
- **EventStream** (`openhands/events/stream.py`): append-only log with pub/sub. Every event is persisted as JSON. See 2.2.
- **Runtime** (`openhands/runtime/base.py`): executes actions in a sandbox and returns observations. See 7.
- **Memory** (`openhands/memory/memory.py`): adds workspace and microagent knowledge to the conversation. See 6.
- **LLM** (`openhands/llm`): LiteLLM wrapper with retries, metrics, cost tracking and function-call emulation. See 5.
- **Server** (`openhands/server`): multi-conversation web backend over FastAPI and Socket.IO. See 9.
- **Storage** (`openhands/storage`): pluggable file store and settings, secrets and conversation metadata stores. See 10.

# Design principles seen in the code

- **Everything is an event.** User messages, LLM tool calls, command output, state changes and condensation are all `Event` subclasses. A conversation can be replayed or resumed from its events (`ReplayManager`, `State.restore_from_session`).
- **Cause links.** Each observation's `cause` field holds the `id` of the action that produced it. The controller uses this to clear its pending action.
- **Pluggable by class path.** Many components are chosen at runtime with `openhands.utils.import_utils.get_impl` (server stores, conversation manager, user auth, runtimes, custom agents, MCP config). See 18.
- **Sandbox isolation.** The backend talks to the sandbox only over HTTP (`ActionExecutionClient` to `action_execution_server`). The only exception is `CLIRuntime`, which runs commands on the host.
