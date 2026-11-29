11-Server

# Server

The `openhands/server/` package is the web backend of OpenHands. It is a FastAPI application wrapped in a Socket.IO ASGI app. It exposes a REST API (conversations, files, settings, secrets, git provider data), a real-time Socket.IO channel that streams agent events to the browser, an embedded MCP server, and (optionally) the compiled React frontend. It is the process started by `python -m openhands.server` / `make run`, and it is also the process that runs *inside* a sandbox container when the nested conversation manager is used.

Sub-pages:

- [Application and REST Routes](11.1-Application-and-REST-Routes.md) - every router and endpoint.
- [Sessions and Conversation Management](11.2-Sessions-and-Conversation-Management.md) - `ConversationManager`, `WebSession`, `AgentSession`, `ServerConversation`.
- [Authentication and User Context](11.3-Authentication-and-User-Context.md) - `UserAuth`, provider tokens, secrets.

Related: [Storage](12-Storage.md), [Git Provider Integrations](13-Git-Provider-Integrations.md), [Event Stream and Storage](3.3-Event-Stream-and-Storage.md), [Runtime](8-Runtime.md), [Frontend](16-Frontend.md), [Enterprise Server](18-Enterprise-Server.md).

## Key files

| File | Purpose |
|------|---------|
| `openhands/server/__main__.py` | `main()` runs `uvicorn.run('openhands.server.listen:app', host='0.0.0.0', port=int(os.environ.get('port') or '3000'))`; log level `debug` when `DEBUG` is set. |
| `openhands/server/listen.py` | Final ASGI entry point. Mounts the SPA static files, adds middleware, and wraps FastAPI in `socketio.ASGIApp(sio, other_asgi_app=base_app)`. |
| `openhands/server/app.py` | Creates the `FastAPI` app, mounts the MCP sub-app at `/mcp`, registers all routers, health endpoints and the `AuthenticationError` handler. |
| `openhands/server/listen_socket.py` | Socket.IO event handlers: `connect`, `oh_user_action`, `oh_action`, `disconnect`. |
| `openhands/server/shared.py` | Module-level singletons: `config`, `server_config`, `file_store`, `sio`, `monitoring_listener`, `conversation_manager`, and the `*StoreImpl` classes. |
| `openhands/server/config/server_config.py` | `ServerConfig` (pluggable class names, app mode, feature flags) and `load_server_config()`. |
| `openhands/server/types.py` | `AppMode` (`OSS`/`SAAS`), `ServerConfigInterface`, `MissingSettingsError`, `LLMAuthenticationError`. |
| `openhands/server/middleware.py` | `LocalhostCORSMiddleware`, `CacheControlMiddleware`, `InMemoryRateLimiter`, `RateLimitMiddleware`. |
| `openhands/server/static.py` | `SPAStaticFiles` - falls back to `index.html` for client-side routes. |
| `openhands/server/dependencies.py` | `get_dependencies()` / `check_session_api_key` (the `X-Session-API-Key` guard). |
| `openhands/server/utils.py` | Shared FastAPI dependencies: `get_conversation`, `get_conversation_store`, `get_conversation_metadata`, `validate_conversation_id`. |
| `openhands/server/constants.py` | `ROOM_KEY = 'room:{sid}'` - the Socket.IO room name per conversation. |
| `openhands/server/file_config.py` | Upload sanitising helpers (`sanitize_filename`, `load_file_upload_config`, `is_extension_allowed`, `FILES_TO_IGNORE`). |
| `openhands/server/monitoring.py` | `MonitoringListener` extension point (no-op by default). |
| `openhands/server/settings.py` | API request/response models for settings and secrets (see [11.3](11.3-Authentication-and-User-Context.md)). |
| `openhands/server/mock/listen.py` | A tiny standalone mock FastAPI websocket server used for frontend development only. |

## Process layout

```mermaid
flowchart TB
    U["uvicorn (openhands.server.__main__)"] --> L["listen.app = socketio.ASGIApp"]
    L --> SIO["sio: socketio.AsyncServer"]
    L --> FA["FastAPI app (app.py)"]
    FA --> MW["Middleware: CORS, CacheControl, RateLimit"]
    FA --> R["REST routers /api/..."]
    FA --> MCP["FastMCP app mounted at /mcp"]
    FA --> H["/alive /health /server_info"]
    FA --> SPA["SPAStaticFiles at / (frontend/build)"]
    SIO --> LS["listen_socket handlers"]
    R --> CM["conversation_manager (shared.py)"]
    LS --> CM
    CM --> WS["WebSession / AgentSession"]
    WS --> RT["Runtime + AgentController"]
```

