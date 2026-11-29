13-Storage
# Storage

`openhands/storage/` provides a small, swappable persistence layer. Every durable piece of OpenHands data (events, state, metadata, settings, secrets, stats) goes through the `FileStore` interface or a store built on top of it.

## `FileStore` interface

```python
class FileStore:
    def write(self, path: str, contents: str | bytes) -> None: ...
    def read(self, path: str) -> str: ...
    def list(self, path: str) -> list[str]: ...
    def delete(self, path: str) -> None: ...
```

## Implementations

```mermaid
classDiagram
    FileStore <|-- LocalFileStore
    FileStore <|-- InMemoryFileStore
    FileStore <|-- S3FileStore
    FileStore <|-- GoogleCloudFileStore
    FileStore <|-- WebHookFileStore
    FileStore <|-- BatchedWebHookFileStore
    WebHookFileStore o-- FileStore : wraps
    BatchedWebHookFileStore o-- FileStore : wraps
```

| `file_store =` | Class | Configuration |
|----------------|-------|---------------|
| `local` (default) | `LocalFileStore(root)` | `file_store_path` (default `~/.openhands`) |
| `memory` | `InMemoryFileStore` | None. Data is lost on exit (tests, evaluation) |
| `s3` | `S3FileStore(bucket)` | Bucket from `file_store_path` or `AWS_S3_BUCKET`. `AWS_ACCESS_KEY_ID`, `AWS_SECRET_ACCESS_KEY`, `AWS_S3_ENDPOINT` (S3-compatible such as MinIO), `AWS_S3_SECURE` |
| `google_cloud` | `GoogleCloudFileStore(bucket)` | Bucket from `file_store_path` or `GOOGLE_CLOUD_BUCKET_NAME`. `GOOGLE_APPLICATION_CREDENTIALS` |

`get_file_store(file_store_type, file_store_path, web_hook_url, web_hook_headers, web_hook_batch)` builds the store and optionally wraps it.

## Webhook wrappers

Used when a nested OpenHands server (inside a sandbox) needs to mirror its writes to a parent server:

* **`WebHookFileStore`**: after each write it sends `POST {url}{path}` with the contents. After each delete it sends `DELETE {url}{path}`. Calls run on a background executor with 3 retries.
* **`BatchedWebHookFileStore`**: collects operations and sends one `POST {url}` with a JSON array of `{method, path, content, encoding?}` (base64 for binary data). It flushes when **5 s** have passed, when more than **1 MB** is pending, or when `flush()` is called.
* Default headers include `X-Session-API-Key` when `SESSION_API_KEY` is set.

## Paths (`storage/locations.py`)

| Function | Path (single-user) | Path (multi-user) |
|----------|--------------------|-------------------|
| `get_conversation_dir` | `sessions/{sid}/` | `users/{user_id}/conversations/{sid}/` |
| `get_conversation_events_dir` | `…/events/` | same |
| `get_conversation_event_filename` | `…/events/{id}.json` | same |
| `get_conversation_metadata_filename` | `…/metadata.json` | same |
| `get_conversation_init_data_filename` | `…/init.json` | same |
| `get_conversation_agent_state_filename` | `…/agent_state.pkl` | same |
| `get_conversation_llm_registry_filename` | `…/llm_registry.json` | same |
| `get_conversation_stats_filename` | `…/conversation_stats.pkl` | same |
| `get_experiment_config_filename` | `…/exp_config.json` | same |

Event cache pages are written to `…/event_cache/{start}-{end}.json` (see [Event Stream and Persistence](4.2-Event-Stream-and-Persistence.md)). User-level files (`settings.json`, `secrets.json`) are at the root of the file store in single-user mode.

## Higher-level stores

| Store | Purpose | Default | Page |
|-------|---------|---------|------|
| `ConversationStore` | Conversation metadata, search and pagination | `FileConversationStore` | [Authentication and User Data](12.3-Authentication-and-User-Data.md) |
| `SettingsStore` | User settings | `FileSettingsStore` | same |
| `SecretsStore` | Provider tokens and custom secrets | `FileSecretsStore` | same |
| `EventStore` / `EventStream` | Event log | – | [Event System](4-Event-System.md) |
| `ConversationStats` | Per-service LLM metrics | pickled file | [Model Routing and Metrics](7.2-Model-Routing-and-Metrics.md) |

`FileConversationStore.search(page_id, limit)` lists conversation directories, loads each `metadata.json`, sorts newest first (by `created_at`), and pages with an opaque base64 `page_id`. The `GET /api/conversations` route then drops conversations older than `conversation_max_age_seconds` (10 days by default).

## What lives where (local default)

```
~/.openhands/
├── settings.json              # FileSettingsStore
├── secrets.json               # FileSecretsStore
├── config.toml                # optional user config (CLI)
├── microagents/               # user microagents
└── sessions/
    └── <conversation_id>/     # events, state, metadata, stats, ...
```
