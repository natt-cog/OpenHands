5-Agents
# Agents

An **agent** turns the current `State` into the next `Action`. Agents are stateless with respect to the environment: they only read `State.history` (through condensers and conversation memory) and call an LLM.

# The `Agent` abstract base class

`openhands/controller/agent.py`:

```mermaid
classDiagram
    class Agent {
      <<abstract>>
      _registry: dict[str, type[Agent]]
      sandbox_plugins: list[PluginRequirement]
      config_model: type[AgentConfig]
      config: AgentConfig
      llm_registry: LLMRegistry
      llm: LLM
      tools: list
      mcp_tools: dict
      prompt_manager: PromptManager
      +step(state) Action*
      +reset()
      +get_system_message() SystemMessageAction
      +set_mcp_tools(mcp_tools)
      +register(name, cls)$
      +get_cls(name)$
      +list_agents()$
    }
    Agent <|-- CodeActAgent
    Agent <|-- BrowsingAgent
    Agent <|-- VisualBrowsingAgent
    Agent <|-- DummyAgent
    CodeActAgent <|-- ReadOnlyAgent
    CodeActAgent <|-- LocAgent
```

- **Constructor** `Agent(config: AgentConfig, llm_registry: LLMRegistry)` obtains its LLM with `llm_registry.get_llm_from_agent_config('agent', config)`.
- **`step(state)`** is the only method an agent must implement.
- **`sandbox_plugins`** declares runtime plugins the agent needs (e.g. `AgentSkillsRequirement`, `JupyterRequirement`); runtimes start these plugins in the sandbox.
- **`get_system_message()`** renders the system prompt via `prompt_manager` and returns a `SystemMessageAction` including the tool list and agent class; the controller publishes it once at the beginning of a conversation.
- **`set_mcp_tools(mcp_tools)`** converts MCP tool definitions into function-calling tool params and appends them to `self.tools`.
- **Registry:** `Agent.register(name, cls)` is called in each package's `__init__.py`; `Agent.get_cls(name)` resolves a name used in config (`default_agent`) or in `AgentDelegateAction`. `Agent.list_agents()` backs `GET /api/options/agents`.

# Registered agents

| Name | Package | Purpose | Page |
|---|---|---|---|
| `CodeActAgent` | `agenthub/codeact_agent` | Default general-purpose coding agent using function calling | 5.1 |
| `BrowsingAgent` | `agenthub/browsing_agent` | Text/accessibility-tree web navigation using BrowserGym actions | 5.2 |
| `VisualBrowsingAgent` | `agenthub/visualbrowsing_agent` | Screenshot + set-of-marks web navigation | 5.2 |
| `ReadOnlyAgent` | `agenthub/readonly_agent` | Code exploration without modification (grep/glob/view) | 5.2 |
| `LocAgent` | `agenthub/loc_agent` | Code localization with structure/search tools | 5.2 |
| `DummyAgent` | `agenthub/dummy_agent` | Scripted agent for tests | 5.2 |

The default agent is `CodeActAgent` (`OH_DEFAULT_AGENT` in `core/config/config_utils.py`, overridable with `default_agent` / `--agent-cls`).

# How the agent is used

```mermaid
sequenceDiagram
    participant AC as AgentController
    participant AG as Agent
    participant C as Condenser
    participant CM as ConversationMemory
    participant L as LLM
    AC->>AG: step(state)
    AG->>C: condensed_history(state)
    alt Condensation needed
        C-->>AG: Condensation(action)
        AG-->>AC: CondensationAction
    else View
        C-->>AG: View(events)
        AG->>CM: process_events(view, initial_user_message)
        CM-->>AG: list[Message]
        AG->>L: completion(messages, tools)
        L-->>AG: ModelResponse
        AG->>AG: response_to_actions()
        AG-->>AC: first Action (rest queued)
    end
```

# Custom agents

A custom agent can be registered without modifying the package: `AgentConfig.classpath` (e.g. `[agent.MyAgent] classpath = "my_pkg.my_agent.MyAgent"`) is processed by `core/config/utils.py:register_custom_agents`, which imports the class and calls `Agent.register`. See 18-Extension Points.
