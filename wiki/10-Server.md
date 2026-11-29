10-Server
# Server

`openhands/server/` is the backend of the web application. It exposes a REST API (FastAPI) and a real-time channel (Socket.IO), manages conversations and their agent sessions, and persists settings, secrets and conversation metadata.

# Module map

| Module | Responsibility |
|---|---|
| `__main__.py` | `python -m openhands.server` → `uvicorn` with `openhands.server.listen:app` |
| `app.py` | FastAPI app, lifespans, router registration, `/mcp` mount |
| `listen.py` | Static frontend, middleware, Socket.IO ASGI wrapper |
| `listen_socket.py` | Socket.IO event handlers |
| `shared.py` | Process-wide singletons: `config`, `server_config`, `file_store`, `sio`, `conversation_manager`, store classes, `monitoring_listener` |
| `routes/` | REST endpoints (10.1) |
| `conversation_manager/` | `ConversationManager` implementations (10.2) |
| `session/` | `WebSession`, `AgentSession`, `ServerConversation`, `ConversationInitData` (10.2) |
| `services/` | `conversation_service.py` (create/start conversations), `conversation_stats.py` |
| `user_auth/` | `UserAuth` ABC and `DefaultUserAuth` |
| `config/server_config.py` | `ServerConfig` — implementation class names and feature flags |
| `middleware.py` | `LocalhostCORSMiddleware`, `CacheControlMiddleware`, `RateLimitMiddleware` |
| `monitoring.py` | `MonitoringListener` hook for metrics |
| `data_models/`, `types.py`, `dependencies.py`, `utils.py`, `file_config.py` | Request/response models, `AppMode`, API-key dependency, helpers |

# Process structure

```mermaid
flowchart TB
    U[uvicorn] --> ASGI[socketio.ASGIApp<br/>listen.py]
    ASGI -->|/socket.io| SIO[sio AsyncServer<br/>listen_socket.py]
    ASGI -->|other paths| FA[FastAPI base_app<br/>app.py]
    FA --> MW[CORS / cache / rate-limit middleware]
    MW --> R[routers /api/...]
    MW --> MCP[/mcp FastMCP/]
    MW --> SPA[SPAStaticFiles frontend/build]
    R --> SH[shared.py singletons]
    SIO --> SH
    SH --> CM[ConversationManager]
    SH --> ST[Settings / Secrets / Conversation stores]
    CM --> AS[AgentSession per conversation]
```

- `sio` uses an `AsyncRedisManager` when `REDIS_HOST` is set, enabling multiple server replicas.
- `app.py` combines `conversation_manager` (as an async context manager) and the MCP app lifespan; `SESSION_API_KEY` (if set) protects `/api` routes through `get_dependencies()`.
- `ServerConfig.app_mode` is `AppMode.OSS` in this package; the enterprise server overrides it with `SAAS` (see 19).

# ServerConfig

`openhands/server/config/server_config.py` (replaceable via `OPENHANDS_CONFIG_CLS`):

| Field | Default |
|---|---|
| `settings_store_class` | `openhands.storage.settings.file_settings_store.FileSettingsStore` |
| `secret_store_class` | `openhands.storage.secrets.file_secrets_store.FileSecretsStore` |
| `conversation_store_class` | `openhands.storage.conversation.file_conversation_store.FileConversationStore` |
| `conversation_manager_class` | `CONVERSATION_MANAGER_CLASS` or `...standalone_conversation_manager.StandaloneConversationManager` |
| `monitoring_listener_class` | `openhands.server.monitoring.MonitoringListener` |
| `user_auth_class` | `openhands.server.user_auth.default_user_auth.DefaultUserAuth` |
| `enable_billing`, `hide_llm_settings`, `github_client_id` | From environment variables |

`get_config()` returns client-visible settings for `GET /api/options/config`.

# User authentication

`UserAuth` (`user_auth/user_auth.py`) defines `get_user_id`, `get_user_email`, `get_access_token`, `get_provider_tokens`, `get_user_settings_store`, `get_user_settings`, `get_secrets_store`, `get_user_secrets` and `get_auth_type`. `DefaultUserAuth` is single-user: no user id, settings and secrets from the file stores. FastAPI dependencies in `user_auth/__init__.py` (`get_user_id`, `get_provider_tokens`, `get_user_settings`, ...) resolve the instance per request.

Sub-pages: 10.1-HTTP and WebSocket API, 10.2-Conversation Managers and Sessions.
