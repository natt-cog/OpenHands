8-Microagents

# Microagents

Microagents are Markdown files with YAML frontmatter that inject specialized instructions into an agent's prompt. They are OpenHands' main *prompt extension* mechanism and are implemented in `openhands/microagent/` (`microagent.py`, `types.py`), loaded by `openhands/memory/memory.py` (`Memory`) and `openhands/runtime/base.py` (`Runtime.get_microagents_from_selected_repo`), and rendered into the prompt by `openhands/memory/conversation_memory.py` (`ConversationMemory`). They are only used when `AgentConfig.enable_prompt_extensions` is true.

## Types

`MicroagentType` (`openhands/microagent/types.py`):

| Type | Value | Class | Activation |
|------|-------|-------|------------|
| `REPO_KNOWLEDGE` | `repo` | `RepoMicroagent` | Always active; content is added to the workspace context of the first user message |
| `KNOWLEDGE` | `knowledge` | `KnowledgeMicroagent` | Activated when any `triggers` keyword appears (case-insensitive substring, `match_trigger`) in a user message |
| `TASK` | `task` | `TaskMicroagent` (subclass of `KnowledgeMicroagent`) | Triggered by `/<name>`; declares `inputs` that the agent must ask the user for |

`MicroagentMetadata` fields: `name` (default `'default'`), `type`, `version` (`'1.0.0'`), `agent` (`'CodeActAgent'`), `triggers`, `inputs` (`InputMetadata(name, description)`), and `mcp_tools` (`MCPConfig`).

`BaseMicroagent.load(path, microagent_dir, file_content)` parses the frontmatter with `python-frontmatter` and **infers** the type regardless of the declared `type`: if `inputs` exist it is `TASK` (and `/<name>` is added to triggers), else if `triggers` exist it is `KNOWLEDGE`, else `REPO_KNOWLEDGE`. The name is derived from the path relative to the microagents directory (e.g. `frontend/react` for `.openhands/microagents/frontend/react.md`). `TaskMicroagent.extract_variables` finds `${VAR}` placeholders and `_append_missing_variables_prompt` adds an instruction to ask the user for missing values. Invalid files raise `MicroagentValidationError`.

Example knowledge microagent (`microagents/github.md`):

```markdown
---
name: github
type: knowledge
version: 1.0.0
agent: CodeActAgent
triggers:
- github
- git
---
You have access to an environment variable, `GITHUB_TOKEN` ...
```

## Third-party instruction files

`BaseMicroagent.PATH_TO_THIRD_PARTY_MICROAGENT_NAME` maps `.cursorrules` to a repo microagent named `cursorrules`, and `agents.md` / `agent.md` (case-insensitive) to one named `agents`. `load_microagents_from_dir()` always looks for `.cursorrules` and the first of `AGENTS.md`, `agents.md`, `AGENT.md`, `agent.md` in the repository root (two levels above the microagents directory), then loads every `*.md` under the microagents directory recursively except `README.md`.

## Loading hierarchy

```mermaid
flowchart TB
    G["1. Global: OpenHands/microagents (GLOBAL_MICROAGENTS_DIR)"] --> M[Memory.repo_microagents / knowledge_microagents]
    U["2. User: ~/.openhands/microagents (USER_MICROAGENTS_DIR)"] --> M
    O["3. Org or user: <org>/.openhands repo, GitLab <org>/openhands-config, microagents/"] --> W[Runtime.get_microagents_from_selected_repo]
    R["4. Repository: <repo>/.openhands/microagents + .cursorrules + AGENTS.md"] --> W
    L["5. Legacy: .openhands_instructions"] --> W
    W -->|"Memory.load_user_workspace_microagents"| M
```

