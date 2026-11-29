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
