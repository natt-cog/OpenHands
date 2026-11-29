8-Runtime
# Runtime

Package: `openhands/runtime/`

The **Runtime** is the agent's hands. It subscribes to the `EventStream`, executes every runnable `Action` in an isolated environment, and publishes the resulting `Observation`. It also prepares the workspace (cloning repos, running setup scripts), exposes VSCode and app ports, and hosts MCP tools.

## Architecture

```mermaid
flowchart LR
    subgraph Backend["OpenHands backend process"]
        ES[("EventStream")]
        RT["Runtime (client)"]
        AEC["ActionExecutionClient"]
        DR["DockerRuntime"]
        KR["KubernetesRuntime"]
        RR["RemoteRuntime"]
        LR["LocalRuntime"]
        CR["CLIRuntime (in-process)"]
    end
    subgraph Box["Sandbox"]
        AES["action_execution_server.py (FastAPI)"]
        AX["ActionExecutor"]
        BS["BashSession (tmux)"]
        ED["OHEditor (openhands-aci)"]
        JP["JupyterPlugin"]
        SK["AgentSkillsPlugin"]
        VS["VSCodePlugin"]
        BE["BrowserEnv (BrowserGym/Playwright)"]
        MP["MCPProxyManager (FastMCP)"]
        FV["file_viewer_server"]
    end
    ES -- Actions --> RT
    RT -- Observations --> ES
    RT --- AEC
    DR -. extends .-> AEC
    KR -. extends .-> AEC
    RR -. extends .-> AEC
    LR -. extends .-> AEC
    CR -. extends .-> RT
    AEC -- "HTTP: /execute_action, /upload_file, /list_files, ..." --> AES
    AES --> AX
    AX --> BS
    AX --> ED
    AX --> JP
    AX --> SK
    AX --> VS
    AX --> BE
    AES --> MP
    AES --> FV
```

## The Runtime base class (`runtime/base.py`)

The constructor (`config, event_stream, llm_registry, sid, plugins, env_vars, status_callback, attach_to_existing, headless_mode, user_id, git_provider_tokens`):

- subscribes as `EventStreamSubscriber.RUNTIME`;
- copies the agent's `sandbox_plugins` and adds `VSCodeRequirement` unless `headless_mode`;
- builds the initial environment variables from `SandboxConfig.runtime_startup_env_vars` plus provider tokens (`GITHUB_TOKEN`, `GITLAB_TOKEN`, `BITBUCKET_TOKEN`) from `ProviderHandler`;
- initializes `FileEditRuntimeMixin` (LLM-based editing), `GitHandler`, and the configured `SecurityAnalyzer`.

### Action dispatch

```mermaid
flowchart TD
    E["on_event(Action)"] --> T["set default hard timeout = sandbox.timeout (non-blocking)"]
    T --> TOK["refresh provider tokens if the command references them"]
    TOK --> M{"MCPAction?"}
    M -- yes --> MCP["await call_tool_mcp(action)"]
    M -- no --> RA["run_action(action) in thread"]
    RA --> R{"runnable?"}
    R -- "no: think" --> TH["AgentThinkObservation"]
    R -- "no: task_tracking" --> TT["write/read TASKS.md -> TaskTrackingObservation"]
    R -- "no: other" --> NO["NullObservation (dropped)"]
    R -- yes --> C{"awaiting confirmation?"}
    C -- yes --> NO
    C -- "rejected" --> REJ["UserRejectObservation"]
    C -- ok --> D["getattr(self, action.action)(action): run / run_ipython / read / write / edit / browse / browse_interactive"]
    D --> OBS["Observation, cause = action.id, tool_call_metadata copied"]
    MCP --> OBS
    OBS --> PUB["event_stream.add_event(obs)"]
```

Errors are handled as follows:
- `PermissionError` becomes an `ErrorObservation`, and the agent continues.
- Network or disconnect errors set `RuntimeStatus.ERROR_RUNTIME_DISCONNECTED` through `status_callback`.

