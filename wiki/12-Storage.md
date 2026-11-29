12-Storage

# Storage

The `openhands/storage/` package provides persistence for everything outside the sandbox: conversation events, agent state, conversation metadata, user settings and user secrets. It is built in two layers:

1. A minimal **`FileStore`** key/value abstraction (`write`, `read`, `list`, `delete` on string paths) with interchangeable backends: local disk, memory, Amazon S3, Google Cloud Storage, plus web hook decorators.
2. Higher-level **stores** - `ConversationStore`, `SettingsStore`, `SecretsStore` - that are server extension points ([Server](11-Server.md)) and whose default implementations serialize pydantic/dataclass models to JSON on a `FileStore`.

The [Event Stream](3.3-Event-Stream-and-Storage.md) and [State](4.1-State-and-State-Tracking.md) write directly to the `FileStore` using path helpers from `openhands/storage/locations.py`.

## Key files

| File | Contents |
|------|----------|
| `openhands/storage/files.py` | `FileStore` abstract base. |
| `openhands/storage/__init__.py` | `get_file_store(...)` factory. |
| `openhands/storage/local.py` | `LocalFileStore`. |
| `openhands/storage/memory.py` | `InMemoryFileStore`. |
| `openhands/storage/s3.py` | `S3FileStore` (boto3). |
| `openhands/storage/google_cloud.py` | `GoogleCloudFileStore` (google-cloud-storage). |
| `openhands/storage/web_hook.py` | `WebHookFileStore` decorator. |
| `openhands/storage/batched_web_hook.py` | `BatchedWebHookFileStore` decorator. |
| `openhands/storage/locations.py` | Path layout helpers. |
| `openhands/storage/conversation/conversation_store.py` | `ConversationStore` ABC. |
| `openhands/storage/conversation/file_conversation_store.py` | `FileConversationStore`. |
| `openhands/storage/conversation/conversation_validator.py` | `ConversationValidator`, `create_conversation_validator()`. |
| `openhands/storage/settings/settings_store.py`, `file_settings_store.py` | `SettingsStore`, `FileSettingsStore`. |
| `openhands/storage/secrets/secrets_store.py`, `file_secrets_store.py` | `SecretsStore`, `FileSecretsStore`. |
| `openhands/storage/data_models/*.py` | `ConversationMetadata`, `ConversationTrigger`, `ConversationMetadataResultSet`, `ConversationStatus`, `Settings`, `UserSecrets`. |
| `openhands/storage/README.md` | Backend and web hook protocol documentation. |

## Class overview

```mermaid
classDiagram
    class FileStore {
        <<abstract>>
        +write(path, contents)
        +read(path) str
        +list(path) list
        +delete(path)
    }
    FileStore <|-- LocalFileStore
    FileStore <|-- InMemoryFileStore
    FileStore <|-- S3FileStore
    FileStore <|-- GoogleCloudFileStore
    FileStore <|-- WebHookFileStore
    FileStore <|-- BatchedWebHookFileStore
    WebHookFileStore o-- FileStore : wraps
    BatchedWebHookFileStore o-- FileStore : wraps
    class ConversationStore {
        <<abstract>>
        +save_metadata()
        +get_metadata()
        +delete_metadata()
        +exists()
        +search(page_id, limit)
        +get_all_metadata(ids)
        +validate_metadata(id, user_id)
        +get_instance(config, user_id)$
    }
    class SettingsStore {
        <<abstract>>
        +load() Settings
        +store(settings)
        +get_instance(config, user_id)$
    }
    class SecretsStore {
        <<abstract>>
        +load() UserSecrets
        +store(secrets)
        +get_instance(config, user_id)$
    }
    ConversationStore <|-- FileConversationStore
    SettingsStore <|-- FileSettingsStore
    SecretsStore <|-- FileSecretsStore
    FileConversationStore o-- FileStore
    FileSettingsStore o-- FileStore
    FileSecretsStore o-- FileStore
```

## The FileStore factory

`get_file_store(file_store_type, file_store_path, file_store_web_hook_url, file_store_web_hook_headers, file_store_web_hook_batch)` in `openhands/storage/__init__.py`:

