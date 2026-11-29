16-Frontend

# Frontend

The OpenHands web UI lives in `frontend/` (npm package `openhands-frontend`, version `0.56.0` at this commit). It is a single-page application built with **React 19**, **React Router 7** (framework mode, SPA build), **Vite 7**, **Tailwind CSS 4** + **HeroUI**, **Redux Toolkit** for UI/event state and **TanStack Query** for server state. It talks to the Python server over REST (axios) and Socket.IO.

A separate, publishable component library, `@openhands/ui`, lives in `openhands-ui/`. It is documented in [OpenHands UI Component Library](16.2-OpenHands-UI-Component-Library.md). At this commit the `frontend/` app does **not** import `@openhands/ui` (no references in `frontend/src` or `frontend/package.json`); it uses its own components in `frontend/src/components` and HeroUI.

Subpages:

- [Frontend State API and WebSocket Client](16.1-Frontend-State-API-and-WebSocket-Client.md): Redux store, TanStack Query hooks, the axios REST client and the Socket.IO client (`WsClientProvider`).
- [OpenHands UI Component Library](16.2-OpenHands-UI-Component-Library.md): `@openhands/ui` components, design tokens, Storybook and npm publishing.

## Architecture overview

```mermaid
flowchart TB
    subgraph Browser["Browser (SPA)"]
        Entry["entry.client.tsx<br/>hydrateRoot()"]
        Router["React Router 7<br/>routes.ts"]
        Redux["Redux store<br/>store.ts"]
        RQ["TanStack QueryClient<br/>query-client-config.ts"]
        Routes["routes/*.tsx<br/>(home, conversation, settings...)"]
        Comps["components/features/*<br/>components/shared/*"]
        Hooks["hooks/query/* · hooks/mutation/*"]
        Api["api/* services<br/>(OpenHands, OptionService, GitService...)"]
        Axios["open-hands-axios.ts<br/>axios instance"]
        Ws["context/ws-client-provider.tsx<br/>socket.io-client"]
        Svc["services/actions.ts<br/>services/observations.ts"]
    end
    subgraph Server["Python server (see 10-Server)"]
        Rest["FastAPI REST /api/*"]
        Sio["Socket.IO /socket.io<br/>oh_event / oh_user_action"]
        Static["SPAStaticFiles<br/>./frontend/build"]
    end
    Entry --> Router --> Routes --> Comps
    Entry --> Redux
    Entry --> RQ
    Comps --> Hooks --> Api --> Axios --> Rest
    Hooks --> RQ
    Routes --> Ws --> Sio
    Ws --> Svc --> Redux
    Comps --> Redux
    Static -. serves build .-> Entry
```

## Boot sequence

`frontend/src/entry.client.tsx` is the client entry:

1. Imports `./i18n` (initializes i18next).
2. `prepareApp()` starts the MSW browser worker from `src/mocks/browser.ts` only when `process.env.NODE_ENV === "development"` and `import.meta.env.VITE_MOCK_API === "true"`.
3. `hydrateRoot(document, ...)` renders `<Provider store={store}>` → `<QueryClientProvider client={queryClient}>` → `<HydratedRouter />` plus `<PosthogInit />`, and a `<div id="modal-portal-exit" />` used as a modal portal target.
4. `PosthogInit` calls `OptionService.getConfig()` (`GET /api/options/config`) and, if `POSTHOG_CLIENT_KEY` is returned, calls `posthog.init(key, { api_host: "https://us.i.posthog.com", person_profiles: "identified_only" })`.

`frontend/src/root.tsx` provides the HTML `Layout` (meta, `<Scripts />`, `<ScrollRestoration />`, a global react-hot-toast `<Toaster />`) and the default `App` that renders `<Outlet />`.

## Routing

Routes are declared in `frontend/src/routes.ts` with `@react-router/dev/routes` helpers. `frontend/react-router.config.ts` sets `appDirectory: "src"`, `ssr: false` (SPA mode) and a `buildEnd` hook (`unpackClientDirectory`) that moves `build/client/*` up into `build/`.