### Startup sequence

1. Importing `openhands.server.listen` imports `openhands.server.app`, which imports `openhands.server.shared`.
2. `shared.py` calls `load_dotenv()`, `load_openhands_config()` (see [Configuration](17-Configuration.md)) and `load_server_config()`, builds the global `file_store` with `get_file_store(...)` from the `file_store*` config keys, creates the `socketio.AsyncServer`, and resolves the pluggable implementations through `openhands.utils.import_utils.get_impl`.
3. `app.py` imports `openhands.agenthub` so all agents register themselves, builds the FastAPI app with a combined lifespan (`_lifespan` enters `async with conversation_manager`, plus the MCP app lifespan) and includes routers.
4. `listen.py` mounts `SPAStaticFiles(directory='./frontend/build', html=True)` at `/` when `SERVE_FRONTEND` is `true` (default), adds middleware, and wraps everything in a `socketio.ASGIApp`.
5. When uvicorn starts the lifespan, `ConversationManager.__aenter__` runs. For `StandaloneConversationManager` it starts the `_cleanup_stale` background task and calls `get_runtime_cls(config.runtime).setup(config)`.

## Shared singletons (`shared.py`)

| Name | Type | Created from |
|------|------|--------------|
| `config` | `OpenHandsConfig` | `load_openhands_config()` |
| `server_config` | `ServerConfig` | `load_server_config()` (class selectable by `OPENHANDS_CONFIG_CLS`) |
| `file_store` | `FileStore` | `get_file_store(config.file_store, config.file_store_path, config.file_store_web_hook_url, ...)` |
| `sio` | `socketio.AsyncServer` | `async_mode='asgi'`, `cors_allowed_origins='*'`, `max_http_buffer_size=4MB`; uses `socketio.AsyncRedisManager` when `REDIS_HOST` (and optional `REDIS_PASSWORD`) is set, enabling multi-process broadcast. |
| `monitoring_listener` | `MonitoringListener` | `get_impl(MonitoringListener, server_config.monitoring_listener_class).get_instance(config)` |
| `conversation_manager` | `ConversationManager` | `get_impl(ConversationManager, server_config.conversation_manager_class).get_instance(sio, config, file_store, server_config, monitoring_listener)` |
| `SettingsStoreImpl` | `type[SettingsStore]` | `server_config.settings_store_class` |
| `SecretsStoreImpl` | `type[SecretsStore]` | `server_config.secret_store_class` |
| `ConversationStoreImpl` | `type[ConversationStore]` | `server_config.conversation_store_class` |

Because these are module-level globals, they are created once per process at import time. Routes and services import them directly (`from openhands.server.shared import conversation_manager, config, file_store`).

## ServerConfig and pluggable classes

`ServerConfig` (`openhands/server/config/server_config.py`) implements `ServerConfigInterface` and is the central place where the server's swappable components are named as fully qualified class strings. `get_impl(base_cls, name)` imports the class and asserts it subclasses the base (results are `lru_cache`d).

| Attribute | Default | Env override | Base class |
|-----------|---------|--------------|------------|
| `app_mode` | `AppMode.OSS` | - | - |
| `config_cls` | `None` | `OPENHANDS_CONFIG_CLS` | selects a `ServerConfig` subclass in `load_server_config()` |
| `posthog_client_key` | hard-coded public key | - | - |
| `github_client_id` | `''` | `GITHUB_APP_CLIENT_ID` | - |
| `enable_billing` | `False` | `ENABLE_BILLING` | - |
| `hide_llm_settings` | `False` | `HIDE_LLM_SETTINGS` | - |
| `settings_store_class` | `openhands.storage.settings.file_settings_store.FileSettingsStore` | - | `SettingsStore` |
| `secret_store_class` | `openhands.storage.secrets.file_secrets_store.FileSecretsStore` | - | `SecretsStore` |
| `conversation_store_class` | `openhands.storage.conversation.file_conversation_store.FileConversationStore` | - | `ConversationStore` |
| `conversation_manager_class` | `openhands.server.conversation_manager.standalone_conversation_manager.StandaloneConversationManager` | `CONVERSATION_MANAGER_CLASS` | `ConversationManager` |
| `monitoring_listener_class` | `openhands.server.monitoring.MonitoringListener` | - | `MonitoringListener` |
| `user_auth_class` | `openhands.server.user_auth.default_user_auth.DefaultUserAuth` | - | `UserAuth` |