| `file_store_type` | Backend | `file_store_path` meaning |
|-------------------|---------|---------------------------|
| `local` | `LocalFileStore(path)` (required) | Root directory; `~` expanded; created if missing. |
| `s3` | `S3FileStore(path)` | Bucket name, fallback env `AWS_S3_BUCKET`. |
| `google_cloud` | `GoogleCloudFileStore(path)` | Bucket name, fallback env `GOOGLE_CLOUD_BUCKET_NAME`. |
| anything else (e.g. `memory`) | `InMemoryFileStore()` | ignored |

If `file_store_web_hook_url` is set, the backend is wrapped in `BatchedWebHookFileStore` (when `file_store_web_hook_batch`) or `WebHookFileStore`, using an `httpx.Client` with `file_store_web_hook_headers`. When no headers are configured and `SESSION_API_KEY` is set, `X-Session-API-Key` is sent by default.

These map to the core config keys `file_store`, `file_store_path`, `file_store_web_hook_url`, `file_store_web_hook_headers`, `file_store_web_hook_batch` (see [Configuration Reference](17.1-Configuration-Reference.md)). The server creates one global instance in `openhands/server/shared.py`; the file-based stores and `create_registry_and_conversation_stats` each call `get_file_store` again with the same config.

## Backends

| Class | Notes |
|-------|-------|
| `LocalFileStore` | `get_full_path` strips a leading `/` and joins with `root`. `write` creates parent dirs and writes text or bytes. `list` returns child paths with a trailing `/` for directories. `delete` removes a file or a whole tree (`shutil.rmtree`); errors are logged, not raised. |
| `InMemoryFileStore` | `files: dict[str, str]` (bytes decoded as UTF-8). `read` raises `FileNotFoundError`. `list` synthesizes directory entries from key prefixes. `delete` removes all keys with the prefix. Used for tests and the default when no store is configured. |
| `S3FileStore` | Env: `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_S3_ENDPOINT` (S3-compatible services like MinIO), `AWS_S3_SECURE` (default `true`, controls `https://` scheme and SSL). `list` uses `list_objects_v2` with a prefix and synthesizes one level of children. `delete` deletes all objects under `path/` then the object itself. All `ClientError`s are converted to `FileNotFoundError` with descriptive messages. |
| `GoogleCloudFileStore` | Uses `google.cloud.storage.Client()` (credentials from `GOOGLE_APPLICATION_CREDENTIALS`). Blob streams for read/write; `NotFound` -> `FileNotFoundError`. Same directory synthesis as S3. |

All backends signal a missing key with `FileNotFoundError`; higher layers rely on this (e.g. `FileConversationStore.exists`, `FileSettingsStore.load`).

## Web hook decorators

| Class | Behavior |
|-------|----------|
| `WebHookFileStore` | Delegates to the wrapped store, then submits a background job on `EXECUTOR`: `POST {base_url}{path}` with the contents on write, `DELETE {base_url}{path}` on delete. Retries 3 times with 1 s wait (`tenacity`). Reads and lists are not mirrored. |
| `BatchedWebHookFileStore` | Queues operations in `_batch: dict[path, (operation, content)]` under a lock (later writes to the same path replace earlier ones). Sends a single `POST {base_url}` with a JSON array of `{method: 'POST'|'DELETE', path, content, encoding?}` when `WEBHOOK_BATCH_TIMEOUT_SECONDS = 5.0` elapse since the last insert, when queued size exceeds `WEBHOOK_BATCH_SIZE_LIMIT_BYTES = 1MB`, or on `flush()`. Non-UTF-8 bytes are base64-encoded with `encoding: 'base64'`. |

The web hook mechanism lets a sandboxed/nested server mirror its conversation files to a central service (the enterprise edition uses it to sync events from nested runtimes).

## Path layout (`locations.py`)

All conversation data lives under one directory per conversation. The prefix depends on whether a `user_id` is known:

| Helper | Path |
|--------|------|
| `CONVERSATION_BASE_DIR` | `sessions` |
| `get_conversation_dir(sid, user_id)` | `users/{user_id}/conversations/{sid}/` if `user_id`, else `sessions/{sid}/` |
| `get_conversation_events_dir` | `<dir>events/` |
| `get_conversation_event_filename(sid, id)` | `<dir>events/{id}.json` |
| `get_conversation_metadata_filename` | `<dir>metadata.json` |
| `get_conversation_init_data_filename` | `<dir>init.json` |
| `get_conversation_agent_state_filename` | `<dir>agent_state.pkl` |
| `get_conversation_llm_registry_filename` | `<dir>llm_registry.json` |
| `get_conversation_stats_filename` | `<dir>conversation_stats.pkl` |
| `get_experiment_config_filename` | `<dir>exp_config.json` |

