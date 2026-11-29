13-Enterprise Edition
# Enterprise Edition

[enterprise/saas_server.py](../enterprise/saas_server.py) builds on the base FastAPI and Socket.IO application and adds hosted features. The [enterprise README](../enterprise/README.md) documents its distinct license. This is not required for the base application or direct agent execution.

## Hosted components

| Concern | Implementation |
| --- | --- |
| Composition and configuration | [SaaSServerConfig](../enterprise/server/config.py), `saas_server.py` |
| SaaS identity, provider tokens, and account authentication | [server/auth](../enterprise/server/auth) |
| Billing, API keys, metrics and integration endpoints | [server/routes](../enterprise/server/routes), [integrations](../enterprise/integrations) |
| Hosted stores and schema | [storage](../enterprise/storage), [migrations](../enterprise/migrations) |
| Asynchronous callback and maintenance processing | [conversation_callback_processor](../enterprise/server/conversation_callback_processor), [maintenance_task_processor](../enterprise/server/maintenance_task_processor) |

## Interaction with core

The enterprise server extends the base app, selects hosted implementations through configuration, and adds routers and middleware. Hosted integrations can start or react to conversations; the core agent execution still follows the controller/event/runtime split. App mode and configuration affect route registration, provider availability, and frontend feature flags.

## Hosted request and state flow

```mermaid
flowchart LR
    U["Hosted user or provider webhook"] --> A["SaaS server routes and auth"]
    A --> C["Base conversation APIs"]
    C --> M["Configured conversation manager"]
    M --> R["Core agent and runtime"]
    C --> D["Hosted settings and metadata stores"]
    A --> W["Callbacks and maintenance"]
    W --> D
```

[server/config.py](../enterprise/server/config.py) provides configuration that substitutes hosted auth, stores and other components through the base server's extension mechanism. [SaasSettingsStore.load](../enterprise/storage/saas_settings_store.py) handles hosted model/settings resolution and migration paths; `store` writes preference data. [SaasConversationStore](../enterprise/storage/saas_conversation_store.py) maps persisted metadata to the base conversation API with save/get/search operations. Hosted SQL data and low-level event artifacts need not have the same retention policy or physical location.

The startup module reuses base app/socket setup, patches the MCP service where required, installs hosted auth/account and billing surfaces, and conditionally adds provider integration routers. Background callbacks and maintenance are not additional agent decision loops. They consume hosted lifecycle/workflow state and interact with provider APIs or stores.

| Key | Base default | Effect |
| --- | --- | --- |
| `OPENHANDS_CONFIG_CLS` | Unset | Selects the hosted config implementation when deploying enterprise. |
| `core.runtime` | `docker` | Can be changed independently from selecting hosted auth and persistence. |
| `core.file_store` | `local` | Low-level artifact store; typed SaaS stores are configured separately. |
| `core.max_concurrent_conversations` | `3` | Base per-user concurrency setting subject to deployment config. |

See [ServerConfig](../openhands/server/config/server_config.py), [OpenHandsConfig](../openhands/core/config/openhands_config.py), and [config.template.toml](../config.template.toml) for base settings; hosted values are defined by enterprise configuration. Diagnose identity, account entitlement, billing and provider callback failures separately from model or workspace errors. A hosted store change should preserve the base interface and use the enterprise migrations/tests that own that schema. A new webhook integration should not require changes to the generic agent controller.
