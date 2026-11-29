6-Agents

# Agents

## Purpose and scope

An **agent** in OpenHands is the component that decides *what to do next*. At each iteration the [Agent Controller](4-Agent-Controller.md) calls `agent.step(state)` with the current `State`, and the agent returns exactly one `Action` (for example a `CmdRunAction`, a `FileEditAction`, a `MessageAction` or an `AgentFinishAction`). The controller publishes that action to the [Event System](5-Event-System.md), the [Runtime](9-Runtime.md) executes it, and the resulting `Observation` becomes part of the history the agent sees on the next step.

All agent implementations live in the `openhands/agenthub/` package and derive from the abstract base class `Agent` in `openhands/controller/agent.py`. This page covers the base class, the agent registry, how agents are instantiated and configured, and gives an overview of the built-in agents. The subpages go into detail:

- [CodeAct Agent](6.1-CodeAct-Agent.md) – the default, general-purpose agent (`CodeActAgent`), its tools, prompts and function-calling parser.
- [Browsing ReadOnly LocAgent and Other Agents](6.2-Browsing-ReadOnly-LocAgent-and-Other-Agents.md) – `BrowsingAgent`, `VisualBrowsingAgent`, `ReadOnlyAgent`, `LocAgent` and `DummyAgent`.

## Overview diagram

```mermaid
flowchart LR
    subgraph Controller["openhands/controller"]
        AC["AgentController"]
        REG["Agent._registry"]
    end
    subgraph Hub["openhands/agenthub"]
        CA["CodeActAgent"]
        RO["ReadOnlyAgent"]
        LA["LocAgent"]
        BA["BrowsingAgent"]
        VBA["VisualBrowsingAgent"]
        DA["DummyAgent"]
    end
    LLM["LLM / RouterLLM (openhands/llm)"]
    MEM["ConversationMemory + Condenser (openhands/memory)"]
    ES["EventStream"]
    RT["Runtime + sandbox plugins"]

    Hub -- "Agent.register(name, cls)" --> REG
    AC -- "Agent.get_cls(name)" --> REG
    AC -- "step(state)" --> CA
    CA -- "completion(messages, tools)" --> LLM
    CA -- "process_events / condensed_history" --> MEM
    AC -- "add_event(action)" --> ES
    ES --> RT
    RT -- "Observation" --> ES
    ES -- "State.history / view" --> AC
```

## The `Agent` base class

`openhands/controller/agent.py` defines `class Agent(ABC)`. Its responsibilities are small and well defined:

| Member | Kind | Description |
|---|---|---|
| `DEPRECATED` | class attr | Defaults to `False`. |
| `_registry` | class attr `dict[str, type[Agent]]` | Global name → class registry shared by all agents. |
| `sandbox_plugins` | class attr `list[PluginRequirement]` | Runtime plugins the agent needs inside the sandbox (e.g. `AgentSkillsRequirement`, `JupyterRequirement`). Read by runtime construction code before an agent instance exists. |
| `config_model` | class attr `type[AgentConfig]` | Pydantic model used to validate this agent's `[agent.<Name>]` config section. Subclasses may override with a derived config model. |
| `__init__(config, llm_registry)` | constructor | Obtains `self.llm` via `llm_registry.get_llm_from_agent_config('agent', config)`, stores `config` and `llm_registry`, initialises `_complete=False`, `_prompt_manager=None`, `mcp_tools={}` and `tools=[]`. |
| `prompt_manager` | property | Returns `_prompt_manager`; raises `ValueError` if the subclass has not initialised it. CodeAct-based agents override this property to lazily construct a `PromptManager`. |
| `get_system_message()` | method | Renders the system prompt via `prompt_manager.get_system_message(cli_mode=self.config.cli_mode)` and wraps it in a `SystemMessageAction(content, tools=self.tools, agent_class=self.name)` with `_source = EventSource.AGENT`. Returns `None` on error. |
| `step(state)` | **abstract** | The only method a subclass must implement. Returns one `Action`. |
| `reset()` | method | Resets `_complete` (does not reset LLM metrics). |
| `complete` | property | Whether the current instruction is complete. |
| `name` | property | `self.__class__.__name__`. |
| `register(name, agent_cls)` | classmethod | Adds to `_registry`; raises `AgentAlreadyRegisteredError` on duplicates. |
| `get_cls(name)` | classmethod | Looks up a class; raises `AgentNotRegisteredError` if unknown. |
| `list_agents()` | classmethod | Returns all registered names; raises `AgentNotRegisteredError` if empty. |
| `set_mcp_tools(mcp_tools)` | method | Converts each dict to a `ChatCompletionToolParam`, skips duplicates by function name, stores it in `self.mcp_tools` and appends it to `self.tools`. |

