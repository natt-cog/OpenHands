3-Agent System
# Agent System

The agent system turns conversation history into the next `Action`. It is split into the **agent** (`openhands/controller/agent.py`, stateless policy implemented in `openhands/agenthub/`), the **controller** (`AgentController`, drives the loop), **state** (`State`), and **memory** (`Memory`, `ConversationMemory`, condensers). Docs: `docs/usage/agents.mdx`, `docs/usage/architecture/backend.mdx`.

```mermaid
flowchart LR
    U["MessageAction (user)"] --> ES[("EventStream")]
    ES --> AC["AgentController.on_event"]
    AC -->|"should_step"| ST["AgentController._step"]
    ST --> AG["Agent.step(State)"]
    AG --> CM["Condenser -> ConversationMemory.process_events -> LLM.completion"]
    CM --> A["Action(s) via response_to_actions"]
    A --> SEC["security analyzer / confirmation"]
    SEC --> ES
    ES --> RT["Runtime.on_event"]
    RT -->|"Observation"| ES
    ES --> MEM["Memory.on_event (RecallAction -> RecallObservation)"]
    MEM --> ES
```

## Agent base class

`Agent` (abstract) holds `llm` (obtained from `LLMRegistry.get_llm_from_agent_config('agent', config)`), `config: AgentConfig`, `prompt_manager`, `mcp_tools`, and class attribute `sandbox_plugins`. Key methods: `step(state) -> Action`, `reset()`, `get_system_message()` (emits `SystemMessageAction` with prompt and tool list), `set_mcp_tools()`. Agents self-register with `Agent.register(name, cls)` in `openhands/agenthub/__init__.py`; `Agent.get_cls(name)` resolves `default_agent` or `[agent.<Name>]`. Custom agents can be registered with `AgentConfig.classpath` (`register_custom_agents`, see [8-Configuration System]).

## Agents in `openhands/agenthub/`

| Agent | Purpose | Tools / plugins |
|---|---|---|
| `CodeActAgent` | Default generalist agent (CodeAct: actions are code). | See [3.1-CodeActAgent and the Agent Hub]. Plugins `agent_skills`, `jupyter`. |
| `ReadOnlyAgent` | Subclass of `CodeActAgent` for safe exploration. | Only `view`, `grep`, `glob`, `think`, `finish` (`readonly_agent/tools/`); ignores MCP tools. |
| `LocAgent` | Code localization (used by SWE-bench localization). | CodeAct tools plus `loc_agent/tools` (graph-based code search, requires `repo_ops` deps). |
| `BrowsingAgent` | Web tasks with BrowserGym's accessibility tree. | Emits `BrowseInteractiveAction`; no plugins. |
| `VisualBrowsingAgent` | Browsing with screenshots + set-of-marks for VLMs. | Same, multimodal. |
| `DummyAgent` | Deterministic scripted actions for tests. | – |

`CodeActAgent` can delegate to `BrowsingAgent` via `AgentDelegateAction` when `enable_browsing` is off for the main agent (the delegate tool flow is in `AgentController.start_delegate`).

## Event model

Everything is an `Event` (`openhands/events/event.py`) with `id`, `timestamp`, `source` (`EventSource.AGENT`, `USER`, `ENVIRONMENT`), `cause`, `timeout`, `llm_metrics`, `tool_call_metadata`.

| Actions (`openhands/events/action/`) | Observations (`openhands/events/observation/`) |
|---|---|
| `MessageAction`, `SystemMessageAction` | `CmdOutputObservation` (with `CmdOutputMetadata`) |
| `CmdRunAction`, `IPythonRunCellAction` | `IPythonRunCellObservation` |
| `FileReadAction`, `FileWriteAction`, `FileEditAction` | `FileReadObservation`, `FileWriteObservation`, `FileEditObservation`, `FileDownloadObservation` |
| `BrowseURLAction`, `BrowseInteractiveAction` | `BrowserOutputObservation` |
| `MCPAction` | `MCPObservation` |
| `AgentThinkAction`, `AgentFinishAction`, `AgentRejectAction` | `AgentThinkObservation`, `AgentStateChangedObservation` |
| `AgentDelegateAction` | `AgentDelegateObservation` |
| `RecallAction` | `RecallObservation` (with `MicroagentKnowledge`) |
| `CondensationAction`, `CondensationRequestAction` | `AgentCondensationObservation` |
| `TaskTrackingAction` | `TaskTrackingObservation` |
| `ChangeAgentStateAction`, `NullAction` | `ErrorObservation`, `SuccessObservation`, `UserRejectObservation`, `NullObservation` |

Serialization: `event_to_dict` / `event_from_dict` in `openhands/events/serialization/`. Persistence and pub/sub: `EventStream` (`openhands/events/stream.py`) extends `EventStore`; subscribers are identified by `EventStreamSubscriber` (`AGENT_CONTROLLER`, `RUNTIME`, `MEMORY`, `SERVER`, `RESOLVER`, `MAIN`, `TEST`) and receive events on per-subscriber thread pools. Events are written as JSON under `sessions/<sid>/events/` and cached in pages (`event_cache/`).

Subpages:
- [3.1-CodeActAgent and the Agent Hub]
- [3.2-AgentController and State]
- [3.3-Memory, Condensers and Prompt Construction]
- [3.4-Microagents and the .openhands Folder]
