11-Frontend
# Frontend

`frontend/` is the browser UI of the OpenHands web application: a React single-page app built with React Router (framework mode, client rendering) and Vite. The production build (`frontend/build`) is served by the backend through `SPAStaticFiles` when `SERVE_FRONTEND=true`.

## Technology

| Concern | Library |
|---|---|
| Routing and build | `react-router` 7 (`@react-router/*`), Vite, TypeScript |
| Server state | `@tanstack/react-query` (hooks in `src/hooks/query` and `src/hooks/mutation`) |
| Client state | Redux Toolkit (`src/store.ts`, slices in `src/state/`) |
| Real time | `socket.io-client` (`src/context/ws-client-provider.tsx`) |
| HTTP | `axios` (`src/api/open-hands-axios.ts`) |
| UI | HeroUI, Tailwind CSS, `lucide-react`, `framer-motion` |
| Editors and terminal | `monaco-editor`, `@xterm/xterm` |
| Markdown | `react-markdown`, `remark-gfm` |
| i18n | `i18next` with generated translations (`npm run make-i18n`) |
| Analytics and billing | `posthog-js`, Stripe (SaaS mode) |
| Tests | Vitest, Testing Library, MSW mocks (`src/mocks`), Playwright e2e |

`openhands-ui/` is a separate component library package published to npm (`npm-publish-ui.yml`).

## Routes

`src/routes.ts`:

| Path | Route module | Purpose |
|---|---|---|
| `/` | `home.tsx` | Repository picker, suggested tasks, recent conversations, new conversation |
| `/accept-tos` | `accept-tos.tsx` | Terms acceptance (SaaS) |
| `/settings` | `settings.tsx` with `llm-settings.tsx` (index), `mcp`, `user`, `integrations`, `app`, `billing`, `secrets`, `api-keys` | Settings pages |
| `/conversations/:conversationId` | `conversation.tsx` with tabs `changes-tab`, `vscode-tab`, `jupyter-tab`, `served-tab`, `browser-tab` | Chat and workspace panels |
| `/microagent-management` | `microagent-management.tsx` | Browse and create repository microagents |

`root-layout.tsx` wraps all pages and loads config, settings and authentication state.

## Data flow

```mermaid
flowchart LR
    subgraph Browser
        RQ["React Query hooks"]
        API["OpenHands API client (src/api/open-hands.ts)"]
        WS["WsClientProvider (Socket.IO)"]
        RS["Redux slices: agent, browser, code, command, jupyter, metrics, security-analyzer, status, file-state, event-message"]
        UI["Components: chat, terminal, editor, browser, Jupyter, changes"]
    end
    subgraph Backend
        REST["/api/* routes"]
        SIO["Socket.IO server"]
    end
    RQ --> API --> REST
    WS -- "oh_user_action" --> SIO
    SIO -- "oh_event" --> WS
    WS --> RS
    WS --> UI
    RS --> UI
    RQ --> UI
```

- **REST.** `OpenHands` (static class in `src/api/open-hands.ts`) wraps conversation, file, git, trajectory, feedback, microagent and billing endpoints; `option-service`, `git-service`, `auth-service`, `user-service`, `suggestions-service`, `secrets-service`, `api-keys` and `invariant-service` cover the rest. React Query hooks such as `use-create-conversation`, `use-paginated-conversations`, `use-get-git-changes` and `use-save-settings` call them.
- **WebSocket.** `WsClientProvider` opens `io(baseUrl, { query: { conversation_id, latest_event_id, providers_set, session_api_key } })`, listens to `oh_event` and exposes `send(event)`, which emits `oh_user_action`. Incoming events are parsed into chat messages and dispatched to slices: command output to the terminal (`command-slice`), IPython to `jupyter-slice`, browser observations to `browser-slice`, agent state changes to `agent-slice`, metrics to `metrics-slice`.
- **User actions.** Chat input becomes `{"action": "message", "args": {"content", "image_urls", "file_urls"}}`; pause, resume and stop become `change_agent_state`; confirmation buttons send `USER_CONFIRMED` or `USER_REJECTED` (see [Security](14-Security.md)).

## Modes

`GET /api/options/config` returns `APP_MODE` (`oss` or `saas`), feature flags and the PostHog key; the UI enables login, billing and API keys only in SaaS mode. `VITE_MOCK_API=true` runs the UI against MSW mocks (`npm run dev:mock`).

## Build and development

| Command | Purpose |
|---|---|
| `npm run dev` | Dev server proxied to a backend (`VITE_BACKEND_HOST`, default `127.0.0.1:3000`) |
| `npm run build` | Production build to `frontend/build` |
| `npm run test`, `npm run test:e2e` | Vitest unit tests, Playwright e2e tests |
| `npm run lint`, `npm run typecheck` | ESLint, Prettier and TypeScript checks |
