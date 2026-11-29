15-CLI

# CLI

The `openhands` console script runs OpenHands in the terminal. It is defined in `pyproject.toml` under `[tool.poetry.scripts]` as `openhands = "openhands.cli.entry:main"`. It has two subcommands:

- `openhands cli` (the default): an interactive REPL built with `prompt_toolkit`. It runs an `AgentController` in-process against the user's current directory, using the `cli` runtime by default.
- `openhands serve`: starts the full web GUI in Docker (`openhands/cli/gui_launcher.py`).

The CLI reuses the same building blocks as the headless runner (`openhands/core/setup.py`: `create_agent`, `create_runtime`, `create_controller`, `create_memory`, `generate_sid`) and the agent loop helper `run_agent_until_done` from `openhands/core/loop.py`. See [Entry Points and Running Modes](1.2-Entry-Points-and-Running-Modes.md) and [Core Agent Loop](2.1-Core-Agent-Loop.md).

## Key files

| File | Purpose |
|------|---------|
| `openhands/cli/entry.py` | `main()`: fast help/version path, subcommand dispatch, makes `cli` the default subcommand. |
| `openhands/cli/fast_help.py` | `get_fast_cli_parser`, `handle_fast_commands`: a lightweight argparse copy so `--help` and `--version` do not import heavy modules. |
| `openhands/core/config/arg_utils.py` | `get_cli_parser()`: the real parser used for `cli` and `serve`. |
| `openhands/cli/main.py` | `run_cli_command`, `main_with_loop`, `run_session`, `cleanup_session`, `run_setup_flow`, `run_alias_setup_flow`. |
| `openhands/cli/tui.py` | Terminal UI: event rendering (`display_event`), prompts (`read_prompt_input`, `read_confirmation_input`, `cli_confirm`), the `COMMANDS` table, `CommandCompleter`, pause listener, `UsageMetrics`. |
| `openhands/cli/commands.py` | Slash command dispatch (`handle_commands`) and handlers, folder trust check, MCP server management that edits `config.toml`. |
| `openhands/cli/settings.py` | Interactive settings editors: `modify_llm_settings_basic`, `modify_llm_settings_advanced`, `modify_search_api_settings`, `display_settings`. |
| `openhands/cli/utils.py` | Trusted dirs in `~/.openhands/config.toml`, `update_usage_metrics`, model/provider parsing (`extract_model_and_provider`, `organize_models_and_providers`). |
| `openhands/cli/gui_launcher.py` | `launch_gui_server(mount_cwd, gpu)`: runs the OpenHands app image with Docker. |
| `openhands/cli/vscode_extension.py` | `attempt_vscode_extension_install()`: one-time install of the companion extension in VS Code or Windsurf. |
| `openhands/cli/shell_config.py` | `ShellConfigManager` and helpers that add the `openhands` and `oh` shell aliases. |
| `openhands/cli/pt_style.py` | `get_cli_style()`: the `prompt_toolkit` color theme. |
| `openhands/cli/suppress_warnings.py` | Silences noisy library warnings; imported first. |
| `openhands/core/config/cli_config.py` | `CLIConfig` (`vi_mode: bool = False`), the `[cli]` section of `config.toml`. |

## Command line

`entry.main()`:

1. `handle_fast_commands()` handles a bare `-h/--help` (prints the top-level help and the `cli` subcommand help) or `-v/--version`, then exits.
2. Builds `get_cli_parser()`. If `argv[1]` is missing or is not `cli` or `serve`, it inserts `cli`. This keeps old invocations such as `openhands -t "task"` working.
3. `serve` calls `launch_gui_server(mount_cwd=args.mount_cwd, gpu=args.gpu)`. `cli` calls `run_cli_command(args)`.

| Option (`cli`) | Meaning |
|----------------|---------|
| `--config-file` | Default `config.toml`. If missing, falls back to `~/.openhands/config.toml`. |
| `-t/--task` | Initial task text |
| `-f/--file` | Read a file and wrap it in a "the user has tagged a file" prompt |
| `-n/--name` | Session name, used to generate the session ID |
| `--log-level` | Logger level. Defaults to WARNING unless `LOG_LEVEL` is set. |
| `-l/--llm-config` | Use the `[llm.<name>]` section instead of `[llm]` |
| `--agent-config` | Use the `[agent.<name>]` section |
| `--override-cli-mode` | Keep the configured runtime and security settings instead of the CLI defaults |
| `--conversation` | Resume an existing conversation ID |
| `-v/--version` | Print the version |

