1-Overview

# Overview

OpenHands (Python package `openhands-ai`, version 0.56.0 in `pyproject.toml`, Python `^3.12,<3.14`) is a platform for AI software-development agents. An agent - by default `CodeActAgent` - uses an LLM to plan and then acts like a developer: it runs shell commands, edits files, executes Python, browses the web, calls MCP tools and opens pull requests. Actions are executed in an isolated runtime (normally a Docker container) and every step is recorded as events.

## Ways to use it

| Mode | Entry point | Page |
|------|-------------|------|
| Web GUI (local server) | `openhands/server/listen.py`, `openhands serve`, `containers/app/Dockerfile` | [9-Web Server](9-Web%20Server.md) |
| Terminal CLI | `openhands` (`openhands/cli/entry.py`) | [11-CLI](11-CLI.md) |
| Headless / scripting | `python -m openhands.core.main` (`run_controller`) | [1.2-Entry Points and Run Modes](1.2-Entry%20Points%20and%20Run%20Modes.md) |
| GitHub/GitLab/Bitbucket resolver | `openhands/resolver/`, `.github/workflows/openhands-resolver.yml` | [10.1-Issue Resolver](10.1-Issue%20Resolver.md) |
| OpenHands Cloud (SaaS) | `enterprise/saas_server.py` | [12-Enterprise and SaaS](12-Enterprise%20and%20SaaS.md) |
| Benchmarks | `evaluation/` | [13-Evaluation Harness](13-Evaluation%20Harness.md) |

## High-level architecture

```mermaid
flowchart TB
    subgraph Clients
      UI[React frontend]
      CLI[CLI]
      GA[GitHub Action resolver]
      INT[Slack / Jira / Linear / Git webhooks - SaaS]
    end
    subgraph Backend[OpenHands backend]
      SRV[FastAPI + Socket.IO server]
      CM[ConversationManager]
      AS[AgentSession]
      ES((EventStream))
      AC[AgentController]
      AG[Agent: CodeActAgent ...]
      MEM[Memory + microagents]
      LLM[LLM via LiteLLM]
      SEC[Security analyzer]
      MCP[MCP clients]
    end
    subgraph Sandbox[Runtime sandbox]
      AES[action_execution_server]
      PLUG[Plugins: jupyter, agent_skills, vscode]
      MCPP[MCP proxy]
    end
    UI --> SRV
    CLI --> AC
    GA --> AC
    INT --> SRV
    SRV --> CM --> AS --> ES
    ES <--> AC
    AC --> AG --> LLM
    AC --> SEC
    ES <--> MEM
    ES <--> RT[Runtime client]
    RT --> AES
    AES --> PLUG
    AG --> MCP --> MCPP
    ES --> FS[(FileStore)]
```

## Wiki map

| Section | Pages |
|---------|-------|
| 1 Overview | [1.1-Repository Structure](1.1-Repository%20Structure.md), [1.2-Entry Points and Run Modes](1.2-Entry%20Points%20and%20Run%20Modes.md) |
| 2 Core | [2-Core Architecture](2-Core%20Architecture.md), [2.1-Event System](2.1-Event%20System.md), [2.2-Agent Controller](2.2-Agent%20Controller.md), [2.3-Agents](2.3-Agents.md), [2.4-Memory and Condensers](2.4-Memory%20and%20Condensers.md) |
| 3 LLM | [3-LLM Integration](3-LLM%20Integration.md), [3.1-LLM Providers](3.1-LLM%20Providers.md), [3.2-Retries and Error Handling](3.2-Retries%20and%20Error%20Handling.md), [3.3-Named LLM Configs and Model Routing](3.3-Named%20LLM%20Configs%20and%20Model%20Routing.md), [3.4-Cost Control and Metrics](3.4-Cost%20Control%20and%20Metrics.md) |
| 4 Runtime | [4-Runtime System](4-Runtime%20System.md), [4.1-Action Execution Server](4.1-Action%20Execution%20Server.md), [4.2-Docker Runtime](4.2-Docker%20Runtime.md), [4.3-Remote Runtime](4.3-Remote%20Runtime.md), [4.4-Local and CLI Runtimes](4.4-Local%20and%20CLI%20Runtimes.md), [4.5-Kubernetes Runtime](4.5-Kubernetes%20Runtime.md), [4.6-Third-Party Runtimes](4.6-Third-Party%20Runtimes.md), [4.7-Runtime Plugins](4.7-Runtime%20Plugins.md), [4.8-Runtime Image Building](4.8-Runtime%20Image%20Building.md) |
| 5 Configuration | [5-Configuration System](5-Configuration%20System.md), [5.1-Configuration Precedence](5.1-Configuration%20Precedence.md), [5.2-config.toml Reference](5.2-config.toml%20Reference.md) |
| 6 Security | [6-Security](6-Security.md), [6.1-Security Analyzers](6.1-Security%20Analyzers.md), [6.2-Risk Levels and Confirmation Mode](6.2-Risk%20Levels%20and%20Confirmation%20Mode.md) |
| 7-8 Extensibility | [7-Model Context Protocol](7-Model%20Context%20Protocol.md), [8-Microagents](8-Microagents.md), [8.1-The .openhands Folder](8.1-The%20.openhands%20Folder.md) |
| 9 Server | [9-Web Server](9-Web%20Server.md), [9.1-Sessions and Conversations](9.1-Sessions%20and%20Conversations.md), [9.2-REST and WebSocket API](9.2-REST%20and%20WebSocket%20API.md), [9.3-Storage](9.3-Storage.md), [9.4-Frontend](9.4-Frontend.md) |
| 10-11 | [10-Git Provider Integrations](10-Git%20Provider%20Integrations.md), [10.1-Issue Resolver](10.1-Issue%20Resolver.md), [11-CLI](11-CLI.md) |
| 12 SaaS | [12-Enterprise and SaaS](12-Enterprise%20and%20SaaS.md), [12.1-Authentication and User Management](12.1-Authentication%20and%20User%20Management.md), [12.2-Git Provider Webhooks](12.2-Git%20Provider%20Webhooks.md), [12.3-Slack Jira and Linear](12.3-Slack%20Jira%20and%20Linear.md), [12.4-Billing and Storage](12.4-Billing%20and%20Storage.md) |
| 13-15 | [13-Evaluation Harness](13-Evaluation%20Harness.md), [14-Feedback and Privacy](14-Feedback%20and%20Privacy.md), [15-Extension Points](15-Extension%20Points.md) |
