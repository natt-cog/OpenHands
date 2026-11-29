2-System Architecture
# System Architecture

OpenHands is built around a message bus. All the main components talk to each other by publishing and consuming **events** on a per-conversation `EventStream` (`openhands/events/stream.py`), not by calling each other directly. This decoupling lets the same core loop run in the web server, the CLI, headless scripts, the issue resolver and evaluation harnesses.

## Component diagram

```mermaid
flowchart TB
    subgraph Clients
        FE[React Frontend]
        CLI[CLI TUI]
        HEADLESS[Headless / Resolver / Evaluation]
    end

    subgraph Server["openhands.server (FastAPI + Socket.IO)"]
        ROUTES[REST routes]
        SIO[Socket.IO handlers<br/>listen_socket.py]
        CM[ConversationManager]
        WS[WebSession]
        AS[AgentSession]
    end

    subgraph Core["Core (one per conversation)"]
        ES[(EventStream)]
        AC[AgentController]
        AG[Agent<br/>e.g. CodeActAgent]
        MEM[Memory<br/>microagents + workspace context]
        RT[Runtime client]
        SEC[SecurityAnalyzer]
    end

    subgraph Sandbox["Sandbox container"]
        AES[action_execution_server<br/>FastAPI]
        BASH[tmux bash session]
        JUP[Jupyter kernel]
        BR[BrowserGym / Playwright]
        MCPP[MCP proxy]
        VSC[VS Code server]
    end

    LLMP[(LLM provider<br/>via LiteLLM)]
    FS[(FileStore<br/>local / S3 / GCS / memory)]

    FE <-->|HTTP| ROUTES
    FE <-->|oh_user_action / oh_event| SIO
    SIO --> CM --> WS --> AS
    AS --> AC & RT & MEM
    CLI --> AC
    HEADLESS --> AC

    AC <-->|subscribe / add_event| ES
    RT <-->|subscribe / add_event| ES
    MEM <-->|subscribe / add_event| ES
    WS <-->|subscribe| ES
    AC --> AG --> LLMP
    AC --> SEC
    ES --> FS

    RT <-->|HTTP /execute_action| AES
    AES --> BASH & JUP & BR & MCPP & VSC
```

## Layers

| Layer | Packages | Responsibility |
|-------|----------|----------------|
| Presentation | `frontend/`, `openhands/cli/` | Rendering events and collecting user input |
| Transport / API | `openhands/server/` | REST endpoints, Socket.IO, authentication, conversation lifecycle |
| Orchestration | `openhands/controller/`, `openhands/core/` | Agent loop, state machine, limits, delegation, headless runners |
| Intelligence | `openhands/agenthub/`, `openhands/llm/`, `openhands/memory/`, `openhands/microagent/` | Turning history into prompts, calling LLMs, parsing tool calls into actions, managing context |
| Execution | `openhands/runtime/`, `openhands/mcp/` | Running actions in sandboxes and MCP servers |
| Cross-cutting | `openhands/events/`, `openhands/storage/`, `openhands/security/`, `openhands/integrations/`, `openhands/core/config/` | Event model, persistence, risk analysis, Git provider APIs, configuration |

## The per-conversation object graph

One conversation in the GUI server owns this object graph:

```mermaid
classDiagram
    class WebSession {
        sid
        sio
        agent_session
        dispatch(data)
        send(data)
    }
    class AgentSession {
        event_stream
        runtime
        controller
        memory
        start()
        close()
    }
    class EventStream {
        sid
        file_store
        subscribe()
        add_event()
        search_events()
    }
    class AgentController {
        agent
        state
        delegate
        on_event()
        _step()
    }
    class Agent {
        llm
        config
        step(state) Action
    }
    class Runtime {
        event_stream
        plugins
        run_action()
    }
    class Memory {
        repo_microagents
        knowledge_microagents
    }
    class LLMRegistry
    class ConversationStats

    WebSession --> AgentSession
    AgentSession --> EventStream
    AgentSession --> Runtime
    AgentSession --> AgentController
    AgentSession --> Memory
    AgentController --> Agent
    AgentController --> EventStream
    Runtime --> EventStream
    Memory --> EventStream
    Agent --> LLMRegistry
    WebSession --> LLMRegistry
    LLMRegistry --> ConversationStats
```

In headless mode (`openhands/core/main.py::run_controller`) the same graph is built by the helper functions in `openhands/core/setup.py` (`create_runtime`, `create_agent`, `create_memory`, `create_controller`), with no server or `WebSession`.

## Event subscribers

`EventStreamSubscriber` (`openhands/events/stream.py`) lists the well-known subscribers:

| Subscriber ID | Component | Reacts to |
|---------------|-----------|-----------|
| `agent_controller` | `AgentController.on_event` | User messages, observations, delegate and condensation actions. Decides when to step |
| `runtime` | `Runtime.on_event` | Every `Action`. Runs it if runnable and publishes the observation |
| `memory` | `Memory.on_event` | `RecallAction`. Publishes a `RecallObservation` |
| `server` | `WebSession.on_event` | Everything. Forwards to the browser over Socket.IO |
| `main` | Headless `run_controller`, resolver | `AgentStateChangedObservation`, to supply fake or real user replies |
| `openhands_resolver`, `test` | Resolver / tests | Diagnostics |

Each callback runs on its own single-thread `ThreadPoolExecutor` with its own asyncio loop, so a slow subscriber cannot block another.

## Design principles visible in the code

1. **Event sourcing**: the event log in the `FileStore` is the source of truth. History, the UI, trajectories and replays all come from it. `State` is pickled alongside it for fast resume.
2. **Pluggability through `get_impl`**: most server-side services (`ConversationManager`, `SettingsStore`, `UserAuth`, `Runtime`, Git services, and so on) are chosen by fully qualified class name. See [Extension Points](20-Extension-Points.md).
3. **Sandbox isolation**: the agent never runs code in the server process. The runtime client sends HTTP requests to an `action_execution_server` running inside the sandbox.
4. **Model agnosticism**: every LLM call goes through LiteLLM. If a model lacks native tool calling, it is emulated by prompt rewriting.
5. **Context management as data**: history condensation is itself recorded as `CondensationAction` events, so a `View` of history can always be rebuilt deterministically.