```mermaid
classDiagram
    class Agent {
        <<abstract>>
        +DEPRECATED: bool
        -_registry: dict
        +sandbox_plugins: list
        +config_model: type
        +llm
        +llm_registry
        +config
        +mcp_tools: dict
        +tools: list
        +prompt_manager
        +get_system_message()
        +step(state)*
        +reset()
        +register(name, agent_cls)$
        +get_cls(name)$
        +list_agents()$
        +set_mcp_tools(mcp_tools)
    }
    class CodeActAgent {
        +VERSION = "2.2"
        +pending_actions: deque
        +conversation_memory
        +condenser
        +response_to_actions(response)
    }
    class ReadOnlyAgent {
        +VERSION = "1.0"
    }
    class LocAgent {
        +VERSION = "1.0"
    }
    class BrowsingAgent {
        +VERSION = "1.0"
        +action_space
        +response_parser
    }
    class VisualBrowsingAgent {
        +VERSION = "1.0"
        +action_space
        +response_parser
    }
    class DummyAgent {
        +VERSION = "1.0"
        +steps: list
    }
    Agent <|-- CodeActAgent
    CodeActAgent <|-- ReadOnlyAgent
    CodeActAgent <|-- LocAgent
    Agent <|-- BrowsingAgent
    Agent <|-- VisualBrowsingAgent
    Agent <|-- DummyAgent
```

## The agent registry

Registration happens at import time. Each agent sub-package's `__init__.py` imports its class and calls `Agent.register`, for example `openhands/agenthub/codeact_agent/__init__.py`:

```python
from openhands.agenthub.codeact_agent.codeact_agent import CodeActAgent
from openhands.controller.agent import Agent

Agent.register('CodeActAgent', CodeActAgent)
```

`openhands/agenthub/__init__.py` calls `load_dotenv()` and then imports every sub-package (`browsing_agent`, `codeact_agent`, `dummy_agent`, `loc_agent`, `readonly_agent`, `visualbrowsing_agent`), so importing `openhands.agenthub` populates the registry with these names:

| Registered name | Class | Module |
|---|---|---|
| `CodeActAgent` | `CodeActAgent` | `openhands/agenthub/codeact_agent/codeact_agent.py` |
| `BrowsingAgent` | `BrowsingAgent` | `openhands/agenthub/browsing_agent/browsing_agent.py` |
| `VisualBrowsingAgent` | `VisualBrowsingAgent` | `openhands/agenthub/visualbrowsing_agent/visualbrowsing_agent.py` |
| `ReadOnlyAgent` | `ReadOnlyAgent` | `openhands/agenthub/readonly_agent/readonly_agent.py` |
| `LocAgent` | `LocAgent` | `openhands/agenthub/loc_agent/loc_agent.py` |
| `DummyAgent` | `DummyAgent` | `openhands/agenthub/dummy_agent/agent.py` |

### Custom agents via `classpath`

Agents outside `openhands.agenthub` can be registered through configuration. `AgentConfig.classpath` is a dotted import path. After the config is loaded, `register_custom_agents()` in `openhands/core/config/utils.py` iterates `config.agents`; for every entry with a `classpath` it resolves the class with `get_impl(Agent, classpath)` and calls `Agent.register(agent_name, agent_cls)`. `config.template.toml` shows the pattern:

```toml
[agent.CustomAgent]
# This will be automatically be registered as a new agent named "CustomAgent"
classpath = "my_package.my_module.MyCustomAgent"
```

`AgentConfig.from_toml_section` also uses `classpath` (or `Agent.get_cls(name)` for built-ins) to look up the class's `config_model` and validate that section with it, so a custom agent can ship its own `AgentConfig` subclass.

## How agents are created

