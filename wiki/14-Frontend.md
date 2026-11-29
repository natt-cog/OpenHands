14-Frontend
# Frontend

`frontend/` is a React 19 single-page app built with Vite and React Router 7 (framework mode). The backend serves the build from `frontend/build`.

# Stack

| Concern | Library |
|---|---|
| Routing | `react-router` 7 (`src/routes.ts`) |
| Server state | `@tanstack/react-query` (`src/hooks/query/*`, `src/hooks/mutation/*`) |
| Client state | Redux Toolkit slices (`src/state/*`) |
| Realtime | `socket.io-client` (`src/context/ws-client-provider.tsx`) |
| HTTP | `axios` (`src/api/open-hands-axios.ts`) |
| Terminal / editor | `@xterm/xterm`, `@monaco-editor/react` |
| Styling | Tailwind CSS 4, `@openhands/ui` components |
| i18n | `i18next` (`src/i18n`) |
| Analytics | `posthog-js` (opt-in) |
| Tests | Vitest, MSW mocks (`src/mocks`), Playwright |

# Routes

```mermaid
flowchart TD
    ROOT[root-layout.tsx] --> HOME[/ home.tsx: repo picker, suggested tasks, conversation list/]
    ROOT --> TOS[/accept-tos/]
    ROOT --> CONV[/conversations/:conversationId conversation.tsx/]
    ROOT --> MM[/microagent-management/]
    ROOT --> SET[/settings/]
    SET --> S1[index: llm-settings]
    SET --> S2[mcp]
    SET --> S3[user]
    SET --> S4[integrations: git-settings]
    SET --> S5[app]
    SET --> S6[billing]
    SET --> S7[secrets]
    SET --> S8[api-keys]
    CONV --> TABS[chat + tabs: changes, vscode, browser, jupyter, served, terminal]
```

# Data flow in a conversation

```mermaid
sequenceDiagram
    participant P as Conversation page
    participant WS as WsClientProvider
    participant S as Server
    participant R as Redux / React Query
    P->>WS: mount(conversationId)
    WS->>S: io(baseUrl, query: conversation_id, latest_event_id, session_api_key)
    S-->>WS: oh_event (history, then live)
    WS->>R: update slices (agent state, command output, browser, jupyter, metrics, status)
    WS->>P: parsed events -> chat messages
    P->>WS: send(message)
    WS->>S: emit oh_user_action
    P->>S: REST via api/open-hands.ts (files, git changes, vscode-url, web-hosts)
```

- `src/api/open-hands.ts` (`OpenHands` class) wraps the REST endpoints in 9.1. `git-service`, `secrets-service`, `option-service`, `user-service`, `auth-service`, `suggestions-service` and `invariant-service.ts` cover the other route groups.
- Redux slices: `agent-slice` (agent state), `command-slice` (terminal), `browser-slice`, `jupyter-slice`, `code-slice`, `file-state-slice`, `metrics-slice` (cost), `status-slice`, `security-analyzer-slice`, `conversation-slice`, `initial-query-slice`, `event-message-slice`, `microagent-management-slice`.
- `conversation-subscriptions-provider.tsx` can keep several conversation sockets open, for example for microagent management.

# `openhands-ui`

`openhands-ui/` is the separate `@openhands/ui` package (MIT, built with Vite and Bun). It contains design tokens (`tokens.css`) and components: accordion, button, checkbox, chip, dialog, divider, icon, input, interactive-chip, radio-group, scrollable, select, spinner, tabs, toast, toggle, tooltip, typography. The frontend uses it as a dependency.
