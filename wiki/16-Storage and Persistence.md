16-Storage and Persistence
# Storage and Persistence

Package: `openhands/storage/`

All durable state goes through one small `FileStore` abstraction. That makes it possible to keep conversations on local disk, in S3 or Google Cloud Storage, or in memory. Higher-level stores (settings, secrets, conversation metadata) sit on top of it and are pluggable.

## FileStore

```python
class FileStore:
    def write(self, path: str, contents: str | bytes) -> None
    def read(self, path: str) -> str
    def list(self, path: str) -> list[str]
    def delete(self, path: str) -> None
```

`storage/__init__.py:get_file_store(file_store_type, file_store_path, web_hook_url, web_hook_headers, web_hook_batch)`:

| `file_store` | Class | Notes |
|--------------|-------|-------|
| `local` (default) | `LocalFileStore(file_store_path)` | Default root `~/.openhands` |
| `s3` | `S3FileStore` | `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_S3_BUCKET`, `AWS_S3_ENDPOINT`, `AWS_S3_SECURE` |
| `google_cloud` | `GoogleCloudFileStore` | `GOOGLE_CLOUD_BUCKET_NAME`, `GOOGLE_APPLICATION_CREDENTIALS` |
| anything else | `InMemoryFileStore` | Tests and ephemeral use |

When `file_store_web_hook_url` is set, the store is wrapped in `WebHookFileStore` (or `BatchedWebHookFileStore` when `file_store_web_hook_batch` is set). Every write or delete is then mirrored to an HTTP endpoint, with `X-Session-API-Key` as the default header. Nested and sandboxed servers use this to sync events back to a parent server.

```mermaid
flowchart LR
    ES["EventStream / EventStore"] --> FS["FileStore"]
    ST["State.save_to_session"] --> FS
    CS["ConversationStats"] --> FS
    SS["FileSettingsStore (settings.json)"] --> FS
    SEC["FileSecretsStore (secrets.json)"] --> FS
    CONV["FileConversationStore (metadata.json)"] --> FS
    FS --> L["LocalFileStore"]
    FS --> S3["S3FileStore"]
    FS --> GCS["GoogleCloudFileStore"]
    FS --> MEM["InMemoryFileStore"]
    FS -. wrap .-> WH["WebHookFileStore / BatchedWebHookFileStore"]
```

## What is persisted

Paths come from `storage/locations.py`. Conversations live under `sessions/<sid>/`, or `users/<user_id>/conversations/<sid>/` when a user ID is present:

| Data | File | Written by |
|------|------|-----------|
| Events | `events/<id>.json`, `event_cache/<start>-<end>.json` | `EventStream.add_event` |
| Agent state | `agent_state.pkl` (pickled, base64) | `State.save_to_session` on every state change and at close |
| LLM metrics per service | `conversation_stats.pkl` | `ConversationStats.save_metrics` |
| Conversation metadata | `metadata.json` | `FileConversationStore` |
| Init data | `init.json` (path helper `get_conversation_init_data_filename`; not written by the OSS server) | — |
| Experiment overrides | `exp_config.json` | `POST /conversations/{id}/exp-config`, read by `ExperimentManager` |
| Task list | `TASKS.md` | `Runtime.run_action(TaskTrackingAction)` |
| User settings | `settings.json` | `FileSettingsStore` |
| User secrets | `secrets.json` | `FileSecretsStore` |
| JWT secret | `.jwt_secret` (generated on first use) | `core/config/utils.get_or_create_jwt_secret` |

## Pluggable stores

| ABC | Default | Methods | Configured via |
|-----|---------|---------|----------------|
| `SettingsStore` | `FileSettingsStore` | `load()`, `store(settings)`, `get_instance(config, user_id)` | `ServerConfig.settings_store_class` |
| `SecretsStore` | `FileSecretsStore` | `load()`, `store(secrets)`, `get_instance` | `ServerConfig.secret_store_class` |
| `ConversationStore` | `FileConversationStore` | `save_metadata`, `get_metadata`, `delete_metadata`, `exists`, `search(page_id, limit)`, `get_all_metadata`, `validate_metadata`, `get_instance` | `ServerConfig.conversation_store_class` |
| `ConversationValidator` | `ConversationValidator` | `validate(conversation_id, cookies, authorization) -> user_id` | `OPENHANDS_CONVERSATION_VALIDATOR_CLS` |

The enterprise server replaces these with database-backed versions (`SaasSettingsStore`, `SaasSecretsStore`, `SaasConversationStore`, `SaasConversationValidator`).

## Data models (`storage/data_models/`)

- `ConversationMetadata`: `conversation_id`, `selected_repository`, `user_id`, `selected_branch`, `git_provider`, `title`, `last_updated_at`, `trigger` (`ConversationTrigger`: `resolver`, `gui`, `suggested_task`, `openhands_api`, `slack`, `microagent_management`, `jira`, `jira_dc`, `linear`), `pr_number[]`, `created_at`, `llm_model`, `accumulated_cost`, `prompt_tokens`, `completion_tokens`, `total_tokens`.
- `ConversationStatus`, `ConversationMetadataResultSet`.
- `Settings` and `UserSecrets` (see [9.1-Conversation Management and Sessions](9.1-Conversation%20Management%20and%20Sessions.md)).

## Restoring a conversation

```mermaid
sequenceDiagram
    participant API as POST /conversations/{id}/start or socket join
    participant AS as AgentSession
    participant ST as State
    participant ES as EventStream
    API->>AS: start(...)
    AS->>ES: EventStream(sid, file_store) (cur_id from files)
    AS->>ST: State.restore_from_session(sid, file_store)
    ST-->>AS: State (agent_state in RESUMABLE_STATES -> resume_state)
    AS->>AS: AgentController(initial_state=state)
    AS->>AS: StateTracker._init_history: reload events start_id..end_id from EventStore
```
