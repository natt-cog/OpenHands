8-Memory and Context Condensation

# Memory and Context Condensation

OpenHands has three separate parts that together decide what the LLM "remembers" on each step:

| Concern | Component | Location |
|---|---|---|
| Retrieving extra context (repo instructions, runtime info, triggered microagents) and putting it into the event stream | `Memory` | `openhands/memory/memory.py` |
| Shrinking the event history before it is sent to the LLM | `Condenser` family + `View` | `openhands/memory/condenser/`, `openhands/memory/view.py` |
| Turning the (condensed) event list into LLM `Message`s | `ConversationMemory` | `openhands/memory/conversation_memory.py` |

`Memory` is an event-stream subscriber that answers `RecallAction`s. Condensers are owned by the agent (for example `CodeActAgent`). They turn `State.history` into a smaller `View`, or they emit a `CondensationAction` that records which events to forget. `ConversationMemory` is the agent-side formatter that converts events into chat messages. It also renders `RecallObservation`s into prompt text using the agent's `PromptManager`.

Microagents (the knowledge that `Memory` serves) are covered in depth in [Microagents](8.1-Microagents.md).

## Architecture overview

```mermaid
flowchart LR
    subgraph Controller["AgentController"]
        UM["User MessageAction"] --> RA["RecallAction (WORKSPACE_CONTEXT or KNOWLEDGE)"]
    end
    RA -->|"EventStream"| MEM["Memory.on_event()"]
    MEM -->|"RecallObservation / NullObservation (cause = RecallAction.id)"| ES[("EventStream")]
    ES --> HIST["State.history"]
    HIST --> VIEW["State.view = View.from_events()"]
    subgraph Agent["CodeActAgent.step()"]
        VIEW --> COND["Condenser.condensed_history(state)"]
        COND -->|"View"| CM["ConversationMemory.process_events()"]
        COND -->|"Condensation"| CA["return CondensationAction"]
        CM --> MSGS["list[Message]"]
    end
    CA --> ES
    MSGS --> LLM["LLM.completion()"]
```

## The `Memory` component

`Memory` (`openhands/memory/memory.py`) is created once per conversation. It is built by `create_memory()` in `openhands/core/setup.py` for headless/CLI runs, and by `AgentSession._create_memory()` in `openhands/server/session/agent_session.py` for the server. When constructed, it:

1. Subscribes to the stream as `EventStreamSubscriber.MEMORY` with callback `on_event`.
2. Loads the **global** microagents from `GLOBAL_MICROAGENTS_DIR` (the top-level `microagents/` folder next to the `openhands` package).
3. Loads the **user** microagents from `USER_MICROAGENTS_DIR = ~/.openhands/microagents`. It creates that folder if it is missing and logs a warning (not an error) if loading fails.

It keeps two dictionaries, `repo_microagents: dict[str, RepoMicroagent]` and `knowledge_microagents: dict[str, KnowledgeMicroagent]`. They are keyed by microagent name, so a later load with the same name replaces an earlier one.

After the runtime is connected, the session owner fills in more state:

| Method | Purpose |
|---|---|
| `load_user_workspace_microagents(list[BaseMicroagent])` | Adds microagents returned by `Runtime.get_microagents_from_selected_repo()` (repository and org-level). |
| `set_repository_info(repo_name, repo_directory, branch_name=None)` | Stores a `RepositoryInfo` (or `None` if both name and directory are empty). |
| `set_runtime_info(runtime, custom_secrets_descriptions, working_dir)` | Stores a `RuntimeInfo` with today's UTC date, `runtime.web_hosts`, `runtime.additional_agent_instructions`, secret descriptions and the working dir. |
| `set_conversation_instructions(str \| None)` | Stores `ConversationInstructions` (for example resolver or Slack instructions). |
| `get_microagent_mcp_tools()` | Returns the `MCPConfig` of every repo microagent that declares `mcp_tools`. `add_mcp_tools_to_agent()` in `openhands/mcp/utils.py` uses this (see [MCP Integration](13-MCP-Integration.md)). |
| `set_runtime_status(status, message)` | Reports errors (for example `RuntimeStatus.ERROR_MEMORY`) through the optional `status_callback`. |

