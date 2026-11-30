2-System Architecture

# System Architecture

OpenHands is built around one idea: **everything that happens in a conversation is an event on an `EventStream`**. The controller, the runtime, memory and the UI are subscribers that react to events and publish new ones. This keeps the components loosely coupled and makes conversations persistent and replayable.

## Component diagram

```mermaid
flowchart TB
    subgraph Clients
        UI[Web UI<br/>frontend/]
        CLI[CLI<br/>openhands/cli]
        HL[Headless / Resolver / Evaluation<br/>core/main.py run_controller]
    end
    subgraph Server[openhands/server]
        API[FastAPI routes]
        SIO[Socket.IO]
        CM[ConversationManager]
        WS[WebSession / AgentSession]
    end
    subgraph Core[Conversation core]
        ES[(EventStream<br/>events/)]
        CTRL[AgentController<br/>controller/]
        AG[Agent<br/>agenthub/]
        LLM[LLM + LLMRegistry<br/>llm/]
        MEM[Memory + microagents<br/>memory/, microagent/]
        COND[ConversationMemory + Condenser]
        SEC[SecurityAnalyzer]
    end
    subgraph Exec[Execution]
        RT[Runtime client<br/>runtime/]
        AES[Action execution server<br/>in sandbox]
        MCPX[MCP servers]
    end
    STORE[(FileStore<br/>storage/)]
    GIT[Git providers<br/>integrations/]

    UI -- REST --> API
    UI <-- oh_user_action / oh_event --> SIO
    API --> CM
    SIO --> CM
    CM --> WS
    WS --> CTRL & RT & MEM
    CLI --> CTRL
    HL --> CTRL
    CTRL <--> ES
    RT <--> ES
    MEM <--> ES
    WS <--> ES
    CTRL --> AG
    AG --> COND
    AG --> LLM
    CTRL --> SEC
    RT -- HTTP --> AES
    RT --> MCPX
    ES --> STORE
    API --> STORE
    API --> GIT
    RT --> GIT
```

## Main components

| Component | Responsibility | Page |
|---|---|---|
| `EventStream` | Ordered, persisted log of actions and observations; pub/sub hub | [4-Event System](4-Event_System.md) |
| `AgentController` | Drives the loop: state machine, limits, confirmation, delegation, errors | [5-Agent Controller](5-Agent_Controller.md) |
| `Agent` | Decides the next action from `State` (`step`) | [6-Agents](6-Agents.md) |
| `LLM` | Calls models through LiteLLM, tracks cost | [7-LLM Layer](7-LLM_Layer.md) |
| `Memory`, `ConversationMemory`, condensers | Adds workspace and microagent context, builds prompts, limits history | [8-Memory and Context Management](8-Memory_and_Context_Management.md) |
| `Runtime` | Executes actions in a sandbox and returns observations | [10-Runtime](10-Runtime.md) |
| Server | Multi-conversation web backend | [13-Server](13-Server.md) |
| Storage | Files for events, state, metadata, settings, secrets | [14-Storage](14-Storage.md) |

## Event subscribers

`EventStreamSubscriber` names each consumer. Each subscriber gets its own thread pool and callbacks run asynchronously.

| Subscriber | Class | Reacts to |
|---|---|---|
| `AGENT_CONTROLLER` | `AgentController.on_event` | User messages, observations, state changes; decides whether to step |
| `RUNTIME` | `Runtime.on_event` | Runnable actions → observations |
| `MEMORY` | `Memory.on_event` | `RecallAction` → `RecallObservation` |
| `SERVER` | `WebSession.on_event` | Everything shown in the UI |
| `MAIN` | CLI / headless printers | Console output and auto-responses |
| `RESOLVER` | Issue resolver | Collects events for the resolver output |

## Data flow 1: one agent step

```mermaid
sequenceDiagram
    autonumber
    participant U as User
    participant ES as EventStream
    participant C as AgentController
    participant M as Memory
    participant A as Agent (CodeAct)
    participant L as LLM
    participant R as Runtime
    participant S as Sandbox server
    U->>ES: MessageAction (source=user)
    ES->>C: on_event
    C->>ES: RecallAction (first message: workspace context, later: knowledge)
    ES->>M: on_event
    M->>ES: RecallObservation (repo info, runtime info, microagents)
    ES->>C: on_event → _step()
    C->>A: step(state)
    A->>A: condense history → View, ConversationMemory → messages
    A->>L: completion(messages, tools)
    L-->>A: tool calls
    A-->>C: Action (e.g. CmdRunAction)
    C->>C: security check, confirmation, limits
    C->>ES: Action (source=agent)
    ES->>R: on_event
    R->>S: POST /execute_action
    S-->>R: Observation JSON
    R->>ES: Observation (cause = action id)
    ES->>C: on_event → next step
```

The loop continues until the agent emits `AgentFinishAction` (state `FINISHED`), asks the user something with a `MessageAction` (`AWAITING_USER_INPUT`), hits a limit or error (`ERROR`), or is paused/stopped by the user.

## Data flow 2: web conversation lifecycle

```mermaid
sequenceDiagram
    participant B as Browser
    participant API as REST API
    participant CM as ConversationManager
    participant AS as AgentSession
    participant RT as Runtime
    participant FS as FileStore
    B->>API: POST /api/conversations
    API->>FS: metadata.json
    API->>CM: maybe_start_agent_loop
    CM->>AS: start(runtime, agent, config, initial message)
    AS->>RT: connect(): start container, wait for /alive
    AS->>RT: clone repo, setup.sh, git hooks
    AS->>AS: Memory, MCP tools, AgentController
    B->>CM: Socket.IO connect(conversation_id, latest_event_id)
    CM-->>B: past events + live oh_event stream
    B->>CM: oh_user_action
    Note over AS,FS: events, agent_state.pkl and stats are written to the FileStore
    CM->>AS: close after inactivity (close_delay) or stop
```

## Data flow 3: context and history

```mermaid
flowchart LR
    H[state.history events] --> V[View<br/>apply past Condensation actions]
    V --> CD{Condenser}
    CD -->|needs condensation| CA[CondensationAction → EventStream]
    CD -->|View| CM[ConversationMemory.process_events]
    MA[Microagents / RecallObservation] --> CM
    SP[System prompt j2 templates] --> CM
    CM --> MSG[LLM messages + tools]
    MSG --> LLM[LLM.completion]
```

## Design principles visible in the code

- **Typed events everywhere.** Agents never call the sandbox directly; they return `Action`s. Runtimes never call agents; they return `Observation`s.
- **Sandbox isolation over a single HTTP API.** All sandbox types share `ActionExecutionClient` and the same in-sandbox server, so adding a runtime mostly means starting a container somewhere and returning its URL.
- **Pluggability by class name.** Agents, runtimes, stores, conversation managers, auth, analyzers and git services are chosen by configuration ([20-Extension Points](20-Extension_Points.md)).
- **Persistence by default.** Events and state are written to a `FileStore`, so conversations can be resumed, replayed, inspected (`/trajectory`) and evaluated.
