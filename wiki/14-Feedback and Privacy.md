14-Feedback and Privacy

# Feedback and Privacy

## Trajectory feedback (OSS)

`POST /api/conversations/{conversation_id}/submit-feedback` (`openhands/server/routes/feedback.py`, `submit_feedback`) collects all non-hidden events (`AsyncEventStoreWrapper` with `EventFilter(exclude_hidden=True)`) as the trajectory and builds a `FeedbackDataModel` (`openhands/server/data_models/feedback.py`):

| Field | Meaning |
|-------|---------|
| `version` | OpenHands version |
| `email` | Optional contact |
| `polarity` (`feedback` kept for compatibility) | `positive` or `negative` |
| `permissions` | `public` or `private` (default `private`) - whether the trajectory may be shared publicly |
| `trajectory` | Serialized events |

`store_feedback()` posts it to `FEEDBACK_URL` (`https://share-od-trajectory-3u9bw9tx.uc.gateway.dev/share_od_trajectory`). Before logging, the trajectory is elided (`elided [length: N]`) and any `token` is replaced with `elided`, so logs contain no trajectory content. Feedback is only sent when the user explicitly clicks the feedback buttons in the UI.

## SaaS feedback

`enterprise/server/routes/feedback.py` (`/feedback`): `POST /conversation` (`submit_conversation_feedback`, `FeedbackRequest`) stores a per-conversation rating in the `ConversationFeedback` table after verifying ownership (`_verify_conversation`), and `GET /conversation/{conversation_id}/batch` returns feedback for the conversation's event ids. Data stays in the SaaS database.

## Analytics consent

- `Settings.user_consents_to_analytics: bool | None` (`openhands/storage/data_models/settings.py`). `None` means "not asked yet": the frontend shows a consent prompt, and `POST /api/settings` keeps the existing value when the field is omitted (`openhands/server/routes/settings.py`).
- The frontend uses PostHog (`posthog-js`) with the key from `ServerConfig.posthog_client_key` (`POSTHOG_CLIENT_KEY` in SaaS). `handleCaptureConsent(consent)` (`frontend/src/utils/handle-capture-consent.ts`) calls `posthog.opt_in_capturing()` or `posthog.opt_out_capturing()`; `use-migrate-user-consent.ts` migrates older local consent values, and the setting is editable in `app-settings.tsx`.
- No backend analytics are sent from the OSS Python code; evaluation and CLI do not use PostHog.

```mermaid
flowchart LR
    U[User] -->|consent toggle| S[Settings.user_consents_to_analytics]
    S --> FE[handleCaptureConsent]
    FE -->|opt in / opt out| PH[(PostHog)]
    U -->|thumbs up/down + permissions| FB["/submit-feedback"]
    FB --> SF[store_feedback -> FEEDBACK_URL]
```

## Secret handling

- `SecretStr` is used for all credentials in config models (`LLMConfig.api_key`, `SandboxConfig.api_key`, `ProviderToken.token`, `CustomSecret.secret`) so they are not printed; `Settings` serializers expose secrets only with an explicit context.
- `EventStream.set_secrets` / `_replace_secrets` replace provider tokens and custom secrets with `<secret_hidden>` before events are persisted or sent to clients ([2.1-Event System](2.1-Event%20System.md)).
- Provider tokens are injected into the sandbox as environment variables rather than written to files ([10-Git Provider Integrations](10-Git%20Provider%20Integrations.md)); the runtime session is protected with `X-Session-API-Key`.
- Completion logs (`log_completions`) are written locally only when explicitly enabled.
- In SaaS, IdP tokens are encrypted (`TokenManager.encrypt_text`) and stored in the database.
