10-Storage
# Storage

`openhands/storage` provides a key-value `FileStore` for conversation data, and higher-level stores for settings, secrets and conversation metadata.

# `FileStore`

`FileStore` (`files.py`) has four methods: `write(path, contents)`, `read(path)`, `list(path)`, `delete(path)`.

`get_file_store(file_store_type, file_store_path, file_store_web_hook_url, file_store_web_hook_headers, file_store_web_hook_batch)` in `storage/__init__.py`:

| `file_store` | Class | Notes |
|---|---|---|
| `local` (default) | `LocalFileStore` (`local.py`) | Files under `file_store_path` (`~/.openhands`) |
| `memory` | `InMemoryFileStore` (`memory.py`) | Tests |
| `s3` | `S3FileStore` (`s3.py`) | AWS S3 or compatible; bucket and credentials from environment |
| `google_cloud` | `GoogleCloudFileStore` (`google_cloud.py`) | Google Cloud Storage |

If `file_store_web_hook_url` is set, the store is wrapped in `WebHookFileStore` (one HTTP call per write or delete) or `BatchedWebHookFileStore` (writes are queued and sent in batches on a timer or size limit). The default headers use `SESSION_API_KEY` when it is set. Nested runtimes use this to stream their events to the outer server.

```mermaid
flowchart LR
    ES[EventStream] --> W{web hook?}
    W -- yes --> WH[WebHookFileStore / BatchedWebHookFileStore] --> BASE
    W -- no --> BASE[Local / S3 / GCS / Memory FileStore]
    WH -.->|POST/DELETE path| HOOK[External service]
```

# Settings, secrets and conversation metadata

```mermaid
classDiagram
    class SettingsStore {
      <<abstract>>
      load() Settings
      store(Settings)
      get_instance(config, user_id)$
    }
    class SecretsStore {
      <<abstract>>
      load() UserSecrets
      store(UserSecrets)
      get_instance(config, user_id)$
    }
    class ConversationStore {
      <<abstract>>
      save_metadata()
      get_metadata(id)
      delete_metadata(id)
      exists(id)
      search(page_id, limit)
      get_all_metadata(ids)
      validate_metadata(id, user_id)
      get_instance(config, user_id)$
    }
    SettingsStore <|-- FileSettingsStore
    SecretsStore <|-- FileSecretsStore
    ConversationStore <|-- FileConversationStore
```

The file-based implementations store `settings.json` and `secrets.json` in the `FileStore` root, and `metadata.json` in each conversation directory. The enterprise edition replaces them with database stores (see 17).

# Data models (`storage/data_models/`)

| Model | Important fields |
|---|---|
| `Settings` | `language`, `agent`, `max_iterations`, `security_analyzer`, `confirmation_mode`, `llm_model`, `llm_api_key`, `llm_base_url`, `remote_runtime_resource_factor`, `secrets_store`, `enable_default_condenser`, `condenser_max_size`, `enable_sound_notifications`, `enable_proactive_conversation_starters`, `user_consents_to_analytics`, `sandbox_base_container_image`, `sandbox_runtime_container_image`, `mcp_config`, `search_api_key`, `sandbox_api_key`, `max_budget_per_task`, `email`, `git_user_name`, `git_user_email` |
| `UserSecrets` | `provider_tokens` (per `ProviderType`: token, user id, host) and `custom_secrets` (name to value and description). Read-only mappings; `set_event_stream_secrets` registers them for masking |
| `ConversationMetadata` | `conversation_id`, `selected_repository`, `selected_branch`, `git_provider`, `user_id`, `title`, `trigger`, `pr_number`, `created_at`, `last_updated_at`, `llm_model`, `accumulated_cost`, `prompt_tokens`, `completion_tokens`, `total_tokens` |
| `ConversationStatus`, `ConversationMetadataResultSet` | Status enum and paged search results |

`Settings.from_config()` builds initial settings from `config.toml` when no settings exist yet. Secret fields use Pydantic `SecretStr` and are only revealed when serialized with an explicit context.
