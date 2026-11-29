17-Issue Resolver

# Issue Resolver

The Issue Resolver (`openhands/resolver/`) is a headless, batch-style front end to OpenHands. It takes one issue or pull request from GitHub, GitLab, or Bitbucket and runs a `CodeActAgent` in a sandbox to resolve it. It then asks an LLM whether the attempt worked and saves the outcome as a git patch in `output/output.jsonl`. A second, separate step (`send_pull_request.py`) turns that patch into a branch, a draft or ready PR, or an update to an existing PR.

The resolver does not use the web server or conversation manager ([Server](10-Server.md)). It calls the same `create_runtime()` / `run_controller()` entry points as the headless CLI in `openhands/core/main.py` (see [Core Execution Loop](2.1-Core-Execution-Loop.md)). The reusable GitHub Actions workflow `.github/workflows/openhands-resolver.yml` packages it so a `fix-me` label or an `@openhands-agent` mention triggers it.

## Architecture overview

```mermaid
flowchart TD
    subgraph Trigger["Trigger"]
        GHA[".github/workflows/openhands-resolver.yml"]
        CLI["python -m openhands.resolver.resolve_issue"]
    end
    GHA --> CLI
    CLI --> IR["IssueResolver (issue_resolver.py)"]
    IR --> TOK["identify_token() (utils.py)"]
    IR --> FAC["IssueHandlerFactory.create()"]
    FAC --> SCI["ServiceContextIssue"]
    FAC --> SCP["ServiceContextPR"]
    SCI --> STRAT["IssueHandlerInterface strategy"]
    SCP --> STRAT
    STRAT --> GH["GithubIssueHandler / GithubPRHandler"]
    STRAT --> GL["GitlabIssueHandler / GitlabPRHandler"]
    STRAT --> BB["BitbucketIssueHandler / BitbucketPRHandler"]
    IR --> RT["create_runtime() + run_controller() (openhands/core/main.py)"]
    RT --> AG["CodeActAgent in sandbox"]
    IR --> OUT[("output/output.jsonl (ResolverOutput)")]
    OUT --> SPR["send_pull_request.py"]
    SPR --> PATCH["patching/ (parse_patch, apply_diff)"]
    SPR --> REMOTE["git push + create_pull_request() / send_comment_msg()"]
```

## Module layout

| Path | Responsibility |
|---|---|
| `openhands/resolver/resolve_issue.py` | CLI entry point: `main()` parses arguments, builds an `IssueResolver`, and runs `asyncio.run(issue_resolver.resolve_issue())`. |
| `openhands/resolver/issue_resolver.py` | `IssueResolver`: config overrides, repo clone, runtime setup and teardown, agent run, patch extraction, success check. `AGENT_CLASS = 'CodeActAgent'` is hard-coded. |
| `openhands/resolver/issue_handler_factory.py` | `IssueHandlerFactory.create()` maps (`issue_type`, `ProviderType`) to a `ServiceContextIssue`/`ServiceContextPR` that wraps the matching provider handler. |
| `openhands/resolver/interfaces/issue.py` | The `Issue` and `ReviewThread` Pydantic models and the abstract `IssueHandlerInterface`. |
| `openhands/resolver/interfaces/issue_definitions.py` | `ServiceContext`, `ServiceContextIssue`, `ServiceContextPR`: prompt rendering (`get_instruction`) and LLM success checks (`guess_success`). |
| `openhands/resolver/interfaces/github.py`, `gitlab.py`, `bitbucket.py` | Provider strategies that call the REST/GraphQL APIs. |
| `openhands/resolver/resolver_output.py` | `ResolverOutput`, the model for one line of `output.jsonl`. |
| `openhands/resolver/io_utils.py` | `load_all_resolver_outputs()`, `load_single_resolver_output()`. |
| `openhands/resolver/send_pull_request.py` | `apply_patch`, `initialize_repo`, `make_commit`, `send_pull_request`, `update_existing_pull_request`, `process_single_issue`, CLI `main()`. |
| `openhands/resolver/patching/` | Vendored diff parser/applier (adapted from *whatthepatch*, MIT): `parse_patch`, `apply_diff`, exceptions. |
| `openhands/resolver/utils.py` | `identify_token`, `codeact_user_response`, `reset_logger_for_multiprocessing`, `extract_image_urls`, `extract_issue_references`, `get_unique_uid`. |
| `openhands/resolver/visualize_resolver_output.py` | Prints one `ResolverOutput` as JSON (`--vis-method json`). |
| `openhands/resolver/prompts/` | Jinja templates for the agent instructions (`resolve/`), the success checks (`guess_success/`), and sample per-repo instructions (`repo_instructions/`). |
| `openhands/resolver/examples/openhands-resolver.yml` | Caller workflow that end users copy into their repository. |

