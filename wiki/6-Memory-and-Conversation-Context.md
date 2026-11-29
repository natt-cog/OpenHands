6-Memory and Conversation Context
# Memory and Conversation Context

`openhands/memory` has three jobs:

1. **`Memory`** (`memory.py`): an event-stream subscriber that answers `RecallAction`s with workspace context and microagent knowledge.
2. **`ConversationMemory`** (`conversation_memory.py`): turns the event history into the `Message` list sent to the LLM.
3. **Condensers** (`condenser/`) and **`View`** (`view.py`): keep the history within the context window (see 6.1).

# `Memory`: recall

```mermaid
sequenceDiagram
    participant C as AgentController
    participant E as EventStream
    participant M as Memory
    C->>E: RecallAction(recall_type=WORKSPACE_CONTEXT, query=first user message)
    E->>M: on_event
    M->>M: _on_workspace_context_recall()
    M->>E: RecallObservation(repo info, runtime hosts, date, working_dir, repo instructions, conversation instructions, custom secret descriptions, triggered knowledge)
    Note over C,M: later user messages
    C->>E: RecallAction(recall_type=KNOWLEDGE, query=message)
    E->>M: on_event
    M->>M: _on_microagent_recall(): keyword match
    M->>E: RecallObservation(microagent_knowledge) or nothing
```

- `Memory` subscribes as `EventStreamSubscriber.MEMORY`. Each `RecallObservation` has `cause` set to the recall action id, which clears the controller's pending action.
- At startup it loads global microagents (`microagents/` at the repository root, `GLOBAL_MICROAGENTS_DIR`) and user microagents (`~/.openhands/microagents/`, `USER_MICROAGENTS_DIR`). `load_user_workspace_microagents()` adds repo microagents loaded by the runtime.
- `set_runtime_info(runtime, custom_secrets_descriptions, working_dir)` records the sandbox's exposed hosts (`runtime.web_hosts`), date and working directory. `set_repository_info(repo, directory, branch)` records the selected repository. `set_conversation_instructions(...)` adds extra instructions (for example from the resolver or Slack integrations).
- `disabled_microagents` in `AgentConfig` filters out microagents by name.
- `get_microagent_mcp_tools()` collects MCP server configs declared by repo microagents (see 8).

# `ConversationMemory`: events to messages

`process_events(condensed_history, initial_user_action, max_message_chars, vision_is_active)`:

```mermaid
flowchart LR
    EV[View events] --> SYS[_ensure_system_message]
    SYS --> USR[_ensure_initial_user_message]
    USR --> LOOP{for each event}
    LOOP -->|Action| PA[_process_action]
    LOOP -->|Observation| PO[_process_observation]
    PA --> PEND[pending tool-call assistant messages]
    PO --> TOOL[tool role messages matched by tool_call_id]
    PEND --> OUT[messages]
    TOOL --> OUT
    OUT --> FILT[_filter_unmatched_tool_calls]
    FILT --> FMT[_apply_user_message_formatting]
```

- **Actions** with `tool_call_metadata` become assistant messages with `tool_calls`. A `MessageAction` becomes a `user` or `assistant` message, with images when vision is on. A `SystemMessageAction` becomes the `system` message.
- **Observations** with `tool_call_metadata` become `tool` messages. Others are rendered as user text. Output longer than `max_message_chars` is truncated. `RecallObservation` is rendered with the `additional_info.j2` and `microagent_info.j2` templates. Already-shown microagents are not repeated (`_filter_agents_in_microagent_obs`).
- `_filter_unmatched_tool_calls` drops tool calls without results and results without calls, which LLM APIs reject.
- `apply_prompt_caching(messages)` marks the last user/tool message (and the system message) as cacheable for providers that support prompt caching.
