8-Web Frontend
# Web Frontend

[frontend](../frontend) is a TypeScript/React Web application built with React Router. [routes.ts](../frontend/src/routes.ts) maps the home page, conversation, settings, and microagent management; the root layout establishes common providers. [open-hands.ts](../frontend/src/api/open-hands.ts) and the [API directory](../frontend/src/api) wrap backend HTTP resources.

## State and presentation

[store.ts](../frontend/src/store.ts) assembles Redux slices for application state; [query-client-config.ts](../frontend/src/query-client-config.ts) configures React Query for server data. The two serve different purposes: real-time event-derived state can update immediately while HTTP queries handle refetchable metadata and resources. Routes compose interaction components, and localized text lives under [i18n](../frontend/src/i18n).

- [Conversation UI and State](8.1-Conversation-UI-and-State.md)
- [Shared UI and Settings](8.2-Shared-UI-and-Settings.md)
