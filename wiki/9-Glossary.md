9-Glossary
# Glossary

| Term | Meaning | See |
| --- | --- | --- |
| Action | Event that asks for something to happen (`CmdRunAction`, `FileEditAction`, `MessageAction`, ...) | [2.5](2.5-Events-Actions-and-Observations.md) |
| Observation | Event describing a result (`CmdOutputObservation`, `ErrorObservation`, ...) | [2.5](2.5-Events-Actions-and-Observations.md) |
| EventStream | Ordered, persisted pub/sub log connecting controller, runtime, memory and server | [2.5](2.5-Events-Actions-and-Observations.md) |
| EventSource | `AGENT`, `USER` or `ENVIRONMENT` origin of an event | [2.5](2.5-Events-Actions-and-Observations.md) |
| AgentController | Runs the agent step loop, manages `State`, delegation, limits and stuck detection | [2.1](2.1-AgentController-and-State-Management.md) |
| State | Per-session agent state (history, iteration/budget flags, metrics), pickled to `agent_state.pkl` | [2.1](2.1-AgentController-and-State-Management.md) |
| AgentState | Lifecycle value such as `RUNNING`, `AWAITING_USER_INPUT`, `FINISHED`, `ERROR` | [2.1](2.1-AgentController-and-State-Management.md) |
| Agent | Policy that turns `State` into the next `Action`; registered by name | [2.2](2.2-Agents-agenthub.md) |
| CodeActAgent | Default agent that acts through tool/function calls (bash, IPython, editor, browser, MCP) | [2.2.1](2.2.1-CodeAct-Tools-and-Function-Calling.md) |
| Delegation | An agent starting a sub-agent via `AgentDelegateAction` | [2.1](2.1-AgentController-and-State-Management.md) |
| Microagent | Markdown knowledge/task snippet injected into prompts (repo, knowledge, task) | [2.2.2](2.2.2-Prompts-and-Microagents.md) |
| Recall | `RecallAction` → `RecallObservation` flow through which `Memory` adds workspace info and microagent knowledge | [2.4](2.4-Memory-and-Condensers.md) |
| Condenser | Strategy that shrinks history to fit the context window | [2.4](2.4-Memory-and-Condensers.md) |
| LLM / LLMRegistry | LiteLLM wrapper with retries, metrics, function-call conversion; registry of per-service LLMs | [2.3](2.3-LLM-Layer.md) |
| Security analyzer / risk | Component assigning `ActionSecurityRisk` (LOW/MEDIUM/HIGH) | [2.6](2.6-Security-Analyzers.md) |
| Confirmation mode | User must approve risky actions (`AWAITING_USER_CONFIRMATION`) | [2.6](2.6-Security-Analyzers.md) |
| Runtime | Sandbox backend that executes actions (Docker, remote, Kubernetes, local, CLI, ...) | [3](3-Runtime-and-Sandboxing.md) |
| Action execution server | FastAPI server inside the sandbox (`/execute_action`) | [3.1](3.1-Action-Execution-Protocol.md) |
| Runtime image | Docker image built from a base image + OpenHands code (`Dockerfile.j2`) | [3.3](3.3-Runtime-Image-Building.md) |
| Plugin | Sandbox add-on (Jupyter, AgentSkills, VSCode) | [3.5](3.5-Plugins-Jupyter-VSCode-AgentSkills-Browser.md) |
| MCP | Model Context Protocol; external tool servers (SSE, SHTTP, stdio) | [3.6](3.6-MCP-Integration.md) |
| Conversation | A user-facing session with ID, metadata, event log and runtime | [4.2](4.2-Sessions-and-Conversation-Management.md) |
| ConversationManager | Server component owning running conversations (standalone, nested, clustered) | [4.2](4.2-Sessions-and-Conversation-Management.md) |
| AgentSession | Per-conversation object wiring runtime, memory and controller | [4.2](4.2-Sessions-and-Conversation-Management.md) |
| `oh_event` / `oh_user_action` | Socket.IO events server→client and client→server | [4.3](4.3-WebSocket-Event-Channel.md) |
| Settings / UserSecrets | Per-user configuration and secrets (provider tokens, custom secrets) | [4.4](4.4-Settings-Secrets-and-User-Auth.md) |
| UserAuth | Pluggable per-request authentication (`DefaultUserAuth`, `SaasUserAuth`) | [4.4](4.4-Settings-Secrets-and-User-Auth.md) |
| FileStore | Storage backend (local, S3, GCS, memory, web hook) | [4.5](4.5-Storage-Layer.md) |
| AppMode | `oss` or `saas` | [4.1](4.1-App-Setup-Middleware-and-Routes.md) |
| ProviderHandler | Aggregates GitHub/GitLab/Bitbucket services | [6.1](6.1-Git-Provider-Services.md) |
| Resolver | Headless issue/PR fixing pipeline | [6.2](6.2-Issue-Resolver.md) |
| `run_controller` | Headless entry point used by CLI tools, resolver and evaluation | [6.3](6.3-CLI-and-Headless-Mode.md) |
| EvalOutput | One benchmark instance result in `output.jsonl` | [7](7-Evaluation-Harness.md) |
| `TEST_RUNTIME` | Env var choosing the runtime for `tests/runtime` | [8.3](8.3-Test-Suites.md) |
