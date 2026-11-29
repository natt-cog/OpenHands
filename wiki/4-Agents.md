4-Agents
# Agents (agenthub)

Package: `openhands/agenthub/`

An agent is a policy that maps the current `State` to the next `Action`. Agents subclass `openhands.controller.agent.Agent` and implement `step(state) -> Action`. Everything else is handled by the controller (looping, limits, persistence) and the runtime (execution).

## The Agent base class

`controller/agent.py`:

| Member | Description |
|--------|-------------|
| `sandbox_plugins: list[PluginRequirement]` | Plugins the runtime must start in the sandbox for this agent (for example Jupyter or AgentSkills) |
| `config_model` | Pydantic config class (`AgentConfig` by default) |
| `__init__(config, llm_registry)` | Obtains `self.llm` from `llm_registry.get_llm_from_agent_config('agent', config)` |
| `prompt_manager` | Lazily created `PromptManager` that renders Jinja2 templates |
| `get_system_message()` | Builds the `SystemMessageAction` (system prompt + `tools`), which the controller publishes first |
| `step(state)` | **Abstract.** Returns the next action |
| `reset()` | Clears per-task state |
| `set_mcp_tools(tools)` | Appends MCP tool schemas to `self.tools` |
| `register` / `get_cls` / `list_agents` | Class-level registry |

## Registered agents

`openhands/agenthub/__init__.py` imports every sub-package, and each one calls `Agent.register(...)`:

| Name | Class | Base | Purpose |
|------|-------|------|---------|
| `CodeActAgent` | `codeact_agent/codeact_agent.py` | `Agent` | Default generalist agent. Acts through tool calls for bash, IPython, file edit, browser, think, finish, task tracker, and MCP |
| `ReadOnlyAgent` | `readonly_agent/readonly_agent.py` | `CodeActAgent` | Safe exploration. Tools are limited to `think`, `finish`, `grep`, `glob`, `view`. MCP tools are ignored |
| `LocAgent` | `loc_agent/loc_agent.py` | `CodeActAgent` | Code localization with `search_code_snippets`, `get_entity_contents`, and `explore_tree_structure` tools |
| `BrowsingAgent` | `browsing_agent/browsing_agent.py` | `Agent` | Text-based web agent built on BrowserGym's `HighLevelActionSet` (accessibility tree) |
| `VisualBrowsingAgent` | `visualbrowsing_agent/visualbrowsing_agent.py` | `Agent` | Screenshot / set-of-marks-based browsing agent |
| `DummyAgent` | `dummy_agent/agent.py` | `Agent` | Replays a fixed script of actions and checks expected observations. Used for testing |

The default agent is set by `default_agent` in config (`OH_DEFAULT_AGENT` → `CodeActAgent`) and can be overridden per user in `Settings.agent`.

## How an agent produces actions

```mermaid
flowchart LR
    S["State (history, flags)"] --> C["Condenser.condensed_history"]
    C -- "View" --> CM["ConversationMemory.process_events"]
    C -- "Condensation" --> CA["return CondensationAction"]
    CM --> MSG["list[Message] (+prompt caching)"]
    MSG --> L["LLM.completion(messages, tools)"]
    L --> P["response_to_actions()"]
    P --> Q["pending_actions deque"]
    Q --> A["Action"]
```

Function-calling agents (CodeAct and its subclasses) follow this pipeline:

1. Return the next queued action, if any.
2. Ask the condenser for a `View` of the history. If it returns a `Condensation`, return that action immediately.
3. Convert events to LLM messages with `ConversationMemory`. This handles the system message, tool-call pairing, microagent recall content, image handling, and truncation to `max_message_chars`.
4. Call the LLM with `tools=check_tools(self.tools, llm.config)` and `extra_body.metadata` (session and trace data for LiteLLM proxies).
5. Map every tool call to an `Action` (`function_calling.response_to_actions`). Each action gets `ToolCallMetadata(tool_call_id, function_name, model_response, total_calls_in_response)` and the `response_id`. A response without tool calls becomes `MessageAction(wait_for_response=True)`.

## Prompt templates

Each agent has a `prompts/` directory of Jinja2 templates that `PromptManager` (`utils/prompt.py`) loads:

| Template | Use |
|----------|-----|
| `system_prompt.j2` (or `system_prompt_long_horizon.j2` when plan mode is enabled, `system_prompt_interactive.j2`, `system_prompt_tech_philosophy.j2`) | System message |
| `user_prompt.j2` | Optional example user message |
| `additional_info.j2` | Renders the `RecallObservation` workspace context: repository, runtime hosts, date, custom secrets, conversation instructions |
| `microagent_info.j2` | Renders triggered knowledge microagents |
| `in_context_learning_example*.j2` | Few-shot examples used when emulating function calling |
| `security_risk_assessment.j2` | Instructions for the LLM to label each action with `security_risk` |

`AgentConfig.system_prompt_filename` selects the system template. `resolved_system_prompt_filename` switches to the long-horizon prompt when `enable_plan_mode` is on and the default filename is in use.

## Writing a new agent

1. Create `openhands/agenthub/my_agent/` with a subclass of `Agent` (or of `CodeActAgent` to reuse the tool pipeline).
2. Implement `step`. Optionally set `sandbox_plugins` and override `prompt_manager`.
3. Register it with `Agent.register('MyAgent', MyAgent)` in the package `__init__.py` and import that package from `agenthub/__init__.py`. Agents outside the tree can instead use `[agent.MyAgent] classpath = "pkg.mod.MyAgent"` in `config.toml`.

See [4.1-CodeAct Agent and Tools](4.1-CodeAct%20Agent%20and%20Tools.md) for the default agent's tool set.
