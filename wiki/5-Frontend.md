5-Frontend
# Frontend

`frontend/` is a React 19 single-page application built with **React Router v7** (SPA mode, `ssr: false`) and **Vite**. It talks to the backend over REST (Axios + TanStack Query) and Socket.IO, and is served by the backend from `frontend/build` in production.

## Technology stack

| Concern | Library |
| --- | --- |
| Routing / build | `react-router` 7, `@react-router/dev`, Vite, `vite-tsconfig-paths`, `vite-plugin-svgr` |
| Server state | `@tanstack/react-query` 5, `axios` |
| Client state | Redux Toolkit (`src/store.ts`) |
| Realtime | `socket.io-client` |
| UI | Tailwind CSS 4, HeroUI, `framer-motion`, `lucide-react`, `react-icons` |
| Editors / terminals | Monaco (`@monaco-editor/react`), xterm.js |
| Markdown | `react-markdown`, `remark-gfm`, `remark-breaks`, `react-syntax-highlighter` |
| i18n | `i18next`, `react-i18next`, HTTP backend |
| Analytics / billing | `posthog-js`, Stripe |
| Testing | Vitest + Testing Library, MSW mocks, Playwright |

## Structure

```mermaid
graph TD
    Entry["entry.client.tsx / root.tsx"] --> Routes["routes.ts -> routes/*.tsx"]
    Routes --> Features["components/features/*"]
    Features --> Shared["components/shared, ui/"]
    Features --> Hooks["hooks/query, hooks/mutation, hooks/*"]
    Hooks --> API["api/* (OpenHands, services)"]
    API --> Axios["open-hands-axios.ts"] --> Backend["FastAPI /api"]
    Features --> WS["context/ws-client-provider.tsx"] --> SIO["Socket.IO"]
    WS --> Redux["Redux slices (state/*)"]
    WS --> RQ["React Query cache"]
    Features --> Redux
```

| Directory | Contents |
| --- | --- |
| `src/routes/` | Route modules (home, conversation, settings screens, tabs) |
| `src/components/features/` | Feature components: `chat`, `conversation`, `conversation-panel`, `home`, `settings`, `terminal`, `browser`, `jupyter`, `files`, `diff-viewer`, `microagent-management`, `payment`, `analytics`, `waitlist`, `sidebar`, `trajectory`, `feedback`, … |
| `src/api/` | REST clients (`open-hands.ts`, `git-service`, `auth-service`, `secrets-service.ts`, `option-service`, `suggestions-service`, `user-service`, `invariant-service.ts`, `api-keys.ts`) |
| `src/hooks/query`, `src/hooks/mutation` | React Query hooks per endpoint |
| `src/state/` | Redux slices |
| `src/context/` | WebSocket and conversation-subscription providers |
| `src/services/` | Event handling (`actions.ts`, `observations.ts`), chat/terminal helpers |
| `src/mocks/` | MSW handlers (REST + WebSocket) for `dev:mock` and tests |
| `src/i18n/` | Translation keys and `translation.json` |

## Development

- `npm run dev` (React Router dev server; proxies `/api`, `/socket.io` to `VITE_BACKEND_HOST`, default `127.0.0.1:3000`).
- `npm run dev:mock` / `dev:mock:saas` run against MSW mocks without a backend.
- `npm run build` writes `build/` (the `buildEnd` hook flattens `build/client`).
- `npm run lint`, `npm run typecheck`, `npm test`, `npm run test:e2e`.

## Subpages

- [App Shell, Routing & Auth](5.1-App-Shell-Routing-and-Auth.md)
- [API Client & Data Fetching](5.2-API-Client-and-Data-Fetching.md)
- [Conversation UI](5.3-Conversation-UI.md)
- [Home, Repo Connection & Microagent Management](5.4-Home-Repo-Connection-and-Microagent-Management.md)
- [Settings Screens](5.5-Settings-Screens.md)
- [Styling, i18n & Shared Components](5.6-Styling-i18n-and-Shared-Components.md)
- [openhands-ui Design System](5.7-openhands-ui-Design-System.md)