```mermaid
sequenceDiagram
    participant Entry as "Entry point (core/setup.py, server Session, nested manager)"
    participant Cfg as "OpenHandsConfig"
    participant Reg as "Agent registry"
    participant Agent as "Agent subclass"
    participant RT as "Runtime"
    participant MCP as "openhands/mcp/utils.py"
    participant Ctl as "AgentController"

    Entry->>Cfg: get_agent_config(default_agent)
    Entry->>Reg: Agent.get_cls(default_agent)
    Reg-->>Entry: agent_cls
    Entry->>RT: runtime_cls(..., plugins=agent_cls.sandbox_plugins)
    Entry->>Agent: agent_cls(config=agent_config, llm_registry)
    Entry->>MCP: add_mcp_tools_to_agent(agent, runtime, memory)
    MCP->>Agent: set_mcp_tools(mcp_tools)
    Entry->>Ctl: AgentController(agent=agent, ...)
    Ctl->>Agent: get_system_message()
    Ctl->>Ctl: event_stream.add_event(SystemMessageAction)
    loop each iteration
        Ctl->>Agent: step(state)
        Agent-->>Ctl: Action
    end
```

Code paths that instantiate agents:

| Location | What it does |
|---|---|
| `openhands/core/setup.py` → `create_runtime()` | Uses `Agent.get_cls(config.default_agent).sandbox_plugins` (or `type(agent)` if an instance is passed) as the runtime's `plugins`. |
| `openhands/core/setup.py` → `create_agent()` | `Agent.get_cls(config.default_agent)`, `config.get_agent_config(...)`, then `agent_cls(config=agent_config, llm_registry=llm_registry)`. |
| `openhands/server/session/session.py` | `Agent.get_cls(agent_cls)(agent_config, self.llm_registry)` for web-UI conversations (it may first replace `agent_config.condenser` with a pipeline condenser). |
| `openhands/server/session/agent_session.py` | Passes `agent.sandbox_plugins` to the runtime. |
| `openhands/server/conversation_manager/docker_nested_conversation_manager.py` | Same pattern for nested conversations. |
| `openhands/runtime/impl/local/local_runtime.py` | Reads `Agent.get_cls(config.default_agent).sandbox_plugins`. |
| `openhands/controller/agent_controller.py` → `start_delegate()` | `Agent.get_cls(action.agent)` with `self.agent_configs.get(action.agent, self.agent.config)` and the parent's `llm_registry`, then a child `AgentController(is_delegate=True)`. |

The default agent name comes from `OpenHandsConfig.default_agent`, whose default is `OH_DEFAULT_AGENT = 'CodeActAgent'` (`openhands/core/config/config_utils.py`). See [Configuration System](3-Configuration-System.md).

## The step contract

The agent's side of the loop is just `step()`; the controller's side is in `AgentController._step()` (see [Core Execution Loop](2.1-Core-Execution-Loop.md)):

- The controller calls `action = self.agent.step(self.state)`; a `None` return raises `LLMNoActionError`.
- `LLMMalformedActionError`, `LLMNoActionError`, `LLMResponseError`, `FunctionCallValidationError` and `FunctionCallNotExistsError` raised from `step()` are turned into an `ErrorObservation` that the agent sees on the next step. This is how a bad tool call is reported back to the LLM.
- Context-window errors make the controller add a `CondensationRequestAction` when `agent.config.enable_history_truncation` is true; otherwise it raises `LLMContextWindowExceedError`.
- Before the first step, `AgentController` adds `agent.get_system_message()` to the event stream unless a `SystemMessageAction` already exists. This applies to delegates too.

Agents that can produce several actions from one LLM response (all CodeAct-based agents) queue them in `pending_actions` and return them one at a time on later steps.

### Delegation

An agent can return `AgentDelegateAction(agent=<registered name>, inputs=...)`. The controller then builds the delegate agent from the registry and runs it in a child `AgentController` that shares the event stream, the iteration and budget flags and the global metrics. When the delegate finishes, `end_delegate()` copies the shared iteration counter back and reports the delegate's outputs to the parent. Details are in [Agent Controller](4-Agent-Controller.md). In the CodeAct parser the only delegation path is the `delegate_to_browsing_agent` tool name, which maps to `AgentDelegateAction(agent='BrowsingAgent', inputs=arguments)`.