`get_config()` returns the dict served by `GET /api/options/config`: `APP_MODE`, `GITHUB_CLIENT_ID`, `POSTHOG_CLIENT_KEY`, and `FEATURE_FLAGS` (`ENABLE_BILLING`, `HIDE_LLM_SETTINGS`). `verify_config()` raises if `config_cls` is set on the base class (subclasses override this).

The enterprise edition supplies `SaaSServerConfig` (`enterprise/server/config.py`) with `app_mode = AppMode.SAAS` and SaaS implementations of every store, `ClusteredConversationManager`, `SaaSMonitoringListener` and `SaasUserAuth` - see [Enterprise Server](18-Enterprise-Server.md).

Other pluggable classes not on `ServerConfig` but relevant to the server:

| Env var | Default | Purpose |
|---------|---------|---------|
| `OPENHANDS_CONVERSATION_VALIDATOR_CLS` | `openhands.storage.conversation.conversation_validator.ConversationValidator` | Socket connection authorization (see [11.3](11.3-Authentication-and-User-Context.md)). |
| `OPENHANDS_GITHUB_SERVICE_CLS`, `OPENHANDS_GITLAB_SERVICE_CLS`, `OPENHANDS_BITBUCKET_SERVICE_CLS` | built-in services | Git provider service classes (see [13](13-Git-Provider-Integrations.md)). |
| `OPENHANDS_MCP_CONFIG_CLS` | `openhands.core.config.mcp_config.OpenHandsMCPConfig` | Default MCP server config injected into sessions (see [MCP Integration](9-MCP-Integration.md)). |

## Socket.IO protocol (`listen_socket.py`)

The browser connects with Socket.IO, passing query parameters. All server-to-client messages use the event name `oh_event`.

| Event | Direction | Handler behavior |
|-------|-----------|------------------|
| `connect` | client -> server | Parses `conversation_id` (required), `latest_event_id` (default `-1`), `providers_set` (comma-separated `ProviderType` values) and `session_api_key` from the query string. Rejects if `SESSION_API_KEY` env is set and does not match. Calls `create_conversation_validator().validate(conversation_id, cookies, authorization_header)` to obtain `user_id`. Creates an `EventStore` and replays all events after `latest_event_id` via `AsyncEventStoreWrapper`, skipping `NullAction`, `NullObservation` and `RecallAction`, and sending the latest `AgentStateChangedObservation` last. Then builds `ConversationInitData` with `setup_init_conversation_settings(user_id, conversation_id, providers_set)` and calls `conversation_manager.join_conversation(...)`. On `ConnectionRefusedError` the socket is disconnected. |
| `oh_user_action` | client -> server | `conversation_manager.send_to_event_stream(connection_id, data)` - a serialized action dict (e.g. a `MessageAction`). |
| `oh_action` | client -> server | Legacy alias of `oh_user_action`, kept for backward compatibility. |
| `disconnect` | client -> server | `conversation_manager.disconnect_from_session(connection_id)`. |
| `oh_event` | server -> client | Serialized events (`event_to_dict`), status updates `{'status_update': True, 'type', 'id', 'message'}`, title updates (`conversation_title`), or errors `{'error': True, 'message'}`. |

Each socket joins the room `room:{conversation_id}` (`ROOM_KEY`), so the agent's `WebSession` can broadcast to every tab watching that conversation.

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as listen_socket.connect
    participant V as ConversationValidator
    participant E as EventStore
    participant CM as ConversationManager
    B->>S: connect(conversation_id, latest_event_id, providers_set)
    S->>V: validate(conversation_id, cookies, auth header)
    V-->>S: user_id
    S->>E: replay events after latest_event_id
    E-->>B: oh_event (history)
    S->>CM: join_conversation(sid, connection_id, init_data, user_id)
    CM-->>S: AgentLoopInfo
    B->>S: oh_user_action(MessageAction dict)
    S->>CM: send_to_event_stream(connection_id, data)
