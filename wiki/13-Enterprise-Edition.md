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
