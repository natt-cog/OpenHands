11-CLI
# CLI

Package: `openhands/cli/`. Console script: `openhands = "openhands.cli.entry:main"`.

The CLI is a terminal UI built on `prompt_toolkit`. It runs a full agent loop in-process, and it can also launch the Dockerized web GUI.

## Entry and subcommands

```mermaid
flowchart TD
    E["openhands (entry.py:main)"] --> F{"fast_help: --help / --version?"}
    F -- yes --> X["print and exit (no heavy imports)"]
    F -- no --> P["get_cli_parser() (core/config/arg_utils.py)"]
    P --> D{"subcommand"}
    D -- "cli (default)" --> C["cli/main.py: run_cli_command(args)"]
    D -- serve --> G["cli/gui_launcher.py: launch_gui_server(--mount-cwd, --gpu)"]
```

If the first argument is neither `cli` nor `serve`, `cli` is inserted automatically. `fast_help.py` answers help and version requests without importing the heavy dependencies.

`openhands serve` checks that Docker is available, ensures `~/.openhands` exists, pulls `docker.all-hands.dev/all-hands-ai/runtime:<version>-nikolaik` and `.../openhands:<version>`, and runs the app container with the Docker socket and config directory mounted. It optionally mounts the current directory and GPUs.

## Session flow (`cli/main.py`)

```mermaid
sequenceDiagram
    participant U as User
    participant M as main_with_loop
    participant S as run_session
    participant ES as EventStream
    participant AC as AgentController
    participant RT as CLIRuntime
    M->>M: setup_config_from_args (config.toml or ~/.openhands/config.toml)
    M->>M: load ~/.openhands settings (FileSettingsStore), run setup flow if missing
    M->>M: default CLI mode: runtime=cli, workspace=cwd, confirmation_mode=True, security_analyzer=llm, agent cli_mode=True
    M->>M: folder security agreement (trusted_dirs)
    M->>S: run_session(loop, config, settings_store, current_dir, task)
    S->>S: create_registry_and_conversation_stats, create_agent, create_runtime, create_controller
    S->>ES: subscribe(MAIN, on_event)
    S->>RT: connect(), optional initialize_repository_for_runtime
    S->>S: create_memory, add_mcp_tools_to_agent
    U->>S: prompt
    S->>ES: MessageAction(USER)
    ES-->>S: events -> display_event (tui.py)
    ES-->>S: AWAITING_USER_CONFIRMATION -> read_confirmation_input
    S->>ES: ChangeAgentStateAction(USER_CONFIRMED / USER_REJECTED)
    ES-->>S: AWAITING_USER_INPUT / FINISHED -> prompt_for_next_task
```

Notes:
- The CLI controller runs with `headless_mode=True`. `run_agent_until_done(controller, runtime, memory, end_states)` polls until a terminal state is reached.
- `--override-cli-mode` keeps the configured runtime (for example Docker) instead of forcing `CLIRuntime`.
- `CLIRuntime.subscribe_to_shell_stream` streams command output live to the TUI.

## Confirmation in the CLI

Because `agent_config.cli_mode` is true, the controller marks every runnable action `AWAITING_CONFIRMATION`. The CLI then decides:
- In **always** mode (the user chose "always"), every action is auto-confirmed.
- In **auto_highrisk** mode, `LOW`/`MEDIUM` risk actions are auto-confirmed and only `HIGH` risk prompts.
- Otherwise the prompt shows the risk level (red for HIGH) and asks yes / no / always / auto. "No" emits `USER_REJECTED` and asks the user for alternative instructions.

Pressing Ctrl-P, Ctrl-C, or Ctrl-D while the agent is running (`start_pause_listener` → `process_agent_pause`) pauses it.

## Slash commands (`cli/tui.py:COMMANDS`, `cli/commands.py`)

| Command | Action |
|---------|--------|
| `/exit` | Exit the application |
| `/help` | Show available commands |
| `/init` | (local or cli runtime) Ask the agent to explore the repository and write `.openhands/microagents/repo.md` |
| `/status` | Conversation ID, duration, token/cost metrics |
| `/new` | Start a new conversation |
| `/settings` | Show or modify LLM / agent settings (`cli/settings.py`) |
| `/resume` | Resume a paused agent |
| `/mcp` | List, add (SSE / stdio / SHTTP), or remove MCP servers in `~/.openhands/config.toml`, and view MCP errors |

## Useful arguments (`core/config/arg_utils.py`)

`--config-file`, `-t/--task`, `-f/--file`, `-n/--name`, `--conversation` (resume), `-l/--llm-config`, `--agent-config`, `-c/--agent-cls`, `-i/--max-iterations`, `-b/--max-budget-per-task`, `--selected-repo`, `--log-level`, `--override-cli-mode`, `-v/--version`. The headless `python -m openhands.core.main` accepts the same parser plus `--no-auto-continue` and the evaluation flags (`--eval-*`).

## Other modules

| File | Purpose |
|------|---------|
| `tui.py` | Rendering of events (commands, outputs, diffs, MCP, task lists), banners, usage metrics, prompts, key bindings |
| `settings.py` | Interactive LLM and agent settings (basic and advanced), persisted via `FileSettingsStore` |
| `shell_config.py` | Optional shell alias setup (`run_alias_setup_flow`) |
| `vscode_extension.py` | One-time attempt to install the bundled OpenHands VSCode extension (`openhands/integrations/vscode`) |
| `suppress_warnings.py`, `pt_style.py`, `utils.py` | Warning filters, styles, usage metric helpers |