`RepositoryInfo`, `RuntimeInfo` and `ConversationInstructions` are small dataclasses in `openhands/utils/prompt.py`.

### Recall handling

`on_event` runs `_on_event` synchronously on the current event loop. Only `RecallAction` is handled:

| `RecallAction.source` | `recall_type` | Handler | Result |
|---|---|---|---|
| `USER` | `RecallType.WORKSPACE_CONTEXT` | `_on_workspace_context_recall` | `RecallObservation` with repo/runtime/instructions plus triggered knowledge; `NullObservation('')` if there is nothing |
| `USER` or `AGENT` | `RecallType.KNOWLEDGE` | `_on_microagent_recall` | `RecallObservation(recall_type=KNOWLEDGE, microagent_knowledge=[...])`, or `NullObservation('')` |

In both cases the observation's `_cause` is set to the `RecallAction.id`. It is then added with `EventSource.ENVIRONMENT`. The controller had stored the recall as its `_pending_action`, and this matching observation lets the controller continue. If an exception is raised, the handler logs it and calls `set_runtime_status(RuntimeStatus.ERROR_MEMORY, ...)`.

`_on_workspace_context_recall` concatenates the `content` of **all** repo microagents (separated by blank lines) into `repo_instructions`. It runs keyword matching on the query and fills these `RecallObservation` fields: `repo_name`, `repo_directory`, `repo_branch`, `repo_instructions`, `runtime_hosts`, `additional_agent_instructions`, `microagent_knowledge`, `date`, `custom_secrets_descriptions`, `conversation_instructions`, `working_dir`.

`_find_microagent_knowledge(query)` calls `KnowledgeMicroagent.match_trigger()` for each knowledge microagent. It returns `MicroagentKnowledge(name, trigger, content)` items, which are defined in `openhands/events/observation/agent.py`.

### Recall sequence

The controller decides which recall type to use in `AgentController._handle_message_action` (`openhands/controller/agent_controller.py`). The first user message of the conversation produces `WORKSPACE_CONTEXT`. Every later user message produces `KNOWLEDGE`.

```mermaid
sequenceDiagram
    participant U as User
    participant C as AgentController
    participant ES as EventStream
    participant M as Memory
    participant A as Agent (CodeActAgent)
    U->>ES: MessageAction(source=USER)
    ES->>C: on_event
    C->>C: first user message? -> WORKSPACE_CONTEXT else KNOWLEDGE
    C->>ES: RecallAction(query=content, recall_type)
    Note over C: _pending_action = RecallAction
    ES->>M: on_event(RecallAction)
    M->>M: collect repo instructions / match triggers
    M->>ES: RecallObservation or NullObservation (cause = recall id)
    ES->>C: observation clears pending action
    C->>A: step(state)
    A->>A: ConversationMemory renders RecallObservation via PromptManager
```

## `View`: the condensed history

`View` (`openhands/memory/view.py`) is a Pydantic model with `events: list[Event]` and `unhandled_condensation_request: bool`. It supports `len()`, iteration, integer indexing and slicing (slices return `list[Event]`).

`View.from_events(events)` applies the condensation events that are already in the history:

1. It collects every ID in `CondensationAction.forgotten`. It also adds the ID of each `CondensationAction` and each `CondensationRequestAction`.
2. It drops those events.
3. It finds the **most recent** `CondensationAction` that has both `summary` and `summary_offset`. It inserts an `AgentCondensationObservation(content=summary)` at that offset.
4. It sets `unhandled_condensation_request=True` if a `CondensationRequestAction` appears after the last `CondensationAction`.

`State.view` (`openhands/controller/state/state.py`) caches the result. The cache key is `len(self.history)`, so the view is rebuilt only when the history grows. `_view` is removed when the state is pickled.

`CondensationAction` (`openhands/events/action/agent.py`) names the forgotten events in one of two ways. It uses either `forgotten_event_ids`, or a `forgotten_events_start_id`/`forgotten_events_end_id` range (all IDs in between). An optional `summary` and `summary_offset` must be set together. `__post_init__` checks these rules and raises `ValueError` if they are broken.

