16-Frontend
# Frontend

`frontend/` is the web UI: a single-page application built with **React 19**, **React Router 7** (framework mode, SPA build), **Vite**, **Redux Toolkit**, **TanStack Query**, **Tailwind CSS 4**, **socket.io-client**, **xterm.js**, **Monaco**, **i18next** and **MSW** for mocks. The production build in `frontend/build` is served by the backend (`SPAStaticFiles` in `server/listen.py`).

`openhands-ui/` is a separate React component library, published as the public npm package `@openhands/ui`.

# Routes

`frontend/src/routes.ts`:

```mermaid
flowchart TB
    ROOT[routes/root-layout.tsx] --> HOME[/ index → home.tsx<br/>repository picker, conversation list, suggested tasks/]
    ROOT --> TOS[/accept-tos/]
    ROOT --> SET[/settings/]
    SET --> LLM[index → llm-settings]
    SET --> MCP[mcp → mcp-settings]
    SET --> USER[user → user-settings]
    SET --> GIT[integrations → git-settings]
    SET --> APP[app → app-settings]
    SET --> BILL[billing]
    SET --> SEC[secrets → secrets-settings]
    SET --> KEYS[api-keys]
    ROOT --> CONV[/conversations/:conversationId → conversation.tsx/]
    ROOT --> MM[/microagent-management/]
```

The conversation page combines the chat panel with tabbed views implemented in `src/routes/`: `changes-tab.tsx` (git diff), `vscode-tab.tsx`, `browser-tab.tsx`, `jupyter-tab.tsx` and `served-tab.tsx` (web hosts), plus the terminal.

# Source layout (`frontend/src/`)

| Directory | Contents |
|---|---|
| `api/` | Axios client (`open-hands-axios.ts`) and services: `open-hands.ts` (conversations, files, git changes, trajectory, feedback), `git-service/`, `option-service/`, `auth-service/`, `user-service/`, `suggestions-service/`, `secrets-service.ts`, `api-keys.ts`, `invariant-service.ts` |
| `context/` | `ws-client-provider.tsx` (Socket.IO connection), `conversation-subscriptions-provider.tsx`, `scroll-context.tsx` |
| `hooks/` | TanStack Query hooks (`query/`, `mutation/`) and UI hooks (`use-handle-ws-events`, `use-terminal`, `use-runtime-is-ready`, `use-optimistic-user-message`, ...) |
| `state/` | Redux slices: `agent-slice`, `browser-slice`, `code-slice`, `command-slice`, `conversation-slice`, `event-message-slice`, and others; combined in `store.ts` |
| `components/` | Feature components (chat, conversation panels, settings forms, modals) and shared UI |
| `services/` | Action/observation handling and helper services that update the Redux store |
| `settings-service/`, `types/`, `utils/`, `i18n/`, `mocks/` | Settings helpers, TypeScript event types, utilities, translations, MSW handlers |

# Real-time event handling

```mermaid
sequenceDiagram
    participant UI as Chat / panels
    participant WS as WsClientProvider
    participant SIO as Backend Socket.IO
    participant ST as Redux store + Query cache
    UI->>WS: conversation page mounts
    WS->>SIO: io(url, query: conversation_id, latest_event_id, providers_set, session_api_key)
    SIO-->>WS: oh_event (history replay, then live events)
    WS->>WS: parse event, status_update or error
    WS->>ST: append to parsedEvents, update agent state, browser screenshot, terminal commands, file changes
    ST-->>UI: re-render messages, terminal, browser, status
    UI->>WS: send(createChatMessage / change agent state / confirmation)
    WS->>SIO: emit oh_user_action
```

- `WsClientProvider` tracks the connection status (`CONNECTING`, `CONNECTED`, `DISCONNECTED`), stores parsed events, and remembers the last event id so reconnects resume without duplicates.
- Agent state changes (`AgentStateChangedObservation`) drive the input box, the pause/resume controls and the confirmation buttons for `AWAITING_USER_CONFIRMATION`.
- `CmdRunAction`/`CmdOutputObservation` feed the xterm terminal; `BrowserOutputObservation` updates the browser tab; file edits invalidate git-changes queries.
- REST data (settings, conversations, repositories, git changes, VS Code URL, web hosts) is fetched with TanStack Query hooks against the endpoints in 10.1.

# Configuration and build

- `npm run dev` runs the Vite dev server (proxying the backend configured by `VITE_BACKEND_HOST`, `VITE_BACKEND_BASE_URL` and `VITE_USE_TLS`; see `frontend/.env.sample`); `npm run build` produces `frontend/build`; `npm run typecheck` runs React Router typegen and `tsc`.
- `VITE_MOCK_API=true` enables MSW mock handlers for UI development without a backend; `VITE_MOCK_SAAS` mocks SaaS mode.
- `GET /api/options/config` tells the UI the `APP_MODE` (`oss` or `saas`) and feature flags (billing, LLM-settings visibility, ...), which toggle routes such as billing and API keys.
