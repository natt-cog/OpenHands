1-Overview
# OpenHands Overview

OpenHands (Python package `openhands-ai`, version `0.56.0` per `pyproject.toml`) is a platform for AI software-development agents. An agent driven by a large language model (LLM) can do what a human developer does: run shell commands, edit files, run Python in a Jupyter kernel, browse the web, call external tools over the Model Context Protocol (MCP), and work with GitHub, GitLab, and Bitbucket repositories. It does all of this inside an isolated sandbox.

## What the repository contains

| Path | Purpose |
|------|---------|
| `openhands/` | Core Python backend: agent loop, agents, LLM layer, event system, runtimes, server, CLI, integrations |
| `frontend/` | React 19 / React Router 7 single-page web app that talks to the server via REST and Socket.IO |
| `openhands-ui/` | Reusable UI component library (published separately) |
| `microagents/` | Public, shareable "microagents": Markdown prompt extensions loaded into every conversation |
| `containers/` | Dockerfiles for the application image (`containers/app`) and the sandbox runtime image template (`containers/runtime`) |
| `evaluation/` | Benchmark harnesses (SWE-bench, WebArena, GAIA, and others) built on the core library |
| `enterprise/` | Source-available (Polyform license) SaaS server that extends the OSS server through its extension points |
| `third_party/` | Optional third-party runtime implementations, discovered dynamically |
| `tests/` | Unit, runtime, and end-to-end tests |
| `config.template.toml` | Annotated template for `config.toml` |

## Entry points

| Entry point | Code | Description |
|-------------|------|-------------|
| `openhands` console script | `openhands/cli/entry.py:main` | Interactive terminal UI (`openhands cli`, the default) or a launcher for the Dockerized GUI (`openhands serve`) |
| Web server | `uvicorn openhands.server.listen:app` | FastAPI + Socket.IO app; this is the default `CMD` of `containers/app/Dockerfile` |
| Headless run | `python -m openhands.core.main -t "task"` | Runs one task to completion without a UI |
| Issue resolver | `python -m openhands.resolver.resolve_issue` | Resolves a GitHub/GitLab/Bitbucket issue or PR and optionally opens a PR |
| Sandbox server | `python -m openhands.runtime.action_execution_server` | Runs *inside* the sandbox and executes actions |

## Core concepts at a glance

- **Event**: everything that happens is an `Event`. An event is either an **Action** (an intent, such as "run this command") or an **Observation** (a result, such as "command output").
- **EventStream**: an append-only, persisted publish/subscribe bus. Every component communicates through it.
- **Agent**: a stateless policy. `Agent.step(state) -> Action`.
- **AgentController**: drives the agent. It reacts to events, enforces limits, handles confirmation and delegation, and publishes actions.
- **Runtime**: executes runnable actions in a sandbox and publishes observations.
- **Memory**: answers `RecallAction`s with repository context and triggered microagent knowledge.
- **LLM / LLMRegistry**: a LiteLLM-based wrapper that adds retries, cost/token metrics, and function-calling emulation.
- **Server / ConversationManager / Session**: host many concurrent conversations for web clients.

## Wiki map

- [2-System Architecture](2-System%20Architecture.md) and [2.1-Agent Loop and Data Flow](2.1-Agent%20Loop%20and%20Data%20Flow.md)
- [3-Agent Controller](3-Agent%20Controller.md)
- [4-Agents](4-Agents.md), [4.1-CodeAct Agent and Tools](4.1-CodeAct%20Agent%20and%20Tools.md)
- [5-Event System](5-Event%20System.md)
- [6-LLM Layer](6-LLM%20Layer.md)
- [7-Memory and Context](7-Memory%20and%20Context.md), [7.1-Microagents](7.1-Microagents.md), [7.2-Context Condensers](7.2-Context%20Condensers.md)
- [8-Runtime](8-Runtime.md), [8.1-Runtime Implementations](8.1-Runtime%20Implementations.md), [8.2-Action Execution Server and Plugins](8.2-Action%20Execution%20Server%20and%20Plugins.md)
- [9-Server and Web API](9-Server%20and%20Web%20API.md), [9.1-Conversation Management and Sessions](9.1-Conversation%20Management%20and%20Sessions.md)
- [10-Frontend](10-Frontend.md)
- [11-CLI](11-CLI.md)
- [12-MCP Integration](12-MCP%20Integration.md)
- [13-Security](13-Security.md)
- [14-Git Provider Integrations](14-Git%20Provider%20Integrations.md)
- [15-Issue Resolver](15-Issue%20Resolver.md)
- [16-Storage and Persistence](16-Storage%20and%20Persistence.md)
- [17-Configuration](17-Configuration.md)
- [18-Extension Points](18-Extension%20Points.md)
- [19-Evaluation](19-Evaluation.md)
- [20-Enterprise Server](20-Enterprise%20Server.md)
- [21-Development and Deployment](21-Development%20and%20Deployment.md)
