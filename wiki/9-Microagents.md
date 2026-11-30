9-Microagents

# Microagents

Microagents are Markdown files with optional YAML frontmatter that add specialised instructions to the agent's prompt. They are loaded by `openhands/microagent/microagent.py` and served to the agent by `Memory` (see [8-Memory and Context Management](8-Memory_and_Context_Management.md)).

## Types

`MicroagentType` (`openhands/microagent/types.py`):

| Type | Value | Class | When it is used |
|---|---|---|---|
| Repository | `repo` | `RepoMicroagent` | Always active for the workspace; content goes into `repo_instructions` |
| Knowledge | `knowledge` | `KnowledgeMicroagent` | Added when one of its `triggers` appears (case-insensitive substring) in a user or agent message |
| Task | `task` | `TaskMicroagent` | A knowledge microagent triggered by `/<name>`, with `inputs`; `${variable}` placeholders are extracted and the agent is told to ask the user for missing values |

If `type` is missing, it is inferred: `inputs` → task, `triggers` → knowledge, otherwise repo.

## File format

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

You have access to an environment variable, `GITHUB_TOKEN`, ...
```

`MicroagentMetadata` fields: `name`, `type`, `version`, `agent`, `triggers`, `inputs` (`InputMetadata` with `name` and `description`), and `mcp_tools` (an `MCPConfig`; only stdio servers are accepted). The name defaults to the path relative to the microagents directory.

Third-party instruction files are also loaded as repository microagents: `.cursorrules` (name `cursorrules`), `AGENTS.md` / `agents.md` / `AGENT.md` / `agent.md` (name `agents`) at the repository root, and the legacy `.openhands_instructions` file (name `repo_legacy`).

## Sources

```mermaid
flowchart TD
    G["microagents/ in this repo<br/>(global)"] --> M[Memory]
    U["~/.openhands/microagents<br/>(user)"] --> M
    O["org/user repo<br/>&lt;org&gt;/.openhands or &lt;org&gt;/openhands-config (GitLab)"] --> R[Runtime.get_microagents_from_selected_repo]
    W["&lt;workspace&gt;/.openhands/microagents/<br/>.cursorrules, AGENTS.md"] --> R
    R -- load_user_workspace_microagents --> M
    M -- RecallObservation --> A[Agent prompt]
```

- **Global**: the top-level `microagents/` directory ships with OpenHands. Examples: `github.md`, `gitlab.md`, `bitbucket.md`, `docker.md`, `kubernetes.md`, `npm.md`, `ssh.md`, `security.md`, `code-review.md`, `fix_test.md`, `update_pr_description.md`, `address_pr_comments.md`, `add_agent.md`, `add_repo_inst.md`, `agent_memory.md`, `default-tools.md`.
- **User**: `~/.openhands/microagents`, created if missing.
- **Organization**: if a repository is selected, `Runtime.get_microagents_from_org_or_user` clones `<org>/.openhands` (or `<org>/openhands-config` on GitLab) and loads its `microagents/` directory.
- **Repository**: `Runtime.get_microagents_from_selected_repo` reads `.openhands/microagents/` (and the third-party files) from the cloned repository inside the sandbox. Files are copied from the sandbox with `copy_from` and parsed on the host.

`load_microagents_from_dir` returns `(repo_agents, knowledge_agents)`; task microagents are stored with knowledge microagents.

## Related repository files

The runtime also looks at two other files under `.openhands/` (see [10-Runtime](10-Runtime.md)):

- `.openhands/setup.sh` runs after the repository is cloned (`maybe_run_setup_script`).
- `.openhands/pre-commit.sh` is installed as a git pre-commit hook (`maybe_setup_git_hooks`).

## Server API

`openhands/server/routes/conversation.py` and `openhands/server/routes/git.py` expose microagent listings (`MicroagentResponse`, `MicroagentContentResponse`) for the UI, and the `microagent_management` frontend route lets users browse and create microagents for their repositories.

## Related pages

- [8-Memory and Context Management](8-Memory_and_Context_Management.md)
- [20-Extension Points](20-Extension_Points.md)
