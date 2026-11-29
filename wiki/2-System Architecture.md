2-System Architecture
# System Architecture

OpenHands is built around a central **EventStream**. Producers (users, agents, the environment) append events to it, and subscribers (controller, runtime, memory, server, CLI) react to them. No component calls another directly on the hot path. Instead, they communicate by publishing events.

## High-level component diagram

```mermaid
flowchart TB
    subgraph Clients
        FE["Web Frontend (React)"]
        CLI["Terminal CLI"]
        HL["Headless / Resolver / Evaluation"]
    end

    subgraph Server["openhands.server"]
        API["FastAPI REST routes"]
        SIO["Socket.IO (listen_socket)"]
        CM["ConversationManager"]
        WS["WebSession"]
        AS["AgentSession"]
    end

    subgraph Core["Per-conversation core"]
        ES[("EventStream")]
        AC["AgentController"]
        AG["Agent (e.g. CodeActAgent)"]
        MEM["Memory (microagents)"]
        RT["Runtime client"]
        LLMR["LLMRegistry / LLM"]
    end

    subgraph Sandbox["Sandbox (Docker / K8s / Remote / Local)"]
        AES["action_execution_server (FastAPI)"]
        BASH["Bash session (tmux)"]
        JUP["Jupyter plugin"]
        BR["BrowserEnv (BrowserGym)"]
        MCPP["MCP proxy"]
        VSC["VSCode server"]
    end

    FS[("FileStore: local / S3 / GCS / memory")]
    LLMAPI["LLM providers via LiteLLM"]

    FE -- REST --> API
    FE -- "oh_user_action / oh_event" --> SIO
    API --> CM
    SIO --> CM
    CM --> WS --> AS
    AS --> ES
    AS --> AC
    AS --> RT
    AS --> MEM
    CLI --> ES
    HL --> ES

    AC <--> ES
    MEM <--> ES
    RT <--> ES
    ES -- "subscribed events" --> WS
    AC --> AG
    AG --> LLMR --> LLMAPI
    RT -- "HTTP /execute_action" --> AES
    AES --> BASH
    AES --> JUP
    AES --> BR
    AES --> MCPP
    AES --> VSC
    ES --> FS
```

## Layers

1. **Interface layer**: the web frontend (`frontend/`), the CLI (`openhands/cli`), and programmatic entry points (`openhands/core/main.py`, `openhands/resolver`, `evaluation/`).
2. **Server layer** (`openhands/server`): REST endpoints, Socket.IO, conversation lifecycle, per-user settings and secrets, authentication.
3. **Orchestration layer** (`openhands/controller`, `openhands/memory`): the `AgentController` state machine, `State`, stuck detection, delegation, and context/microagent retrieval.
4. **Reasoning layer** (`openhands/agenthub`, `openhands/llm`): agent implementations, prompt templates, tool schemas, the LLM abstraction, and routing.
5. **Execution layer** (`openhands/runtime`): `Runtime` clients and the in-sandbox `action_execution_server` with plugins.
6. **Infrastructure** (`openhands/events`, `openhands/storage`, `openhands/core/config`): event model and serialization, persistence, configuration.

## Object composition per conversation

```mermaid
classDiagram
    class AgentSession {
        sid
        event_stream: EventStream
        controller: AgentController
        runtime: Runtime
        memory: Memory
    }
    class AgentController {
        agent: Agent
        state: State
        delegate: AgentController
    }
    class Agent {
        llm: LLM
        tools
        step(state) Action
    }
    class Runtime {
        event_stream
        plugins
        run_action(action) Observation
    }
    class Memory {
        repo_microagents
        knowledge_microagents
    }
    class EventStream {
        add_event(event, source)
        subscribe(id, cb, cb_id)
    }
    AgentSession --> EventStream
    AgentSession --> AgentController
    AgentSession --> Runtime
    AgentSession --> Memory
    AgentController --> Agent
    AgentController --> EventStream
    Runtime --> EventStream
    Memory --> EventStream
```

`core/setup.py` provides the same wiring for non-server use: `create_runtime`, `create_agent`, `create_memory`, `create_controller`, and `generate_sid`. `core/main.py:run_controller`, the CLI, and the resolver all use these helpers. On the server, `server/session/agent_session.py` builds the equivalent graph.

## Event subscribers

`EventStreamSubscriber` (in `events/stream.py`) lists the named subscribers:

| Subscriber | Component | Reacts to |
|-----------|-----------|-----------|
| `agent_controller` | `AgentController.on_event` | User messages, observations, state-change actions; triggers `agent.step` |
| `runtime` | `Runtime.on_event` | Every `Action`. Runnable actions are executed and their observations published |
| `memory` | `Memory.on_event` | `RecallAction`. Publishes `RecallObservation` |
| `server` | `WebSession.on_event` | Forwards events to the browser over Socket.IO |
| `main` | CLI and headless loops | Display and auto-responses |
| `openhands_resolver`, `test` | Resolver, tests | — |

Each callback runs on its own single-thread `ThreadPoolExecutor` with a dedicated asyncio loop. The stream thread dispatches events in order, sorted by subscriber ID.

## Process topology

```mermaid
flowchart LR
    subgraph Host["OpenHands app process / container"]
        U["uvicorn openhands.server.listen:app"]
    end
    subgraph Box1["Sandbox container (conversation A)"]
        S1["action_execution_server :port"]
    end
    subgraph Box2["Sandbox container (conversation B)"]
        S2["action_execution_server :port"]
    end
    U -- "HTTP + X-Session-API-Key" --> S1
    U -- "HTTP + X-Session-API-Key" --> S2
    U -- "docker.sock / K8s API / Remote API" --> Box1
    U -- "docker.sock / K8s API / Remote API" --> Box2
```

Each conversation gets its own sandbox, created and managed by the selected `Runtime` implementation (see [8.1-Runtime Implementations](8.1-Runtime%20Implementations.md)). `DockerNestedConversationManager` offers an alternative topology: the whole agent loop runs inside the sandbox container (see [9.1-Conversation Management and Sessions](9.1-Conversation%20Management%20and%20Sessions.md)).
