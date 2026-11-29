2-System Architecture
# System Architecture

OpenHands is organized around an **event-sourced agent loop**. Every component communicates by appending `Event` objects (actions and observations) to a per-conversation `EventStream` and by subscribing to it. No component calls another directly to execute work; instead, the controller emits actions, the runtime answers with observations, and the memory component answers recall requests.

# Component diagram

```mermaid
flowchart TB
    subgraph Clients
        FE[React frontend]
        CLI[CLI TUI]
        Headless[run_controller / resolver / evaluation]
    end

    subgraph Server[openhands.server]
        REST[FastAPI routes /api/*]
        SIO[Socket.IO listen_socket]
        CM[ConversationManager]
        WS[WebSession]
        AS[AgentSession]
    end

    subgraph Loop[Per-conversation agent loop]
        ES[(EventStream)]
        AC[AgentController]
        AG[Agent e.g. CodeActAgent]
        MEM[Memory]
        COND[Condenser + ConversationMemory]
        REG[LLMRegistry]
        LLM[LLM / RouterLLM]
        SEC[SecurityAnalyzer]
    end

    subgraph RT[Runtime]
        RTC[Runtime subclass e.g. DockerRuntime]
        AES[action_execution_server in sandbox]
        MCPP[MCP proxy /mcp]
    end

    STORE[(FileStore: local / S3 / GCS / memory)]
    EXT[External: LLM providers, Git providers, MCP servers]

    FE -->|HTTP| REST
    FE <-->|oh_user_action / oh_event| SIO
    SIO --> CM --> WS --> AS
    AS --> AC
    AS --> RTC
    AS --> MEM
    CLI --> AC
    Headless --> AC

    AC <--> ES
    RTC <--> ES
    MEM <--> ES
    WS <--> ES
    AC --> AG
    AG --> COND
    AG --> LLM
    REG --> LLM
    AC --> SEC
    RTC -->|HTTP /execute_action| AES
    AES --> MCPP
    ES --> STORE
    LLM --> EXT
    MCPP --> EXT
```

# Layers

| Layer | Components | Description |
|---|---|---|
| Presentation | `frontend/`, `openhands/cli/` | Display events, accept user messages, manage settings |
| API / sessions | `openhands/server/` | REST + Socket.IO, conversation lifecycle, auth, settings and secrets |
| Orchestration | `AgentController`, `State`, `StateTracker` | Decides when the agent steps, enforces limits, handles confirmation and delegation |
| Reasoning | `Agent` implementations, `LLM`, `LLMRegistry`, `Condenser`, `ConversationMemory`, `PromptManager` | Turn history into prompts and LLM responses into actions |
| Context | `Memory`, microagents | Inject repository instructions, runtime info and keyword-triggered knowledge |
| Execution | `Runtime` subclasses, action execution server, plugins, MCP | Execute actions in an isolated environment |
| Persistence | `EventStream`/`EventStore`, `FileStore`, conversation/settings/secrets stores | Durable events, state, metadata |

# Architectural principles visible in the code

- **Event sourcing.** The `EventStream` assigns monotonically increasing IDs and persists every event as JSON (`events/{id}.json`). Conversation history, UI replay, trajectories and state restore are all derived from it.
- **Causality.** Observations carry a `cause` pointing to the ID of the action that produced them. The controller uses this to clear its pending action.
- **Asynchronous, per-subscriber dispatch.** Each subscriber callback runs on its own single-threaded executor with its own asyncio loop, so a slow runtime cannot block UI delivery.
- **Pluggability by registry or class path.** Agents, runtimes, condensers, security analyzers, stores, conversation managers, auth and Git services are resolved by name or fully qualified class path (`openhands.utils.import_utils.get_impl`).
- **Sandbox boundary over HTTP.** Most runtimes start an `action_execution_server` (FastAPI) inside the sandbox and talk to it through `ActionExecutionClient`; the backend never executes agent commands on the host except with `LocalRuntime` or `CLIRuntime`.

# Conversation lifecycle

```mermaid
stateDiagram-v2
    [*] --> loading
    loading --> awaiting_user_input: runtime + controller ready
    loading --> running: initial message present
    awaiting_user_input --> running: user MessageAction
    running --> awaiting_user_confirmation: risky action in confirmation mode
    awaiting_user_confirmation --> user_confirmed
    awaiting_user_confirmation --> user_rejected
    user_confirmed --> running
    user_rejected --> awaiting_user_input
    running --> awaiting_user_input: agent MessageAction(wait_for_response)
    running --> paused: user pause / limit reached (interactive)
    paused --> running: resume
    running --> rate_limited: LLM rate limit
    rate_limited --> running
    running --> finished: AgentFinishAction
    running --> rejected: AgentRejectAction
    running --> error: unrecoverable error / limits (headless)
    running --> stopped: user stop
    finished --> [*]
    rejected --> [*]
    error --> [*]
    stopped --> [*]
```

The states come from `openhands/core/schema/agent.py` (`AgentState`). See [2.3-Agent Controller](2.3-Agent%20Controller.md) for the transitions in code.
