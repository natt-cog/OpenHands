18-Issue Resolver

# Issue Resolver

`openhands/resolver/` runs OpenHands non-interactively on a GitHub, GitLab or Bitbucket issue or pull request and turns the result into a branch or PR. It is used by the `openhands-resolver.yml` GitHub Actions workflow (`.github/workflows/openhands-resolver.yml`, example in `resolver/examples/`), triggered for example by the `fix-me` label.

## Pipeline

```mermaid
flowchart LR
    A[resolve_issue.py] --> F[IssueHandlerFactory]
    F --> H[ServiceContextIssue / ServiceContextPR<br/>+ GitHub/GitLab/Bitbucket IssueHandler]
    H -->|download issue, comments, review threads| I[Issue]
    A --> R[IssueResolver.process_issue]
    I --> R
    R --> RT[create_runtime + connect]
    R --> RC[run_controller with prompt template]
    RC --> C[complete_runtime: git diff]
    C --> G[guess_success via LLM]
    G --> O[(output_dir/output.jsonl ResolverOutput)]
    O --> S[send_pull_request.py]
    S --> P[apply patch, commit, push<br/>branch / draft / ready PR or PR update]
```

## Components

| File | Role |
|---|---|
| `resolve_issue.py` | CLI: `--selected-repo`, `--token`, `--username`, `--issue-number`, `--issue-type` (`issue` or `pr`), `--comment-id`, `--llm-model`, `--llm-api-key`, `--llm-base-url`, `--runtime`, `--base-container-image`, `--runtime-container-image`, `--max-iterations`, `--prompt-file`, `--repo-instruction-file`, `--output-dir`, `--base-domain`, `--is-experimental` |
| `issue_resolver.py` | `IssueResolver`: builds `OpenHandsConfig` and sandbox config, clones the repo into the output dir, `initialize_runtime` (git setup, `.openhands_instructions`), runs the agent with `run_controller`, `complete_runtime` (collect `git diff` against the base commit), then calls `guess_success` and writes `ResolverOutput` |
| `issue_handler_factory.py` | Selects the platform-specific handler for issues or PRs |
| `interfaces/issue.py` | `Issue`, `ReviewThread`, and `IssueHandlerInterface` (download issues and comments, URLs, branches, PR creation, comments, reviewers) |
| `interfaces/github.py`, `gitlab.py`, `bitbucket.py` | Platform implementations |
| `interfaces/issue_definitions.py` | `ServiceContextIssue` / `ServiceContextPR`: prompt construction and `guess_success` using `prompts/guess_success/*.jinja` |
| `prompts/resolve/` | Task prompts (`basic.jinja`, `basic-with-tests.jinja`, follow-up prompts, PR change summary) |
| `prompts/repo_instructions/` | Per-repository extra instructions |
| `patching/` | Unified-diff parser and applier |
| `send_pull_request.py` | `--pr-type branch|draft|ready`, `--fork-owner`, `--send-on-failure`, `--target-branch`, `--reviewer`, `--pr-title`, git identity; applies the patch, commits, pushes and opens or updates a PR, replying to review comments |
| `resolver_output.py` | `ResolverOutput`: `issue`, `issue_type`, `instruction`, `base_commit`, `git_patch`, `history`, `metrics`, `success`, `comment_success`, `result_explanation`, `error` |
| `visualize_resolver_output.py` | Prints a result for inspection |

For PRs (`issue_type = pr`), the handler collects review comments, review threads and linked issues so the agent can address feedback, and `guess_success` checks each thread separately.
