14-Issue Resolver

# Issue Resolver

The Issue Resolver (`openhands/resolver/`) is a batch, non-interactive way to run OpenHands against a single GitHub, GitLab or Bitbucket issue, or against review feedback on an existing pull request. It runs the standard headless agent loop (`run_controller` from `openhands/core/main.py`), extracts the resulting `git diff` from the sandbox, asks an LLM whether the issue was resolved, and writes a JSONL record. A second command then applies that patch locally, commits it, pushes a branch and opens (or updates) a pull request.

It is designed to run in CI, mainly through the reusable GitHub Actions workflow `.github/workflows/openhands-resolver.yml` (the example caller is `openhands/resolver/examples/openhands-resolver.yml`), and it also works in GitLab CI.

Related pages: [Entry Points and Running Modes](1.2-Entry-Points-and-Running-Modes.md), [Core Agent Loop](2.1-Core-Agent-Loop.md), [Git Provider Integrations](13-Git-Provider-Integrations.md), [CodeAct Agent](5.1-CodeAct-Agent.md), [Runtime](8-Runtime.md).

## Key files

| File | Purpose |
|------|---------|
| `openhands/resolver/resolve_issue.py` | CLI entry point (`python -m openhands.resolver.resolve_issue`). Parses arguments and calls `IssueResolver.resolve_issue()`. |
| `openhands/resolver/issue_resolver.py` | `IssueResolver`: config setup, repository cloning, runtime setup and teardown, agent run, output writing. |
| `openhands/resolver/issue_handler_factory.py` | `IssueHandlerFactory`: picks the provider handler for `(platform, issue_type)` and wraps it in a service context. |
| `openhands/resolver/interfaces/issue.py` | `Issue` and `ReviewThread` Pydantic models, plus the abstract `IssueHandlerInterface`. |
| `openhands/resolver/interfaces/issue_definitions.py` | `ServiceContext`, `ServiceContextIssue`, `ServiceContextPR`: prompt rendering (`get_instruction`) and LLM-based success checks (`guess_success`). |
| `openhands/resolver/interfaces/github.py` | `GithubIssueHandler`, `GithubPRHandler` (REST plus GraphQL). |
| `openhands/resolver/interfaces/gitlab.py` | `GitlabIssueHandler`, `GitlabPRHandler`. |
| `openhands/resolver/interfaces/bitbucket.py` | `BitbucketIssueHandler`, `BitbucketPRHandler`. |
| `openhands/resolver/resolver_output.py` | `ResolverOutput` model, one line of `output.jsonl`. |
| `openhands/resolver/io_utils.py` | `load_all_resolver_outputs`, `load_single_resolver_output`. |
| `openhands/resolver/send_pull_request.py` | Second-stage CLI: `apply_patch`, `initialize_repo`, `make_commit`, `send_pull_request`, `update_existing_pull_request`, `process_single_issue`. |
| `openhands/resolver/patching/` | Vendored pure-Python diff parser and applier (`parse_patch`, `apply_diff`). |
| `openhands/resolver/utils.py` | `identify_token`, `codeact_user_response`, `reset_logger_for_multiprocessing`, `extract_image_urls`, `extract_issue_references`, `get_unique_uid`. |
| `openhands/resolver/visualize_resolver_output.py` | Small helper that prints one output record for debugging. |
| `openhands/resolver/prompts/` | Jinja templates for the agent instruction, success checks and PR summary, plus per-repository instruction files. |
| `openhands/resolver/examples/openhands-resolver.yml` | Example workflow that calls the reusable workflow. |

## Two-stage pipeline

```mermaid
flowchart LR
    A["resolve_issue.py"] --> B["IssueResolver"]
    B --> C["IssueHandlerFactory"]
    C --> D["ServiceContextIssue / ServiceContextPR"]
    B --> E["git clone to output/repo"]
    B --> F["create_runtime + run_controller"]
    F --> G["complete_runtime: git diff"]
    G --> H["guess_success (LLM)"]
    H --> I["output/output.jsonl"]
    I --> J["send_pull_request.py"]
    J --> K["apply_patch + make_commit"]
    K --> L["push branch"]
    L --> M["create PR / update PR / comment"]
```