Other files written into the conversation directory by other modules:

- `event_cache/{start}-{end}.json` - pages of cached events written by `EventStore` (`openhands/events/event_store.py`).

User-level files written by the default stores (relative to the file store root):

- `settings.json` - `FileSettingsStore`.
- `secrets.json` - `FileSecretsStore`.

Example local layout with defaults (`file_store_path` e.g. `~/.openhands`):

```
~/.openhands/
  settings.json
  secrets.json
  sessions/
    <conversation_id>/
      metadata.json
      agent_state.pkl
      conversation_stats.pkl
      events/0.json, 1.json, ...
      event_cache/0-25.json, ...
```

Who writes what:

```mermaid
flowchart LR
    ES["EventStream / EventStore"] -->|"events/*.json, event_cache/"| FS["FileStore"]
    ST["State.save_to_session"] -->|"agent_state.pkl"| FS
    CST["ConversationStats"] -->|"conversation_stats.pkl"| FS
    FCS["FileConversationStore"] -->|"metadata.json"| FS
    FSS["FileSettingsStore"] -->|"settings.json"| FS
    FSec["FileSecretsStore"] -->|"secrets.json"| FS
    EXP["POST exp-config route"] -->|"exp_config.json"| FS
```

Note that `FileConversationStore` uses `get_conversation_metadata_filename(conversation_id)` without a `user_id`, so in OSS mode metadata is always under `sessions/`. Event and state paths do take `user_id`; in OSS it is `None`, so they also land under `sessions/`.

## Conversation store

`ConversationStore` (ABC) - selected by `ServerConfig.conversation_store_class` and obtained with `await ConversationStoreImpl.get_instance(config, user_id)`.

| Method | Default `FileConversationStore` behavior |
|--------|------------------------------------------|
| `save_metadata(metadata)` | `TypeAdapter(ConversationMetadata).dump_json` to `metadata.json`. |
| `get_metadata(conversation_id)` | Reads JSON; raises `FileNotFoundError` if missing or lacking `created_at`; drops legacy `github_user_id`. |
| `delete_metadata(conversation_id)` | Deletes the whole conversation directory (parent of `metadata.json`). |
| `exists(conversation_id)` | Tries to read `metadata.json`. |
| `search(page_id, limit=20)` | Lists `sessions/`, loads all metadata, sorts by `created_at` descending, paginates with `page_id_to_offset` / `offset_to_page_id` (`openhands/utils/search_utils.py`). Returns `ConversationMetadataResultSet(results, next_page_id)`. |
| `get_all_metadata(ids)` | Concurrent `get_metadata` via `wait_all` (base class). |
| `validate_metadata(conversation_id, user_id)` | True only if metadata has that `user_id` (base class). |

All file I/O goes through `call_sync_from_async` to avoid blocking the event loop.

### `ConversationValidator`

`create_conversation_validator()` instantiates the class named by `OPENHANDS_CONVERSATION_VALIDATOR_CLS`. The default `validate(conversation_id, cookies_str, authorization_header)` ensures metadata exists (creating a stub `ConversationMetadata` with a default title if needed) and returns its `user_id`. It is used by the Socket.IO `connect` handler (see [Authentication and User Context](11.3-Authentication-and-User-Context.md)).

## Settings store and secrets store

| Store | Default | File | Load | Store |
|-------|---------|------|------|-------|
| `SettingsStore` | `FileSettingsStore` | `settings.json` | `Settings(**json)`; `None` if missing | `settings.model_dump_json(context={'expose_secrets': True})` |
| `SecretsStore` | `FileSecretsStore` | `secrets.json` | `UserSecrets(**json)`, dropping provider entries without a `token`; `None` if missing | `secrets.model_dump_json(context={'expose_secrets': True})` |

Both are single-tenant in OSS (the `user_id` argument to `get_instance` is ignored). They are selected by `ServerConfig.settings_store_class` and `secret_store_class`. The CLI also uses `FileSettingsStore` (see [CLI](15-CLI.md)).

