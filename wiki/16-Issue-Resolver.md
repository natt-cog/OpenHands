16-Issue Resolver
# Issue Resolver

`openhands/resolver/` runs the agent **headlessly** to fix a GitHub, GitLab or Bitbucket issue, or to address PR review comments, and then opens a pull request or pushes a branch. It powers the `openhands-resolver` GitHub Action (`resolver/examples/openhands-resolver.yml`), which is triggered by a `fix-me` label or an `@openhands-agent` mention.

## Pipeline

```mermaid
flowchart LR
    A[resolve_issue.py<br/>CLI args] --> B[IssueResolver]
    B --> C[IssueHandlerFactory → ServiceContextIssue / ServiceContextPR]
    C --> D[download issue / PR + comments + review threads<br/>GitHub / GitLab / Bitbucket interfaces]
    B --> E[clone repo to output_dir/repo<br/>copy to workspace]
    E --> F[create_runtime + connect<br/>initialize_runtime: git config, setup]
    D --> G[get_instruction: Jinja prompts<br/>+ repo instructions + images]
    G --> H[run_controller<br/>fake_user_response_fn=codeact_user_response]
    H --> I[complete_runtime:<br/>git add -A; git diff --cached base_commit]
    I --> J[guess_success via LLM<br/>prompts/guess_success/*.jinja]
    J --> K[ResolverOutput JSONL<br/>output_dir/output.jsonl]
    K --> L[send_pull_request.py<br/>apply patch, commit, push, open PR / MR]
```

## Components

| File | Responsibility |
|------|----------------|
| `resolve_issue.py` | Argument parsing: `--selected-repo`, `--token`, `--username`, `--issue-number`, `--issue-type` (`issue` / `pr`), `--comment-id`, `--runtime`, `--base-container-image`, `--runtime-container-image`, `--max-iterations`, `--llm-model` / `--llm-api-key` / `--llm-base-url`, `--prompt-file`, `--repo-instruction-file`, `--base-domain`, `--output-dir`, `--is-experimental` |
| `issue_resolver.py::IssueResolver` | Detects the platform (`identify_token`), builds `OpenHandsConfig` (sandbox images, workspace, `max_iterations`), prepares the repo, runs `process_issue`, and writes output |
| `issue_handler_factory.py` | Picks `GithubIssueHandler` / `GithubPRHandler`, `GitlabIssueHandler` / `GitlabPRHandler`, or `BitbucketIssueHandler` / `BitbucketPRHandler`, wrapped in `ServiceContextIssue` / `ServiceContextPR` |
| `interfaces/issue.py` | `Issue` model (owner, repo, number, title, body, thread comments, review comments and threads, closing issues, head branch) and the `IssueHandlerInterface` ABC (download issues and comments, branch and PR URLs, create PR, request reviewers, reply to comments) |
| `interfaces/github.py`, `gitlab.py`, `bitbucket.py` | REST and GraphQL implementations |
| `interfaces/issue_definitions.py` | `ServiceContextIssue` / `ServiceContextPR`: `get_instruction(...)` renders prompts; `guess_success(issue, history, git_patch)` asks an LLM whether the issue was resolved, or which review comments were addressed |
| `prompts/resolve/*.jinja` | Task and conversation-instruction templates for issues and PR follow-ups |
| `prompts/guess_success/*.jinja` | Success-check prompts (issue, PR feedback, review, thread) |
| `prompts/repo_instructions/*.txt` | Built-in per-repository instructions |
| `send_pull_request.py` | Reads `output.jsonl`, applies the patch to a fresh clone (`patching/` handles unified diffs, including binary and rename cases), commits with the configured Git identity, pushes a branch (`openhands-fix-issue-N`, with a `-tryK` suffix if it already exists), and with `--pr-type draft|ready` opens a PR or MR (optionally from a fork with `--fork-owner`, and with `--reviewer`). It comments on the issue with the result. `--send-on-failure` pushes even when unresolved |
| `resolver_output.py` | `ResolverOutput`: issue, type, instruction, base commit, git patch, history, metrics, success, comment success, explanation, error |
| `visualize_resolver_output.py` | Pretty-prints a resolver result |
| `io_utils.py`, `utils.py` | JSONL helpers, platform detection (`identify_token`), image and issue-reference extraction, `codeact_user_response`, logging setup |

## Interaction with the core

The resolver reuses the headless path:
* `create_runtime(config, llm_registry)` → `runtime.connect()`.
* `run_controller(config, initial_user_action=MessageAction(instruction, image_urls), runtime, fake_user_response_fn=codeact_user_response, conversation_instructions=...)`.
* `codeact_user_response` (`resolver/utils.py`, mirroring the version in `evaluation/utils/shared.py`) answers whenever the agent waits for input, telling it to continue and never ask for human help.

## Usage

```bash
python -m openhands.resolver.resolve_issue --selected-repo owner/repo --issue-number 123 --issue-type issue
```

```bash
python -m openhands.resolver.send_pull_request --issue-number 123 --pr-type draft
```

Server-side, `ConversationTrigger.RESOLVER` and the templates in `openhands/integrations/templates/resolver/` support the same workflow when it is driven by webhooks (enterprise GitHub and GitLab integrations).