| Path | Module | Purpose |
|---|---|---|
| layout | `routes/root-layout.tsx` | Sidebar, auth/re-auth modals, analytics consent, maintenance banner, `EmailVerificationGuard`, error boundary |
| `/` (index) | `routes/home.tsx` | Home: `HomeHeader`, `RepoConnector`, `NewConversation`, `RecentConversations`, `TaskSuggestions` |
| `/accept-tos` | `routes/accept-tos.tsx` | Terms-of-service acceptance |
| `/settings` | `routes/settings.tsx` | Settings shell with nav; `clientLoader` redirects between OSS and SaaS paths |
| `/settings` (index) | `routes/llm-settings.tsx` | LLM settings |
| `/settings/mcp` | `routes/mcp-settings.tsx` | MCP servers |
| `/settings/user` | `routes/user-settings.tsx` | User settings (SaaS only) |
| `/settings/integrations` | `routes/git-settings.tsx` | Git provider tokens / integrations |
| `/settings/app` | `routes/app-settings.tsx` | Language, analytics, sound, etc. |
| `/settings/billing` | `routes/billing.tsx` | Credits (SaaS only) |
| `/settings/secrets` | `routes/secrets-settings.tsx` | Custom secrets |
| `/settings/api-keys` | `routes/api-keys.tsx` | API keys (SaaS only) |
| `/conversations/:conversationId` | `routes/conversation.tsx` | The conversation workspace |
| `/microagent-management` | `routes/microagent-management.tsx` | Browse/create repository microagents |

The conversation side-panel tabs (`changes-tab.tsx`, `browser-tab.tsx`, `jupyter-tab.tsx`, `served-tab.tsx`, `vscode-tab.tsx`) live in `src/routes/` but are not registered as routes; `components/features/conversation/conversation-tabs/conversation-tab-content.tsx` lazy-loads them with `React.lazy` based on `state.conversation.selectedTab` (`"editor" | "browser" | "jupyter" | "served" | "vscode" | "terminal"`). The terminal tab renders `components/features/terminal/terminal.tsx` directly.

### OSS vs SaaS mode

Many UI branches depend on `APP_MODE` from `GET /api/options/config` (`GetConfigResponse` in `src/api/option-service/option.types.ts`):

| Field | Use in the UI |
|---|---|
| `APP_MODE` (`"saas" \| "oss"`) | Selects settings nav (`SAAS_NAV_ITEMS` vs `OSS_NAV_ITEMS`), auth modal rendering, logout endpoint |
| `GITHUB_CLIENT_ID`, `AUTH_URL`, `PROVIDERS_CONFIGURED` | Building login URLs (`useGitHubAuthUrl`, `useAuthUrl`, `AuthModal`) |
| `POSTHOG_CLIENT_KEY` | PostHog analytics init |
| `FEATURE_FLAGS.ENABLE_BILLING`, `HIDE_LLM_SETTINGS`, `ENABLE_JIRA`, `ENABLE_JIRA_DC`, `ENABLE_LINEAR` | Feature toggles |
| `MAINTENANCE.startTime` | Shows `MaintenanceBanner` |

`routes/settings.tsx`'s `clientLoader` redirects `/settings` → `/settings/user` in SaaS mode and redirects SaaS-only paths (`/settings/user`, `/settings/billing`, `/settings/credits`, `/settings/api-keys`) back to `/settings` in OSS mode. Server-side settings and auth are described in [Authentication Settings and Secrets](10.3-Authentication-Settings-and-Secrets.md); the SaaS server in [Enterprise SaaS Server](19-Enterprise-SaaS-Server.md).

## The conversation screen

`routes/conversation.tsx` (`AppContent`) is the core screen:

- Loads the conversation with `useActiveConversation()` (polls every 3 s while `status === "STARTING"`, otherwise every 30 s).
- If the conversation is missing (and the user is authed) it shows a toast and navigates to `/`; if `status === "STOPPED"` it calls `OpenHands.startConversation(id, providers)` then refetches.
- On mount and on `conversationId` change it dispatches `clearTerminal()`, `clearJupyter()`, `resetConversationState()` and `setCurrentAgentState(AgentState.LOADING)`.
- Wraps the UI in `WsClientProvider` → `ConversationSubscriptionsProvider` → `EventHandler` (from `src/wrapper/event-handler.tsx`, which runs `useHandleWSEvents()` and `useHandleRuntimeActive()`).
- Renders `ConversationName`, `ConversationTabs` and `ConversationMain`. `ConversationMain` uses `react-resizable-panels` to split `ChatInterface` and `ConversationTabContent` on wide screens and stacks them at `width <= 1024`.

```mermaid
flowchart LR
    Conv["routes/conversation.tsx"] --> WSP["WsClientProvider"]
    WSP --> CSP["ConversationSubscriptionsProvider"]
    CSP --> EH["EventHandler"]
    EH --> Name["ConversationName"]
    EH --> Tabs["ConversationTabs"]
    EH --> Main["ConversationMain"]
    Main --> Chat["ChatInterface<br/>(Messages, InteractiveChatBox)"]
    Main --> TabContent["ConversationTabContent"]
    TabContent --> Changes["changes-tab"]
    TabContent --> BrowserT["browser-tab"]
    TabContent --> Jup["jupyter-tab"]
    TabContent --> Served["served-tab"]
    TabContent --> VSC["vscode-tab"]
    TabContent --> Term["Terminal (xterm.js)"]
```

How events flow into these components is covered in detail in [Frontend State API and WebSocket Client](16.1-Frontend-State-API-and-WebSocket-Client.md). The events themselves are the serialized actions/observations described in [Actions and Observations](5.1-Actions-and-Observations.md).

## Source layout

| Directory | Contents |
|---|---|
| `src/routes/` | Route modules (see table above) |
| `src/components/features/` | Feature components grouped by area: `chat`, `conversation`, `conversation-panel`, `home`, `settings`, `sidebar`, `terminal`, `jupyter`, `browser`, `diff-viewer`, `files`, `microagent-management`, `payment`, `controls`, `feedback`, `trajectory`, `waitlist`, `guards`, `maintenance`, `markdown`, `suggestions`, `tips`, `analytics`, `images`, `served-host`, `context-menu` |
| `src/components/shared/` | Reusable `buttons/`, `inputs/`, `modals/`, `badge.tsx`, `loader.tsx`, `loading-spinner.tsx`, `risk-alert.tsx`, etc. |
| `src/ui/` | Small primitives (`card.tsx`, `typography.tsx`, `context-menu.tsx`, `divider.tsx`) and `microagent-management-service/` |
| `src/api/` | REST service classes and response types |
| `src/settings-service/` | `SettingsService` (`GET/POST /api/settings`) and `ApiSettings` types |
| `src/hooks/` | `query/` (useQuery wrappers), `mutation/` (useMutation wrappers), plus UI hooks (`use-terminal.ts`, `use-auto-login.ts`, ...) |
| `src/context/` | `ws-client-provider.tsx`, `conversation-subscriptions-provider.tsx`, `scroll-context.tsx` |
| `src/state/` + `src/store.ts` | Redux slices and store |
| `src/services/` | Event → Redux handlers (`actions.ts`, `observations.ts`) and outbound event builders (`chat-service.ts`, `agent-state-service.ts`, `terminal-service.ts`), `settings.ts` (`DEFAULT_SETTINGS`) |
| `src/types/` | `core/` event types and guards, `action-type.tsx`, `observation-type.tsx`, `agent-state.tsx`, `settings.ts`, ... |
| `src/i18n/` | `translation.json`, generated `declaration.ts`, `index.ts` |
| `src/mocks/` | MSW HTTP and Socket.IO handlers |
| `src/utils/` | Helpers (toasts, feature flags, local storage, parsing) |
| `src/icons/`, `src/assets/` | SVG icons (imported via `vite-plugin-svgr` as `*.svg?react`) and assets |

The `#/*` path alias maps to `./src/*` (`frontend/tsconfig.json`, resolved by `vite-tsconfig-paths`).