Stage 1 (`resolve_issue`) needs a container runtime (Docker by default) and an LLM. Stage 2 (`send_pull_request`) needs only git, the provider token and an LLM (to summarize changes when updating a PR).

## Stage 1: resolving an issue

### Command-line arguments (`resolve_issue.py`)

| Argument | Default | Meaning |
|----------|---------|---------|
| `--selected-repo` | required | `owner/repo` |
| `--issue-number` | required | Issue or PR number |
| `--issue-type` | `issue` | `issue` or `pr` |
| `--comment-id` | `None` | Restrict to one comment |
| `--token` / `--username` | env | Fall back to `GITHUB_TOKEN`, `GITLAB_TOKEN`, `BITBUCKET_TOKEN` and `GIT_USERNAME` |
| `--base-container-image` / `--runtime-container-image` | `None` | Mutually exclusive sandbox image options |
| `--runtime` | config or `docker` | Runtime implementation name |
| `--max-iterations` | `50` | Agent iteration limit |
| `--output-dir` | `output` | Working and output directory |
| `--llm-model`, `--llm-api-key`, `--llm-base-url` | `None` | LLM overrides |
| `--prompt-file` | built-in | Jinja template for the user instruction |
| `--repo-instruction-file` | `None` | Extra repository instructions |
| `--is-experimental` | false | Skip pinning the runtime image |
| `--base-domain` | per platform | For GitHub Enterprise or self-hosted GitLab/Bitbucket |

### `IssueResolver.__init__`

1. Splits `selected_repo` into owner and repo, and resolves the token and username (both required).
2. Detects the platform with `identify_token()`, which calls `validate_provider_token` from `openhands/integrations/utils.py` (see [Git Provider Integrations](13-Git-Provider-Integrations.md)) and returns a `ProviderType`.
3. Loads the prompt template. If none is given it uses `prompts/resolve/basic-with-tests.jinja` for issues and `prompts/resolve/basic-followup.jinja` for PRs. It also loads the paired `*-conversation-instructions.jinja` file, found by replacing `.jinja` with `-conversation-instructions.jinja`.
4. Builds the workspace path `<output_dir>/workspace/<issue_type>_<number>` with `build_workspace_base`.
5. Loads `OpenHandsConfig` via `load_openhands_config()` and changes it in `update_openhands_config()`:
   - `default_agent = 'CodeActAgent'` (the module constant `AGENT_CLASS`; the agent cannot be changed)
   - `runtime = runtime or config.runtime or 'docker'`
   - `max_budget_per_task = 4`, `max_iterations = <arg>`
   - `workspace_base` and `workspace_mount_path` set to the workspace directory
   - `agents = {'CodeActAgent': AgentConfig(disabled_microagents=['github'])}`
6. `update_sandbox_config()` sets `enable_auto_lint=False`, `use_host_network=False` and `timeout=300`. When neither image is given and not experimental, it defaults `runtime_container_image` to `ghcr.io/all-hands-ai/runtime:<version>-nikolaik`. If `GITLAB_CI=true`, it also sets `local_runtime_url` from `LOCAL_RUNTIME_URL` and, when running as root, chooses a free UID with `get_unique_uid()`.
7. Creates the handler with `IssueHandlerFactory(...).create()`.

### `resolve_issue()` flow

