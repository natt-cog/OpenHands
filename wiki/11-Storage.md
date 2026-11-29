11-Storage

# Storage

The storage layer (`openhands/storage/`) is where OpenHands keeps everything that must outlive one process: conversation events, conversation metadata, pickled agent state, LLM metrics, user settings and user secrets. Code above it uses one small, synchronous key/value interface, `FileStore`. Several backends implement that interface: local disk, in-memory, Amazon S3 (or S3-compatible) and Google Cloud Storage. Each backend can also be wrapped with a webhook decorator that copies every change to an external HTTP endpoint.

Three async store abstractions sit on top of `FileStore`: `ConversationStore`, `SettingsStore` and `SecretsStore`. They are extension points. The server picks the concrete class by fully-qualified name, so a deployment can swap in its own implementation (the SaaS server uses database-backed classes; see [Enterprise SaaS Server](19-Enterprise-SaaS-Server.md)).

## Architecture overview

```mermaid
flowchart TB
    subgraph Consumers
        ES["EventStream / EventStore<br/>(openhands/events)"]
        ST["State.save_to_session()<br/>(openhands/controller/state)"]
        CS["ConversationStats<br/>(openhands/server/services)"]
        EXP["ExperimentManager"]
        CONV["FileConversationStore"]
        SET["FileSettingsStore"]
        SEC["FileSecretsStore"]
    end

    LOC["locations.py<br/>path helpers"]
    GFS["get_file_store()<br/>openhands/storage/__init__.py"]
    FS["FileStore (abstract)<br/>write / read / list / delete"]

    subgraph Backends
        LFS["LocalFileStore"]
        MFS["InMemoryFileStore"]
        S3["S3FileStore"]
        GCS["GoogleCloudFileStore"]
    end

    subgraph Decorators
        WH["WebHookFileStore"]
        BWH["BatchedWebHookFileStore"]
    end

    ES --> LOC
    ST --> LOC
    CS --> LOC
    CONV --> LOC
    ES --> FS
    ST --> FS
    CS --> FS
    EXP --> FS
    CONV --> FS
    SET --> FS
    SEC --> FS
    GFS --> FS
    FS --- LFS
    FS --- MFS
    FS --- S3
    FS --- GCS
    WH -->|wraps| FS
    BWH -->|wraps| FS
```

## The `FileStore` interface

`openhands/storage/files.py` defines the abstract base class. It has only four methods:

| Method | Signature | Semantics |
|---|---|---|
| `write` | `write(path: str, contents: str \| bytes) -> None` | Create or overwrite the object at `path`. |
| `read` | `read(path: str) -> str` | Return the contents as text. Backends raise `FileNotFoundError` for a missing key, and callers depend on this. |
| `list` | `list(path: str) -> list[str]` | List the direct children of a "directory" prefix. Sub-directories are returned with a trailing `/`. |
| `delete` | `delete(path: str) -> None` | Delete a file, or recursively delete everything under a directory prefix. |

The interface is synchronous. Async callers (the server and the store classes) wrap it with `call_sync_from_async` from `openhands/utils/async_utils.py`. Paths are relative, `/`-separated keys. Every backend maps them to its own namespace (a root directory, a bucket, or a dict).

## Backends

### `LocalFileStore` (`openhands/storage/local.py`)

- The constructor takes a `root`, expands a leading `~`, and creates the directory with `os.makedirs(..., exist_ok=True)`.
- `get_full_path()` strips a leading `/` and joins the path under `root`.
- `write()` creates parent directories, then writes in text mode (`'w'`) for `str` or binary mode (`'wb'`) for `bytes`.
- `list()` uses `os.listdir` and adds `/` to directory entries.
- `delete()` uses `os.remove` for files and `shutil.rmtree` for directories. Missing paths and errors are logged, not raised.

### `InMemoryFileStore` (`openhands/storage/memory.py`)

- Backed by a `dict[str, str]`, which can be passed to the constructor. Bytes are decoded as UTF-8 on write.
- `list()` builds the directory view from key prefixes. `delete()` removes every key that starts with the given prefix.
- `get_file_store()` falls back to this backend for any `file_store_type` other than `local`, `s3` or `google_cloud`, which makes it useful in tests.

### `S3FileStore` (`openhands/storage/s3.py`)

