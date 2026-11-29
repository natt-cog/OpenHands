13-CLI
# CLI

`openhands/cli` is the terminal application. `pyproject.toml` installs it as the `openhands` script (`openhands.cli.entry:main`).

# Entry

```mermaid
flowchart TD
    E[openhands.cli.entry:main] --> FH{--help / --version?}
    FH -- yes --> FAST[fast_help.py: no heavy imports]
    FH -- no --> CMD{subcommand}
    CMD -- serve --> GUI[gui_launcher.launch_gui_server: run the app image with Docker on port 3000]
    CMD -- cli / none --> MAIN[cli.main.run_cli_command]
    MAIN --> SETUP{settings exist?}
    SETUP -- no --> FLOW[run_setup_flow: choose provider, model, API key]
    SETUP -- yes --> LOOP[main_with_loop -> run_session]
```

# `run_session`

`run_session` (`cli/main.py`) uses the same factories as headless mode (see 3): `create_registry_and_conversation_stats`, `create_agent`, `create_runtime`, `create_controller`, `create_memory`, `add_mcp_tools_to_agent`, `run_agent_until_done`. It also:

- subscribes as `EventStreamSubscriber.MAIN` and prints actions and observations with `prompt_toolkit` (`tui.py`),
- streams live shell output (`runtime.subscribe_to_shell_stream`),
- asks for confirmation on each command in CLI mode (`agent.cli_mode`), with "always" options,
- on `AWAITING_USER_INPUT`, reads the next prompt and handles slash commands.

# Slash commands (`cli/commands.py`)

| Command | Action |
|---|---|
| `/exit` | Quit |
| `/help` | Show commands |
| `/init` | Create a `.openhands/microagents/repo.md` for the current repository with the agent's help |
| `/status` | Conversation id and usage metrics |
| `/new` | Start a new conversation |
| `/settings` | Show and change LLM, agent and confirmation settings (`cli/settings.py`) |
| `/resume` | Resume a paused agent |
| `/mcp` | List, add (SSE, stdio, SHTTP) or remove MCP servers in `~/.openhands/config.toml`, and show MCP errors |

Other files: `shell_config.py` (adds a shell alias), `vscode_extension.py` (installs the VS Code extension), `pt_style.py` (colors), `utils.py` (usage metrics and settings helpers).

Settings are saved with `FileSettingsStore` in `~/.openhands`, so the CLI and the local web app share them.
