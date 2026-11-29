9-Server
# Server

`openhands/server` is the multi-user web backend. It serves the React frontend, a REST API, a Socket.IO channel for live events, and an MCP endpoint.

# Process structure

```mermaid
flowchart TB
    U[uvicorn openhands.server.listen:app] --> ASGI[socketio.ASGIApp]
    ASGI -->|/socket.io| SIO[sio AsyncServer: listen_socket.py]
    ASGI -->|other paths| FA[FastAPI app: app.py]
    FA --> MW[Middleware: LocalhostCORS, CacheControl, RateLimit 10 req/s]
    FA --> R[REST routers /api/...]
    FA --> MCP[/mcp FastMCP app/]
    FA --> SPA[SPAStaticFiles ./frontend/build when SERVE_FRONTEND=true]
    SIO --> CM[ConversationManager]
    R --> CM
    CM --> WS[WebSession / AgentSession per conversation]
```

- `openhands/server/__main__.py` starts uvicorn with `openhands.server.listen:app`.
- `listen.py` wraps the FastAPI app with Socket.IO, mounts the built frontend, and adds middleware (`middleware.py`). `InMemoryRateLimiter(requests=10, seconds=1)` limits requests per client.
- `app.py` creates `FastAPI(title='OpenHands', ...)`. Its lifespan enters the `conversation_manager` context and the MCP app's lifespan. It maps `AuthenticationError` to HTTP 401 and adds health endpoints `/alive`, `/health` and `/server_info`.

# Shared singletons (`server/shared.py`)

| Object | Source |
|---|---|
| `config` | `load_openhands_config()` |
| `server_config` | `load_server_config()`; class can be replaced by `OPENHANDS_CONFIG_CLS` |
| `file_store` | `get_file_store(config.file_store, ...)` |
| `sio` | `socketio.AsyncServer`, with `AsyncRedisManager` when `REDIS_HOST` is set (multi-instance), 4 MB message limit |
| `monitoring_listener` | `get_impl(MonitoringListener, server_config.monitoring_listener_class)` |
| `conversation_manager` | `get_impl(ConversationManager, server_config.conversation_manager_class).get_instance(...)` |
| `SettingsStoreImpl`, `SecretsStoreImpl`, `ConversationStoreImpl` | `get_impl(...)` from `server_config.*_class` |

# `ServerConfig`

`openhands/server/config/server_config.py`:

| Field | Meaning |
|---|---|
| `app_mode` | `AppMode.OSS` or `AppMode.SAAS` (the git router is only included in OSS mode) |
| `settings_store_class`, `secret_store_class`, `conversation_store_class` | Storage implementations (default: file-based) |
| `conversation_manager_class` | Default `StandaloneConversationManager`; env `CONVERSATION_MANAGER_CLASS` |
| `monitoring_listener_class` | Metrics hooks |
| `user_auth_class` | Default `DefaultUserAuth` |
| `enable_billing`, `hide_llm_settings`, `github_client_id`, PostHog key | Frontend feature flags returned by `/api/options/config` |

# User authentication

`UserAuth` (`server/user_auth/user_auth.py`) is an abstract per-request object: `get_user_id`, `get_user_email`, `get_access_token`, `get_provider_tokens`, `get_user_settings_store`, `get_user_settings`, `get_secrets_store`, `get_user_secrets`. `get_user_auth(request)` creates it from `server_config.user_auth_class`. `DefaultUserAuth` (OSS) has no login: the user id is `None`, and settings and secrets come from the file stores. The enterprise edition adds a Keycloak-based implementation (see 17).

# Services

- `server/services/conversation_service.py`: helpers to create a conversation (`create_new_conversation`) and to set up the init data from settings.
- `server/services/conversation_stats.py`: `ConversationStats`, which tracks per-service LLM metrics and persists them.
- `server/monitoring.py`: `MonitoringListener` hooks for session events.
- `utils/conversation_summary.py`: automatic conversation titles via the LLM registry.

Subpages: 9.1 REST API, 9.2 WebSocket and Sessions, 9.3 Conversation Managers.