| Option (`serve`) | Meaning |
|------------------|---------|
| `--mount-cwd` | Mount the current directory as `/workspace` (`SANDBOX_VOLUMES`, plus `SANDBOX_USER_ID`) |
| `--gpu` | Pass `--gpus all` and `SANDBOX_ENABLE_GPU=true` |

## Startup sequence (`main_with_loop`)

```mermaid
flowchart TD
    A["run_cli_command"] --> B["main_with_loop"]
    B --> C["setup_config_from_args"]
    C --> D["attempt_vscode_extension_install"]
    D --> E["FileSettingsStore.load"]
    E -->|no settings| F["run_setup_flow"]
    E --> G["merge settings into config"]
    F --> G
    G --> H["apply CLI defaults unless --override-cli-mode"]
    H --> I["alias setup (if tty and not declined)"]
    I --> J["check_folder_security_agreement"]
    J --> K["read task (-f / -t / stdin)"]
    K --> L["Runtime.setup"]
    L --> M["run_session (loops while /new)"]
    M --> N["Runtime.teardown"]
```

Details:

- **Settings merge.** Settings come from `FileSettingsStore` (`openhands/storage/settings/file_settings_store.py`, see [Storage](12-Storage.md)). `settings.agent` becomes `config.default_agent`. The LLM model, API key and base URL from settings apply only when no `-l` was given and `config.toml` did not set both a model and an API key. The precedence is: `-l` first, then `config.toml`, then settings. `confirmation_mode` and `search_api_key` are also taken from settings. `enable_default_condenser` selects `LLMSummarizingCondenserConfig` or `NoOpCondenserConfig` for the agent (see [Condensers](7.2-Condensers.md)).
- **CLI defaults.** Unless `--override-cli-mode` is set, the CLI sets `config.runtime = 'cli'` (the `CLIRuntime`, which runs commands directly on the host, see [Runtime Implementations](8.3-Runtime-Implementations.md)). It also sets `workspace_base` to the current directory, `security.confirmation_mode = True`, `security.security_analyzer = 'llm'` and `agent_config.cli_mode = True`, then calls `finalize_config(config)` again (which disables the Jupyter plugin for the CLI runtime). See [Security Analyzers and Confirmation Mode](10-Security-Analyzers-and-Confirmation-Mode.md).
- **Folder trust.** `check_folder_security_agreement` asks "Do you trust the files in this folder?" unless the directory is listed in `sandbox.trusted_dirs`. The list in `~/.openhands/config.toml` (`get_local_config_trusted_dirs`) takes priority over the app config. When the user accepts, `add_local_config_trusted_dir` saves the directory there.
- **First-run setup.** `run_setup_flow` shows the banner, runs `modify_llm_settings_basic`, and optionally `modify_search_api_settings`.

## The interactive session (`run_session`)

`run_session` builds and runs one conversation:

1. `sid = conversation_id or generate_sid(config, session_name)`.
2. `create_registry_and_conversation_stats`, `create_agent`, `create_runtime(..., headless_mode=True, agent=agent)`, then `create_controller`, which returns `(controller, initial_state)`. A non-None `initial_state` means a resumed session. See [Agent Controller](4-Agent-Controller.md).
3. `runtime.subscribe_to_shell_stream(stream_to_console)` sends shell output to `update_streaming_output` in the TUI.
4. Subscribes `on_event` to the event stream as `EventStreamSubscriber.MAIN` (see [Event Stream and Storage](3.3-Event-Stream-and-Storage.md)).
5. `await runtime.connect()`. If `sandbox.selected_repo` is set, `initialize_repository_for_runtime` clones it.
6. `create_memory(...)` loads microagents and the conversation instructions, with `working_dir=os.getcwd()` (see [Microagents](7.3-Microagents.md)).
7. If `agent.config.enable_mcp` is set, adds the default OpenHands MCP stdio server (`OpenHandsMCPConfigImpl.create_default_mcp_server_config`) and calls `add_mcp_tools_to_agent`. Errors go to `mcp_error_collector` and can be viewed with `/mcp`. See [MCP Integration](9-MCP-Integration.md).
8. Shows the banner and welcome message, then either sends the initial `MessageAction` or schedules `prompt_for_next_task('')`. On resume after an error it sends a recovery note, or an LLM authentication hint.
9. `await run_agent_until_done(controller, runtime, memory, [AgentState.STOPPED, AgentState.ERROR])`.
10. `cleanup_session` saves state with `State.save_to_session`, cancels pending tasks, then calls `agent.reset()`, `runtime.close()` and `controller.close()`.

