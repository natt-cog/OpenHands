5-Memory and Context Management
# Memory and Context Management

"Memory" in OpenHands has three distinct parts:

| Part | Code | Role |
|---|---|---|
| Recall memory | `openhands/memory/memory.py` (`Memory`) | Answers `RecallAction`s with workspace context and microagent knowledge |
| Conversation memory | `openhands/memory/conversation_memory.py` (`ConversationMemory`) | Converts the event history into LLM `Message`s |
| Condensers | `openhands/memory/condenser/` | Shrink the history to fit context windows and control cost |

Microagents, the main content source for recall, are described in [5.2-Microagents](5.2-Microagents.md).

# Memory (recall)

`Memory(event_stream, sid, status_callback)` subscribes to the `EventStream` as `EventStreamSubscriber.MEMORY` and loads microagents at construction:

- `_load_global_microagents()` — Markdown files from the repository's top-level `microagents/` directory.
- `_load_user_microagents()` — `~/.openhands/microagents/`.
- `load_user_workspace_microagents(list)` — microagents found in the selected repository (and org/user-level `.openhands` repositories) by the runtime.

It also stores context set by the session: `set_repository_info(repo_name, repo_directory, branch_name)`, `set_runtime_info(runtime, custom_secrets_descriptions, working_dir)`, `set_conversation_instructions(...)`.

```mermaid
sequenceDiagram
    participant U as User
    participant C as AgentController
    participant ES as EventStream
    participant M as Memory
    participant A as Agent

    U->>ES: MessageAction (first)
    ES->>C: on_event
    C->>ES: RecallAction(recall_type=WORKSPACE_CONTEXT, query=message)
    ES->>M: on_event
    M->>M: repo info, runtime hosts, date, repo instructions,<br/>triggered knowledge, secrets descriptions,<br/>conversation instructions, working dir
    M->>ES: RecallObservation(cause=recall.id)
    ES->>C: observation clears pending action -> step
    C->>A: step(state)
    U->>ES: MessageAction (later)
    C->>ES: RecallAction(KNOWLEDGE)
    M->>ES: RecallObservation(microagent_knowledge) or NullObservation
```

- `RecallType` (`openhands/events/event.py`) has `WORKSPACE_CONTEXT` and `KNOWLEDGE`.
- `_on_workspace_context_recall` returns a `RecallObservation` with `repo_name`, `repo_directory`, `repo_branch`, `repo_instructions` (concatenated repo microagents), `runtime_hosts`, `additional_agent_instructions`, `date`, `custom_secrets_descriptions`, `conversation_instructions`, `working_dir` and `microagent_knowledge`.
- `_on_microagent_recall` / `_find_microagent_knowledge(query)` match knowledge microagent triggers against the message text and return `MicroagentKnowledge(name, trigger, content)`, skipping `disabled_microagents`.
- If nothing is found, a `NullObservation` with the recall's id as cause is returned, which still lets the controller step.
- `get_microagent_mcp_tools()` collects MCP server configs declared in microagent frontmatter (used by `add_mcp_tools_to_agent`).

# Context assembly for the LLM

```mermaid
flowchart LR
    H[State.history] --> CO[Condenser] --> V[View]
    V --> CM[ConversationMemory.process_events]
    PM[PromptManager templates] --> CM
    CM --> MSG[System + user/assistant/tool messages]
    MSG --> CACHE[prompt caching markers]
    CACHE --> LLM
```

`RecallObservation`s are rendered by `ConversationMemory` through `PromptManager.build_workspace_context()` (`additional_info.j2`) and `build_microagent_info()` (`microagent_info.j2`), so repository instructions and knowledge appear as user-role content in the prompt.
