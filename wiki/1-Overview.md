1-Overview
# OpenHands Architecture Wiki

This wiki describes the architecture of the OpenHands repository (Python package `openhands-ai`, version `0.56.0` in `pyproject.toml`). Every page is derived from the source code in this repository.

# Purpose

OpenHands is a platform for AI software-development agents. An agent receives a task from a user (via a web UI, a terminal CLI, a headless command, or a GitHub/GitLab/Bitbucket issue), asks a Large Language Model (LLM) what to do next, and executes the resulting **actions** — shell commands, Python cells, file edits, web browsing, MCP tool calls — inside an isolated **sandbox runtime**. The results come back as **observations**, are appended to the conversation history, and feed the next LLM call. The loop continues until the agent finishes, rejects the task, asks for user input, or hits a limit.

The core abstraction described in `openhands/README.md` is:

```python
while True:
  prompt = agent.generate_prompt(state)
  response = llm.completion(prompt)
  action = agent.parse_response(response)
  observation = runtime.run(action)
  state = state.update(action, observation)
```

In the real implementation this loop is event-driven: every action and observation is published to an `EventStream`, and the controller, runtime, memory and server react to events they subscribe to.

# Main building blocks

| Component | Location | Responsibility |
|---|---|---|
| Events (Actions / Observations) | `openhands/events/` | Typed messages exchanged by every component |
| EventStream / EventStore | `openhands/events/stream.py`, `event_store.py` | Pub/sub hub with persistence to a `FileStore` |
| AgentController | `openhands/controller/` | Drives the step loop, state, limits, confirmation, delegation |
| Agents | `openhands/agenthub/` | Turn `State` into the next `Action` (CodeActAgent is the default) |
| LLM | `openhands/llm/` | LiteLLM wrapper, retries, metrics, function-calling emulation, routing |
| Memory | `openhands/memory/`, `openhands/microagent/` | Recall of workspace context and microagents, history condensation |
| Runtime | `openhands/runtime/` | Executes actions in Docker / Kubernetes / local / remote / CLI sandboxes |
| MCP | `openhands/mcp/`, `openhands/runtime/mcp/` | Model Context Protocol tools for agents |
| Server | `openhands/server/` | FastAPI + Socket.IO backend, conversation and session management |
| Storage | `openhands/storage/` | File stores, conversation metadata, settings and secrets |
| Integrations | `openhands/integrations/` | GitHub, GitLab, Bitbucket services; VS Code extension |
| Resolver | `openhands/resolver/` | Automatic issue resolution and PR creation |
| CLI | `openhands/cli/` | Terminal interface (`openhands` command) |
| Frontend | `frontend/`, `openhands-ui/` | React web application and component library |
| Enterprise / Evaluation | `enterprise/`, `evaluation/` | SaaS server extensions; benchmark harnesses |

# High-level picture

```mermaid
flowchart LR
    User((User))
    subgraph Clients
        FE[Web Frontend]
        CLI[CLI]
        HL[Headless main / Resolver]
    end
    subgraph Backend[OpenHands backend process]
        SRV[Server + ConversationManager]
        ES[(EventStream)]
        AC[AgentController]
        AG[Agent]
        MEM[Memory]
        LLM[LLM / LiteLLM]
    end
    subgraph Sandbox
        RT[Runtime client]
        AES[Action Execution Server]
    end
    User --> FE & CLI & HL
    FE <-->|REST + Socket.IO| SRV
    SRV <--> ES
    CLI <--> ES
    HL <--> ES
    ES <--> AC
    AC --> AG --> LLM
    ES <--> MEM
    ES <--> RT
    RT <-->|HTTP| AES
```

# How to read this wiki

| Page | Topic |
|---|---|
| 2-System Architecture | Layers, components and their relationships |
| 2.1-Repository Layout | Directory-by-directory map |
| 2.2-Entry Points and Execution Modes | Web server, CLI, headless, resolver, GUI launcher |
| 2.3-Key Data Flows | End-to-end sequences |
| 3-Event System | Event model; 3.1 Actions and Observations; 3.2 EventStream and Persistence |
| 4-Agent Controller | Step loop; 4.1 State and Control Flags; 4.2 Delegation Replay and Stuck Detection |
| 5-Agents | Agent abstraction; 5.1 CodeActAgent; 5.2 Other Agents; 5.3 Prompts and Tools |
| 6-LLM Layer | LLM wrapper; 6.1 LLM Registry and Routing |
| 7-Memory and Context | Memory; 7.1 Microagents; 7.2 Conversation Memory and Condensers |
| 8-Runtime | Runtime base; 8.1 Action Execution Server; 8.2 Runtime Implementations; 8.3 Runtime Images and Plugins |
| 9-MCP Integration | Model Context Protocol |
| 10-Server | Backend; 10.1 HTTP and WebSocket API; 10.2 Conversation Managers and Sessions |
| 11-Storage and Persistence | File stores, metadata, settings, secrets |
| 12-Security | Confirmation mode and security analyzers |
| 13-Git Provider Integrations | GitHub / GitLab / Bitbucket |
| 14-Issue Resolver | Automated issue fixing |
| 15-CLI | Terminal application |
| 16-Frontend | React application |
| 17-Configuration | `config.toml`, environment variables, settings |
| 18-Extension Points | How to plug in new agents, runtimes, stores, etc. |
| 19-Enterprise and Evaluation | SaaS extensions and benchmarks |
