15-CLI

# CLI

The `openhands` command-line tool runs the agent in a terminal REPL built on `prompt_toolkit`. The same command also has a `serve` subcommand that starts the web GUI in Docker. All code lives in `openhands/cli/`. The entry point is registered in `pyproject.toml`:

```toml
[tool.poetry.scripts]
openhands = "openhands.cli.entry:main"
```

The CLI reuses the core building blocks: config loading, `create_agent`, `create_runtime`, `create_controller`, `create_memory` and `run_agent_until_done`. See [Core Execution Loop](2.1-Core-Execution-Loop.md), [Configuration System](3-Configuration-System.md) and [Agent Controller](4-Agent-Controller.md). By default it uses the host-side `CLIRuntime` ([Runtime Implementations](9.1-Runtime-Implementations.md)), confirmation mode and the LLM risk analyzer ([Security Analyzers](14-Security-Analyzers.md)).

## Module map

```mermaid
flowchart TD
    E["entry.py<br/>main()"] --> FH["fast_help.py<br/>handle_fast_commands()"]
    E -->|"serve"| GL["gui_launcher.py<br/>launch_gui_server()"]
    E -->|"cli (default)"| M["main.py<br/>run_cli_command() / main_with_loop() / run_session()"]
    M --> CMD["commands.py<br/>handle_commands(), /mcp, folder trust"]
    M --> TUI["tui.py<br/>display_*, read_prompt_input, cli_confirm, pause listener"]
    M --> SET["settings.py<br/>modify_llm_settings_basic/advanced, search API"]
    M --> SH["shell_config.py<br/>ShellConfigManager (aliases)"]
    M --> VS["vscode_extension.py<br/>attempt_vscode_extension_install()"]
    CMD --> TUI
    CMD --> SET
    TUI --> PT["pt_style.py<br/>get_cli_style()"]
    M --> U["utils.py<br/>trusted dirs, usage metrics, model/provider helpers"]
    E -.-> SW["suppress_warnings.py"]
    M --> CORE["openhands.core.setup<br/>create_agent / create_runtime / create_controller / create_memory"]
```