```mermaid
sequenceDiagram
    participant R as IssueResolver
    participant H as ServiceContext
    participant G as git (host)
    participant RT as Runtime
    participant C as run_controller
    R->>H: get_converted_issues([n], comment_id)
    H-->>R: Issue
    R->>G: git clone (get_clone_url) to output/repo
    R->>G: git rev-parse HEAD (base_commit)
    Note over R: for PRs: fetch and checkout head_branch
    R->>R: process_issue()
    R->>RT: create_runtime + connect
    R->>RT: initialize_runtime (cd /workspace, git config, setup.sh, git hooks)
    R->>H: get_instruction(issue, templates, repo_instruction)
    R->>C: run_controller(MessageAction, fake_user_response_fn=codeact_user_response)
    C-->>R: State
    R->>RT: complete_runtime: git add -A, git diff --cached base_commit
    R->>H: guess_success(issue, history, git_patch)
    R->>R: append ResolverOutput to output.jsonl
```

Details:

- If `--comment-id` is given and the fetched issue has no matching comments, it raises `ValueError`.
- If no repository instruction file was given, `<repo>/.openhands_instructions` is read when present.
- An issue that already appears in `output.jsonl` is skipped, so reruns resume where they stopped.
- `process_issue()` copies `output/repo` into the workspace directory (which is then mounted into the sandbox), creates an `LLMRegistry` and a runtime with `create_runtime`, and subscribes a logging callback to the runtime's event stream as `EventStreamSubscriber.MAIN`.
- `initialize_runtime()` calls `runtime.maybe_run_setup_script()` (`.openhands/setup.sh`) and `runtime.maybe_setup_git_hooks()` (`.openhands/pre-commit.sh`).
- The agent runs with `fake_user_response_fn=codeact_user_response`. When the agent asks the user something, this function answers "continue working... never ask for human help". After two user messages it also tells the agent how to give up.
- `complete_runtime()` runs `git diff --no-color --cached <base_commit>` up to 5 times with growing hard timeouts (600 s plus 100 s per retry).
- History is saved as `dataclasses.asdict(event)` for each event in `state.history`. Metrics come from `state.metrics.get()`.

### `ResolverOutput`

Defined in `openhands/resolver/resolver_output.py`:

| Field | Description |
|-------|-------------|
| `issue` | The `Issue` model |
| `issue_type` | `issue` or `pr` |
| `instruction` | Rendered user instruction |
| `base_commit` | Commit the diff is relative to |
| `git_patch` | The diff produced by the agent |
| `history` | Serialized events |
| `metrics` | LLM cost and token metrics |
| `success` | Overall success guess |
| `comment_success` | Success per review item (PRs) |
| `result_explanation` | LLM explanation (a JSON list for PRs) |
| `error` | `state.last_error` or a failure message |

## Provider abstraction

The resolver uses a strategy pattern. `IssueHandlerInterface` (in `interfaces/issue.py`) declares provider-specific operations: URL builders (`get_base_url`, `get_clone_url`, `get_graphql_url`, `get_compare_url`, `get_pull_url`, `get_authorize_url`), data fetchers (`download_issues`, `get_issue_comments`, `get_converted_issues`, `get_context_from_external_issues_references`) and write operations (`create_pull_request`, `request_reviewers`, `reply_to_comment`, `send_comment_msg`, `branch_exists`, `get_branch_name`, `get_default_branch_name`).

`ServiceContext` holds one strategy (`_strategy`) and an `LLM` built from `LLMConfig`. Most calls are passed through to the strategy. The context classes add prompt rendering and success checking, which do not depend on the provider.

```mermaid
classDiagram
    class IssueHandlerInterface {
        <<abstract>>
        +get_converted_issues()
        +create_pull_request()
        +send_comment_msg()
        +reply_to_comment()
        +get_clone_url()
    }
    class GithubIssueHandler
    class GithubPRHandler
    class GitlabIssueHandler
    class GitlabPRHandler
    class BitbucketIssueHandler
    class BitbucketPRHandler
    IssueHandlerInterface <|-- GithubIssueHandler
    GithubIssueHandler <|-- GithubPRHandler
    IssueHandlerInterface <|-- GitlabIssueHandler
    GitlabIssueHandler <|-- GitlabPRHandler
    IssueHandlerInterface <|-- BitbucketIssueHandler
    BitbucketIssueHandler <|-- BitbucketPRHandler
    class ServiceContext {
        _strategy
        llm
        +set_strategy()
    }
    class ServiceContextIssue {
        +get_instruction()
        +guess_success()
    }
    class ServiceContextPR {
        +get_instruction()
        +guess_success()
    }
    ServiceContext <|-- ServiceContextIssue
    ServiceContext <|-- ServiceContextPR
    ServiceContext o-- IssueHandlerInterface
```

