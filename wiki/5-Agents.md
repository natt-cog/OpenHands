5-Agents

# Agents

## Purpose

An *agent* in OpenHands is the decision-making component of the core loop: given the current `State` (history of events, iteration counters, inputs), it decides the next `Action`. Agents never execute anything themselves. They return an `Action` to the [Agent Controller](4-Agent-Controller.md), which publishes it on the [Event Stream](3.3-Event-Stream-and-Storage.md); the [Runtime](8-Runtime.md) executes it and produces an `Observation`, which then appears in the next `State` the agent sees.

All concrete agents live in the `openhands/agenthub/` package. The abstract base class lives in `openhands/controller/agent.py`. Prompt templating is provided by `openhands/utils/prompt.py` (`PromptManager`).

Sub-pages:

- [CodeAct Agent](5.1-CodeAct-Agent.md) - the default, general-purpose function-calling agent.
- [Browsing Agents](5.2-Browsing-Agents.md) - `BrowsingAgent` and `VisualBrowsingAgent` (BrowserGym based).
- [ReadOnly, Loc and Dummy Agents](5.3-ReadOnly,-Loc-and-Dummy-Agents.md) - specialised CodeAct subclasses and a deterministic test agent.

## Key files

| File | Role |
|------|------|
| `openhands/controller/agent.py` | `Agent` ABC: registry (`register`, `get_cls`, `list_agents`), `step()` contract, `get_system_message()`, `set_mcp_tools()` |
| `openhands/agenthub/__init__.py` | Imports every built-in agent sub-package so that their `Agent.register(...)` calls run |
| `openhands/agenthub/<agent>/__init__.py` | Calls `Agent.register('<Name>', <Class>)` |
| `openhands/agenthub/README.md` | Contributor notes on the agent interface and delegation terminology |
| `openhands/utils/prompt.py` | `PromptManager`, plus the `RuntimeInfo`, `RepositoryInfo`, `ConversationInstructions` dataclasses used by templates |
| `openhands/core/config/agent_config.py` | `AgentConfig`, the per-agent configuration model (tool toggles, condenser, routing, prompt filename, classpath) |
| `openhands/core/config/utils.py` | `register_custom_agents()` for agents loaded via `classpath` |

## Built-in agents

| Registered name | Class | Module | Base | LLM? | Sandbox plugins |
|---|---|---|---|---|---|
| `CodeActAgent` | `CodeActAgent` | `openhands/agenthub/codeact_agent/codeact_agent.py` | `Agent` | yes (function calling) | `AgentSkillsRequirement`, `JupyterRequirement` |
| `BrowsingAgent` | `BrowsingAgent` | `openhands/agenthub/browsing_agent/browsing_agent.py` | `Agent` | yes (text prompt + parser) | none |
| `VisualBrowsingAgent` | `VisualBrowsingAgent` | `openhands/agenthub/visualbrowsing_agent/visualbrowsing_agent.py` | `Agent` | yes (vision prompt + parser) | none |
| `ReadOnlyAgent` | `ReadOnlyAgent` | `openhands/agenthub/readonly_agent/readonly_agent.py` | `CodeActAgent` | yes | inherited from CodeAct |
| `LocAgent` | `LocAgent` | `openhands/agenthub/loc_agent/loc_agent.py` | `CodeActAgent` | yes | inherited from CodeAct |
| `DummyAgent` | `DummyAgent` | `openhands/agenthub/dummy_agent/agent.py` | `Agent` | no (scripted) | none |

The default agent is `CodeActAgent` (`OH_DEFAULT_AGENT = 'CodeActAgent'` in `openhands/core/config/config_utils.py`, used as the default of `OpenHandsConfig.default_agent`).

```mermaid
classDiagram
    class Agent {
        <<abstract>>
        +DEPRECATED: bool
        +sandbox_plugins: list
        +config_model: type
        +llm: LLM
        +llm_registry: LLMRegistry
        +config: AgentConfig
        +mcp_tools: dict
        +tools: list
        +step(state) Action
        +reset()
        +get_system_message() SystemMessageAction
        +set_mcp_tools(mcp_tools)
        +register(name, cls)$
        +get_cls(name)$
        +list_agents()$
    }
    class CodeActAgent
    class ReadOnlyAgent
    class LocAgent
    class BrowsingAgent
    class VisualBrowsingAgent
    class DummyAgent
    Agent <|-- CodeActAgent
    CodeActAgent <|-- ReadOnlyAgent
    CodeActAgent <|-- LocAgent
    Agent <|-- BrowsingAgent
    Agent <|-- VisualBrowsingAgent
    Agent <|-- DummyAgent
```

## Registration

`Agent` keeps a class-level dictionary `_registry: dict[str, type[Agent]]`.

