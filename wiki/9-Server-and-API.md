9-Server and API
# Server and API

The web backend is a FastAPI app (`openhands/server/app.py`) wrapped with Socket.IO and static file serving in `openhands/server/listen.py` (`base_app` + `socketio.ASGIApp`), started by `python -m openhands.server` / `uvicorn openhands.server.listen:app` (port 3000 by default; `make run` uses 3000 backend + 3001 frontend in dev). Docs: `docs/usage/architecture/backend.mdx`, `docs/usage/how-to/gui-mode.mdx`, `docs/usage/how-to/websocket-connection.mdx`.

## Composition

```mermaid
flowchart TB
    subgraph listen["openhands/server/listen.py"]
        MW["LocalhostCORSMiddleware, CacheControlMiddleware, RateLimitMiddleware"]
        SIO["socketio.AsyncServer (listen_socket.py)"]
        SPA["SPAStaticFiles: frontend/build"]
    end
    subgraph app["openhands/server/app.py (FastAPI)"]
        R["routers: public, files, security, feedback, conversation, manage_conversations, settings, secrets, git, trajectory, health"]
        MCP["/mcp (FastMCP http_app)"]
    end
    SC["ServerConfig (OPENHANDS_CONFIG_CLS)"] --> SH["shared.py singletons: config, file_store, sio, conversation_manager, stores"]
    SH --> app
    SH --> SIO
    SIO --> CMG["ConversationManager"]
    R --> CMG
    CMG --> SES["Session / AgentSession"]
```

`openhands/server/shared.py` builds process-wide singletons: `config = load_openhands_config()`, `server_config = load_server_config()`, `file_store = get_file_store(...)`, `sio`, `conversation_manager` (class from `server_config.conversation_manager_class`), `monitoring_listener`, and the store classes. `openhands/server/dependencies.py` adds an `X-Session-API-Key` check when `SESSION_API_KEY` is set (used for nested servers).

## ServerConfig extension points

`ServerConfig` (`openhands/server/config/server_config.py`), replaced via `OPENHANDS_CONFIG_CLS` (the SaaS uses `SaaSServerConfig`):

| Attribute | Default |
|---|---|
| `app_mode` | `AppMode.OSS` (`oss` / `saas`) |
| `settings_store_class` | `openhands.storage.settings.file_settings_store.FileSettingsStore` |
| `secret_store_class` | `openhands.storage.secrets.file_secrets_store.FileSecretsStore` |
| `conversation_store_class` | `openhands.storage.conversation.file_conversation_store.FileConversationStore` |
| `conversation_manager_class` | `openhands.server.conversation_manager.standalone_conversation_manager.StandaloneConversationManager` (env `CONVERSATION_MANAGER_CLASS`) |
| `monitoring_listener_class` | `openhands.server.monitoring.MonitoringListener` |
| `user_auth_class` | `openhands.server.user_auth.default_user_auth.DefaultUserAuth` |
| `posthog_client_key`, `github_client_id`, `enable_billing`, `hide_llm_settings` | analytics / UI flags (env `GITHUB_APP_CLIENT_ID`, `ENABLE_BILLING`, `HIDE_LLM_SETTINGS`) |

`get_config()` is returned by `GET /api/options/config` so the frontend knows the app mode and feature flags. `UserAuth` (`openhands/server/user_auth/user_auth.py`) exposes `get_user_id`, `get_provider_tokens`, `get_user_settings_store`, `get_secrets_store`, etc.; `DefaultUserAuth` is single-user with no login.

## REST API

| Prefix | File | Endpoints |
|---|---|---|
| `/api/options` | `routes/public.py` | `GET /models`, `/agents`, `/security-analyzers`, `/config` |
| `/api` | `routes/manage_conversations.py` | `POST/GET /conversations`, `GET/PATCH/DELETE /conversations/{id}`, `POST /conversations/{id}/start`, `/stop`, `GET /conversations/{id}/remember-prompt`, `POST /conversations/{id}/exp-config`, `GET /microagent-management/conversations` |
| `/api/conversations/{id}` | `routes/conversation.py` | `GET /config`, `/vscode-url`, `/web-hosts`, `GET/POST /events`, `GET /microagents` |
| `/api/conversations/{id}` | `routes/files.py` | `GET /list-files`, `/select-file`, `/zip-directory`, `/git/changes`, `/git/diff`, `POST /upload-files` |
| `/api/conversations/{id}` | `routes/security.py`, `feedback.py`, `trajectory.py` | `/security/{path}` (proxy to analyzer `handle_api_request`), `POST /submit-feedback`, `GET /trajectory` |
| `/api` | `routes/settings.py` | `GET/POST /settings`, `POST /reset-settings` |
| `/api` | `routes/secrets.py` | `POST /add-git-providers`, `POST /unset-provider-tokens`, `GET/POST /secrets`, `PUT/DELETE /secrets/{id}` |
| `/api/user` | `routes/git.py` | `/installations`, `/repositories`, `/info`, `/search/repositories`, `/search/branches`, `/suggested-tasks`, `/repository/branches`, `/repository/{name}/microagents`, `/repository/{name}/microagents/content` |
| – | `routes/health.py` | `/alive`, `/health`, `/server_info` |
| `/mcp` | `routes/mcp.py` | Built-in MCP server (see [7-Model Context Protocol]) |

## WebSocket protocol

Clients connect with Socket.IO (`docs/usage/how-to/websocket-connection.mdx`) using query parameters `conversation_id`, `latest_event_id` (replay events after this id; `-1` for all) and optional `providers_set`. `connect()` in `openhands/server/listen_socket.py` authenticates the user, replays stored events as `oh_event` messages, then calls `conversation_manager.join_conversation`. Client events: `oh_user_action` (and legacy `oh_action`) carry serialized actions such as `{"action": "message", "args": {"content": "..."}}`; the server pushes every new event as `oh_event`. `disconnect` detaches the connection.

Subpages:
- [9.1-Sessions and Conversation Management]
- [9.2-Storage]
- [9.3-Frontend]