## Condensers

The base classes live in `openhands/memory/condenser/condenser.py`:

```mermaid
classDiagram
    class Condenser {
        <<abstract>>
        +condense(view) View|Condensation
        +condensed_history(state) View|Condensation
        +add_metadata(key, value)
        +write_metadata(state)
        +metadata_batch(state)
        +llm_metadata
        +register_config(config_type)$
        +from_config(config, llm_registry)$
    }
    class RollingCondenser {
        <<abstract>>
        +should_condense(view) bool
        +get_condensation(view) Condensation
        +condense(view)
    }
    class Condensation {
        +action: CondensationAction
    }
    Condenser <|-- RollingCondenser
    Condenser <|-- NoOpCondenser
    Condenser <|-- RecentEventsCondenser
    Condenser <|-- ObservationMaskingCondenser
    Condenser <|-- BrowserOutputCondenser
    Condenser <|-- CondenserPipeline
    RollingCondenser <|-- AmortizedForgettingCondenser
    RollingCondenser <|-- LLMSummarizingCondenser
    RollingCondenser <|-- LLMAttentionCondenser
    RollingCondenser <|-- StructuredSummaryCondenser
    RollingCondenser <|-- ConversationWindowCondenser
    Condenser ..> Condensation : returns
```

- `condense(view)` returns either a (possibly smaller) `View` or a `Condensation` that wraps a `CondensationAction`.
- `condensed_history(state)` sets `_llm_metadata` from `state.to_llm_metadata(model_name=..., agent_name='condenser')`. It then runs `condense(state.view)` inside `metadata_batch(state)`. Diagnostic metadata added with `add_metadata` is appended to `state.extra_data['condenser_meta']` (`CONDENSER_METADATA_KEY`). `get_condensation_metadata(state)` reads it back.
- `RollingCondenser.condense` returns `get_condensation(view)` when `should_condense(view)` is true. Otherwise it returns the view unchanged.
- **Registry:** each implementation calls `XCondenser.register_config(XCondenserConfig)` at import time, which fills `CONDENSER_REGISTRY`. `Condenser.from_config(config, llm_registry)` looks up `type(config)` in that registry and raises `ValueError('Unknown condenser config: ...')` if it is missing. `openhands/memory/condenser/__init__.py` imports `openhands.memory.condenser.impl` so that all built-ins are registered.

### Built-in condensers

| Class (`openhands/memory/condenser/impl/`) | Config `type` | Kind | Behaviour |
|---|---|---|---|
| `NoOpCondenser` | `noop` | stateless | Returns the view unchanged. |
| `RecentEventsCondenser` | `recent` | stateless | Keeps the first `keep_first` events plus the most recent events, up to `max_events` in total. |
| `ObservationMaskingCondenser` | `observation_masking` | stateless | Replaces every `Observation` outside the last `attention_window` events with `AgentCondensationObservation('<MASKED>')`. |
| `BrowserOutputCondenser` | `browser_output_masking` | stateless | Keeps the newest `attention_window` `BrowserOutputObservation`s. Older ones become `"Visited URL {url}\nContent omitted"`. |
| `AmortizedForgettingCondenser` | `amortized` | rolling | When `len(view) > max_size`, keeps `keep_first` head events plus a tail, so the result is `max_size // 2` events. Emits a range `CondensationAction`. |
| `LLMSummarizingCondenser` | `llm` | rolling | Same trigger. It sends the forgotten events (each truncated to `max_event_length`) and the previous summary to an LLM. The prompt asks for USER_CONTEXT, TASK_TRACKING, COMPLETED, PENDING, CODE_STATE, etc. Emits a range `CondensationAction` with `summary` and `summary_offset=keep_first`. |
| `StructuredSummaryCondenser` | `structured` | rolling | Like `llm`, but forces a `create_state_summary` tool call. The arguments are the fields of `StateSummary` (`user_context`, `completed_tasks`, `pending_tasks`, `files_modified`, `branch_name`, `pr_status`, ...). Its constructor raises `ValueError` if `llm.is_function_calling_active()` is false. |
| `LLMAttentionCondenser` | `llm_attention` | rolling | Asks the LLM to rank event IDs by importance using a JSON-schema `response_format` (`ImportantEventSelection`). Keeps the top IDs, filling with recent events if too few come back, and forgets the rest by explicit ID. It requires `litellm.supports_response_schema` for the model. |
| `ConversationWindowCondenser` | `conversation_window` | rolling | Condenses only when `view.unhandled_condensation_request` is true. It always keeps the system message, the first user message, and that message's `RecallAction`/`RecallObservation`. Of the remaining events it keeps about half (the newest), and skips leading observations that would be dangling. |
| `CondenserPipeline` | `pipeline` | composite | Runs `condensers` in order and passes each output view to the next. It stops at the first `Condensation`. Its `metadata_batch` override writes metadata for every stage. |

