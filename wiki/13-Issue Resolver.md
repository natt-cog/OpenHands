13-Issue Resolver
# Issue Resolver

`openhands/resolver/` automates fixing issues and addressing PR feedback on GitHub, GitLab and Bitbucket. It runs OpenHands headlessly and turns the result into a branch / pull request. A ready-made GitHub Actions workflow is provided (`.github/workflows/openhands-resolver.yml`).

# Pipeline

```mermaid
flowchart LR
    T[Trigger: label fix-me / comment @openhands-agent / review] --> RI[resolve_issue.py]
    RI --> IR[IssueResolver.resolve_issue]
    IR --> HF[IssueHandlerFactory -> ServiceContextIssue / ServiceContextPR]
    HF --> ISS[download issue / PR, comments, review threads]
    IR --> RT[create runtime, initialize_runtime: clone repo, checkout]
    IR --> RC[run_controller with instruction prompt]
    RC --> CR[complete_runtime: git diff -> patch]
    CR --> GS[guess success with LLM prompts]
    GS --> OUT[output.jsonl ResolverOutput]
    OUT --> SP[send_pull_request.py]
    SP --> PR[branch + commit + push + draft/ready PR or comment]
```

# Components

| File | Responsibility |
|---|---|
| `resolve_issue.py` | CLI entry (`main`) parsing arguments (repo, issue number, issue type, token, LLM, max iterations, prompt files, runtime image...) |
| `issue_resolver.py` | `IssueResolver`: builds `OpenHandsConfig` (`update_openhands_config`, `update_sandbox_config`), `initialize_runtime`, `process_issue` (runs `run_controller` with an event callback), `complete_runtime` (collects the git patch), `extract_issue`, `resolve_issue` |
| `issue_handler_factory.py` | Picks `ServiceContextIssue` (issues) or `ServiceContextPR` (PR feedback) and the provider-specific handler |
| `interfaces/issue_definitions.py` | `ServiceContextIssue` and `ServiceContextPR`: build instructions from issues / PR feedback and run the success checks |
| `interfaces/issue.py` | `Issue`, `ReviewThread` models and `IssueHandlerInterface` (download issues, comments, URLs, branch handling, create PR, request reviewers, reply to comments) |
| `interfaces/github.py`, `gitlab.py`, `bitbucket.py` | Provider implementations of `IssueHandlerInterface` |
| `prompts/resolve/*`, `prompts/guess_success/*.jinja` | Task prompts and success-check prompts (`issue-success-check`, `pr-feedback-check`, `pr-review-check`, `pr-thread-check`) |
| `prompts/repo_instructions/` | Per-repository extra instructions |
| `send_pull_request.py` | `apply_patch`, `initialize_repo`, `make_commit`, `send_pull_request` (branch, push, draft/ready PR), `update_existing_pull_request` (push to the PR branch and reply to comments), `process_single_issue`, `main` |
| `patching/` | Patch parsing and application helpers used by `apply_patch` |
| `resolver_output.py` | `ResolverOutput` record (issue, instruction, base commit, git patch, history, metrics, success, explanation, error) |

# Issue vs PR mode

- **Issue mode**: the prompt contains the issue title/body and comments; success is judged against the issue; a new branch `openhands-fix-issue-<n>` (made unique if needed) and PR are created.
- **PR mode**: the prompt contains review comments, review threads and referenced issues; success is judged per thread; changes are pushed to the existing PR branch and replies are posted.

# GitHub workflow

`openhands-resolver.yml` triggers on `issues: labeled`, `pull_request: labeled`, `issue_comment: created`, `pull_request_review_comment: created` and `pull_request_review: submitted` when the label is `fix-me` (or `fix-me-experimental`) or the comment mentions the configured macro (default `@openhands-agent`). Inputs include the target branch, PR type (`draft`/`ready`), LLM settings and a custom sandbox environment.