## Data model

```mermaid
classDiagram
    class Issue {
        +str owner
        +str repo
        +int number
        +str title
        +str body
        +list~str~ thread_comments
        +list~str~ closing_issues
        +list~str~ review_comments
        +list~ReviewThread~ review_threads
        +list~str~ thread_ids
        +str head_branch
        +str base_branch
    }
    class ReviewThread {
        +str comment
        +list~str~ files
    }
    class ResolverOutput {
        +Issue issue
        +str issue_type
        +str instruction
        +str base_commit
        +str git_patch
        +list history
        +dict metrics
        +bool success
        +list~bool~ comment_success
        +str result_explanation
        +str error
    }
    Issue "1" o-- "*" ReviewThread
    ResolverOutput --> Issue
```

`Issue` serves both kinds of input. Plain issues fill `title`, `body`, and `thread_comments`. PRs also fill `closing_issues` (bodies of the linked issues), `review_comments`, `review_threads`, `thread_ids` (used to reply to unresolved threads), and `head_branch`. `ResolverOutput` is a `BaseModel` imported from `litellm`. Each run appends one `model_dump_json()` line to `output.jsonl`.

## Provider abstraction (strategy pattern)

`IssueHandlerInterface` (`interfaces/issue.py`) is an ABC. Every provider implements its methods:

| Group | Methods |
|---|---|
| URLs | `get_base_url`, `get_branch_url`, `get_download_url`, `get_clone_url`, `get_pull_url`, `get_graphql_url`, `get_compare_url`, `get_authorize_url`, `get_headers` |
| Fetching | `download_issues`, `get_issue_comments`, `get_converted_issues`, `get_context_from_external_issues_references` |
| Branches | `get_branch_name`, `get_default_branch_name`, `branch_exists` |
| Writing | `create_pull_request`, `request_reviewers`, `send_comment_msg`, `reply_to_comment`, `set_owner` |

`ServiceContext` keeps the strategy in `self._strategy` and, if an `LLMConfig` is given, creates `self.llm = LLM(llm_config, service_id='resolver')`. Its two subclasses add the issue- or PR-specific logic:

```mermaid
classDiagram
    class IssueHandlerInterface {
        <<abstract>>
        +get_converted_issues(issue_numbers, comment_id)
        +create_pull_request(data)
        +send_comment_msg(issue_number, msg)
        +reply_to_comment(pr_number, comment_id, reply)
        +get_clone_url()
    }
    class ServiceContext {
        -_strategy: IssueHandlerInterface
        +llm: LLM
        +set_strategy(strategy)
    }
    class ServiceContextIssue {
        +get_instruction(...)
        +guess_success(issue, history, git_patch)
    }
    class ServiceContextPR {
        +get_instruction(...)
        +guess_success(issue, history, git_patch)
        -_check_review_thread()
        -_check_thread_comments()
        -_check_review_comments()
    }
    ServiceContext <|-- ServiceContextIssue
    ServiceContext <|-- ServiceContextPR
    ServiceContext o-- IssueHandlerInterface
    IssueHandlerInterface <|.. GithubIssueHandler
    GithubIssueHandler <|-- GithubPRHandler
    IssueHandlerInterface <|.. GitlabIssueHandler
    GitlabIssueHandler <|-- GitlabPRHandler
    IssueHandlerInterface <|.. BitbucketIssueHandler
    BitbucketIssueHandler <|-- BitbucketPRHandler
```

Provider notes taken from the code:

- **GitHub** (`interfaces/github.py`) uses `https://api.github.com/repos/{owner}/{repo}` for `github.com` and `https://{base_domain}/api/graphql` for GitHub Enterprise GraphQL. `GithubPRHandler.download_pr_metadata()` uses GraphQL because, as the code comment says, the REST API does not show resolved status for review comments. `reply_to_comment()` also uses GraphQL so it can reply inside a thread. `GithubIssueHandler.get_converted_issues()` drops results that contain a `pull_request` key, so only real issues remain.
- **GitLab** (`interfaces/gitlab.py`) uses `https://{base_domain}/api/v4/projects/{project_path}` and `https://{base_domain}/api/graphql`.
- **Bitbucket** (`interfaces/bitbucket.py`) has its own helpers (`get_issue_thread_comments`, `get_issue_review_threads`, `get_issue_references`, `create_pr`), and its GraphQL URL is `https://api.{base_domain}/graphql`.
- `get_branch_name(base)` adds `-try2`, `-try3`, … to the name until `branch_exists()` returns false.

