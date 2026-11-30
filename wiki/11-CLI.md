11-CLI

# CLI

Package: `openhands/cli/`. Entry point: `openhands = "openhands.cli.entry:main"` (`pyproject.toml` `[tool.poetry.scripts]`).

## Commands

`openhands/cli/entry.py` parses `get_cli_parser()` (`openhands/core/config/arg_utils.py`) with subcommands:

| Command | Implementation | Description |
|---------|----------------|-------------|
| `openhands` / `openhands cli` | `run_cli_command` -> `main_with_loop` (`main.py`) | Interactive terminal agent (default when no subcommand is given, `cli` is inserted) |
| `openhands serve [--mount-cwd] [--gpu]` | `launch_gui_server` (`gui_launcher.py`) | Runs the web GUI in Docker: checks Docker (`check_docker_requirements`), pulls `docker.all-hands.dev/all-hands-ai/runtime:<version>-nikolaik` and runs `docker.all-hands.dev/all-hands-ai/openhands:<version>` as container `openhands-app`, mounting `~/.openhands` and optionally the current directory and `--gpus all` |

Options of the CLI mode are listed in [5.1-Configuration Precedence](5.1-Configuration%20Precedence.md) (`--task`, `--file`, `--config-file`, `--llm-config`, `--agent-config`, `--max-iterations`, `--max-budget-per-task`, `--selected-repo`, `--conversation`, `--override-cli-mode`, ...).

## Interactive session

```mermaid
sequenceDiagram
    participant U as Terminal user
    participant M as cli/main.py run_session
    participant C as AgentController
    participant R as Runtime
    U->>M: prompt (prompt_toolkit, tui.py)
    M->>M: slash command? (commands.py)
    M->>C: MessageAction
    C->>R: actions
    R-->>M: observations -> display_event (tui.py)
    C-->>M: AWAITING_USER_CONFIRMATION
    M->>U: read_confirmation_input (yes/no/always/auto_highrisk)
```

- `run_session` creates runtime, agent, memory and controller from `openhands/core/setup.py`, loads `~/.openhands/settings.json` via `FileSettingsStore`, and resumes a conversation when `--conversation` is set.
- First start runs `run_setup_flow` (LLM provider/model/API key), and `run_alias_setup_flow` offers shell aliases `openhands` and `oh` (`shell_config.py`, bash/zsh/fish/PowerShell profiles).
- `tui.py` renders events, a status bar with token usage and cost, and the confirmation prompt; `pt_style.py` defines colors.

## Slash commands

`openhands/cli/commands.py` handles `/exit`, `/help`, `/init` (create `.openhands/microagents/repo.md` with repository instructions), `/status` (usage metrics), `/new`, `/settings` (`modify_llm_settings_basic` / `modify_llm_settings_advanced` in `settings.py`, saved to `settings.json`), `/resume` (resume a paused agent), `/mcp` (`handle_mcp_command`: inspect and manage MCP servers) and `/cancel`.

## Runtime

`main_with_loop` forces `config.runtime = 'cli'` ([4.4-Local and CLI Runtimes](4.4-Local%20and%20CLI%20Runtimes.md)) and defaults `workspace_base` to the current directory and also sets `security.confirmation_mode = True`, `security.security_analyzer = 'llm'` and `AgentConfig.cli_mode = True`, unless `--override-cli-mode` is truthy, in which case the configured values are kept. `vscode_extension.py` attempts to install the OpenHands VS Code extension when run inside VS Code.