| File | Responsibility |
|---|---|
| `entry.py` | `main()`. Handles the fast path, inserts `cli` as the default subcommand, and dispatches to `serve` or `cli` |
| `fast_help.py` | A lightweight copy of the argparse parser so that `openhands --help` and `--version` skip the heavy imports (issue #10698) |
| `main.py` | `run_cli_command`, `main_with_loop`, `run_session`, `run_setup_flow`, `run_alias_setup_flow`, `cleanup_session` |
| `commands.py` | Slash-command dispatch (`handle_commands`), `/init`, `/new`, `/settings`, `/resume`, `/mcp` add/remove/list, `check_folder_security_agreement`, `restart_cli` |
| `tui.py` | Rendering (`display_event` and its helpers), `COMMANDS`, `CommandCompleter`, `read_prompt_input`, `read_confirmation_input`, `cli_confirm`, pause listener, `UsageMetrics` |
| `settings.py` | Interactive LLM, agent and search settings that persist to `FileSettingsStore` |
| `utils.py` | Trusted-dir persistence in `~/.openhands/config.toml`, `update_usage_metrics`, model/provider parsing (`extract_model_and_provider`, `organize_models_and_providers`) |
| `gui_launcher.py` | `launch_gui_server(mount_cwd, gpu)`: checks Docker, pulls images and runs the container |
| `shell_config.py` | `ShellConfigManager`: adds `openhands` and `oh` aliases for bash, zsh, fish and PowerShell |
| `vscode_extension.py` | One-time best-effort install of the `openhands.openhands-vscode` extension |
| `pt_style.py` | `prompt_toolkit` style (`get_cli_style`, colors) |
| `suppress_warnings.py` | Silences pydub, Pydantic serializer and deprecation warnings |

## Command-line interface

`entry.main()` works in three steps:

1. `handle_fast_commands()` answers `openhands --help`/`-h` (top-level help plus `cli` help) and `--version`/`-v` with `openhands.get_version()`, then exits.
2. If `argv` has no subcommand, or the first argument is neither `cli` nor `serve`, it inserts `cli` at `argv[1]`.
3. It parses with `openhands.core.config.get_cli_parser()` (`openhands/core/config/arg_utils.py`).

| Subcommand | Option | Description |
|---|---|---|
| `serve` | `--mount-cwd` | Mount the CWD into the GUI container as `/workspace` |
| `serve` | `--gpu` | Add `--gpus all` and `SANDBOX_ENABLE_GPU=true` |
| `cli` | `--config-file` | Default `config.toml`. If missing, falls back to `~/.openhands/config.toml` |
| `cli` | `-t/--task`, `-f/--file` | Initial task. `-f` wraps the file contents in a "read and understand this file" prompt |
| `cli` | `-n/--name` | Session name used by `generate_sid` |
| `cli` | `--log-level` | Overrides the log level. Without it, and without `LOG_LEVEL`, the level is `WARNING` |
| `cli` | `-l/--llm-config` | Use the `[llm.<name>]` section |
| `cli` | `--agent-config` | Use the `[agent.<name>]` section |
| `cli` | `-v/--version` | Print the version |
| `cli` | `--override-cli-mode` | Skip the CLI-mode defaults described below |
| (top level) | `--conversation` | Conversation ID to resume |

`add_common_arguments` defines more shared flags (the ones the fast-help parser mirrors are listed above). `setup_config_from_args` (`openhands/core/config/utils.py`) applies this precedence: CLI parameters, then `config.toml`, then `~/.openhands/settings.json` and `~/.openhands/config.toml`.

## Startup: `main_with_loop`

```mermaid
flowchart TD
    A["run_cli_command(args)<br/>new event loop"] --> B["main_with_loop()"]
    B --> C["set log level"]
    C --> D["config_file missing? use ~/.openhands/config.toml"]
    D --> E["setup_config_from_args(args)"]
    E --> F["attempt_vscode_extension_install()"]
    F --> G{"FileSettingsStore.load()"}
    G -->|"none"| H["run_setup_flow()<br/>modify_llm_settings_basic + optional search API"]
    G -->|"exists"| I["apply settings: agent, LLM (if not from -l/toml),<br/>confirmation_mode, search_api_key, condenser"]
    H --> I
    I --> J{"--override-cli-mode?"}
    J -->|"no"| K["runtime='cli', workspace_base=cwd,<br/>confirmation_mode=True, security_analyzer='llm',<br/>agent_config.cli_mode=True, finalize_config()"]
    J -->|"yes"| L
    K --> L["alias setup flow (if TTY and not declined)"]
    L --> M{"check_folder_security_agreement()"}
    M -->|"rejected"| X["exit"]
    M -->|"trusted"| N["read task (-f / -t / stdin)"]
    N --> O["get_runtime_cls(runtime).setup(config)"]
    O --> P["run_session() loop while new_session_requested"]
    P --> Q["get_runtime_cls(runtime).teardown(config)"]
```

Notes:

- **Settings precedence.** `settings.json` LLM values are applied only when `-l` was not given, the current LLM config lacks a model or API key, and the settings contain both. `settings.enable_default_condenser` selects `LLMSummarizingCondenserConfig`. Otherwise the condenser is `NoOpCondenserConfig`.
- **CLI-mode defaults.** These run unless `--override-cli-mode` is set. They force `config.runtime = 'cli'`, `confirmation_mode = True`, `security_analyzer = 'llm'` and `AgentConfig.cli_mode = True`, then call `finalize_config` again so the Jupyter plugin is disabled for the CLI runtime.
- **Folder trust.** `check_folder_security_agreement` reads `sandbox.trusted_dirs` from `~/.openhands/config.toml` through `get_local_config_trusted_dirs()`. If that file has none, it falls back to `config.sandbox.trusted_dirs`. An untrusted CWD shows a framed prompt ("Do you trust the files in this folder?"). If the user accepts, `add_local_config_trusted_dir` saves the directory.

## Session loop: `run_session`

`run_session` builds a full agent stack for one conversation:

1. Shows the runtime message and starts `display_initialization_animation` in an executor.
2. Calls `create_registry_and_conversation_stats`, `create_agent`, then `create_runtime(..., headless_mode=True)`. `runtime.subscribe_to_shell_stream(...)` streams command output into the TUI.
3. Calls `create_controller(agent, runtime, config, conversation_stats)`, which may return a restored `initial_state`.
4. Subscribes `on_event` as `EventStreamSubscriber.MAIN`, then calls `await runtime.connect()`. It initializes `sandbox.selected_repo` if set, then calls `create_memory(...)`.
5. **MCP.** If `agent.config.enable_mcp`, it clears and enables `mcp_error_collector` and appends the default stdio servers from `OpenHandsMCPConfigImpl.create_default_mcp_server_config` (for example Tavily). It then calls `add_mcp_tools_to_agent` and disables collection. See [MCP Integration](13-MCP-Integration.md).
6. Displays the banner and a welcome message. The message counts stdio, SSE and SHTTP servers and points to `/mcp → View errors` when errors were collected. A resumed session with `last_error` gets a recovery message; `ERROR_LLM_AUTHENTICATION` gets specific text.
7. Sends the initial task as a `MessageAction` from `EventSource.USER`, or prompts for input.
8. Runs `run_agent_until_done(controller, runtime, memory, [AgentState.STOPPED, AgentState.ERROR])`, then `cleanup_session`. Cleanup saves the state with `State.save_to_session`, cancels pending tasks, and calls `agent.reset()`, `runtime.close()` and `controller.close()`.

`run_session` returns `new_session_requested`. If `/new` set it, `main_with_loop` starts another session.

### Event handling and confirmation

```mermaid
sequenceDiagram
    participant ES as EventStream
    participant H as on_event_async
    participant TUI as tui.py
    participant U as User
    participant C as AgentController

    ES->>H: event
    H->>TUI: display_event(event, config)
    H->>H: update_usage_metrics()
    alt AWAITING_USER_INPUT or FINISHED
        H->>TUI: read_prompt_input()
        U-->>TUI: text or /command
        TUI-->>H: handle_commands(...)
    else AWAITING_USER_CONFIRMATION
        alt always_confirm_mode
            H->>ES: ChangeAgentStateAction(USER_CONFIRMED)
        else auto_highrisk and risk != HIGH
            H->>ES: ChangeAgentStateAction(USER_CONFIRMED)
        else
            H->>C: read controller._pending_action.security_risk
            H->>TUI: read_confirmation_input(security_risk)
            U-->>TUI: yes / no / auto_highrisk / always
            H->>ES: USER_CONFIRMED or USER_REJECTED
        end
    else RUNNING
        H->>TUI: start_pause_listener() (Ctrl-P/C/D)
    else PAUSED
        H->>TUI: read_prompt_input()
    end
```

In CLI mode (`agent.config.cli_mode`), `AgentController` marks every confirmable action as `AWAITING_CONFIRMATION`, and the CLI applies its own risk policy. `read_confirmation_input` shows different choices depending on the risk:

| Risk | Choices → result |
|---|---|
| `HIGH` | "Yes, proceed (HIGH RISK…)" → `yes`; "No (and allow to enter instructions)" → `no`; "Always proceed…" → `always`. The prompt is drawn in a red `HIGH RISK` frame. |
| other | "Yes, proceed" → `yes`; "No…" → `no`; "Auto-confirm action with LOW/MEDIUM risk, ask for HIGH risk" → `auto_highrisk`; "Always proceed" → `always` |

`always` sets `always_confirm_mode`, and `auto_highrisk` sets `auto_highrisk_confirm_mode`. Both flags last for the rest of the session. A rejection emits `USER_REJECTED` and asks the user what to do instead.

While the agent runs, `process_agent_pause` reads raw keys. On `Ctrl-P`, `Ctrl-C` or `Ctrl-D` it emits `ChangeAgentStateAction(AgentState.PAUSED)`.

## Slash commands

The commands are defined in `tui.COMMANDS` and dispatched by `commands.handle_commands`. `CommandCompleter` autocompletes them and hides `/resume` unless the agent is paused. Any input that is not a command is sent to the agent as a `MessageAction`.

| Command | Handler | Behaviour |
|---|---|---|
| `/exit` | `handle_exit_command` | Confirms, shows the shutdown summary and stops |
| `/help` | `handle_help_command` | Lists the commands |
| `/init` | `handle_init_command` | Only for the `local` and `cli` runtimes. Asks the agent to create `.openhands/microagents/repo.md`; microagents are reloaded after the agent finishes |
| `/status` | `handle_status_command` | Shows the session ID and usage (`display_status`, `display_usage_metrics`) |
| `/new` | `handle_new_command` | Confirms, emits `ChangeAgentStateAction(STOPPED)` and requests a new session |
| `/settings` | `handle_settings_command` | Choose: LLM (Basic), LLM (Advanced), Search API (Optional) |
| `/resume` | `handle_resume_command` | Only when `PAUSED`. Sends a `continue` user message (a workaround noted by a FIXME in the code) |
| `/mcp` | `handle_mcp_command` | List servers, add an SSE, stdio or SHTTP server, remove a server, view errors |

### `/mcp` configuration editing

`add_sse_server`, `add_stdio_server` and `add_shttp_server` collect input with `collect_input`, where `/exit`, `/cancel` and `cancel` abort. They validate the input through the `MCP*ServerConfig` models and write it with `_add_server_to_config(server_type, server_config)`. That writes to `config.toml` in the CWD if the file exists, otherwise to `~/.openhands/config.toml`. `save_config_file` (using `tomlkit`) writes the `[mcp]` arrays as inline tables. `remove_mcp_server` removes SSE and SHTTP servers by URL and stdio servers by name. After any change, `prompt_for_restart` asks `y/n`, and `restart_cli()` re-executes the process with `os.execv(sys.executable, [sys.executable] + sys.argv)`.

## Settings

`openhands/cli/settings.py` persists to `FileSettingsStore` (`~/.openhands/settings.json`; see [Storage](11-Storage.md)):

| Function | Saves |
|---|---|
| `modify_llm_settings_basic` | Provider and model are chosen with fuzzy completion over `get_supported_llm_models` (verified providers listed first). Saves the API key, sets `llm_base_url=None`, `agent=OH_DEFAULT_AGENT` and `enable_default_condenser=True`. |
| `modify_llm_settings_advanced` | Six steps: custom model, base URL, API key, agent, confirmation mode and memory condensation. Saves `llm_model`, `llm_api_key`, `llm_base_url`, `agent`, `confirmation_mode` and `enable_default_condenser`. |
| `modify_search_api_settings` | Tavily key, which must start with `tvly-`. Saves `search_api_key`. |

`display_settings(config)` prints the current values.

## TUI rendering

`display_event(event, config)` dispatches on the event type while holding `print_lock`:

- `CmdRunAction`: the thought, then the command (unless already confirmed), then live output in a streaming area (`initialize_streaming_output` / `update_streaming_output`).
- `MCPAction` and `MCPObservation`: `display_mcp_action` and `display_mcp_observation`.
- `TaskTrackingAction` and `TaskTrackingObservation`: task-list rendering.
- `MessageAction` from the agent: Markdown-lite rendering (`_render_basic_markdown`).
- `CmdOutputObservation`, `FileEditObservation` (diff via `CustomDiffLexer`), `FileReadObservation`, `AgentStateChangedObservation` and `ErrorObservation`.

`cli_confirm` builds a small non-full-screen `prompt_toolkit.Application` with arrow-key navigation. It adds `j`/`k` bindings when `config.cli.vi_mode` is true.

## `serve`: GUI launcher

`launch_gui_server(mount_cwd, gpu)`:

1. Runs `check_docker_requirements()` and makes sure `~/.openhands` exists.
2. Pulls `docker.all-hands.dev/all-hands-ai/runtime:{version}-nikolaik`.
3. Runs `docker.all-hands.dev/all-hands-ai/openhands:{version}` with the options in the table below and `--name openhands-app`.

| Docker option | Value |
|---|---|
| Base | `-it --rm --pull=always` |
| Env | `SANDBOX_RUNTIME_CONTAINER_IMAGE=<runtime image>`, `LOG_ALL_EVENTS=true` |
| Volumes | `/var/run/docker.sock:/var/run/docker.sock`, `~/.openhands:/.openhands` |
| Network | `-p 3000:3000`, `--add-host host.docker.internal:host-gateway` |
| `--gpu` | `--gpus all` and `SANDBOX_ENABLE_GPU=true` |
| `--mount-cwd` | `SANDBOX_VOLUMES=<cwd>:/workspace:rw` and, on non-Windows, `SANDBOX_USER_ID=$(id -u)` |

See [Deployment](22-Deployment.md) for other ways to run the server.

## Configuration options used by the CLI

| Key | Source | Effect |
|---|---|---|
| `cli.vi_mode` | `CLIConfig` (`openhands/core/config/cli_config.py`) | Vi key bindings in selectors |
| `cli_multiline_input` | `OpenHandsConfig` | Multiline prompt that is submitted with Ctrl-D (no completer) |
| `sandbox.trusted_dirs` | `SandboxConfig` / `~/.openhands/config.toml` | Folder-trust allow-list |
| `security.confirmation_mode`, `security.security_analyzer` | `SecurityConfig` | Forced to `True` / `'llm'` in CLI mode |
| `agent.cli_mode` | `AgentConfig` | CLI-specific controller confirmation and the risk prompt template |
| `agent.enable_mcp` | `AgentConfig` | Load MCP tools |
| `search_api_key` | `OpenHandsConfig` / settings | Tavily MCP server |
| `LOG_LEVEL` | env | Default log level when `--log-level` is absent |

Files the CLI uses in `~/.openhands/`: `config.toml`, `settings.json`, `.cli_alias_setup_declined`, and `.vscode_extension_installed` or `.windsurf_extension_installed`.

## Shell aliases and editor extension

- **Aliases.** `run_alias_setup_flow` offers aliases for `openhands` and `oh`, both pointing to `uvx --python 3.12 --from openhands-ai openhands`. It is shown only when stdin is a TTY, no aliases exist, and the user has not declined before. `ShellConfigManager` finds the shell's rc file through `SHELL_CONFIG_PATTERNS` and renders shell-specific `ALIAS_TEMPLATES`. Declining creates `~/.openhands/.cli_alias_setup_declined`.
- **VS Code / Windsurf.** `attempt_vscode_extension_install` detects `TERM_PROGRAM=vscode` or Windsurf. It tries the bundled `.vsix` first (`openhands/integrations/vscode/…`), then the latest GitHub release, and writes the flag file on success.

## Extension points

- Add a slash command: add an entry to `COMMANDS` in `tui.py` and a branch in `handle_commands` in `commands.py`.
- Render a new event type: add a branch in `tui.display_event`.
- Change the settings flows in `settings.py`; they persist through the `SettingsStore` abstraction.
- `--override-cli-mode` lets the CLI run with a non-`cli` runtime (for example Docker) and the configured security settings.

## Key source files

| Path | Role |
|---|---|
| `openhands/cli/entry.py` | Console-script entry `main()` |
| `openhands/cli/fast_help.py` | Fast `--help` / `--version` |
| `openhands/cli/main.py` | `run_cli_command`, `main_with_loop`, `run_session` |
| `openhands/cli/commands.py` | Slash commands, MCP config editing, folder trust |
| `openhands/cli/tui.py` | Rendering, prompts, confirmation, pause listener |
| `openhands/cli/settings.py` | Interactive settings |
| `openhands/cli/gui_launcher.py` | `openhands serve` |
| `openhands/cli/shell_config.py` | Alias management |
| `openhands/cli/vscode_extension.py` | Editor extension install |
| `openhands/cli/utils.py` | Trusted dirs, usage metrics, model helpers |
| `openhands/core/config/arg_utils.py` | `get_cli_parser`, `add_common_arguments` |
| `openhands/core/config/cli_config.py` | `CLIConfig` |
| `openhands/runtime/impl/cli/cli_runtime.py` | `CLIRuntime` used by default |