`IssueHandlerFactory.create()` maps `issue_type` (`issue` or `pr`) and `platform` (`ProviderType.GITHUB`, `GITLAB` or `BITBUCKET`) to the right pair. Any other value raises `ValueError`.

### The `Issue` model

`Issue` holds `owner`, `repo`, `number`, `title` and `body`, plus optional PR context: `thread_comments`, `closing_issues` (bodies of issues the PR closes), `review_comments`, `review_threads` (a list of `ReviewThread(comment, files)`), `thread_ids`, `head_branch` and `base_branch`.

`GithubPRHandler.download_pr_metadata` uses the GitHub GraphQL API to find unresolved review threads, because the REST API does not show whether a thread is resolved. `GithubIssueHandler.reply_to_comment` also uses GraphQL, so it can reply inside threads. Both PR handlers implement `get_context_from_external_issues_references` to pull in the bodies of issues referenced in the PR (found with `extract_issue_references`).

## Prompts

| Template | Used by |
|----------|---------|
| `prompts/resolve/basic.jinja`, `basic-with-tests.jinja` (+ `-conversation-instructions`) | Issue instruction (`body` variable; the conversation instructions get `repo_instruction`) |
| `prompts/resolve/basic-followup.jinja` (+ `-conversation-instructions`) | PR feedback instruction (`review_comments`, `review_threads`, `files`, `thread_context`; conversation instructions get `issues` and `repo_instruction`) |
| `prompts/resolve/pr-changes-summary.jinja` | Summary comment posted by `update_existing_pull_request` |
| `prompts/guess_success/issue-success-check.jinja` | `ServiceContextIssue.guess_success` |
| `prompts/guess_success/pr-review-check.jinja`, `pr-thread-check.jinja`, `pr-feedback-check.jinja` | `ServiceContextPR._check_review_thread`, `_check_thread_comments`, `_check_review_comments` |
| `prompts/repo_instructions/*.txt` | Example per-repository instruction files, named `owner___repo.txt` |

The user instruction is sent as the first `MessageAction`. The conversation instructions are passed to `run_controller(conversation_instructions=...)`, which adds them to the agent's system context (see [Microagents](7.3-Microagents.md)). Image URLs found in issue bodies and comments by `extract_image_urls` are attached as `image_urls`.

### Success guessing

`guess_success` sends a one-off `LLM.completion` with the rendered check template. The response must match the regex `--- success\n*(true|false)\n*--- explanation*\n(...)`. For PRs, each review thread is checked separately. Overall success is `all(success_list)`, and the explanations are returned as a JSON list. `IssueResolver.process_issue` then logs a checklist with one entry per revision request.

## Stage 2: sending the pull request

`python -m openhands.resolver.send_pull_request` loads the record with `load_single_resolver_output(output_dir/output.jsonl, issue_number)`, then runs `process_single_issue`:

1. Unless `--send-on-failure` is set, records with `success == False` are skipped.
2. `initialize_repo()` copies `output/repo` to `output/patches/<type>_<number>` and checks out `base_commit` (for issues) or `head_branch` (for PRs).
3. `apply_patch()` parses the diff with `openhands.resolver.patching.parse_patch` and applies each file diff with `apply_diff`. It handles deletions (`/dev/null`), renames, new files, and CRLF/LF line endings. This avoids depending on `git apply`.
4. `make_commit()` sets the git user if needed (default `openhands` / `openhands@all-hands.dev`), runs `git add .`, and fails with "Openhands failed to make code changes" if nothing changed. It commits with the message `Fix <type> #<n>: <title>`.
5. For issues, `send_pull_request()`:
   - Creates the branch `openhands-fix-issue-<n>`, made unique by `handler.get_branch_name`.
   - Uses `--target-branch` if it exists, otherwise the default branch.
   - Pushes to `fork_owner` when given (the owner is changed with `handler._strategy.set_owner`).
   - Depending on `--pr-type`: `branch` only returns a compare URL; `draft` and `ready` call `create_pull_request` with platform-specific keys (`head`/`base` on GitHub, `source_branch`/`target_branch` on GitLab).
   - Optionally calls `request_reviewers`, and posts `additional_message` as a comment.
