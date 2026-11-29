10-Server

# Server

The OpenHands server is the Python backend behind the web GUI and the remote API. It is a FastAPI application wrapped in a Socket.IO ASGI app. It does five things:

- Serves the built React frontend (see [Frontend](16-Frontend.md)).
- Exposes REST routes under `/api/...` for conversations, files, settings, secrets, git and options.
- Streams events in real time over Socket.IO.
- Hosts an MCP endpoint at `/mcp`.
- Owns a pluggable **ConversationManager**. The manager creates, attaches to and tears down the agent loops (runtime + controller + memory) that back each conversation.

The code lives under `openhands/server/`. This page covers how the server is put together, its startup path, middleware, the shared singletons and its extension points. The subpages go deeper:

| Subpage | Covers |
|---|---|
| [Conversation Manager and Sessions](10.1-Conversation-Manager-and-Sessions.md) | `ConversationManager` implementations, `WebSession`, `AgentSession`, `ServerConversation`, the agent-loop lifecycle and cleanup |
| [REST API and WebSocket Routes](10.2-REST-API-and-WebSocket-Routes.md) | Every router in `openhands/server/routes/`, the Socket.IO event protocol |
| [Authentication Settings and Secrets](10.3-Authentication-Settings-and-Secrets.md) | `UserAuth`, settings/secrets stores, session API keys |

## High-level architecture

```mermaid
flowchart TB
    subgraph Client["Clients"]
        FE["React frontend (frontend/build)"]
        API["Remote API / CLI clients"]
    end

    subgraph ASGI["openhands.server.listen:app (socketio.ASGIApp)"]
        SIO["sio: socketio.AsyncServer (listen_socket.py)"]
        subgraph FastAPI["openhands.server.app:app (FastAPI)"]
            MW["Middleware: LocalhostCORS / CacheControl / RateLimit"]
            R["Routers (routes/*.py)"]
            MCP["/mcp (FastMCP http_app)"]
            STATIC["SPAStaticFiles mount '/'"]
            HEALTH["/alive /health /server_info"]
        end
    end

    subgraph Shared["openhands.server.shared (module singletons)"]
        CFG["config: OpenHandsConfig"]
        SCFG["server_config: ServerConfig"]
        FS["file_store: FileStore"]
        CM["conversation_manager: ConversationManagerImpl"]
        ML["monitoring_listener"]
        STORES["SettingsStoreImpl / SecretsStoreImpl / ConversationStoreImpl"]
    end

    subgraph Loop["Per-conversation agent loop"]
        WS["WebSession"]
        AS["AgentSession"]
        CTRL["AgentController"]
        RT["Runtime"]
        ES["EventStream"]
    end

    FE -- "HTTP" --> MW --> R
    FE -- "Socket.IO (oh_user_action / oh_event)" --> SIO
    API -- "HTTP" --> MW
    R --> CM
    SIO --> CM
    CM --> WS --> AS
    AS --> CTRL
    AS --> RT
    AS --> ES
    CM --> FS
    R --> STORES
```

## Process startup

### Entry points

| Entry point | What it does |
|---|---|
| `openhands/server/__main__.py` → `main()` | Calls `uvicorn.run('openhands.server.listen:app', host='0.0.0.0', port=int(os.environ.get('port') or '3000'))`. Log level is `debug` when `DEBUG` is set. |
| `uvicorn openhands.server.listen:app --reload --port 3000` | Development command documented in `openhands/server/README.md`. |
| `openhands/server/mock/listen.py` | A separate stub FastAPI app (`/ws` echo socket plus fake `/api/options/*`) for frontend work without a backend. |

### Module wiring

The ASGI stack is built in two layers:

1. **`openhands/server/app.py`** creates the `FastAPI` instance (`title='OpenHands'`, `version=__version__`). It then:
   - imports `openhands.agenthub` so every agent class registers itself with `Agent` (see [Agents](6-Agents.md));
   - builds `mcp_app = mcp_server.http_app(path='/mcp')` from `routes/mcp.py` and mounts it with `Mount(path='/mcp', app=mcp_app)`;
   - joins two lifespans with `combine_lifespans(_lifespan, mcp_app.lifespan)`. `_lifespan` runs `async with conversation_manager:`, so the manager's `__aenter__`/`__aexit__` bracket the server's lifetime;
   - registers an `AuthenticationError` exception handler that returns HTTP 401;
   - includes routers in this order: `public`, `files`, `security`, `feedback`, `conversation`, `manage_conversations`, `settings`, `secrets`, `git` (**only when `server_config.app_mode == AppMode.OSS`**), `trajectory`, and then `add_health_endpoints(app)`.