`run_session` returns `new_session_requested`. `main_with_loop` keeps starting new sessions while it is true (after `/new`).

### Event-driven REPL

The REPL is driven by agent state changes, not by a blocking read loop:

```mermaid
sequenceDiagram
    participant U as User
    participant T as tui / commands
    participant ES as EventStream
    participant C as AgentController
    C->>ES: AgentStateChangedObservation(RUNNING)
    ES->>T: on_event_async
    T->>T: start_pause_listener (Ctrl-P/C/D pauses)
    C->>ES: CmdRunAction (needs confirmation)
    C->>ES: AgentStateChangedObservation(AWAITING_USER_CONFIRMATION)
    ES->>T: read_confirmation_input
    U->>T: Yes / No / Auto / Always
    T->>ES: ChangeAgentStateAction(USER_CONFIRMED or USER_REJECTED)
    C->>ES: AgentStateChangedObservation(AWAITING_USER_INPUT)
    ES->>T: prompt_for_next_task
    U->>T: text or /command
    T->>ES: MessageAction (via handle_commands)
```

`on_event_async`:

- Renders every event with `display_event(event, config)` and adds LLM metrics to `UsageMetrics` with `update_usage_metrics`.
- On `AWAITING_USER_INPUT` or `FINISHED`, prompts for the next task (unless the agent is paused). If `/init` just ran, it first reloads workspace microagents (`runtime.get_microagents_from_selected_repo` and `memory.load_user_workspace_microagents`).
- On `AWAITING_USER_CONFIRMATION`, it reads the `security_risk` of `controller._pending_action` and asks with `read_confirmation_input`. HIGH-risk actions get a reduced menu. Choosing "always" sets `always_confirm_mode`, and "auto_highrisk" auto-confirms everything except HIGH risk. The answer is sent as `ChangeAgentStateAction(USER_CONFIRMED)` or `ChangeAgentStateAction(USER_REJECTED)`.
- On `RUNNING`, it starts `process_agent_pause`, which watches raw keys and sends `ChangeAgentStateAction(AgentState.PAUSED)` on Ctrl-P, Ctrl-C or Ctrl-D.
- On `PAUSED`, it prompts again. The user can type `/resume`.

### Rendering (`tui.py`)

`display_event` handles `CmdRunAction` (command box), `MCPAction`, `TaskTrackingAction`, other actions (their `thought`), `MessageAction` (with basic markdown via `_render_basic_markdown`), `CmdOutputObservation`, `FileEditObservation` (colored diff via `CustomDiffLexer`), `FileReadObservation`, `MCPObservation`, `TaskTrackingObservation`, `AgentStateChangedObservation` and `ErrorObservation`. `display_thought_if_new` avoids printing the same thought twice (it keeps the last `MAX_RECENT_THOUGHTS` = 5). `cli_confirm` is a small full-screen `prompt_toolkit` menu with arrow-key selection. `read_confirmation_input` runs it in a worker thread with `asyncio.to_thread`. Input uses `PromptSession(vi_mode=config.cli.vi_mode)`. When `cli_multiline_input` is true, input is multiline and submitted with Ctrl-D.

## Slash commands

`COMMANDS` in `tui.py` lists the commands and `CommandCompleter` autocompletes them. `handle_commands` in `commands.py` returns `(close_repl, reload_microagents, new_session_requested, exit_reason)`. Any input that is not a command is sent as `MessageAction(content=...)` from `EventSource.USER`.

