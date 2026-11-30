6-Agents

# Agents

An agent turns the current `State` into the next `Action`. Agents live in `openhands/agenthub/` and share the abstract base class in `openhands/controller/agent.py`.

## Agent base class

```python
class Agent(ABC):
    DEPRECATED = False
    sandbox_plugins: list[PluginRequirement] = []
    config_model: type[AgentConfig] = AgentConfig

    def __init__(self, config: AgentConfig, llm_registry: LLMRegistry): ...
    @abstractmethod
    def step(self, state: State) -> Action: ...
```

Key members:

| Member | Purpose |
|---|---|
| `llm` | Obtained from `llm_registry.get_llm_from_agent_config('agent', config)` |
| `prompt_manager` | `PromptManager` (`openhands/utils/prompt.py`) rendering Jinja2 templates |
| `get_system_message()` | Builds the `SystemMessageAction` with the rendered system prompt and the tool list |
| `sandbox_plugins` | Plugins the runtime must install (for example Jupyter and agent skills) |
| `set_mcp_tools(tools)` | Adds MCP tool definitions to `self.tools`, skipping duplicates |
| `reset()` | Clears internal state; called when the controller resets |
| `register(name, cls)`, `get_cls(name)`, `list_agents()` | Class registry keyed by name |

`openhands/agenthub/__init__.py` imports every agent package, and each package calls `Agent.register(...)`. A custom agent can be supplied with `classpath` in an `[agent.<Name>]` config section (see [20-Extension Points](20-Extension_Points.md)).

## Built-in agents

| Name | Class | Base | Summary |
|---|---|---|---|
| `CodeActAgent` | `agenthub/codeact_agent/codeact_agent.py` | `Agent` | Default agent. Uses native function calling with bash, IPython, editor, browser, think, finish, task tracker and MCP tools |
| `ReadOnlyAgent` | `agenthub/readonly_agent/readonly_agent.py` | `CodeActAgent` | Only `grep`, `glob`, `view`, think and finish tools, plus MCP tools; cannot change files |
| `LocAgent` | `agenthub/loc_agent/loc_agent.py` | `CodeActAgent` | Code localization; adds `explore_tree_structure`, `get_entity_contents`, `search_code_snippets` |
| `BrowsingAgent` | `agenthub/browsing_agent/browsing_agent.py` | `Agent` | Text browser agent: prompts with the accessibility tree and emits BrowserGym actions as `BrowseInteractiveAction` |
| `VisualBrowsingAgent` | `agenthub/visualbrowsing_agent/visualbrowsing_agent.py` | `Agent` | Like `BrowsingAgent` but also sends screenshots with set-of-marks |
| `DummyAgent` | `agenthub/dummy_agent/agent.py` | `Agent` | Runs a fixed list of actions and checks observations; used in tests |

```mermaid
classDiagram
    class Agent {
        <<abstract>>
        +step(state) Action
        +get_system_message()
        +set_mcp_tools()
        +sandbox_plugins
    }
    Agent <|-- CodeActAgent
    Agent <|-- BrowsingAgent
    Agent <|-- VisualBrowsingAgent
    Agent <|-- DummyAgent
    CodeActAgent <|-- ReadOnlyAgent
    CodeActAgent <|-- LocAgent
    CodeActAgent ..> ConversationMemory
    CodeActAgent ..> Condenser
    CodeActAgent ..> LLM
    CodeActAgent ..> BrowsingAgent : delegate_to_browsing_agent
```

## Prompts

Each agent package has a `prompts/` directory of Jinja2 templates. For CodeActAgent:

| Template | Use |
|---|---|
| `system_prompt.j2` | Default system prompt |
| `system_prompt_interactive.j2`, `system_prompt_long_horizon.j2`, `system_prompt_tech_philosophy.j2` | Alternative system prompts selected with `system_prompt_filename` (CLI mode uses the interactive one) |
| `security_risk_assessment.j2` | Instructions for the `security_risk` tool argument |
| `additional_info.j2` | Workspace context: repository, runtime hosts, date, custom secrets, conversation instructions |
| `microagent_info.j2` | Triggered microagent knowledge |
| `in_context_learning_example*.j2` | Example added for models without native tool calling |
| `user_prompt.j2` | User prompt wrapper |

`PromptManager.build_workspace_context` and `build_microagent_info` render the recall observations produced by `Memory` (see [8-Memory and Context Management](8-Memory_and_Context_Management.md)).

## Related pages

- [6.1-CodeActAgent and Tools](6.1-CodeActAgent_and_Tools.md)
- [5-Agent Controller](5-Agent_Controller.md)
