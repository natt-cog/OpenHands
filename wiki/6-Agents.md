6-Agents
# Agents

An **agent** turns the current `State` into the next `Action`. Agents live in `openhands/agenthub/` and subclass `openhands/controller/agent.py::Agent`.

## The `Agent` interface

```mermaid
classDiagram
    class Agent {
        <<abstract>>
        DEPRECATED: bool
        sandbox_plugins: list[PluginRequirement]
        config_model: type[AgentConfig]
        llm: LLM
        llm_registry: LLMRegistry
        config: AgentConfig
        tools: list
        mcp_tools: dict
        step(state) Action*
        reset()
        get_system_message() SystemMessageAction
        set_mcp_tools(mcp_tools)
        name
        complete
        register(name, cls)$
        get_cls(name)$
        list_agents()$
    }
    Agent <|-- CodeActAgent
    CodeActAgent <|-- ReadOnlyAgent
    CodeActAgent <|-- LocAgent
    Agent <|-- BrowsingAgent
    Agent <|-- VisualBrowsingAgent
    Agent <|-- DummyAgent
```

* `__init__(config, llm_registry)` gets the agent's LLM with `llm_registry.get_llm_from_agent_config('agent', config)`.
* `step(state)` is the only abstract method.
* `sandbox_plugins` lists the runtime plugins the agent needs. CodeActAgent needs `AgentSkillsRequirement` and `JupyterRequirement`. `create_runtime` passes these to the runtime, which forwards them to the action execution server as `--plugins`.
* `get_system_message()` renders the system prompt with the agent's `PromptManager` and returns a `SystemMessageAction` that carries the tool definitions. The controller puts it at the start of the event stream.
* `set_mcp_tools(tools)` adds MCP tool schemas (OpenAI function format) to `self.tools`, skipping names already present.

## Registry

Agents register themselves when their package is imported, for example in `openhands/agenthub/codeact_agent/__init__.py`:

```python
Agent.register('CodeActAgent', CodeActAgent)
```

`openhands/agenthub/__init__.py` imports every built-in agent package. `Agent.get_cls(name)` is used by `create_agent`, `AgentSession`, and delegation. `GET /api/options/agents` returns `Agent.list_agents()`.

Custom agents can be registered from configuration:

```toml
[agent.MyAgent]
classpath = "my_package.my_module.MyAgent"
```

`register_custom_agents` (in `core/config/utils.py`) imports the class with `get_impl(Agent, classpath)` and registers it.

## Built-in agents

| Agent | Base | Purpose | Tools / approach |
|-------|------|---------|------------------|
| **CodeActAgent** (default, v2.2) | `Agent` | General software engineering | Native or emulated function calling: `execute_bash`, `str_replace_editor`, `execute_ipython_cell`, `browser`, `think`, `finish`, `task_tracker`, `request_condensation`, `edit_file` (LLM editor), plus MCP tools |
| **ReadOnlyAgent** | `CodeActAgent` | Safely explore a codebase without changing it | `grep`, `glob`, `view`, `think`, `finish` (MCP tools are ignored) |
| **LocAgent** | `CodeActAgent` | Code localization (LocAgent paper) | `search_code_snippets`, `get_entity_contents`, `explore_tree_structure`, `finish` |
| **BrowsingAgent** | `Agent` | Web tasks (BrowserGym demo agent) | Text prompt with accessibility tree. Parses BrowserGym high-level actions (`chat`, `bid`, optional `nav`) into `BrowseInteractiveAction` |
| **VisualBrowsingAgent** | `Agent` | Visual web tasks (AgentLab generic agent, VisualWebArena) | Set-of-marks screenshots plus accessibility tree |
| **DummyAgent** | `Agent` | Deterministic end-to-end testing | Emits a fixed sequence of actions without calling an LLM |

See [CodeAct Agent](6.1-CodeAct-Agent.md) and [Specialized Agents](6.2-Specialized-Agents.md).

## How an agent fits into the loop

```mermaid
flowchart LR
    State -->|history| Condenser --> View
    View --> CM[ConversationMemory<br/>events → messages]
    PM[PromptManager<br/>Jinja templates] --> CM
    CM --> LLM[LLM.completion<br/>messages + tools]
    LLM --> Parser[response_to_actions]
    Parser --> Q[pending_actions queue]
    Q --> Action
```

## Writing a new agent

1. Create `openhands/agenthub/my_agent/` with a class that subclasses `Agent` (or `CodeActAgent` to reuse its prompt and tool machinery).
2. Implement `step(state)`. Use `state.history` or `state.view`, call `self.llm.completion(...)`, and return an `Action`.
3. Declare `sandbox_plugins` if you need Jupyter or AgentSkills.
4. Call `Agent.register('MyAgent', MyAgent)` in the package `__init__.py` and import the package from `openhands/agenthub/__init__.py`, or use `classpath` config without touching the repository.
5. Optionally override `config_model` with a subclass of `AgentConfig` for agent-specific settings.
