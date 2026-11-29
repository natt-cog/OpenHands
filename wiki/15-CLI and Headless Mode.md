15-CLI and Headless Mode
# CLI and Headless Mode

Besides the web app, OpenHands runs from a terminal in two ways: the interactive **CLI** (`openhands` command, `openhands/cli/`) and **headless mode** (`python -m openhands.core.main`, `openhands/core/`), which is also the basis of evaluation and the issue resolver.

## Entry point

`pyproject.toml` declares `openhands = "openhands.cli.entry:main"`. `entry.main()`:

1. answers `--help` and `--version` quickly without heavy imports (`cli/fast_help.py`);
2. treats a missing subcommand as `cli`;
3. `openhands serve [--mount-cwd] [--gpu]` calls `gui_launcher.launch_gui_server`, which pulls `docker.all-hands.dev/all-hands-ai/runtime:<version>-nikolaik` and runs the `docker.all-hands.dev/all-hands-ai/openhands:<version>` app container on port 3000 with the Docker socket mounted;
4. `openhands [cli] ...` calls `cli/main.py:run_cli_command`.

Common arguments (`core/config/arg_utils.py`): `-t/--task`, `-f/--file`, `-n/--name`, `-c/--agent-cls`, `-i/--max-iterations`, `-b/--max-budget-per-task`, `-l/--llm-config`, `--agent-config`, `--config-file`, `--selected-repo`, `--no-auto-continue`, `--override-cli-mode`, `--conversation`, `--log-level`, plus `--eval-*` options for benchmarks.

## Interactive CLI

```mermaid
sequenceDiagram
    participant U as User terminal
    participant M as cli/main.py
    participant S as FileSettingsStore (~/.openhands)
    participant C as core.setup
    participant RT as CLIRuntime
    participant CT as AgentController
    M->>M: load config.toml (cwd, else ~/.openhands/config.toml)
    M->>S: load settings (run_setup_flow on first start)
    M->>M: apply settings: agent, LLM, confirmation mode, search key
    M->>M: check_folder_security_agreement(cwd)
    M->>C: create_registry_and_conversation_stats, create_agent, create_runtime
    C->>RT: CLIRuntime on the current directory
    M->>CT: create_controller
    M->>RT: connect(), initialize_repository_for_runtime
    M->>C: create_memory, add_mcp_tools_to_agent
    loop REPL
        U->>M: prompt or /command
        M->>CT: MessageAction via EventStream (USER)
        CT-->>M: events, displayed by tui.display_event
        M->>U: confirmation prompt when AWAITING_USER_CONFIRMATION
    end
```

- Unless `--override-cli-mode` is set, the CLI applies CLI defaults: `runtime = 'cli'` (the agent works directly on the user's files), `workspace_base` = current directory, `security.confirmation_mode = true`, `security.security_analyzer = 'llm'` and `AgentConfig.cli_mode = true`.
- It subscribes to the event stream as `EventStreamSubscriber.MAIN` and renders events with `prompt_toolkit` (`cli/tui.py`): commands, outputs, file edits, thoughts and agent messages.
- On `AWAITING_USER_CONFIRMATION` it asks `yes / no / always / auto_highrisk` and sends `ChangeAgentStateAction(USER_CONFIRMED or USER_REJECTED)`.
- Slash commands (`cli/commands.py`): `/exit`, `/help`, `/init` (writes `.openhands/microagents/repo.md` with agent help), `/status` (usage metrics), `/new`, `/settings`, `/resume`, `/mcp` (list, add or remove SSE, stdio or SHTTP servers in `config.toml`, show errors).
- `cli/settings.py` contains the interactive LLM and agent setup; `cli/shell_config.py` can add a shell alias; `cli/vscode_extension.py` installs the VS Code extension.

## Headless mode

`python -m openhands.core.main -t "task"` (or `-f task.txt`) runs one task to completion without a UI:

```mermaid
flowchart TD
    A["parse_arguments, setup_config_from_args"] --> B["read_task (-t, -f or stdin)"]
    B --> C["generate_sid(config, name)"]
    C --> D["run_controller(config, MessageAction(task), sid, fake_user_response_fn)"]
    D --> E["create_registry_and_conversation_stats, create_agent"]
    E --> F["create_runtime, connect, initialize_repository_for_runtime"]
    F --> G["create_memory, add_mcp_tools_to_agent"]
    G --> H["create_controller (restores state for an existing sid)"]
    H --> I["add initial action or replay events"]
    I --> J["run_agent_until_done"]
    J --> K{"AWAITING_USER_INPUT?"}
    K -- yes --> L["fake_user_response_fn(state) as new MessageAction"] --> J
    K -- no --> M["save trajectory if save_trajectory_path; return final State"]
```

- `auto_continue_response` tells the agent to continue on its own (disabled by `--no-auto-continue`, in which case stdin is read).
- `replay_trajectory_path` replays a saved trajectory instead of a task (see [Stuck Detection and Replay](4.2-Stuck%20Detection%20and%20Replay.md)).
- `run_controller` is the reusable programmatic API; evaluation harnesses call it with custom `fake_user_response_fn` functions such as `codeact_user_response`.

## Shared setup helpers

`openhands/core/setup.py` is used by the CLI, headless mode, the resolver and evaluation:

| Function | Purpose |
|---|---|
| `create_runtime(config, llm_registry, sid, headless_mode, agent, ...)` | Creates the `EventStream` and runtime from `config.runtime` with the agent's plugin requirements |
| `initialize_repository_for_runtime(runtime, selected_repository, immutable_provider_tokens)` | Loads provider tokens from the environment, clones the repository, runs setup scripts and git hooks |
| `create_memory(runtime, event_stream, sid, selected_repository, repo_directory, status_callback, conversation_instructions)` | Creates `Memory` with runtime info and repository microagents |
| `create_agent(config, llm_registry)` | Instantiates `Agent.get_cls(config.default_agent)` |
| `create_controller(agent, runtime, config, conversation_stats, headless_mode, replay_events)` | Restores `State` if present and creates `AgentController` |
| `generate_sid(config, session_name)` | Deterministic session id derived from the name and JWT secret |
