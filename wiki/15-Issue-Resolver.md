15-Issue Resolver
# Issue Resolver

`openhands/resolver` resolves a GitHub, GitLab or Bitbucket issue, or PR review comments, without the web UI. It is used by the OpenHands GitHub Action and can be run directly.

# Flow

```mermaid
sequenceDiagram
    participant U as User / CI
    participant RI as resolve_issue.py (IssueResolver)
    participant H as IssueHandler (provider interface)
    participant C as run_controller
    participant RT as Runtime
    participant SP as send_pull_request.py
    U->>RI: --selected-repo owner/repo --issue-number N --issue-type issue|pr
    RI->>H: download issue / PR, comments, review threads
    RI->>RI: build prompt from prompts/ templates + repo instructions
    RI->>RT: create_runtime, initialize_runtime (clone, checkout, git config)
    RI->>C: run_controller(initial MessageAction, fake_user_response_fn)
    C-->>RI: final State
    RI->>RT: complete_runtime: git diff against base commit
    RI->>RI: guess_success via LLM, write ResolverOutput to output.jsonl
    U->>SP: send_pull_request --issue-number N --pr-type draft|ready|branch
    SP->>SP: apply_patch / initialize_repo / make_commit
    SP->>H: push branch, create_pull_request or update_existing_pull_request, comment
```

# Components

| File | Contents |
|---|---|
| `issue_resolver.py` | `IssueResolver`: builds config (`update_openhands_config`, `update_sandbox_config`), `initialize_runtime`, `process_issue`, `complete_runtime`, `resolve_issue` |
| `resolve_issue.py` | CLI entry |
| `interfaces/issue.py` | `Issue`, `ReviewThread`, `IssueHandlerInterface` (URLs, headers, branches, comments, PR creation, reviewers) |
| `interfaces/github.py`, `gitlab.py`, `bitbucket.py` | Provider implementations |
| `interfaces/issue_definitions.py` | `ServiceContextIssue` / `ServiceContextPR`: prompt building and success checks for issues vs PR comments |
| `issue_handler_factory.py` | Picks the handler for the platform |
| `send_pull_request.py` | Apply the patch, commit, push, open or update the PR, reply to comments |
| `patching/` | Unified diff parsing and application |
| `resolver_output.py` | `ResolverOutput` record (instruction, history, git patch, metrics, success, explanation) |
| `prompts/` | Jinja templates for resolve and guess-success prompts |
| `visualize_resolver_output.py` | Render an output file for review |

The platform is detected from the repository and the provider token (`GITHUB_TOKEN`, `GITLAB_TOKEN`, `BITBUCKET_TOKEN`).
