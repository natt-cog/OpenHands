22-Deployment

# Deployment

This page describes how OpenHands is packaged and run outside a developer checkout. It covers the container images, the build script and registry tags, Docker Compose, the containerised dev environment, the Kind/mirrord Kubernetes sandbox, and the Makefile targets that tie these together. For local source builds, see [Development Setup and Build](1.2-Development-Setup-and-Build.md). For how sandbox images are generated, see [Runtime Image Builder](9.3-Runtime-Image-Builder.md). For the hosted SaaS server, see [Enterprise SaaS Server](19-Enterprise-SaaS-Server.md).

## Deployment topology

A deployed OpenHands always has two kinds of containers:

1. **The app container** (`openhands` image). It runs the FastAPI + Socket.IO server (`openhands.server.listen:app`) and serves the built frontend.
2. **One sandbox per conversation** (`runtime` image). The app starts it through the selected runtime, which defaults to `DockerRuntime` talking to the host Docker daemon through the mounted socket. See [Runtime](9-Runtime.md).

```mermaid
flowchart LR
    U["Browser"] -- "HTTP / WebSocket :3000" --> APP
    subgraph Host["Docker host"]
        APP["openhands-app container<br/>uvicorn openhands.server.listen:app"]
        SOCK["/var/run/docker.sock"]
        ST["~/.openhands -> /.openhands<br/>(FILE_STORE_PATH)"]
        WS["$WORKSPACE_BASE -> /opt/workspace_base"]
        RT1["runtime container<br/>action_execution_server"]
        RT2["runtime container ..."]
    end
    APP -- "docker API" --> SOCK
    SOCK --> RT1
    SOCK --> RT2
    APP -- "HTTP (host.docker.internal)" --> RT1
    APP --- ST
    WS -. "mounted into sandbox" .-> RT1
```

## Container images

| Image | Source | Registry (from `config.sh`) | Contents |
|---|---|---|---|
| `openhands` (app) | `containers/app/Dockerfile` | `ghcr.io/all-hands-ai/openhands` | Python backend + built frontend |
| `runtime` (sandbox) | Generated into `containers/runtime/` by `openhands/runtime/utils/runtime_build.py` | `ghcr.io/all-hands-ai/runtime` (override: `OH_RUNTIME_RUNTIME_IMAGE_REPO`) | Base image + micromamba env + OpenHands source + action execution server |
| `enterprise` (SaaS) | `enterprise/Dockerfile` | built in `ghcr-build.yml` | App image + SaaS deps + `enterprise/` code |
| `openhands:dev` | `containers/dev/Dockerfile` | local only | Docker-in-Docker dev toolchain |

### App image (`containers/app/Dockerfile`)

This is a multi-stage build:

| Stage | Base | Work done |
|---|---|---|
| `frontend-builder` | `node:24.3.0-bookworm-slim` | `npm ci` and `npm run build` of `frontend/` |
| `backend-builder` | `python:3.12.10-slim` (`base`) | Installs Poetry, then `poetry install` into `/app/.venv` |
| `openhands-app` | `base` | Creates the `openhands` user (`OPENHANDS_USER_ID=42420`), copies the venv, `microagents/`, `openhands/` (with `openhands/runtime/plugins` at mode 777), `pyproject.toml`, `poetry.lock`, `README.md`, `MANIFEST.in`, `LICENSE`, the frontend build (`./frontend/build`), and `entrypoint.sh`, runs `openhands/core/download.py`, then sets `ENTRYPOINT` and `CMD` |

The runtime defaults are baked in as `ENV`:

