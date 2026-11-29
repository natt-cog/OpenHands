7-Memory and Context Management

# Memory and Context Management

The `openhands/memory/` package owns everything that decides **what the LLM gets to see**. The event stream records every action and observation for the whole conversation. The memory layer turns that history into a context window that fits the model and carries the right knowledge. It has three jobs:

1. **Knowledge retrieval (`Memory`)**: a subscriber on the event stream. It answers `RecallAction`s with `RecallObservation`s that hold workspace context (repository, runtime, instructions) and microagent knowledge.
2. **History reduction (`View` + condensers)**: computes a linear `View` of the history that respects earlier condensation events, and decides when to forget or summarize old events.
3. **Prompt construction (`ConversationMemory`)**: converts the condensed list of events into a list of LLM `Message`s, with tool-call pairing and prompt caching.

Subpages:

- [Conversation Memory](7.1-Conversation-Memory.md): `ConversationMemory`, events to messages.
- [Condensers](7.2-Condensers.md): every `Condenser` implementation and the condensation flow.
- [Microagents](7.3-Microagents.md): the knowledge files that `Memory` injects.

## Key files

| File | Main symbols | Role |
|---|---|---|
| `openhands/memory/memory.py` | `Memory`, `GLOBAL_MICROAGENTS_DIR`, `USER_MICROAGENTS_DIR` | Event-stream subscriber that answers `RecallAction` with workspace context and triggered microagent knowledge |
| `openhands/memory/view.py` | `View` | Linear, condensation-aware view of the history (`View.from_events`) |
| `openhands/memory/conversation_memory.py` | `ConversationMemory` | Turns events into `Message`s and applies prompt caching |
| `openhands/memory/condenser/condenser.py` | `Condenser`, `RollingCondenser`, `Condensation`, `CONDENSER_REGISTRY` | Condenser framework |
| `openhands/memory/condenser/impl/*.py` | `NoOpCondenser`, `LLMSummarizingCondenser`, ... | Concrete condensers |
| `openhands/memory/README.md` | n/a | Older design notes. They describe an earlier summarization design, not the current code |
| `openhands/events/action/agent.py` | `RecallAction`, `CondensationAction`, `CondensationRequestAction` | Actions that the memory layer consumes |
| `openhands/events/observation/agent.py` | `RecallObservation`, `MicroagentKnowledge`, `AgentCondensationObservation` | Observations that the memory layer produces |
| `openhands/utils/prompt.py` | `PromptManager`, `RepositoryInfo`, `RuntimeInfo`, `ConversationInstructions` | Templates that render recall data into prompt text |

## Architecture

```mermaid
flowchart LR
    subgraph Controller
        AC["AgentController"]
    end
    subgraph EventStream
        ES[("EventStream")]
    end
    subgraph MemoryPkg["openhands/memory"]
        MEM["Memory"]
        VIEW["View.from_events"]
        COND["Condenser"]
        CM["ConversationMemory"]
    end
    subgraph Agent
        CA["CodeActAgent.step()"]
    end
    LLM["LLM.completion()"]

    AC -- "RecallAction" --> ES
    ES -- "on_event" --> MEM
    MEM -- "RecallObservation" --> ES
    ES -- "state.history" --> VIEW
    VIEW -- "state.view" --> COND
    COND -- "View or Condensation" --> CA
    CA -- "condensed events" --> CM
    CM -- "list of Message" --> LLM
```

## The `Memory` class

`Memory` (`openhands/memory/memory.py`) is created once per conversation. In the server, `AgentSession._create_memory` does this in `openhands/server/session/agent_session.py`. In headless and CLI modes, `create_memory` in `openhands/core/setup.py` does it. The constructor:

- Subscribes to the event stream as `EventStreamSubscriber.MEMORY` with callback `on_event`.
- Creates two registries: `repo_microagents: dict[str, RepoMicroagent]` and `knowledge_microagents: dict[str, KnowledgeMicroagent]`. Task microagents are stored with the knowledge microagents.
- Calls `_load_global_microagents()` to load the public microagents from `GLOBAL_MICROAGENTS_DIR`, which is the top-level `microagents/` directory next to the `openhands` package.
- Calls `_load_user_microagents()` to load from `USER_MICROAGENTS_DIR = ~/.openhands/microagents`. It creates that directory if needed and only logs a warning on failure.

After construction, the session fills in more context:

