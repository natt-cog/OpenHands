2-System Architecture
# System Architecture

OpenHands is organized as a set of loosely coupled components that communicate through a single per-conversation `EventStream`. The same core (controller, agent, LLM, memory, runtime) is reused by every front door: the web server, the CLI, the headless `run_controller` entry point, the issue resolver and the evaluation harnesses.

# Layered view

```mermaid
flowchart TB
    subgraph Presentation
        FE[frontend/ React SPA]
        TUI[openhands/cli TUI]
        GHA[Resolver GitHub Action]
    end
    subgraph Application[Application / orchestration]
        API[server/app.py FastAPI routes]
        SIO[server/listen_socket.py Socket.IO]
        CM[ConversationManager]
        AS[AgentSession / WebSession]
        MAIN[core/main.py run_controller]
    end
    subgraph Core[Agent core]
        ES[(EventStream)]
        AC[AgentController + State]
        AGENT[Agent impls in agenthub/]
        MEMORY[Memory + Condensers]
        LLMR[LLMRegistry / LLM / RouterLLM]
        SEC[SecurityAnalyzer]
    end
    subgraph Execution
        RT[Runtime impls]
        AES[action_execution_server.py]
        MCPX[MCP clients / proxy]
    end
    subgraph Infrastructure
        FS[(FileStore: local / s3 / gcs / memory)]
        STORES[Conversation / Settings / Secrets stores]
        GIT[Git provider services]
    end
    FE --> API & SIO
    API & SIO --> CM --> AS
    TUI --> ES
    GHA --> MAIN --> ES
    AS --> ES
    ES <--> AC
    AC --> AGENT --> LLMR
    AC --> SEC
    ES <--> MEMORY
    ES <--> RT --> AES
    RT --> MCPX
    ES --> FS
    API --> STORES --> FS
    API --> GIT
    RT --> GIT
```

# Component interaction

The classic diagram from `openhands/README.md` captures the event-level contract:

```mermaid
flowchart LR
  Agent--Actions-->AgentController
  AgentController--State-->Agent
  AgentController--Actions-->EventStream
  EventStream--Observations-->AgentController
  Runtime--Observations-->EventStream
  EventStream--Actions-->Runtime
  Frontend--Actions-->EventStream
```

Each long-lived component registers a callback with `EventStream.subscribe(subscriber_id, callback, callback_id)`. The subscriber IDs are defined in `EventStreamSubscriber`:

| Subscriber | Component | Reacts to |
|---|---|---|
| `AGENT_CONTROLLER` | `AgentController.on_event` | All events; decides whether to call `agent.step()` |
| `RUNTIME` | `Runtime.on_event` | Runnable `Action`s → produces `Observation`s |
| `MEMORY` | `Memory.on_event` | `RecallAction` → `RecallObservation` |
| `SERVER` | `WebSession.on_event` | All events → forwarded to the browser as `oh_event` |
| `RESOLVER`, `MAIN`, `TEST` | resolver / headless / tests | Custom handling |

Because components only share the stream, they can live in different places: in the default web deployment everything runs in one Python process except the action execution server, which runs inside the sandbox container and is reached over HTTP.

# Per-conversation object graph

A running conversation (the server's `AgentSession`, or the CLI/headless equivalents in `core/setup.py`) owns:

```mermaid
classDiagram
    class AgentSession {
      sid
      event_stream
      llm_registry
      file_store
      controller
      runtime
      memory
    }
    class EventStream
    class AgentController {
      state: State
      agent: Agent
      delegate: AgentController
    }
    class Agent {
      llm: LLM
      tools
      condenser
    }
    class Runtime {
      event_stream
      plugins
      sandbox
    }
    class Memory {
      repo_microagents
      knowledge_microagents
    }
    class LLMRegistry {
      service_to_llm
    }
    AgentSession --> EventStream
    AgentSession --> AgentController
    AgentSession --> Runtime
    AgentSession --> Memory
    AgentSession --> LLMRegistry
    AgentController --> Agent
    AgentController --> EventStream
    Runtime --> EventStream
    Memory --> EventStream
    Agent --> LLMRegistry
```

# Design principles visible in the code

- **Event sourcing.** The persisted event list (`sessions/<sid>/events/*.json`) is the source of truth; `State.history` and the UI are rebuilt from it. Condensation is itself recorded as a `CondensationAction` event instead of deleting history (see 7.2).
- **Pluggable implementations by class path.** Runtimes, conversation managers, stores, user-auth, monitoring, git services and validators are resolved with `openhands.utils.import_utils.get_impl` from configuration or environment variables (see 18-Extension Points).
- **Sandbox isolation.** All side effects on the workspace go through the runtime; the backend never executes agent commands directly except for `CLIRuntime`.
- **Provider-agnostic LLM access.** Everything goes through LiteLLM, with function calling emulated for models that lack native tool calling.