Provider detection does not use the resolver's own code. `identify_token()` calls `openhands.integrations.utils.validate_provider_token`, which is shared with the [Git Provider Integrations](12-Git-Provider-Integrations.md).

## Resolve flow

```mermaid
sequenceDiagram
    participant CLI as resolve_issue.main()
    participant IR as IssueResolver
    participant H as ServiceContextIssue/PR
    participant RT as Runtime
    participant C as run_controller()
    participant LLM as LLM (service_id=resolver)
    CLI->>IR: IssueResolver(args)
    IR->>IR: identify_token(), load prompt templates
    IR->>IR: update_openhands_config(load_openhands_config(), ...)
    IR->>H: IssueHandlerFactory(...).create()
    CLI->>IR: resolve_issue()
    IR->>H: get_converted_issues([issue_number], comment_id)
    IR->>IR: git clone into output/repo, record base_commit
    IR->>IR: read .openhands_instructions if no --repo-instruction-file
    alt issue_type == pr
        IR->>IR: git fetch/checkout head_branch, re-read base_commit
    end
    IR->>IR: process_issue(): copy repo to output/workspace/{type}_{n}
    IR->>RT: create_runtime(app_config, LLMRegistry) + connect()
    IR->>RT: initialize_runtime() (cd /workspace, git config, setup.sh, git hooks)
    IR->>H: get_instruction(issue, templates, repo_instruction)
    IR->>C: run_controller(MessageAction, fake_user_response_fn=codeact_user_response)
    C-->>IR: State
    IR->>RT: complete_runtime(): git add -A, git diff --cached base_commit
    IR->>H: guess_success(issue, state.history, git_patch)
    H->>LLM: completion(rendered guess_success prompt)
    LLM-->>H: success / explanation
    IR->>IR: append ResolverOutput to output/output.jsonl
```

Key behaviors:

1. **Construction (`IssueResolver.__init__`).** `--selected-repo` is split into `owner/repo`. The token comes from `--token`, then `GITHUB_TOKEN`, `GITLAB_TOKEN`, or `BITBUCKET_TOKEN`. The username comes from `--username`, then `GIT_USERNAME`. Both are required. If no `--prompt-file` is given, issues use `prompts/resolve/basic-with-tests.jinja` and PRs use `basic-followup.jinja`. The matching `*-conversation-instructions.jinja` file is always loaded next to it. If `base_domain` is not set, it defaults to `github.com`, `gitlab.com`, or `bitbucket.org` based on the detected platform.
2. **Idempotency.** `resolve_issue()` skips the issue if `output.jsonl` already has an entry with the same `issue.number`.
3. **Comment targeting.** If `--comment-id` is set and the handler returns no matching thread, review comment, or review thread, the run raises a `ValueError`.
4. **Runtime setup.** `initialize_runtime()` runs `CmdRunAction`s for `cd /workspace` and `git config --global core.pager ""`, then calls `runtime.maybe_run_setup_script()` (`.openhands/setup.sh`) and `runtime.maybe_setup_git_hooks()` (`.openhands/pre-commit.sh`). See [Runtime](9-Runtime.md).
5. **Unattended agent.** `codeact_user_response()` stands in for the user. It tells the agent to keep working and never ask for human help. Once two or more user messages are in the history, it also tells the agent how to give up (`exit`).
6. **Patch extraction.** `complete_runtime()` runs `git add -A`, using `sudo` under GitLab CI. It then tries `git diff --no-color --cached {base_commit}` up to 5 times, with the hard timeout set to `600 + 100 * n_retries` seconds.
7. **Failure handling.** If `run_controller` raises `ValueError`/`RuntimeError` or returns `None`, the output is still written with `success=False` and `error='Agent failed to run or crashed'`.

### Configuration overrides

`IssueResolver.update_openhands_config()` starts from `load_openhands_config()` (see [Configuration System](3-Configuration-System.md)) and changes the fields below:

| Field | Value |
|---|---|
| `default_agent` | `'CodeActAgent'` |
| `runtime` | `--runtime`, else the existing `config.runtime`, else `'docker'` |
| `max_budget_per_task` | `4` |
| `max_iterations` | `--max-iterations` (default 50) |
| `workspace_base` / `workspace_mount_path` | `output/workspace/{issue_type}_{issue_number}` (absolute) |
| `agents` | `{'CodeActAgent': AgentConfig(disabled_microagents=['github'])}` |
| `sandbox.runtime_container_image` | `ghcr.io/all-hands-ai/runtime:{openhands.__version__}-nikolaik` when neither image flag is set and `--is-experimental` is false |
| `sandbox.base_container_image` | `--base-container-image` (cannot be combined with `--runtime-container-image`) |
| `sandbox.enable_auto_lint` / `use_host_network` / `timeout` | `False` / `False` / `300` |
| `sandbox.local_runtime_url`, `sandbox.user_id` | Set only when `GITLAB_CI == 'true'`: `LOCAL_RUNTIME_URL` (default `http://localhost`). If running as root, `get_unique_uid()` picks a free UID. |

### Prompts

| Template | Used by | Variables |
|---|---|---|
| `prompts/resolve/basic-with-tests.jinja` | `ServiceContextIssue.get_instruction` | `body` (title + body + thread comments) |
| `prompts/resolve/basic-with-tests-conversation-instructions.jinja` | same | `repo_instruction`. Tells the agent to add tests and run them. |
| `prompts/resolve/basic.jinja` / `basic-conversation-instructions.jinja` | Alternate issue prompt via `--prompt-file` | `body`, `repo_instruction` |
| `prompts/resolve/basic-followup.jinja` | `ServiceContextPR.get_instruction` | `review_comments`, `review_threads`, `files`, `thread_context` |
| `prompts/resolve/basic-followup-conversation-instructions.jinja` | same | `issues` (closing issues JSON), `repo_instruction` |
| `prompts/guess_success/issue-success-check.jinja` | `ServiceContextIssue.guess_success` | `issue_context`, `git_patch`, `last_message` |
| `prompts/guess_success/pr-feedback-check.jinja`, `pr-thread-check.jinja`, `pr-review-check.jinja` | `ServiceContextPR._check_*` | feedback text, issues context, last message, git patch |
| `prompts/resolve/pr-changes-summary.jinja` | `update_existing_pull_request` | `comment_message` |

`get_instruction` also collects Markdown image URLs (`extract_image_urls`) from the body and comments. It returns them so they can be attached to the initial `MessageAction` as `image_urls`. `prompts/repo_instructions/*.txt` holds sample per-repository instructions, named `owner___repo.txt`. The resolver code does not load them automatically. Repository instructions come from `--repo-instruction-file`, or else from `.openhands_instructions` in the cloned repo.

### Success estimation (`guess_success`)

- **Issues:** the LLM must answer in the form `--- success\ntrue|false\n--- explanation\n...`. The regex `--- success\n*(true|false)\n*--- explanation*\n(...)` parses the reply. If parsing fails, the result is `success=False`.
- **PRs:** the handler evaluates only one kind of feedback, in this order: `review_threads` (one LLM call per thread), then `thread_comments`, then `review_comments`. It returns `(all(success_list), success_list, json.dumps(explanation_list))`. If there is no feedback, it returns `False, None, 'No feedback was found to process'`. `IssueResolver.process_issue` logs a checklist built from `comment_success`.

## Sending results (`send_pull_request.py`)

```mermaid
flowchart TD
    A["main(): load_single_resolver_output(output.jsonl, n)"] --> B{"success or --send-on-failure?"}
    B -- no --> Z["log and skip"]
    B -- yes --> C["initialize_repo(): copy output/repo to output/patches/{type}_{n}, checkout base_commit or head_branch"]
    C --> D["apply_patch(): parse_patch + apply_diff, handles deletes, renames, CRLF"]
    D --> E["make_commit(): 'Fix {type} #{n}: {title}', raises if nothing changed"]
    E --> F{"issue_type"}
    F -- issue --> G["send_pull_request(): branch openhands-fix-issue-{n}[-tryK], git push"]
    G --> H{"pr_type"}
    H -- branch --> I["return get_compare_url()"]
    H -- "draft / ready" --> J["create_pull_request(data), optional request_reviewers()"]
    F -- pr --> K["update_existing_pull_request(): push to head_branch"]
    K --> L["summarize explanations via LLM (pr-changes-summary.jinja), send_comment_msg()"]
    L --> M["reply_to_comment() for each thread_ids entry"]
```

