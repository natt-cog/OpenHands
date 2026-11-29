20-Extension Points

# Extension Points

OpenHands lets you add or swap almost every major component without forking the core. The extension mechanisms fall into four groups:

1. **Name registries.** A dictionary maps a short name to a class: agents, runtimes, condensers, security analyzers, model routers.
2. **Class-path injection through `get_impl`.** `openhands/utils/import_utils.py:get_impl(base_cls, "pkg.module.Class")` imports a class from a dotted path and checks that it subclasses `base_cls`. Environment variables or `ServerConfig` fields supply the path. This is how the `enterprise/` package replaces stores, auth and conversation management.
3. **Declarative content.** Microagents, MCP server configs, repository setup scripts and prompt templates.
4. **Configuration sections.** See [Configuration](17-Configuration.md).

```mermaid
flowchart LR
    subgraph Registries
        AR["Agent._registry (Agent.register)"]
        RR["_ALL_RUNTIME_CLASSES + third_party"]
        CR["Condenser.register_config"]
        SR["SecurityAnalyzers dict"]
        LR["ROUTER_LLM_REGISTRY"]
    end
    subgraph GetImpl["get_impl class paths"]
        SC["ServerConfig: stores, conversation manager, user auth, monitoring"]
        ENV["Env vars: OPENHANDS_CONFIG_CLS, CONVERSATION_MANAGER_CLASS, OPENHANDS_CONVERSATION_VALIDATOR_CLS, OPENHANDS_EXPERIMENT_MANAGER_CLS, OPENHANDS_MCP_CONFIG_CLS"]
    end
    subgraph Content
        MA["Microagents (.md)"]
        MCP["MCP servers"]
        SETUP[".openhands/setup.sh, pre-commit.sh"]
        PROMPTS["Jinja prompt templates"]
    end
```

# Summary table

