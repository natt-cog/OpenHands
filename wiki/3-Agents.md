3-Agents
# Agents

An **agent** decides the next action given the current `State`. Agents live in `openhands/agenthub/` and implement the abstract `Agent` class in `openhands/controller/agent.py`.

# The Agent contract

```mermaid
classDiagram
    class Agent {
      <<abstract>>
      +AgentConfig config
      +LLM llm
      +LLMRegistry llm_registry
      +list~PluginRequirement~ sandbox_plugins
      +type config_model
      +dict mcp_tools
      +PromptManager prompt_manager
      +step(state) Action
      +reset()
      +get_system_message() SystemMessageAction
      +set_mcp_tools(tools)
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

| Member | Meaning |
|---|---|
| `step(state) -> Action` | The only required method. Must return exactly one `Action` per call |
| `sandbox_plugins` | Plugins the runtime must initialize for this agent (e.g. `JupyterRequirement`, `AgentSkillsRequirement`) |
| `get_system_message()` | Builds a `SystemMessageAction` with the rendered system prompt, the tool list and the agent class name; the controller inserts it as the first event |
| `set_mcp_tools(tools)` | Registers MCP tool definitions so they can be offered to the LLM |
| `prompt_manager` | A `PromptManager` (`openhands/utils/prompt.py`) rendering Jinja templates from the agent's `prompts/` directory |
| `reset()` | Clears per-run state (called on stop/error/new task) |

# Registry

`Agent` keeps a class-level `_registry: dict[str, type[Agent]]`. Each built-in agent package registers itself in its `__init__.py` (`Agent.register('CodeActAgent', CodeActAgent)`), and `openhands/agenthub/__init__.py` imports all packages. Callers then resolve agents by name: `Agent.get_cls(config.default_agent)`. The server lists them at `GET /api/options/agents` via `Agent.list_agents()`.

Agents can also be supplied by class path: if an `[agent.<Name>]` section sets `classpath`, `register_custom_agents()` (`openhands/core/config/utils.py`) imports and registers that class under `<Name>`.

# Built-in agents

| Name | Package | Description |
|---|---|---|
| `CodeActAgent` | `codeact_agent` | Default general-purpose agent; uses native/emulated function calling to act through bash, IPython, file editor, browser, think, finish, task tracker and MCP tools |
| `BrowsingAgent` | `browsing_agent` | Text/accessibility-tree browser agent using BrowserGym high-level actions; used as a delegate |
| `VisualBrowsingAgent` | `visualbrowsing_agent` | Browser agent that also reasons over screenshots (set-of-marks) |
| `ReadOnlyAgent` | `readonly_agent` | `CodeActAgent` variant restricted to `grep`, `glob`, `view`, think, finish and web read tools |
| `LocAgent` | `loc_agent` | `CodeActAgent` variant for code localization with graph-based repository exploration tools |
| `DummyAgent` | `dummy_agent` | Deterministic scripted agent used for tests |

See [3.1-CodeAct Agent](3.1-CodeAct%20Agent.md) and [3.2-Other Built-in Agents](3.2-Other%20Built-in%20Agents.md).

# How an agent turns history into an action

```mermaid
flowchart LR
    S[State.history] --> C[Condenser.condensed_history]
    C -->|View| CM[ConversationMemory.process_events]
    C -->|Condensation| OUT1[return CondensationAction]
    CM --> M[list of Message]
    M --> PC[apply prompt caching]
    PC --> L[LLM.completion messages, tools]
    L --> R[response_to_actions]
    R --> Q[pending_actions deque]
    Q --> OUT2[return next Action]
```

# Per-agent configuration

Each agent gets an `AgentConfig` (from `[agent]` with `[agent.<AgentName>]` overrides). It controls which tools are enabled, the system prompt file, condenser, MCP, microagent filtering and model routing. See [14-Configuration](14-Configuration.md).
