18-Extension Points
# Extension Points

OpenHands is designed to be extended without forking. Most hooks are either **name registries** selected from configuration or **class paths** loaded with `openhands.utils.import_utils.get_impl(base_cls, "module.Class")`, which imports the class and checks that it subclasses the base.

## Overview

```mermaid
flowchart TB
    subgraph Config["config.toml / settings"]
        A1["agent name or classpath"]
        A2["runtime name"]
        A3["condenser type"]
        A4["model_routing router"]
        A5["security_analyzer"]
        A6["mcp servers"]
    end
    subgraph Env["environment variables"]
        E1["CONVERSATION_MANAGER_CLASS"]
        E2["OPENHANDS_CONFIG_CLS"]
        E3["OPENHANDS_*_SERVICE_CLS"]
        E4["OPENHANDS_MCP_CONFIG_CLS"]
        E5["OPENHANDS_CONVERSATION_VALIDATOR_CLS"]
        E6["OPENHANDS_EXPERIMENT_MANAGER_CLS"]
    end
    subgraph Files["files"]
        F1[".openhands/microagents/*.md"]
        F2[".openhands/setup.sh, pre-commit.sh"]
        F3["third_party/runtime/impl/*"]
    end
    Config --> Core["OpenHands core"]
    Env --> Core
    Files --> Core
```

## Agents

- Subclass `openhands.controller.agent.Agent`, implement `step(state) -> Action` (and optionally `reset`, `get_system_message`), declare `sandbox_plugins`.
- Register with `Agent.register("MyAgent", MyAgent)` (built-ins do this in `openhands/agenthub/__init__.py`), or set `[agent.MyAgent] classpath = "my_pkg.MyAgent"`; `register_custom_agents` loads it with `get_impl`.
- Select with `default_agent`, `-c MyAgent` or the UI agent setting. Delegation uses the same registry.
- Add tools by defining `ChatCompletionToolParam` specs and mapping tool calls to actions (see [Tools and Function Calling](5.3-Tools%20and%20Function%20Calling.md)).

## LLMs and routing

- Any LiteLLM model string works (`[llm] model = "provider/model"`); named groups such as `[llm.draft]` are referenced by agents, condensers and routers.
- `[model_routing] router_name` selects a `RouterLLM` subclass (`openhands/llm/router/`); new routers subclass `RouterLLM` and implement `_select_llm`.

## Context

- **Condensers**: create a `CondenserConfig` subclass and a `Condenser` subclass (`RollingCondenser` for rolling summaries), then call `MyCondenser.register_config(MyCondenserConfig)` so `Condenser.from_config` can build it.
- **Microagents**: add Markdown files to `.openhands/microagents/` in a repository, the `.openhands` organization repository, `~/.openhands/microagents/` or the global `microagents/` directory; knowledge microagents use `triggers`, task microagents use `inputs`. `.cursorrules` and `AGENTS.md` are also read as repository instructions.
- **Prompts**: agents load Jinja templates through `PromptManager`; `AgentConfig.system_prompt_filename` chooses an alternative system prompt.

## Runtimes

- Subclass `Runtime` (usually `ActionExecutionClient` so the sandbox server can be reused), implement `connect`, `close` and the URL properties, and register it in `openhands/runtime/__init__.py` or place it in `third_party/runtime/impl/<name>/<name>_runtime.py`, where `get_runtime_cls` discovers it (Daytona, E2B, Modal and Runloop ship this way).
- Unknown names are also imported as a fully qualified class path.
- Sandbox plugins implement `PluginRequirement` and `Plugin.initialize/run` (see [Sandbox Plugins and Browser](8.4-Sandbox%20Plugins%20and%20Browser.md)).
- Custom images: `sandbox.base_container_image`, `sandbox.runtime_container_image`, `sandbox.runtime_extra_deps`, `sandbox.runtime_startup_env_vars`.

## Tools through MCP

Add `[mcp] sse_servers`, `stdio_servers` or `shttp_servers`, use `/mcp add` in the CLI or the settings UI; microagents can also declare `mcp_tools`. Tools become available to every MCP-aware agent (see [Model Context Protocol](9-Model%20Context%20Protocol.md)).

## Security

Subclass `SecurityAnalyzer` (`security_risk`, `handle_api_request`, `close`) and add it to `SecurityAnalyzers` in `openhands/security/options.py`; select with `[security] security_analyzer`.

## Server and storage

| Hook | Configured by | Base class |
|---|---|---|
| Server configuration | `OPENHANDS_CONFIG_CLS` | `ServerConfig` |
| Settings store | `ServerConfig.settings_store_class` | `SettingsStore` |
| Secrets store | `ServerConfig.secret_store_class` | `SecretsStore` |
| Conversation metadata store | `ServerConfig.conversation_store_class` | `ConversationStore` |
| Conversation manager | `CONVERSATION_MANAGER_CLASS` / `ServerConfig.conversation_manager_class` | `ConversationManager` |
| Monitoring | `ServerConfig.monitoring_listener_class` | `MonitoringListener` |
| User authentication | `ServerConfig.user_auth_class` | `UserAuth` |
| Conversation access validation | `OPENHANDS_CONVERSATION_VALIDATOR_CLS` | `ConversationValidator` |
| Experiments and A/B tests | `OPENHANDS_EXPERIMENT_MANAGER_CLS` | `ExperimentManager` |
| MCP server config | `OPENHANDS_MCP_CONFIG_CLS` | `OpenHandsMCPConfig` |
| File storage | `file_store` = `local`, `s3`, `google_cloud`, `memory`; optional web-hook wrapper | `FileStore` |
| Git providers | `OPENHANDS_GITHUB_SERVICE_CLS`, `OPENHANDS_GITLAB_SERVICE_CLS`, `OPENHANDS_BITBUCKET_SERVICE_CLS` | `GitHubService`, `GitLabService`, `BitBucketService` |

`server/app.py` exposes a plain FastAPI `app`, so embedding applications can add routers or middleware; the `enterprise/` server uses these hooks.

## Repository-level hooks

- `.openhands/setup.sh` runs in the sandbox after cloning.
- `.openhands/pre-commit.sh` is installed as a git pre-commit hook.
- `.openhands/microagents/repo.md` gives always-on repository instructions (created by `/init` in the CLI).

## Programmatic use

`openhands.core.main.run_controller` and the factories in `openhands/core/setup.py` let other programs run agents headlessly with their own configuration, initial action and automatic user responses, as the resolver and evaluation harnesses do.
