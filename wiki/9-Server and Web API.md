9-Server and Web API
# Server and Web API

Package: `openhands/server/`

The server hosts the web application: a REST API built with FastAPI, a real-time event channel built with python-socketio, the static frontend build, and an MCP endpoint. It manages many concurrent conversations through a pluggable `ConversationManager`.

## Application assembly

```mermaid
flowchart TB
    L["listen.py: app = socketio.ASGIApp(sio, other_asgi_app=base_app)"]
    L --> SIO["listen_socket.py: sio events (connect, oh_user_action, disconnect)"]
    L --> BA["app.py: FastAPI base_app"]
    BA --> MW["Middleware: LocalhostCORS, CacheControl, RateLimit (10 req/s)"]
    BA --> R1["routes/manage_conversations"]
    BA --> R2["routes/conversation"]
    BA --> R3["routes/files"]
    BA --> R4["routes/settings, routes/secrets"]
    BA --> R5["routes/git (OSS mode only)"]
    BA --> R6["routes/public, feedback, security, trajectory, health"]
    BA --> MCP["/mcp: FastMCP server (routes/mcp.py)"]
    BA --> SPA["/ : SPAStaticFiles(frontend/build) if SERVE_FRONTEND"]
    SH["shared.py: config, server_config, file_store, sio, conversation_manager, *StoreImpl"] -.-> BA
    SH -.-> SIO
```

`server/shared.py` creates process-wide singletons when it is imported:
- `config = load_openhands_config()` and `server_config = load_server_config()` (class chosen via `OPENHANDS_CONFIG_CLS`);
- `file_store = get_file_store(...)`;
- `sio = socketio.AsyncServer(...)`, which uses `AsyncRedisManager` when `REDIS_HOST` is set, so it can scale across processes;
- `MonitoringListenerImpl`, `ConversationManagerImpl`, `SettingsStoreImpl`, `SecretsStoreImpl`, and `ConversationStoreImpl`, each resolved via `get_impl()` from class-path strings in `ServerConfig`.

The `app.py` lifespan enters `async with conversation_manager` (which starts its cleanup tasks) and the MCP app's lifespan.

## Authentication and authorization

- **Session API key**: if `SESSION_API_KEY` is set, every router gets a dependency (`dependencies.py:check_session_api_key`) that requires the `X-Session-API-Key` header, and Socket.IO connections must pass `session_api_key` in the query string. Nested and sandboxed deployments use this.
- **UserAuth** (`user_auth/user_auth.py`): an abstract per-request class that supplies `get_user_id`, `get_user_email`, `get_access_token`, `get_provider_tokens`, `get_user_settings_store`, `get_secrets_store`, and `get_auth_type`. The OSS `DefaultUserAuth` is single-user: `user_id = None`, with settings and secrets read from the file stores. The class is configured via `ServerConfig.user_auth_class`.
- **Conversation validation**: on socket connect, `create_conversation_validator().validate(conversation_id, cookies, authorization)` returns the `user_id` allowed to join.

## REST API

All routes are prefixed with `/api` unless noted.

### Conversations (`routes/manage_conversations.py`)
| Method | Path | Description |
|--------|------|-------------|
| POST | `/conversations` | Create a conversation (`InitSessionRequest`: repository, git_provider, selected_branch, initial_user_msg, image_urls, replay_json, suggested_task, create_microagent, conversation_instructions, mcp_config) and start its agent loop |
| GET | `/conversations` | Search/paginate conversations (with status and runtime info) |
| GET / PATCH / DELETE | `/conversations/{id}` | Get, rename, or delete (also deletes the runtime) |
| POST | `/conversations/{id}/start`, `/stop` | Start or stop an agent loop |
| GET | `/conversations/{id}/remember-prompt` | Generate a microagent "remember" prompt from events with the LLM |
| POST | `/conversations/{id}/exp-config` | Store experiment overrides |
| GET | `/microagent-management/conversations` | Conversations created by microagent management |

