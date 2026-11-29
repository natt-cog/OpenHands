16-Frontend

# Frontend

The web UI lives in `frontend/`. It is a single-page application (SPA) built with React 19, React Router v7 in SPA mode (`ssr: false`), Vite 7, TypeScript, Tailwind CSS 4 and HeroUI. It talks to the Python server (see [Server](11-Server.md)) over REST, using an Axios client, and over Socket.IO, which streams agent events. In production the backend serves the built static files: `openhands/server/listen.py` mounts `SPAStaticFiles(directory='./frontend/build', html=True)` at `/`.

A separate React component library, `openhands-ui/` (npm package `@openhands/ui`), is described at the end of this page.

## Tech stack

| Concern | Library |
|---------|---------|
| Routing / app framework | `react-router` 7 with `@react-router/dev` (config file routes, SPA mode) |
| Server state / caching | `@tanstack/react-query` 5 |
| Client state | `@reduxjs/toolkit` + `react-redux` (`src/store.ts`) |
| HTTP | `axios` (`src/api/open-hands-axios.ts`) |
| Realtime | `socket.io-client` |
| UI components | `@heroui/react`, Tailwind CSS 4, `lucide-react`, `react-icons` |
| Terminal / editor | `@xterm/xterm`, `@monaco-editor/react` |
| Markdown | `react-markdown`, `remark-gfm`, `remark-breaks`, `react-syntax-highlighter` |
| i18n | `i18next`, `react-i18next`, `i18next-http-backend`, `i18next-browser-languagedetector` |
| Analytics | `posthog-js` |
| Billing (SaaS) | `@stripe/react-stripe-js` |
| Tests | `vitest` + Testing Library (unit), `msw` (mocks), `@playwright/test` (e2e) |

## Directory layout (`frontend/src`)

| Path | Contents |
|------|----------|
| `entry.client.tsx` | Client bootstrap: optional MSW worker, Redux `Provider`, `QueryClientProvider`, `HydratedRouter`, PostHog init |
| `root.tsx` | HTML `Layout`, `<Toaster />`, top-level `<Outlet />` |
| `routes.ts` | Route table (React Router config) |
| `routes/` | Route modules plus lazy-loaded conversation tab modules |
| `api/` | REST clients: `open-hands.ts` (main `OpenHands` class), `open-hands-axios.ts`, `auth-service/`, `git-service/`, `option-service/`, `user-service/`, `suggestions-service/`, `secrets-service.ts`, `api-keys.ts`, `invariant-service.ts` |
| `settings-service/` | `SettingsService` for `/api/settings` |
| `context/` | `ws-client-provider.tsx` (Socket.IO client), `conversation-subscriptions-provider.tsx` (multiple sockets), `scroll-context.tsx` |
| `hooks/query/`, `hooks/mutation/` | React Query hooks, one per endpoint (e.g. `use-settings.ts`, `use-active-conversation.ts`, `use-create-conversation.ts`) |
| `hooks/` | Other hooks: `use-handle-ws-events.ts`, `use-terminal.ts`, `use-auto-login.ts`, `use-auth-callback.ts`, ... |
| `state/` | Redux slices |
| `services/` | Event handling: `actions.ts`, `observations.ts`, `chat-service.ts`, `agent-state-service.ts`, `terminal-service.ts`, `settings.ts` (`DEFAULT_SETTINGS`) |
| `types/` | Event and domain types. `types/core/` holds `OpenHandsAction`/`OpenHandsObservation` types and type guards (`guards.ts`) |
| `components/features/` | Feature components: `chat`, `conversation`, `conversation-panel`, `terminal`, `browser`, `jupyter`, `diff-viewer`, `files`, `settings`, `sidebar`, `home`, `microagent-management`, `payment`, `analytics`, `waitlist`, `guards`, `maintenance`, `trajectory`, ... |
| `components/shared/` | Reusable components: buttons, inputs, modals, loaders, badges |
| `ui/` | Small UI building blocks (`card`, `typography`, `context-menu`) |
| `i18n/` | `index.ts`, `translation.json` (all languages), `declaration.ts` (generated `I18nKey` enum) |
| `mocks/` | MSW handlers for REST and Socket.IO |
| `utils/` | Helpers (`feature-flags.ts`, `local-storage.ts`, `error-handler.ts`, ...) |
| `wrapper/event-handler.tsx` | Runs `useHandleWSEvents` and `useHandleRuntimeActive` inside a conversation |
| `query-client-config.ts` | Shared `QueryClient` with global error toasts and 401 handling |
| `store.ts` | Redux root reducer and store |

## Routes

`src/routes.ts`:

