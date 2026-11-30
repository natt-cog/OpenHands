8-Memory and Context Management

# Memory and Context Management

"Memory" in OpenHands covers three different things:

| Component | File | Question it answers |
|---|---|---|
| `Memory` | `openhands/memory/memory.py` | What extra context (repository info, microagents, runtime hosts, instructions) should the agent receive? |
| `ConversationMemory` | `openhands/memory/conversation_memory.py` | How is the event history turned into LLM messages? |
| `Condenser` | `openhands/memory/condenser/` | How is a long history shortened to fit the context window? See [8.1-Condensers](8.1-Condensers.md). |

## Memory (context recall)

`Memory` is created by `create_memory` (`openhands/core/setup.py`) or by `AgentSession._create_memory` (server). It subscribes to the event stream as `EventStreamSubscriber.MEMORY` and only reacts to `RecallAction`s.

```mermaid
sequenceDiagram
    participant C as AgentController
    participant ES as EventStream
    participant M as Memory
    C->>ES: RecallAction(WORKSPACE_CONTEXT, query=first user message)
    ES->>M: on_event
    M->>M: collect repo microagents + triggered knowledge microagents
    M->>ES: RecallObservation(repo_name, repo_directory, repo_branch, repo_instructions, runtime_hosts, date, custom_secrets_descriptions, conversation_instructions, working_dir, microagent_knowledge)
    C->>ES: RecallAction(KNOWLEDGE, query=later message)
    ES->>M: on_event
    M->>ES: RecallObservation(microagent_knowledge) or NullObservation
```

- **Workspace context** (first user message): concatenates the content of every repository microagent into `repo_instructions`, adds triggered knowledge microagents, and fills in the data set by `set_repository_info`, `set_runtime_info` (available hosts, additional agent instructions, date, custom secret descriptions, working directory) and `set_conversation_instructions`.
- **Knowledge** (later messages, from user or agent): returns only knowledge microagents whose triggers appear in the message.
- If nothing matches, a `NullObservation` is published so the controller still clears the pending recall.

Microagent sources, loaded in this order:

1. Global: the top-level `microagents/` directory of the repository (`GLOBAL_MICROAGENTS_DIR`).
2. User: `~/.openhands/microagents` (`USER_MICROAGENTS_DIR`).
3. Workspace: loaded by the runtime and passed in with `load_user_workspace_microagents`, see [9-Microagents](9-Microagents.md).

`get_microagent_mcp_tools` collects MCP server definitions declared in repository microagents so they can be added to the agent's MCP config. `set_runtime_status` forwards status messages to the UI through `status_callback`.

## ConversationMemory (events to messages)

`ConversationMemory.process_events(condensed_history, initial_user_action, max_message_chars, vision_is_active)` returns a list of `Message` objects:

1. `_ensure_system_message` and `_ensure_initial_user_message` guarantee the history starts with the `SystemMessageAction` and the first user message (the first one may have been condensed away).
2. Each event goes through `_process_action` or `_process_observation`:
   - Agent actions that came from tool calls become assistant messages with `tool_calls`; they are held in `pending_tool_call_action_messages` keyed by `response_id`.
   - Observations with `ToolCallMetadata` become `tool` role messages, stored in `tool_call_id_to_message`.
   - When all tool results for one LLM response are present, the assistant message and its tool messages are emitted together, so the LLM always sees valid call/result pairs.
   - `RecallObservation`s are rendered with `PromptManager.build_workspace_context` or `build_microagent_info`. Microagents already shown earlier are filtered out (`_filter_agents_in_microagent_obs`).
   - Text is truncated to `max_message_chars`; image URLs (browser screenshots, user images) are included only when vision is active.
3. `_filter_unmatched_tool_calls` removes tool calls without results and results without calls.
4. `_apply_user_message_formatting` merges consecutive user messages where needed.
5. CodeActAgent then calls `apply_prompt_caching` to mark the system message and the last user/tool message as cache breakpoints when caching is active.

## View

`View` (`openhands/memory/view.py`) is the list of events the agent can currently see. `View.from_events(events)` replays every `CondensationAction` in the history: forgotten event ids are removed, and the summary of the latest condensation is inserted as an `AgentCondensationObservation` at its `summary_offset`. It also records whether an unhandled `CondensationRequestAction` is present (`unhandled_condensation_request`). `State.view` exposes this.

## Related pages

- [8.1-Condensers](8.1-Condensers.md)
- [9-Microagents](9-Microagents.md)