| Variable | Value | Meaning |
|---|---|---|
| `RUN_AS_OPENHANDS` | `true` | Run the sandbox as user `openhands` |
| `OPENHANDS_USER_ID` | `42420` | UID of the in-image `openhands` user |
| `SANDBOX_LOCAL_RUNTIME_URL` | `http://host.docker.internal` | How the app reaches sandboxes started on the host daemon |
| `USE_HOST_NETWORK` | `false` | Sandbox networking mode |
| `WORKSPACE_BASE` | `/opt/workspace_base` | Mount point of the user workspace inside the app |
| `SANDBOX_USER_ID` | `0` | UID to run the server as (see entrypoint) |
| `FILE_STORE` / `FILE_STORE_PATH` | `local` / `/.openhands` | Settings, conversations, and events storage (see [Storage](11-Storage.md)) |
| `INIT_GIT_IN_EMPTY_WORKSPACE` | `1` | Run `git init` in empty workspaces |
| `OPENHANDS_BUILD_VERSION` | build arg (`dev` by default) | Version string exposed by the app |

The container command is:

```text
ENTRYPOINT ["/app/entrypoint.sh"]
CMD ["uvicorn", "openhands.server.listen:app", "--host", "0.0.0.0", "--port", "3000"]
```

`openhands/server/listen.py` mounts the static frontend (`./frontend/build`) only when `SERVE_FRONTEND` is `true`, which is the default. It adds `LocalhostCORSMiddleware`, `CacheControlMiddleware`, and `RateLimitMiddleware` (`InMemoryRateLimiter(requests=10, seconds=1)`), and wraps everything in `socketio.ASGIApp(sio, other_asgi_app=base_app)`. See [Server](10-Server.md).

### Entrypoint (`containers/app/entrypoint.sh`)

```mermaid
stateDiagram-v2
    [*] --> CheckNoSetup
    CheckNoSetup --> RunDirect: NO_SETUP == true
    CheckNoSetup --> CheckRoot: otherwise
    CheckRoot --> Fail: uid != 0
    CheckRoot --> CheckUID
    CheckUID --> Fail: SANDBOX_USER_ID unset
    CheckUID --> Workspace
    Workspace --> ThirdParty: unset WORKSPACE_BASE if no WORKSPACE_MOUNT_PATH
    ThirdParty --> UserSelect: pip install openhands-ai[third_party_runtimes] if INSTALL_THIRD_PARTY_RUNTIMES == true
    UserSelect --> RunRoot: SANDBOX_USER_ID == 0
    UserSelect --> CreateEnduser: otherwise
    CreateEnduser --> DockerGroup: useradd enduser (shift openhands uid on clash)
    DockerGroup --> RunEnduser: add enduser to docker.sock group
    RunRoot --> [*]: RUN_AS_OPENHANDS=false, exec CMD
    RunEnduser --> [*]: su enduser -c CMD
    RunDirect --> [*]
    Fail --> [*]
```

Key behaviours:

- `NO_SETUP=true` skips all setup and runs the command as the current user.
- When `SANDBOX_USER_ID` is not `0`, the script creates `enduser` with that UID so that files written to the mounted workspace and `~/.openhands` belong to the host user. It then adds `enduser` to the group that owns `/var/run/docker.sock` (creating the group if needed). If the UID clashes with `openhands`, the `openhands` user is moved to UID+1.
- `INSTALL_THIRD_PARTY_RUNTIMES=true` installs the Daytona, E2B, Modal, and Runloop SDKs at start-up. This makes them discoverable by `get_runtime_cls()` (see [Extension Points](20-Extension-Points.md)).

### Runtime (sandbox) image

`containers/runtime/` contains only `README.md` and `config.sh` (`DOCKER_IMAGE=runtime`, `DOCKER_BASE_DIR="./containers/runtime"`). The Dockerfile and source tarball are generated by:

```bash
poetry run python3 openhands/runtime/utils/runtime_build.py \
  --base_image nikolaik/python-nodejs:python3.12-nodejs22 \
  --build_folder containers/runtime --force_rebuild
```

