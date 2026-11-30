14-Storage

# Storage

`openhands/storage/` provides a small key/value file abstraction and the stores built on it. Events, conversation metadata, agent state, settings and secrets are all persisted through a `FileStore`.

## FileStore

```python
class FileStore:
    def write(self, path: str, contents: str | bytes) -> None: ...
    def read(self, path: str) -> str: ...
    def list(self, path: str) -> list[str]: ...
    def delete(self, path: str) -> None: ...
```

`get_file_store(file_store_type, file_store_path, web_hook_url, web_hook_headers, web_hook_batch)` in `storage/__init__.py`:

| `file_store` | Class | Notes |
|---|---|---|
| `local` (default) | `LocalFileStore` (`local.py`) | Under `file_store_path`, default `~/.openhands` |
| `s3` | `S3FileStore` (`s3.py`) | Bucket from `file_store_path`; credentials from AWS environment variables |
| `google_cloud` | `GoogleCloudFileStore` (`google_cloud.py`) | Bucket from `file_store_path` |
| anything else | `InMemoryFileStore` (`memory.py`) | For tests |

When `file_store_web_hook_url` is set, the store is wrapped by `WebHookFileStore` (one HTTP request per write/delete) or `BatchedWebHookFileStore` (`file_store_web_hook_batch = true`). If `SESSION_API_KEY` is set, it is sent as `X-Session-API-Key` to the hook. The nested-runtime setup uses this to mirror a sandbox's files back to the outer server.

## Layout

Paths come from `openhands/storage/locations.py`. Without a user id the base is `sessions/<sid>/`; with one it is `users/<user_id>/conversations/<sid>/`.

| Path | Content | Writer |
|---|---|---|
| `events/<id>.json` | One serialized event | `EventStream` |
| `event_cache/<start>-<end>.json` | Pages of 25 events for fast reads | `EventStream` |
| `metadata.json` | `ConversationMetadata` | `FileConversationStore` |
| `agent_state.pkl` | Pickled `State` (base64) | `StateTracker.save_state` |
| `conversation_stats.pkl` | Per-service LLM `Metrics` | `ConversationStats` |
| `llm_registry.json` | LLM registry data | `LLMRegistry` |
| `init.json` | Conversation init data | server |
| `exp_config.json` | Experiment config overrides | `POST /conversations/{id}/exp-config` |

User-level files: `settings.json` (`FileSettingsStore`) and `secrets.json` (`FileSecretsStore`).

## Stores

| Abstract class | Default | Main methods |
|---|---|---|
| `ConversationStore` (`storage/conversation/conversation_store.py`) | `FileConversationStore` | `save_metadata`, `get_metadata`, `validate_metadata`, `delete_metadata`, `exists`, `search` (paged), `get_all_metadata`, `get_instance(config, user_id)` |
| `SettingsStore` (`storage/settings/settings_store.py`) | `FileSettingsStore` | `load`, `store`, `get_instance` |
| `SecretsStore` (`storage/secrets/secrets_store.py`) | `FileSecretsStore` | `load`, `store`, `get_instance` |
| `ConversationValidator` (`storage/conversation/conversation_validator.py`) | default allows the OSS user | `validate(conversation_id, cookies_str, authorization_header)` used by Socket.IO connect |

Implementations are chosen by `ServerConfig` (`settings_store_class`, `secret_store_class`, `conversation_store_class`) and the `OPENHANDS_CONVERSATION_VALIDATOR_CLS` environment variable, so a deployment can store them in a database instead.

## Data models

`storage/data_models/`:

- `Settings`: user preferences shown in the UI: `language`, `agent`, `max_iterations`, `security_analyzer`, `confirmation_mode`, `llm_model`, `llm_api_key`, `llm_base_url`, `remote_runtime_resource_factor`, `secrets_store`, `enable_default_condenser`, `condenser_max_size`, `enable_sound_notifications`, `enable_proactive_conversation_starters`, `enable_solvability_analysis`, `user_consents_to_analytics`, `sandbox_base_container_image`, `sandbox_runtime_container_image`, `mcp_config`, `search_api_key`, `sandbox_api_key`, `max_budget_per_task`, `email`, `git_user_name`, `git_user_email`. `Settings.from_config()` builds defaults from `OpenHandsConfig`.
- `UserSecrets`: `provider_tokens` (per `ProviderType`: token, user id, host) and `custom_secrets` (name, value, description). Values are `SecretStr` and are exposed only when serialization context asks for it.
- `ConversationMetadata`: `conversation_id`, `user_id`, `selected_repository`, `selected_branch`, `git_provider`, `title`, `trigger`, `pr_number`, `created_at`, `last_updated_at`, `llm_model`, cost and token totals.
- `ConversationStatus`: `STARTING`, `RUNNING`, `STOPPED`, `ARCHIVED`, `ERROR`.

## Related pages

- [4-Event System](4-Event_System.md)
- [13-Server](13-Server.md)