### Per-conversation (`/api/conversations/{conversation_id}/...`)
| Router | Endpoints |
|--------|-----------|
| `conversation.py` | `GET /config` (runtime ID / session ID), `GET /vscode-url`, `GET /web-hosts`, `GET /events` (search with filters), `POST /events` (inject an event), `GET /microagents` |
| `files.py` | `GET /list-files`, `GET /select-file`, `GET /zip-directory`, `GET /git/changes`, `GET /git/diff`, `POST /upload-files` |
| `trajectory.py` | `GET /trajectory`: full event trajectory |
| `feedback.py` | `POST /submit-feedback` |
| `security.py` | `/security/{path}`: forwards to the security analyzer's `handle_api_request` |

### User, settings, and secrets
| Router | Endpoints |
|--------|-----------|
| `settings.py` | `GET/POST /settings`, `POST /reset-settings` |
| `secrets.py` | `POST /add-git-providers`, `POST /unset-provider-tokens`, `GET/POST /secrets`, `PUT/DELETE /secrets/{id}` |
| `git.py` (`/api/user`) | `/installations`, `/repositories`, `/info`, `/search/repositories`, `/search/branches`, `/suggested-tasks`, `/repository/branches`, `/repository/{repo}/microagents`, `/repository/{repo}/microagents/content` |
| `public.py` (`/api/options`) | `/models`, `/agents`, `/security-analyzers`, `/config` |
| `health.py` (no prefix) | `/alive`, `/health`, `/server_info` |

### MCP endpoint (`/mcp/mcp`)
`routes/mcp.py` defines a FastMCP server with the tools `create_pr`, `create_mr` (GitLab), and `create_bitbucket_pr`. These open pull requests with the user's provider token and record the PR number in the conversation metadata. By default the agent is connected to this server as an SHTTP MCP server (see [12-MCP Integration](12-MCP%20Integration.md)).

## Socket.IO protocol

```mermaid
sequenceDiagram
    participant B as Browser
    participant S as sio (listen_socket.py)
    participant ST as EventStore
    participant CM as ConversationManager
    B->>S: connect ?conversation_id&latest_event_id&providers_set[&session_api_key]
    S->>S: validate session key + conversation access -> user_id
    S->>ST: replay events with id > latest_event_id
    S-->>B: oh_event (history, AgentStateChanged sent last)
    S->>CM: join_conversation(sid, connection_id, settings, user_id)
    loop live
        B->>S: oh_user_action {action, args}
        S->>CM: send_to_event_stream(connection_id, data)
        CM-->>B: oh_event (via WebSession.send -> sio.emit to room)
    end
    B->>S: disconnect
    S->>CM: disconnect_from_session(connection_id)
```

`oh_event` payloads are `event_to_dict` JSON (see [5-Event System](5-Event%20System.md)), or status messages such as `{status_update: true, type: info|error, id, message}`. The legacy `oh_action` event is still accepted.

## Server configuration (`server/config/server_config.py`)

| Attribute | Default | Env override |
|-----------|---------|--------------|
| `app_mode` | `AppMode.OSS` | (SaaS subclass) |
| `conversation_manager_class` | `...StandaloneConversationManager` | `CONVERSATION_MANAGER_CLASS` |
| `settings_store_class` | `FileSettingsStore` | — |
| `secret_store_class` | `FileSecretsStore` | — |
| `conversation_store_class` | `FileConversationStore` | — |
| `user_auth_class` | `DefaultUserAuth` | — |
| `monitoring_listener_class` | `MonitoringListener` | — |
| `github_client_id`, `enable_billing`, `hide_llm_settings` | — | `GITHUB_APP_CLIENT_ID`, `ENABLE_BILLING`, `HIDE_LLM_SETTINGS` |

`get_config()` is served at `/api/options/config` so the frontend can adapt (for example to show billing or hide LLM settings).

See [9.1-Conversation Management and Sessions](9.1-Conversation%20Management%20and%20Sessions.md) for the conversation lifecycle.