`build_runtime_image_in_folder()` computes a **lock tag** `oh_v{version}_{hash(lock files, base image, enable_browser)}` and a **source tag** `{lock_tag}_{hash(source files)}`. It then appends `DOCKER_IMAGE_TAG` and `DOCKER_IMAGE_SOURCE_TAG` to `config.sh` so that `containers/build.sh` can tag the image. At run time, `DockerRuntime.maybe_build_runtime_container_image()` builds the image itself from `sandbox.base_container_image` (default `nikolaik/python-nodejs:python3.12-nodejs22`) when `sandbox.runtime_container_image` is not set. Release deployments pin `SANDBOX_RUNTIME_CONTAINER_IMAGE` instead, for example `docker.all-hands.dev/all-hands-ai/runtime:0.56-nikolaik`. See [Runtime Image Builder](9.3-Runtime-Image-Builder.md).

### Enterprise image (`enterprise/Dockerfile`)

`FROM ${BASE}:${OPENHANDS_VERSION}`, where the defaults are `ghcr.io/all-hands-ai/openhands` and `latest`. The build:

- Installs Node 20, `jq`, and `gettext`.
- Pip-installs the SaaS dependencies: `alembic`, `psycopg2-binary`, `cloud-sql-python-connector`, `stripe`, `python-keycloak`, `asyncpg`, `ddtrace`, `posthog`, `prometheus-client`, `coredis`, and others.
- Copies `enterprise/` into `/app` and switches to `USER openhands`.
- Runs `uvicorn saas_server:app --host 0.0.0.0 --port 3000`. A comment notes that the command is overridden by the Kubernetes deployment template.

## `containers/build.sh`

All images built in CI go through this script:

```text
containers/build.sh -i <image_name> [-o <org_name>] [--push] [--load] [-t <tag_suffix>] [--dry]
```

| Step | Logic |
|---|---|
| Image dir | `openhands` → `./containers/app`, `runtime` → `./containers/runtime`, else `./containers/<name>`. The script requires `config.sh`, and a `Dockerfile` for every image except `runtime` |
| Tags from `RELEVANT_SHA` | Short and full git SHA |
| Tags from `GITHUB_REF_NAME` | For a `X.Y.Z` tag: `X`, `X.Y`, `latest`. Always: the sanitised, lower-cased ref name. Also sets `OPENHANDS_BUILD_VERSION` |
| `-t` suffix | Appended to every tag and to the cache tag (e.g. `-nikolaik`) |
| `config.sh` | Supplies `DOCKER_REGISTRY`, `DOCKER_ORG` (overridden by `-o`), `DOCKER_IMAGE`, `DOCKER_BASE_DIR`, and optionally `DOCKER_IMAGE_TAG`/`DOCKER_IMAGE_SOURCE_TAG` |
| `--push` | `--push` + `--cache-to=type=registry,ref=<repo>:buildcache[-ref][-suffix],mode=max` |
| `--load` | Loads into the local daemon. The platform becomes the daemon's `os/arch` |
| default platform | `linux/amd64,linux/arm64` |
| `--dry` | Writes `docker-build-dry.json` (`tags`, `platform`, `build_args`, `dockerfile`) and exits. CI uses this to feed `build-push-action` |
| build | `docker buildx build ... --cache-from <repo>:<cache_tag> --cache-from <repo>:buildcache-main --provenance=false -f <dir>/Dockerfile <DOCKER_BASE_DIR>` |

```mermaid
sequenceDiagram
    participant CI as "ghcr-build.yml"
    participant RB as "runtime_build.py"
    participant BS as "containers/build.sh"
    participant BX as "docker buildx"
    participant REG as "ghcr.io"
    CI->>BS: -i openhands --push (app job)
    BS->>BX: build containers/app/Dockerfile (amd64+arm64)
    BX->>REG: push openhands:<sha>, <ref>, ...
    CI->>RB: --base_image X --build_folder containers/runtime
    RB-->>CI: Dockerfile + code + config.sh tags
    CI->>BS: -i runtime -t nikolaik --dry
    BS-->>CI: docker-build-dry.json
    CI->>BX: build-push-action (tags/platform from JSON)
    BX->>REG: push runtime:<sha>-nikolaik, lock/source tags
```

`containers/README.md` documents manual use. Example: `./containers/build.sh -i openhands -o <org> --load`.

## Docker Compose (`docker-compose.yml`)

