1-Overview

# Overview

OpenHands (Python package `openhands-ai`, version `0.56.0` in `pyproject.toml`) is a platform for AI software-development agents. An agent driven by a large language model (LLM) can do what a human developer does: edit code, run shell commands and Python, browse the web, call external tools over the Model Context Protocol (MCP), and talk to the user. All of this happens inside a sandboxed **runtime**, usually a Docker container.

You can use the same core engine in several ways:

- **Web GUI**: a FastAPI + Socket.IO server (`openhands/server/`) with a React single-page app (`frontend/`).
- **Interactive CLI**: the `openhands` console script (`openhands/cli/`).
- **Headless / scripted**: `python -m openhands.core.main -t "task"` (`openhands/core/main.py`), which evaluation harnesses also use.
- **GitHub/GitLab issue resolver**: `openhands/resolver/`, which turns issues into pull requests.
- **Hosted SaaS**: `enterprise/`, which adds multi-tenant storage, auth, billing and integrations through the open-source extension points.

# What this wiki covers

| Section | Topic |
|---|---|
| [1.1 Repository Layout](1.1-Repository-Layout.md) | Top-level directories and what lives where |
| [1.2 Entry Points and Running Modes](1.2-Entry-Points-and-Running-Modes.md) | How each mode starts up |
| [2 System Architecture](2-System-Architecture.md) | Main components and how they fit together |
| [2.1 Core Agent Loop](2.1-Core-Agent-Loop.md) | Step-by-step control loop |
| [2.2 Key Data Flows](2.2-Key-Data-Flows.md) | Sequence diagrams for the important paths |
| [3 Event System](3-Event-System.md) | Actions, observations, the event stream |
| [4 Agent Controller](4-Agent-Controller.md) | Drives agents and manages state |
| [5 Agents](5-Agents.md) | CodeAct and the other agent implementations |
| [6 LLM Layer](6-LLM-Layer.md) | LiteLLM wrapper, registry, function calling, routing |
| [7 Memory and Context Management](7-Memory-and-Context-Management.md) | Prompt construction, condensers, microagents |
| [8 Runtime](8-Runtime.md) | Sandboxes that execute actions |
| [9 MCP Integration](9-MCP-Integration.md) | External tools over MCP |
| [10 Security Analyzers and Confirmation Mode](10-Security-Analyzers-and-Confirmation-Mode.md) | Risk analysis and user confirmation |
| [11 Server](11-Server.md) | HTTP/WebSocket backend |
| [12 Storage](12-Storage.md) | File stores, conversation/settings/secrets stores |
| [13 Git Provider Integrations](13-Git-Provider-Integrations.md) | GitHub, GitLab, Bitbucket |
| [14 Issue Resolver](14-Issue-Resolver.md) | Automated issue-to-PR pipeline |
| [15 CLI](15-CLI.md) | Terminal interface |
| [16 Frontend](16-Frontend.md) | React web client |
| [17 Configuration](17-Configuration.md) | How configuration is loaded and layered |
| [18 Enterprise Server](18-Enterprise-Server.md) | SaaS extensions |
| [19 Evaluation and Testing](19-Evaluation-and-Testing.md) | Benchmarks and test suites |
| [20 Extension Points](20-Extension-Points.md) | How to plug in new agents, runtimes, stores, etc. |

# Core concepts at a glance

| Concept | Description | Main code |
|---|---|---|
| **Event** | Any record in a conversation. It is either an **Action** (a request to do something) or an **Observation** (the result of doing it). | `openhands/events/` |
| **EventStream** | Per-conversation pub/sub hub that also persists events. Every component communicates through it. | `openhands/events/stream.py` |
| **Agent** | Looks at the current `State` and returns the next `Action`, usually by calling an LLM. | `openhands/controller/agent.py`, `openhands/agenthub/` |
| **AgentController** | Subscribes to the stream, decides when the agent should step, enforces limits, handles delegation and confirmation. | `openhands/controller/agent_controller.py` |
| **State** | History, iteration and budget counters, agent state (`AgentState`), metrics. | `openhands/controller/state/state.py` |
| **Runtime** | Runs runnable actions in a sandbox and publishes observations. | `openhands/runtime/base.py`, `openhands/runtime/impl/` |
| **Memory** | Answers `RecallAction`s with workspace context and microagent knowledge. | `openhands/memory/memory.py` |
| **LLM** | LiteLLM-based model wrapper with retries, metrics and function-calling emulation. | `openhands/llm/llm.py` |
| **Microagent** | A Markdown file of specialized instructions, loaded always or when a keyword triggers it. | `openhands/microagent/`, `microagents/` |
| **Conversation / Session** | Server-side container for one EventStream, Runtime, Memory and AgentController. | `openhands/server/session/` |

```mermaid
flowchart LR
    User(["User / UI / CLI"]) -->|MessageAction| ES[(EventStream)]
    ES --> Ctrl[AgentController]
    Ctrl -->|"agent.step(state)"| Agent
    Agent -->|completion| LLM
    Agent -->|Action| Ctrl
    Ctrl -->|Action| ES
    ES -->|runnable Action| RT[Runtime]
    RT -->|Observation| ES
    ES -->|RecallAction| Mem[Memory]
    Mem -->|RecallObservation| ES
    ES -->|events| User
```

# Design principles

- **Event-sourced:** every action and observation is appended to the `EventStream`, persisted through a `FileStore`, and replayable. This is what makes session restore, trajectory replay (`openhands/controller/replay.py`) and the UI event feed possible.
- **Loose coupling through pub/sub:** the controller, runtime, memory, server session and CLI each subscribe to the stream under their own `EventStreamSubscriber` id. None of them call each other directly.
- **Pluggable everything:** agents, runtimes, file stores, conversation managers, settings/secret stores, user auth, condensers, security analyzers and LLM routers are chosen by name or class path from configuration. See [Extension Points](20-Extension-Points.md).
- **Model agnostic:** all LLM calls go through LiteLLM. Models without native function calling get it emulated through prompting (`openhands/llm/fn_call_converter.py`).
