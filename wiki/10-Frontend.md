10-Frontend
# Frontend

`frontend/` contains the web UI (`openhands-frontend`, version `0.56.0`, Node `>=22`). It is a React 19 single-page application built with Vite and React Router 7. In production, `npm run build` outputs `frontend/build`, which the backend serves from `openhands/server/listen.py`.

# Technology stack

| Concern | Library |
|---|---|
| Routing | `react-router` 7 (`src/routes.ts`) |
| Server state | `@tanstack/react-query` (hooks in `src/hooks/query`, `src/hooks/mutation`) |
| Client state | `@reduxjs/toolkit` + `react-redux` (`src/state/*`, `src/store.ts`) |
| HTTP | `axios` (`src/api/open-hands-axios.ts`, `src/api/open-hands.ts`) |
| Real-time | `socket.io-client` (`src/context/ws-client-provider.tsx`) |
| Terminal | `@xterm/xterm` |
| Code view | `monaco-editor` |
| UI | Tailwind CSS 4, HeroUI, `lucide-react`, `react-icons` |
| Markdown | `react-markdown`, `remark-gfm` |
| i18n | `i18next`, `react-i18next` (`src/i18n`) |
| Analytics | `posthog-js` (opt-in via `user_consents_to_analytics`) |
| Mocking/tests | MSW mocks (`src/mocks`), Vitest, Playwright |

# Routes

```mermaid
flowchart TB
    ROOT[root-layout.tsx] --> HOME["/ home.tsx: repo picker, suggested tasks, recent conversations"]
    ROOT --> TOS["/accept-tos"]
    ROOT --> SET["/settings settings.tsx"]
    SET --> LLM["index: llm-settings.tsx"]
    SET --> MCP["mcp: mcp-settings.tsx"]
    SET --> USER["user: user-settings.tsx"]
    SET --> INT["integrations: git-settings.tsx"]
    SET --> APP["app: app-settings.tsx"]
    SET --> BILL["billing: billing.tsx (SaaS)"]
    SET --> SECR["secrets: secrets-settings.tsx"]
    SET --> KEYS["api-keys: api-keys.tsx (SaaS)"]
    ROOT --> CONV["/conversations/:conversationId conversation.tsx"]
    CONV --> TABS["tabs: changes, vscode, jupyter, served, browser"]
    ROOT --> MA["/microagent-management"]
```

The conversation page shows the chat (events rendered as messages), and side tabs: **Changes** (`git/changes`, `git/diff`), **VS Code** (embedded via `vscode-url`), **Jupyter** (IPython cells), **Served** (app ports from `web-hosts`), **Browser** (latest browser screenshot), plus a terminal panel fed by command events.

# Data flow

```mermaid
flowchart LR
    subgraph Browser
        UI[React components]
        RQ[TanStack Query cache]
        RX[Redux slices]
        WSP[WsClientProvider]
    end
    API[REST /api/*]
    SIO[Socket.IO]
    UI -->|queries/mutations| RQ --> API
    UI -->|send message / stop / confirm| WSP -->|oh_user_action| SIO
    SIO -->|oh_event| WSP --> RX
    WSP --> RQ
    RX --> UI
```

- `WsClientProvider` opens the Socket.IO connection for the current conversation (with `latest_event_id` for incremental replay and `session_api_key`), exposes `send()` and connection status, and dispatches incoming events (`use-handle-ws-events.ts`).
- Redux slices: `agent` (agent state), `browser`, `code`, `command` (terminal), `conversation`, `event-message`, `file-state`, `initial-query`, `jupyter`, `metrics` (cost/tokens), `microagent-management`, `security-analyzer`, `status`.
- `src/api/` wraps backend endpoints: `open-hands.ts` (conversations, files, options, feedback, trajectory), `git-service`, `user-service`, `secrets-service.ts`, `suggestions-service`, `option-service`, `invariant-service.ts` (security analyzer API), `auth-service`, `api-keys.ts`.
- Conversation creation: `POST /api/conversations`, then navigate to `/conversations/:id`, which connects the socket.

# Relationship to app modes

`GET /api/options/config` returns `APP_MODE` (`oss` or `saas`) and feature flags. In OSS mode there is no login; settings are stored in the backend's file settings store. In SaaS mode the same frontend enables authentication, billing and API key pages served by the enterprise backend.
