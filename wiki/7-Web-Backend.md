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
