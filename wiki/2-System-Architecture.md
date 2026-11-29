2-System Architecture

# System Architecture

This page describes how the major components of OpenHands fit together at runtime. For a walk-through of a single agent step see [Core Agent Loop](2.1-Core-Agent-Loop.md). For end-to-end sequence diagrams see [Key Data Flows](2.2-Key-Data-Flows.md).

# Layered view

```mermaid
flowchart TB
    subgraph Clients
        FE["React frontend (frontend/)"]
        CLI["CLI TUI (openhands/cli)"]
        HL["Headless / evaluation / resolver"]
        INT["SaaS integrations (enterprise/)"]
    end

    subgraph ServerLayer["Server layer (openhands/server)"]
        API["FastAPI routers"]
        SIO["Socket.IO (listen_socket.py)"]
        CM["ConversationManager"]
        SESS["Session / AgentSession"]
        UA["UserAuth"]
    end

    subgraph Engine["Agent engine (one per conversation)"]
        ES[("EventStream")]
        CTRL["AgentController + State"]
        AG["Agent (agenthub)"]
        MEM["Memory (microagents, workspace context)"]
        COND["Condenser + ConversationMemory"]
        LLM["LLM / LLMRegistry"]
        SEC["SecurityAnalyzer"]
    end

    subgraph Sandbox["Runtime / sandbox"]
        RTC["Runtime client (DockerRuntime, RemoteRuntime, ...)"]
        AES["action_execution_server.py (inside sandbox)"]
        PLG["Plugins: bash/tmux, Jupyter, VS Code, browser"]
        MCPP["MCP proxy + MCP servers"]
    end

    subgraph Persistence
        FS[("FileStore: local / S3 / GCS / memory")]
        STORES["ConversationStore, SettingsStore, SecretsStore"]
    end

    FE <-->|REST| API
    FE <-->|"oh_event / oh_user_action"| SIO
    API --> CM
    SIO --> CM
    CM --> SESS
    SESS --> ES
    API --> UA
    API --> STORES
    CLI --> ES
    HL --> ES
    INT --> CM

    ES <--> CTRL
    CTRL --> AG
    AG --> COND
    AG --> LLM
    CTRL --> SEC
    ES <--> MEM
    ES <--> RTC
    RTC <-->|HTTP| AES
    AES --> PLG
    AES --> MCPP

    ES --> FS
    STORES --> FS
```

# Components and responsibilities

| Component | Responsibility | Talks to | Page |
|---|---|---|---|
| `EventStream` (`openhands/events/stream.py`) | Gives every event an id and a timestamp, masks secrets, persists the event as JSON in the `FileStore`, and delivers it to every subscriber. Each callback runs on its own single-thread `ThreadPoolExecutor` with its own asyncio loop. | Everyone | [Event Stream](3.3-Event-Stream-and-Storage.md) |
| `AgentController` (`openhands/controller/agent_controller.py`) | Subscribes as `AGENT_CONTROLLER`. Updates `State.history`, decides `should_step`, calls `agent.step(state)`, enforces iteration and budget limits through control flags, detects stuck loops, runs confirmation mode and the security analyzer, and manages delegates. | EventStream, Agent, SecurityAnalyzer | [Agent Controller](4-Agent-Controller.md) |
| `Agent` (`openhands/controller/agent.py`, `openhands/agenthub/*`) | Turns `State` into the next `Action`. CodeAct condenses history, builds LLM messages with `ConversationMemory`, calls the LLM with tool definitions, and parses the tool calls into actions. | LLM, Condenser | [Agents](5-Agents.md) |
| `LLM` / `LLMRegistry` (`openhands/llm/`) | LiteLLM completion with retries, cost and latency metrics, function-calling emulation, per-service LLM instances, optional model routing. | Model providers | [LLM Layer](6-LLM-Layer.md) |
| `Memory` (`openhands/memory/memory.py`) | Subscribes as `MEMORY`. Answers `RecallAction` with a `RecallObservation` carrying repository info, runtime info, repo instructions and triggered microagent knowledge. | EventStream, Runtime (for microagents) | [Memory](7-Memory-and-Context-Management.md) |
| `Runtime` (`openhands/runtime/base.py`) | Subscribes as `RUNTIME`. For each runnable action it calls `run_action` and publishes the resulting observation. Implementations start or attach to a sandbox. | EventStream, sandbox over HTTP | [Runtime](8-Runtime.md) |
| Action execution server (`openhands/runtime/action_execution_server.py`) | FastAPI app *inside* the sandbox. Executes bash (tmux), IPython, file edits and browser actions, and hosts the MCP proxy. Endpoints include `/execute_action`, `/upload_file`, `/list_files`, `/alive`. | Sandbox OS | [Action Execution Server](8.2-Action-Execution-Server.md) |
| `SecurityAnalyzer` (`openhands/security/`) | Assigns an `ActionSecurityRisk` to actions. With confirmation mode on, high-risk or unknown-risk actions are held for the user. | AgentController | [Security](10-Security-Analyzers-and-Confirmation-Mode.md) |
| Server (`openhands/server/`) | REST API for conversations, settings, secrets, git and files. Socket.IO for streaming events. A `ConversationManager` owns the live `Session`s. | Frontend, stores, engine | [Server](11-Server.md) |
| Storage (`openhands/storage/`) | `FileStore` abstraction plus conversation metadata, settings and secrets stores. | Server, EventStream | [Storage](12-Storage.md) |
| Git integrations (`openhands/integrations/`) | Repository/branch/PR APIs, token handling and refresh, export of tokens into the sandbox environment. | Server, Runtime | [Git Providers](13-Git-Provider-Integrations.md) |

