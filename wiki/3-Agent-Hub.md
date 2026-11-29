3-Agent Hub
# Agent Hub

[Agent](../openhands/controller/agent.py) defines registration, configuration, LLM access, plugin requirements, and the step contract. [agenthub/__init__.py](../openhands/agenthub/__init__.py) imports built-in packages so they register. `create_agent` in [core/setup.py](../openhands/core/setup.py) resolves the configured name through the registry.

## Built-ins

| Agent | Role |
| --- | --- |
| [CodeActAgent](3.1-CodeAct-Agent.md) | General-purpose software agent using typed tool calls |
| [BrowsingAgent and VisualBrowsingAgent](3.2-Browsing-Agents.md) | Specialized browser task loops |
| [ReadOnlyAgent, LocAgent, DummyAgent](3.3-Specialized-Agents.md) | Restricted workflows and deterministic testing |

## Integration boundary

An agent picks an action based on state; it does not own the event loop. Plugin requirements are declared by the agent and fulfilled through runtime setup. MCP tools are attached after connecting the appropriate clients, and their results are observations like other tool results. A new agent should reuse the same action vocabulary when possible.

## Agent selection and execution

```mermaid
classDiagram
    Agent <|-- CodeActAgent
    Agent <|-- BrowsingAgent
    Agent <|-- VisualBrowsingAgent
    Agent <|-- DummyAgent
    CodeActAgent <|-- ReadOnlyAgent
    CodeActAgent <|-- LocAgent
```

`Agent.register` associates a name with a class; `Agent.get_cls` resolves that name and `Agent.list_agents` exposes the known choices. [register_custom_agents](../openhands/core/config/utils.py) supports class paths in named config. [create_agent](../openhands/core/setup.py) gets that class's effective config and passes it the LLM registry. A controller always consumes the same step contract, whether the next action came from a general model turn, browser-specific parsing, or a scripted fixture. Invalid names or unresolved class paths fail before the first step; missing tool support can instead surface only when a valid action reaches a particular runtime.

| Key | Default | Effect |
| --- | --- | --- |
| `core.default_agent` | `CodeActAgent` | Select a registered class. |
| `agent.classpath` | Unset | Optional custom class registration. |
| `agent.llm_config` | Unset | Named model override for consumers of the base agent config. |

See [AgentConfig](../openhands/core/config/agent_config.py) and [config.template.toml](../config.template.toml).
