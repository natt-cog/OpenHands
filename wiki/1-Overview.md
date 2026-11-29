1-Overview
# Overview

**OpenHands** (Python package `openhands-ai`, version 0.56.0 in `pyproject.toml`) is a platform for AI software-development agents. An agent driven by a large language model (LLM) works like a human developer: it reads and edits code, runs shell commands and Python, browses the web, calls external tools through the Model Context Protocol (MCP), and talks with the user, all inside an isolated sandbox.

This wiki describes the architecture as implemented in the source code.

## What the system does

- Accepts a task from a user (web UI, terminal CLI, headless script, GitHub Action or API).
- Runs an **agent loop**: the agent asks the LLM for the next step, the step becomes an **action**, the **runtime** executes it in a sandbox, and the result comes back as an **observation**.
- Streams every action and observation to the user in real time and persists them so conversations can be resumed, replayed and evaluated.
- Integrates with GitHub, GitLab and Bitbucket to clone repositories, push branches and open pull requests.
- Lets users customize agent behavior with **microagents** (Markdown instructions), MCP servers, configuration files and pluggable classes.

## Main building blocks

```mermaid
flowchart TB
    subgraph Clients
        UI["Web frontend (React)"]
        CLI["openhands CLI"]
        HL["Headless / resolver / evaluation"]
    end
    subgraph Backend["Python backend (openhands/)"]
        SRV["Server: FastAPI + Socket.IO"]
        CTRL["AgentController"]
        AG["Agent (CodeActAgent, ...)"]
        LLM["LLM (LiteLLM)"]
        MEM["Memory, condensers, microagents"]
        ES["EventStream"]
        RT["Runtime client"]
        ST["Storage"]
    end
    subgraph Sandbox
        AES["Action execution server"]
        TOOLS["bash, Jupyter, editor, browser, MCP proxy, VS Code"]
    end
    UI --> SRV
    SRV --> ES
    CLI --> ES
    HL --> ES
    ES <--> CTRL
    CTRL --> AG
    AG --> LLM
    ES <--> MEM
    ES <--> RT
    RT --> AES --> TOOLS
    ES --> ST
```

| Layer | Package | Wiki page |
|---|---|---|
| Events | `openhands/events` | [Event System](3-Event%20System.md) |
| Orchestration | `openhands/controller` | [Agent Controller](4-Agent%20Controller.md) |
| Agents and tools | `openhands/agenthub` | [Agents](5-Agents.md) |
| LLM access | `openhands/llm` | [LLM Integration](6-LLM%20Integration.md) |
| Context | `openhands/memory`, `openhands/microagent` | [Memory and Context Management](7-Memory%20and%20Context%20Management.md) |
| Execution | `openhands/runtime` | [Runtime](8-Runtime.md) |
| MCP | `openhands/mcp` | [Model Context Protocol](9-Model%20Context%20Protocol.md) |
| Web backend | `openhands/server`, `openhands/storage` | [Server and Sessions](10-Server%20and%20Sessions.md) |
| Web UI | `frontend/` | [Frontend](11-Frontend.md) |
| Configuration | `openhands/core/config` | [Configuration](12-Configuration.md) |
| Git hosting | `openhands/integrations` | [Git Provider Integrations](13-Git%20Provider%20Integrations.md) |
| Safety | `openhands/security` | [Security](14-Security.md) |
| Terminal use | `openhands/cli`, `openhands/core` | [CLI and Headless Mode](15-CLI%20and%20Headless%20Mode.md) |
| Automation | `openhands/resolver` | [Issue Resolver](16-Issue%20Resolver.md) |
| Operations | `containers/`, `evaluation/`, `tests/` | [Deployment, Testing and Evaluation](17-Deployment%2C%20Testing%20and%20Evaluation.md) |
| Customization | across packages | [Extension Points](18-Extension%20Points.md) |

## Technology summary

| Area | Technology |
|---|---|
| Backend language | Python 3.12 or 3.13, Poetry |
| LLM access | LiteLLM (100+ providers), OpenAI-style tool calling |
| Web server | FastAPI, Uvicorn, python-socketio |
| Sandbox | Docker (default), Kubernetes, remote API, local process; tmux, Jupyter kernel gateway, `openhands-aci` editor, BrowserGym + Playwright, OpenVSCode server |
| MCP | `fastmcp`, `mcp` |
| Frontend | React, React Router, Vite, Redux Toolkit, TanStack Query, Tailwind CSS |
| Storage | Local files, S3, Google Cloud Storage, in-memory |

## Reading guide

Start with [System Architecture](2-System%20Architecture.md) and [Core Data Flows](2.1-Core%20Data%20Flows.md) for the big picture, then follow the layer pages. [Repository Structure](1.1-Repository%20Structure.md) maps directories to components.
