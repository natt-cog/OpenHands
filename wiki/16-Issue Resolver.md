16-Issue Resolver
# Issue Resolver

`openhands/resolver/` turns OpenHands into an automated issue fixer for GitHub, GitLab and Bitbucket. It reads an issue or PR, runs a headless agent on the repository, judges success with an LLM and opens a pull request or pushes to an existing one. It is distributed as a reusable GitHub Actions workflow (`.github/workflows/openhands-resolver.yml`, example in `resolver/examples/openhands-resolver.yml`).

## Pipeline

```mermaid
flowchart LR
    T["Trigger: label 'fix-me', @openhands-agent comment, workflow_dispatch"] --> R["python -m openhands.resolver.resolve_issue"]
    R --> IR["IssueResolver.resolve_issue"]
    IR --> E["extract_issue via IssueHandlerFactory"]
    E --> P["process_issue: runtime + run_controller"]
    P --> CR["complete_runtime: git add -A, git diff base commit"]
    CR --> G["issue_handler.guess_success (LLM)"]
    G --> O["output/output.jsonl (ResolverOutput)"]
    O --> S["python -m openhands.resolver.send_pull_request"]
    S --> PR["branch, commit, push, draft PR or comment"]
```

## Components

| Module | Role |
|---|---|
| `resolve_issue.py` | CLI wrapper: parses `--selected-repo`, `--issue-number`, `--issue-type`, `--token`, `--username`, `--llm-model`, `--llm-api-key`, `--llm-base-url`, `--runtime`, `--max-iterations`, `--prompt-file`, `--repo-instruction-file`, `--comment-id`, `--base-domain`, image options and runs `IssueResolver` |
| `issue_resolver.py` | `IssueResolver`: builds `OpenHandsConfig` (`update_openhands_config`, `update_sandbox_config`), clones the repo into the output dir, `initialize_runtime` (git config in `/workspace`), `process_issue`, `complete_runtime` (patch extraction), result writing |
| `issue_handler_factory.py` | Picks `ServiceContextIssue` or `ServiceContextPR` with the provider interface |
| `interfaces/issue.py` | `Issue`, `ReviewThread` models and `IssueHandlerInterface` (download issues, comments, URLs, branches, create PRs, reply to comments, request reviewers) |
| `interfaces/github.py`, `gitlab.py`, `bitbucket.py` | Provider implementations of `IssueHandlerInterface` |
| `interfaces/issue_definitions.py` | `ServiceContextIssue` and `ServiceContextPR`: render instructions, `guess_success` with prompts from `prompts/guess_success/` |
| `prompts/resolve/*.jinja` | Task prompts (`basic.jinja`, `basic-with-tests.jinja`, `basic-followup.jinja`, conversation instructions, PR summary) |
| `prompts/repo_instructions/` | Example repository-specific instructions |
| `resolver_output.py` | `ResolverOutput`: issue, issue type, instruction, base commit, `git_patch`, history, metrics, success, comment success, explanation, error |
| `send_pull_request.py` | Applies the patch (`patching/`), creates the branch and commit, pushes, opens a draft or ready PR (`--pr-type`), or updates an existing PR; supports forks, reviewers and `--send-on-failure` |
| `patching/` | Unified-diff parser and applier (`patch.py`, `apply.py`) |
| `visualize_resolver_output.py` | Pretty-prints a resolver result |

## Issue versus PR mode

- **Issue** (`--issue-type issue`): the instruction includes issue title, body and comments; success means the issue is resolved.
- **PR** (`--issue-type pr`): the instruction contains review comments, review threads and the PR diff context; `guess_success` checks each thread or comment (`pr-thread-check`, `pr-review-check`, `pr-feedback-check`) and fills `comment_success`. `send_pull_request` then pushes to the PR branch and replies to the review comments.

The resolver uses the same building blocks as headless mode: `create_runtime`, `run_controller` with an automatic user response, and `ProviderHandler`-compatible tokens. Git provider templates for comment-triggered resolution in hosted deployments are in `openhands/integrations/templates/resolver/`.
