1-Overview
# OpenHands Architecture Wiki

OpenHands (`openhands-ai`, version `0.56.0`, MIT license, Python `^3.12,<3.14`) is a platform for AI-powered software development agents. An OpenHands agent can do what a human developer does: modify code, run shell commands, browse the web, call APIs, and interact with Git hosting providers. Everything in this wiki is derived from the source code on this branch.

# What the system does

At its core, OpenHands runs a loop:

1. A user (or an automated caller such as the issue resolver or an evaluation harness) submits a task as a `MessageAction`.
2. An **Agent** (by default `CodeActAgent`) asks an **LLM** what to do next, given the conversation history.
3. The LLM response is turned into a typed **Action** (run a command, edit a file, browse, call an MCP tool, delegate, finish...).
4. A **Runtime** (a Docker container, a remote sandbox, a Kubernetes pod, a local process...) executes the action and produces an **Observation**.
5. The observation is appended to the history and the agent is stepped again until it finishes, errors, is stopped, or needs user input.

All actions and observations flow through a single append-only, persisted **EventStream**, which is the backbone that decouples every component.

```mermaid
flowchart LR
    User([User / API caller]) -->|MessageAction| ES[(EventStream)]
    ES --> Controller[AgentController]
    Controller -->|step state| Agent
    Agent -->|completion| LLM[LLM via LiteLLM]
    Agent -->|Action| Controller
    Controller -->|add_event Action| ES
    ES --> Runtime
    Runtime -->|Observation| ES
    ES --> Memory[Memory / Microagents]
    Memory -->|RecallObservation| ES
    ES --> Server[Web server / CLI]
    Server --> User
```

# Entry points

| Entry point | Code | Purpose |
|---|---|---|
| Headless run | `python -m openhands.core.main` → `run_controller()` | Run one task to completion (used by evaluation, scripts, resolver) |
| Web application | `python -m openhands.server` → `openhands.server.listen:app` (port 3000) | FastAPI + Socket.IO backend serving the React frontend |
| CLI | `openhands` script → `openhands.cli.entry:main` | Interactive terminal UI (`openhands cli`) or GUI launcher (`openhands serve`) |
| Issue resolver | `openhands.resolver.resolve_issue` / `send_pull_request` | Resolve GitHub/GitLab/Bitbucket issues and open PRs |
| Evaluation | `evaluation/benchmarks/*` | Run benchmarks (SWE-bench, WebArena, GAIA, ...) on top of `run_controller()` |

# Wiki map

| Page | Topic |
|---|---|
| 1.1 | Repository structure |
| 2 | System architecture |
| 2.1 | Core execution loop |
| 2.2 | Event system |
| 2.3 | Agent controller |
| 2.4 | State, control flags and stuck detection |
| 3 | Agents |
| 3.1 | CodeAct agent |
| 3.2 | Other built-in agents |
| 4 | LLM integration |
| 4.1 | LLM registry, routing and metrics |
| 5 | Memory and context management |
| 5.1 | Conversation memory and condensers |
| 5.2 | Microagents |
| 6 | Runtime |
| 6.1 | Action execution server |
| 6.2 | Runtime implementations |
| 6.3 | Runtime images and plugins |
| 7 | MCP integration |
| 8 | Security analysis and confirmation mode |
| 9 | Server and web API |
| 9.1 | Conversation management and sessions |
| 9.2 | WebSocket protocol |
| 9.3 | Storage and persistence |
| 10 | Frontend |
| 11 | CLI |
| 12 | Git provider integrations |
| 13 | Issue resolver |
| 14 | Configuration |
| 15 | Extension points |
| 16 | Key data flows |
| 17 | Evaluation, testing and deployment |