1. **Global (public) microagents** - `Memory._load_global_microagents()` loads `GLOBAL_MICROAGENTS_DIR`, the top-level `microagents/` folder of the OpenHands installation (e.g. `github.md`, `gitlab.md`, `bitbucket.md`, `docker.md`, `kubernetes.md`, `npm.md`, `ssh.md`, `security.md`, `code-review.md`, `fix_test.md`, `add_repo_inst.md`, `address_pr_comments.md`, `update_pr_description.md`, `agent_memory.md`, ...).
2. **User microagents** - `Memory._load_user_microagents()` loads `~/.openhands/microagents/` on the machine running the backend (created if missing).
3. **Organization/user-level repository** - `Runtime.get_microagents_from_org_or_user(selected_repository)` takes the owner of the selected repository (e.g. `acme-co` for `acme-co/api`) and shallow-clones `acme-co/.openhands` (for GitLab, `acme-co/openhands-config`, because GitLab project names cannot start with `.`; `_is_gitlab_repository` decides) into `<workspace>/org_openhands_<org>` using `ProviderHandler.get_authenticated_git_url`, then loads its `microagents/` folder.
4. **Repository microagents** - `Runtime.get_microagents_from_selected_repo` loads `<workspace>/<repo>/.openhands/microagents` (or `<workspace>/.openhands/microagents` when no repository is selected), including `.cursorrules` and `AGENTS.md`. Files are copied out of the sandbox with `copy_from` (zip) and parsed on the host by `_load_microagents_from_directory`.
5. **Legacy** - a `.openhands_instructions` file in the workspace or repository root becomes a `RepoMicroagent` named `repo_legacy`.

Steps 3-5 are called by `create_memory()` in `openhands/core/setup.py` (headless) and `AgentSession._create_memory()` in `openhands/server/session/agent_session.py` (server), and the results are added with `Memory.load_user_workspace_microagents()`. Because microagents are stored in dicts keyed by name, a later source with the same name replaces an earlier one, so repository microagents override organization, user and global ones.

## Runtime use: recall

```mermaid
sequenceDiagram
    participant User
    participant Ctrl as AgentController
    participant ES as EventStream
    participant Mem as Memory
    User->>Ctrl: MessageAction
    Ctrl->>ES: RecallAction(query, recall_type)
    ES->>Mem: on_event
    alt first user message
        Mem->>ES: RecallObservation(WORKSPACE_CONTEXT: repo_name, repo_directory, repo_instructions, runtime_hosts, date, custom_secrets_descriptions, conversation_instructions, microagent_knowledge)
    else later messages
        Mem->>ES: RecallObservation(KNOWLEDGE: microagent_knowledge) or NullObservation
    end
    ES->>Ctrl: observation
```

`AgentController._handle_message_action` emits a `RecallAction` for each user message: `RecallType.WORKSPACE_CONTEXT` for the first message, `RecallType.KNOWLEDGE` afterwards. `Memory._on_workspace_context_recall` concatenates all repo microagents into `repo_instructions` and adds triggered knowledge; `Memory._on_microagent_recall` returns only triggered knowledge (`MicroagentKnowledge(name, trigger, content)`). `ConversationMemory` renders these observations through the agent's Jinja templates (`additional_info.j2`, `microagent_info.j2`) and filters out names listed in `AgentConfig.disabled_microagents` (for example the resolver disables `github` for `CodeActAgent`).

## MCP tools from microagents

Always-active repo microagents can declare `mcp_tools` in frontmatter. `Memory.get_microagent_mcp_tools()` collects them and `add_mcp_tools_to_agent` registers their stdio servers in the sandbox MCP proxy (see [7-Model Context Protocol](7-Model%20Context%20Protocol.md)).

## API and UI

- `GET /api/conversations/{id}/microagents` (`openhands/server/routes/conversation.py`) lists the microagents loaded for a running conversation.
- `GET /api/user/repository/{repository_name}/microagents` and `.../microagents/content?file_path=...` (`openhands/server/routes/git.py`) list and read microagents in a repository through the Git provider API without starting a sandbox.
- `GET /api/microagent-management/conversations` (`manage_conversations.py`) lists conversations that were started to create or edit microagents from the UI's microagent management page.
