8-Web Frontend
# Web Frontend

[frontend](../frontend) is a TypeScript/React Web application built with React Router. [routes.ts](../frontend/src/routes.ts) maps the home page, conversation, settings, and microagent management; the root layout establishes common providers. [open-hands.ts](../frontend/src/api/open-hands.ts) and the [API directory](../frontend/src/api) wrap backend HTTP resources.

## State and presentation

[store.ts](../frontend/src/store.ts) assembles Redux slices for application state; [query-client-config.ts](../frontend/src/query-client-config.ts) configures React Query for server data. The two serve different purposes: real-time event-derived state can update immediately while HTTP queries handle refetchable metadata and resources. Routes compose interaction components, and localized text lives under [i18n](../frontend/src/i18n).

- [Conversation UI and State](8.1-Conversation-UI-and-State.md)
- [Shared UI and Settings](8.2-Shared-UI-and-Settings.md)

## Frontend boundaries

```mermaid
flowchart LR
    R["React Router route"] --> U["Components and layout"]
    H["HTTP resource API"] --> Q["React Query"]
    S["Socket.IO events"] --> P["WsClientProvider"]
    P --> D["Domain handlers and Redux"]
    P --> Q
    Q --> U
    D --> U
```

The root layout in [root-layout.tsx](../frontend/src/routes/root-layout.tsx) hosts application-wide presentation and an error boundary. Conversation pages layer client subscriptions and domain handlers over backend resources. A file edit can therefore both update terminal/chat presentation and invalidate an HTTP query for the diff. Settings pages follow request/response workflows instead of treating a socket action as a generic mutation API.

| Key | Default | Effect |
| --- | --- | --- |
| `core.enable_browser` | `true` | Enables browser support on suitable backends; the UI still depends on runtime evidence. |
| `core.file_uploads_max_file_size_mb` | `0` | No configured application limit by default; transport limits are separate. |
| `SERVE_FRONTEND` | `true` | Serve built assets from the base app unless disabled. |

See [OpenHandsConfig](../openhands/core/config/openhands_config.py), [config.template.toml](../config.template.toml) and [listen.py](../openhands/server/listen.py). When adding UI behavior, identify the authoritative backend resource or event first. A route error, query failure and runtime status observation are different inputs and need not share one user-facing fix.
