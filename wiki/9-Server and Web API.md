9-Server and Web API
# Server and Web API

`openhands/server/` is the backend of the web application. It exposes a REST API (FastAPI), a real-time channel (Socket.IO), an MCP endpoint, and optionally serves the built frontend.

# Startup and assembly

```mermaid
flowchart TB
    MAIN["python -m openhands.server (__main__.py)<br/>uvicorn openhands.server.listen:app, port 3000"] --> LISTEN[listen.py]
    LISTEN --> APP[app.py: FastAPI base_app]
    LISTEN --> STATIC["SPAStaticFiles ./frontend/build at / (if SERVE_FRONTEND)"]
    LISTEN --> MW[Middlewares: LocalhostCORSMiddleware, CacheControlMiddleware, RateLimitMiddleware]
    LISTEN --> SIOAPP["socketio.ASGIApp(sio, other_asgi_app=base_app)"]
    APP --> LIFE[lifespan: conversation_manager context + MCP app lifespan]
    APP --> R[API routers]
    APP --> MCPM["/mcp FastMCP app"]
    APP --> HEALTH["/alive, /health, /server_info"]
    SHARED[shared.py singletons] --> APP
    SHARED --> SIOAPP
```

`openhands/server/shared.py` builds process-wide singletons:

| Singleton | Construction |
|---|---|
| `config` | `load_openhands_config()` (TOML + env) |
| `server_config` | `load_server_config()` — `ServerConfig` or a subclass named by `OPENHANDS_CONFIG_CLS` |
| `file_store` | `get_file_store(config.file_store, config.file_store_path, web hook options)` |
| `sio` | `socketio.AsyncServer(async_mode='asgi', cors_allowed_origins='*')`, using `AsyncRedisManager` when `REDIS_HOST` is set (multi-instance fan-out) |
| `monitoring_listener` | `MonitoringListenerImpl.get_instance(config)` |
| `conversation_manager` | `ConversationManagerImpl.get_instance(sio, config, file_store, server_config, monitoring_listener)` |
| `SettingsStoreImpl`, `SecretsStoreImpl`, `ConversationStoreImpl` | Classes resolved with `get_impl` from `server_config` |

# REST API

| Router (file) | Prefix | Endpoints |
|---|---|---|
| `public.py` | `/api/options` | `GET models`, `GET agents`, `GET security-analyzers`, `GET config` |
| `manage_conversations.py` | `/api` | `POST /conversations`, `GET /conversations`, `GET/PATCH/DELETE /conversations/{id}`, `GET /conversations/{id}/remember-prompt`, `POST /conversations/{id}/start`, `POST /conversations/{id}/stop`, `POST /conversations/{id}/exp-config`, `GET /microagent-management/conversations` |
| `conversation.py` | `/api/conversations/{id}` | `GET config`, `GET vscode-url`, `GET web-hosts`, `GET events`, `POST events`, `GET microagents` |
| `files.py` | `/api/conversations/{id}` | `GET list-files`, `GET select-file`, `GET zip-directory`, `GET git/changes`, `GET git/diff`, `POST upload-files` |
| `trajectory.py` | `/api/conversations/{id}` | `GET trajectory` |
| `security.py` | `/api/conversations/{id}` | `/security/{path}` proxied to the analyzer |
| `feedback.py` | `/api/conversations/{id}` | `POST submit-feedback` |
| `settings.py` | `/api` | `GET/POST /settings`, `POST /add-git-providers`, `POST /unset-provider-tokens` |
| `secrets.py` | `/api` | `GET/POST /secrets`, `PUT/DELETE /secrets/{id}` |
| `git.py` (OSS mode) | `/api/user` | `GET installations`, `repositories`, `info`, `search/repositories`, `search/branches`, `suggested-tasks`, `repository/branches`, `repository/{repo}/microagents`, microagent content |
| `health.py` | — | `GET /alive`, `GET /health`, `GET /server_info` |
| `mcp.py` | `/mcp` | MCP tools `create_pr`, `create_mr`, `create_bitbucket_pr` |

Routers receive `get_dependencies()` (e.g. session API key checks). Request-scoped helpers in `openhands/server/user_auth/` (`get_user_id`, `get_provider_tokens`, `get_user_settings_store`, `get_access_token`, ...) use the configured `UserAuth` implementation (`DefaultUserAuth` in OSS, which reads settings/secrets from file stores and has no login).

Conversation-scoped routes resolve the running `ServerConversation` through `conversation_manager.attach_to_conversation()` (`server/utils.py`), giving access to its event stream and runtime.

# Server configuration

`ServerConfig` (`openhands/server/config/server_config.py`) holds `app_mode` (`OSS` or `SAAS`), feature flags (`enable_billing`, `hide_llm_settings`), `github_client_id`, and the class paths of pluggable services:

| Setting | Default |
|---|---|
| `settings_store_class` | `openhands.storage.settings.file_settings_store.FileSettingsStore` |
| `secret_store_class` | `openhands.storage.secrets.file_secrets_store.FileSecretsStore` |
| `conversation_store_class` | `openhands.storage.conversation.file_conversation_store.FileConversationStore` |
| `conversation_manager_class` | `CONVERSATION_MANAGER_CLASS` env or `StandaloneConversationManager` |
| `monitoring_listener_class` | `openhands.server.monitoring.MonitoringListener` |
| `user_auth_class` | `openhands.server.user_auth.default_user_auth.DefaultUserAuth` |

`get_config()` (`GET /api/options/config`) exposes non-secret parts to the frontend (app mode, feature flags, provider client ids).

Subpages: [9.1-Conversation Management and Sessions](9.1-Conversation%20Management%20and%20Sessions.md), [9.2-WebSocket Protocol](9.2-WebSocket%20Protocol.md), [9.3-Storage and Persistence](9.3-Storage%20and%20Persistence.md).