- `Agent.register(name, agent_cls)` adds an entry and raises `AgentAlreadyRegisteredError` if the name exists.
- `Agent.get_cls(name)` returns the class or raises `AgentNotRegisteredError`.
- `Agent.list_agents()` returns all names (raises `AgentNotRegisteredError` if the registry is empty).

Registration is a side effect of importing a sub-package. For example `openhands/agenthub/codeact_agent/__init__.py` is:

```python
Agent.register('CodeActAgent', CodeActAgent)
```

`openhands/agenthub/__init__.py` imports all six sub-packages (`browsing_agent`, `codeact_agent`, `dummy_agent`, `loc_agent`, `readonly_agent`, `visualbrowsing_agent`). Every entry point therefore does `import openhands.agenthub  # noqa F401` to populate the registry: `openhands/core/main.py`, `openhands/server/app.py`, and `openhands/cli/main.py`.

The list of registered names is exposed over HTTP by `GET /api/agents` (`openhands/server/routes/public.py`, returns `sorted(Agent.list_agents())`) and in the CLI settings flow (`openhands/cli/settings.py`).

### Custom agents via `classpath`

`AgentConfig.classpath` lets a config section point to an agent class outside `openhands/agenthub`. `register_custom_agents(config)` in `openhands/core/config/utils.py` iterates `config.agents`, and for every entry with a `classpath` loads it with `get_impl(Agent, classpath)` and calls `Agent.register(agent_name, agent_cls)`. `AgentConfig.from_toml_section()` also uses the classpath (or `Agent.get_cls(name)` for built-ins) to validate the section with the agent's own `config_model`, so a custom agent can declare an `AgentConfig` subclass.

```toml
[agent]
enable_prompt_extensions = false

[agent.MyAgent]
classpath = "my_package.my_module.MyAgent"
```

## How an agent is selected and constructed

```mermaid
sequenceDiagram
    participant Entry as Entry point
    participant Cfg as OpenHandsConfig
    participant Reg as Agent._registry
    participant LR as LLMRegistry
    participant A as Agent subclass
    Entry->>Cfg: default_agent / session settings.agent
    Entry->>Reg: Agent.get_cls(name)
    Reg-->>Entry: agent class
    Entry->>Cfg: get_agent_config(name)
    Entry->>A: agent_cls(config, llm_registry)
    A->>LR: get_llm_from_agent_config('agent', config)
    LR-->>A: LLM
```

- **Headless / CLI** (`openhands/core/setup.py`): `create_agent(config, llm_registry)` does `Agent.get_cls(config.default_agent)`, gets `config.get_agent_config(config.default_agent)` and instantiates the class. `create_runtime()` uses `agent_cls.sandbox_plugins` to decide which plugins to install in the sandbox.
- **Server** (`openhands/server/session/session.py`): `Session.initialize_agent()` picks the agent name from the user's settings, adjusts `agent_config` (for example sets a default condenser pipeline), and does `Agent.get_cls(agent_cls)(agent_config, self.llm_registry)`. The nested Docker conversation manager (`openhands/server/conversation_manager/docker_nested_conversation_manager.py`) does the same.
- **Delegation** (`openhands/controller/agent_controller.py`, `start_delegate()`): on an `AgentDelegateAction`, the controller looks up `Agent.get_cls(action.agent)`, picks `self.agent_configs.get(action.agent, self.agent.config)`, and constructs the delegate with the parent's `llm_registry`. See [Agent Delegation](4.3-Agent-Delegation.md).

`OpenHandsConfig.get_agent_config(name)` returns the `[agent.<name>]` section if present, otherwise the default `[agent]` section.

## The `Agent` base class

Constructor (`Agent.__init__(config, llm_registry)`):

| Attribute | Meaning |
|---|---|
| `self.llm` | `llm_registry.get_llm_from_agent_config('agent', config)` - an [LLM](6-LLM-Layer.md) registered under service id `agent` |
| `self.llm_registry` | The [LLM Registry](6.1-LLM-Registry-and-Metrics.md), used for routers, condensers and delegates |
| `self.config` | The `AgentConfig` |
| `self._complete` | Completion flag returned by the `complete` property; cleared by `reset()` |
| `self._prompt_manager` | Lazily created by subclasses; accessed via the `prompt_manager` property (raises if unset) |
| `self.mcp_tools` | `dict[str, ChatCompletionToolParam]` of MCP tools by name |
| `self.tools` | List of tool schemas sent to the LLM |

Class attributes:

| Attribute | Meaning |
|---|---|
| `DEPRECATED` | Flag for deprecated agents (default `False`) |
| `sandbox_plugins: list[PluginRequirement]` | Plugins the runtime must install (see [Runtime Plugins](8.5-Runtime-Plugins.md)) |
| `config_model: type[AgentConfig]` | Pydantic model used to validate this agent's config section |

