6-Memory and Context
# Memory and Context

OpenHands separates the full event record, the context selected for a particular decision, and the LLM wire format. [Memory](../openhands/memory/memory.py) produces recall events, [Condenser](../openhands/memory/condenser/condenser.py) reduces the prompt history, and [ConversationMemory](../openhands/memory/conversation_memory.py) turns events into model messages.

## Context flow

```mermaid
flowchart LR
    U["User or agent message"] --> R["Recall action"]
    R --> M["Memory subscriber"]
    M --> O["Recall observation"]
    O --> H["Conversation history"]
    H --> V["Condensed view"]
    V --> P["ConversationMemory"]
    P --> L["Model messages"]
```

The recall path is conditional; not every message triggers retrieval. Condensation selects model context rather than deleting persisted session data.

- [Prompt Construction](6.1-Prompt-Construction.md)
- [Microagents](6.2-Microagents.md)
- [History Condensation](6.3-History-Condensation.md)

## What each layer owns

| Layer | Main method | Result |
| --- | --- | --- |
| Workspace retrieval | `Memory._on_event` | Correlated recall observation, not a provider request. |
| History selection | `Condenser.condensed_history` | A prompt view or a new condensation action. |
| Model message assembly | `ConversationMemory.process_events` | Ordered messages and complete tool-call groups. |
| Provider adaptation | `LLM.format_messages_for_llm` | Provider-compatible message dictionaries. |

Schema defaults in [AgentConfig](../openhands/core/config/agent_config.py) can be overridden by named settings; see [config.template.toml](../config.template.toml).

| Key | Default | Effect |
| --- | --- | --- |
| `agent.enable_prompt_extensions` | `true` | Enables prompt extensions. |
| `agent.enable_history_truncation` | `true` | Lets the controller recover from supported context failures by requesting condensation. |
| `agent.disabled_microagents` | Empty list | Suppresses named microagents when configured. |

A missing microagent match is not a condenser failure, and a provider context exception does not imply the event store lost any messages. Extend whichever stage owns the desired change rather than rewriting persisted history just to alter a prompt.