# The event stream as backbone

The components never call each other directly during a conversation. Each one subscribes to the `EventStream` under a distinct `EventStreamSubscriber` id (`AGENT_CONTROLLER`, `RUNTIME`, `MEMORY`, `SERVER`, `MAIN`, `RESOLVER`, `TEST`) and reacts only to the events it cares about:

```mermaid
flowchart LR
    subgraph Producers
        U["User (SERVER / MAIN)"]
        C["AgentController"]
        R["Runtime"]
        M["Memory"]
    end
    ES[("EventStream")]
    U -- "MessageAction, ChangeAgentStateAction" --> ES
    C -- "Agent actions, RecallAction, AgentStateChangedObservation" --> ES
    R -- "CmdOutputObservation, FileReadObservation, ..." --> ES
    M -- "RecallObservation / NullObservation" --> ES
    ES -- "all events" --> C
    ES -- "Actions only" --> R
    ES -- "RecallAction" --> M
    ES -- "everything except Null*" --> S["Session to Socket.IO to UI"]
```

What each event field is used for:

- **`source`** (`EventSource.USER`, `AGENT`, `ENVIRONMENT`): who produced the event.
- **`cause`**: the id of the action that an observation answers. The controller clears its `_pending_action` when an observation arrives whose `cause` matches.
- **`tool_call_metadata`**: links an action and its observation back to the LLM tool call, so `ConversationMemory` can rebuild correct tool-call/tool-result message pairs.

# Process and deployment topology

```mermaid
flowchart LR
    Browser["Browser (frontend SPA)"] -->|"HTTP + WebSocket :3000"| App
    subgraph Host["Host machine"]
        App["openhands app process (uvicorn listen:app)"]
        Docker[("Docker daemon")]
        subgraph RuntimeC["Runtime container: openhands-runtime-sid"]
            AESp["action_execution_server"]
            VS["VS Code server"]
            Jup["Jupyter kernel gateway"]
            BrowserEnv["BrowserGym / Chromium"]
        end
        FSdir[("~/.openhands file store")]
    end
    App -->|docker API| Docker
    Docker --> RuntimeC
    App -->|"HTTP /execute_action"| AESp
    App --> FSdir
    App -->|LiteLLM| LLMProv["LLM provider APIs"]
```

- With the default `DockerRuntime`, the app process (the host, or the `openhands` app container with the Docker socket mounted) starts one runtime container per conversation from an image built by the [Runtime Image Builder](8.4-Runtime-Image-Builder.md).
- `RemoteRuntime` asks a remote runtime API to start the sandbox instead. `KubernetesRuntime` creates pods. `LocalRuntime` runs the action execution server as a local subprocess. `CLIRuntime` runs commands directly on the host with no server.
- `DockerNestedConversationManager` (`openhands/server/conversation_manager/docker_nested_conversation_manager.py`) runs a whole nested OpenHands server per conversation in its own container. The enterprise `SaasNestedConversationManager` does the same on remote infrastructure.

# Cross-cutting concerns

| Concern | Where |
|---|---|
| Configuration | `OpenHandsConfig` (`openhands/core/config/openhands_config.py`), loaded from `config.toml`, environment variables and CLI args. The server overrides it per conversation with user `Settings`. See [Configuration](17-Configuration.md). |
| Logging | `openhands/core/logger.py` (`openhands_logger`, JSON logging support, `LOG_ALL_EVENTS`, `DEBUG`). |
| Secrets | `SecretStr` throughout the config. `EventStream.set_secrets` / `_replace_secrets` masks secret values before events are persisted. Provider tokens are exported into the sandbox as env vars only when needed. |
| Metrics and cost | `Metrics` per LLM, aggregated by `ConversationStats` (`openhands/server/services/conversation_stats.py`) and synced into the controller's budget flag. |
| Async/sync bridging | `openhands/utils/async_utils.py` (`call_sync_from_async`, `call_async_from_sync`). EventStream callbacks run in worker threads with their own event loops. |
| Shutdown | `openhands/utils/shutdown_listener.py` and `atexit` hooks in `Runtime`. |
