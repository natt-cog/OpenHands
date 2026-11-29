9-Entry Points
# Entry Points

OpenHands exposes interactive terminal, Web, and direct execution entry points. These differ in how the first task is supplied, user feedback is collected, and the session is hosted; they reuse the agent, model and event abstractions.

| Mode | Primary entry |
| --- | --- |
| Console command | [pyproject.toml](../pyproject.toml) maps `openhands` to `openhands.cli.entry:main` |
| Self-hosted Web server | [openhands.server.listen:app](../openhands/server/listen.py) |
| Direct controller | [run_controller](../openhands/core/main.py) |
| Benchmark or automation | [evaluation](../evaluation), [resolver](../openhands/resolver) |

See [CLI](9.1-CLI.md) and [Headless Execution](9.2-Headless-Execution.md) for how the direct and interactive paths differ.

## Selection paths

```mermaid
flowchart LR
    P["Installed openhands command"] --> I["Interactive CLI"]
    P --> S["serve GUI launcher"]
    S --> W["Web application"]
    B["Benchmark or direct caller"] --> H["run_controller"]
    I --> C["Shared agent and runtime factories"]
    W --> C
    H --> C
```

[entry.py](../openhands/cli/entry.py) injects the default CLI subcommand and dispatches `serve` to the GUI launcher. A direct runner can receive an already-constructed runtime or memory object, while the Web layer manages active conversations and reconnectable transport. All eventually initialize a model registry and agent, but the settings/context supplied to those factories can differ.

| Key | Default | Effect |
| --- | --- | --- |
| `core.runtime` | `docker` | Shared schema fallback, not the final choice for every interactive invocation. |
| `core.default_agent` | `CodeActAgent` | Shared default agent selection. |
| `core.cli_multiline_input` | `false` | Direct-run input preference where a human prompt is used. |

Defaults come from [OpenHandsConfig](../openhands/core/config/openhands_config.py) and [config.template.toml](../config.template.toml). Resolve argument/entry-point failures before diagnosing provider or runtime health. For a new launcher, translate input into ordinary actions and reuse core composition rather than introducing parallel output schemas.