```mermaid
flowchart TD
    RL["routes/root-layout.tsx"] --> H["/ home.tsx"]
    RL --> TOS["/accept-tos"]
    RL --> S["/settings settings.tsx"]
    S --> S1["index: llm-settings"]
    S --> S2["mcp"]
    S --> S3["user"]
    S --> S4["integrations: git-settings"]
    S --> S5["app"]
    S --> S6["billing"]
    S --> S7["secrets"]
    S --> S8["api-keys"]
    RL --> C["/conversations/:conversationId"]
    RL --> M["/microagent-management"]
```

- `root-layout.tsx` renders the `Sidebar` and the auth, re-auth, analytics consent and payment setup modals, the `EmailVerificationGuard` and the `MaintenanceBanner`. It runs `useIsAuthed`, `useConfig`, `useSettings`, `useAutoLogin`, `useAuthCallback`, `useMigrateUserConsent` and `useBalance`. It also syncs the i18n language with the `LANGUAGE` setting.
- `home.tsx`: repository picker, suggested tasks and conversation launcher.
- `conversation.tsx`: wraps the page in `<WsClientProvider conversationId>` and `<ConversationSubscriptionsProvider>`, mounts `EventHandler`, and renders `ConversationMain`, `ConversationName` and `ConversationTabs`. On mount it resets Redux state (`clearTerminal`, `clearJupyter`, `resetConversationState`, `setCurrentAgentState(LOADING)`). If the conversation is not running, it calls `OpenHands.startConversation`.
- Conversation tabs are route-style modules loaded with `React.lazy` in `components/features/conversation/conversation-tabs/conversation-tab-content.tsx`: `changes-tab.tsx` (git diff), `browser-tab.tsx`, `jupyter-tab.tsx`, `served-tab.tsx` (app preview) and `vscode-tab.tsx`. They are not entries in `routes.ts`.
- The `billing` and `api-keys` settings pages only matter in SaaS mode. Which pages are visible depends on `APP_MODE` and the feature flags from `/api/options/config`.

## REST layer

`openHands` (in `src/api/open-hands-axios.ts`) is an Axios instance with `baseURL = <protocol>//<VITE_BACKEND_BASE_URL or window.location.host>`. A response interceptor reloads the page when it sees a 403 containing `EmailNotVerifiedError`.

The `OpenHands` class (`src/api/open-hands.ts`) groups the conversation endpoints as static methods:

| Method | Endpoint |
|--------|----------|
| `createConversation` | `POST /api/conversations` (repository, git_provider, selected_branch, initial_user_msg, suggested_task, conversation_instructions, create_microagent) |
| `getUserConversations`, `searchConversations` | `GET /api/conversations` |
| `getConversation`, `updateConversation`, `deleteUserConversation` | `/api/conversations/{id}` |
| `startConversation`, `stopConversation` | `POST /api/conversations/{id}/start` and `/stop` |
| `getFiles`, `getFile`, `uploadFiles`, `getWorkspaceZip` | conversation file endpoints |
| `getGitChanges`, `getGitChangeDiff` | git change endpoints |
| `getVSCodeUrl`, `getWebHosts`, `getRuntimeId`, `getMicroagents`, `getMicroagentPrompt`, `getTrajectory` | runtime info |
| `submitFeedback`, `submitConversationFeedback`, `getBatchFeedback` | feedback |
| `createCheckoutSession`, `createBillingSessionResponse`, `getBalance`, `getSubscriptionAccess` | billing (SaaS) |

Per-conversation endpoints go through `getConversationUrl(conversationId)`. When the server returned a `url` for the conversation (for example a nested runtime in SaaS, see [Enterprise Server](18-Enterprise-Server.md)), that URL is used instead of `/api/conversations/{id}`. `getConversationHeaders()` adds `X-Session-API-Key` from `session_api_key`. `setCurrentConversation` stores the active conversation for this purpose.

Other services: `SettingsService` (`/api/settings`), `OptionService` (`/api/options/models`, `/agents`, `/security-analyzers`, `/config`), `AuthService` (`/api/authenticate`, logout), `UserService` (`/api/user/info`), the git service (repositories, branches, installations), `SecretsService` (`/api/secrets`), API keys (`/api/keys`), `SuggestionsService` (`/api/user/suggested-tasks`), and `InvariantService` (`/api/security/*`, used by the Invariant security analyzer UI, see [Security Analyzers and Confirmation Mode](10-Security-Analyzers-and-Confirmation-Mode.md)). The REST routes are described in [Application and REST Routes](11.1-Application-and-REST-Routes.md).

## State management

The frontend uses two state systems with different jobs.

