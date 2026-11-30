9-Web Server

# Web Server

Package: `openhands/server/`. The server is a FastAPI application (`openhands/server/app.py`) combined with a Socket.IO server (`sio` in `openhands/server/shared.py`). `openhands/server/listen.py` builds the ASGI app: it mounts the built frontend (`SPAStaticFiles(directory='./frontend/build')`), adds `LocalhostCORSMiddleware` and `CacheControlMiddleware` (`openhands/server/middleware.py`, which also defines `RateLimitMiddleware`) and wraps everything in `socketio.ASGIApp`. Start it with `python -m openhands.server` / `uvicorn openhands.server.listen:app` (`make run`).

```mermaid
flowchart LR
    FE[React frontend] -->|REST /api/...| APP[FastAPI app.py]
    FE <-->|Socket.IO oh_event / oh_user_action| SIO[listen_socket.py]
    APP --> CM[ConversationManager]
    SIO --> CM
    CM --> WS[WebSession]
    WS --> AS[AgentSession]
    AS --> RT[Runtime]
    AS --> AC[AgentController]
    AS --> MEM[Memory]
    APP --> ST[(SettingsStore / SecretsStore / ConversationStore / FileStore)]
```

## `ServerConfig` and pluggable classes

`ServerConfig` (`openhands/server/config/server_config.py`) is loaded by `load_server_config()`; a subclass can be selected with env `OPENHANDS_CONFIG_CLS` (the enterprise server uses this). Every class name is resolved with `get_impl()` in `openhands/server/shared.py`:

| Attribute | Default | Purpose |
|-----------|---------|---------|
| `app_mode` | `AppMode.OSS` | `OSS` or `SAAS` behavior in routes and frontend |
| `settings_store_class` | `openhands.storage.settings.file_settings_store.FileSettingsStore` | User `Settings` persistence |
| `secret_store_class` | `openhands.storage.secrets.file_secrets_store.FileSecretsStore` | `UserSecrets` persistence |
| `conversation_store_class` | `openhands.storage.conversation.file_conversation_store.FileConversationStore` | `ConversationMetadata` persistence |
| `conversation_manager_class` | env `CONVERSATION_MANAGER_CLASS`, default `...standalone_conversation_manager.StandaloneConversationManager` | Agent-loop lifecycle |
| `monitoring_listener_class` | `openhands.server.monitoring.MonitoringListener` | Metrics hooks |
| `user_auth_class` | `openhands.server.user_auth.default_user_auth.DefaultUserAuth` | Request authentication |
| `github_client_id` | env `GITHUB_APP_CLIENT_ID` | GitHub OAuth app |
| `enable_billing` | env `ENABLE_BILLING` | Billing UI |
| `hide_llm_settings` | env `HIDE_LLM_SETTINGS` | Hide LLM settings in UI |
| `posthog_client_key` | public key | Frontend analytics ([14-Feedback and Privacy](14-Feedback%20and%20Privacy.md)) |

`get_config()` returns these values to the frontend via `GET /api/options/config`.

## Authentication

`UserAuth` (`openhands/server/user_auth/user_auth.py`) is an abstract per-request object: `get_user_id`, `get_user_email`, `get_access_token`, `get_provider_tokens`, `get_user_settings_store`, `get_user_settings`, `get_secrets_store`, `get_user_secrets`, `get_auth_type` (`AuthType.COOKIE` / `BEARER`) and `get_instance(request)`. `DefaultUserAuth` (OSS) has no user id and reads settings/secrets from the file stores. FastAPI dependencies in `openhands/server/user_auth/__init__.py` (`get_user_id`, `get_provider_tokens`, `get_user_settings_store`, ...) are used by all routes. `get_dependencies()` (`openhands/server/dependencies.py`) adds an `X-Session-API-Key` check when `SESSION_API_KEY` is set (used for nested runtimes).

Subpages: [9.1-Sessions and Conversations](9.1-Sessions%20and%20Conversations.md), [9.2-REST and WebSocket API](9.2-REST%20and%20WebSocket%20API.md), [9.3-Storage](9.3-Storage.md), [9.4-Frontend](9.4-Frontend.md).