2. **`openhands/server/listen.py`** imports that app as `base_app`. It then:
   - mounts `SPAStaticFiles(directory='./frontend/build', html=True)` at `/` when `SERVE_FRONTEND` (default `'true'`) is `true`;
   - adds `LocalhostCORSMiddleware`, `CacheControlMiddleware` and `RateLimitMiddleware(rate_limiter=InMemoryRateLimiter(requests=10, seconds=1))`;
   - exports `app = socketio.ASGIApp(sio, other_asgi_app=base_app)`. Socket.IO traffic goes to `sio` and everything else goes to FastAPI.

```mermaid
sequenceDiagram
    participant U as uvicorn
    participant L as listen.py
    participant A as app.py
    participant S as shared.py
    participant CM as ConversationManagerImpl
    participant RT as Runtime class

    U->>L: import openhands.server.listen:app
    L->>A: import app (base_app)
    A->>S: import conversation_manager, server_config
    S->>S: load_dotenv(), load_openhands_config(), load_server_config()
    S->>S: get_file_store(...), build sio (AsyncRedisManager if REDIS_HOST)
    S->>CM: get_impl(ConversationManager, server_config.conversation_manager_class).get_instance(...)
    A->>A: include routers, mount /mcp
    L->>L: mount SPAStaticFiles, add middleware, wrap in socketio.ASGIApp
    U->>A: lifespan startup
    A->>CM: async with conversation_manager (__aenter__)
    CM->>RT: get_runtime_cls(config.runtime).setup(config)
    Note over CM: Standalone also starts _cleanup_stale() task
    U-->>A: serve requests
    U->>A: lifespan shutdown
    A->>CM: __aexit__ → runtime_cls.teardown(config)
```

## Shared singletons (`openhands/server/shared.py`)

Routes and socket handlers import their shared state from `shared.py`. These objects are built once, at import time:

| Name | Built from | Notes |
|---|---|---|
| `config` | `load_openhands_config()` | Global `OpenHandsConfig` (see [Configuration System](3-Configuration-System.md)). |
| `server_config` | `load_server_config()` | Asserted to be a `ServerConfig`. |
| `file_store` | `get_file_store(file_store_type=config.file_store, file_store_path=..., file_store_web_hook_url=..., file_store_web_hook_headers=..., file_store_web_hook_batch=...)` | See [Storage](11-Storage.md). |
| `sio` | `socketio.AsyncServer(async_mode='asgi', cors_allowed_origins='*', client_manager=..., max_http_buffer_size=4*1024*1024)` | When `REDIS_HOST` is set, `client_manager` is `socketio.AsyncRedisManager(f'redis://{REDIS_HOST}', redis_options={'password': REDIS_PASSWORD})`. This lets several server processes share Socket.IO rooms. |
| `monitoring_listener` | `get_impl(MonitoringListener, server_config.monitoring_listener_class).get_instance(config)` | |
| `conversation_manager` | `get_impl(ConversationManager, server_config.conversation_manager_class).get_instance(sio, config, file_store, server_config, monitoring_listener)` | See [10.1](10.1-Conversation-Manager-and-Sessions.md). |
| `SettingsStoreImpl`, `SecretsStoreImpl`, `ConversationStoreImpl` | `get_impl(...)` of `server_config.settings_store_class`, `secret_store_class`, `conversation_store_class` | These are classes, not instances. Callers run `await XImpl.get_instance(config, user_id)` for each request or user. |

`get_impl(cls, impl_name)` in `openhands/utils/import_utils.py` imports a class from its fully qualified name and checks that it subclasses `cls`. When `impl_name` is `None`, it returns `cls` itself. Every server extension point below uses it.

## Server configuration (`openhands/server/config/server_config.py`)

`ServerConfig` implements the `ServerConfigInterface` ABC from `openhands/server/types.py`. `load_server_config()` reads the `OPENHANDS_CONFIG_CLS` env var and runs `get_impl(ServerConfig, config_cls)`, so a downstream app can replace the whole class. The [Enterprise SaaS Server](19-Enterprise-SaaS-Server.md) does this. The loader then calls `verify_config()`.

