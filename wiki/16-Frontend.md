16-Frontend

# Frontend

`frontend/` is a React single-page application (React 19, React Router 7 in SPA mode, Vite 7, Tailwind CSS 4, HeroUI). The production build (`frontend/build`) is served by the backend at `/` (see [13-Server](13-Server.md)). `openhands-ui/` is a separate, reusable component library package.

## Structure

| Path | Content |
|---|---|
| `src/routes.ts` | Route table |
| `src/routes/` | Pages and conversation tabs |
| `src/api/` | REST clients: `open-hands.ts` (main `OpenHands` API class), `open-hands-axios.ts`, `git-service`, `auth-service`, `user-service`, `option-service`, `secrets-service.ts`, `suggestions-service`, `invariant-service.ts`, `api-keys.ts` |
| `src/context/ws-client-provider.tsx` | Socket.IO client for the active conversation |
| `src/hooks/query/`, `src/hooks/mutation/` | TanStack Query hooks around the API (settings, conversations, files, git, MCP servers, secrets, feedback, trajectory) |
| `src/state/` + `src/store.ts` | Redux Toolkit slices for live conversation state |
| `src/components/features/` | Feature components: chat, terminal, browser, jupyter, files, diff-viewer, conversation panel, settings, microagent management, home, trajectory, feedback |
| `src/i18n/` | i18next translations |
| `src/mocks/` | MSW handlers for tests and mock development mode |
| `src/settings-service/`, `src/services/` | Settings helpers and event handling services |

## Routes

```mermaid
flowchart TD
    ROOT[root-layout.tsx] --> HOME["/ home.tsx<br/>repo picker, suggested tasks, new conversation"]
    ROOT --> TOS["/accept-tos"]
    ROOT --> SET["/settings settings.tsx"]
    SET --> S1["index llm-settings"]
    SET --> S2["mcp"]
    SET --> S3["user"]
    SET --> S4["integrations git-settings"]
    SET --> S5["app"]
    SET --> S6["billing"]
    SET --> S7["secrets"]
    SET --> S8["api-keys"]
    ROOT --> CONV["/conversations/:conversationId conversation.tsx"]
    ROOT --> MM["/microagent-management"]
    CONV --> TABS["tabs: changes, vscode, browser, jupyter, served"]
```

The conversation tabs (`changes-tab.tsx`, `vscode-tab.tsx`, `browser-tab.tsx`, `jupyter-tab.tsx`, `served-tab.tsx`) are rendered by `components/features/conversation/conversation-tabs/`. Billing and API keys pages are only meaningful in SaaS mode (`GET /api/options/config` returns `APP_MODE` and feature flags).

## Live conversation data flow

```mermaid
sequenceDiagram
    participant U as User
    participant Chat as Chat input
    participant WS as WsClientProvider
    participant S as Server (Socket.IO)
    participant H as useHandleWSEvents / services
    participant R as Redux slices / Query cache
    U->>Chat: type message
    Chat->>WS: send(createChatMessage(...))
    WS->>S: emit oh_user_action
    S-->>WS: oh_event (actions, observations, status)
    WS->>H: handleMessage(event)
    H->>R: update agent state, command output, browser, jupyter, code, metrics, status
    R-->>U: re-render chat, terminal, tabs
```

`WsClientProvider` connects with `io(baseUrl, {query: {conversation_id, latest_event_id, providers_set, session_api_key}})`, keeps a parsed event list, tracks the last event id for reconnection, and listens to `connect`, `oh_event`, `connect_error`, `connect_failed` and `disconnect`.

Redux slices (`src/state/`): `agent` (current `AgentState`), `browser` (URL, screenshot), `code`, `cmd` (terminal commands and output), `fileState`, `initialQuery`, `jupyter`, `securityAnalyzer`, `status` (runtime status messages), `metrics` (cost and tokens), `microagentManagement`, `conversation`, `eventMessage`.

REST data (settings, conversation list, files, git changes and diffs, repositories, branches, microagents) is fetched with TanStack Query hooks; the query client is configured in `src/query-client-config.ts`.

## Testing

- Unit tests: Vitest with React Testing Library and MSW (`npm run test`).
- E2E tests: Playwright (`frontend/tests/`).
- `npm run typecheck` runs React Router type generation and `tsc`.
