11-Storage and Persistence
# Storage and Persistence

`openhands/storage/` abstracts where OpenHands keeps events, conversation state, metadata, settings and secrets.

# FileStore

`storage/files.py` defines the `FileStore` interface: `write(path, contents)`, `read(path)`, `list(path)`, `delete(path)`. `storage/__init__.py:get_file_store(file_store_type, file_store_path, file_store_web_hook_url, file_store_web_hook_headers, file_store_web_hook_batch)` selects an implementation:

| `file_store` | Class | Notes |
|---|---|---|
| `local` (default in config) | `LocalFileStore` (`local.py`) | Requires `file_store_path` (default `~/.openhands`) |
| `s3` | `S3FileStore` (`s3.py`) | Bucket from `AWS_S3_BUCKET`, credentials from AWS env vars |
| `google_cloud` | `GoogleCloudFileStore` (`google_cloud.py`) | Bucket from `GOOGLE_CLOUD_BUCKET_NAME` |
| `memory` | `InMemoryFileStore` (`memory.py`) | Tests and ephemeral use |

When `file_store_web_hook_url` is set, the store is wrapped in `WebHookFileStore` or `BatchedWebHookFileStore` (`web_hook.py`, `batched_web_hook.py`), which forward every write/delete to an HTTP endpoint (with `X-Session-API-Key` when `SESSION_API_KEY` is set). Nested conversation containers use this to stream their files back to the outer server.

# Locations

`storage/locations.py` builds all paths:

```mermaid
flowchart TB
    ROOT[(file_store root)] --> S["sessions/&lt;sid&gt;/  (no user id)"]
    ROOT --> U["users/&lt;user_id&gt;/conversations/&lt;sid&gt;/"]
    S --> E["events/&lt;id&gt;.json"]
    S --> C["event_cache/&lt;start&gt;-&lt;end&gt;.json"]
    S --> M[metadata.json]
    S --> I[init.json]
    S --> A[agent_state.pkl]
    S --> R[llm_registry.json]
    S --> CS[conversation_stats.pkl]
    S --> X[exp_config.json]
    ROOT --> ST[settings.json]
    ROOT --> SE[secrets.json]
```

| Helper | Path |
|---|---|
| `get_conversation_dir(sid, user_id)` | `sessions/{sid}/` or `users/{user_id}/conversations/{sid}/` |
| `get_conversation_events_dir` | `.../events/` |
| `get_conversation_event_filename(sid, id, user_id)` | `.../events/{id}.json` |
| `get_conversation_metadata_filename` | `.../metadata.json` |
| `get_conversation_init_data_filename` | `.../init.json` |
| `get_conversation_agent_state_filename` | `.../agent_state.pkl` |
| `get_conversation_llm_registry_filename` | `.../llm_registry.json` |
| `get_conversation_stats_filename` | `.../conversation_stats.pkl` |
| `get_experiment_config_filename` | `.../exp_config.json` |

Events and cache pages are written by `EventStream` (see 3.2); `State` is pickled by `State.save_to_session`; stats by `ConversationStats`. The `init.json` and `llm_registry.json` helpers are path definitions only in the core package; no core module writes them.

# Stores

All three stores are abstract classes instantiated through `get_impl()` using the class names in `ServerConfig` (see 10-Server), each with an async `get_instance(config, user_id)` factory.

| Interface | Methods | Default implementation |
|---|---|---|
| `ConversationStore` (`conversation/conversation_store.py`) | `save_metadata`, `get_metadata`, `validate_metadata(conversation_id, user_id)`, `delete_metadata`, `exists`, `search(page_id, limit)`, `get_all_metadata` | `FileConversationStore` — `metadata.json` per conversation, sorted by `created_at` |
| `SettingsStore` (`settings/settings_store.py`) | `load()`, `store(settings)` | `FileSettingsStore` — `settings.json` |
| `SecretsStore` (`secrets/secrets_store.py`) | `load()`, `store(secrets)` | `FileSecretsStore` — `secrets.json` |

`conversation/conversation_validator.py` defines `ConversationValidator`, selected with `OPENHANDS_CONVERSATION_VALIDATOR_CLS`, used by the Socket.IO connect handler to check that a user may access a conversation.

# Data models (`storage/data_models/`)

## ConversationMetadata

`conversation_id`, `selected_repository`, `user_id`, `selected_branch`, `git_provider`, `title`, `last_updated_at`, `trigger` (`ConversationTrigger`: `resolver`, `gui`, `suggested_task`, `openhands_api`, `slack`, `microagent_management`, `jira`, `jira_dc`, `linear`), `pr_number` list, `created_at`, `llm_model`, `accumulated_cost`, `prompt_tokens`, `completion_tokens`, `total_tokens`. `ConversationMetadataResultSet` holds paginated results; `ConversationStatus` is `STARTING`, `RUNNING`, `STOPPED` or `ARCHIVED`.

## Settings

User-level preferences stored by `SettingsStore`: `language`, `agent`, `max_iterations`, `security_analyzer`, `confirmation_mode`, `llm_model`, `llm_api_key`, `llm_base_url`, `remote_runtime_resource_factor`, `enable_default_condenser`, `condenser_max_size`, `enable_sound_notifications`, `enable_proactive_conversation_starters`, `enable_solvability_analysis`, `user_consents_to_analytics`, `sandbox_base_container_image`, `sandbox_runtime_container_image`, `mcp_config`, `search_api_key`, `sandbox_api_key`, `max_budget_per_task`, `email`, `git_user_name`, `git_user_email`. `Settings.from_config()` builds defaults from `OpenHandsConfig`; secrets are serialized as masked values unless the `expose_secrets` context flag is set.

## UserSecrets

`UserSecrets(provider_tokens: dict[ProviderType, ProviderToken], custom_secrets: dict[str, CustomSecret])`. Provider tokens hold `token`, `user_id` and `host`; custom secrets hold `secret` and `description`. Secrets are `SecretStr` values and are never returned unmasked by the settings API.

# What is persisted when

```mermaid
sequenceDiagram
    participant API as REST API
    participant CS as ConversationStore
    participant AS as AgentSession
    participant ES as EventStream
    participant FS as FileStore
    API->>CS: save_metadata (create conversation)
    AS->>ES: add_event(...)
    ES->>FS: events/{id}.json (+ cache page every 25 events)
    Note over AS: on close or state change
    AS->>FS: agent_state.pkl, conversation_stats.pkl
    AS->>CS: update metrics, title, last_updated_at
```