The rolling LLM condensers check that `keep_first < max_size // 2`, `keep_first >= 0` and `max_size >= 1`. `from_config` for `llm` and `llm_attention` copies the LLM config and sets `caching_prompt = False`, then calls `llm_registry.get_llm('condenser', llm_config)`. That condenser LLM's usage is part of the conversation's combined metrics, which `AgentController` reports. See [Function Calling Retries and Metrics](7.1-Function-Calling-Retries-and-Metrics.md).

### How the agent uses a condenser

`CodeActAgent.__init__` (`openhands/agenthub/codeact_agent/codeact_agent.py`) builds `self.condenser = Condenser.from_config(self.config.condenser, llm_registry)`. `ReadOnlyAgent` and `LocAgent` subclass `CodeActAgent` and inherit this. In `step()`:

```mermaid
sequenceDiagram
    participant C as AgentController
    participant A as CodeActAgent
    participant K as Condenser
    participant S as State
    participant ES as EventStream
    C->>A: step(state)
    A->>K: condensed_history(state)
    K->>S: state.view (View.from_events(history))
    alt should condense
        K-->>A: Condensation(action)
        A-->>C: CondensationAction
        C->>ES: add CondensationAction
        Note over C,A: next step rebuilds View without forgotten events (+ summary)
    else
        K-->>A: View(events)
        A->>A: ConversationMemory.process_events(events, ...)
        A->>A: LLM completion
    end
```

`CondensationAction` and `CondensationRequestAction` both make the agent step again: `AgentController.should_step()` returns true for them.

### Context-window overflow and explicit requests

There are two ways to get a `CondensationRequestAction` into the history:

1. **Automatic.** In `AgentController._step`, if the LLM call raises `ContextWindowExceededError`, the controller adds `CondensationRequestAction()` with `EventSource.AGENT` and returns. It also does this for a `BadRequestError`/`OpenAIError` whose message matches one of several known "context length" strings. This only happens when `agent.enable_history_truncation` is true. Otherwise the controller raises `LLMContextWindowExceedError`.
2. **Agent tool.** When `agent.enable_condensation_request` is true, CodeAct exposes the `request_condensation` tool (`CondensationRequestTool` in `openhands/agenthub/codeact_agent/tools/condensation_request.py`). The tool maps to `CondensationRequestAction`.

A request only has an effect if the configured condenser reacts to `unhandled_condensation_request`. `ConversationWindowCondenser` does. For this reason the default `AgentConfig.condenser` is `ConversationWindowCondenserConfig()` and not `noop`: the code comment says a NoOp condenser would leave requests unhandled forever.

```mermaid
stateDiagram-v2
    [*] --> Normal
    Normal --> Overflow: "LLM raises context-window error"
    Overflow --> Requested: "enable_history_truncation = true / add CondensationRequestAction"
    Overflow --> Error: "enable_history_truncation = false / LLMContextWindowExceedError"
    Requested --> Condensed: "condenser sees unhandled_condensation_request / CondensationAction"
    Condensed --> Normal: "View.from_events drops forgotten events"
    Error --> [*]
```

## Configuration

### Choosing a condenser

