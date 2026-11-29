12-Server
# Server

`openhands/server/` is the backend for the web GUI and API clients. It is a **FastAPI** app wrapped in a **python-socketio** ASGI app.

## Entry points

| Module | Role |
|--------|------|
| `server/app.py` | Builds the FastAPI `app`: lifespan (enters the `ConversationManager` and the MCP app lifespans), mounts the FastMCP server at `/mcp`, registers routers, maps `AuthenticationError` to 401 |
| `server/listen.py` | Final ASGI app: mounts `frontend/build` as an SPA (`SPAStaticFiles`, if `SERVE_FRONTEND`), adds `LocalhostCORSMiddleware`, `CacheControlMiddleware` and `RateLimitMiddleware`, then wraps everything in `socketio.ASGIApp(sio, other_asgi_app=app)` |
| `server/__main__.py` | `python -m openhands.server` → uvicorn on port 3000 |
| `server/listen_socket.py` | Socket.IO handlers: `connect`, `oh_user_action` (and the older `oh_action`), `disconnect` |
| `server/shared.py` | Process-wide singletons: `config`, `server_config`, `file_store`, `sio` (with a Redis manager if `REDIS_HOST` is set), `monitoring_listener`, `conversation_manager`, and the `SettingsStoreImpl` / `SecretsStoreImpl` / `ConversationStoreImpl` classes |

Run it with:

```bash
uvicorn openhands.server.listen:app --host 0.0.0.0 --port 3000
```

or `make run`, which starts the backend and the Vite dev server together.

## Structure

```mermaid
flowchart TB
    subgraph ASGI["socketio.ASGIApp"]
        SIO[Socket.IO<br/>listen_socket.py]
        subgraph FastAPI
            MW[Middleware: CORS, cache control, rate limit]
            R1["routes/public.py<br/>/api/options/*"]
            R2[routes/manage_conversations.py<br/>/api/conversations]
            R3["routes/conversation.py, files.py,<br/>trajectory.py, security.py, feedback.py<br/>/api/conversations/{id}/*"]
            R4[routes/settings.py, secrets.py<br/>/api/settings, /api/secrets, ...]
            R5["routes/git.py<br/>/api/user/* (OSS mode)"]
            R6["routes/health.py<br/>/alive /health /server_info"]
            MCP["/mcp FastMCP server"]
            SPA[SPA static files]
        end
    end
    SIO --> CM[ConversationManager]
    R2 --> SVC[services/conversation_service.py]
    SVC --> CM
    R3 --> CM
    CM --> WS[WebSession] --> AS[AgentSession]
    R4 --> STORES[SettingsStore / SecretsStore]
    R2 --> CSTORE[ConversationStore]
    R5 --> PH[ProviderHandler]
```

## Key concepts

| Concept | Class | Description |
|---------|-------|-------------|
| Conversation manager | `ConversationManager` (abstract), `StandaloneConversationManager` (default), `DockerNestedConversationManager` | Owns all running agent loops and Socket.IO connections in this server process |
| Web session | `WebSession` (`session/session.py`, alias `Session`) | One per running conversation. Bridges the `EventStream` and Socket.IO, and builds the agent from settings |
| Agent session | `AgentSession` (`session/agent_session.py`) | Owns the `EventStream`, `Runtime`, `Memory` and `AgentController` of a conversation |
| Server conversation | `ServerConversation` (`session/conversation.py`) | Lightweight handle used by REST routes to reach a conversation's event stream and runtime (attaching to an existing runtime if one is running) |
| Conversation init data | `ConversationInitData(Settings)` | Settings plus Git provider tokens, selected repository and branch, custom secrets, conversation instructions |
| Agent loop info | `AgentLoopInfo` | `conversation_id`, `url`, `session_api_key`, `event_store`, `status`, `runtime_status` returned to API clients |
| Server config | `ServerConfig` | App mode (`oss` / `saas`), feature flags, and class names of pluggable services |
| Monitoring | `MonitoringListener` | Hooks: `on_session_event`, `on_agent_session_start`, `on_create_conversation` |

## Application modes

`ServerConfig.app_mode` is `AppMode.OSS` by default. In `SAAS` mode (enterprise) the Git routes in `routes/git.py` are replaced by enterprise versions, authentication changes, and some MCP behavior differs. `GET /api/options/config` returns `server_config.get_config()` (`APP_MODE`, `GITHUB_CLIENT_ID`, `POSTHOG_CLIENT_KEY`, `FEATURE_FLAGS`), which the frontend uses to adapt the UI.

## Sub-pages

* [Conversation Managers and Sessions](12.1-Conversation-Managers-and-Sessions.md)
* [HTTP and WebSocket API](12.2-HTTP-and-WebSocket-API.md)
* [Authentication and User Data](12.3-Authentication-and-User-Data.md)
