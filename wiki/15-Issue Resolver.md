15-Issue Resolver
# Issue Resolver

Package: `openhands/resolver/`

The resolver resolves GitHub, GitLab, or Bitbucket **issues** and addresses **PR review comments** automatically. It runs OpenHands headlessly against a cloned repository, extracts a git patch, judges success with an LLM, and can open a pull request or push a branch. It is typically run from a CI workflow (`resolver/examples/openhands-resolver.yml`), triggered by a `fix-me` label or an `@openhands-agent` mention.

## Pipeline

```mermaid
flowchart TD
    A["resolve_issue.py (CLI args: repo, issue number, type, token, llm)"] --> B["IssueResolver(args)"]
    B --> C["IssueHandlerFactory.create() -> ServiceContextIssue | ServiceContextPR"]
    C --> D["extract_issue(): download issue/PR, comments, review threads"]
    D --> E["clone repo to output_dir/repo, checkout base commit"]
    E --> F["process_issue()"]
    F --> G["create_runtime + connect; initialize_runtime (git config, .openhands_instructions)"]
    G --> H["issue_handler.get_instruction(issue, prompt templates, repo_instruction)"]
    H --> I["run_controller(config, MessageAction(instruction), runtime, fake_user_response_fn=codeact_user_response)"]
    I --> J["complete_runtime(): git add -A, git diff base_commit -> git_patch"]
    J --> K["issue_handler.guess_success(issue, history, git_patch) (LLM)"]
    K --> L["ResolverOutput -> output.jsonl"]
    L --> M["send_pull_request.py: apply patch, commit, push branch, open draft PR or comment"]
```

## Components

| File | Responsibility |
|------|----------------|
| `resolve_issue.py` | CLI entry. Parses arguments and runs `IssueResolver.resolve_issue()` |
| `issue_resolver.py` | `IssueResolver`: builds `OpenHandsConfig` (sandbox image, workspace, LLM), runs the agent, collects output |
| `issue_handler_factory.py` | Picks the provider interface and wraps it in `ServiceContextIssue` or `ServiceContextPR` |
| `interfaces/issue.py` | `Issue`, `ReviewThread` models and the `IssueHandlerInterface` ABC (download issues, comments, branch, URLs, create PR, reply) |
| `interfaces/github.py`, `gitlab.py`, `bitbucket.py` | Provider implementations (REST + GraphQL for GitHub) |
| `interfaces/issue_definitions.py` | `ServiceContext*`: instruction building and `guess_success` logic for issues and PRs |
| `prompts/` | Jinja templates for instructions, conversation instructions, and success guessing |
| `send_pull_request.py` | Apply the patch to a fresh clone, commit, push, and create or update a PR (`--pr-type draft|ready|branch`) |
| `patching/` | Pure-Python unified-diff parser and applier (`patch.py`, `apply.py`) |
| `resolver_output.py` | `ResolverOutput`: issue, instruction, base commit, git patch, history, metrics, success flags, explanation, error |
| `visualize_resolver_output.py` | Pretty-print results |

## Relationship to the core

The resolver uses the **same core path** as headless runs: `core/setup.create_runtime` and `core/main.run_controller`. It passes `conversation_instructions` (for example "you are resolving issue #N, open a PR when done"). These flow into `Memory` and appear in the workspace context of the agent's prompt. `codeact_user_response` auto-replies when the agent asks for input, so the run never blocks.

On the server side, provider services also include `resolver.py` mixins that fetch issue and PR context used by integration triggers (`ConversationTrigger.RESOLVER`).
