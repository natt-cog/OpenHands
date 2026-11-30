1-Overview

# Overview

OpenHands is a platform for AI software-development agents. An agent receives a task in natural language, uses a large language model (LLM) to decide on actions, and runs those actions (shell commands, file edits, Python code, web browsing, MCP tool calls) in a sandboxed environment until the task is done. Users interact through a web UI, a terminal CLI, a headless command, a GitHub Actions resolver, or an HTTP/WebSocket API.

This wiki describes the architecture of this repository based on its source code.

## What the system does

- Runs an **agent loop**: an `AgentController` asks an `Agent` for the next `Action`, a `Runtime` executes it, and the resulting `Observation` is fed back.
- Connects to many LLM providers through **LiteLLM**, with retries, cost tracking, prompt caching and function calling (native or emulated).
- Executes actions in an **isolated sandbox** (Docker container by default; also local process, remote runtime API, Kubernetes, or third-party sandboxes) through an HTTP **action execution server** running inside it.
- Records every step in an **event stream** that is persisted, replayable and streamed to the UI.
- Adds context through **microagents** (Markdown knowledge files) and controls context size with **condensers**.
- Integrates with **GitHub, GitLab and Bitbucket** (cloning, PRs, suggested tasks) and with **MCP** servers.

## Repository layout

| Path | Content |
|---|---|
| `openhands/core/` | Configuration models and loading, schemas, logging, `main.py` headless entry, `setup.py` factories, agent loop helper |
| `openhands/controller/` | `AgentController`, `Agent` base class, `State`, control flags, stuck detection, replay |
| `openhands/agenthub/` | Built-in agents: `CodeActAgent`, `ReadOnlyAgent`, `LocAgent`, `BrowsingAgent`, `VisualBrowsingAgent`, `DummyAgent` |
| `openhands/events/` | Event classes (actions, observations), `EventStream`, `EventStore`, serialization |
| `openhands/llm/` | `LLM` wrapper, registry, metrics, function-call conversion, routers |
| `openhands/memory/` | `Memory` (recall, microagents), `ConversationMemory` (events → messages), `View`, condensers |
| `openhands/microagent/` | Microagent model and loader |
| `openhands/runtime/` | `Runtime` base, implementations, action execution server, plugins, browser, image builder, MCP proxy |
| `openhands/mcp/` | MCP client utilities |
| `openhands/security/` | Security analyzers |
| `openhands/server/` | FastAPI + Socket.IO server, routes, sessions, conversation managers |
| `openhands/storage/` | File stores and settings, secrets and conversation stores |
| `openhands/integrations/` | Git provider services, VS Code extension |
| `openhands/cli/` | Interactive terminal app |
| `openhands/resolver/` | Issue and PR resolver |
| `frontend/` | React web UI |
| `openhands-ui/` | Reusable UI component library |
| `microagents/` | Public microagents shipped with OpenHands |
| `containers/`, `docker-compose.yml`, `kind/` | App and dev images, compose file, local Kubernetes |
| `third_party/runtime/` | Optional Daytona, E2B, Modal, Runloop runtimes |
| `enterprise/` | OpenHands Cloud server (separate license) |
| `evaluation/` | Benchmarks and evaluation harness |
| `tests/` | Unit, runtime and end-to-end tests |
| `docs/` | User documentation site |

## Wiki pages

| Page | Topic |
|---|---|
| [2-System Architecture](2-System_Architecture.md) | Components and the main data flows |
| [3-Configuration](3-Configuration.md) | `OpenHandsConfig`, TOML, environment variables |
| [4-Event System](4-Event_System.md), [4.1](4.1-Actions_and_Observations.md) | Events, actions, observations, persistence |
| [5-Agent Controller](5-Agent_Controller.md), [5.1](5.1-State_Control_Flags_and_Stuck_Detection.md) | Agent loop, state, limits, stuck detection |
| [6-Agents](6-Agents.md), [6.1](6.1-CodeActAgent_and_Tools.md) | Agent API, built-in agents, tools |
| [7-LLM Layer](7-LLM_Layer.md) | LLM wrapper, registry, routing, metrics |
| [8-Memory and Context Management](8-Memory_and_Context_Management.md), [8.1](8.1-Condensers.md) | Recall, prompt building, condensers |
| [9-Microagents](9-Microagents.md) | Knowledge, repository and task microagents |
| [10-Runtime](10-Runtime.md), [10.1](10.1-Action_Execution_Server.md), [10.2](10.2-Runtime_Implementations.md), [10.3](10.3-Runtime_Images_and_Plugins.md) | Sandboxes and action execution |
| [11-MCP Integration](11-MCP_Integration.md) | MCP client and server |
| [12-Security Analysis](12-Security_Analysis.md) | Confirmation mode and analyzers |
| [13-Server](13-Server.md), [13.1](13.1-Conversation_Management_and_Sessions.md), [13.2](13.2-REST_API_and_WebSocket_Protocol.md) | Web backend |
| [14-Storage](14-Storage.md) | Persistence |
| [15-Git Provider Integrations](15-Git_Provider_Integrations.md) | GitHub, GitLab, Bitbucket |
| [16-Frontend](16-Frontend.md) | React UI |
| [17-CLI and Headless Mode](17-CLI_and_Headless_Mode.md) | Terminal and headless use |
| [18-Issue Resolver](18-Issue_Resolver.md) | Automatic issue and PR fixing |
| [19-Deployment, Enterprise and Evaluation](19-Deployment_Enterprise_and_Evaluation.md) | Running, cloud server, benchmarks |
| [20-Extension Points](20-Extension_Points.md) | How to extend OpenHands |