| Command | Handler | Behavior |
|---------|---------|----------|
| `/exit` | `handle_exit_command` | Confirms, sends `ChangeAgentStateAction(STOPPED)` from `EventSource.ENVIRONMENT`, prints the shutdown summary |
| `/help` | `handle_help_command` | `display_help()` |
| `/init` | `handle_init_command` | Only for `local`/`cli` runtimes. Asks the agent to write `.openhands/microagents/repo.md`, then reloads microagents |
| `/status` | `handle_status_command` | Session ID, duration, cost and token usage |
| `/new` | `handle_new_command` | Stops this session and starts a new one |
| `/settings` | `handle_settings_command` | Shows settings, then LLM (Basic), LLM (Advanced) or Search API editors |
| `/resume` | `handle_resume_command` | Only when paused. Sends a `continue` message (workaround noted in a FIXME) |
| `/mcp` | `handle_mcp_command` | List, add (stdio/SSE/SHTTP) or remove MCP servers, or view errors |

The MCP add and remove commands edit the `[mcp]` section of `config.toml` with `tomlkit` (`get_config_file_path`: `./config.toml` if it exists, otherwise `~/.openhands/config.toml`). `prompt_for_restart` / `restart_cli` can then re-exec the CLI so the changes take effect.

## Settings editors (`settings.py`)

- `modify_llm_settings_basic`: fuzzy-completes the provider (verified providers first) and model from `get_supported_llm_models`, and asks for the API key. On save it sets `default_agent = OH_DEFAULT_AGENT` and `enable_default_condenser = True`, and stores a `Settings` object.
- `modify_llm_settings_advanced`: custom model string, base URL, API key, agent (validated against `Agent.list_agents()`), confirmation mode and memory condensation.
- `modify_search_api_settings`: Tavily `search_api_key`.

All three update the live `OpenHandsConfig` and save to `FileSettingsStore` (`settings.json` under the file store, `~/.openhands` by default).

## GUI launcher (`openhands serve`)

`launch_gui_server` checks for Docker and the daemon (`check_docker_requirements`), creates `~/.openhands`, pulls `docker.all-hands.dev/all-hands-ai/runtime:<version>-nikolaik`, and runs:

```
docker run -it --rm --pull=always \
  -e SANDBOX_RUNTIME_CONTAINER_IMAGE=<runtime image> -e LOG_ALL_EVENTS=true \
  -v /var/run/docker.sock:/var/run/docker.sock -v ~/.openhands:/.openhands \
  -p 3000:3000 --add-host host.docker.internal:host-gateway \
  --name openhands-app docker.all-hands.dev/all-hands-ai/openhands:<version>
```

GPU and current-directory mounts are optional. See [Server](11-Server.md) for what runs inside the container.

## Editor and shell integration

- `attempt_vscode_extension_install()` runs at startup when `TERM_PROGRAM=vscode` or Windsurf is detected. It tries a bundled `.vsix`, then the latest GitHub release (`download_latest_vsix_from_github`), to install `openhands.openhands-vscode`. On success it writes a marker file `~/.openhands/.<vscode|windsurf>_extension_installed`, so the attempt happens only once.
- `ShellConfigManager` detects the shell (bash, zsh, fish, PowerShell and others), finds its profile file (`SHELL_CONFIG_PATTERNS`), checks for existing aliases with `ALIAS_PATTERNS`, and appends Jinja `ALIAS_TEMPLATES` for `openhands` and `oh` that point to `uvx --python 3.12 --from openhands-ai openhands`. If the user declines, `~/.openhands/.cli_alias_setup_declined` is created so the prompt does not appear again.

## Configuration knobs

| Key | Where | Effect |
|-----|-------|--------|
| `cli.vi_mode` | `[cli]` (`CLIConfig`) | Vi key bindings in prompts |
| `cli_multiline_input` | `[core]` (`OpenHandsConfig`) | Multiline input submitted with Ctrl-D |
| `sandbox.trusted_dirs` | `[sandbox]` | Pre-trusted workspace directories |
| `runtime`, `security.*` | `[core]`, `[security]` | Only respected with `--override-cli-mode` |
| `mcp.*` | `[mcp]` | MCP servers (also editable with `/mcp`) |

See [Configuration Reference](17.1-Configuration-Reference.md) for all keys.
