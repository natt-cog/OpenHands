1-Overview
# OpenHands Architecture Wiki

**OpenHands** ("Code Less, Make More", Python package `openhands-ai`) is a platform for AI software-development agents. An agent driven by an LLM works in a sandboxed environment where it can run shell commands, edit files, run Python, browse the web and call MCP tools, while the user follows and steers it from a web UI, a terminal CLI, a GitHub Action or a headless script.

This wiki is based on the source code of this repository. The page structure was cross-checked with the [DeepWiki page for natt-cog/OpenHands](https://deepwiki.com/natt-cog/OpenHands); where DeepWiki and the code disagree, the wiki follows the code.

# System architecture

```mermaid
graph TD
    subgraph Clients
        FE["React frontend (frontend/)"]
        CLI["Terminal CLI (openhands/cli)"]
        GHA["GitHub Action / resolver"]
        EVAL["Evaluation harness"]
    end
    subgraph Backend["openhands/ (Python)"]
        SRV["FastAPI + Socket.IO server (server/)"]
        CM["ConversationManager / AgentSession"]
        CTRL["AgentController (controller/)"]
        AG["Agents (agenthub/)"]
        LLM["LLM layer (llm/, LiteLLM)"]
        MEM["Memory + condensers (memory/), microagents"]
        SEC["Security analyzers (security/)"]
        ES["EventStream (events/)"]
        ST["Storage (storage/)"]
        RT["Runtime client (runtime/)"]
        INT["Git integrations (integrations/)"]
    end
    subgraph Sandbox["Sandbox (Docker / remote / k8s / local)"]
        AES["Action execution server"]
        TOOLS["bash (tmux), IPython, file editor, browser, VS Code, MCP stdio"]
    end
    FE -->|"REST /api, Socket.IO"| SRV
    SRV --> CM --> CTRL
    CLI --> CTRL
    GHA --> CTRL
    EVAL --> CTRL
    CTRL --> AG --> LLM
    CTRL <--> ES
    MEM <--> ES
    RT <--> ES
    SEC --> CTRL
    ES --> ST
    SRV --> ST
    SRV --> INT
    RT -->|"HTTP /execute_action"| AES --> TOOLS
```

# Core data flow

```mermaid
sequenceDiagram
    participant U as User (UI/CLI)
    participant ES as EventStream
    participant C as AgentController
    participant A as Agent (CodeAct)
    participant L as LLM
    participant R as Runtime
    participant S as Sandbox
    U->>ES: MessageAction (source=USER)
    ES->>C: on_event -> should_step
    C->>A: step(state)
    A->>L: completion(messages, tools)
    L-->>A: tool calls
    A-->>C: Action (e.g. CmdRunAction)
    C->>ES: add_event(action, AGENT)
    ES->>R: on_event (runnable action)
    R->>S: POST /execute_action
    S-->>R: Observation JSON
    R->>ES: add_event(observation, ENVIRONMENT)
    ES->>C: observation -> next step
    ES-->>U: oh_event / CLI render
```

1. Every message, command and result is an **event** in a per-conversation `EventStream`, persisted through `FileStore`.
2. The `AgentController` steps the agent whenever a new user message or observation arrives, until the agent finishes, needs input, or hits a limit.
3. The agent turns the condensed history into LLM messages; the LLM's tool calls become typed **actions**.
4. The `Runtime` executes runnable actions in the sandbox and publishes **observations**.
5. `Memory` answers `RecallAction`s with repository info and microagent knowledge.

# Repository map

| Path | Contents | Wiki |
| --- | --- | --- |
| `openhands/controller/` | `AgentController`, `State`, stuck detection, replay | [2.1](2.1-AgentController-and-State-Management.md) |
| `openhands/agenthub/` | CodeAct, ReadOnly, Loc, Browsing, VisualBrowsing, Dummy agents | [2.2](2.2-Agents-agenthub.md) |
| `openhands/llm/` | LiteLLM wrapper, retries, metrics, function-call conversion, routing | [2.3](2.3-LLM-Layer.md) |
| `openhands/memory/`, `openhands/microagent/` | Memory, conversation memory, condensers, microagents | [2.4](2.4-Memory-and-Condensers.md), [2.2.2](2.2.2-Prompts-and-Microagents.md) |
| `openhands/events/` | Actions, observations, EventStream, serialization | [2.5](2.5-Events-Actions-and-Observations.md) |
| `openhands/security/` | LLM risk and Invariant analyzers | [2.6](2.6-Security-Analyzers.md) |
| `openhands/runtime/` | Runtimes, action execution server, image builder, plugins, browser, utils | [3](3-Runtime-and-Sandboxing.md) |
| `openhands/mcp/` | MCP clients, tool wrappers, MCP config | [3.6](3.6-MCP-Integration.md) |
| `openhands/server/` | FastAPI app, routes, Socket.IO, sessions, conversation managers, auth | [4](4-Server-and-API.md) |
| `openhands/storage/` | File stores, settings/secrets/conversation stores, data models | [4.5](4.5-Storage-Layer.md) |
| `openhands/core/` | Config, logging, headless `main.py`, setup, message types | [1.2](1.2-Configuration-System.md), [6.3](6.3-CLI-and-Headless-Mode.md) |
| `openhands/integrations/` | GitHub/GitLab/Bitbucket services, VS Code extension | [6.1](6.1-Git-Provider-Services.md) |
| `openhands/resolver/` | Issue/PR resolver | [6.2](6.2-Issue-Resolver.md) |
| `openhands/cli/` | Terminal UI | [6.3](6.3-CLI-and-Headless-Mode.md) |
| `openhands/critic/`, `openhands/experiments/`, `openhands/io/`, `openhands/utils/` | Trajectory critics (`BaseCritic`, `AgentFinishedCritic`), experiment hooks, I/O helpers, shared utilities | [9](9-Glossary.md) |
| `frontend/` | React Router SPA | [5](5-Frontend.md) |
| `openhands-ui/` | `@openhands/ui` component library | [5.7](5.7-openhands-ui-Design-System.md) |
| `enterprise/` | SaaS server (Polyform license) | [6.4](6.4-Enterprise-SaaS-Server.md) |
| `evaluation/` | Benchmarks and integration tests | [7](7-Evaluation-Harness.md) |
| `microagents/` | Global microagents shipped with OpenHands | [2.2.2](2.2.2-Prompts-and-Microagents.md) |
| `containers/`, `kind/`, `docker-compose.yml` | Images and deployment assets | [8.2](8.2-Container-and-Deployment-Assets.md) |
| `tests/`, `.github/workflows/`, `dev_config/` | Tests, CI, lint config | [8](8-Build-CI-and-Testing.md) |
| `docs/` | Mintlify documentation site, `openapi.json` | [1.3](1.3-Contributing-and-Documentation-Site.md) |
| `third_party/` | Optional runtimes (Daytona, E2B, Modal, Runloop) | [3.2](3.2-Runtime-Implementations.md) |

# Extension points at a glance

| Extension | Mechanism | Wiki |
| --- | --- | --- |
| Custom agent | Subclass `Agent`, `Agent.register()`, or `[agent.<name>] classpath` in TOML | [2.2](2.2-Agents-agenthub.md) |
| Custom runtime | `runtime = "<name or dotted path>"` resolved by `get_runtime_cls()` | [3.2](3.2-Runtime-Implementations.md) |
| Tools | MCP servers (`[mcp]`, settings UI), plugins, CodeAct tool flags | [3.6](3.6-MCP-Integration.md) |
| Knowledge | Microagents in `.openhands/microagents/`, `AGENTS.md`, `.cursorrules` | [2.2.2](2.2.2-Prompts-and-Microagents.md) |
| Context management | Condenser configs (`[condenser]`) | [2.4](2.4-Memory-and-Condensers.md) |
| Security | `security_analyzer`, confirmation mode | [2.6](2.6-Security-Analyzers.md) |
| Server components | `ServerConfig` class paths, `OPENHANDS_CONFIG_CLS`, `*_CLS` env vars | [4](4-Server-and-API.md) |
| Storage | `file_store` type, store class paths | [4.5](4.5-Storage-Layer.md) |
| Git providers | `OPENHANDS_<PROVIDER>_SERVICE_CLS` | [6.1](6.1-Git-Provider-Services.md) |

# Page index

- **1 Overview** — [1.1 Getting Started & Local Development](1.1-Getting-Started-and-Local-Development.md), [1.2 Configuration System](1.2-Configuration-System.md), [1.3 Contributing & Documentation Site](1.3-Contributing-and-Documentation-Site.md)
- **[2 Agent Core](2-Agent-Core.md)** — [2.1](2.1-AgentController-and-State-Management.md), [2.2](2.2-Agents-agenthub.md), [2.2.1](2.2.1-CodeAct-Tools-and-Function-Calling.md), [2.2.2](2.2.2-Prompts-and-Microagents.md), [2.3](2.3-LLM-Layer.md), [2.4](2.4-Memory-and-Condensers.md), [2.5](2.5-Events-Actions-and-Observations.md), [2.6](2.6-Security-Analyzers.md)
- **[3 Runtime & Sandboxing](3-Runtime-and-Sandboxing.md)** — [3.1](3.1-Action-Execution-Protocol.md), [3.2](3.2-Runtime-Implementations.md), [3.3](3.3-Runtime-Image-Building.md), [3.4](3.4-Shell-Editing-and-Git-Utilities.md), [3.5](3.5-Plugins-Jupyter-VSCode-AgentSkills-Browser.md), [3.6](3.6-MCP-Integration.md)
- **[4 Server & API](4-Server-and-API.md)** — [4.1](4.1-App-Setup-Middleware-and-Routes.md), [4.2](4.2-Sessions-and-Conversation-Management.md), [4.3](4.3-WebSocket-Event-Channel.md), [4.4](4.4-Settings-Secrets-and-User-Auth.md), [4.5](4.5-Storage-Layer.md)
- **[5 Frontend](5-Frontend.md)** — [5.1](5.1-App-Shell-Routing-and-Auth.md), [5.2](5.2-API-Client-and-Data-Fetching.md), [5.3](5.3-Conversation-UI.md), [5.4](5.4-Home-Repo-Connection-and-Microagent-Management.md), [5.5](5.5-Settings-Screens.md), [5.6](5.6-Styling-i18n-and-Shared-Components.md), [5.7](5.7-openhands-ui-Design-System.md)
- **[6 Integrations & Automation](6-Integrations-and-Automation.md)** — [6.1](6.1-Git-Provider-Services.md), [6.2](6.2-Issue-Resolver.md), [6.3](6.3-CLI-and-Headless-Mode.md), [6.4](6.4-Enterprise-SaaS-Server.md)
- **[7 Evaluation Harness](7-Evaluation-Harness.md)** — [7.1](7.1-SWE-Bench-Pipeline.md), [7.2](7.2-Other-Benchmarks-and-Shared-Utilities.md), [7.3](7.3-Integration-Tests-Suite.md)
- **[8 Build, CI & Testing](8-Build-CI-and-Testing.md)** — [8.1](8.1-CI-Workflows-and-Linting.md), [8.2](8.2-Container-and-Deployment-Assets.md), [8.3](8.3-Test-Suites.md)
- **[9 Glossary](9-Glossary.md)**
