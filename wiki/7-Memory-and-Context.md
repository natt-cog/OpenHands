7-Memory and Context
# Memory and Context

"Memory" in OpenHands covers three concerns:

1. **Recall** — injecting workspace context and relevant knowledge into the conversation (`openhands/memory/memory.py`, microagents).
2. **Prompt assembly** — converting events into LLM messages (`openhands/memory/conversation_memory.py`).
3. **Condensation** — keeping the prompt within the context window (`openhands/memory/view.py`, `openhands/memory/condenser/`).

```mermaid
flowchart LR
    subgraph Recall
        MEM[Memory<br/>subscriber MEMORY]
        MA[(Microagents:<br/>global, user, repo)]
    end
    subgraph Prompt[Prompt assembly]
        V[View]
        COND[Condenser]
        CM[ConversationMemory]
    end
    ES[(EventStream)] -- RecallAction --> MEM
    MA --> MEM
    MEM -- RecallObservation --> ES
    ES -- State.history --> COND --> V --> CM --> MSGS[list of Message] --> LLM
```

# The `Memory` component

`Memory(event_stream, sid, status_callback=None)` subscribes to the stream as `EventStreamSubscriber.MEMORY`. On creation it loads **global microagents** (repository `microagents/` directory, `GLOBAL_MICROAGENTS_DIR`) and **user microagents** (`~/.openhands/microagents/`). Repository microagents are added later through `load_user_workspace_microagents(...)` after the runtime has cloned the repository.

It is configured by the session with:

| Setter | Data |
|---|---|
| `set_repository_info(repo_name, repo_directory, branch_name)` | Selected repository |
| `set_runtime_info(runtime, custom_secrets_descriptions, working_dir)` | Web hosts exposed by the sandbox, date, secret descriptions, working dir, additional agent instructions |
| `set_conversation_instructions(text)` | Per-conversation instructions (e.g. from integrations) |

## Handling `RecallAction`

```mermaid
flowchart TB
    E[RecallAction] --> T{recall_type and source}
    T -- WORKSPACE_CONTEXT, user --> W[_on_workspace_context_recall]
    T -- KNOWLEDGE, user or agent --> K[_on_microagent_recall]
    W --> WO{any repo/runtime info,<br/>repo instructions,<br/>or triggered knowledge?}
    WO -- yes --> RO1[RecallObservation:<br/>repo_name, repo_directory, repo_branch,<br/>repo_instructions, runtime_hosts,<br/>additional_agent_instructions, date,<br/>custom_secrets_descriptions,<br/>conversation_instructions, working_dir,<br/>microagent_knowledge]
    WO -- no --> N1[NullObservation]
    K --> KO{triggered knowledge microagents?}
    KO -- yes --> RO2[RecallObservation: microagent_knowledge]
    KO -- no --> N2[NullObservation]
    RO1 & RO2 & N1 & N2 --> PUB[publish with cause = RecallAction.id]
```

- `repo_instructions` is the concatenation of all **repo** microagents (always active).
- `_find_microagent_knowledge(query)` returns a `MicroagentKnowledge(name, trigger, content)` for every **knowledge** microagent whose trigger appears in the message; agent-disabled microagents (`AgentConfig.disabled_microagents`) are skipped.
- Because the controller waits for the observation whose `cause` matches the pending `RecallAction`, the agent always sees the recall result before its first LLM call after a user message.

`get_microagent_mcp_tools()` returns MCP server configurations declared in microagent frontmatter (`mcp_tools`), which are merged into the runtime's MCP config (see 9-MCP Integration). Runtime failures while loading are reported via `set_runtime_status`.

Sub-pages: 7.1-Microagents, 7.2-Conversation Memory and Condensers.
