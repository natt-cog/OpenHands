5-Runtime Architecture
# Runtime Architecture

[Runtime](../openhands/runtime/base.py) turns supported actions into observations and provides workspace services such as copy, file access, and environment setup. It subscribes to the event stream unless constructed in a mode that disables subscription. It assigns an observation's cause and carries over tool metadata. Action eligibility and dispatch are separate from infrastructure provisioning.

## Runtime selection

[get_runtime_cls](../openhands/runtime/__init__.py) resolves `docker` (also `eventstream`), `remote`, `local`, `kubernetes`, and `cli`. It also attempts discovery under [third_party/runtime/impl](../third_party/runtime/impl) and supports a configured implementation resolved as a `Runtime` subclass. The application default is Docker; inspect the actual entry point when determining the effective runtime.

## Execution paths

- [Docker Runtime and Images](5.1-Docker-Runtime-and-Images.md)
- [Remote and Kubernetes Runtimes](5.2-Remote-and-Kubernetes-Runtimes.md)
- [Local and CLI Runtimes](5.3-Local-and-CLI-Runtimes.md)
- [Action Execution Service](5.4-Action-Execution-Service.md)
- [Runtime Plugins and Workspace Tools](5.5-Runtime-Plugins-and-Workspace-Tools.md)

## Runtime class hierarchy

```mermaid
classDiagram
    Runtime <|-- ActionExecutionClient
    Runtime <|-- CLIRuntime
    ActionExecutionClient <|-- DockerRuntime
    ActionExecutionClient <|-- LocalRuntime
    ActionExecutionClient <|-- RemoteRuntime
    ActionExecutionClient <|-- KubernetesRuntime
```

The built-in HTTP-backed adapters reuse the action execution protocol but own different environment lifecycles. `Runtime.on_event` bridges publication into dispatch; `_handle_action` supplies a timeout, selects the MCP or ordinary action path, handles execution errors, and correlates the result. Workspaces, action-server HTTP endpoints, public service ports and conversation event files are different resources. An implementation that changes provisioning need not change any model tool schemas.

| Key | Default | Effect |
| --- | --- | --- |
| `core.runtime` | `docker` | Selects the adapter. |
| `sandbox.timeout` | `120` seconds | Used for actions without their own timeout. |
| `sandbox.keep_runtime_alive` | `false` | Retention preference; behavior depends on adapter. |

See [OpenHandsConfig](../openhands/core/config/openhands_config.py), [SandboxConfig](../openhands/core/config/sandbox_config.py) and [config.template.toml](../config.template.toml). When a run is unhealthy, distinguish provisioning, readiness, action eligibility, and a returned action failure. Extensions should implement the ownership and cleanup of the resource they create, and preserve observation/cause behavior for clients.
