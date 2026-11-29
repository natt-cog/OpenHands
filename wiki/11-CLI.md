11-CLI
# CLI

The `openhands` console script (`pyproject.toml`: `openhands = "openhands.cli.entry:main"`) provides a terminal interface and a launcher for the web GUI. Code lives in `openhands/cli/`.

# Entry and subcommands

```mermaid
flowchart TD
    E["openhands ... (cli/entry.py main)"] --> F{--help / --version?}
    F -- yes --> FH[fast_help.py: answer without heavy imports]
    F -- no --> P[get_cli_parser]
    P --> S{subcommand}
    S -- "serve [--mount-cwd] [--gpu]" --> G[gui_launcher.launch_gui_server: docker run app image on port 3000]
    S -- "cli (default)" --> M[main.run_cli_command -> main_with_loop -> run_session]
```

If no subcommand is given, `cli` is inserted automatically.

# Session flow

`openhands/cli/main.py`:

1. `main_with_loop()` loads config (`setup_config_from_args`), loads/creates CLI settings with `FileSettingsStore` (`run_setup_flow` asks for provider/model/API key on first run), optionally offers shell alias setup (`run_alias_setup_flow`, `shell_config.py`) and VS Code extension installation (`vscode_extension.py`).
2. `check_folder_security_agreement()` asks the user to trust the current directory (remembered in `sandbox.trusted_dirs`).
3. `run_session()` creates the agent, runtime (by default `CLIRuntime`, working in the current directory; Docker can be configured), memory, MCP tools and controller — the same construction as `run_controller()` — and subscribes a CLI event handler.
4. Events are rendered with `prompt_toolkit` in `tui.py` (commands, outputs, file edits, thoughts, MCP results, errors, usage metrics). When the agent awaits input or confirmation, the TUI prompts the user.
5. `cleanup_session()` closes the controller, runtime and stores on exit.

```mermaid
sequenceDiagram
    participant U as User terminal
    participant T as TUI (prompt_toolkit)
    participant ES as EventStream
    participant C as AgentController
    participant R as CLIRuntime

    U->>T: type task
    T->>ES: MessageAction(USER)
    ES->>C: step agent
    C->>ES: CmdRunAction (awaiting confirmation in CLI mode)
    ES->>T: display action, ask confirm
    U->>T: yes / no / always
    T->>ES: ChangeAgentStateAction(USER_CONFIRMED / USER_REJECTED)
    ES->>R: execute in local shell
    R->>ES: CmdOutputObservation
    ES->>T: render output
```

# Slash commands (`commands.py`)

| Command | Action |
|---|---|
| `/exit` | Quit (with confirmation) |
| `/help` | Show help |
| `/init` | Create a repo microagent (`.openhands/microagents/repo.md`) by asking the agent to explore the repo |
| `/status` | Show session id and usage metrics (cost, tokens) |
| `/new` | Start a new conversation |
| `/settings` | Change LLM / agent settings (`cli/settings.py`) |
| `/resume` | Resume a paused agent |
| `/mcp` | List, add (SSE / stdio / SHTTP) or remove MCP servers in `~/.openhands/config.toml`, show MCP errors |

`AgentConfig.cli_mode` is set for CLI sessions, which makes the controller mark every confirmable action as awaiting confirmation so the TUI can apply its own policy.