| Method | Called by | Effect |
|---|---|---|
| `set_runtime_info(runtime, custom_secrets_descriptions, working_dir)` | `AgentSession._create_memory`, `create_memory` | Stores a `RuntimeInfo`: `runtime.web_hosts`, `runtime.additional_agent_instructions`, today's UTC date, custom secret descriptions, working dir |
| `set_conversation_instructions(text)` | `AgentSession._create_memory`, `create_memory` | Stores `ConversationInstructions`, for example resolver or Slack instructions |
| `load_user_workspace_microagents(list)` | after `runtime.get_microagents_from_selected_repo(...)` | Adds microagents from the cloned repository (`.openhands/microagents/`, `.cursorrules`, `AGENTS.md`, org-level repositories) to the registries |
| `set_repository_info(repo_name, repo_directory, branch_name)` | when a repository is selected | Stores `RepositoryInfo` |
| `get_microagent_mcp_tools()` | `add_mcp_tools_to_agent` in `openhands/mcp/utils.py` | Returns the `MCPConfig` entries declared by repo microagents (see [MCP Integration](9-MCP-Integration.md)) |

Later loads overwrite earlier ones by name in the registry dicts. The order is global, then user, then workspace. A repository microagent with the same name as a global one therefore replaces it.

### RecallAction handling

The `AgentController` creates `RecallAction`s in `_handle_message_action` (`openhands/controller/agent_controller.py`). For each user `MessageAction` it:

1. Checks whether this is the first user message for this agent (`_first_user_message()`).
2. Creates `RecallAction(query=action.content, recall_type=...)`. The type is `RecallType.WORKSPACE_CONTEXT` for the first message and `RecallType.KNOWLEDGE` for later ones.
3. Sets it as `_pending_action` and adds it to the stream with `EventSource.USER`.

While `_pending_action` is set, the controller does not step the agent. The step resumes when an observation arrives whose `cause` equals the recall action id.

`Memory._on_event` dispatches as follows:

```mermaid
flowchart TD
    E["event"] --> R{"RecallAction?"}
    R -- no --> X["ignore"]
    R -- yes --> W{"source USER and WORKSPACE_CONTEXT?"}
    W -- yes --> WC["_on_workspace_context_recall"]
    W -- no --> K{"source USER or AGENT and KNOWLEDGE?"}
    K -- yes --> MR["_on_microagent_recall"]
    K -- no --> X
    WC --> N1{"result None?"}
    MR --> N2{"result None?"}
    N1 -- yes --> NULL1["NullObservation"]
    N1 -- no --> OBS1["RecallObservation"]
    N2 -- yes --> NULL2["NullObservation"]
    N2 -- no --> OBS2["RecallObservation"]
    NULL1 & OBS1 & NULL2 & OBS2 --> SET["obs._cause = event.id"]
    SET --> ADD["add_event(obs, ENVIRONMENT)"]
```

Setting `_cause` is required. Without it, the controller would wait for the recall forever. The controller also treats a `NullObservation` with `cause > 0` as a trigger to step (`should_step`). If an exception occurs, `set_runtime_status(RuntimeStatus.ERROR_MEMORY, ...)` reports it to the client through `status_callback`.

#### Workspace context recall

`_on_workspace_context_recall` builds one `RecallObservation(recall_type=WORKSPACE_CONTEXT)` containing:

| Field | Source |
|---|---|
| `repo_name`, `repo_directory`, `repo_branch` | `self.repository_info` |
| `repo_instructions` | Content of **all** `RepoMicroagent`s, joined with blank lines |
| `runtime_hosts`, `additional_agent_instructions`, `date`, `custom_secrets_descriptions`, `working_dir` | `self.runtime_info` |
| `conversation_instructions` | `self.conversation_instructions.content` |
| `microagent_knowledge` | `_find_microagent_knowledge(event.query)`: knowledge microagents triggered by the first message |

If none of these exist, the method returns `None` and a `NullObservation` is emitted.

#### Knowledge recall

`_on_microagent_recall` runs for later user or agent messages. It calls `_find_microagent_knowledge(query)`, which loops over `knowledge_microagents` and calls `KnowledgeMicroagent.match_trigger(query)`. That is a case-insensitive substring match that returns the first matching trigger. Each match becomes a `MicroagentKnowledge(name, trigger, content)`. If there are matches, the method returns a `RecallObservation(recall_type=KNOWLEDGE)`.

