17-CLI and Headless Mode

# CLI and Headless Mode

OpenHands can run without the web server, either as an interactive terminal app or as a one-shot headless process.

## Entry point

`pyproject.toml` defines the `openhands` script as `openhands.cli.entry:main`.

```mermaid
flowchart TD
    E[openhands.cli.entry:main] --> FH{fast_help: --help / --version?}
    FH -->|yes| OUT[print and exit]
    FH -->|no| P[get_cli_parser]
    P --> SUB{subcommand}
    SUB -->|serve| GUI[gui_launcher.launch_gui_server<br/>docker run openhands app image]
    SUB -->|cli or none| CLI[cli.main.run_cli_command]
    CLI --> LOOP[main_with_loop -> run_session]
    H[python -m openhands.core.main -t task] --> RC[core.main.run_controller]
```

If the first argument is not `cli` or `serve`, `cli` is inserted, so `openhands` alone starts the interactive CLI.

## Arguments

`openhands/core/config/arg_utils.py` defines shared options: `--config-file`, `-t/--task`, `-f/--file`, `-n/--name`, `--log-level`, `-l/--llm-config`, `--agent-config`, `-v/--version`, `-d/--directory`, `-c/--agent-cls`, `-i/--max-iterations`, `-b/--max-budget-per-task`, `--no-auto-continue`, `--selected-repo`, and evaluation options (`--eval-output-dir`, `--eval-n-limit`, `--eval-num-workers`, `--eval-note`, `--eval-ids`). `serve` adds `--mount-cwd` and `--gpu`; `cli` adds `--override-cli-mode` and `--conversation` (resume). `get_headless_parser()` and `get_evaluation_parser()` build parsers for `core/main.py` and the evaluation harness.

## Interactive CLI

`openhands/cli/`:

| File | Role |
|---|---|
| `main.py` | `run_session`: creates registry, agent, runtime (`CLIRuntime` by default in CLI mode), memory, MCP tools and controller, subscribes a console printer to the event stream, reads prompts and runs until the agent finishes |
| `tui.py` | prompt_toolkit UI: banners, event rendering, streaming shell output, confirmation prompts, command completion |
| `commands.py` | Slash commands `/exit`, `/help`, `/init` (create `.openhands/microagents/repo.md`), `/status`, `/new`, `/settings`, `/resume`, `/mcp` |
| `settings.py` | Interactive LLM and agent settings; saved with `FileSettingsStore` in `~/.openhands` |
| `shell_config.py` | `ShellConfigManager` adds shell aliases for `openhands` |
| `gui_launcher.py` | `openhands serve`: pulls `docker.all-hands.dev/all-hands-ai/runtime:<version>-nikolaik` and `.../openhands:<version>`, then runs the web app container with the Docker socket mounted |
| `fast_help.py` | Help and version output without importing heavy modules |

The first run goes through `run_setup_flow` (model and API key). Unless `--override-cli-mode` is given, the CLI sets `runtime = "cli"`, uses the current directory as `workspace_base`, and turns on `confirmation_mode` with the `llm` security analyzer. The user can answer yes, no or "always proceed".

## Headless mode

`openhands/core/main.py`:

```
python -m openhands.core.main -t "fix the failing test" [-c CodeActAgent] [-i 100] [--config-file config.toml]
```

`run_controller(config, initial_user_action, sid, runtime, exit_on_message, fake_user_response_fn, headless_mode, memory, conversation_instructions)`:

1. `create_registry_and_conversation_stats`, `create_agent`, `create_runtime` (+ `connect`, repository setup), `create_memory`, `add_mcp_tools_to_agent`, `create_controller` (in `core/setup.py`).
2. Optionally replays a trajectory (`sandbox.replay_trajectory_path` / `load_replay_log`).
3. Adds the initial `MessageAction` and waits with `run_agent_until_done` until the state is `FINISHED`, `REJECTED`, `ERROR`, `PAUSED` or `STOPPED`.
4. When the agent asks the user for input, `fake_user_response_fn` (default `auto_continue_response`) answers automatically unless `--no-auto-continue`.
5. Saves the trajectory when `save_trajectory_path` is set and returns the final `State`.

This function is the base of the evaluation harness and the issue resolver.