**React Query** holds server state. Each endpoint has a hook in `hooks/query` or `hooks/mutation`, with query keys such as `["user", "authenticated"]`, `["user", "conversation", id]`, `["file_changes", id]` and `["file_diff", id, path]`. `query-client-config.ts` sets global `QueryCache` and `MutationCache` `onError` handlers: they show a toast once per message within 3 s (unless `meta.disableToast` is set), and invalidate `["user", "authenticated"]` on a 401. `useSettings` maps the snake_case API settings to an UPPER_CASE `Settings` object, with defaults from `DEFAULT_SETTINGS`.

**Redux** holds client and UI state that comes from the event stream. The slices are combined in `src/store.ts`:

| Slice key | File | Holds |
|-----------|------|-------|
| `agent` | `state/agent-slice.tsx` | `curAgentState` (an `AgentState`) |
| `cmd` | `state/command-slice.ts` | Terminal commands and outputs |
| `jupyter` | `state/jupyter-slice.ts` | IPython cells |
| `browser` | `state/browser-slice.ts` | Current URL and screenshot |
| `code` | `state/code-slice.ts` | Editor code and path |
| `fileState` | `state/file-state-slice.ts` | File change state |
| `initialQuery` | `state/initial-query-slice.ts` | Initial prompt and attachments |
| `securityAnalyzer` | `state/security-analyzer-slice.ts` | Logs for actions with risk |
| `status` | `state/status-slice.ts` | `curStatusMessage` (runtime status updates) |
| `metrics` | `state/metrics-slice.ts` | Cost and token usage |
| `microagentManagement` | `state/microagent-management-slice.tsx` | Microagent management UI state |
| `conversation` | `state/conversation-slice.tsx` | Conversation UI state (images, files, panel toggles) |
| `eventMessage` | `state/event-message-slice.tsx` | Event message UI state |

## Realtime event handling

```mermaid
sequenceDiagram
    participant UI as Chat UI
    participant WS as WsClientProvider
    participant SIO as Socket.IO server
    participant SVC as services/actions.ts
    participant RX as Redux store
    participant RQ as React Query
    UI->>WS: send(createChatMessage(...))
    WS->>SIO: emit("oh_user_action", event)
    SIO-->>WS: "oh_event" (action / observation / status_update)
    WS->>SVC: handleAssistantMessage(event)
    SVC->>RX: dispatch(appendInput, setMetrics, setCurStatusMessage, ...)
    WS->>WS: append to events / parsedEvents state
    WS->>RQ: invalidate file_changes / file_diff on edits
```

`WsClientProvider` (`src/context/ws-client-provider.tsx`):

- Connects only after the conversation is loaded (`status === "RUNNING"` or a `runtime_status` is present). It calls `io(baseUrl, { transports: ["websocket"], path, query })`. The query contains `latest_event_id` (default -1), `conversation_id`, `providers_set` and `session_api_key`. Socket.IO cannot send custom headers, so the key goes in the query.
- If the conversation has an absolute `url`, the socket host and path are taken from it (`<prefix>/socket.io`). Otherwise it uses the current host and `/socket.io`.
- Listens for `connect`, `oh_event`, `connect_error`, `connect_failed` and `disconnect`. On disconnect it stores `latest_event_id` in the query so the reconnect only replays newer events (the server-side replay is described in [Sessions and Conversation Management](11.2-Sessions-and-Conversation-Management.md)).
- `send(event)` emits `oh_user_action`. User messages are built with `createChatMessage` (`action: "message"`, `args: {content, image_urls, file_urls, timestamp}`). Agent state changes use `generateAgentStateChangeEvent`.
- Exposes `{ webSocketStatus, isLoadingMessages, events, parsedEvents, send }` through `useWsClient()`. `parsedEvents` holds only events that pass the `isOpenHandsAction`/`isOpenHandsObservation` guards. `useRate({ threshold: 250 })` detects bulk history replay, so caches are not refetched during the replay.
- Error status updates and `AgentStateChangedObservation(error)` set the error banner (`useWSErrorMessage`) and are tracked with `trackError`.

`services/actions.ts` `handleAssistantMessage` sends messages by kind: `handleActionMessage` (Redux updates for run/IPython commands, metrics, and security-analyzer input for risky actions), `handleObservationMessage` (`services/observations.ts`), and `handleStatusMessage`. `useHandleWSEvents` shows toasts for error events and pauses the agent on some errors. The event JSON format is described in [Event Serialization](3.4-Event-Serialization.md).

`ConversationSubscriptionsProvider` opens extra Socket.IO connections for several conversations at once. The microagent management flow uses it through `use-create-conversation-and-subscribe-multiple.ts` to track background conversations that create microagents.

## Internationalization