Details:

- `apply_patch()` applies the patch with the vendored `patching` package, not `git apply`. It removes `a/`/`b/` prefixes, deletes files whose new path is `/dev/null`, moves files when the patch contains `rename from`, and keeps the original line endings (`\r\n` vs `\n`).
- `make_commit()` sets `user.name`/`user.email` only if the repo has none. The defaults come from `--git-user-name openhands` and `--git-user-email openhands@all-hands.dev`.
- In `send_pull_request()`, the PR body starts with `This pull request fixes #{n}.`, adds `additional_message` (the `result_explanation`), and ends with an OpenHands attribution. For GitHub forks (`--fork-owner`), `head` is set to `fork_owner:branch`. GitLab and Bitbucket use the field names `description`/`source_branch`/`target_branch`.
- `update_existing_pull_request()` only handles GitHub and GitLab (the `else` branch assumes GitLab). It pushes with `get_authorize_url()` + `owner/repo.git`.

### `send_pull_request` CLI options

| Flag | Default | Notes |
|---|---|---|
| `--issue-number` | required | Must be numeric. |
| `--output-dir` | `output` | Must exist. |
| `--pr-type` | `draft` | `branch`, `draft`, or `ready`. |
| `--fork-owner`, `--target-branch`, `--reviewer`, `--pr-title`, `--base-domain` | `None` | `--target-branch` is checked with `branch_exists()`. |
| `--send-on-failure` | off | Push even if `success` is false. |
| `--llm-model`, `--llm-api-key`, `--llm-base-url` | env `LLM_MODEL`, `LLM_API_KEY`, `LLM_BASE_URL` | Used for the PR-update summary. |
| `--git-user-name`, `--git-user-email` | `openhands`, `openhands@all-hands.dev` | Commit identity. |
| `--token`, `--username`, `--selected-repo` | env `GITHUB_TOKEN`/`GITLAB_TOKEN`, `GIT_USERNAME` | Username is required. |

### `resolve_issue` CLI options

| Flag | Default | Notes |
|---|---|---|
| `--selected-repo` | required | `owner/repo` |
| `--issue-number` | required | |
| `--issue-type` | `issue` | `issue` or `pr` |
| `--comment-id` | `None` | `int_or_none`. Accepts the literal `None`. |
| `--max-iterations` | `50` | |
| `--output-dir` | `output` | |
| `--runtime` | `None` → `docker` | |
| `--base-container-image` / `--runtime-container-image` | `None` | Mutually exclusive. |
| `--prompt-file`, `--repo-instruction-file` | `None` | |
| `--is-experimental` | — | `'true'` → `True` |
| `--base-domain` | `None` | For GitHub Enterprise or self-hosted GitLab. |
| `--token`, `--username` | env fallback | |
| `--llm-model`, `--llm-api-key`, `--llm-base-url` | `None` | Parsed, but `IssueResolver` reads the LLM settings from `load_openhands_config()` (for example the `LLM_MODEL`/`LLM_API_KEY` env vars). |

## GitHub Actions integration

`.github/workflows/openhands-resolver.yml` ("Auto-Fix Tagged Issue with OpenHands") can be called with `workflow_call`. It also runs on `issues`/`pull_request` `labeled`, `issue_comment`, `pull_request_review_comment`, and `pull_request_review`. The `auto-fix` job runs when one of these holds:

- the label is `fix-me` or `fix-me-experimental`, or
- a comment or review body contains `inputs.macro` (default `@openhands-agent`) and the author is `OWNER`, `COLLABORATOR`, or `MEMBER`.

```mermaid
sequenceDiagram
    participant U as User
    participant GH as GitHub
    participant WF as openhands-resolver.yml
    participant R as resolve_issue
    participant S as send_pull_request
    U->>GH: label fix-me / comment @openhands-agent
    GH->>WF: event
    WF->>WF: set ISSUE_NUMBER, ISSUE_TYPE, COMMENT_ID, MAX_ITERATIONS
    WF->>GH: comment "OpenHands started fixing the issue"
    WF->>WF: pip install openhands-ai (latest PyPI) or git main if experimental
    WF->>R: python -m openhands.resolver.resolve_issue ...
    R-->>WF: /tmp/output/output.jsonl (uploaded as artifact resolver-output)
    alt "success":true in output.jsonl
        WF->>S: --pr-type inputs.pr_type (draft) --reviewer github.actor
    else failure
        WF->>S: --pr-type branch --send-on-failure
    end
    WF->>GH: comment with PR number / branch link / fallback error
```