| What to extend | Mechanism | Base class / contract | Selected by | Page |
|---|---|---|---|---|
| Agent | `Agent.register(name, cls)` | `openhands.controller.agent.Agent` (implement `step(state) -> Action`) | `default_agent`, `-c/--agent-cls`, `Settings.agent`, or `[agent.Name] classpath = "pkg.Mod.Cls"` | [Agents](5-Agents.md) |
| Runtime / sandbox | `_ALL_RUNTIME_CLASSES` in `openhands/runtime/__init__.py`, `third_party.runtime.impl.<name>.<name>_runtime`, or any class path | `openhands.runtime.base.Runtime` (usually `ActionExecutionClient`) | `runtime` config key (`RUNTIME` env) | [Runtime Implementations](8.3-Runtime-Implementations.md) |
| Runtime plugin | `PluginRequirement` / `Plugin` | `openhands/runtime/plugins/requirement.py` | `Agent.sandbox_plugins` | [Runtime Plugins](8.5-Runtime-Plugins.md) |
| Sandbox image | Base image + generated Dockerfile | `runtime_templates/Dockerfile.j2` | `sandbox.base_container_image`, `sandbox.runtime_container_image`, `sandbox.runtime_extra_deps` | [Image Builder](8.4-Runtime-Image-Builder.md) |
| Condenser | `Condenser.register_config(ConfigType)` | `openhands.memory.condenser.condenser.Condenser` (`condense(view)`), or `RollingCondenser` | `[condenser] type = ...` / agent `condenser` config | [Condensers](7.2-Condensers.md) |
| Security analyzer | `SecurityAnalyzers` dict in `openhands/security/options.py` | `openhands.security.analyzer.SecurityAnalyzer` (`security_risk(action)`) | `security.security_analyzer` / `Settings.security_analyzer` | [Security](10-Security-Analyzers-and-Confirmation-Mode.md) |
| LLM router | `ROUTER_LLM_REGISTRY[name] = cls` | `openhands.llm.router.base.RouterLLM` (`_select_llm`) | `[model_routing] router_name` (default `noop_router`) | [Model Routing](6.3-Model-Routing.md) |
| LLM provider | LiteLLM model string | `LLMConfig` (`model`, `base_url`, `api_key`, `custom_llm_provider`, ...) | `[llm]`, `[llm.<name>]` | [LLM Layer](6-LLM-Layer.md) |
| File storage backend | `get_file_store(type, ...)` in `openhands/storage/__init__.py` | `openhands.storage.files.FileStore` (`write`, `read`, `list`, `delete`) | `file_store` = `local` / `memory` / `s3` / `google_cloud`, plus optional web-hook wrappers | [Storage](12-Storage.md) |
| Conversation / settings / secrets store | `get_impl` from `ServerConfig` | `ConversationStore`, `SettingsStore`, `SecretsStore` (each has `get_instance(config, user_id)`) | `ServerConfig.conversation_store_class`, `settings_store_class`, `secret_store_class` | [Storage](12-Storage.md) |
| Conversation manager | `get_impl` | `openhands.server.conversation_manager.conversation_manager.ConversationManager` | `CONVERSATION_MANAGER_CLASS` env (default `StandaloneConversationManager`; also `DockerNestedConversationManager`) | [Sessions](11.2-Sessions-and-Conversation-Management.md) |
| User authentication | `get_impl` in `get_user_auth` | `openhands.server.user_auth.user_auth.UserAuth` | `ServerConfig.user_auth_class` (default `DefaultUserAuth`) | [Authentication](11.3-Authentication-and-User-Context.md) |
| Conversation access validation | `create_conversation_validator()` | `openhands.storage.conversation.conversation_validator.ConversationValidator` | `OPENHANDS_CONVERSATION_VALIDATOR_CLS` env | [Authentication](11.3-Authentication-and-User-Context.md) |
| Monitoring | `get_impl` | `openhands.server.monitoring.MonitoringListener` (`on_session_event`, `on_agent_session_start`, `on_create_conversation`) | `ServerConfig.monitoring_listener_class` | [Server](11-Server.md) |
| Whole server config | `get_impl` | `openhands.server.config.server_config.ServerConfig` | `OPENHANDS_CONFIG_CLS` env | [Server](11-Server.md) |
| Experiments / A-B tests | `get_impl` | `openhands.experiments.experiment_manager.ExperimentManager` (`run_conversation_variant_test`, ...) | `OPENHANDS_EXPERIMENT_MANAGER_CLS` env | [Enterprise](18-Enterprise-Server.md) |
| Default MCP servers | `get_impl` | `openhands.core.config.mcp_config.OpenHandsMCPConfig` (`create_default_mcp_server_config`) | `OPENHANDS_MCP_CONFIG_CLS` env | [MCP Integration](9-MCP-Integration.md) |
| External tools | MCP servers (SSE, SHTTP, stdio) | MCP protocol | `[mcp]` config, user Settings `mcp_config`, microagent `mcp_tools` | [MCP Integration](9-MCP-Integration.md) |
| Domain knowledge / instructions | Microagents (Markdown + front-matter) | `BaseMicroagent` types: repo, knowledge (with `triggers`), task (with `inputs`) | Files in `microagents/`, `~/.openhands/microagents/`, `<repo>/.openhands/microagents/` | [Microagents](7.3-Microagents.md) |
| Repository bootstrap | `.openhands/setup.sh`, `.openhands/pre-commit.sh` | Shell scripts | Present in the cloned repo (`Runtime.maybe_run_setup_script`, `maybe_setup_git_hooks`) | [Runtime Base](8.1-Runtime-Base-and-Lifecycle.md) |
| Git provider | Service classes + `ProviderType` | `GitService` protocol in `openhands/integrations/service_types.py` | Provider tokens | [Git Providers](13-Git-Provider-Integrations.md) |
| Extra HTTP routes | `app.include_router` on `openhands.server.app.app` | FastAPI `APIRouter` | Wrapper server module (as `enterprise/saas_server.py` does) | [Enterprise](18-Enterprise-Server.md) |
| Extended config | `[extended]` section → `ExtendedConfig` | Free-form dict | `config.toml` | [Configuration Reference](17.1-Configuration-Reference.md) |

# Adding a new agent

```python
from openhands.controller.agent import Agent
from openhands.controller.state.state import State
from openhands.events.action import Action, MessageAction, AgentFinishAction
from openhands.runtime.plugins import AgentSkillsRequirement, JupyterRequirement

class MyAgent(Agent):
    VERSION = '1.0'
    sandbox_plugins = [AgentSkillsRequirement(), JupyterRequirement()]

    def step(self, state: State) -> Action:
        # inspect state.history, call self.llm.completion(...), return an Action
        return AgentFinishAction()

Agent.register('MyAgent', MyAgent)
```