| Attribute | Default / source | Purpose |
|---|---|---|
| `config_cls` | env `OPENHANDS_CONFIG_CLS` | The OSS `verify_config()` raises if this is set on the base class. |
| `app_mode` | `AppMode.OSS` | `AppMode.OSS` or `AppMode.SAAS` (`types.py`). Controls whether the git router is mounted and how provider tokens are resolved. |
| `posthog_client_key` | hard-coded key | Sent to the frontend. |
| `github_client_id` | env `GITHUB_APP_CLIENT_ID` | |
| `enable_billing` | env `ENABLE_BILLING == 'true'` | Feature flag. |
| `hide_llm_settings` | env `HIDE_LLM_SETTINGS == 'true'` | Feature flag. |
| `settings_store_class` | `openhands.storage.settings.file_settings_store.FileSettingsStore` | |
| `secret_store_class` | `openhands.storage.secrets.file_secrets_store.FileSecretsStore` | |
| `conversation_store_class` | `openhands.storage.conversation.file_conversation_store.FileConversationStore` | |
| `conversation_manager_class` | env `CONVERSATION_MANAGER_CLASS`, else `...standalone_conversation_manager.StandaloneConversationManager` | |
| `monitoring_listener_class` | `openhands.server.monitoring.MonitoringListener` | |
| `user_auth_class` | `openhands.server.user_auth.default_user_auth.DefaultUserAuth` | See [10.3](10.3-Authentication-Settings-and-Secrets.md). |

`get_config()` returns `{'APP_MODE', 'GITHUB_CLIENT_ID', 'POSTHOG_CLIENT_KEY', 'FEATURE_FLAGS': {'ENABLE_BILLING', 'HIDE_LLM_SETTINGS'}}` to the frontend through `GET /api/options/config` (`routes/public.py`).

## Middleware (`openhands/server/middleware.py`)

```mermaid
flowchart LR
    REQ["HTTP request"] --> RL["RateLimitMiddleware"]
    RL --> CC["CacheControlMiddleware"]
    CC --> CORS["LocalhostCORSMiddleware"]
    CORS --> ROUTE["FastAPI router / static files"]
    RL -- "over 2x limit" --> R429["429 Too many requests (Retry-After: 1)"]
```

Starlette runs the middleware added last first, so `RateLimitMiddleware` (added last in `listen.py`) is the outermost layer.

| Class | Behaviour |
|---|---|
| `LocalhostCORSMiddleware(CORSMiddleware)` | Reads its allow-list from `PERMITTED_CORS_ORIGINS`, a comma-separated env var. If the list is empty and no regex is set, any origin whose hostname is `localhost` or `127.0.0.1` is allowed on any port. Uses `allow_credentials=True`, `allow_methods=['*']`, `allow_headers=['*']`. |
| `CacheControlMiddleware(BaseHTTPMiddleware)` | Paths under `/assets` get `Cache-Control: public, max-age=2592000, immutable` (their file names are fingerprinted). All other paths get `no-cache, no-store, must-revalidate, max-age=0`, `Pragma: no-cache` and `Expires: 0`. |
| `InMemoryRateLimiter` | Keeps a sliding window of request timestamps for each `request.client.host`. With `requests=10, seconds=1, sleep_seconds=1` (the values `listen.py` passes), a client gets this treatment within one second: requests 1–10 pass, requests 11–20 are delayed by `sleep_seconds` and then allowed, and anything beyond 20 is rejected. |
| `RateLimitMiddleware` | Applies the limiter to every path except `/assets`. Returns `429 {'message': 'Too many requests'}` when the limiter says no. |

Two more pieces support requests:

- **`openhands/server/static.py`**: `SPAStaticFiles` falls back to `index.html` for any path it cannot find, which gives client-side routing.
- **`openhands/server/dependencies.py`**: `get_dependencies()` returns `[Depends(check_session_api_key)]` when the `SESSION_API_KEY` env var is set. `check_session_api_key` compares the `X-Session-API-Key` header with that value and raises 401 on a mismatch. Most routers are built with `dependencies=get_dependencies()`. Nested runtimes rely on this: each nested OpenHands server inside a sandbox container is started with its own `SESSION_API_KEY` (see [10.1](10.1-Conversation-Manager-and-Sessions.md#dockernestedconversationmanager)).

## Real-time channel (`openhands/server/listen_socket.py`)

The Socket.IO handlers are thin. They delegate to `conversation_manager`:

| Event | Direction | Handler behaviour |
|---|---|---|
| `connect` | client → server | Parses the query string: `conversation_id` (required), `latest_event_id` (default `-1`), `providers_set` (comma-separated `ProviderType` values) and `session_api_key`. When `SESSION_API_KEY` is set, a missing or different key is refused. Calls `create_conversation_validator().validate(conversation_id, cookies, authorization)` to get the `user_id`. **Replays** stored events with `id > latest_event_id` from an `EventStore` through `AsyncEventStoreWrapper`. It skips `NullAction`, `NullObservation` and `RecallAction`, and sends the most recent `AgentStateChangedObservation` last. It then builds `ConversationInitData` with `setup_init_conversation_settings()` and calls `conversation_manager.join_conversation(...)`. |
| `oh_user_action` | client → server | `conversation_manager.send_to_event_stream(connection_id, data)` |
| `oh_action` | client → server | Legacy alias of `oh_user_action` |
| `disconnect` | client → server | `conversation_manager.disconnect_from_session(connection_id)` |
| `oh_event` | server → client | Emitted by `WebSession` (and by the manager for status/title updates) to the room `ROOM_KEY = 'room:{sid}'` (`constants.py`) |

If `connect` raises `ConnectionRefusedError`, the handler schedules `sio.disconnect(connection_id)` and re-raises the error. The full protocol is in [REST API and WebSocket Routes](10.2-REST-API-and-WebSocket-Routes.md). The client side is in [Frontend State API and WebSocket Client](16.1-Frontend-State-API-and-WebSocket-Client.md).

## REST surface (summary)

| Router module | Prefix | Main use |
|---|---|---|
| `routes/public.py` | `/api/options` | `models`, `agents`, `security-analyzers`, `config` |
| `routes/manage_conversations.py` | `/api` | Create, list, get, delete, `start`, `stop` and patch conversations, plus `remember-prompt` and microagent management |
| `routes/conversation.py` | `/api/conversations/{conversation_id}` | `config`, `vscode-url`, `web-hosts`, `events` (GET/POST), `microagents` |
| `routes/files.py` | conversation-scoped | List, select and upload workspace files |
| `routes/settings.py`, `routes/secrets.py` | `/api` | User settings, provider tokens, custom secrets |
| `routes/git.py` | `/api/user` | Repositories, branches, installations, suggested tasks (OSS only) |
| `routes/security.py`, `routes/feedback.py`, `routes/trajectory.py` | conversation-scoped | Security analyzer proxy, feedback, trajectory export |
| `routes/mcp.py` | `/mcp` | `FastMCP('mcp', stateless_http=True, ...)` tool server |
| `routes/health.py` | none | `/alive`, `/health`, `/server_info` |

Endpoint details are in [10.2](10.2-REST-API-and-WebSocket-Routes.md).

Conversation-scoped routes get a live `ServerConversation` through the `get_conversation` dependency in `openhands/server/utils.py`. That dependency calls `conversation_manager.attach_to_conversation(conversation_id, user_id)`, yields the result (404 if it is `None`) and always calls `detach_from_conversation` in a `finally` block.

The same file also provides:

- `validate_conversation_id()`, which rejects IDs over 100 characters and IDs containing `..`, `/`, `\`, NUL or control characters;
- `get_conversation_store()`, which caches the store on `request.state`;
- `generate_unique_conversation_id()`;
- `get_conversation_metadata()`.

## Conversation creation service (`openhands/server/services/conversation_service.py`)

The REST layer and the conversation manager share these helpers:

| Function | Role |
|---|---|
| `initialize_conversation(user_id, conversation_id, selected_repository, selected_branch, conversation_trigger, git_provider)` | Creates and saves `ConversationMetadata` with a default title if the conversation does not exist yet. Otherwise returns the stored metadata. |
| `start_conversation(...)` | Loads user `Settings` through `SettingsStoreImpl`. Raises `MissingSettingsError` when there are no settings, and `LLMAuthenticationError` when `llm_api_key` is empty (unless the model starts with `bedrock/`). Builds `ConversationInitData` and applies `ExperimentManagerImpl.run_conversation_variant_test`. Wraps the first message in a `MessageAction` and calls `conversation_manager.maybe_start_agent_loop(...)`. |
| `create_new_conversation(...)` | `initialize_conversation` followed by `start_conversation`. `POST /api/conversations` uses this. |
| `setup_init_conversation_settings(user_id, conversation_id, providers_set)` | Builds `ConversationInitData` when a conversation is resumed (socket `connect`, `POST .../start`). Outside `AppMode.SAAS`, provider tokens come from the stored `UserSecrets`. In SaaS mode, a token scaffold with `token=None` is built for each provider in `providers_set`. |

`services/conversation_stats.py` defines `ConversationStats`. It stores LLM `Metrics` for each conversation, keyed by `service_id`, as base64-encoded pickle at `get_conversation_stats_filename(...)`. It is described in [10.1](10.1-Conversation-Manager-and-Sessions.md#conversationstats) and [Function Calling Retries and Metrics](7.1-Function-Calling-Retries-and-Metrics.md).

## Monitoring (`openhands/server/monitoring.py`)

`MonitoringListener` is a no-op base class. Its hooks are `on_session_event(event)`, `on_agent_session_start(success, duration)` and `on_create_conversation()`, plus the classmethod factory `get_instance(config)`. Subclasses should not raise or block. To swap one in, set `server_config.monitoring_listener_class`; the enterprise config points it at `server.saas_monitoring_listener.SaaSMonitoringListener`.

`StandaloneConversationManager` stores the listener, but at this commit nothing under `openhands/` calls the hooks. Only enterprise code uses them.

## Other server modules

| Path | Contents |
|---|---|
| `openhands/server/types.py` | `AppMode`, `ServerConfigInterface`, `SessionMiddlewareInterface`, `MissingSettingsError`, `LLMAuthenticationError` |
| `openhands/server/file_config.py` | Upload limits from `config.file_uploads_max_file_size_mb`, `file_uploads_restrict_file_types` and `file_uploads_allowed_extensions`; `sanitize_filename`, `is_extension_allowed`, `get_unique_filename` |
| `openhands/server/settings.py` | Pydantic request/response models: `POSTProviderModel`, `POSTCustomSecrets`, `GETSettingsModel`, `GETCustomSecrets`, `CustomSecretModel` |
| `openhands/server/data_models/` | `AgentLoopInfo`, `ConversationInfo`, `ConversationInfoResultSet`, feedback models |
| `openhands/server/user_auth/` | `UserAuth` ABC, `DefaultUserAuth`, and FastAPI dependency helpers (`get_user_id`, `get_provider_tokens`, `get_user_settings`, ...) |
| `openhands/server/session/` | `WebSession` (alias `Session`), `AgentSession`, `ServerConversation`, `ConversationInitData` |
| `openhands/server/conversation_manager/` | `ConversationManager` ABC, `StandaloneConversationManager`, `DockerNestedConversationManager` |

## Configuration and environment variables used by the server

| Variable / key | Read in | Effect |
|---|---|---|
| `port` | `__main__.py`, `OpenHandsConfig.mcp_host` | Listen port (default 3000) |
| `DEBUG` | `__main__.py` | uvicorn log level `debug` |
| `SERVE_FRONTEND` | `listen.py` | Mount `./frontend/build` at `/` (default `true`) |
| `PERMITTED_CORS_ORIGINS` | `middleware.py` | Explicit CORS allow-list |
| `REDIS_HOST`, `REDIS_PASSWORD` | `shared.py` | Socket.IO Redis client manager |
| `SESSION_API_KEY` | `dependencies.py`, `listen_socket.py` | Requires `X-Session-API-Key` on HTTP and `session_api_key` on Socket.IO |
| `OPENHANDS_CONFIG_CLS` | `server_config.py` | Replacement `ServerConfig` class |
| `CONVERSATION_MANAGER_CLASS` | `server_config.py` | Replacement `ConversationManager` |
| `OPENHANDS_CONVERSATION_VALIDATOR_CLS` | `storage/conversation/conversation_validator.py` | Replacement socket-connect validator |
| `GITHUB_APP_CLIENT_ID`, `ENABLE_BILLING`, `HIDE_LLM_SETTINGS` | `server_config.py` | Frontend config and feature flags |
| `ALLOW_SET_CONVERSATION_ID` | `routes/manage_conversations.py` | Lets clients pick the conversation ID (nested runtimes use this) |
| `config.max_concurrent_conversations` (default 3) | conversation managers | Agent loops allowed per user before the oldest is closed |
| `config.sandbox.close_delay` (default 3600 s) | `StandaloneConversationManager._cleanup_stale` | How long an idle loop with no connections is kept |
| `config.conversation_max_age_seconds` (default 864000) | `routes/manage_conversations.py` | Filters old conversations out of listings |
| `config.file_store*` | `shared.py` | Storage backend |

## Extension points

```mermaid
classDiagram
    class ServerConfigInterface {
        <<abstract>>
        +verify_config()
        +get_config() dict
    }
    class ServerConfig
    class ConversationManager {
        <<abstract>>
        +get_instance(sio, config, file_store, server_config, monitoring_listener)
        +maybe_start_agent_loop()
        +join_conversation()
        +close_session()
    }
    class MonitoringListener {
        +on_session_event(event)
        +on_agent_session_start(success, duration)
        +on_create_conversation()
    }
    class UserAuth {
        <<abstract>>
        +get_user_id()
        +get_provider_tokens()
        +get_instance(request)
    }
    class ConversationValidator {
        +validate(conversation_id, cookies_str, authorization_header)
    }
    ServerConfigInterface <|-- ServerConfig
    ServerConfig ..> ConversationManager : conversation_manager_class
    ServerConfig ..> MonitoringListener : monitoring_listener_class
    ServerConfig ..> UserAuth : user_auth_class
    ConversationManager <|-- StandaloneConversationManager
    ConversationManager <|-- DockerNestedConversationManager
```

| Extension point | How to replace it |
|---|---|
| `ServerConfig` | `OPENHANDS_CONFIG_CLS=<module.Class>` |
| `ConversationManager` | `server_config.conversation_manager_class` or `CONVERSATION_MANAGER_CLASS`. Enterprise ships `ClusteredConversationManager`, `SaasNestedConversationManager` and `LegacyConversationManager` (`enterprise/server/`). |
| `MonitoringListener` | `server_config.monitoring_listener_class` |
| `UserAuth` | `server_config.user_auth_class` |
| Settings, secrets and conversation stores | `server_config.settings_store_class`, `secret_store_class`, `conversation_store_class` (see [Storage](11-Storage.md)) |
| `ConversationValidator` | `OPENHANDS_CONVERSATION_VALIDATOR_CLS` |
| Experiments | `ExperimentManagerImpl.run_config_variant_test` / `run_conversation_variant_test`, called from `WebSession.__init__` and `conversation_service.py` |

All server extension points are collected in [Extension Points](20-Extension-Points.md).

## Key source files

| File | Key symbols |
|---|---|
| `openhands/server/__main__.py` | `main()` |
| `openhands/server/app.py` | `app`, `combine_lifespans`, `_lifespan`, `authentication_error_handler` |
| `openhands/server/listen.py` | ASGI `app` (`socketio.ASGIApp`), middleware registration, SPA mount |
| `openhands/server/listen_socket.py` | `connect`, `oh_user_action`, `oh_action`, `disconnect`, `_invalid_session_api_key` |
| `openhands/server/shared.py` | `config`, `server_config`, `file_store`, `sio`, `conversation_manager`, `monitoring_listener`, `*StoreImpl` |
| `openhands/server/config/server_config.py` | `ServerConfig`, `load_server_config` |
| `openhands/server/middleware.py` | `LocalhostCORSMiddleware`, `CacheControlMiddleware`, `InMemoryRateLimiter`, `RateLimitMiddleware` |
| `openhands/server/dependencies.py` | `check_session_api_key`, `get_dependencies` |
| `openhands/server/monitoring.py` | `MonitoringListener` |
| `openhands/server/services/conversation_service.py` | `create_new_conversation`, `start_conversation`, `setup_init_conversation_settings` |
| `openhands/server/utils.py` | `get_conversation`, `validate_conversation_id`, `get_conversation_store` |
| `openhands/server/conversation_manager/*.py` | See [10.1](10.1-Conversation-Manager-and-Sessions.md) |
