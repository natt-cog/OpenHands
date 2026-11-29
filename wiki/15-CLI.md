15-CLI
# CLI

`openhands/cli/` provides the `openhands` command (Poetry script `openhands = "openhands.cli.entry:main"`). It has an interactive terminal UI built on **prompt_toolkit** and a launcher for the Docker-based GUI.

## Entry and subcommands

```mermaid
flowchart TD
    E[openhands ...] --> F{fast_help:<br/>--help / --version?}
    F -- yes --> X[print, exit]
    F -- no --> P[get_cli_parser]
    P --> S{subcommand}
    S -- "serve [--mount-cwd] [--gpu]" --> G[gui_launcher.launch_gui_server<br/>docker run openhands app image]
    S -- "cli (default)" --> M[cli.main.run_cli_command]
    M --> L[main_with_loop]
    L --> RS[run_session ...]
```

* `fast_help.py` answers `--help` / `--version` without importing the heavy modules.
* `openhands serve` checks Docker, pulls `docker.all-hands.dev/all-hands-ai/openhands:<version>` and the matching runtime image, and runs the app container with `~/.openhands` mounted, plus the current directory (`--mount-cwd`) and GPUs (`--gpu`) if requested.
* Any other first argument is treated as `cli` (`openhands -t "fix the tests"` works).

## `main_with_loop` setup

1. `setup_config_from_args(args)` loads TOML, environment and CLI flags (`-t` task, `-f` task file, `-n` session name, `-l` LLM config, `-c` agent, `-i` iterations, `-b` budget, `--conversation` to resume, `--config-file`, `--override-cli-mode`).
2. Loads `~/.openhands/settings.json` through `FileSettingsStore`. If there are no settings, runs the **setup flow** (`run_setup_flow` → `settings.py::modify_llm_settings_basic`: choose provider, model and API key).
3. Applies settings (agent, LLM if not overridden by `-l`, confirmation mode, condenser).
4. **CLI defaults** (unless `--override-cli-mode`):
   * `runtime = "cli"` (local `CLIRuntime`, no Docker),
   * `workspace_base = cwd`,
   * `security.confirmation_mode = true`, `security_analyzer = "llm"`,
   * `agent_config.cli_mode = true`.
5. Optionally offers to add shell aliases (`shell_config.py`) and to install the VS Code extension.
6. Checks that the user trusts the current directory (`check_folder_security_agreement`, remembered in `trusted_dirs`).

## `run_session`

```mermaid
sequenceDiagram
    participant U as User (terminal)
    participant TUI as tui.py
    participant RS as run_session
    participant ES as EventStream
    participant AC as Controller

    RS->>RS: create_registry_and_conversation_stats, create_agent, create_runtime(headless)
    RS->>RS: runtime.subscribe_to_shell_stream(update_streaming_output)
    RS->>RS: create_controller, connect runtime, init repo, create_memory, add MCP tools
    RS->>ES: subscribe on_event (CLI handler)
    RS->>ES: initial MessageAction (task or prompt)
    loop events
        ES->>TUI: display_event (commands, output, file edits, messages, thoughts)
        alt AWAITING_USER_INPUT / FINISHED
            TUI->>U: prompt for next message or /command
        else AWAITING_USER_CONFIRMATION
            TUI->>U: Confirm? (yes / no / always / auto_highrisk)
            U->>ES: ChangeAgentStateAction(USER_CONFIRMED | USER_REJECTED)
        end
    end
    U-->>ES: Ctrl-P / Ctrl-C → ChangeAgentStateAction(PAUSED)
    RS->>RS: run_agent_until_done → cleanup_session
```

Confirmation policies:
* **yes / no**: confirm or reject one action.
* **always**: auto-confirm from now on.
* **auto_highrisk**: auto-confirm LOW and MEDIUM risk actions and ask only for HIGH (risk from the LLM analyzer).

## Slash commands (`commands.py`, `tui.py::COMMANDS`)

| Command | Action |
|---------|--------|
| `/help` | Show commands |
| `/exit` | Quit (asks to confirm) |
| `/init` | Explore the repository and create `.openhands/microagents/repo.md` |
| `/status` | Conversation ID and usage metrics (cost, tokens) |
| `/new` | Start a new conversation |
| `/settings` | View or change LLM, agent and search-API settings (basic and advanced flows), saved to `settings.json` |
| `/resume` | Resume a paused agent |
| `/mcp` | List, add (SSE / stdio / SHTTP) or remove MCP servers in `~/.openhands/config.toml`, and view MCP errors |

## TUI rendering (`tui.py`, `pt_style.py`)

* Uses prompt_toolkit frames and styles to show agent messages (with basic Markdown), thoughts, commands, streaming command output, file edits as diffs, errors and MCP errors.
* `UsageMetrics` collects cost and token counts for `/status` and the exit summary.
* A background key listener pauses the agent on Ctrl-P (or Ctrl-C / Ctrl-D).
* Multi-line input is supported (`cli_multiline_input`), and so is vi mode (`[cli] vi_mode`).
