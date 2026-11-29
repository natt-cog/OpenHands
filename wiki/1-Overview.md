1-Overview
# OpenHands Architecture Wiki

OpenHands (Python package `openhands-ai`, version `0.56.0` in `pyproject.toml`) is a platform for AI-powered software development agents. An agent driven by a large language model (LLM) can edit code, run shell commands, execute Python in Jupyter, browse the web, call external tools through the Model Context Protocol (MCP), and work with Git hosting providers. These are the same actions a human developer takes.

This wiki describes how the repository is built. It is based on the source code in `openhands/`, `frontend/`, `openhands-ui/`, `enterprise/`, `evaluation/`, `third_party/` and `containers/`.

# What the system does

A user (through the web UI, the terminal CLI, a GitHub/GitLab resolver workflow, or an evaluation harness) sends a task. OpenHands then:

1. Builds a configuration (`OpenHandsConfig`) from TOML, environment variables, CLI arguments and/or stored user settings.
2. Creates an **Agent** (by default `CodeActAgent`) with an **LLM**.
3. Starts a **Runtime**, a sandbox (usually a Docker container) where actions run.
4. Creates an **EventStream** that records every action and observation and persists it to a **FileStore**.
5. Runs an **AgentController** loop: the agent reads the event history, asks the LLM for the next action, the runtime executes it, and the observation goes back to the stream. This repeats until the agent finishes, errors, or hits a limit.

# High-level picture

```mermaid
flowchart LR
    subgraph Clients
        UI[React frontend]
        CLI[Terminal CLI]
        RES[Issue resolver]
        EVAL[Evaluation harness]
    end
    subgraph Backend["OpenHands backend (openhands/)"]
        SRV[FastAPI + Socket.IO server]
        CORE[core: config, setup, main loop]
        CTRL[AgentController]
        AG[Agent e.g. CodeActAgent]
        LLM[LLM / LLMRegistry]
        MEM[Memory + Microagents]
        ES[(EventStream)]
        RT[Runtime client]
        ST[(FileStore / stores)]
    end
    subgraph Sandbox
        AES[Action Execution Server]
        TOOLS[bash, Jupyter, browser, editor, MCP proxy]
    end
    UI <-->|REST + oh_event| SRV
    CLI --> CORE
    RES --> CORE
    EVAL --> CORE
    SRV --> CORE
    CORE --> CTRL
    CTRL --> AG --> LLM
    CTRL <--> ES
    MEM <--> ES
    RT <--> ES
    ES --> ST
    RT <-->|HTTP| AES --> TOOLS
```

# Page index

| Page | Topic |
|---|---|
| 1.1 | Repository Layout |
| 2 | System Architecture |
| 2.1 | Conversation Lifecycle |
| 2.2 | Event Model and Event Stream |
| 3 | Core Orchestration |
| 3.1 | Configuration System |
| 4 | Agent Framework |
| 4.1 | Agent Controller |
| 4.2 | State, Control Flags and Stuck Detection |
| 4.3 | CodeAct Agent |
| 4.4 | Other Built-in Agents |
| 5 | LLM Layer |
| 5.1 | Function Calling and Model Routing |
| 6 | Memory and Conversation Context |
| 6.1 | Condensers |
| 6.2 | Microagents |
| 7 | Runtime |
| 7.1 | Runtime Implementations |
| 7.2 | Action Execution Server |
| 7.3 | Runtime Images and Plugins |
| 8 | MCP Integration |
| 9 | Server |
| 9.1 | REST API |
| 9.2 | WebSocket and Sessions |
| 9.3 | Conversation Managers |
| 10 | Storage |
| 11 | Git Provider Integrations |
| 12 | Security |
| 13 | CLI |
| 14 | Frontend |
| 15 | Issue Resolver |
| 16 | Evaluation |
| 17 | Enterprise Edition |
| 18 | Extension Points |
| 19 | Build and Deployment |
