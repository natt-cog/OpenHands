2-System Architecture
# System Architecture

## Component view

```mermaid
flowchart TB
    subgraph Clients
        FE["React GUI (frontend/)"]
        CLI["CLI (openhands/cli)"]
        HL["Headless / evaluation / resolver"]
        EXT["Slack, GitHub, GitLab, Jira, Linear (enterprise/)"]
    end
    subgraph Backend["Backend process"]
        SRV["openhands/server: FastAPI + Socket.IO"]
        CMGR["ConversationManager -> Session -> AgentSession"]
        CTRL["AgentController (openhands/controller)"]
        AG["Agent (openhands/agenthub)"]
        MEM["Memory + microagents (openhands/memory, openhands/microagent)"]
        LLM["LLM / LLMRegistry (openhands/llm) -> LiteLLM"]
        SEC["SecurityAnalyzer (openhands/security)"]
        MCPC["MCP client (openhands/mcp)"]
        ES[("EventStream (openhands/events)")]
        ST[("FileStore + stores (openhands/storage)")]
        INT["Git providers (openhands/integrations)"]
    end
    subgraph Sandbox["Sandbox (Runtime)"]
        AES["action_execution_server"]
        BASH["BashSession / PowerShell"]
        JUP["Jupyter plugin"]
        BR["BrowserEnv"]
        VS["VS Code plugin"]
        MCPP["MCPProxyManager (stdio MCP servers)"]
    end
    FE <--> SRV
    EXT --> SRV
    CLI --> CTRL
    HL --> CTRL
    SRV --> CMGR --> CTRL
    CTRL <--> ES
    CTRL --> AG --> LLM
    AG --> MEM
    CTRL --> SEC
    MEM <--> ES
    ES --> ST
    ES <--> RT["Runtime client (openhands/runtime)"]
    RT <--> AES
    AES --> BASH
    AES --> JUP
    AES --> BR
    AES --> VS
    AES --> MCPP
    AG --> MCPC --> MCPP
    RT --> INT
```

The **EventStream** is the backbone: the controller, runtime, memory and server are all subscribers, and every interaction is an event persisted through the `FileStore`. This makes conversations replayable (`replay_trajectory_path`), resumable (`State.restore_from_session`) and observable (Socket.IO forwards each event as `oh_event`).

## Key data flows

### 1. User message to action and observation

```mermaid
sequenceDiagram
    participant U as User (GUI)
    participant S as Session
    participant ES as EventStream
    participant M as Memory
    participant C as AgentController
    participant A as CodeActAgent
    participant L as LLM
    participant R as Runtime
    U->>S: oh_user_action {action: message}
    S->>ES: MessageAction (USER)
    ES->>C: on_event
    C->>ES: RecallAction
    ES->>M: on_event
    M->>ES: RecallObservation (repo info, microagents)
    ES->>C: should_step -> _step
    C->>A: step(State)
    A->>L: completion(messages, tools)
    L-->>A: tool calls
    A-->>C: CmdRunAction(security_risk)
    C->>C: security analyzer + confirmation check
    C->>ES: CmdRunAction (AGENT)
    ES->>R: on_event -> POST /execute_action
    R->>ES: CmdOutputObservation (ENVIRONMENT)
    ES->>S: oh_event -> UI
    ES->>C: next step ... until AgentFinishAction
```

### 2. Conversation startup

`POST /api/conversations` → `ConversationStore` metadata → `ConversationManager.maybe_start_agent_loop` → `AgentSession.start`: runtime connect and image build ([5-Runtime Architecture]), clone repository with provider tokens, run `.openhands/setup.sh`, install `pre-commit.sh`, load microagents ([3.4-Microagents and the .openhands Folder]), merge MCP configs ([7-Model Context Protocol]), create controller and restore `State` ([9.1-Sessions and Conversation Management]).

### 3. Configuration resolution

Defaults → `config.toml` → environment variables → CLI flags / persisted `Settings` → per-agent and named LLM groups ([8-Configuration System]).

### 4. Context management

History grows → condenser returns a `View` or a `CondensationAction`; context-window errors trigger `CondensationRequestAction` ([3.3-Memory, Condensers and Prompt Construction]).

### 5. Cost and limits

Each LLM call updates `Metrics`; `StateTracker` syncs `BudgetControlFlag` (`max_budget_per_task`) and `IterationControlFlag` (`max_iterations`); exceeding them sets `AgentState.ERROR` ([4.2-Retries, Named LLM Configs, Model Routing and Cost Control]).

### 6. External triggers (SaaS)

Webhook → integration `Manager` → view → nested conversation → callback processor comments back ([10-SaaS and Enterprise]).

## Package map

| Package | Responsibility |
|---|---|
| `openhands/core` | Config models and loading (`config/`), `main.py` headless loop, `setup.py` factories, logger, schema enums, exceptions |
| `openhands/events` | Event classes, serialization, `EventStream`, `EventStore`, filters, async wrappers |
| `openhands/controller` | `Agent` base, `AgentController`, `State`, `StateTracker`, `StuckDetector`, `ReplayManager` |
| `openhands/agenthub` | Agent implementations |
| `openhands/llm` | `LLM`, `LLMRegistry`, retries, metrics, function-calling conversion, routers, model features |
| `openhands/memory` | `Memory`, `ConversationMemory`, condensers |
| `openhands/microagent` | Microagent parsing and types |
| `openhands/mcp` | MCP client, tool discovery, `call_tool_mcp` |
| `openhands/runtime` | Runtime base and implementations, action execution server, plugins, builders, browser, utils |
| `openhands/security` | Security analyzers |
| `openhands/server` | Web server, routes, sessions, conversation managers, user auth |
| `openhands/storage` | File stores, settings/secrets/conversation stores, data models |
| `openhands/integrations` | GitHub/GitLab/Bitbucket services, `ProviderHandler` |
| `openhands/resolver` | Issue resolver and PR sender |
| `openhands/cli` | Terminal UI |
| `openhands/critic` | `BaseCritic`, `AgentFinishedCritic` for evaluating trajectories |
| `openhands/experiments` | `ExperimentManager` hook for A/B config overrides |
| `openhands/io`, `openhands/linter`, `openhands/utils` | IO helpers, linter integration (`openhands-aci`), prompt manager, async utils, shutdown listener |
