13-Interfaces
# Interfaces: GUI, CLI, Headless, Resolver and GitHub Action

All interfaces share the same core (`AgentController`, `EventStream`, `Runtime`, `Memory`); they differ in how config is loaded, which runtime is used, and who answers the agent.

```mermaid
flowchart TB
    GUI["GUI: openhands serve / docker run / make run"] --> SRV["openhands.server.listen:app"]
    CLI["CLI: openhands (openhands/cli/entry.py)"] --> CM["openhands/cli/main.py: run_session"]
    HL["Headless: python -m openhands.core.main"] --> RC["run_controller (openhands/core/main.py)"]
    RES["Resolver / GitHub Action: python -m openhands.resolver.resolve_issue"] --> IR["IssueResolver"]
    EVAL["Evaluation run_infer.py"] --> RC
    SRV --> CORE["AgentSession -> AgentController + Runtime + Memory"]
    CM --> CORE
    RC --> CORE
    IR --> RC
```

## GUI mode (`docs/usage/how-to/gui-mode.mdx`, `key-features.mdx`)

Launched via Docker (`docker run ... docker.all-hands.dev/all-hands-ai/openhands`, mounting `/var/run/docker.sock` and `~/.openhands`), `openhands serve` (`openhands/cli/gui_launcher.py`, which starts that container, optionally `--mount-cwd` and `--gpu`), or `make run` for development. Key features map to runtime services: **Chat panel** (Socket.IO events), **Changes** (`/git/changes`, `/git/diff`), **VS Code** (`VSCodePlugin`, `/vscode-url`), **Terminal** (`CmdOutputObservation` stream), **Jupyter** (`IPythonRunCellObservation`), **App** (`/web-hosts`, `APP_PORT_1/2`), **Browser** (`BrowserOutputObservation` screenshots). Initial settings (LLM provider/model/key, Git tokens, MCP servers, secrets, application options) are stored through `/api/settings` and `/api/secrets`.

## CLI mode (`docs/usage/how-to/cli-mode.mdx`)

`openhands` (console script → `openhands.cli.entry:main`; subcommands `cli` (default) and `serve`; `fast_help.py` avoids heavy imports for `--help`). `openhands/cli/main.py` loads config with `setup_config_from_args`, uses `CLIRuntime` by default, sets `cli_mode`, and drives a prompt-toolkit TUI (`tui.py`). Slash commands (`COMMANDS` in `tui.py`, handled in `commands.py`): `/exit`, `/help`, `/init` (creates a repo microagent), `/status` (usage metrics), `/new`, `/settings` (basic/advanced LLM settings via `settings.py`, persisted to `~/.openhands/settings.json`), `/resume`, `/mcp`. Ctrl-P pauses the agent; confirmation prompts offer yes/no/always (see [6-Security Analyzers and Confirmation Mode]). `vscode_extension.py` installs the OpenHands VS Code extension when run from a VS Code terminal; `shell_config.py` adds shell aliases. Windows without WSL uses `WindowsPowershellSession` (`docs/usage/windows-without-wsl.mdx`, requires .NET SDK).

## Headless mode (`docs/usage/how-to/headless-mode.mdx`)

`python -m openhands.core.main -t "task"` → `main()` → `run_controller(config, initial_user_action, sid, runtime, exit_on_message, fake_user_response_fn, headless_mode=True)`:

1. `create_runtime`, `runtime.connect()`, `initialize_repository_for_runtime` (honours `--selected-repo` / `SANDBOX_SELECTED_REPO` and Git tokens),
2. `create_memory` with microagents, `create_controller`,
3. loop until the agent reaches a terminal state; when the agent waits for input, `auto_continue_response` replies automatically unless `--no-auto-continue`,
4. optionally write `save_trajectory_path`.

CLI flags (`openhands/core/config/arg_utils.py`): `-t/--task`, `-f/--file`, `-d/--directory`, `-c/--agent-cls`, `-l/--llm-config`, `--agent-config`, `-i/--max-iterations`, `-b/--max-budget-per-task`, `-n/--name`, `--config-file`, `--selected-repo`, `--conversation`, `--log-level`, `--no-auto-continue`, `--override-cli-mode`, `--mount-cwd`, `--gpu`, `--version`, and evaluation flags `--eval-output-dir`, `--eval-n-limit`, `--eval-num-workers`, `--eval-note`, `--eval-ids`. `LOG_ALL_EVENTS=true` logs every event.

## Issue resolver and GitHub Action (`docs/usage/how-to/github-action.mdx`)

`openhands/resolver/` solves an issue or PR comment and opens a PR:

| Step | Code |
|---|---|
| Fetch issue/PR, comments, review threads | `IssueHandlerInterface` with `GithubIssueHandler`/`GithubPRHandler`, `GitlabIssueHandler`/`GitlabPRHandler`, `BitbucketIssueHandler`/`BitbucketPRHandler` (`interfaces/`), wrapped by `ServiceContextIssue`/`ServiceContextPR`; created by `IssueHandlerFactory` |
| Run the agent | `IssueResolver` (`issue_resolver.py`) builds an `OpenHandsConfig`, runtime (`--runtime`, `--base-container-image`, `--runtime-container-image`), prompt from `prompts/` or `--prompt-file`, repo instructions from `.openhands_instructions` / `--repo-instruction-file`, then `run_controller` |
| Judge success | LLM-based guess of whether the issue was resolved, saved in `ResolverOutput` (`output/output.jsonl`) |
| Open PR | `send_pull_request.py` (`--pr-type draft|ready|branch`, `--fork-owner`, `--target-branch`, `--reviewer`, `--pr-title`, `--send-on-failure`) applies the patch (`patching/`) and pushes |

Flags of `resolve_issue.py`: `--selected-repo`, `--token`, `--username`, `--base-domain`, `--issue-number`, `--issue-type`, `--comment-id`, `--llm-model`, `--llm-api-key`, `--llm-base-url`, `--max-iterations`, `--output-dir`, `--is-experimental`, plus the runtime/prompt flags above.

The reusable workflow `.github/workflows/openhands-resolver.yml` triggers on label `fix-me` (or `fix-me-experimental`) and on comments/reviews containing the macro (input `macro`, default `@openhands-agent`); it needs `LLM_MODEL`, `LLM_API_KEY`, optional `LLM_BASE_URL`, and `PAT_TOKEN`/`PAT_USERNAME` secrets. Repository customisation uses `.openhands_instructions` and `.openhands/` microagents and setup scripts (see [3.4-Microagents and the .openhands Folder]).
