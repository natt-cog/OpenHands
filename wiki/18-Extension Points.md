18-Extension Points
# Extension Points

OpenHands is designed to be extended without forking. Two patterns cover most cases:

1. **Registries**: classes register under a name and are selected through configuration (agents, runtimes, condensers, routers, security analyzers, plugins).
2. **`get_impl(BaseClass, "pkg.module.Class")`** (`utils/import_utils.py`): a fully qualified class name from config or the environment is imported, checked to be a subclass of the base, cached, and used in place of the default. The enterprise server is built almost entirely on this mechanism.

```mermaid
flowchart LR
    subgraph Registries
        A["Agent.register"]
        R["get_runtime_cls / third_party discovery"]
        C["Condenser.register_config"]
        RT["ROUTER_LLM_REGISTRY"]
        S["SecurityAnalyzers dict"]
        P["ALL_PLUGINS"]
    end
    subgraph get_impl["get_impl overrides"]
        SC["ServerConfig (OPENHANDS_CONFIG_CLS)"]
        CM["ConversationManager"]
        UA["UserAuth"]
        ST["Settings/Secrets/Conversation stores"]
        ML["MonitoringListener"]
        CV["ConversationValidator"]
        MC["OpenHandsMCPConfig"]
        EM["ExperimentManager"]
        GS["Git services"]
    end
```

## Registry-based extensions

| Extension | How to add | Selected by | Page |
|-----------|-----------|-------------|------|
| **Agent** | Subclass `Agent`, call `Agent.register('Name', Cls)`; or `[agent.Name] classpath = "pkg.Cls"` | `default_agent`, `Settings.agent`, `-c` | [4-Agents](4-Agents.md) |
| **Runtime** | Subclass `Runtime`/`ActionExecutionClient`. Put it in `third_party/runtime/impl/<name>/<name>_runtime.py`, or use a full class path | `runtime = "<name or class path>"` | [8.1-Runtime Implementations](8.1-Runtime%20Implementations.md) |
| **Condenser** | Config class with a unique `type`, condenser class, `register_config` | `[condenser] type = ...`, `AgentConfig.condenser` | [7.2-Context Condensers](7.2-Context%20Condensers.md) |
| **LLM router** | Subclass `RouterLLM`, implement `_select_llm`, add to `ROUTER_LLM_REGISTRY` | `[model_routing] router_name` | [6-LLM Layer](6-LLM%20Layer.md) |
| **Security analyzer** | Subclass `SecurityAnalyzer`, add to `security/options.py` | `[security] security_analyzer`, `Settings.security_analyzer` | [13-Security](13-Security.md) |
| **Sandbox plugin** | Subclass `Plugin` + `PluginRequirement`, add to `ALL_PLUGINS` | Agent's `sandbox_plugins` | [8.2-Action Execution Server and Plugins](8.2-Action%20Execution%20Server%20and%20Plugins.md) |
| **Tools** | Add a `ChatCompletionToolParam` in the agent's `tools/` and map it in `function_calling.py`; or expose it through MCP | Agent config flags | [4.1-CodeAct Agent and Tools](4.1-CodeAct%20Agent%20and%20Tools.md) |
| **Prompts** | Jinja templates in the agent's `prompts/`; `system_prompt_filename` | `AgentConfig.system_prompt_filename` | [4-Agents](4-Agents.md) |

## Configuration-only extensions

| Extension | Mechanism |
|-----------|-----------|
| **Microagents** | Markdown files in `microagents/`, `~/.openhands/microagents/`, `<repo>/.openhands/microagents/`, org-level `.openhands` repos, `AGENTS.md`, `.cursorrules` ([7.1-Microagents](7.1-Microagents.md)) |
| **MCP servers** | `[mcp]` in TOML, Settings → MCP in the UI, `/mcp` in the CLI, or `mcp_tools` in a repo microagent ([12-MCP Integration](12-MCP%20Integration.md)) |
| **Repository hooks** | `.openhands/setup.sh`, `.openhands/pre-commit.sh` |
| **Custom secrets** | Settings → Secrets. Exposed as sandbox environment variables and masked in events |
| **Extended config** | `[extended]` / `AgentConfig.extended`: free-form keys for downstream code |

## get_impl override points

| Base class | Default | Override via |
|-----------|---------|--------------|
| `ServerConfig` | `openhands.server.config.server_config.ServerConfig` | `OPENHANDS_CONFIG_CLS` |
| `ConversationManager` | `StandaloneConversationManager` | `ServerConfig.conversation_manager_class` / `CONVERSATION_MANAGER_CLASS` |
| `UserAuth` | `DefaultUserAuth` | `ServerConfig.user_auth_class` |
| `SettingsStore` | `FileSettingsStore` | `ServerConfig.settings_store_class` |
| `SecretsStore` | `FileSecretsStore` | `ServerConfig.secret_store_class` |
| `ConversationStore` | `FileConversationStore` | `ServerConfig.conversation_store_class` |
| `MonitoringListener` | `MonitoringListener` (no-op hooks: `on_session_event`, `on_agent_session_start`, `on_create_conversation`) | `ServerConfig.monitoring_listener_class` |
| `ConversationValidator` | `ConversationValidator` | `OPENHANDS_CONVERSATION_VALIDATOR_CLS` |
| `OpenHandsMCPConfig` | `OpenHandsMCPConfig` | `OPENHANDS_MCP_CONFIG_CLS` |
| `ExperimentManager` | `ExperimentManager` (applies `exp_config.json` overrides to the agent config) | `OPENHANDS_EXPERIMENT_MANAGER_CLS` |
| `GitHubService` / `GitLabService` / `BitBucketService` | OSS services | `OPENHANDS_GITHUB_SERVICE_CLS`, `OPENHANDS_GITLAB_SERVICE_CLS`, `OPENHANDS_BITBUCKET_SERVICE_CLS` |
| `Runtime` | — | `config.runtime = "pkg.Cls"` |
| `Agent` | — | `[agent.X] classpath` |

## Programmatic embedding

Python code can drive OpenHands directly, as the resolver and the evaluation harnesses do:

```python
from openhands.core.config import load_openhands_config
from openhands.core.main import run_controller
from openhands.events.action import MessageAction
import asyncio

config = load_openhands_config()
state = asyncio.run(run_controller(config, MessageAction(content="Write hello.py")))
```

For finer control, compose `create_runtime`, `create_agent`, `create_memory`, and `create_controller` from `core/setup.py`, and subscribe your own callbacks to `runtime.event_stream`.

## Critic

`openhands/critic/` defines `BaseCritic.evaluate(events, git_patch) -> CriticResult(score, message)`, with `success = score >= 0.5`. `AgentFinishedCritic` is the reference implementation. Critics give evaluation and resolver pipelines a hook for scoring trajectories.