### Abstract / overridable API

| Method | Purpose |
|--------|---------|
| `connect()` | Start or attach to the sandbox and wait until it is alive |
| `run`, `run_ipython`, `read`, `write`, `edit`, `browse`, `browse_interactive`, `call_tool_mcp` | Per-action execution |
| `copy_to`, `copy_from`, `list_files` | File transfer between host and sandbox |
| `get_mcp_config(extra_stdio_servers)` | MCP configuration for this runtime |
| `vscode_url`, `web_hosts`, `session_api_key` | URLs exposed to the UI |
| `close()`, `delete(conversation_id)` (classmethod), `pause()`/`resume()` | Lifecycle |
| `setup(config)` / `teardown(config)` (classmethods) | Process-wide setup, such as `LocalRuntime` warm servers |

### Workspace helpers

- `clone_or_init_repo(tokens, repo, branch)` builds an authenticated URL via `ProviderHandler.get_authenticated_git_url`, then runs `git clone` and checks out the selected branch or a new `openhands-workspace-<random>` branch. With no repo it optionally runs `git init` (`init_git_in_empty_workspace`).
- `maybe_run_setup_script()` runs `.openhands/setup.sh`. `maybe_setup_git_hooks()` installs `.openhands/pre-commit.sh`.
- `get_microagents_from_selected_repo(repo)` loads microagents from the sandbox (see [7.1-Microagents](7.1-Microagents.md)).
- `get_git_changes(cwd)`, `get_git_diff(file, cwd)`, `get_workspace_branch()` use `GitHandler`, which runs the `git_changes.py`/`git_diff.py` scripts in the sandbox. These power the UI's Changes tab.
- `add_env_vars(env)` exports variables into both bash and IPython.

## Runtime selection

`runtime/__init__.py:get_runtime_cls(name)` maps `config.runtime` to a class:

| Name | Class |
|------|-------|
| `docker` (default), `eventstream` | `DockerRuntime` |
| `remote` | `RemoteRuntime` |
| `local` | `LocalRuntime` |
| `kubernetes` | `KubernetesRuntime` |
| `cli` | `CLIRuntime` |
| `<pkg>` under `third_party/runtime/impl/` | discovered dynamically (`<Name>Runtime`) |
| any fully qualified class path | resolved via `get_impl(Runtime, name)` |

See [8.1-Runtime Implementations](8.1-Runtime%20Implementations.md) and [8.2-Action Execution Server and Plugins](8.2-Action%20Execution%20Server%20and%20Plugins.md).

## Runtime image building

`runtime/utils/runtime_build.py` and `runtime/builder/` (`DockerRuntimeBuilder`, `RemoteRuntimeBuilder`) build sandbox images on top of any `base_container_image` (default `nikolaik/python-nodejs:python3.12-nodejs22`), using the Jinja template `runtime/utils/runtime_templates/Dockerfile.j2`. Images are tagged by three hashes, which allows layered reuse:

| Build type | Tag basis | Reuse |
|-----------|-----------|-------|
| `LOCK` | hash of base image + `pyproject.toml` + `poetry.lock` | Fastest: same dependencies |
| `VERSIONED` | OpenHands version + base image | Medium |
| `SCRATCH` | build from base image | Slowest |

The image repository defaults to `ghcr.io/all-hands-ai/runtime` (override: `OH_RUNTIME_RUNTIME_IMAGE_REPO`). Setting `sandbox.runtime_container_image` skips building and uses a prebuilt image.

## Runtime status

`runtime/runtime_status.py:RuntimeStatus` enumerates status/error codes such as `STARTING_RUNTIME`, `SETTING_UP_WORKSPACE`, `READY`, `ERROR_RUNTIME_DISCONNECTED`, `ERROR_LLM_AUTHENTICATION`, and `ERROR_MEMORY`. These are reported through `status_callback` to the UI or CLI.
