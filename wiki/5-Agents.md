5-Agents
# Agents

An **agent** turns the current `State` into the next `Action`. Agents do not execute anything themselves: they call an LLM, translate the response into actions and return one action per `step()`. The controller publishes the action and the runtime executes it.

Source: `openhands/controller/agent.py`, `openhands/agenthub/`.

Subpages: [CodeAct Agent](5.1-CodeAct%20Agent.md), [Specialized Agents](5.2-Specialized%20Agents.md), [Tools and Function Calling](5.3-Tools%20and%20Function%20Calling.md).

## The Agent base class

```python
class Agent(ABC):
    DEPRECATED = False
    _registry: dict[str, type['Agent']] = {}
    sandbox_plugins: list[PluginRequirement] = []
    config_model: type[AgentConfig] = AgentConfig

    def __init__(self, config: AgentConfig, llm_registry: LLMRegistry): ...
    @abstractmethod
    def step(self, state: 'State') -> 'Action': ...
```

Responsibilities of the base class:

| Member | Purpose |
|---|---|
| `__init__` | Stores `config`, obtains `self.llm` via `llm_registry.get_llm_from_agent_config('agent', config)`, initializes `mcp_tools` |
| `prompt_manager` | Lazily created `PromptManager` (subclasses set the prompt directory) |
| `get_system_message()` | Renders the system prompt and returns a `SystemMessageAction` that includes the tool list and `agent_class`; the controller publishes it as the first event |
| `complete` | True once the agent has finished |
| `reset()` | Clears `_complete`; subclasses clear pending actions |
| `name` | Class name, used as the registry key |
| `register(name, cls)`, `get_cls(name)`, `list_agents()` | Class registry; duplicate registration raises `AgentAlreadyRegisteredError`, unknown names raise `AgentNotRegisteredError` |
| `set_mcp_tools(mcp_tools)` | Adds MCP tool definitions to `self.tools`, skipping duplicates |
| `sandbox_plugins` | `PluginRequirement`s the runtime must install (for example Jupyter and agent skills) |

## Registered agents

`openhands/agenthub/__init__.py` imports every agent package, and each package calls `Agent.register` in its `__init__.py`:

| Name | Class | Base | Summary |
|---|---|---|---|
| `CodeActAgent` | `codeact_agent.CodeActAgent` | `Agent` | Default general-purpose agent; acts through bash, IPython, file editor, browser, task tracker and MCP tools |
| `ReadOnlyAgent` | `readonly_agent.ReadOnlyAgent` | `CodeActAgent` | Same loop with only read-only tools (`view`, `grep`, `glob`, `think`, `finish`) |
| `LocAgent` | `loc_agent.LocAgent` | `CodeActAgent` | Code localization agent with structure and code-search tools |
| `BrowsingAgent` | `browsing_agent.BrowsingAgent` | `Agent` | BrowserGym-style text browsing agent, used as a delegate |
| `VisualBrowsingAgent` | `visualbrowsing_agent.VisualBrowsingAgent` | `Agent` | Browsing agent that uses screenshots with set-of-marks |
| `DummyAgent` | `dummy_agent.DummyAgent` | `Agent` | Scripted agent for tests; runs a fixed list of actions without an LLM |

The default agent name is `OpenHandsConfig.default_agent` (`CodeActAgent`).

## How an agent is created and used

```mermaid
sequenceDiagram
    participant Setup as core.setup or AgentSession
    participant Reg as Agent registry
    participant LR as LLMRegistry
    participant A as Agent instance
    participant C as AgentController
    Setup->>Reg: Agent.get_cls(config.default_agent)
    Setup->>A: cls(config.get_agent_config(name), llm_registry)
    A->>LR: get_llm_from_agent_config("agent", config)
    Setup->>A: set_mcp_tools(tools) if enable_mcp
    Setup->>C: AgentController(agent, event_stream, ...)
    C->>A: get_system_message()
    loop each step
        C->>A: step(state)
        A-->>C: Action
    end
```

## Agent configuration

Each agent gets an `AgentConfig` (`openhands/core/config/agent_config.py`). The `[agent]` TOML section sets defaults and `[agent.<Name>]` sections override per agent. Main options:

| Option | Default | Effect |
|---|---|---|
| `enable_cmd`, `enable_think`, `enable_finish` | `true` | Include the bash, think and finish tools |
| `enable_editor` / `enable_llm_editor` | `true` / `false` | `str_replace_editor` or the LLM-based `edit_file` tool |
| `enable_jupyter` | `true` | IPython tool |
| `enable_browsing` | `true` | Browser tool (not on Windows) |
| `enable_plan_mode` | `true` | `task_tracker` tool |
| `enable_condensation_request` | `false` | `request_condensation` tool |
| `enable_mcp` | `true` | Attach MCP tools |
| `enable_prompt_extensions` | `true` | Use microagents and workspace context |
| `disabled_microagents` | `[]` | Names of microagents to skip |
| `enable_history_truncation` | `true` | On context overflow, request condensation instead of failing |
| `enable_som_visual_browsing` | `true` | Set-of-marks screenshots for visual browsing |
| `system_prompt_filename` | `system_prompt.j2` | Template in the agent's `prompts/` directory |
| `condenser` | `NoOpCondenserConfig` | History condenser (see [Condensers](7.1-Condensers.md)) |
| `model_routing` | empty | Router configuration (see [Model Routing and LLM Registry](6.1-Model%20Routing%20and%20LLM%20Registry.md)) |
| `llm_config` | `None` | Name of an `[llm.<name>]` section to use for this agent |
| `classpath` | `None` | Import path of a custom agent class |
| `cli_mode` | `false` | Set by the CLI; changes prompts and confirmation behavior |
| `extended` | `{}` | Free-form section for custom agents |
