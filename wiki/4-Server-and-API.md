4-Server & API
# Server & API

`openhands/server/` is the FastAPI + Socket.IO backend behind the web GUI. It creates conversations, runs agent loops (`AgentSession`), streams events to browsers, stores settings/secrets, and exposes REST endpoints for files, git, trajectories and options.

## Architecture

```mermaid
graph TB
    Browser["React frontend"] -->|"REST /api/*"| FastAPI
    Browser <-->|"Socket.IO (oh_user_action / oh_event)"| SIO["socketio.AsyncServer"]
    subgraph Server["openhands.server.listen:app"]
        FastAPI["FastAPI app (app.py)"] --> Routes["routes/*"]
        SIO --> LS["listen_socket.py"]
        Routes --> CM["ConversationManager"]
        LS --> CM
        CM --> Sess["Session (per conversation)"]
        Sess --> AS["AgentSession"]
        AS --> Ctl["AgentController"]
        AS --> RT["Runtime"]
        AS --> Mem["Memory"]
        Routes --> Stores["SettingsStore / SecretsStore / ConversationStore"]
        Routes --> UA["UserAuth"]
    end
    Stores --> FS["FileStore"]
    AS --> ES["EventStream"] --> FS
    RT --> Sandbox["Sandbox container"]
```

## Shared singletons (`shared.py`)

At import time the server loads `OpenHandsConfig` (`load_openhands_config()`), `ServerConfig` (`load_server_config()`), the `FileStore` (`get_file_store(config.file_store, ...)`), and a `socketio.AsyncServer` (with `AsyncRedisManager` when `REDIS_HOST` is set, 4 MB buffer). It then resolves pluggable classes with `get_impl()`:

| ServerConfig attribute | Default implementation |
| --- | --- |
| `conversation_manager_class` (env `CONVERSATION_MANAGER_CLASS`) | `StandaloneConversationManager` |
| `settings_store_class` | `FileSettingsStore` |
| `secret_store_class` | `FileSecretsStore` |
| `conversation_store_class` | `FileConversationStore` |
| `monitoring_listener_class` | `MonitoringListener` |
| `user_auth_class` | `DefaultUserAuth` |

`ServerConfig` also carries `app_mode` (`AppMode.OSS` or `SAAS`), `enable_billing`, `hide_llm_settings`, `github_client_id`, and `OPENHANDS_CONFIG_CLS` to substitute the whole server config class. These are the main extension points used by the enterprise server ([6.4](6.4-Enterprise-SaaS-Server.md)).

## Subpages

- [App Setup, Middleware & Routes](4.1-App-Setup-Middleware-and-Routes.md)
- [Sessions & Conversation Management](4.2-Sessions-and-Conversation-Management.md)
- [WebSocket Event Channel](4.3-WebSocket-Event-Channel.md)
- [Settings, Secrets & User Auth](4.4-Settings-Secrets-and-User-Auth.md)
- [Storage Layer](4.5-Storage-Layer.md)