## Internationalization

`src/i18n/index.ts` configures i18next with `i18next-http-backend`, `i18next-browser-languagedetector` and `react-i18next`, `fallbackLng: "en"`, `supportedLngs` from `AvailableLanguages` (`en`, `ja`, `zh-CN`, `zh-TW`, `ko-KR`, `no`, `ar`, `de`, `fr`, `it`, `pt`, `es`, `tr`, `uk`) and `nonExplicitSupportedLngs: false`.

- The single source of truth is `src/i18n/translation.json` (`{ [key]: { [lang]: text } }`, about 900 keys).
- `scripts/make-i18n-translations.cjs` (run by `npm run make-i18n`, which `dev`, `build`, `test:coverage` and `prelint` invoke) writes `public/locales/<lang>/translation.json` and regenerates the `I18nKey` enum in `src/i18n/declaration.ts`.
- `scripts/check-translation-completeness.cjs` runs in lint-staged.
- `root-layout.tsx` calls `i18n.changeLanguage(settings.LANGUAGE)` when the user setting changes.

## Analytics, toasts and feature flags

- **PostHog**: initialized in `entry.client.tsx`; events such as `initial_query_submitted`, `user_message_sent`, `stop_button_clicked` and `user_activated` are captured in hooks/components.
- **Toasts**: `react-hot-toast` via `src/utils/custom-toast-handlers.tsx` (`displayErrorToast`, `displaySuccessToast`).
- **Local feature flags**: `src/utils/feature-flags.ts` reads `localStorage["FEATURE_<NAME>"]` via `loadFeatureFlag()`; flags defined are `BILLING_SETTINGS`, `HIDE_LLM_SETTINGS`, `VSCODE_IN_NEW_TAB`, `TRAJECTORY_REPLAY`.
- **Login method**: `src/utils/local-storage.ts` stores `openhands_login_method` (`github`, `gitlab`, `bitbucket`, `enterprise_sso`); `useAutoLogin()` uses it to redirect to the matching auth URL in SaaS mode.

## Build, dev server and configuration

`frontend/vite.config.ts` loads env with `loadEnv` and configures plugins `reactRouter()` (skipped under Vitest), `vite-tsconfig-paths`, `vite-plugin-svgr` and `@tailwindcss/vite`. The dev server proxies `/api`, `/ws` and `/socket.io` (WebSocket enabled) to the backend.

| Variable | Default | Effect |
|---|---|---|
| `VITE_BACKEND_HOST` | `127.0.0.1:3000` | Proxy target host for `/api`, `/ws`, `/socket.io` in `vite.config.ts` |
| `VITE_USE_TLS` | `false` | Use `https`/`wss` for proxy targets |
| `VITE_FRONTEND_PORT` | `3001` | Dev server port |
| `VITE_INSECURE_SKIP_VERIFY` | `false` | Sets proxy `secure: false` |
| `VITE_BACKEND_BASE_URL` | (unset → `window.location.host`) | Base host for the axios instance and the Socket.IO client |
| `VITE_MOCK_API` | `false` | Start MSW mocks in development |
| `VITE_MOCK_SAAS` | `false` | Mock `/api/options/config` returns `APP_MODE: "saas"` |
| `VITE_WATCH_USE_POLLING` | – | Used by the `dev_wsl` script |

Key npm scripts (`frontend/package.json`):

| Script | Command |
|---|---|
| `dev` | `make-i18n` + `VITE_MOCK_API=false react-router dev` |
| `dev:mock` / `dev:mock:saas` | Same with MSW mocks (OSS / SaaS) |
| `build` | `make-i18n` + `react-router build` (output in `frontend/build`) |
| `start` | `npx sirv-cli build/ --single` |
| `test` / `test:coverage` | Vitest (jsdom) |
| `test:e2e` | Playwright (`playwright.config.ts`, `testDir: ./tests`, base URL `http://localhost:3001/`) |
| `lint` | `typecheck` + ESLint + Prettier check |
| `typecheck` | `react-router typegen && tsc` |

