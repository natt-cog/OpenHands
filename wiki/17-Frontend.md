17-Frontend
# Frontend

`frontend/` is the web GUI, a **React 19** single-page app built with **React Router 7** (framework mode, `ssr: false`) and **Vite 7**. The backend serves the built output (`frontend/build`) at `/`.

## Tech stack

| Concern | Library |
|---------|---------|
| Routing / build | `react-router` 7, `@react-router/dev`, Vite |
| Server state | TanStack Query (`hooks/query/*`, `hooks/mutation/*`) |
| Client state | Redux Toolkit (`store.ts`, `state/*-slice.ts`) |
| Realtime | `socket.io-client` (`context/ws-client-provider.tsx`) |
| HTTP | Axios instance `api/open-hands-axios.ts` |
| UI | Tailwind CSS 4, HeroUI, `react-icons` |
| Editors and terminals | Monaco (`@monaco-editor/react`), xterm.js (`@xterm/xterm`) |
| Markdown | `react-markdown`, `react-syntax-highlighter` |
| i18n | i18next (`i18n/translation.json`, many languages) |
| Analytics | PostHog (opt-in through `user_consents_to_analytics`) |
| Testing | Vitest + React Testing Library (`__tests__/`), Playwright (`tests/`), MSW mocks (`src/mocks/`) |

## Routes (`src/routes.ts`)

```mermaid
flowchart TD
    RL[root-layout.tsx<br/>sidebar, auth and ToS guards, settings bootstrap] --> HOME["/ (home.tsx)<br/>repo picker, task input, suggested tasks, recent conversations"]
    RL --> TOS["/accept-tos"]
    RL --> SET["/settings (settings.tsx)"]
    SET --> S1[index: llm-settings]
    SET --> S2[mcp]
    SET --> S3[user]
    SET --> S4[integrations: git-settings]
    SET --> S5[app]
    SET --> S6[billing]
    SET --> S7[secrets]
    SET --> S8[api-keys]
    RL --> CONV["/conversations/:conversationId (conversation.tsx)"]
    CONV --> T1[changes-tab]
    CONV --> T2[vscode-tab]
    CONV --> T3[jupyter-tab]
    CONV --> T4[browser-tab]
    CONV --> T5[served-tab]
    RL --> MM["/microagent-management"]
```

The conversation screen combines the **chat** panel (`components/features/chat/`) with a tabbed workspace: Git changes and diff viewer, embedded VS Code, Jupyter cells, browser screenshots, hosted apps, and an xterm terminal showing agent commands.

## Data flow

```mermaid
sequenceDiagram
    participant UI as React components
    participant RQ as TanStack Query
    participant AX as Axios (OpenHands API client)
    participant WS as WsClientProvider (socket.io)
    participant RX as Redux store
    participant BE as Backend

    UI->>RQ: useCreateConversation()
    RQ->>AX: POST /api/conversations
    AX->>BE: HTTP
    BE-->>AX: {conversation_id}
    UI->>UI: navigate /conversations/:id
    WS->>BE: io(url, {conversation_id, latest_event_id})
    BE-->>WS: oh_event (replay + live)
    WS->>RX: handleAssistantMessage → slices (cmd, jupyter, browser, agent, metrics, status)
    WS->>WS: append parsedEvents (chat list)
    WS->>RQ: invalidate queries (e.g. git changes after file edits)
    UI->>WS: send({action: "message", args: {content, image_urls, file_urls}})
    WS->>BE: oh_user_action
```

### WebSocket client (`context/ws-client-provider.tsx`)

* Opens the socket with `conversation_id`, `latest_event_id` (resume point), `providers_set` and `session_api_key` query parameters. Connects straight to a nested runtime URL when `AgentLoopInfo.url` points elsewhere.
* Tracks `WebSocketStatus` (`CONNECTING`, `CONNECTED`, `DISCONNECTED`) and the last event ID, so reconnects only replay what is missing.
* Every incoming `oh_event` goes to `services/actions.ts::handleAssistantMessage`, which dispatches to `handleActionMessage`, `handleObservationMessage` (`services/observations.ts`) or `handleStatusMessage`. These update Redux slices (terminal commands, Jupyter cells, browser screenshot and URL, agent state, metrics, runtime status) and trigger query invalidation.
* `send(event)` emits `oh_user_action`. Helpers in `services/chat-service.ts` and `agent-state-service.ts` build message and state-change actions (pause, resume, stop, confirm, reject).

### Redux slices (`src/state/`)

`agent` (agent state), `browser` (URL, screenshot), `code` / `fileState` (editor), `cmd` (terminal history), `jupyter` (cells), `securityAnalyzer` (risk logs), `status` (runtime status messages), `metrics` (cost, tokens, budget), `conversation`, `eventMessage`, `initialQuery`, `microagentManagement`.

### API layer (`src/api/`)

* `open-hands.ts`: static methods for conversation CRUD, start and stop, files, git changes and diff, trajectory, VS Code URL, web hosts, microagents, feedback, billing. When the current conversation has a `session_api_key` (nested runtimes), it adds the `X-Session-API-Key` header.
* `git-service/`, `user-service/`, `option-service/`, `auth-service/`, `secrets-service.ts`, `suggestions-service/`, `api-keys.ts`, `invariant-service.ts` (security analyzer policy UI).
* `open-hands-axios.ts`: base URL from `VITE_BACKEND_BASE_URL` or the current host. A response interceptor handles auth errors such as the email-verification 403.

## Development

```bash
cd frontend && npm install && npm run dev
```

Environment variables (`vite.config.ts`): `VITE_BACKEND_HOST` (default `127.0.0.1:3000`; the dev server proxies `/api` and `/socket.io` to it), `VITE_USE_TLS`, `VITE_FRONTEND_PORT` (3001), `VITE_INSECURE_SKIP_VERIFY`, and `VITE_MOCK_API=true` to run against MSW mocks with no backend.

`npm run build` writes `frontend/build`. `make build` and the app Dockerfile run it so the backend can serve the SPA.

## `openhands-ui` component library

`openhands-ui/` is a separate package (built with Bun) with design tokens (`tokens.css`) and accessible components (`accordion`, `button`, `checkbox`, `chip`, `dialog`, `divider`, `icon`, `input`, `interactive-chip`, `radio-group`, `scrollable`, `select`, `spinner`, `tabs`, `toast`, `toggle`, `tooltip`, `typography`). It is published separately as `@openhands/ui` (see `PUBLISHING.md`). The frontend in this repository does not import it yet.
