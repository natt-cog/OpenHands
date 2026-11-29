7-Memory and Context Management
# Memory and Context Management

"Memory" in OpenHands covers three separate concerns:

| Concern | Component | Source |
|---|---|---|
| Inject knowledge into the conversation (repository instructions, runtime info, keyword-triggered tips) | `Memory` plus microagents | `openhands/memory/memory.py`, `openhands/microagent/` |
| Keep the history within the model's context window | Condensers and `View` | `openhands/memory/condenser/`, `openhands/memory/view.py` |
| Turn events into LLM chat messages | `ConversationMemory` and `PromptManager` | `openhands/memory/conversation_memory.py`, `openhands/utils/prompt.py` |

Subpages: [Condensers](7.1-Condensers.md), [Microagents](7.2-Microagents.md), [Conversation Memory and Prompts](7.3-Conversation%20Memory%20and%20Prompts.md).

## The Memory component

`Memory` subscribes to the event stream as `EventStreamSubscriber.MEMORY` and answers `RecallAction`s. It is created by `openhands/core/setup.py:create_memory` (CLI and headless) or `AgentSession._create_memory` (server).

```mermaid
sequenceDiagram
    participant U as User
    participant C as AgentController
    participant S as EventStream
    participant M as Memory
    U->>S: MessageAction (first message)
    S->>C: on_event
    C->>S: RecallAction(WORKSPACE_CONTEXT, query=message)
    S->>M: on_event
    M->>M: repo microagents + repo info + runtime info + triggered knowledge
    M->>S: RecallObservation (or NullObservation), cause=recall id
    S->>C: on_event: pending action resolved, step
    U->>S: later MessageAction
    C->>S: RecallAction(KNOWLEDGE)
    M->>S: RecallObservation with microagent_knowledge if a trigger matches
```

State held by `Memory`:

- `repo_microagents` and `knowledge_microagents`, loaded from three places:
  - global microagents in the repository's top-level `microagents/` directory (`GLOBAL_MICROAGENTS_DIR`), loaded at construction;
  - user microagents in `~/.openhands/microagents` (`USER_MICROAGENTS_DIR`);
  - workspace microagents passed in by `load_user_workspace_microagents()` after the runtime has read them from the cloned repository (see [Microagents](7.2-Microagents.md));
- `repository_info` (`RepositoryInfo`: repo name, directory, branch) set by `set_repository_info`;
- `runtime_info` (`RuntimeInfo`: date, available hosts, additional agent instructions, custom secret descriptions, working dir) set by `set_runtime_info`;
- `conversation_instructions` set by `set_conversation_instructions` (for example instructions passed by the resolver or an integration).

Disabled microagents (`AgentConfig.disabled_microagents`) are skipped. Errors are reported through `set_runtime_status(RuntimeStatus.ERROR_MEMORY, ...)`.

`get_microagent_mcp_tools()` returns MCP server configs declared in repo microagent frontmatter; `openhands/mcp/utils.py:add_mcp_tools_to_agent` merges them into the agent's MCP configuration.

## Where context ends up

The `RecallObservation` is rendered by `ConversationMemory` into the prompt with the agent's `additional_info.j2` and `microagent_info.j2` templates. Workspace context therefore appears once, right after the first user message, and triggered knowledge appears after the message that triggered it.