- Uses `boto3.client('s3', ...)`. Credentials and endpoint come from environment variables (see [Configuration](#configuration)).
- The bucket comes from the `bucket_name` argument (`file_store_path`). If that is `None`, it falls back to `os.environ['AWS_S3_BUCKET']`.
- `_ensure_url_scheme()` forces `AWS_S3_ENDPOINT` to `https://` or `http://`, depending on `AWS_S3_SECURE`.
- `list()` calls `list_objects_v2` with `Prefix` and no `Delimiter`. A code comment explains that the delimiter logic hides directories. The method then collapses deeper keys into `dir/` entries itself.
- `delete()` first deletes every object under `path/` (treating `path` as a directory), then deletes `path` itself as an object.
- botocore `ClientError` codes (`AccessDenied`, `NoSuchBucket`, `NoSuchKey`) and other errors are converted to `FileNotFoundError` with a descriptive message.

### `GoogleCloudFileStore` (`openhands/storage/google_cloud.py`)

- Uses `google.cloud.storage.Client()`. Per the docstring, `GOOGLE_APPLICATION_CREDENTIALS` is used if set; otherwise access is anonymous.
- The bucket comes from `bucket_name`, falling back to `os.environ['GOOGLE_CLOUD_BUCKET_NAME']`.
- `write()` and `read()` use `blob.open(...)`. `NotFound` on read is converted to `FileNotFoundError`.
- `list()` and `delete()` use the same prefix-collapsing and directory-then-file logic as the S3 backend.

```mermaid
classDiagram
    class FileStore {
        <<abstract>>
        +write(path, contents)
        +read(path) str
        +list(path) list~str~
        +delete(path)
    }
    class LocalFileStore {
        +root: str
        +get_full_path(path) str
    }
    class InMemoryFileStore {
        +files: dict~str,str~
    }
    class S3FileStore {
        +bucket: str
        +client
        -_ensure_url_scheme(secure, url)
    }
    class GoogleCloudFileStore {
        +storage_client: Client
        +bucket: Bucket
    }
    class WebHookFileStore {
        +file_store: FileStore
        +base_url: str
        +client: httpx.Client
        -_on_write(path, contents)
        -_on_delete(path)
    }
    class BatchedWebHookFileStore {
        +batch_timeout_seconds: float
        +batch_size_limit_bytes: int
        +flush()
        -_queue_update(path, op, contents)
        -_send_batch_request(batch)
    }
    FileStore <|-- LocalFileStore
    FileStore <|-- InMemoryFileStore
    FileStore <|-- S3FileStore
    FileStore <|-- GoogleCloudFileStore
    FileStore <|-- WebHookFileStore
    FileStore <|-- BatchedWebHookFileStore
    WebHookFileStore o-- FileStore : wraps
    BatchedWebHookFileStore o-- FileStore : wraps
```

## Factory: `get_file_store()`

`openhands/storage/__init__.py` has a single factory:

```python
get_file_store(
    file_store_type: str,
    file_store_path: str | None = None,
    file_store_web_hook_url: str | None = None,
    file_store_web_hook_headers: dict | None = None,
    file_store_web_hook_batch: bool = False,
) -> FileStore
```

1. It picks the base backend: `'local'` (requires `file_store_path`, else `ValueError`), `'s3'`, `'google_cloud'`, or `InMemoryFileStore` for anything else.
2. If `file_store_web_hook_url` is set, it wraps the base store:
   - If no headers are given, it creates default headers. When the `SESSION_API_KEY` environment variable is present, these include `X-Session-API-Key: $SESSION_API_KEY`.
   - It builds one `httpx.Client(headers=...)`.
   - It wraps with `BatchedWebHookFileStore` if `file_store_web_hook_batch` is true, otherwise with `WebHookFileStore`.

Where the factory is called:

| Caller | Notes |
|---|---|
| `openhands/server/shared.py` | Module-level `file_store` shared by the server, built from all five `OpenHandsConfig` fields. |
| `FileConversationStore.get_instance`, `FileSettingsStore.get_instance`, `FileSecretsStore.get_instance` | Each builds its own store from the same five config fields. |
| `openhands/utils/utils.py` | Builds the store passed to `ConversationStats` when creating the LLM registry. |
| `openhands/core/setup.py` | Headless/CLI path. Uses only `config.file_store` and `config.file_store_path`, so no webhook. |
| `openhands/core/config/utils.py` | Used by `get_or_create_jwt_secret(...)` when `jwt_secret` is not configured. |

## Webhook decorators

Both decorators delegate `read` and `list` straight to the wrapped store. They forward `write` and `delete` to the wrapped store and then also notify an external HTTP endpoint. This lets an outer system (for example, the SaaS control plane watching a nested runtime) mirror conversation files.

### `WebHookFileStore` (`openhands/storage/web_hook.py`)

- After a local write: `EXECUTOR.submit(self._on_write, path, contents)` sends `POST {base_url}{path}` with the raw contents as body.
- After a local delete: `EXECUTOR.submit(self._on_delete, path)` sends `DELETE {base_url}{path}`.
- Both are decorated with `tenacity.retry(wait=wait_fixed(1), stop=stop_after_attempt(3))`, so each call is tried up to 3 times, 1 second apart. They run on the shared thread-pool `EXECUTOR`, so the caller does not wait for them.

### `BatchedWebHookFileStore` (`openhands/storage/batched_web_hook.py`)

Collects changes in memory and sends them as one JSON request.

| Setting | Default | Source |
|---|---|---|
| `batch_timeout_seconds` | `5.0` | `WEBHOOK_BATCH_TIMEOUT_SECONDS` |
| `batch_size_limit_bytes` | `1048576` (1 MB) | `WEBHOOK_BATCH_SIZE_LIMIT_BYTES` |

- `_queue_update()` takes a `threading.Lock`, records `self._batch[path] = (operation, contents)`, and keeps a running byte count. A later write to the same path replaces the earlier entry and its size.
- When the size limit is reached, the batch is sent right away. Otherwise a `threading.Timer` is (re)started, so the timeout counts from the last insert.
- `_send_batch_request()` posts a JSON array to `base_url`. Each element is `{method: 'POST'|'DELETE', path, content?, encoding?}`. Bytes that are not valid UTF-8 are base64-encoded and marked `encoding: 'base64'`. The request is retried up to 3 times, 1 second apart. Final failures are logged with `logger.exception`.
- `flush()` sends the pending batch synchronously (`background=False`). Call it before shutdown.

```mermaid
sequenceDiagram
    participant Caller
    participant B as BatchedWebHookFileStore
    participant Inner as Wrapped FileStore
    participant T as threading.Timer
    participant X as EXECUTOR
    participant Hook as Webhook endpoint

    Caller->>B: write(path, contents)
    B->>Inner: write(path, contents)
    B->>B: _queue_update(path, 'write', contents)
    alt batch size >= limit
        B->>X: submit(_send_batch, batch)
    else
        B->>T: cancel and restart(timeout)
        T-->>B: _enqueue_batch_from_timer()
        B->>X: submit(_send_batch, batch)
    end
    X->>Hook: POST base_url [{method, path, content, encoding?}, ...]
    Hook-->>X: 2xx (retried up to 3x on error)
```

## Storage layout: `locations.py`

`openhands/storage/locations.py` decides where every per-conversation file goes. `CONVERSATION_BASE_DIR = 'sessions'`.

| Helper | Path (no `user_id`) | Path (with `user_id`) | Written by |
|---|---|---|---|
| `get_conversation_dir` | `sessions/{sid}/` | `users/{user_id}/conversations/{sid}/` | runtime, nested conversation manager |
| `get_conversation_events_dir` | `sessions/{sid}/events/` | `.../events/` | `EventStore` |
| `get_conversation_event_filename` | `sessions/{sid}/events/{id}.json` | `.../events/{id}.json` | `EventStream` |
| `get_conversation_metadata_filename` | `sessions/{sid}/metadata.json` | `.../metadata.json` | `FileConversationStore` |
| `get_conversation_init_data_filename` | `sessions/{sid}/init.json` | `.../init.json` | (helper only) |
| `get_conversation_agent_state_filename` | `sessions/{sid}/agent_state.pkl` | `.../agent_state.pkl` | `State.save_to_session` |
| `get_conversation_llm_registry_filename` | `sessions/{sid}/llm_registry.json` | `.../llm_registry.json` | (helper only) |
| `get_conversation_stats_filename` | `sessions/{sid}/conversation_stats.pkl` | `.../conversation_stats.pkl` | `ConversationStats` |
| `get_experiment_config_filename` | `sessions/{sid}/exp_config.json` | `.../exp_config.json` | read by `ExperimentManager`, used in `manage_conversations` |

`EventStore._get_filename_for_cache()` in `openhands/events/event_store.py` also writes cache pages to `{conversation_dir}event_cache/{start}-{end}.json`, with `cache_size = 25` events per page. See [Event Stream Store and Serialization](5.2-Event-Stream-Store-and-Serialization.md).

`FileSettingsStore` and `FileSecretsStore` write `settings.json` and `secrets.json` at the root of the file store, outside any conversation directory. With the default local backend, a single-user install therefore looks like this:

```
~/.openhands/
├── settings.json
├── secrets.json
└── sessions/
    └── <sid>/
        ├── metadata.json
        ├── agent_state.pkl
        ├── conversation_stats.pkl
        ├── events/0.json, 1.json, ...
        └── event_cache/0-25.json, ...
```

## Conversation, settings and secrets stores

### `ConversationStore` (`openhands/storage/conversation/conversation_store.py`)

An abstract base class (ABC) for conversation metadata. Its docstring calls it an extension point that is selected through `server_config.conversation_store_class` and loaded with `get_impl()` in `openhands/server/shared.py`.

| Method | Kind | Purpose |
|---|---|---|
| `save_metadata(metadata)` | abstract | Persist `ConversationMetadata`. |
| `get_metadata(conversation_id)` | abstract | Load metadata (raises `FileNotFoundError` if missing). |
| `validate_metadata(conversation_id, user_id)` | concrete | True if `metadata.user_id == user_id`. |
| `delete_metadata(conversation_id)` | abstract | Remove the conversation. |
| `exists(conversation_id)` | abstract | Existence check. |
| `search(page_id=None, limit=20)` | abstract | Paginated listing returning `ConversationMetadataResultSet`. |
| `get_all_metadata(conversation_ids)` | concrete | Loads several in parallel with `wait_all`. |
| `get_instance(config, user_id)` | abstract classmethod | Factory used by the server. |

`FileConversationStore` (`file_conversation_store.py`) is the default implementation:

- It serializes with a pydantic `TypeAdapter(ConversationMetadata)` to `sessions/{id}/metadata.json`.
- `get_metadata()` treats JSON without `created_at` as missing (raises `FileNotFoundError`) and drops a legacy `github_user_id` key.
- `delete_metadata()` deletes the parent directory, which removes the whole conversation folder, events included.
- `search()` lists `sessions/`, skips dot-entries, loads every metadata file, sorts by `created_at` descending, and slices by an offset encoded in `page_id` (`page_id_to_offset` / `offset_to_page_id` from `openhands/utils/search_utils.py`).
- `get_instance()` ignores `user_id`. The file-based store is single-tenant.

### `ConversationValidator` (`openhands/storage/conversation/conversation_validator.py`)

Checks access when a client connects to a conversation. The default `validate(conversation_id, cookies_str, authorization_header)` does no authentication. It calls `_ensure_metadata_exists()`, which loads the configured `ConversationStore`. If metadata is missing, it creates a default record with `get_default_conversation_title()`. It returns `metadata.user_id`. `create_conversation_validator()` loads the class named in `OPENHANDS_CONVERSATION_VALIDATOR_CLS`, which defaults to this class. The enterprise build provides `SaasConversationValidator` (`enterprise/storage/saas_conversation_validator.py`).

### `SettingsStore` / `FileSettingsStore`

- `openhands/storage/settings/settings_store.py` is an ABC with `load() -> Settings | None`, `store(settings)` and `get_instance(config, user_id)`. It is selected by `server_config.settings_store_class`.
- `FileSettingsStore` reads and writes `settings.json` (field `path`). `store()` uses `model_dump_json(context={'expose_secrets': True})`, so API keys are stored in plaintext in this file.

### `SecretsStore` / `FileSecretsStore`

- `openhands/storage/secrets/secrets_store.py` is an ABC with `load() -> UserSecrets | None`, `store(secrets)` and `get_instance(...)`. It is selected by `server_config.secret_store_class`.
- `FileSecretsStore` reads and writes `secrets.json`. On load it drops `provider_tokens` entries with no `token`. On store it also uses `expose_secrets: True`.

```mermaid
sequenceDiagram
    participant Route as Server route
    participant Shared as server/shared.py
    participant Impl as ConversationStoreImpl
    participant FCS as FileConversationStore
    participant FS as FileStore

    Shared->>Shared: get_impl(ConversationStore, server_config.conversation_store_class)
    Route->>Impl: get_instance(config, user_id)
    Impl->>FCS: FileConversationStore(get_file_store(...))
    Route->>FCS: save_metadata(ConversationMetadata)
    FCS->>FS: write('sessions/{id}/metadata.json', json) via call_sync_from_async
    Route->>FCS: search(page_id, limit)
    FCS->>FS: list('sessions')
    loop each conversation id
        FCS->>FS: read('sessions/{id}/metadata.json')
    end
    FCS-->>Route: ConversationMetadataResultSet(results, next_page_id)
```

## Data models (`openhands/storage/data_models/`)

### `ConversationMetadata` (dataclass)

| Field | Type | Default |
|---|---|---|
| `conversation_id` | `str` | required |
| `selected_repository` | `str \| None` | required |
| `user_id` | `str \| None` | `None` |
| `selected_branch` | `str \| None` | `None` |
| `git_provider` | `ProviderType \| None` | `None` |
| `title` | `str \| None` | `None` |
| `last_updated_at` | `datetime \| None` | `None` |
| `trigger` | `ConversationTrigger \| None` | `None` |
| `pr_number` | `list[int]` | `[]` |
| `created_at` | `datetime` | now (UTC) |
| `llm_model` | `str \| None` | `None` |
| `accumulated_cost`, `prompt_tokens`, `completion_tokens`, `total_tokens` | `float` / `int` | `0` |

`ConversationTrigger` values: `resolver`, `gui`, `suggested_task`, `openhands_api` (`REMOTE_API_KEY`), `slack`, `microagent_management`, `jira`, `jira_dc`, `linear`.

### Other models

- `ConversationMetadataResultSet`: `results: list[ConversationMetadata]`, `next_page_id: str | None`.
- `ConversationStatus` enum: `STARTING`, `RUNNING`, `STOPPED` (paused, can restart), `ARCHIVED` (cannot restart), `ERROR`.
- `Settings` (pydantic, `settings.py`): persisted user preferences, for example `language`, `agent`, `max_iterations`, `security_analyzer`, `confirmation_mode`, `llm_model`, `llm_api_key`, `llm_base_url`, `mcp_config`, `search_api_key`, `max_budget_per_task`, `condenser_max_size`, `git_user_name` and `git_user_email`. API keys are `SecretStr` and are only revealed when the serialization context contains `expose_secrets`. `Settings.from_config()` builds defaults from `config.toml`. `merge_with_config_settings()` merges MCP servers, with `config.toml` entries first. Details are in [Authentication Settings and Secrets](10.3-Authentication-Settings-and-Secrets.md).
- `UserSecrets` (`user_secrets.py`): frozen model with `provider_tokens: MappingProxyType[ProviderType, ProviderToken]` and `custom_secrets: MappingProxyType[str, CustomSecret]`. Serializers mask values unless `expose_secrets` is set. `set_event_stream_secrets()` registers custom secret values with the `EventStream` so they are redacted. `get_env_vars()` and `get_custom_secrets_descriptions()` feed the runtime. `ProviderToken` and `CustomSecret` are defined in `openhands/integrations/provider.py`; see [Git Provider Integrations](12-Git-Provider-Integrations.md).

## Other persisted artifacts

| Artifact | Format | Code |
|---|---|---|
| Events | one JSON file per event, plus 25-event cache pages | `EventStream.add_event` / `_store_cache_page` in `openhands/events/stream.py` |
| Agent state | `pickle` then base64 text, with `history` excluded and rebuilt from events | `State.save_to_session` / `restore_from_session` in `openhands/controller/state/state.py` |
| LLM metrics | serialized metrics at `conversation_stats.pkl` | `ConversationStats` in `openhands/server/services/conversation_stats.py` |
| Experiment config | JSON at `exp_config.json` | `openhands/experiments/experiment_manager.py` |

`State.save_to_session` and `restore_from_session` fall back to the user-less path (`sessions/{sid}/agent_state.pkl`) for older data. See [State Management and Stuck Detection](4.1-State-Management-and-Stuck-Detection.md).

## Configuration

`OpenHandsConfig` fields (`openhands/core/config/openhands_config.py`, `[core]` section of `config.toml`):

| Key | Default | Meaning |
|---|---|---|
| `file_store` | `'local'` | `local`, `s3`, `google_cloud`; any other value selects in-memory. |
| `file_store_path` | `'~/.openhands'` | Root directory (local) or bucket name (S3/GCS). |
| `file_store_web_hook_url` | `None` | Enables the webhook decorator. |
| `file_store_web_hook_headers` | `None` | Headers for webhook requests. If unset, `X-Session-API-Key` is taken from `SESSION_API_KEY`. |
| `file_store_web_hook_batch` | `False` | Use `BatchedWebHookFileStore`. |

Environment variables read by the backends:

| Variable | Backend | Purpose |
|---|---|---|
| `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY` | S3 | Credentials passed to `boto3.client`. |
| `AWS_S3_ENDPOINT` | S3 | Custom endpoint for S3-compatible services such as MinIO. |
| `AWS_S3_SECURE` | S3 | `'true'` (default) for HTTPS; otherwise HTTP. |
| `AWS_S3_BUCKET` | S3 | Bucket used when `file_store_path` is `None`. |
| `GOOGLE_CLOUD_BUCKET_NAME` | GCS | Bucket used when `file_store_path` is `None`. |
| `GOOGLE_APPLICATION_CREDENTIALS` | GCS | Service account credentials, used by the Google client library. |
| `SESSION_API_KEY` | Webhook | Default `X-Session-API-Key` header. |
| `OPENHANDS_CONVERSATION_VALIDATOR_CLS` | Validator | Class used by `create_conversation_validator()`. |

`ServerConfig` (`openhands/server/config/server_config.py`) class attributes that pick store implementations:

| Attribute | Default |
|---|---|
| `settings_store_class` | `openhands.storage.settings.file_settings_store.FileSettingsStore` |
| `secret_store_class` | `openhands.storage.secrets.file_secrets_store.FileSecretsStore` |
| `conversation_store_class` | `openhands.storage.conversation.file_conversation_store.FileConversationStore` |

More on configuration loading is in [Configuration System](3-Configuration-System.md).

## Extension points

- New blob backend: subclass `FileStore`, implement the four methods (raise `FileNotFoundError` on missing reads), and add a branch to `get_file_store()`.
- Custom metadata, settings or secrets persistence: subclass `ConversationStore`, `SettingsStore` or `SecretsStore`, implement the abstract methods and the `get_instance` classmethod, then point the matching `ServerConfig` attribute at the class. The enterprise server does this with `SaasConversationStore`, `SaasSettingsStore` and `SaasSecretsStore` in `enterprise/storage/`.
- Access control: subclass `ConversationValidator` and set `OPENHANDS_CONVERSATION_VALIDATOR_CLS`.
- Change mirroring: set `file_store_web_hook_url` (optionally with `file_store_web_hook_batch`) to receive every write and delete over HTTP.

See also [Extension Points](20-Extension-Points.md) and [Conversation Manager and Sessions](10.1-Conversation-Manager-and-Sessions.md).

## Key source files

| File | Contents |
|---|---|
| `openhands/storage/files.py` | `FileStore` abstract interface |
| `openhands/storage/__init__.py` | `get_file_store()` factory |
| `openhands/storage/local.py` | `LocalFileStore` |
| `openhands/storage/memory.py` | `InMemoryFileStore` |
| `openhands/storage/s3.py` | `S3FileStore` |
| `openhands/storage/google_cloud.py` | `GoogleCloudFileStore` |
| `openhands/storage/web_hook.py` | `WebHookFileStore` |
| `openhands/storage/batched_web_hook.py` | `BatchedWebHookFileStore` |
| `openhands/storage/locations.py` | Path helpers, `CONVERSATION_BASE_DIR` |
| `openhands/storage/conversation/conversation_store.py` | `ConversationStore` ABC |
| `openhands/storage/conversation/file_conversation_store.py` | `FileConversationStore` |
| `openhands/storage/conversation/conversation_validator.py` | `ConversationValidator`, `create_conversation_validator()` |
| `openhands/storage/settings/*.py` | `SettingsStore`, `FileSettingsStore` |
| `openhands/storage/secrets/*.py` | `SecretsStore`, `FileSecretsStore` |
| `openhands/storage/data_models/*.py` | `ConversationMetadata`, `ConversationStatus`, `Settings`, `UserSecrets` |
| `openhands/storage/README.md` | Backend and webhook protocol notes |
