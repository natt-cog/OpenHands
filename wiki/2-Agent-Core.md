2-Agent Core
# Agent Core

The agent core is the decision-making engine of OpenHands. It turns a user task into a loop of **actions** (commands, edits, browsing, messages) and **observations** (their results), mediated by an **event stream**. The same core is used by the web server, the CLI, headless mode, the issue resolver and the evaluation harness.

## Main components

| Component | Location | Role |
| --- | --- | --- |
| `AgentController` | `openhands/controller/agent_controller.py` | Drives the loop, manages state, limits, delegation, confirmation, errors |
| `State`, `StateTracker`, control flags | `openhands/controller/state/` | Conversation state, history, iteration/budget limits, persistence |
| `Agent` + implementations | `openhands/controller/agent.py`, `openhands/agenthub/` | Decide the next action from the state (`CodeActAgent` is the default) |
| `LLM`, `LLMRegistry` | `openhands/llm/` | LiteLLM wrapper with retries, cost metrics, function-calling emulation, routing |
| `Memory`, `ConversationMemory`, condensers | `openhands/memory/` | Microagent recall, event→message conversion, context condensation |
| `EventStream`, actions, observations | `openhands/events/` | Typed, persisted pub/sub event log |
| `PromptManager`, microagents | `openhands/utils/prompt.py`, `openhands/microagent/` | Jinja2 prompts and modular knowledge |
| Security analyzers | `openhands/security/` | Risk assessment for confirmation mode |

## Execution loop

```mermaid
sequenceDiagram
    participant U as User / Client
    participant ES as EventStream
    participant C as AgentController
    participant M as Memory
    participant A as Agent (CodeActAgent)
    participant L as LLM
    participant R as Runtime
    U->>ES: MessageAction (source=user)
    ES->>C: on_event
    C->>ES: RecallAction
    ES->>M: on_event(RecallAction)
    M->>ES: RecallObservation (workspace context / microagent knowledge)
    ES->>C: on_event -> should_step -> _step()
    C->>A: agent.step(state)
    A->>L: completion(messages, tools)
    L-->>A: tool calls
    A-->>C: Action (e.g. CmdRunAction)
    C->>ES: add_event(action, source=agent)
    ES->>R: on_event(action)
    R->>ES: Observation (e.g. CmdOutputObservation)
    ES->>C: on_event -> next step
    A-->>C: AgentFinishAction
    C->>ES: AgentStateChangedObservation(FINISHED)
```

All components communicate only through the `EventStream`: they subscribe with an `EventStreamSubscriber` ID (`agent_controller`, `runtime`, `memory`, `server`, `main`, `openhands_resolver`, `test`) and publish new events with `add_event()`.

## Subpages

- [AgentController & State Management](2.1-AgentController-and-State-Management.md)
- [Agents (agenthub)](2.2-Agents-agenthub.md) – including [CodeAct Tools & Function Calling](2.2.1-CodeAct-Tools-and-Function-Calling.md) and [Prompts & Microagents](2.2.2-Prompts-and-Microagents.md)
- [LLM Layer](2.3-LLM-Layer.md)
- [Memory & Condensers](2.4-Memory-and-Condensers.md)
- [Events, Actions & Observations](2.5-Events-Actions-and-Observations.md)
- [Security Analyzers](2.6-Security-Analyzers.md)