| Input / secret | Default | Purpose |
|---|---|---|
| `max_iterations` | `50` | Passed as `--max-iterations`. |
| `macro` | `@openhands-agent` | Mention that triggers a run. `@openhands-agent-exp` or the `fix-me-experimental` label installs from git and passes `--is-experimental true`. |
| `target_branch` | `main` | `--target-branch` for the PR. |
| `pr_type` | `draft` | `--pr-type`. |
| `LLM_MODEL` (input or secret) | `anthropic/claude-sonnet-4-20250514` | Exported as `LLM_MODEL`. |
| `LLM_API_VERSION` | `""` | Exported env. |
| `base_container_image` | `""` | Exported as `SANDBOX_BASE_CONTAINER_IMAGE`. |
| `runner` | `ubuntu-latest` | `runs-on`. |
| `LLM_API_KEY` (secret) | required | Checked before the run. |
| `LLM_BASE_URL`, `PAT_TOKEN`, `PAT_USERNAME` (secrets) | optional | `GITHUB_TOKEN`/`SANDBOX_ENV_GITHUB_TOKEN` fall back to `github.token`. `GIT_USERNAME` falls back to `openhands-agent`. |

`openhands/resolver/examples/openhands-resolver.yml` is the thin caller. It calls `All-Hands-AI/OpenHands/.github/workflows/openhands-resolver.yml@main` and maps repository `vars` (`OPENHANDS_MACRO`, `OPENHANDS_MAX_ITER`, `OPENHANDS_BASE_CONTAINER_IMAGE`, `LLM_MODEL`, `TARGET_BRANCH`, `TARGET_RUNNER`) to the inputs above.

## Extension points

- **New git provider:** implement `IssueHandlerInterface` plus a PR subclass, then add a branch to `IssueHandlerFactory.create()` and to `send_pull_request()`. The provider must also be recognized by `validate_provider_token` ([Git Provider Integrations](12-Git-Provider-Integrations.md)).
- **Custom prompts:** pass `--prompt-file my.jinja` and add a sibling `my-conversation-instructions.jinja`. Both are required because the conversation file name is built by replacing `.jinja` with `-conversation-instructions.jinja`.
- **Repo-specific guidance:** add `.openhands_instructions` to the target repo, or pass `--repo-instruction-file`. Also add `.openhands/setup.sh` and `.openhands/pre-commit.sh`, which the runtime runs.
- **Sandbox image:** `--base-container-image` builds a runtime image on top of a custom base ([Runtime Image Builder](9.3-Runtime-Image-Builder.md)).
- **Agent:** fixed to `CodeActAgent` ([CodeAct Agent](6.1-CodeAct-Agent.md)). The code comments that it is intentionally not configurable.

Unit tests are in `tests/unit/resolver/` (`github/`, `gitlab/`, `test_patch_apply.py`, `test_issue_references.py`, `test_resolve_issue.py`, …). See [Testing and CI](21-Testing-and-CI.md).

## Key source files

| File | Key symbols |
|---|---|
| `openhands/resolver/resolve_issue.py` | `main()` |
| `openhands/resolver/issue_resolver.py` | `IssueResolver`, `update_openhands_config`, `update_sandbox_config`, `initialize_runtime`, `complete_runtime`, `process_issue`, `resolve_issue` |
| `openhands/resolver/issue_handler_factory.py` | `IssueHandlerFactory` |
| `openhands/resolver/interfaces/issue.py` | `Issue`, `ReviewThread`, `IssueHandlerInterface` |
| `openhands/resolver/interfaces/issue_definitions.py` | `ServiceContext`, `ServiceContextIssue`, `ServiceContextPR` |
| `openhands/resolver/interfaces/github.py` / `gitlab.py` / `bitbucket.py` | `*IssueHandler`, `*PRHandler` |
| `openhands/resolver/send_pull_request.py` | `apply_patch`, `make_commit`, `send_pull_request`, `update_existing_pull_request`, `process_single_issue` |
| `openhands/resolver/resolver_output.py`, `io_utils.py` | `ResolverOutput`, `load_single_resolver_output` |
| `openhands/resolver/patching/` | `parse_patch`, `apply_diff` |
| `openhands/resolver/utils.py` | `identify_token`, `codeact_user_response`, `extract_image_urls`, `extract_issue_references` |
| `.github/workflows/openhands-resolver.yml` | `auto-fix` job |
