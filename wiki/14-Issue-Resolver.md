14-Issue Resolver
# Issue Resolver

`openhands/resolver/` lets OpenHands resolve GitHub, GitLab and Bitbucket issues or address pull-request feedback **headlessly**, typically from CI (for example the `openhands-resolver` GitHub workflow). It reuses the core agent loop and runtime, and adds issue retrieval, prompt construction, success evaluation and PR creation.

# Modules

| Module | Purpose |
|---|---|
| `resolve_issue.py` | CLI entry (`python -m openhands.resolver.resolve_issue`): parses arguments and runs `IssueResolver.resolve_issue()` |
| `issue_resolver.py` | `IssueResolver` — config, runtime setup, agent run, output |
| `issue_handler_factory.py` | `IssueHandlerFactory.create()` → `ServiceContextIssue` or `ServiceContextPR` |
| `interfaces/issue.py` | `Issue`, `ReviewThread` models and `IssueHandlerInterface` ABC |
| `interfaces/github.py`, `gitlab.py`, `bitbucket.py` | Provider-specific issue/PR handlers (REST/GraphQL) |
| `interfaces/issue_definitions.py` | `ServiceContext`, `ServiceContextIssue`, `ServiceContextPR` — prompt building and `guess_success` |
| `prompts/resolve/`, `prompts/guess_success/`, `prompts/repo_instructions/` | Jinja templates for task instructions, success checks and per-repo instructions |
| `resolver_output.py` | `ResolverOutput` record written to `output.jsonl` |
| `send_pull_request.py` | Applies the patch and creates a branch, draft or ready PR |
| `patching/` | Unified-diff parsing and application (`patch.py`, `apply.py`) |
| `visualize_resolver_output.py`, `io_utils.py`, `utils.py` | Helpers |

# Flow

```mermaid
sequenceDiagram
    participant CI as CI workflow
    participant RI as resolve_issue.py
    participant IR as IssueResolver
    participant H as IssueHandler (ServiceContextIssue/PR)
    participant RT as Runtime
    participant AC as Agent loop (run_controller)
    participant SP as send_pull_request.py
    CI->>RI: --selected-repo --issue-number --issue-type --token ...
    RI->>IR: IssueResolver(args)
    IR->>H: extract_issue() (download issue, comments, review threads)
    IR->>RT: create runtime, clone repo, initialize_runtime (git config, setup)
    IR->>AC: run_controller(initial MessageAction from prompt template)
    AC-->>IR: final State (history, metrics)
    IR->>RT: complete_runtime → git diff base_commit
    IR->>H: guess_success(issue, history) (LLM check)
    IR->>IR: append ResolverOutput to output_dir/output.jsonl
    CI->>SP: --issue-number --pr-type draft|ready|branch
    SP->>SP: initialize_repo, apply_patch, make_commit
    SP->>H: push branch, create_pull_request / update_existing_pull_request, comment
```

# Key arguments (`resolve_issue.py`)

`--selected-repo` (owner/repo), `--token`, `--username`, `--issue-number`, `--issue-type` (`issue` or `pr`), `--comment-id` (address one comment), `--max-iterations`, `--runtime`, `--base-container-image`, `--runtime-container-image`, `--llm-model`, `--llm-api-key`, `--llm-base-url`, `--prompt-file`, `--repo-instruction-file`, `--output-dir`, `--base-domain` (self-hosted Git), `--is-experimental`.

# Issue vs. PR handling

| Context | Input | Prompt | Success check |
|---|---|---|---|
| `ServiceContextIssue` | Issue title, body, comments, referenced issues | `prompts/resolve/basic*.jinja` | `issue-success-check.jinja` |
| `ServiceContextPR` | PR review comments, review threads, thread comments, linked issues | `basic-followup*.jinja` | `pr-feedback-check.jinja`, `pr-review-check.jinja`, `pr-thread-check.jinja` |

Repository-specific instructions come from `--repo-instruction-file`, `.openhands_instructions` in the repository, or `prompts/repo_instructions/`.

# Output and PR creation

`ResolverOutput` contains the issue, instruction, base commit, `git_patch`, history, metrics, `success`, `result_explanation`, `comment_success` and any error. `send_pull_request(issue, token, username, platform, patch_dir, pr_type, ...)` supports:

| `pr_type` | Result |
|---|---|
| `branch` | Push a branch only |
| `draft` | Push and open a draft PR |
| `ready` | Push and open a regular PR (optionally requesting a reviewer) |

For PR-feedback runs, `update_existing_pull_request` pushes to the existing branch and replies to the addressed comments. The PR body is optionally summarized with `pr-changes-summary.jinja`.
