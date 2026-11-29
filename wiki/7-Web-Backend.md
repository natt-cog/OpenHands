7-Web Backend
# Web Backend

[listen.py](../openhands/server/listen.py) wraps the [FastAPI application](../openhands/server/app.py) with Socket.IO and optionally serves the built SPA. HTTP handles management and resource requests; Socket.IO carries conversation actions and observations. [shared.py](../openhands/server/shared.py) constructs configured services and an optional Redis-backed Socket.IO manager.

## HTTP surface

[Routes](../openhands/server/routes) cover conversation creation and management, workspace files, settings, secrets, repository operations, security, feedback, and trajectory export. The base app also mounts its MCP service. Follow `app.py` for app-mode gates rather than assuming every path is enabled in every deployment.

## Auth and lifecycle

[UserAuth](../openhands/server/user_auth/user_auth.py) supplies identity, settings and provider context; [DefaultUserAuth](../openhands/server/user_auth/default_user_auth.py) implements the base behavior. Conversation validation also happens at socket connection. Startup and shutdown coordinate conversation management and mounted subsystems through the FastAPI lifespan.

- [Conversation Management](7.1-Conversation-Management.md)
- [Socket Transport](7.2-Socket-Transport.md)
- [Persistence](7.3-Persistence.md)

## Application wiring

```mermaid
flowchart TD
    U["Browser or API client"] --> A["Socket.IO ASGI wrapper"]
    A --> H["FastAPI routes and middleware"]
    A --> S["Socket handlers"]
    H --> M["ConversationManager"]
    S --> M
    M --> W["WebSession and AgentSession"]
    H --> T["Typed stores and runtime resources"]
    H --> C["Mounted frontend and MCP surfaces"]
```

`listen.py` adds local CORS, cache-control and rate-limiting middleware around the application. [app.py](../openhands/server/app.py) installs route groups, a health surface and a combined lifespan for managed components. [shared.py](../openhands/server/shared.py) resolves replacement service classes and constructs the common store and socket server. Authentication failures and invalid input are handled at request boundaries; runtime failures can arrive asynchronously after an HTTP request successfully started a conversation.

| Key | Default | Effect |
| --- | --- | --- |
| `SERVE_FRONTEND` | `true` | `listen.py` mounts the built SPA when enabled. |
| `REDIS_HOST` | Unset | `shared.py` optionally configures a Socket.IO Redis client manager. |
| `CONVERSATION_MANAGER_CLASS` | Standalone manager | [ServerConfig](../openhands/server/config/server_config.py) can select a different hosting implementation. |
| `core.max_concurrent_conversations` | `3` | Configures per-user concurrent agent loop limits; see [OpenHandsConfig](../openhands/core/config/openhands_config.py) and [config.template.toml](../config.template.toml). |

Common application config and composition environment variables are not interchangeable. When replacing auth or a store, preserve the account and conversation scoping relied on by both HTTP and reconnect paths.

- [Storage Backends](7.4-Storage-Backends.md)
- [Settings and Secrets](7.5-Settings-and-Secrets.md)