6. For PRs, `update_existing_pull_request()` pushes to `issue.head_branch`, asks the LLM for a summary with `pr-changes-summary.jinja`, posts it with `send_comment_msg`, and replies to each review thread with `reply_to_comment` using the IDs in `issue.thread_ids`.

Main options: `--pr-type {branch,draft,ready}` (default `draft`), `--fork-owner`, `--send-on-failure`, `--target-branch`, `--reviewer`, `--pr-title`, `--base-domain`, `--git-user-name`, `--git-user-email`, and the LLM options (falling back to the `LLM_MODEL`, `LLM_API_KEY` and `LLM_BASE_URL` environment variables).

## The `patching` package

`openhands/resolver/patching/` is a vendored copy of the `whatthepatch` diff library (see `patching/README.md`).

- `patch.py`: `parse_patch()` yields `diffobj(header, changes, text)`. It understands unified, context, ed and RCS diffs, git/SVN/CVS headers, and git binary diffs.
- `apply.py`: `apply_diff(diff, text, reverse=False, use_patch=False)` applies hunks in memory and raises `HunkApplyException` on mismatches. It can optionally shell out to `patch`.
- `exceptions.py`: `PatchingException`, `HunkException`, `ApplyException`, `SubprocessException`, `HunkApplyException`, `ParseException`.

## GitHub Action integration

The example workflow `openhands/resolver/examples/openhands-resolver.yml` triggers on `issues`/`pull_request` `labeled`, `issue_comment` and `pull_request_review_comment` created, and `pull_request_review` submitted. It calls `All-Hands-AI/OpenHands/.github/workflows/openhands-resolver.yml@main` with:

| Input / secret | Default |
|----------------|---------|
| `macro` | `vars.OPENHANDS_MACRO` or `@openhands-agent` |
| `max_iterations` | `vars.OPENHANDS_MAX_ITER` or 50 |
| `base_container_image` | `vars.OPENHANDS_BASE_CONTAINER_IMAGE` |
| `LLM_MODEL` | `vars.LLM_MODEL` or `anthropic/claude-sonnet-4-20250514` |
| `target_branch` | `vars.TARGET_BRANCH` or `main` |
| `runner` | `vars.TARGET_RUNNER` |
| secrets | `PAT_TOKEN`, `PAT_USERNAME`, `LLM_API_KEY`, `LLM_BASE_URL` |

The reusable workflow starts on the `fix-me` label (or `fix-me-experimental`, which installs OpenHands from the repository instead of PyPI) or on a comment containing the macro. It runs `python -m openhands.resolver.resolve_issue`, then `python -m openhands.resolver.send_pull_request` (draft PR on success, branch push on failure), and comments the result back on the issue.

## Extension points

- New git provider: implement `IssueHandlerInterface` (an issue handler and a PR handler), add the provider to `ProviderType`, and add branches to `IssueHandlerFactory.create`.
- Custom prompts: `--prompt-file` (a matching `-conversation-instructions.jinja` must exist next to it), `--repo-instruction-file`, or a `.openhands_instructions` file in the target repository.
- Repository setup: `.openhands/setup.sh` and `.openhands/pre-commit.sh` in the target repository run before the agent starts.
- Runtime: `--runtime` and the container image options choose any runtime from [Runtime Implementations](8.3-Runtime-Implementations.md).