## Configuration

Each agent gets an `AgentConfig` (`openhands/core/config/agent_config.py`) from the `[agent]` TOML section, with optional per-agent overrides in `[agent.<AgentName>]`. Non-dict keys in `[agent]` form the base config; each dict subsection is merged over it (`AgentConfig.from_toml_section`). The model sets `extra='forbid'`, so unknown keys fail validation.

| Key | Default | Effect |
|---|---|---|
| `cli_mode` | `False` | Passed to prompt rendering (`security_risk_assessment.j2` has a CLI variant); the controller treats confirmation differently in CLI mode. `openhands/cli/main.py` sets it to `True` (unless `--override-cli-mode` is given). |
| `llm_config` | `None` | Name of an `[llm.<name>]` group to use instead of the global LLM. |
| `classpath` | `None` | Import path of a custom agent class (see above). |
| `system_prompt_filename` | `'system_prompt.j2'` | System prompt template inside the agent's prompt directory. |
| `enable_browsing` | `True` | Adds the `browser` tool (CodeAct). |
| `enable_llm_editor` | `False` | Uses the LLM-based `edit_file` tool instead of `str_replace_editor`. |
| `enable_editor` | `True` | Adds `str_replace_editor` (only if `enable_llm_editor` is false). |
| `enable_jupyter` | `True` | Adds `execute_ipython_cell`. |
| `enable_cmd` | `True` | Adds `execute_bash`. |
| `enable_think` | `True` | Adds `think`. |
| `enable_finish` | `True` | Adds `finish`. |
| `enable_condensation_request` | `False` | Adds `request_condensation`. |
| `enable_prompt_extensions` | `True` | Whether recall observations (repo info, microagent knowledge) are turned into prompt text. |
| `enable_mcp` | `True` | Whether MCP tools are enabled. |
| `disabled_microagents` | `[]` | Microagent names to leave out of prompts. |
| `enable_history_truncation` | `True` | Lets the controller request condensation on context-window errors. |
| `enable_som_visual_browsing` | `True` | Include set-of-marks screenshots in browser observations (used by `ConversationMemory`). |
| `enable_plan_mode` | `True` | Adds `task_tracker` and switches the default prompt to `system_prompt_long_horizon.j2`. |
| `condenser` | `ConversationWindowCondenserConfig()` | Condenser config (see [Memory and Context Condensation](8-Memory-and-Context-Condensation.md)). |
| `model_routing` | `ModelRoutingConfig()` | `router_name` (default `'noop_router'`) and `llms_for_routing`. |
| `extended` | `ExtendedConfig({})` | Free-form extension settings. |

`AgentConfig.resolved_system_prompt_filename` returns `'system_prompt_long_horizon.j2'` when `enable_plan_mode` is true and `system_prompt_filename` is still the default; otherwise it returns `system_prompt_filename`.

If the runtime is `cli`, `openhands/core/config/utils.py` sets `enable_jupyter` and `enable_browsing` to `False` for every agent config, because `CLIRuntime` supports neither. Per-agent LLM settings are covered in [LLM Agent and Sandbox Configuration](3.1-LLM-Agent-and-Sandbox-Configuration.md).

## Built-in agents at a glance

| Agent | Base | LLM interface | Tools / action space | Sandbox plugins | Typical use |
|---|---|---|---|---|---|
| `CodeActAgent` | `Agent` | Native or emulated function calling | `execute_bash`, `execute_ipython_cell`, `str_replace_editor`/`edit_file`, `browser`, `think`, `finish`, `task_tracker`, `request_condensation`, MCP tools | `AgentSkillsRequirement`, `JupyterRequirement` | Default general-purpose software agent |
| `ReadOnlyAgent` | `CodeActAgent` | Function calling | `think`, `finish`, `grep`, `glob`, `view` (MCP ignored) | Inherited from CodeAct | Safe code exploration |
| `LocAgent` | `CodeActAgent` | Function calling | `finish`, `search_code_snippets`, `get_entity_contents`, `explore_tree_structure` (run as IPython calls) | Inherited from CodeAct | Code localization |
| `BrowsingAgent` | `Agent` | Free-text completion parsed by `BrowsingResponseParser` | BrowserGym `HighLevelActionSet` subsets `chat`, `bid` (+ `nav` if `USE_NAV`) | none | Web tasks; delegation target |
| `VisualBrowsingAgent` | `Agent` | Free-text completion with screenshots | BrowserGym subsets `chat`, `bid`, `nav`, `tab`, `infeas` | none | VisualWebArena-style tasks |
| `DummyAgent` | `Agent` | No LLM calls | Fixed script of actions | none | End-to-end tests |