| Source | Behaviour |
|---|---|
| `AgentConfig.condenser` (`openhands/core/config/agent_config.py`) | Default `ConversationWindowCondenserConfig()`. |
| `[condenser]` TOML section | Parsed by `condenser_config_from_toml_section()` and assigned to the default agent config in `load_from_toml` (`openhands/core/config/utils.py`). `type` defaults to `noop`. For `llm`/`llm_attention`, `llm_config` may be the name of an `[llm.<name>]` section; if that name is missing it falls back to the `llm` config. If the section is invalid, it logs a warning and uses `NoOpCondenserConfig`. |
| `OpenHandsConfig.enable_default_condenser` (default `True`) | If there is no `[condenser]` section, `load_from_toml` sets `LLMSummarizingCondenserConfig(llm_config=cfg.get_llm_config())`. |
| Server `Settings.enable_default_condenser` (default `True`) / `Settings.condenser_max_size` | `Session.initialize_agent` (`openhands/server/session/session.py`) installs a `CondenserPipelineConfig` that chains `ConversationWindowCondenserConfig()`, `BrowserOutputCondenserConfig(attention_window=2)` and `LLMSummarizingCondenserConfig(llm_config=<agent llm>, keep_first=4, max_size=condenser_max_size or 120)`. |
| `get_condenser_config_arg(name, toml_file)` | Loads a named `[condenser.<name>]` group, for example for evaluation scripts, and resolves string `llm_config` for `llm`, `llm_attention` and `structured`. |
| CLI settings | `openhands/cli/settings.py` toggles `enable_default_condenser` ("memory condensation"). |

Example:

```toml
[llm.condenser]
model = "gpt-4o-mini"

[condenser]
type = "llm"
llm_config = "condenser"
keep_first = 1
max_size = 100
```

### Condenser config fields (`openhands/core/config/condenser_config.py`)

All config models use `extra='forbid'` except `BrowserOutputCondenserConfig`.

| Config class | `type` | Fields (default) |
|---|---|---|
| `NoOpCondenserConfig` | `noop` | — |
| `ObservationMaskingCondenserConfig` | `observation_masking` | `attention_window` (100, ≥1) |
| `BrowserOutputCondenserConfig` | `browser_output_masking` | `attention_window` (1, ≥1) |
| `RecentEventsCondenserConfig` | `recent` | `keep_first` (1), `max_events` (100) |
| `LLMSummarizingCondenserConfig` | `llm` | `llm_config` (required), `keep_first` (1), `max_size` (100, ≥2), `max_event_length` (10000) |
| `AmortizedForgettingCondenserConfig` | `amortized` | `max_size` (100), `keep_first` (1) |
| `LLMAttentionCondenserConfig` | `llm_attention` | `llm_config` (required), `max_size` (100), `keep_first` (1) |
| `StructuredSummaryCondenserConfig` | `structured` | `llm_config` (required), `keep_first` (1), `max_size` (100), `max_event_length` (10000) |
| `CondenserPipelineConfig` | `pipeline` | `condensers: list[CondenserConfig]` |
| `ConversationWindowCondenserConfig` | `conversation_window` | — (its docstring says it is not supported by TOML/env configuration) |

### Agent options that affect memory

| `AgentConfig` field | Default | Effect |
|---|---|---|
| `enable_prompt_extensions` | `True` | If false, `ConversationMemory` drops `RecallObservation`s from the prompt. |
| `disabled_microagents` | `[]` | Names of microagents that are filtered out when recall observations are rendered. |
| `enable_history_truncation` | `True` | Turns context-window errors into `CondensationRequestAction`. |
| `enable_condensation_request` | `False` | Exposes the `request_condensation` tool. |
| `condenser` | `ConversationWindowCondenserConfig()` | Condenser strategy. |

`LLMConfig.max_message_chars` is passed to `ConversationMemory.process_events` as `max_message_chars` to truncate observation text. See [LLM Agent and Sandbox Configuration](3.1-LLM-Agent-and-Sandbox-Configuration.md).

## `ConversationMemory`: events to messages

`ConversationMemory(config: AgentConfig, prompt_manager: PromptManager)` is created by `CodeActAgent`. `process_events(condensed_history, initial_user_action, max_message_chars=None, vision_is_active=False)`:

1. `_ensure_system_message` inserts a `SystemMessageAction` if none exists (legacy histories). `_ensure_initial_user_message` makes sure index 1 is the initial user `MessageAction`.
2. It iterates events through `_process_action` and `_process_observation`. In function-calling mode, an assistant tool-call message is held in `pending_tool_call_action_messages` until every tool call has a matching tool result in `tool_call_id_to_message`. Then they are emitted together.
3. `_filter_unmatched_tool_calls` removes tool messages without a matching assistant tool call, and the reverse.
4. `_apply_user_message_formatting` adds `\n\n` before the text of a user message that directly follows another user message.

Observation text is truncated with `truncate_content(..., max_message_chars)`. Image content is included only when `vision_is_active` and the URLs are valid. `AgentCondensationObservation` (the summary or mask placeholders) becomes a plain `user` message.

**RecallObservation rendering** (only when `enable_prompt_extensions`):

- `WORKSPACE_CONTEXT`: it rebuilds `RepositoryInfo`/`RuntimeInfo`/`ConversationInstructions` and calls `prompt_manager.build_workspace_context(...)`, which renders `additional_info.j2`. Then it calls `prompt_manager.build_microagent_info(triggered_agents=...)`, which renders `microagent_info.j2`, for non-disabled knowledge.
- `KNOWLEDGE`: `_filter_agents_in_microagent_obs` drops microagents that already appeared in an earlier `RecallObservation`, so the same knowledge is not injected twice. Disabled microagents are removed, and the rest go through `build_microagent_info`.

`apply_prompt_caching(messages)` marks the system message and the last `user`/`tool` message as `cache_prompt`. `CodeActAgent._get_messages` calls it when `llm.is_caching_prompt_active()`.

## Extension points

- **New condenser**: subclass `Condenser` (or `RollingCondenser` for "check, then emit a `CondensationAction`" strategies). Add a Pydantic config with a unique `type` literal, implement `from_config(config, llm_registry)`, and call `MyCondenser.register_config(MyConfig)`. To make it selectable from TOML, also add the config to the `CondenserConfig` union and the `create_condenser_config` mapping.
- **Pipelines**: compose existing condensers with `CondenserPipelineConfig` instead of writing new code.
- **Extra recall data**: `Memory` handles `RecallAction`s. Its inputs (`set_runtime_info`, `set_conversation_instructions`, `load_user_workspace_microagents`) are the supported ways to add context. See [Microagents](8.1-Microagents.md) and [Extension Points](20-Extension-Points.md).

Related pages: [Agent Controller](4-Agent-Controller.md), [State Management and Stuck Detection](4.1-State-Management-and-Stuck-Detection.md), [Actions and Observations](5.1-Actions-and-Observations.md), [CodeAct Agent](6.1-CodeAct-Agent.md), [Configuration System](3-Configuration-System.md).

## Key source files

| File | Contents |
|---|---|
| `openhands/memory/memory.py` | `Memory`, `GLOBAL_MICROAGENTS_DIR`, `USER_MICROAGENTS_DIR` |
| `openhands/memory/view.py` | `View`, `View.from_events` |
| `openhands/memory/conversation_memory.py` | `ConversationMemory` |
| `openhands/memory/condenser/condenser.py` | `Condenser`, `RollingCondenser`, `Condensation`, `CONDENSER_REGISTRY`, `get_condensation_metadata` |
| `openhands/memory/condenser/impl/*.py` | Built-in condenser implementations |
| `openhands/core/config/condenser_config.py` | Condenser config models and TOML parsing |
| `openhands/events/action/agent.py` | `RecallAction`, `CondensationAction`, `CondensationRequestAction` |
| `openhands/events/observation/agent.py` | `RecallObservation`, `MicroagentKnowledge`, `AgentCondensationObservation` |
| `openhands/controller/agent_controller.py` | Recall dispatch, context-window handling |
| `openhands/server/session/session.py` | Default server condenser pipeline |
| `openhands/utils/prompt.py` | `PromptManager.build_workspace_context`, `build_microagent_info`, info dataclasses |