The root compose file defines a single `openhands` service:

| Setting | Value |
|---|---|
| `build` | context `./`, dockerfile `./containers/app/Dockerfile`, `pull_policy: build` |
| `image` / `container_name` | `openhands:latest` / `openhands-app-${DATE:-}` |
| `environment` | `SANDBOX_RUNTIME_CONTAINER_IMAGE` (default `docker.all-hands.dev/all-hands-ai/runtime:0.56-nikolaik`), `WORKSPACE_MOUNT_PATH=${WORKSPACE_BASE:-$PWD/workspace}`. `SANDBOX_USER_ID` is commented out |
| `ports` | `3000:3000` |
| `extra_hosts` | `host.docker.internal:host-gateway` (lets the app reach sandbox ports on the host) |
| `volumes` | `/var/run/docker.sock`, `~/.openhands:/.openhands`, `${WORKSPACE_BASE}:/opt/workspace_base` |
| `stdin_open` / `tty` | `true` |

`make docker-run` wraps this. It exits early if `/.dockerenv` exists, then exports `WORKSPACE_BASE` (default `$(PWD)/workspace`), `SANDBOX_USER_ID=$(id -u)`, and `DATE`, and runs `docker compose up $(OPTIONS)`. The README's single-container `docker run` uses the same flags: the runtime image env, `LOG_ALL_EVENTS=true`, the Docker socket, `~/.openhands`, and `-p 3000:3000`.

## Containerised development (`containers/dev/`)

`make docker-dev` runs `./containers/dev/dev.sh`, which checks for Docker, exits if already inside a container (`/.dockerenv`), and runs `docker compose run --rm --service-ports "$@" dev`. The compose file `containers/dev/compose.yml` defines:

- Service `dev`, `privileged: true`, image `openhands:dev`, built from `containers/dev/Dockerfile`.
- Environment: `BACKEND_HOST=0.0.0.0`, `SANDBOX_API_HOSTNAME` and `DOCKER_HOST_ADDR` = `host.docker.internal`, `SANDBOX_RUNTIME_CONTAINER_IMAGE` (default `ghcr.io/all-hands-ai/runtime:0.56-nikolaik`), `SANDBOX_USER_ID` (default `1234`), and `WORKSPACE_MOUNT_PATH`.
- Mounts: the Docker socket, the workspace, the **source tree** (`${OPENHANDS_WORKSPACE:-../../}:/app`), read-only `~/.git-credentials`, `~/.gitconfig`, and `~/.npmrc`, plus a `cache-data` volume at `/root/.cache`.
- Port `3000:3000`.

`containers/dev/Dockerfile` starts from `ubuntu:22.04` (stage `dind`), installs Docker CE, buildx, and the compose plugin, and then adds the build toolchain (`build-essential`, `git`, `make`, `netcat`, ...) in the `openhands` stage.

## Kubernetes dev sandbox (`kind/`)

`make kind` creates a local Kubernetes environment and runs OpenHands **on the host** with its network traffic mirrored into the cluster through mirrord:

```mermaid
flowchart TB
    MK["make kind"] --> K1{"kind installed?"}
    K1 -- no --> X["error: brew install kind"]
    K1 -- yes --> K2{"cluster 'local-hands' exists?"}
    K2 -- yes --> CTX["kubectl config use-context kind-local-hands"]
    K2 -- no --> CR["kind create cluster --config kind/cluster.yaml"]
    CTX --> M{"mirrord installed?"}
    CR --> M
    M -- yes --> AP["kubectl apply -f kind/manifests"]
    AP --> W["kubectl wait deployment/ubuntu-dev<br/>and ingress-nginx-controller"]
    W --> RUN["mirrord exec --target deployment/ubuntu-dev -- make run"]
```