## Interaction with other components

| Component | Interaction |
|---|---|
| [Agent Controller](4-Agent-Controller.md) | Calls `get_system_message()` and `step()`, handles errors, runs delegates. |
| [State Management and Stuck Detection](4.1-State-Management-and-Stuck-Detection.md) | Agents read `state.history`, `state.view`, `state.get_last_user_message()`, `state.get_current_user_intent()`, `state.inputs`, `state.iteration_flag` and `state.to_llm_metadata(...)`. |
| [Actions and Observations](5.1-Actions-and-Observations.md) | Agents produce actions and consume observations. |
| [LLM Layer](7-LLM-Layer.md) | `self.llm.completion(...)`; CodeAct uses `llm_registry.get_router(config)` and `check_tools`. |
| [Function Calling Retries and Metrics](7.1-Function-Calling-Retries-and-Metrics.md) | Emulated function calling for models without native tool support. |
| [Memory and Context Condensation](8-Memory-and-Context-Condensation.md) | `ConversationMemory` builds LLM messages; `Condenser` shrinks history. |
| [Microagents](8.1-Microagents.md) | Triggered microagent knowledge reaches the prompt through `microagent_info.j2`. |
| [Runtime](9-Runtime.md) / [Action Execution Server Plugins and Browser](9.2-Action-Execution-Server-Plugins-and-Browser.md) | `sandbox_plugins` decides which plugins (agent_skills, jupyter) are set up. |
| [MCP Integration](13-MCP-Integration.md) | `add_mcp_tools_to_agent()` calls `agent.set_mcp_tools()`. |
| [Security Analyzers](14-Security-Analyzers.md) | CodeAct tools take a `security_risk` argument that is copied to the action. |

## Extension points

1. **New agent class**: subclass `Agent` (or `CodeActAgent` to reuse its memory, condenser and parsing), implement `step()`, set `sandbox_plugins`, and call `Agent.register('MyAgent', MyAgent)` in the package `__init__.py`. Add the import to `openhands/agenthub/__init__.py` for in-tree agents, or use `classpath` for out-of-tree agents.
2. **Custom config model**: set `config_model` to an `AgentConfig` subclass; `from_toml_section` validates that agent's section with it.
3. **Prompts**: point `system_prompt_filename` at another template in the agent's `prompts/` directory, or override the `prompt_manager` property.
4. **Tools**: override `_get_tools()` and `response_to_actions()` (the pattern `ReadOnlyAgent` and `LocAgent` use).
5. **MCP tools**: override `set_mcp_tools()` to accept or reject MCP tools (`ReadOnlyAgent` ignores them).

See [Extension Points](20-Extension-Points.md) for extension points across the system.

## Key source files

| File | Contents |
|---|---|
| `openhands/controller/agent.py` | `Agent` base class and registry |
| `openhands/agenthub/__init__.py` | Imports all built-in agents (registration side effect) |
| `openhands/agenthub/README.md` | Agent authoring notes |
| `openhands/agenthub/*/__init__.py` | `Agent.register(...)` calls |
| `openhands/core/config/agent_config.py` | `AgentConfig`, `resolved_system_prompt_filename`, `from_toml_section` |
| `openhands/core/config/utils.py` | `register_custom_agents()`, CLI runtime overrides |
| `openhands/core/setup.py` | `create_runtime()`, `create_agent()`, `create_controller()` |
| `openhands/controller/agent_controller.py` | System message injection, `_step()`, `start_delegate()` |
| `openhands/mcp/utils.py` | `add_mcp_tools_to_agent()` |
| `tests/unit/agenthub/` | Agent unit tests (`test_agents.py`, `test_function_calling.py`, `test_prompt_caching.py`, ...) |
