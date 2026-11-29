4-Agent Framework
# Agent Framework

An **agent** is a policy: given the conversation `State`, it returns the next `Action`. The **controller** owns the loop, state, limits and side effects (see 4.1).

# The `Agent` base class

`openhands/controller/agent.py`:

```mermaid
classDiagram
    class Agent {
      <<abstract>>
      +sandbox_plugins: list[PluginRequirement]
      +config_model: type[AgentConfig]
      +llm: LLM
      +config: AgentConfig
      +llm_registry: LLMRegistry
      +prompt_manager: PromptManager
      +mcp_tools: dict
      +step(state) Action*
      +get_system_message() SystemMessageAction
      +reset()
      +set_mcp_tools(tools)
      +register(name, cls)$
      +get_cls(name)$
      +list_agents()$
    }
    Agent <|-- CodeActAgent
    CodeActAgent <|-- LocAgent
    CodeActAgent <|-- ReadOnlyAgent
    Agent <|-- BrowsingAgent
    Agent <|-- VisualBrowsingAgent
    Agent <|-- DummyAgent
```

- The constructor gets an `AgentConfig` and the `LLMRegistry`. The agent's LLM comes from `llm_registry.get_llm_from_agent_config('agent', config)`.
- `sandbox_plugins` tells the runtime which plugins to start in the sandbox (for example Jupyter and agent skills).
- `get_system_message()` renders the system prompt through `PromptManager` (`openhands/utils/prompt.py`, Jinja2 templates in each agent's `prompts/` directory). It returns a `SystemMessageAction` that lists the tools, the agent class and the OpenHands version. The controller adds this action as the first event of a new conversation.
- `Agent._registry` maps names to classes. Each package in `openhands/agenthub/*/__init__.py` calls `Agent.register(...)`. `openhands/agenthub/__init__.py` imports all of them.

# Built-in agents

| Name | Module | Summary |
|---|---|---|
| `CodeActAgent` | `agenthub/codeact_agent` | Default general agent. Uses LLM tool calls for bash, IPython, file editing, browsing, MCP, tasks (see 4.3) |
| `LocAgent` | `agenthub/loc_agent` | `CodeActAgent` subclass with code-search tools for localizing issues |
| `ReadOnlyAgent` | `agenthub/readonly_agent` | `CodeActAgent` subclass with only read-only tools (view, grep, glob); ignores MCP tools |
| `BrowsingAgent` | `agenthub/browsing_agent` | Web navigation using BrowserGym's accessibility tree |
| `VisualBrowsingAgent` | `agenthub/visualbrowsing_agent` | Web navigation with screenshots and set-of-marks |
| `DummyAgent` | `agenthub/dummy_agent` | Fixed action script for end-to-end tests; does not call an LLM |

See 4.4 for details.

# Delegation

An agent can return `AgentDelegateAction(agent='BrowsingAgent', inputs={...})`. The controller then starts a child controller for the delegate agent (see 4.1). When the child finishes, its outputs come back as an `AgentDelegateObservation`.

# Adding an agent

1. Subclass `Agent` and implement `step()`.
2. Call `Agent.register('MyAgent', MyAgent)` in your package, **or** set `classpath = "my_pkg.my_module.MyAgent"` in `[agent.MyAgent]`. `register_custom_agents` then imports and registers it at config load time.
3. Choose it with `default_agent = "MyAgent"` or `-c MyAgent`.

The global microagent `microagents/add_agent.md` gives the same steps to the agent itself.
