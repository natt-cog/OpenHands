2-Core Architecture

# Core Architecture

OpenHands is an event-driven system. Every interaction - user messages, agent actions, runtime results, state changes - is an `Event` appended to a per-conversation `EventStream`. Components never call each other directly for the main loop; they subscribe to the stream.

## Components

| Component | Main class | File | Role |
|-----------|-----------|------|------|
| Event stream | `EventStream` | `openhands/events/stream.py` | Ordered, persisted pub/sub log of `Action`s and `Observation`s |
| Controller | `AgentController` | `openhands/controller/agent_controller.py` | State machine; asks the agent for the next action |
| Agent | `Agent` subclasses (`CodeActAgent`, ...) | `openhands/controller/agent.py`, `openhands/agenthub/` | Turns `State` into an `Action` using an `LLM` |
| LLM | `LLM` | `openhands/llm/llm.py` | LiteLLM wrapper with retries, metrics and tool-call emulation |
| Runtime | `Runtime` subclasses | `openhands/runtime/` | Executes actions in a sandbox and emits observations |
| Memory | `Memory` | `openhands/memory/memory.py` | Answers `RecallAction`s with microagent knowledge and workspace context |
| Condenser | `Condenser` subclasses | `openhands/memory/condenser/` | Shrinks history before it is sent to the LLM |
| Conversation memory | `ConversationMemory` | `openhands/memory/conversation_memory.py` | Converts events to LLM `Message`s |
| Storage | `FileStore` subclasses | `openhands/storage/` | Persists events, metadata, settings, secrets |
| Server | FastAPI + Socket.IO app | `openhands/server/` | Web UI backend, conversation management |

## Subscribers

`EventStreamSubscriber` (`openhands/events/stream.py`) values: `agent_controller`, `openhands_resolver`, `server`, `runtime`, `memory`, `main`, `test`. Each subscriber gets its own single-thread `ThreadPoolExecutor`, so callbacks for one subscriber are processed in order.

```mermaid
flowchart LR
    U[User / UI / CLI] -->|MessageAction| ES((EventStream))
    ES --> AC[AgentController]
    AC -->|State| AG[Agent]
    AG -->|LLM.completion| LLM[LLM / LiteLLM]
    AG -->|Action| AC
    AC -->|Action| ES
    ES --> RT[Runtime]
    RT -->|Observation| ES
    ES --> MEM[Memory]
    MEM -->|RecallObservation| ES
    ES --> SRV[Server / Socket.IO]
    SRV -->|oh_event| U
    ES --> FS[(FileStore: events/*.json)]
```

## Main loop

1. A `MessageAction` from the user is added with `EventSource.USER`.
2. `AgentController` reacts: on the first message it emits a `RecallAction` (`WORKSPACE_CONTEXT`); `Memory` answers with a `RecallObservation` (repository info, runtime info, repo microagents).
3. The controller sets `AgentState.RUNNING` and calls `_step()`: `Agent.step(state)` returns an `Action`.
4. The action passes security/confirmation checks ([6-Security](6-Security.md)) and is added to the stream.
5. `Runtime.on_event` executes it and adds an `Observation` with `EventSource.ENVIRONMENT`; the controller steps again.
6. The loop stops on `AgentFinishAction` (`FINISHED`), `MessageAction` with `wait_for_response` (`AWAITING_USER_INPUT`), errors, stuck detection, or iteration/budget limits ([3.4-Cost Control and Metrics](3.4-Cost%20Control%20and%20Metrics.md)).

Programmatic entry points that wire these pieces together live in `openhands/core/setup.py` (`create_runtime`, `initialize_repository_for_runtime`, `create_memory`, `create_agent`, `create_controller`, `generate_sid`) and `openhands/core/main.py` (`run_controller`). The web server wires the same components in `AgentSession` (see [9.1-Sessions and Conversations](9.1-Sessions%20and%20Conversations.md)).

Subpages: [2.1-Event System](2.1-Event%20System.md), [2.2-Agent Controller](2.2-Agent%20Controller.md), [2.3-Agents](2.3-Agents.md), [2.4-Memory and Condensers](2.4-Memory%20and%20Condensers.md).