| Manifest | Resource |
|---|---|
| `kind/cluster.yaml` | Kind `Cluster` `local-hands`, one control-plane node, `extraPortMappings` containerPort 80 → hostPort 80 (for nginx) |
| `kind/manifests/deployment.yaml` | `Deployment` `ubuntu-dev` (`ubuntu:22.04`, `sleep infinity`), the mirrord target |
| `kind/manifests/service.yaml` | `Service` `ubuntu-dev`, port `8099` → targetPort `3000` |
| `kind/manifests/nginx.yaml` | ingress-nginx namespace, service accounts, roles, and controller |
| `kind/manifests/role.yaml` / `roleBinding.yaml` | `mirrord-role`: pods, exec, port-forward, services, PVCs, ingresses, and network policies, bound to the `default` service account |

In this environment `runtime = "kubernetes"` can be used. `KubernetesRuntime` reads the `[kubernetes]` TOML section (`KubernetesConfig` in `openhands/core/config/kubernetes_config.py`), which has these fields:

- `namespace` (default `default`)
- `ingress_domain` (default `localhost`)
- `pvc_storage_size` (default `2Gi`)
- `pvc_storage_class`
- `resource_cpu_request`, `resource_memory_request`, `resource_memory_limit`
- `image_pull_secret`

See [Runtime Implementations](9.1-Runtime-Implementations.md).

## Makefile deployment targets

| Target | Behaviour |
|---|---|
| `build` | `check-dependencies`, `install-python-dependencies`, `install-frontend-dependencies`, `install-pre-commit-hooks`, `build-frontend` |
| `run` | `_run_setup` (starts the backend on `BACKEND_HOST:BACKEND_PORT`, default `127.0.0.1:3000`), then `start-frontend` (`FRONTEND_HOST:FRONTEND_PORT`, default `127.0.0.1:3001`) |
| `openhands-cloud-run` | `make run` with backend `0.0.0.0:12000` and frontend `0.0.0.0:12001` |
| `docker-run` | `docker compose up` with `WORKSPACE_BASE`, `SANDBOX_USER_ID`, `DATE` (see above) |
| `docker-dev` | `./containers/dev/dev.sh $(OPTIONS)` |
| `kind` | Kind cluster `local-hands` + mirrord (see above) |
| `setup-config` / `setup-config-basic` | Writes `config.toml` (`[core] workspace_base`, `[llm] model/api_key/base_url`) |

## Release artefacts

| Artefact | Produced by |
|---|---|
| `ghcr.io/<owner>/openhands:<sha>`, `:<version>`, `:latest` | `ghcr-build.yml` → `ghcr_build_app` |
| `ghcr.io/<owner>/runtime:<sha>-nikolaik`, `...-ubuntu` | `ghcr-build.yml` → `ghcr_build_runtime` |
| Enterprise image + preview environment | `ghcr_build_enterprise`, `enterprise-preview` (label `deploy`) |
| PyPI package `openhands-ai` | `pypi-release.yml` (`poetry build`, `poetry publish`) |
| `@openhands/ui` npm package | `npm-publish-ui.yml` |
| VS Code extension | `vscode-extension-build.yml` |

See [Testing and CI](21-Testing-and-CI.md) for the full workflow graph.

## Key source files

| File | Role |
|---|---|
| `containers/app/Dockerfile` | App image (frontend + backend) |
| `containers/app/entrypoint.sh` | User/UID setup, third-party runtimes |
| `containers/app/config.sh`, `containers/runtime/config.sh` | Registry/org/image names |
| `containers/build.sh` | Tagging and `docker buildx` wrapper |
| `openhands/runtime/utils/runtime_build.py` | Generates the runtime Dockerfile and tags |
| `docker-compose.yml` | Single-host deployment |
| `containers/dev/compose.yml`, `containers/dev/Dockerfile`, `containers/dev/dev.sh` | Dev container |
| `kind/cluster.yaml`, `kind/manifests/*.yaml` | Local Kubernetes + mirrord |
| `openhands/core/config/kubernetes_config.py` | `[kubernetes]` options |
| `enterprise/Dockerfile` | SaaS image |
| `openhands/server/listen.py` | ASGI entry (`SERVE_FRONTEND`) |
| `Makefile` | `run`, `docker-run`, `docker-dev`, `kind` targets |
