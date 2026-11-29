8-Memory and Context
# Memory and Context

"Memory" in OpenHands covers three related concerns:

1. **Knowledge retrieval**: `openhands/memory/memory.py::Memory` answers `RecallAction`s with workspace context and microagent knowledge.
2. **History condensation**: `openhands/memory/condenser/` decides which past events go to the LLM, using a `View`.
3. **Prompt construction**: `openhands/memory/conversation_memory.py::ConversationMemory` together with `openhands/utils/prompt.py::PromptManager` turns events into LLM `Message`s.

```mermaid
flowchart LR
    subgraph Recall["Recall (EventStream subscriber)"]
        RA[RecallAction] --> MEM[Memory]
        MEM --> RO[RecallObservation]
    end
    subgraph AgentStep["Inside Agent.step"]
        H[state.history] --> C[Condenser]
        C --> V[View]
        V --> CM[ConversationMemory]
        PM[PromptManager] --> CM
        CM --> MSG[list of Message]
    end
    RO -.part of history.-> H
```

## `Memory` component

`Memory` subscribes to the event stream as `EventStreamSubscriber.MEMORY`.

At construction it loads:
* **Global microagents** from `GLOBAL_MICROAGENTS_DIR`, the repository's top-level `microagents/` folder.
* **User microagents** from `~/.openhands/microagents/`, which it creates if missing.

Later the session adds more:
* `load_user_workspace_microagents(list)`: microagents found in the workspace or selected repository (`Runtime.get_microagents_from_selected_repo`), including org-level ones.
* `set_repository_info(repo_name, repo_directory, branch)`.
* `set_runtime_info(runtime, custom_secrets_descriptions, working_dir)`: available web hosts and ports, the date, runtime-specific `additional_agent_instructions`, and secret descriptions.
* `set_conversation_instructions(text)`: extra per-conversation instructions, for example from the resolver or Slack.

On a `RecallAction`:

| `recall_type` | Result |
|---------------|--------|
| `WORKSPACE_CONTEXT` (first user message) | `RecallObservation` with repository info, runtime info, the concatenated content of all **repo** microagents (`repo_instructions`), any **knowledge** microagents triggered by the message text, the date, secret descriptions, conversation instructions, and the working directory |
| `KNOWLEDGE` (later user or agent messages) | `RecallObservation` with only the triggered knowledge microagents |
| nothing to report | `NullObservation` (still with `cause` set, so the controller's pending recall clears) |

`get_microagent_mcp_tools()` collects `mcp_tools` from repo microagents. `add_mcp_tools_to_agent` adds them as stdio MCP servers.

Errors are reported through `status_callback` as `RuntimeStatus.ERROR_MEMORY`.

## Sub-pages

* [Microagents](8.1-Microagents.md): file format, types, and where they are loaded from.
* [Condensers](8.2-Condensers.md): strategies for keeping history within the context window.
* [Prompt Construction](8.3-Prompt-Construction.md): how events become LLM messages.