- All strings live in `src/i18n/translation.json` as `{ KEY: { en, ja, zh-CN, ... } }`.
- `npm run make-i18n` (`scripts/make-i18n-translations.cjs`) splits this file into `public/locales/<lang>/translation.json`, which `i18next-http-backend` loads at runtime. It also generates `src/i18n/declaration.ts` (the `I18nKey` enum). This script runs before `dev`, `build`, `lint` and coverage.
- `src/i18n/index.ts` lists `AvailableLanguages` (en, ja, zh-CN, zh-TW, ko-KR, no, ar, de, fr, it, pt, es, tr, uk) and sets `supportedLngs` with `nonExplicitSupportedLngs: false`.

## Mocks (MSW)

`src/mocks/` contains Mock Service Worker handlers:

- `handlers.ts` combines REST handlers for options, settings, conversations, auth, git repositories (`git-repository-handlers.ts`), billing, secrets, files and suggested tasks.
- `handlers.ws.ts` uses `ws.link("ws://<host>/socket.io")` with `@mswjs/socket.io-binding`. It replays `SESSION_HISTORY` from `session-history.mock.ts` and responds to `oh_user_action`.
- `browser.ts` (`setupWorker`) is started by `entry.client.tsx` when `NODE_ENV=development` and `VITE_MOCK_API=true`. `node.ts` (`setupServer`) is used in Vitest.

## Build, dev and configuration

| Script | Purpose |
|--------|---------|
| `npm run dev` | `react-router dev` against a real backend (`VITE_MOCK_API=false`) |
| `npm run dev:mock` / `dev:mock:saas` | Use MSW mocks, in OSS or SaaS mode (`VITE_MOCK_SAAS`) |
| `npm run build` | `react-router build`. `react-router.config.ts` `buildEnd` moves `build/client/*` up into `build/` |
| `npm run start` | `sirv-cli build/ --single` |
| `npm test`, `test:coverage` | Vitest (jsdom, `vitest.setup.ts`, excludes `tests/`) |
| `npm run test:e2e` | Playwright (`playwright.config.ts`, specs in `frontend/tests/`) |
| `npm run lint`, `typecheck` | `react-router typegen && tsc`, ESLint, Prettier |

`vite.config.ts` reads these environment variables:

| Variable | Default | Use |
|----------|---------|-----|
| `VITE_BACKEND_HOST` | `127.0.0.1:3000` | Dev proxy target for `/api`, `/ws`, `/socket.io` |
| `VITE_USE_TLS` | `false` | Use https/wss for the proxy |
| `VITE_FRONTEND_PORT` | `3001` | Dev server port |
| `VITE_INSECURE_SKIP_VERIFY` | `false` | Skip proxy TLS verification |
| `VITE_BACKEND_BASE_URL` | page host | Axios and Socket.IO host at runtime |
| `VITE_MOCK_API`, `VITE_MOCK_SAAS` | `false` | Enable MSW mocks |

Path alias `#/` points to `src/` (`vite-tsconfig-paths`). SVGs are imported as components with `vite-plugin-svgr`. Node 22 or newer is required (`engines`).

Runtime config comes from `GET /api/options/config` (`useConfig`): `APP_MODE` (`"oss"` or `"saas"`), `POSTHOG_CLIENT_KEY`, `FEATURE_FLAGS` and similar values. `utils/feature-flags.ts` adds local flags read from `localStorage` (`BILLING_SETTINGS`, `HIDE_LLM_SETTINGS`, `VSCODE_IN_NEW_TAB`, `ENABLE_TRAJECTORY_REPLAY`, ...).

## Tests

- Unit and component tests: `frontend/__tests__/` (`api`, `components`, `context`, `hooks`, `routes`, `services`, `utils`, `i18n`) plus colocated `src/**/__tests__`. They use `test-utils.tsx` (render helpers with the Redux store, `QueryClient` and router) and the MSW node server.
- E2E: `frontend/tests/*.spec.ts` with Playwright.

See [Evaluation and Testing](19-Evaluation-and-Testing.md).

## `openhands-ui/` component library

`openhands-ui/` is a separate package, `@openhands/ui` (MIT, version `1.0.0-beta.x`). It exports reusable, Tailwind-styled React components from `components/`: `accordion`, `button`, `checkbox`, `chip`, `dialog`, `divider`, `icon`, `input`, `interactive-chip`, `radio-group`, `scrollable`, `select`, `spinner`, `tabs`, `toast`, `toggle`, `tooltip` and `typography`. Design tokens are in `tokens.css`. It is built with Vite and `vite-plugin-dts` into `dist/`, documented with Storybook 9, tested with Vitest, and uses Bun (`bun.lock`). React 19 is a peer dependency. Publishing steps are in `openhands-ui/PUBLISHING.md`. The main `frontend/` app does not currently import it; it is kept as a standalone design-system package.