### How recall data reaches the prompt

`Memory` produces structured data only. `ConversationMemory._process_observation` renders it with `PromptManager.build_workspace_context` (template `additional_info.j2`) and `PromptManager.build_microagent_info` (template `microagent_info.j2`, which wraps each item in `<EXTRA_INFO>`). It also removes duplicates: a microagent already injected by an earlier `RecallObservation` is not repeated. Names in `AgentConfig.disabled_microagents` are filtered out. If `AgentConfig.enable_prompt_extensions` is false, recall observations are dropped entirely. See [Conversation Memory](7.1-Conversation-Memory.md).

## The `View` class

`View` (`openhands/memory/view.py`) is a Pydantic model with `events: list[Event]` and `unhandled_condensation_request: bool`. It supports `len()`, iteration, and int or slice indexing, so condensers can treat it like a list.

`View.from_events(events)` is the only place where condensation semantics are applied to raw history:

1. Collects all ids in `CondensationAction.forgotten` (explicit ids or a start/end range). It also adds the id of every `CondensationAction` and `CondensationRequestAction`.
2. Keeps the events whose id is not in that set.
3. Finds the **most recent** `CondensationAction` with both `summary` and `summary_offset` set. It then inserts `AgentCondensationObservation(content=summary)` at that offset.
4. Sets `unhandled_condensation_request=True` if a `CondensationRequestAction` appears after the last `CondensationAction`.

`State.view` (`openhands/controller/state/state.py`) caches the result. The cache key is `len(self.history)`, so the view is rebuilt only when the history grows.

## Per-step data flow

```mermaid
sequenceDiagram
    participant C as AgentController
    participant A as CodeActAgent
    participant S as State
    participant K as Condenser
    participant CM as ConversationMemory
    participant L as LLM

    C->>A: step(state)
    A->>K: condensed_history(state)
    K->>S: state.view
    S-->>K: View.from_events(history)
    alt condensation needed
        K-->>A: Condensation(action)
        A-->>C: CondensationAction
        C->>C: add to EventStream, step again
    else view is fine
        K-->>A: View(events)
        A->>CM: process_events(events, initial_user_msg)
        CM-->>A: list of Message
        A->>CM: apply_prompt_caching (if enabled)
        A->>L: completion(messages, tools)
    end
```

## Configuration knobs

| Key (`AgentConfig`, `openhands/core/config/agent_config.py`) | Default | Effect on memory |
|---|---|---|
| `condenser` | `ConversationWindowCondenserConfig()` | Which condenser the agent uses (see [Condensers](7.2-Condensers.md)) |
| `enable_condensation_request` | `False` | Adds the `request_condensation` tool to CodeAct |
| `enable_history_truncation` | `True` | On a context-window error, the controller emits `CondensationRequestAction` instead of raising `LLMContextWindowExceedError` |
| `enable_prompt_extensions` | `True` | If false, `RecallObservation`s are not rendered into the prompt |
| `disabled_microagents` | `[]` | Microagent names excluded from rendering |
| `enable_som_visual_browsing` | `True` | Adds set-of-marks screenshots to browser observations |

App-level settings: `OpenHandsConfig.enable_default_condenser` (default `True`) and the `[condenser]` TOML section. The web session can also apply a default `CondenserPipelineConfig` (`openhands/server/session/session.py`). LLM-level settings: `LLMConfig.max_message_chars` (observation truncation) and `caching_prompt` (prompt caching).

## Extension points

- **New condenser**: subclass `Condenser` or `RollingCondenser`, add a Pydantic config with a `type` literal, call `YourCondenser.register_config(YourConfig)`, and add the config to the `CondenserConfig` union and to `create_condenser_config`.
- **New knowledge source**: put `.md` microagents in `microagents/`, `~/.openhands/microagents/`, or a repository's `.openhands/microagents/` (see [Microagents](7.3-Microagents.md)).
- **Custom recall behavior**: `Memory` handles any `RecallAction`. Agents other than the controller may emit `RecallAction(recall_type=KNOWLEDGE)` with `EventSource.AGENT`.

Related pages: [Core Agent Loop](2.1-Core-Agent-Loop.md), [Agent Controller](4-Agent-Controller.md), [Event Stream and Storage](3.3-Event-Stream-and-Storage.md), [CodeAct Agent](5.1-CodeAct-Agent.md).
