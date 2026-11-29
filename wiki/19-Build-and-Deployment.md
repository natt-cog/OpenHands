19-Build and Deployment
# Build and Deployment

# Development

- `Makefile`: `make build` (Python deps with Poetry, frontend with npm, pre-commit hooks), `make run` (backend on port 3000 plus the frontend dev server), `make start-backend`, `make start-frontend`, `make lint`, `make setup-config` (writes `config.toml`).
- `Development.md` describes the setup. `containers/dev/` has a dev container (`compose.yml`, `dev.sh`).
- Tests: `tests/unit`, `tests/runtime` (runs against real runtimes), `tests/e2e`; frontend tests with Vitest and Playwright.

# Container images

```mermaid
flowchart LR
    SRC[repository] --> APP[containers/app/Dockerfile: build frontend, install backend]
    APP --> IMG1[openhands app image]
    SRC --> RTB[runtime_build.py + Dockerfile.j2]
    RTB --> IMG2[runtime images ghcr.io/all-hands-ai/runtime]
    IMG1 -->|DockerRuntime via /var/run/docker.sock| IMG2
```

- `containers/app/`: `Dockerfile`, `entrypoint.sh` (creates the user, fixes Docker socket permissions) and `config.sh`. The image runs `uvicorn openhands.server.listen:app` on port 3000.
- `containers/runtime/`: notes and config for prebuilt runtime images. Images are usually built from the template (see 7.3).
- `containers/build.sh`: shared build script used by CI.
- `docker-compose.yml`: runs the app image with the Docker socket and `~/.openhands` mounted.

# Typical deployments

| Mode | Server | Runtime | Conversation manager |
|---|---|---|---|
| Local GUI (`openhands serve` or `docker run`) | App container | `DockerRuntime` (sibling containers) | `StandaloneConversationManager` |
| CLI (`openhands`) | none | `DockerRuntime` or `CLIRuntime` / `LocalRuntime` | — |
| Headless / CI (`python -m openhands.core.main`, resolver) | none | any | — |
| Kubernetes (`kind/` for local clusters) | App deployment | `KubernetesRuntime` | Standalone |
| Hosted SaaS | `enterprise/saas_server.py` | `RemoteRuntime` | Nested / clustered managers, Redis for Socket.IO |