```

## Middleware and static files

Added in `listen.py` (Starlette applies the last added outermost):

| Middleware | Behavior |
|------------|----------|
| `LocalhostCORSMiddleware` | Subclass of FastAPI `CORSMiddleware`. Origins come from `PERMITTED_CORS_ORIGINS` (comma-separated). If none are configured, any `localhost` / `127.0.0.1` origin on any port is allowed. Credentials, all methods and headers allowed. |
| `CacheControlMiddleware` | Paths under `/assets` get `public, max-age=2592000, immutable` (fingerprinted bundle files); everything else gets `no-cache, no-store, must-revalidate`. |
| `RateLimitMiddleware` + `InMemoryRateLimiter(requests=10, seconds=1)` | Per client IP sliding window. Above `requests` the request is delayed by `sleep_seconds` (1s); above `2 * requests` a `429 Too many requests` with `Retry-After: 1` is returned. `/assets` is exempt. |

`SPAStaticFiles` serves `./frontend/build` and returns `index.html` for any path that is not a real file so React Router can handle it. Disable with `SERVE_FRONTEND=false` (the nested runtime sets `SERVE_FRONTEND=0`).

## Session API key

When the `SESSION_API_KEY` environment variable is set, `get_dependencies()` returns `[Depends(check_session_api_key)]`, which every router passes as `dependencies=`. Requests must then send `X-Session-API-Key`. The Socket.IO `connect` handler checks the `session_api_key` query parameter, and `get_file_store` adds the key as a header on web hook calls. This is how a parent server (e.g. `DockerNestedConversationManager`) talks securely to a server running inside a sandbox.

## Error handling

- `app.py` registers an exception handler mapping `openhands.integrations.service_types.AuthenticationError` to HTTP 401 with the message as body.
- Many route handlers catch exceptions and return `JSONResponse` with an `error` / `msg_id` payload; `msg_id` values like `CONFIGURATION$SETTINGS_NOT_FOUND` are translation keys consumed by the frontend.

## Environment variables read by the server package

| Variable | Where | Effect |
|----------|-------|--------|
| `port` | `__main__.py` | Listen port (default 3000). |
| `DEBUG` | `__main__.py` | Debug log level. |
| `SERVE_FRONTEND` | `listen.py` | Mount the SPA (default `true`). |
| `PERMITTED_CORS_ORIGINS` | `middleware.py` | Explicit CORS origins. |
| `REDIS_HOST`, `REDIS_PASSWORD` | `shared.py` | Socket.IO Redis client manager. |
| `SESSION_API_KEY` | `dependencies.py`, `listen_socket.py` | Required API key for REST and sockets. |
| `OPENHANDS_CONFIG_CLS` | `server_config.py` | Custom `ServerConfig` subclass. |
| `CONVERSATION_MANAGER_CLASS` | `server_config.py` | Custom conversation manager. |
| `GITHUB_APP_CLIENT_ID`, `ENABLE_BILLING`, `HIDE_LLM_SETTINGS` | `server_config.py` | Frontend config values. |
| `ALLOW_SET_CONVERSATION_ID` | `routes/manage_conversations.py` | Allows clients to choose the conversation id (used by nested runtimes). |
| `WEB_HOST` | `routes/mcp.py`, `integrations/provider.py` | Public host used for conversation links and token refresh URL. |

## Extension points summary

| Extension point | How to replace |
|-----------------|----------------|
| `ServerConfig` | Subclass and point `OPENHANDS_CONFIG_CLS` at it. |
| `ConversationManager` | `conversation_manager_class` / `CONVERSATION_MANAGER_CLASS`. |
| `UserAuth` | `user_auth_class`. |
| `SettingsStore`, `SecretsStore`, `ConversationStore` | `settings_store_class`, `secret_store_class`, `conversation_store_class`. |
| `MonitoringListener` | `monitoring_listener_class`. Methods: `on_session_event`, `on_agent_session_start`, `on_create_conversation` (no-op by default; no OSS code invokes them, so a custom manager must). |
| `ConversationValidator` | `OPENHANDS_CONVERSATION_VALIDATOR_CLS`. |

See also [Extension Points](20-Extension-Points.md).
