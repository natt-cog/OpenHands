1-Overview
# OpenHands Architecture Wiki

## What OpenHands is

OpenHands (formerly OpenDevin) is a platform for **AI software-development agents**. An agent powered by a large language model (LLM) can do what a human developer does: edit code, run shell commands, run Python in a Jupyter kernel, browse the web, call external tools through the Model Context Protocol (MCP), and talk to the user. Every action runs inside an isolated **sandbox runtime**, usually a Docker container, so the host machine is protected.

The repository holds:

| Part | Location | Purpose |
|------|----------|---------|
| Core Python package | `openhands/` | Agents, controller, events, LLM layer, runtime, server, storage, integrations |
| Web frontend | `frontend/` | React 19 + React Router 7 single-page app for the GUI |
| Shared UI kit | `openhands-ui/` | Reusable React component library (buttons, dialogs, tabs, and so on) |
| Enterprise / SaaS server | `enterprise/` | Source-available extensions used by OpenHands Cloud (OAuth, billing, Slack/Jira/Linear integrations, clustering) |
| Evaluation harness | `evaluation/` | Benchmark runners (SWE-bench, WebArena, GAIA, and others) |
| Public microagents | `microagents/` | Markdown knowledge snippets injected into prompts by keyword |
| Third-party runtimes | `third_party/runtime/impl/` | Optional sandboxes: Daytona, E2B, Modal, Runloop |
| Container build files | `containers/` | Dockerfiles for the app image and dev image |
| Tests | `tests/` | Unit, runtime and end-to-end tests |

## Ways to run OpenHands

```mermaid
flowchart LR
    U[User] -->|browser| GUI[Web GUI<br/>frontend/]
    U -->|terminal| CLI[CLI<br/>openhands.cli]
    U -->|script / CI| HL[Headless<br/>openhands.core.main]
    GH[GitHub/GitLab issue] --> RES[Issue Resolver<br/>openhands.resolver]
    BENCH[Benchmarks] --> EVAL[evaluation/]

    GUI --> SRV[FastAPI + Socket.IO server<br/>openhands.server]
    SRV --> CORE
    CLI --> CORE
    HL --> CORE
    RES --> CORE
    EVAL --> CORE

    CORE[Core loop:<br/>AgentController + Agent + EventStream + Runtime + Memory]
    CORE --> RT[(Sandbox runtime<br/>Docker / K8s / Remote / Local / CLI)]
    CORE --> LLM[(LLM provider<br/>through LiteLLM)]
```

* **GUI server**: `uvicorn openhands.server.listen:app` serves the REST API, the Socket.IO channel and the built frontend.
* **CLI**: the `openhands` console script (`openhands.cli.entry:main`) runs a terminal UI, or `openhands serve` starts the GUI in Docker.
* **Headless**: `python -m openhands.core.main -t "task"` runs one task to completion.
* **Resolver**: `python -m openhands.resolver.resolve_issue` fixes a GitHub, GitLab or Bitbucket issue and opens a PR.
* **Evaluation**: `evaluation/benchmarks/*/run_infer.py` runs the agent on benchmark datasets.

## Core ideas in one paragraph

Every interaction is an **Event**: either an **Action** (something someone wants to do) or an **Observation** (the result). Events go into a per-conversation **EventStream** that saves each one to a **FileStore** and fans it out to subscribers. The **AgentController** subscribes to the stream. When a step is needed it calls `Agent.step(state)`, which asks the **LLM** for the next action. The **Runtime** subscribes too. It runs runnable actions inside the sandbox and publishes observations. **Memory** answers recall actions with repository context and microagent knowledge. The **Server** relays events to and from browser clients. The loop continues until the agent finishes, errors, is stopped, or hits a limit on iterations or budget.

## Wiki map

| # | Page |
|---|------|
| 2 | [System Architecture](2-System-Architecture.md) · [Repository Layout](2.1-Repository-Layout.md) · [Key Data Flows](2.2-Key-Data-Flows.md) |
| 3 | [Configuration](3-Configuration.md) |
| 4 | [Event System](4-Event-System.md) · [Actions and Observations](4.1-Actions-and-Observations.md) · [Event Stream and Persistence](4.2-Event-Stream-and-Persistence.md) |
| 5 | [Agent Controller](5-Agent-Controller.md) · [State and Control Flags](5.1-State-and-Control-Flags.md) · [Delegation, Stuck Detection and Replay](5.2-Delegation-Stuck-Detection-and-Replay.md) |
| 6 | [Agents](6-Agents.md) · [CodeAct Agent](6.1-CodeAct-Agent.md) · [Specialized Agents](6.2-Specialized-Agents.md) |
| 7 | [LLM Layer](7-LLM-Layer.md) · [Function Calling Conversion](7.1-Function-Calling-Conversion.md) · [Model Routing and Metrics](7.2-Model-Routing-and-Metrics.md) |
| 8 | [Memory and Context](8-Memory-and-Context.md) · [Microagents](8.1-Microagents.md) · [Condensers](8.2-Condensers.md) · [Prompt Construction](8.3-Prompt-Construction.md) |
| 9 | [Runtime](9-Runtime.md) · [Action Execution Server](9.1-Action-Execution-Server.md) · [Runtime Implementations](9.2-Runtime-Implementations.md) · [Runtime Image Build](9.3-Runtime-Image-Build.md) · [Plugins, Shell and Browser](9.4-Plugins-Shell-and-Browser.md) |
| 10 | [MCP Integration](10-MCP-Integration.md) |
| 11 | [Security](11-Security.md) |
| 12 | [Server](12-Server.md) · [Conversation Managers and Sessions](12.1-Conversation-Managers-and-Sessions.md) · [HTTP and WebSocket API](12.2-HTTP-and-WebSocket-API.md) · [Authentication and User Data](12.3-Authentication-and-User-Data.md) |
| 13 | [Storage](13-Storage.md) |
| 14 | [Git Provider Integrations](14-Git-Provider-Integrations.md) |
| 15 | [CLI](15-CLI.md) |
| 16 | [Issue Resolver](16-Issue-Resolver.md) |
| 17 | [Frontend](17-Frontend.md) |
| 18 | [Enterprise Server](18-Enterprise-Server.md) |
| 19 | [Evaluation](19-Evaluation.md) |
| 20 | [Extension Points](20-Extension-Points.md) |
| 21 | [Development, Testing and Deployment](21-Development-Testing-and-Deployment.md) |

## Technology stack

* **Backend**: Python 3.12, Poetry, FastAPI, python-socketio, LiteLLM, Pydantic, libtmux, BrowserGym/Playwright, Jupyter kernel gateway, FastMCP, docker-py, kubernetes client.
* **Frontend**: TypeScript, React 19, React Router 7 (framework mode), Redux Toolkit, TanStack Query, socket.io-client, Tailwind CSS 4, HeroUI, Monaco editor, xterm, i18next, MSW for mocks, Vitest and Playwright for tests.
* **Enterprise**: PostgreSQL through SQLAlchemy/Alembic, Redis, Keycloak, Stripe.