### The `step()` contract

```python
@abstractmethod
def step(self, state: 'State') -> 'Action':
```

- Called synchronously by `AgentController._step()` (`self.agent.step(self.state)`).
- Must return exactly one `Action`. Returning `None` causes the controller to raise `LLMNoActionError`.
- Agents may produce several actions from one LLM response; `CodeActAgent` queues them in `pending_actions` and returns them one per `step()` call.
- Agents read history from `state.history` or from `state.view` (the condensed view), the latest user intent via `state.get_current_user_intent()` / `state.get_last_user_message()`, delegate inputs via `state.inputs`, and iteration counters via `state.iteration_flag`. See [State and State Tracking](4.1-State-and-State-Tracking.md).
- Errors the controller converts into an `ErrorObservation` (so the agent can retry on the next step): `LLMMalformedActionError`, `LLMNoActionError`, `LLMResponseError`, `FunctionCallValidationError`, `FunctionCallNotExistsError`. Context-window errors are turned into a `CondensationRequestAction` when `AgentConfig.enable_history_truncation` is true.
- A step may return a `CondensationAction` instead of a "real" action; the controller then asks the agent to step again.

Typical return types: `CmdRunAction`, `IPythonRunCellAction`, `FileReadAction`, `FileEditAction`, `BrowseInteractiveAction`, `MCPAction`, `AgentDelegateAction`, `AgentThinkAction`, `TaskTrackingAction`, `MessageAction`, `AgentFinishAction`, `AgentRejectAction`, `CondensationAction`, `CondensationRequestAction`. See [Actions](3.1-Actions.md).

### `reset()`

Clears `_complete` only (not LLM metrics). Subclasses extend it, e.g. `CodeActAgent.reset()` clears `pending_actions`; browsing agents reset `error_accumulator`.

### `get_system_message()`

Renders `self.prompt_manager.get_system_message(cli_mode=self.config.cli_mode)`, wraps it with `self.tools` in a `SystemMessageAction(content=..., tools=..., agent_class=self.name)` whose source is `EventSource.AGENT`. Returns `None` if there is no prompt manager or rendering fails.

The controller calls this once per controller (including delegates) in `AgentController` initialization (`openhands/controller/agent_controller.py`, around the "Add the system message to the event stream" block) and adds it to the event stream if no `SystemMessageAction` exists yet. Agents without a prompt manager (`BrowsingAgent`, `VisualBrowsingAgent`, `DummyAgent`) produce no system message event; they build their prompts inline in `step()`.

### `set_mcp_tools(mcp_tools)`

Called from `openhands/mcp/utils.py` after MCP servers are discovered. Each dict is converted to a `ChatCompletionToolParam`, deduplicated by function name, stored in `self.mcp_tools` and appended to `self.tools`. `ReadOnlyAgent` overrides this to ignore MCP tools. See [MCP Integration](9-MCP-Integration.md).

## Prompts and `PromptManager`

Agents that use templates keep them in a `prompts/` directory next to their module (`openhands/agenthub/codeact_agent/prompts/`, `openhands/agenthub/readonly_agent/prompts/`). `PromptManager` (`openhands/utils/prompt.py`) loads them with a Jinja2 `Environment(loader=FileSystemLoader(prompt_dir))`.

| Template (required unless noted) | Loaded as | Rendered by |
|---|---|---|
| `system_prompt.j2` or the file named by `system_prompt_filename` | `system_template` | `get_system_message(**context)` |
| `user_prompt.j2` | `user_template` | `get_example_user_message()` |
| `additional_info.j2` | `additional_info_template` | `build_workspace_context(repository_info, runtime_info, conversation_instructions, repo_instructions)` |
| `microagent_info.j2` | `microagent_info_template` | `build_microagent_info(triggered_agents)` |

A missing template raises `FileNotFoundError` at construction time. `get_system_message()` passes the rendered text through `refine_prompt()` from `openhands/agenthub/codeact_agent/tools/prompt.py`, which rewrites `bash`/`execute_bash` to `powershell`/`execute_powershell` on Windows.

Other `PromptManager` members:

- `add_turns_left_reminder(messages, state)` appends an `ENVIRONMENT REMINDER: You have N turns left...` text to the latest user message, using `state.iteration_flag`.
- Supporting dataclasses:

| Dataclass | Fields | Used in |
|---|---|---|
| `RuntimeInfo` | `date`, `available_hosts`, `additional_agent_instructions`, `custom_secrets_descriptions`, `working_dir` | `additional_info.j2` `<RUNTIME_INFORMATION>` / `<CUSTOM_SECRETS>` |
| `RepositoryInfo` | `repo_name`, `repo_directory`, `branch_name` | `additional_info.j2` `<REPOSITORY_INFO>` |
| `ConversationInstructions` | `content` | `additional_info.j2` `<CONVERSATION_INSTRUCTIONS>` (e.g. resolver or Slack instructions) |

