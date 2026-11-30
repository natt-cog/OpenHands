12-Feedback and Privacy
# Feedback and Privacy

This page maps `docs/usage/feedback.mdx` ("Providing Feedback", "Data Use and Privacy") and related privacy behaviour to the source.

## Trajectory feedback (open-source server)

```mermaid
sequenceDiagram
    participant UI as Frontend (thumbs up/down)
    participant API as POST /api/conversations/{id}/submit-feedback
    participant ES as EventStore
    participant FS as share_od_trajectory endpoint (All Hands AI)
    UI->>API: {email, version, polarity, permissions, token}
    API->>ES: AsyncEventStoreWrapper(filter=EventFilter(exclude_hidden=True))
    ES-->>API: events -> event_to_dict (trajectory)
    API->>FS: store_feedback(FeedbackDataModel) via httpx.post(FEEDBACK_URL)
    FS-->>API: {feedback_id, ...}
    API-->>UI: JSON (link with unique ID)
```

- Route: `submit_feedback` in `openhands/server/routes/feedback.py`, mounted under the conversation router.
- Model: `FeedbackDataModel` in `openhands/server/data_models/feedback.py` with `version`, `email`, `polarity` (`positive`/`negative`), legacy `feedback`, `permissions` (`public`/`private`) and `trajectory` (list of event dicts).
- Destination: `FEEDBACK_URL = 'https://share-od-trajectory-3u9bw9tx.uc.gateway.dev/share_od_trajectory'`, operated by All Hands AI (docs: "Who collects and stores the data?").
- Hidden events are excluded from the trajectory; the debug log elides the trajectory and any `token`.
- Public vs private: the `permissions` value is sent with the data; per the docs, public data may be released under the MIT license after an opt-out email and QC (removing emails and sensitive info), while private data is only visible to the OpenHands team, though a shareable link with a unique ID is still returned.
- Nothing is sent unless the user explicitly submits the form.

## Conversation ratings (SaaS)

`enterprise/server/routes/feedback.py` adds `POST /feedback/conversation` (`FeedbackRequest`: `conversation_id`, optional `event_id`, `rating` 1–5, optional `reason` and `metadata`) and `GET /feedback/conversation/{conversation_id}/batch`. Ratings are stored in the SaaS database as `ConversationFeedback` (`enterprise/storage/feedback.py`) after verifying the conversation belongs to the user; no trajectory is uploaded.

## Trajectory export

`GET /api/conversations/{id}/trajectory` (`openhands/server/routes/trajectory.py`) returns the filtered event list so users can download a trajectory locally. `save_trajectory_path` / `save_screenshots_in_trajectory` do the same for headless runs, and `replay_trajectory_path` replays a saved one.

## Analytics consent

- `Settings.user_consents_to_analytics: bool | None` (`openhands/storage/data_models/settings.py`); `None` means "not asked yet", which makes the frontend show a consent prompt.
- The frontend initializes PostHog only with `POSTHOG_CLIENT_KEY` from `GET /api/options/config` (`ServerConfig.posthog_client_key`) and calls `posthog.opt_in_capturing()` / `opt_out_capturing()` in `frontend/src/utils/handle-capture-consent.ts` according to the setting; it can be changed later under Settings → Application.
- The SaaS stores the same flag in `UserSettings`/`StoredSettings` (`enterprise/storage/user_settings.py`, `stored_settings.py`).

## Secret handling

| Mechanism | Code |
|---|---|
| API keys never serialized to clients | `Settings` field serializers return `**********`/`None` unless the serializer context has `expose_secrets`; `secrets_store` serializes empty provider tokens. |
| Secrets typed as `SecretStr` | `LLMConfig.api_key`, AWS keys, `sandbox.api_key`, `search_api_key`, provider tokens (`ProviderToken.token`). |
| Masking in events | `EventStream.set_secrets()` replaces secret values with `<secret_hidden>` before events are written to the file store. |
| User secrets | `UserSecrets` (`openhands/storage/data_models/user_secrets.py`) with `custom_secrets` and `provider_tokens`, stored by `SecretsStore` (`FileSecretsStore` locally); managed via `openhands/server/routes/secrets.py`; only names/descriptions are shown to the agent (`custom_secrets_descriptions`). |
| Logging | `openhands/core/logger.py` has a `SensitiveDataFilter` that redacts env-var-like secrets (keys containing `API_KEY`, `TOKEN`, `SECRET`, ...) from log records. |
| Local storage only | `log_completions`, trajectories and conversations stay in `file_store_path` unless S3/GCS or webhooks are configured. |

## Secrets manager (`docs/usage/common-settings.mdx`)

Custom secrets added under Settings → Secrets (`POST/PUT/DELETE /api/secrets`, `routes/secrets.py`) are stored in `UserSecrets.custom_secrets` (`CustomSecret`: `secret`, `description`). When a conversation starts, `AgentSession._create_runtime` calls `UserSecrets.get_env_vars()` and exports each secret into the sandbox as an environment variable with the secret's name; `set_event_stream_secrets` registers the values for `<secret_hidden>` masking; and only names and descriptions reach the prompt through `custom_secrets_descriptions` (`additional_info.j2`). A custom secret named like a provider token (e.g. `GITHUB_TOKEN`) overrides the provider token (`override_provider_tokens_with_custom_secret`).
