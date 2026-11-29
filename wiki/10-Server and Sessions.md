10-Server and Sessions
# Server and Sessions

The OpenHands web application backend is a FastAPI app combined with a Socket.IO server. It manages users' conversations, starts an agent loop per conversation, streams events to the browser in real time and stores settings, secrets and conversation metadata.

Source: `openhands/server/`. Subpages: [REST and WebSocket API](10.1-REST%20and%20WebSocket%20API.md), [Storage](10.2-Storage.md).

## Process layout

```mermaid
flowchart TB
    subgraph ASGI["openhands.server.listen:app (socketio.ASGIApp)"]
        SIO["sio: socketio.AsyncServer (listen_socket.py)"]
        subgraph FastAPI["base_app (server/app.py)"]
            MW["Middleware: LocalhostCORS, CacheControl, RateLimit (10 req/s)"]
            ROUTES["API routers under /api"]
            MCP["FastMCP server at /mcp"]
            SPA["SPAStaticFiles ./frontend/build (if SERVE_FRONTEND)"]
        end
    end
    SH["server/shared.py singletons"]
    CM["ConversationManager"]
    SIO --> CM
    ROUTES --> CM
    SH --> CM
    SH --> STORES["SettingsStore, SecretsStore, ConversationStore"]
    SH --> FS["FileStore"]
    CM --> SESS["WebSession per conversation"]
    SESS --> AS["AgentSession: Runtime, Controller, Memory, EventStream"]
```

`python -m openhands.server` (`server/__main__.py`) runs Uvicorn on `openhands.server.listen:app`.

## Shared singletons and pluggable classes

`server/shared.py` builds module-level singletons at import time:

| Singleton | Built from |
|---|---|
| `config` | `load_openhands_config()` (TOML + environment) |
| `server_config` | `load_server_config()`; class from `OPENHANDS_CONFIG_CLS` |
| `file_store` | `get_file_store(config.file_store, ...)` |
| `sio` | `socketio.AsyncServer`, with `AsyncRedisManager` when `REDIS_HOST` is set |
| `monitoring_listener` | `server_config.monitoring_listener_class` |
| `conversation_manager` | `server_config.conversation_manager_class` |
| `SettingsStoreImpl`, `SecretsStoreImpl`, `ConversationStoreImpl` | Classes named in `ServerConfig` |

`ServerConfig` (`server/config/server_config.py`) is the main extension point for deployments; every class is loaded with `get_impl(BaseClass, "dotted.path")`:

| Field | Default |
|---|---|
| `app_mode` | `AppMode.OSS` |
| `settings_store_class` | `openhands.storage.settings.file_settings_store.FileSettingsStore` |
| `secret_store_class` | `openhands.storage.secrets.file_secrets_store.FileSecretsStore` |
| `conversation_store_class` | `openhands.storage.conversation.file_conversation_store.FileConversationStore` |
| `conversation_manager_class` | `CONVERSATION_MANAGER_CLASS` or `...standalone_conversation_manager.StandaloneConversationManager` |
| `monitoring_listener_class` | `openhands.server.monitoring.MonitoringListener` |
| `user_auth_class` | `openhands.server.user_auth.default_user_auth.DefaultUserAuth` |
| `enable_billing`, `hide_llm_settings`, `github_client_id` | From environment variables |

`UserAuth` (`server/user_auth/user_auth.py`) provides the current user id, provider tokens, settings store, secrets store and user secrets to routes through FastAPI dependencies (`get_user_id`, `get_provider_tokens`, `get_user_settings`, ...). `DefaultUserAuth` is a single-user implementation with no login.

## Conversation managers

`ConversationManager` (abstract, `conversation_manager/conversation_manager.py`) defines `attach_to_conversation`, `join_conversation`, `maybe_start_agent_loop`, `send_to_event_stream`, `send_event_to_conversation`, `disconnect_from_session`, `close_session`, `get_running_agent_loops`, `get_connections`, `get_agent_loop_info` and `request_llm_completion`.

| Implementation | Where agent loops run |
|---|---|
| `StandaloneConversationManager` | In the server process. Keeps `_local_agent_loops_by_sid` and connection maps, enforces `max_concurrent_conversations` (oldest conversations are closed), and a `_cleanup_stale` task closes detached sessions after `sandbox.close_delay` seconds |
| `DockerNestedConversationManager` | Each conversation runs a nested OpenHands server inside its own Docker container; the outer server proxies requests and lists running loops from Docker containers |

## Starting a conversation

```mermaid
sequenceDiagram
    participant UI as Frontend
    participant API as POST /api/conversations
    participant CS as conversation_service
    participant CM as ConversationManager
    participant WS as WebSession
    participant AS as AgentSession
    UI->>API: repository, branch, initial message, ...
    API->>CS: create_new_conversation(...)
    CS->>CS: setup_init_conversation_settings (settings + secrets -> ConversationInitData)
    CS->>CS: save ConversationMetadata
    CS->>CM: maybe_start_agent_loop(sid, settings, user_id, initial_user_msg, replay_json)
    CM->>WS: WebSession(sid, config, llm_registry, conversation_stats, file_store, sio)
    CM->>WS: initialize_agent(settings, initial_message, replay_json)
    WS->>WS: apply settings to OpenHandsConfig, build agent and condenser, default MCP servers
    WS->>AS: start(runtime_name, config, agent, max_iterations, ...)
    AS->>AS: _create_runtime, connect, clone repo, set_event_stream_secrets
    AS->>AS: _create_memory, add_mcp_tools_to_agent
    AS->>AS: _create_controller (restore state if present)
    AS-->>UI: initial MessageAction published, agent starts
    UI->>CM: Socket.IO connect(conversation_id, latest_event_id)
```

## WebSession

`WebSession` (`session/session.py`) represents a conversation in the server. It:

- builds the per-conversation `OpenHandsConfig` from user `Settings` (LLM model, key and base URL, agent, max iterations, budget, confirmation mode, security analyzer, sandbox images, MCP config, git identity);
- chooses a condenser pipeline when `enable_default_condenser` is set (`condenser_max_size` configures the summarizer);
- subscribes to the event stream as `EventStreamSubscriber.SERVER` and forwards events to Socket.IO room `room:<sid>` as `oh_event`;
- converts inbound `oh_user_action` data with `event_from_dict` and adds it to the stream as `EventSource.USER` (`dispatch`);
- reports status and LLM retry messages (`queue_status_message`).

Forwarding rules (`_on_event`): `NullAction` and `NullObservation` are dropped; agent and user events are sent as is; environment `CmdOutputObservation`, `AgentStateChangedObservation`, `RecallObservation` and all `ErrorObservation`s are relabeled as agent events for the UI.

## AgentSession

`AgentSession` (`session/agent_session.py`) owns the backend objects for one conversation: `EventStream`, `Runtime`, `Memory` and `AgentController`. `start()` creates the runtime (`_create_runtime`), pushes provider tokens into the event stream secrets, creates memory with repository microagents, adds MCP tools, runs a replay or sends the initial message, and creates the controller (`_maybe_restore_state` loads `agent_state.pkl`). `close()` saves state and closes controller, runtime and memory.

`ServerConversation` (`session/conversation.py`) is a lightweight attachment to a conversation's event stream and runtime used by REST routes (files, git) without a full web session.
