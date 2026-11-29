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