## Data models

### `ConversationMetadata` (dataclass)

| Field | Type | Notes |
|-------|------|-------|
| `conversation_id` | `str` | |
| `selected_repository` | `str | None` | `owner/repo` |
| `user_id` | `str | None` | owner |
| `selected_branch` | `str | None` | updated when the agent switches branches |
| `git_provider` | `ProviderType | None` | |
| `title` | `str | None` | default from `get_default_conversation_title`, auto-generated later |
| `last_updated_at` | `datetime | None` | |
| `trigger` | `ConversationTrigger | None` | |
| `pr_number` | `list[int]` | PRs created via the MCP tools |
| `created_at` | `datetime` | UTC now by default |
| `llm_model` | `str | None` | |
| `accumulated_cost`, `prompt_tokens`, `completion_tokens`, `total_tokens` | numbers | updated from event `llm_metrics` |

`ConversationTrigger` values: `resolver`, `gui`, `suggested_task`, `openhands_api` (`REMOTE_API_KEY`), `slack`, `microagent_management`, `jira`, `jira_dc`, `linear`.

### `ConversationStatus` (enum)

`STARTING`, `RUNNING`, `STOPPED` (paused; may be restarted), `ARCHIVED` (cannot restart), `ERROR`.

### `Settings` (pydantic)

Persisted user preferences: `language`, `agent`, `max_iterations`, `security_analyzer`, `confirmation_mode`, `llm_model`, `llm_api_key`, `llm_base_url`, `remote_runtime_resource_factor`, `secrets_store` (legacy, always serialized empty), `enable_default_condenser`, `enable_sound_notifications`, `enable_proactive_conversation_starters`, `enable_solvability_analysis`, `user_consents_to_analytics`, `sandbox_base_container_image`, `sandbox_runtime_container_image`, `mcp_config`, `search_api_key`, `sandbox_api_key`, `max_budget_per_task`, `condenser_max_size` (validated `>= 20`), `email`, `email_verified`, `git_user_name`, `git_user_email`.

- API keys are `SecretStr`; `api_key_serializer` emits the raw value only when the serialization context has `expose_secrets=True`, and `None` for blank keys.
- `Settings.from_config()` builds settings from `config.toml` (returns `None` when no LLM API key is configured).
- `merge_with_config_settings()` merges config MCP servers into stored settings.

`ConversationInitData` (`openhands/server/session/conversation_init_data.py`) extends `Settings` for session start-up; see [Sessions](11.2-Sessions-and-Conversation-Management.md).

### `UserSecrets` (frozen pydantic)

| Field | Type |
|-------|------|
| `provider_tokens` | `MappingProxyType[ProviderType, ProviderToken]` |
| `custom_secrets` | `MappingProxyType[str, CustomSecret]` |

- The `convert_dict_to_mappingproxy` validator accepts plain dicts (as loaded from JSON) and converts them with `ProviderToken.from_value` / `CustomSecret.from_value`, skipping invalid entries.
- Serializers output `{provider: {token, host, user_id}}` and `{name: {secret, description}}`, masking values unless `expose_secrets`.
- `get_env_vars()` returns `{name: value}` for custom secrets; `set_event_stream_secrets(event_stream)` registers them for masking; `get_custom_secrets_descriptions()` returns `{name: description}` for the agent prompt.

## Extension points

| Interface | Configure with | Typical reason |
|-----------|----------------|----------------|
| `FileStore` | `file_store` config (`local`/`s3`/`google_cloud`/`memory`) | Choose a backend; add a new one by extending `get_file_store`. |
| Web hook | `file_store_web_hook_url`, `_headers`, `_batch` | Mirror writes to an external service. |
| `ConversationStore` | `ServerConfig.conversation_store_class` | Database-backed, multi-tenant metadata. |
| `SettingsStore` | `ServerConfig.settings_store_class` | Per-user settings in a DB. |
| `SecretsStore` | `ServerConfig.secret_store_class` | Encrypted per-user secrets. |
| `ConversationValidator` | `OPENHANDS_CONVERSATION_VALIDATOR_CLS` | Socket authorization. |

The enterprise edition replaces the three stores with `SaasConversationStore`, `SaasSettingsStore` and `SaasSecretsStore` (`enterprise/storage/`), see [Enterprise Server](18-Enterprise-Server.md).
