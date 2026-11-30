13-Server

# Server

`openhands/server/` is the backend for the web UI: a FastAPI application plus a Socket.IO server. It manages users' settings and secrets, creates conversations, runs agent loops, and streams events to browsers.

## Process layout

```mermaid
flowchart TB
    subgraph ASGI["openhands.server.listen:app (socketio.ASGIApp)"]
        SIO[Socket.IO server sio<br/>listen_socket.py]
        subgraph BASE[base_app FastAPI app.py]
            R[REST routers /api/...]
            MCPS[FastMCP server /mcp]
            ST[SPAStaticFiles frontend/build]
        end
    end
    SIO --> CM[ConversationManager]
    R --> CM
    R --> STORES[SettingsStore / SecretsStore / ConversationStore]
    CM --> AS[AgentSession per conversation]
    AS --> CTRL[AgentController]
    AS --> RT[Runtime]
    AS --> MEM[Memory]
    STORES --> FS[(FileStore)]
    AS --> FS
```

- `openhands/server/__main__.py` runs `uvicorn` with `openhands.server.listen:app` (port 3000 by default).
- `listen.py` mounts the built frontend at `/` when `SERVE_FRONTEND` is true, adds `LocalhostCORSMiddleware`, `CacheControlMiddleware` and a `RateLimitMiddleware` (10 requests per second in memory), and wraps everything in `socketio.ASGIApp`.
- `app.py` creates the FastAPI app, combines its lifespan with the MCP app lifespan (the conversation manager is entered as an async context), and includes the routers. The Git router is included only in OSS mode.

## Shared singletons

`openhands/server/shared.py` builds module-level objects when the server starts:

| Object | Source |
|---|---|
| `config` | `load_openhands_config()` (TOML + env) |
| `server_config` | `load_server_config()`; class from `OPENHANDS_CONFIG_CLS` |
| `file_store` | `get_file_store(config.file_store, ...)` |
| `sio` | `socketio.AsyncServer`; uses `AsyncRedisManager` when `REDIS_HOST` is set (multi-node) |
| `monitoring_listener` | `server_config.monitoring_listener_class` |
| `conversation_manager` | `server_config.conversation_manager_class` |
| `SettingsStoreImpl`, `SecretsStoreImpl`, `ConversationStoreImpl` | store classes from `server_config` |

## ServerConfig

`openhands/server/config/server_config.py` is the server-level extension point. Every class is loaded by name with `get_impl`:

| Field | Default |
|---|---|
| `app_mode` | `AppMode.OSS` (`SAAS` in the enterprise build) |
| `settings_store_class` | `openhands.storage.settings.file_settings_store.FileSettingsStore` |
| `secret_store_class` | `openhands.storage.secrets.file_secrets_store.FileSecretsStore` |
| `conversation_store_class` | `openhands.storage.conversation.file_conversation_store.FileConversationStore` |
| `conversation_manager_class` | `CONVERSATION_MANAGER_CLASS` env, default `StandaloneConversationManager` |
| `monitoring_listener_class` | `openhands.server.monitoring.MonitoringListener` |
| `user_auth_class` | `openhands.server.user_auth.default_user_auth.DefaultUserAuth` |

Other fields (`enable_billing`, `hide_llm_settings`, `github_client_id`, PostHog key) are returned to the UI by `GET /api/options/config`.

## Authentication and dependencies

`UserAuth` (`openhands/server/user_auth/user_auth.py`) is an abstract per-request object that provides the user id, email, access token, provider tokens, user secrets and settings store. `DefaultUserAuth` is the single-user OSS implementation (no login, user id `None`). FastAPI dependencies such as `get_user_id`, `get_provider_tokens`, `get_user_secrets`, `get_user_settings` delegate to it. `dependencies.py` adds an optional `X-Session-API-Key` check (`SESSION_API_KEY` env), used when this server runs nested inside a sandbox.

## Sub-pages

- [13.1-Conversation Management and Sessions](13.1-Conversation_Management_and_Sessions.md)
- [13.2-REST API and WebSocket Protocol](13.2-REST_API_and_WebSocket_Protocol.md)
