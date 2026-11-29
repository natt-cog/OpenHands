7-Memory and Context
# Memory and Context

Package: `openhands/memory/` (plus `openhands/microagent/` and `openhands/utils/prompt.py`)

"Memory" in OpenHands covers three separate things:

| Concern | Component | Lifetime |
|---------|-----------|----------|
| **Context retrieval**: repo info, runtime info, microagent knowledge | `memory/memory.py:Memory` (EventStream subscriber) | Per conversation |
| **Prompt construction**: events → LLM messages | `memory/conversation_memory.py:ConversationMemory` | Per agent |
| **History compression**: keeping the prompt within the context window | `memory/condenser/` (`Condenser`, `View`) | Per agent |

## Memory (context retrieval)

`Memory` subscribes to the `EventStream` as `EventStreamSubscriber.MEMORY` and answers `RecallAction`s:

```mermaid
flowchart TD
    UM["User MessageAction"] --> AC["AgentController"]
    AC -- "first user message" --> R1["RecallAction(WORKSPACE_CONTEXT)"]
    AC -- "later messages" --> R2["RecallAction(KNOWLEDGE)"]
    R1 --> M["Memory._on_event"]
    R2 --> M
    M -- workspace --> WO["RecallObservation: repo name/dir/branch, repo_instructions, runtime_hosts, date, custom_secrets_descriptions, conversation_instructions, working_dir, triggered microagents"]
    M -- knowledge --> KO["RecallObservation: triggered microagents only"]
    M -- "nothing found" --> NO["NullObservation(cause=recall id)"]
    WO --> AC2["controller clears pending action, steps agent"]
    KO --> AC2
    NO --> AC2
```

Information sources:
- **Global microagents** from `<repo>/microagents/` (`GLOBAL_MICROAGENTS_DIR`).
- **User microagents** from `~/.openhands/microagents/` (`USER_MICROAGENTS_DIR`).
- **Workspace / repository microagents**, loaded by the runtime with `Runtime.get_microagents_from_selected_repo()` and passed to `load_user_workspace_microagents()`. These include org-level microagents from `<org>/.openhands` (or `<org>/openhands-config` on GitLab), the repo's `.openhands/microagents/`, `.cursorrules`, `AGENTS.md`, and legacy `.openhands_instructions`.
- `set_repository_info()`, `set_runtime_info(runtime, custom_secrets_descriptions, working_dir)` (which supplies `available_hosts` from `runtime.web_hosts` and `additional_agent_instructions`), and `set_conversation_instructions()`.

Repo microagents can also define MCP stdio servers. `Memory.get_microagent_mcp_tools()` returns them for `add_mcp_tools_to_agent` (see [12-MCP Integration](12-MCP%20Integration.md)).

The resulting `RecallObservation` is rendered into the prompt by `PromptManager.build_workspace_context()` (`additional_info.j2`) and `build_microagent_info()` (`microagent_info.j2`).

## ConversationMemory (prompt construction)

`ConversationMemory.process_events(condensed_history, initial_user_action, max_message_chars, vision_is_active)`:

1. Ensures a system message and the initial user message exist (`_ensure_system_message`, `_ensure_initial_user_message`).
2. Converts each action with `_process_action` and each observation with `_process_observation`. For function-calling models it buffers assistant messages until all of their tool results are present.
3. Filters out duplicate microagent knowledge that already appeared in earlier events.
4. Removes unmatched tool calls/results and merges consecutive user messages.
5. `apply_prompt_caching()` adds cache-control markers to the system message and recent turns when the model supports caching.

## Condensers (history compression)

Condensers are covered in [7.2-Context Condensers](7.2-Context%20Condensers.md). Briefly:
- `State.view` returns a `View`: the history after applying every `CondensationAction` (forgotten IDs removed, latest summary inserted).
- `agent.condenser.condensed_history(state)` returns either a `View` to send to the LLM, or a `Condensation` whose `CondensationAction` the agent must return as its next action.

## Related pages
- [7.1-Microagents](7.1-Microagents.md)
- [7.2-Context Condensers](7.2-Context%20Condensers.md)
