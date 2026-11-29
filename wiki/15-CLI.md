15-CLI
# CLI

`openhands/cli/` is the terminal interface, installed as the `openhands` console script (`pyproject.toml`: `openhands = "openhands.cli.entry:main"`).

# Entry and subcommands

`cli/entry.py:main()` provides subcommands:

| Command | Behaviour |
|---|---|
| `openhands` / `openhands cli` | Interactive terminal agent (`cli/main.py:run_cli_command`) — the default when no subcommand is given |
| `openhands serve [--mount-cwd] [--gpu]` | Launch the web GUI in Docker (`cli/gui_launcher.py:launch_gui_server`), after `check_docker_requirements()` |

`cli/fast_help.py` prints help/version without importing heavy modules, keeping `--help` and `--version` fast.

# Modules

| Module | Purpose |
|---|---|
| `main.py` | `main_with_loop`, `run_session`, setup flows (`run_setup_flow`, `run_alias_setup_flow`), `cleanup_session` |
| `tui.py` | prompt_toolkit-based UI: banners, event display, `COMMANDS`, confirmation prompts, usage metrics |
| `commands.py` | Slash-command handlers, folder trust check, MCP server editing in `~/.openhands/config.toml` |
| `settings.py` | Interactive LLM/agent settings (basic and advanced), saved through `FileSettingsStore` |
| `shell_config.py` | Shell alias installation (`openhands` / `oh`) |
| `vscode_extension.py` | Installs the bundled VS Code extension (`openhands/integrations/vscode`) when run inside VS Code |
| `pt_style.py`, `utils.py`, `suppress_warnings.py` | Styling, usage metrics, warning suppression |

# Session lifecycle

```mermaid
sequenceDiagram
    participant U as User terminal
    participant M as cli/main.py run_session
    participant C as core.setup
    participant RT as Runtime
    participant AC as AgentController
    U->>M: openhands
    M->>M: load config + FileSettingsStore (first run: setup flow)
    M->>M: check_folder_security_agreement(cwd)
    M->>C: create_runtime, create_memory, create_agent, create_controller
    M->>RT: connect(), add_mcp_tools_to_agent
    loop prompt
        U->>M: text or /command
        alt slash command
            M->>M: handle_commands
        else message
            M->>AC: MessageAction (USER)
            AC-->>M: events via EventStream subscriber MAIN
            M-->>U: display_event (commands, edits, thoughts)
            opt AWAITING_USER_CONFIRMATION
                M->>U: read_confirmation_input (yes / no / always / auto LOW-MEDIUM)
                U->>M: choice
                M->>AC: ChangeAgentStateAction(USER_CONFIRMED / USER_REJECTED)
            end
        end
    end
```

- The CLI sets `agent.config.cli_mode`, so the controller marks every risky action for confirmation and the CLI applies the user's confirmation policy (see 12-Security).
- `config.runtime` can be set to `cli` for no sandbox; otherwise the configured runtime (Docker by default) is used.
- Pressing Ctrl-P pauses the agent; `/resume` continues it.

# Slash commands

| Command | Action |
|---|---|
| `/exit` | Exit (with confirmation) |
| `/help` | Show commands |
| `/init` | Create repository instructions (`.openhands/microagents/repo.md`) by asking the agent to explore the repo |
| `/status` | Conversation id and usage metrics |
| `/new` | Start a new conversation |
| `/settings` | View and modify LLM/agent settings |
| `/resume` | Resume a paused agent |
| `/mcp` | List, add (SSE/stdio/SHTTP) or remove MCP servers and view MCP errors |
