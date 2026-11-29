10-Frontend
# Frontend

Directory: `frontend/` (package `openhands-frontend`, Node >= 22)

The frontend is a single-page application built with **React 19**, **React Router 7** (framework mode, `react-router.config.ts`), **Vite 7**, **Tailwind CSS 4**, and **HeroUI** components. It talks to the server through REST (axios + TanStack Query) and a Socket.IO event channel. In production the server serves the built output (`frontend/build`) via `SPAStaticFiles`.

## Technology map

| Concern | Library / location |
|---------|-------------------|
| Routing | `src/routes.ts`, `src/routes/*.tsx` |
| Server state (REST) | `@tanstack/react-query`. Hooks in `src/hooks/query/*` and `src/hooks/mutation/*` |
| Client/UI state | Redux Toolkit store `src/store.ts`, slices in `src/state/*` |
| Real-time events | `socket.io-client` in `src/context/ws-client-provider.tsx` |
| HTTP client | `src/api/open-hands-axios.ts`, `src/api/open-hands.ts` and `*-service` modules |
| Terminal | `@xterm/xterm` (`src/hooks/use-terminal.ts`, `services/terminal-service.ts`) |
| Code / diff viewing | `@monaco-editor/react`, `features/diff-viewer` |
| Markdown | `react-markdown` + `remark-gfm` |
| i18n | `i18next` (`src/i18n`) |
| Analytics | `posthog-js` (user-consent gated) |
| Billing (SaaS) | Stripe (`features/payment`) |
| Tests | Vitest (`__tests__`), Playwright (`tests/`), MSW mocks (`src/mocks`) |

## Routes

```mermaid
flowchart TD
    ROOT["root-layout.tsx (sidebar, auth, ToS guard)"]
    ROOT --> HOME["/ home.tsx: repo picker, suggested tasks, new conversation"]
    ROOT --> TOS["/accept-tos"]
    ROOT --> SET["/settings settings.tsx"]
    SET --> S1["index: llm-settings"]
    SET --> S2["mcp"]
    SET --> S3["user"]
    SET --> S4["integrations (git-settings)"]
    SET --> S5["app"]
    SET --> S6["billing"]
    SET --> S7["secrets"]
    SET --> S8["api-keys"]
    ROOT --> CONV["/conversations/:conversationId conversation.tsx"]
    ROOT --> MM["/microagent-management"]
    CONV --> TABS["Tabs: changes, vscode, jupyter, served, browser, terminal"]
```

`conversation.tsx` wraps the conversation UI in `WsClientProvider` (the socket), `ConversationSubscriptionsProvider`, and `EventHandler` (`src/wrapper/event-handler.tsx`). It renders the chat (`features/chat`) alongside workspace tabs: `changes-tab.tsx` (git diff), `vscode-tab.tsx`, `jupyter-tab.tsx`, `served-tab.tsx` (app ports), `browser-tab.tsx`, and the terminal.

## Event flow in the browser

```mermaid
sequenceDiagram
    participant UI as Chat input
    participant WS as WsClientProvider
    participant SIO as Socket.IO server
    participant H as handleMessage
    participant RX as Redux slices
    participant RQ as React Query cache
    UI->>WS: send(createChatMessage(...))
    WS->>SIO: emit("oh_user_action", event)
    SIO-->>WS: on("oh_event", event)
    WS->>H: handleMessage(event)
    H->>H: status update / error? -> error banner
    H->>WS: append to parsedEvents (chat timeline)
    H->>RX: actions.ts / observations.ts -> cmd, jupyter, browser, agent, metrics, securityAnalyzer
    H->>RQ: invalidate queries (e.g. title change, git changes)
```

- The socket connects with the query `conversation_id`, `latest_event_id`, `providers_set`, and `session_api_key`. When `conversation.url` points to another host (nested or remote runtimes), it derives the socket host and path from that URL.
- `services/actions.ts:handleActionMessage` updates metrics (cost, budget, tokens) from `llm_metrics`, appends commands to the terminal slice, appends IPython code to the Jupyter slice, and records actions with a `security_risk` for the security panel.
- `services/observations.ts` handles command output, browser screenshots and URLs, agent state changes, and similar observations.
- `ignore-task-state-map.constant.ts` and `types/` mirror the backend's `AgentState`, `ActionType`, and `ObservationType`.

## Redux store slices

`agent` (current `AgentState`), `browser` (URL, screenshot), `code`, `cmd` (terminal I/O), `jupyter`, `fileState`, `initialQuery`, `securityAnalyzer`, `status` (current status message), `metrics`, `microagentManagement`, `conversation`, `eventMessage`.

## REST client

`src/api/open-hands.ts` (`OpenHands` static class) covers conversations (create/get/search/start/stop/update/delete), files, git changes and diffs, trajectory, VSCode URL, web hosts, microagents, feedback, and billing. The `git-service`, `user-service`, `option-service`, `auth-service`, `secrets-service`, `suggestions-service`, and `api-keys` modules cover the remaining `/api/*` routes described in [9-Server and Web API](9-Server%20and%20Web%20API.md).

## Development

- `npm run dev` builds the i18n bundles and starts the React Router dev server, which runs on Vite. `vite.config.ts` proxies `/api`, `/ws`, and `/socket.io` to the backend (`VITE_BACKEND_HOST`, default `127.0.0.1:3000`).
- `npm run build` (`react-router build`) produces `frontend/build`, which the backend serves (unless `SERVE_FRONTEND=false`).
- `make start-frontend` / `make run` (root `Makefile`) run backend and frontend together.

## openhands-ui

`openhands-ui/` is a separate component library (Bun-based, see `PUBLISHING.md`). It contains shared, design-system components (`components/`, `shared/`) that are published to npm as `@openhands/ui`.