`build_workspace_context()` and `build_microagent_info()` are called by `ConversationMemory` when it turns `RecallObservation`s into prompt text (`openhands/memory/conversation_memory.py`). See [Conversation Memory](7.1-Conversation-Memory.md) and [Microagents](7.3-Microagents.md).

## Agent configuration (`AgentConfig`)

Defined in `openhands/core/config/agent_config.py` (`extra='forbid'`). Read from `[agent]` and `[agent.<AgentName>]` TOML sections; named sections inherit from the base section.

| Key | Default | Meaning |
|---|---|---|
| `cli_mode` | `False` | Running in CLI mode; passed to the system prompt (affects the security risk policy text). Set to `True` by `openhands/cli/main.py` |
| `llm_config` | `None` | Name of an `[llm.<name>]` section to use instead of `[llm]` |
| `classpath` | `None` | Import path of a custom agent class |
| `system_prompt_filename` | `system_prompt.j2` | System prompt template file within the agent's prompt dir |
| `enable_browsing` | `True` | Adds the `browser` tool (CodeAct) |
| `enable_llm_editor` | `False` | Adds the LLM-based `edit_file` tool instead of `str_replace_editor` |
| `enable_editor` | `True` | Adds `str_replace_editor` (only if `enable_llm_editor` is false) |
| `enable_jupyter` | `True` | Adds `execute_ipython_cell` |
| `enable_cmd` | `True` | Adds `execute_bash` |
| `enable_think` | `True` | Adds `think` |
| `enable_finish` | `True` | Adds `finish` |
| `enable_condensation_request` | `False` | Adds `request_condensation` |
| `enable_prompt_extensions` | `True` | Enables microagent / workspace-context prompt extensions |
| `enable_mcp` | `True` | Enables MCP tools |
| `disabled_microagents` | `[]` | Microagent names to disable |
| `enable_history_truncation` | `True` | On context-window errors, request condensation instead of failing |
| `enable_som_visual_browsing` | `True` | Use set-of-marks screenshots for visual browsing |
| `enable_plan_mode` | `True` | Adds `task_tracker` and switches the default prompt to `system_prompt_long_horizon.j2` |
| `condenser` | `ConversationWindowCondenserConfig()` | Condenser configuration ([Condensers](7.2-Condensers.md)) |
| `model_routing` | `ModelRoutingConfig()` | Router configuration ([Model Routing](6.3-Model-Routing.md)) |
| `extended` | `ExtendedConfig({})` | Free-form extension settings |

`resolved_system_prompt_filename` returns `system_prompt_long_horizon.j2` when `enable_plan_mode` is true and `system_prompt_filename` is still the default; otherwise the configured filename. See [Configuration Reference](17.1-Configuration-Reference.md).

## Interactions

```mermaid
flowchart LR
    Ctrl["AgentController"] -->|"step(state)"| Agent
    Agent -->|"condensed_history()"| Cond["Condenser"]
    Agent -->|"process_events()"| CM["ConversationMemory"]
    CM --> PM["PromptManager"]
    Agent -->|"completion()"| LLM["LLM / RouterLLM"]
    LLM --> LiteLLM["litellm"]
    Agent -->|"Action"| Ctrl
    Ctrl -->|"add_event"| ES["EventStream"]
    ES --> RT["Runtime"]
```

- **Controller**: drives `step()`, handles errors, confirmation mode and delegation ([Agent Controller](4-Agent-Controller.md), [Core Agent Loop](2.1-Core-Agent-Loop.md)).
- **LLM layer**: `self.llm.completion(...)`; CodeAct-family agents may get a `RouterLLM` ([LLM Layer](6-LLM-Layer.md)).
- **Memory**: condensers and `ConversationMemory` convert events to `Message`s ([Memory and Context Management](7-Memory-and-Context-Management.md)).
- **Runtime**: `sandbox_plugins` determine what is installed in the sandbox ([Runtime Plugins](8.5-Runtime-Plugins.md)).

## Extension points

1. Subclass `Agent` (or `CodeActAgent` to reuse function calling, memory and condensation), implement `step()`.
2. Optionally set `sandbox_plugins`, `config_model`, and a `prompt_manager` property pointing to your own `prompts/` dir.
3. Register: either add a sub-package to `openhands/agenthub/` with `Agent.register(...)` in its `__init__.py` and import it from `openhands/agenthub/__init__.py`, or set `classpath` in an `[agent.<Name>]` config section.
4. For CodeAct subclasses, override `_get_tools()` and `response_to_actions()` (as `ReadOnlyAgent` and `LocAgent` do).

See also [Extension Points](20-Extension-Points.md).
