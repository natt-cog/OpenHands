15-Documentation Coverage Map
# Documentation Coverage Map

Every page of the official docs (`docs/usage/`, navigation in `docs/docs.json`) and where its features are explained from source in this wiki.

## Getting started and usage

| Doc | Wiki section |
|---|---|
| `about.mdx`, `getting-started.mdx`, `installation.mdx` | [1-Overview], [13-Interfaces] (GUI mode) |
| `key-features.mdx` (Chat, Changes, VS Code, Terminal, Jupyter, App, Browser) | [13-Interfaces] GUI mode, [5-Runtime Architecture], [5.6-Runtime Plugins and Image Build] |
| `agents.mdx` | [3-Agent System], [3.1-CodeActAgent and the Agent Hub] |
| `common-settings.mdx` (secrets manager) | [12-Feedback and Privacy] → Secret handling |
| `configuration-options.mdx` | [8-Configuration System], [8.1-config.toml Reference] |
| `confirmation-mode.mdx` | [6-Security Analyzers and Confirmation Mode] |
| `mcp.mdx`, `search-engine-setup.mdx` | [7-Model Context Protocol] |
| `feedback.mdx` | [12-Feedback and Privacy] |
| `faqs.mdx` (safety, file storage, dev tools) | [6-Security Analyzers and Confirmation Mode], [9.2-Storage], [3.4-Microagents and the .openhands Folder] (setup script) |
| `local-setup.mdx`, `windows-without-wsl.mdx` | [14-Development, Debugging and Troubleshooting], [5.3-Local and CLI Runtimes] |
| `troubleshooting/troubleshooting.mdx` | [14-Development, Debugging and Troubleshooting] |

## LLMs (`docs/usage/llms/`)

| Doc | Wiki section |
|---|---|
| `llms.mdx` (model recommendations, retries) | [4-LLM Layer], [4.2-Retries, Named LLM Configs, Model Routing and Cost Control] |
| `azure-llms.mdx`, `google-llms.mdx`, `groq.mdx`, `litellm-proxy.mdx`, `moonshot.mdx`, `openai-llms.mdx`, `openhands-llms.mdx`, `openrouter.mdx` | [4.1-LLM Providers, API and Self-Hosted] |
| `local-llms.mdx` (Ollama, LM Studio, vLLM, SGLang) | [4.1-LLM Providers, API and Self-Hosted] self-hosted section |
| `custom-llm-configs.mdx` | [4.2-Retries, Named LLM Configs, Model Routing and Cost Control], [8.1-config.toml Reference] |

## Runtimes (`docs/usage/runtimes/`)

| Doc | Wiki section |
|---|---|
| `overview.mdx`, `architecture/runtime.mdx` | [5-Runtime Architecture] |
| `docker.mdx` | [5.1-Docker Runtime] |
| `remote.mdx` | [5.2-Remote Runtime] |
| `local.mdx` | [5.3-Local and CLI Runtimes] |
| `e2b.mdx`, `runloop.mdx`, `daytona.mdx`, `modal.mdx` | [5.5-Third-Party Runtimes] |
| Kubernetes (`openhands/runtime/impl/kubernetes/README.md`) | [5.4-Kubernetes Runtime] |

## Prompting and microagents (`docs/usage/prompting/`)

| Doc | Wiki section |
|---|---|
| `microagents-overview.mdx`, `microagents-repo.mdx`, `microagents-keyword.mdx`, `microagents-org.mdx`, `microagents-public.mdx` | [3.4-Microagents and the .openhands Folder] |
| `repository.mdx` (microagents, `setup.sh`, `pre-commit.sh`) | [3.4-Microagents and the .openhands Folder] |
| `prompting-best-practices.mdx` | Guidance only (specific, scoped tasks); the prompt pipeline it relies on is in [3.3-Memory, Condensers and Prompt Construction] |

## How-to (`docs/usage/how-to/`)

| Doc | Wiki section |
|---|---|
| `gui-mode.mdx`, `cli-mode.mdx`, `headless-mode.mdx`, `github-action.mdx` | [13-Interfaces] |
| `websocket-connection.mdx` | [9-Server and API] → WebSocket protocol |
| `custom-sandbox-guide.mdx` | [5.1-Docker Runtime], [5.6-Runtime Plugins and Image Build] |
| `evaluation-harness.mdx` | [11-Evaluation Harness] |
| `debugging.mdx`, `development-overview.mdx` | [14-Development, Debugging and Troubleshooting] |
| `architecture/backend.mdx` | [2-System Architecture], [9-Server and API] |

## Cloud (`docs/usage/cloud/`)

| Doc | Wiki section |
|---|---|
| `openhands-cloud.mdx`, `cloud-ui.mdx`, `cloud-api.mdx` | [10-SaaS and Enterprise] |
| `github-installation.mdx`, `gitlab-installation.mdx`, `bitbucket-installation.mdx` | [10-SaaS and Enterprise] → Git providers |
| `slack-installation.mdx` | [10-SaaS and Enterprise] → Slack |
| `project-management/jira-integration.mdx`, `jira-dc-integration.mdx`, `linear-integration.mdx` | [10-SaaS and Enterprise] → Project management |

## Known docs/source discrepancies

| Topic | Docs | Source |
|---|---|---|
| LLM retry defaults | 4 retries, min 5 s, max 30 s, multiplier 2 (`llms.mdx`) | `LLMConfig`: `num_retries=5`, `retry_min_wait=8`, `retry_max_wait=64`, `retry_multiplier=8` |
