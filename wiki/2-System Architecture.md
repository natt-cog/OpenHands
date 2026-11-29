2-System Architecture
# System Architecture

OpenHands is an **event-driven** system. Components do not call each other directly to run an agent step; instead they publish and consume `Event` objects on a per-conversation `EventStream`.

## Core loop

The conceptual loop from `openhands/README.md`:

```python
while True:
    prompt = agent.generate_prompt(state)
    response = llm.completion(prompt)
    action = agent.parse_response(response)
    observation = runtime.run(action)
    state = state.update(action, observation)
```

In the implementation these steps are distributed across subscribers of the event stream:

```mermaid
flowchart LR
    Agent -- "Action (step result)" --> AgentController
    AgentController -- "State" --> Agent
    AgentController -- "Action" --> EventStream
    EventStream -- "Observation" --> AgentController
    EventStream -- "Action" --> Runtime
    Runtime -- "Observation" --> EventStream
    EventStream -- "RecallAction" --> Memory
    Memory -- "RecallObservation" --> EventStream
    Frontend -- "user Action" --> EventStream
    EventStream -- "all events" --> Frontend
```

## Components per conversation

```mermaid
flowchart TB
    subgraph Conversation["One conversation (sid)"]
        ES["EventStream (file-backed)"]
        CTRL["AgentController + State"]
        AG["Agent"]
        MEM["Memory"]
        RT["Runtime"]
        SRVSUB["WebSession or CLI or run_controller"]
    end
    LLMR["LLMRegistry + ConversationStats"]
    SB["Sandbox (action execution server)"]
    FS["FileStore"]
    CTRL -- "subscribes AGENT_CONTROLLER" --> ES
    RT -- "subscribes RUNTIME" --> ES
    MEM -- "subscribes MEMORY" --> ES
    SRVSUB -- "subscribes SERVER or MAIN" --> ES
    CTRL --> AG
    AG --> LLMR
    RT --> SB
    ES --> FS
    CTRL --> FS
```

| Subscriber | Reacts to | Produces |
|---|---|---|
| `AgentController` (`AGENT_CONTROLLER`) | User messages, observations, state changes | Agent actions, `AgentStateChangedObservation` |
| `Runtime` (`RUNTIME`) | Runnable actions (`CmdRunAction`, `FileEditAction`, `BrowseInteractiveAction`, `MCPAction`, ...) | Observations with `cause` = action id |
| `Memory` (`MEMORY`) | `RecallAction` | `RecallObservation` with workspace context or triggered knowledge |
| `WebSession` (`SERVER`) | All events | Socket.IO `oh_event` messages |
| CLI or headless (`MAIN`) | Agent state changes | Terminal output, user prompts |
| Resolver (`RESOLVER`), tests (`TEST`) | Events | Collected history and assertions |

## Entry points

| Entry point | Code | Drives |
|---|---|---|
| Web app | `openhands.server.listen:app` | `ConversationManager` creates `WebSession` and `AgentSession` |
| CLI | `openhands.cli.entry:main` | `cli/main.py:run_session` |
| Headless | `python -m openhands.core.main` | `run_controller` |
| Issue resolver | `python -m openhands.resolver.resolve_issue` | `IssueResolver` with `run_controller` |
| Evaluation | `evaluation/benchmarks/*/run_infer.py` | `run_controller` per instance |

All entry points use the same factories in `openhands/core/setup.py`, so the agent loop is identical in every mode; only the subscriber that talks to the user differs.

## Design principles visible in the code

- **Single source of truth.** The event stream is the conversation history; `State.history` and the UI are derived from it, and it can be replayed.
- **Separation of reasoning and execution.** Agents only produce actions; runtimes only execute them. The HTTP boundary to the sandbox keeps untrusted code out of the backend process.
- **Pluggability.** Agents, runtimes, condensers, routers, security analyzers, storage classes, conversation managers and user authentication are selected by name or class path (see [Extension Points](18-Extension%20Points.md)).
- **Bounded execution.** Iteration and budget control flags, stuck detection, timeouts and confirmation mode limit runaway agents.