- Built-in agents register themselves in their package `__init__.py`. `openhands/agenthub/__init__.py` imports them all.
- An external agent can be registered from config alone:

  ```toml
  [agent.MyAgent]
  classpath = "my_pkg.agents.MyAgent"
  ```

  `register_custom_agents` in `openhands/core/config/utils.py` calls `get_impl(Agent, classpath)` and then `Agent.register`.
- Set `config_model` to a subclass of `AgentConfig` to add agent-specific options. `sandbox_plugins` declares which plugins the runtime must start. `get_system_message()` and `prompt_manager` give you the Jinja prompt templates in your agent's `prompts/` directory (`openhands/utils/prompt.py`).
- Any agent can be delegated to with `AgentDelegateAction(agent='MyAgent', inputs={...})`. See [Agent Delegation](4.3-Agent-Delegation.md).

# Adding a new runtime

1. Subclass `ActionExecutionClient` (`openhands/runtime/impl/action_execution/action_execution_client.py`). Implement `connect()` to start or attach a sandbox that runs `openhands/runtime/action_execution_server.py`, set `action_execution_server_url`, and implement `close()`. Inherited methods do the rest over HTTP.
2. Make it selectable in one of these ways:
   - add it to `_ALL_RUNTIME_CLASSES`;
   - put it at `third_party/runtime/impl/<name>/<name>_runtime.py` (the Daytona, E2B, Modal and Runloop runtimes work this way), which `get_runtime_cls` discovers by name;
   - set `runtime = "my_pkg.MyRuntime"`.
3. Runtimes that do not use the action execution server (like `CLIRuntime`) override `run`, `read`, `write`, `edit`, `run_ipython`, `browse`, `browse_interactive` and `call_tool_mcp` directly.

# Adding a condenser

1. Define a pydantic config with a unique `type` literal and add it to the `CondenserConfig` union in `openhands/core/config/condenser_config.py`.
2. Implement `Condenser.condense(view) -> View | Condensation`, or subclass `RollingCondenser`, and a `from_config(config, llm_registry)` classmethod.
3. Call `MyCondenser.register_config(MyCondenserConfig)` so that `Condenser.from_config` can build it.

# Replacing server infrastructure (multi-tenant deployments)

The enterprise server shows the pattern:

```mermaid
flowchart TB
    OSS["openhands.server (open source)"] -->|"get_impl via ServerConfig"| IMPL["Implementations"]
    IMPL --> A["SaaSServerConfig (OPENHANDS_CONFIG_CLS)"]
    IMPL --> B["SaasSettingsStore / SaasSecretsStore / SaasConversationStore (SQL)"]
    IMPL --> C["SaasNestedConversationManager / ClusteredConversationManager"]
    IMPL --> D["SaasUserAuth (Keycloak)"]
    IMPL --> E["SaaS ExperimentManager, ConversationValidator, MonitoringListener"]
    WRAP["enterprise/saas_server.py"] -->|"include_router, middleware"| OSS
```

Because these classes are resolved when `openhands/server/shared.py` is imported, the environment variables must be set before the server module loads. See [Enterprise Server](18-Enterprise-Server.md).

# Customizing behavior without code

| Goal | How |
|---|---|
| Add project-specific instructions | Create `.openhands/microagents/repo.md` (or `AGENTS.md`, `.cursorrules`) in the repository. |
| Add on-demand expertise | Create a knowledge microagent with `triggers: [keyword]`. |
| Prepare the sandbox environment | Add `.openhands/setup.sh` to the repository. |
| Use custom tools | Configure MCP servers in `[mcp]` or in the UI's MCP settings. |
| Use a different/cheaper model for some agents | `[llm.cheap]` + `[agent.BrowsingAgent] llm_config = "cheap"`. |
| Route images to a multimodal model | `[model_routing] router_name = "multimodal_router"` with an LLM section marked `for_routing = true`. |
| Turn agent tools on or off | `AgentConfig` flags such as `enable_browsing`, `enable_jupyter`, `enable_llm_editor`, `enable_mcp`, `enable_think`, `enable_finish`, `enable_condensation_request` (see [CodeAct Agent](5.1-CodeAct-Agent.md)). |
| Require approval for risky actions | `security.confirmation_mode = true`, optionally with `security.security_analyzer = "llm"` or `"invariant"`. |
