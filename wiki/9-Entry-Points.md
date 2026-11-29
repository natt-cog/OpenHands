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
