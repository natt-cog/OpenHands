16-Key Data Flows
# Key Data Flows

This page traces the most important end-to-end flows through the system, combining the components described in earlier pages.

# 1. Creating a conversation from the web UI

```mermaid
sequenceDiagram
    autonumber
    participant FE as Frontend
    participant API as POST /api/conversations
    participant CS as ConversationStore
    participant CM as StandaloneConversationManager
    participant WS as WebSession
    participant AS as AgentSession
    participant RT as Runtime (Docker)
    participant SB as Sandbox action server

    FE->>API: repository, branch, initial message
    API->>CS: save ConversationMetadata
    API->>CM: maybe_start_agent_loop(id, settings, user_id, MessageAction)
    CM->>WS: new WebSession(sid)
    WS->>WS: initialize_agent(settings): merge Settings into config, build Agent + condenser
    WS->>AS: start(...)
    AS->>RT: construct + connect()
    RT->>RT: build or pull runtime image
    RT->>SB: start container, wait for /alive
    AS->>RT: clone_or_init_repo, setup.sh, git hooks
    AS->>AS: Memory, MCP tools, AgentController
    AS->>AS: add initial MessageAction (USER)
    API-->>FE: conversation_id
    FE->>FE: navigate to /conversations/:id, connect Socket.IO
```

# 2. A single agent turn (user message → command → result)

```mermaid
sequenceDiagram
    autonumber
    participant FE as Frontend
    participant ES as EventStream
    participant C as AgentController
    participant M as Memory
    participant A as CodeActAgent
    participant L as LLM
    participant R as Runtime
    participant S as Sandbox

    FE->>ES: oh_user_action MessageAction (USER)
    ES->>C: on_event -> RecallAction(WORKSPACE_CONTEXT or KNOWLEDGE)
    ES->>M: RecallAction
    M->>ES: RecallObservation (repo instructions, knowledge)
    ES->>C: observation -> should_step
    C->>A: step(state)
    A->>A: condenser -> View -> ConversationMemory -> messages
    A->>L: completion(messages, tools)
    L-->>A: tool_call execute_bash
    A-->>C: CmdRunAction
    C->>ES: add_event(CmdRunAction, AGENT)
    ES->>R: on_event
    R->>S: POST /execute_action
    S-->>R: CmdOutputObservation
    R->>ES: add_event(observation, ENVIRONMENT, cause=action.id)
    ES->>C: step again ...
    ES-->>FE: every event as oh_event
    A-->>C: eventually AgentFinishAction or MessageAction(wait_for_response)
    C->>ES: AgentStateChangedObservation(FINISHED / AWAITING_USER_INPUT)
```

# 3. Event persistence and replay on reconnect

```mermaid
flowchart LR
    ADD[EventStream.add_event] --> ID[assign id + timestamp]
    ID --> MASK[mask secrets]
    MASK --> W1["write events/{id}.json"]
    MASK --> W2["write event_cache page every 25 events"]
    W1 & W2 --> FS[(FileStore)]
    RECON[Socket.IO connect latest_event_id=N] --> STORE[EventStore.search_events start_id=N+1]
    FS --> STORE
    STORE --> EMIT[emit oh_event for each]
    EMIT --> JOIN[join live conversation]
```

The same persisted events rebuild `State.history` when a conversation is resumed (`StateTracker._init_history`) and form the trajectory returned by `GET /api/conversations/{id}/trajectory`.

# 4. Context window overflow

```mermaid
sequenceDiagram
    participant A as Agent
    participant L as LLM
    participant C as AgentController
    participant ES as EventStream
    participant CO as Condenser
    A->>L: completion (too many tokens)
    L-->>A: ContextWindowExceededError
    A-->>C: exception
    C->>ES: CondensationRequestAction (if enable_history_truncation)
    ES->>C: should_step
    C->>A: step(state)
    A->>CO: condensed_history -> unhandled request
    CO-->>A: Condensation(CondensationAction forgotten ids, summary?)
    A-->>C: CondensationAction
    C->>ES: add_event
    C->>A: step(state) with smaller View
```

# 5. Delegation

`CodeActAgent` → `AgentDelegateAction(BrowsingAgent)` → parent controller creates a delegate controller sharing the event stream, metrics and limits → delegate steps until `AgentFinishAction` → parent emits `AgentDelegateObservation(outputs)` → parent agent continues. See [2.3-Agent Controller](2.3-Agent%20Controller.md).

# 6. MCP tool call

LLM tool call with an MCP tool name → `MCPAction` → `Runtime.call_tool_mcp` → MCP client → sandbox MCP proxy (stdio servers) or remote SSE/SHTTP server → `MCPObservation`. See [7-MCP Integration](7-MCP%20Integration.md).

# 7. Confirmation of a risky action

Agent returns `CmdRunAction(security_risk=HIGH)` → controller marks it `AWAITING_CONFIRMATION`, state `AWAITING_USER_CONFIRMATION` → runtime returns `NullObservation` → user confirms in UI (`ChangeAgentStateAction(USER_CONFIRMED)`) → controller re-emits the action as `CONFIRMED` → runtime executes. See [8-Security](8-Security.md).

# 8. Headless / automated run

`python -m openhands.core.main -t "task"` (or resolver/evaluation code) → `run_controller()` builds everything in-process → `MAIN` subscriber auto-responds to `AWAITING_USER_INPUT` via `fake_user_response_fn` → loop ends on a terminal state → state, trajectory and (for resolver) git patch are saved. See [2.1-Core Execution Loop](2.1-Core%20Execution%20Loop.md) and [13-Issue Resolver](13-Issue%20Resolver.md).

# 9. Git credentials to the sandbox

User stores tokens (`POST /api/add-git-providers`) → `SecretsStore` → `AgentSession` receives provider tokens → `ProviderHandler.set_event_stream_secrets` (masking) → `Runtime.clone_or_init_repo` uses an authenticated URL → when a command references `$GITHUB_TOKEN` etc., `Runtime._export_latest_git_provider_tokens` refreshes and exports the token as an environment variable in the sandbox.
