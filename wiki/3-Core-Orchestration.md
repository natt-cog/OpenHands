3-Core Orchestration
# Core Orchestration

`openhands/core` holds the code that assembles and runs one agent conversation outside the web server. The web server (`AgentSession`, see 9.2) reuses the same factories.

| File | Contents |
|---|---|
| `core/main.py` | `run_controller()` headless entry point, `auto_continue_response()`, `load_replay_log()`, `python -m openhands.core.main` |
| `core/setup.py` | Factories: `create_runtime`, `create_agent`, `create_memory`, `create_controller`, `initialize_repository_for_runtime`, `get_provider_tokens`, `generate_sid` |
| `core/loop.py` | `run_agent_until_done()` wait loop |
| `core/config/` | Configuration models and loaders (see 3.1) |
| `core/schema/` | `ActionType`, `ObservationType`, `AgentState`, `ExitReason` enums |
| `core/message.py` | `Message`, `TextContent`, `ImageContent` sent to the LLM |
| `core/logger.py` | `openhands_logger`, LLM prompt/response loggers, secret masking in logs |
| `core/exceptions.py` | Error types such as `AgentStuckInLoopError`, `LLMContextWindowExceedError`, `FunctionCallNotExistsError`, `AgentRuntimeDisconnectedError` |

# `run_controller`

```python
async def run_controller(
    config: OpenHandsConfig,
    initial_user_action: Action,
    sid: str | None = None,
    runtime: Runtime | None = None,
    exit_on_message: bool = False,
    fake_user_response_fn: FakeUserResponseFunc | None = None,
    headless_mode: bool = True,
    memory: Memory | None = None,
    conversation_instructions: str | None = None,
) -> State | None:
```

```mermaid
flowchart TD
    A[create_registry_and_conversation_stats] --> B[create_agent]
    B --> C{runtime given?}
    C -- no --> D[create_runtime + connect]
    D --> E[initialize_repository_for_runtime]
    C -- yes --> F
    E --> F[create_memory]
    F --> G[MCP: create_default_mcp_server_config + add_mcp_tools_to_agent]
    G --> H{replay_trajectory_path?}
    H -- yes --> I[load_replay_log]
    H -- no --> J
    I --> J[create_controller]
    J --> K[add initial MessageAction USER]
    K --> L[subscribe MAIN: answer AWAITING_USER_INPUT]
    L --> M[run_agent_until_done]
    M --> N[save state / trajectory, close]
```

- When the agent waits for input, the `MAIN` subscriber either calls `fake_user_response_fn(state)` (used by evaluation, for example `auto_continue_response` or `codeact_user_response`), reads from stdin, or stops when `exit_on_message` is set.
- `generate_sid(config, session_name)` hashes the name with `jwt_secret` and limits it to 32 characters so it can be used in Kubernetes resource names.

# Factories (`core/setup.py`)

| Function | What it does |
|---|---|
| `create_runtime(config, llm_registry, sid, headless_mode, agent, git_provider_tokens)` | Creates the `FileStore` and `EventStream`, resolves the class with `get_runtime_cls(config.runtime)`, and passes `agent.sandbox_plugins` to the runtime |
| `initialize_repository_for_runtime(runtime, selected_repository, ...)` | Clones the repository or initializes the workspace, then runs `.openhands/setup.sh` and installs `.openhands/pre-commit.sh` as a git hook |
| `create_memory(runtime, event_stream, sid, selected_repository, repo_directory, status_callback, conversation_instructions)` | Creates `Memory`, loads repo microagents from the runtime, sets runtime and repository info |
| `create_agent(config, llm_registry)` | `Agent.get_cls(config.default_agent)` with `config.get_agent_config(...)` |
| `create_controller(agent, runtime, config, conversation_stats, headless_mode, replay_events)` | Restores `State` from the file store if possible and builds `AgentController` |

# `run_agent_until_done`

`run_agent_until_done(controller, runtime, memory, end_states)` sets a `status_callback` on the runtime, controller and memory. When a component reports an error, the callback sets the controller to `ERROR`. The function then sleeps in one-second steps until `controller.state.agent_state` is in `end_states`.

# Running headless

```bash
poetry run python -m openhands.core.main -t "write a hello world script" -c CodeActAgent
```

Command-line options are defined in `openhands/core/config/arg_utils.py` and applied by `setup_config_from_args`.