In production the Python server serves the built SPA: `openhands/server/listen.py` mounts `SPAStaticFiles(directory='./frontend/build', html=True)` at `/` (class in `openhands/server/static.py`). See [Server](10-Server.md), [Development Setup and Build](1.2-Development-Setup-and-Build.md) and [Deployment](22-Deployment.md).

```mermaid
sequenceDiagram
    participant Dev as "npm run dev"
    participant Vite as "Vite dev server :3001"
    participant BE as "Backend :3000"
    Dev->>Vite: make-i18n, react-router dev
    Note over Vite: Browser loads SPA from Vite
    Vite->>BE: proxy /api/* (HTTP)
    Vite->>BE: proxy /socket.io (WebSocket)
    BE-->>Vite: JSON / Socket.IO frames
```

## Testing

- **Unit/component tests**: Vitest with `environment: "jsdom"`, `setupFiles: ["vitest.setup.ts"]`, tests in `frontend/__tests__/` (and `src/**/__tests__`). `vitest.setup.ts` starts the MSW node server (`src/mocks/node.ts`), stubs `ResizeObserver`/canvas/scroll, and mocks `react-i18next` so `t(key)` returns the key. `frontend/test-utils.tsx` provides a render helper with a fresh Redux store (`rootReducer`) and `QueryClient`.
- **E2E**: Playwright specs in `frontend/tests/` (`settings.spec.ts`, `redirect.spec.ts`, ...).
- **CI**: `.github/workflows/fe-unit-tests.yml` runs `npm ci`, `npm run build` and `npm run test:coverage` on Node 22 for changes under `frontend/**`. See [Testing and CI](21-Testing-and-CI.md).
- **Pre-commit**: husky (`frontend/.husky`) + lint-staged run ESLint, Prettier, `typecheck:staged` and the translation completeness check.

## Extension points

| To add | Where |
|---|---|
| A new page | Add a module under `src/routes/` and register it in `src/routes.ts` |
| A settings section | Add a child route under `settings` in `routes.ts` and a nav item in `OSS_NAV_ITEMS`/`SAAS_NAV_ITEMS` in `routes/settings.tsx` |
| A REST endpoint | Add a static method to the relevant class in `src/api/` and wrap it in a hook under `src/hooks/query` or `src/hooks/mutation` |
| Handling of a new event type | Add types in `src/types/core/`, a guard in `src/types/core/guards.ts`, and handling in `src/services/actions.ts`/`observations.ts` or chat rendering |
| A conversation side tab | Add the `ConversationTab` value in `state/conversation-slice.tsx`, a lazy import in `conversation-tab-content.tsx` and a nav entry in `conversation-tabs/` |
| A translation | Add the key to `src/i18n/translation.json` and run `npm run make-i18n` |
| Mock API behaviour | Add MSW handlers in `src/mocks/handlers.ts` (HTTP) or `src/mocks/handlers.ws.ts` (Socket.IO) |

## Key source files

| File | Role |
|---|---|
| `frontend/package.json` | Dependencies and scripts |
| `frontend/vite.config.ts` | Vite plugins, dev proxy, Vitest config |
| `frontend/react-router.config.ts` | SPA mode, `appDirectory: "src"`, build unpacking |
| `frontend/src/entry.client.tsx` | Hydration, providers, MSW and PostHog init |
| `frontend/src/root.tsx` | HTML layout |
| `frontend/src/routes.ts` | Route table |
| `frontend/src/routes/root-layout.tsx` | App shell, auth modals |
| `frontend/src/routes/conversation.tsx` | Conversation screen and provider tree |
| `frontend/src/store.ts` | Redux store |
| `frontend/src/query-client-config.ts` | TanStack `QueryClient` |
| `frontend/src/context/ws-client-provider.tsx` | Socket.IO client |
| `frontend/src/i18n/index.ts` | i18next setup |
| `frontend/scripts/make-i18n-translations.cjs` | Locale/enum generation |
| `openhands/server/listen.py`, `openhands/server/static.py` | Serving `frontend/build` |
