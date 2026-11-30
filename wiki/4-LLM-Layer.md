4-LLM Layer
# LLM Layer

All model calls go through `openhands/llm/`, a thin layer over [LiteLLM](https://docs.litellm.ai) that adds retries, cost/latency/token metrics, function-calling emulation, prompt-caching and vision detection, completion logging and model routing.

## Components

| File | Class / function | Role |
|---|---|---|
| `llm.py` | `LLM(RetryMixin, DebugMixin)` | Wraps `litellm.completion` in `self._completion` (a `functools.partial`) and exposes `LLM.completion`. |
| `async_llm.py` | `AsyncLLM` | Async variant using `litellm.acompletion`, cancellable through `should_continue`. |
| `streaming_llm.py` | `StreamingLLM` | Async streaming variant. |
| `retry_mixin.py` | `RetryMixin.retry_decorator` | Tenacity retry policy. |
| `debug_mixin.py` | `DebugMixin` | Prompt/response debug logging (`log_prompt`, `log_response`). |
| `metrics.py` | `Metrics`, `Cost`, `TokenUsage`, `ResponseLatency` | Per-LLM accounting. |
| `llm_registry.py` | `LLMRegistry`, `RegistryEvent` | Creates and caches one `LLM` per `service_id`; notifies subscribers (e.g. `ConversationStats`). |
| `model_features.py` | `get_features`, `ModelFeatures` | Glob tables deciding function calling, reasoning effort, prompt cache and stop-word support. |
| `fn_call_converter.py` | `convert_fncall_messages_to_non_fncall_messages`, `convert_non_fncall_messages_to_fncall_messages` | Emulates tool calling for models without native support by describing tools in the prompt and parsing `<function=...>` blocks. |
| `router/base.py`, `router/rule_based/impl.py` | `RouterLLM`, `MultimodalRouter`, `ROUTER_LLM_REGISTRY` | Model routing. |
| `bedrock.py` | `list_foundation_models` | Lists AWS Bedrock models for the UI. |
| `llm_utils.py` | `check_tools` | Sanitises tool schemas per provider. |

## Call path

```mermaid
sequenceDiagram
    participant Agent as CodeActAgent.step
    participant LLM as LLM.completion (wrapper)
    participant Conv as fn_call_converter
    participant Lite as litellm.completion
    participant M as Metrics
    Agent->>LLM: messages + tools
    alt native tool calling inactive
        LLM->>Conv: convert_fncall_messages_to_non_fncall_messages
    end
    LLM->>Lite: retried by RetryMixin (LLM_RETRY_EXCEPTIONS)
    Lite-->>LLM: ModelResponse
    alt emulated tool calling
        LLM->>Conv: convert_non_fncall_messages_to_fncall_messages
    end
    LLM->>M: _post_completion: cost, tokens, latency
    opt log_completions
        LLM->>LLM: write JSON to log_completions_folder
    end
    LLM-->>Agent: ModelResponse with tool_calls
```

Key behaviours in `LLM.__init__` and the wrapper:

- **Model info**: `init_model_info()` queries LiteLLM (or a LiteLLM proxy's `/v1/model/info` when `base_url` points at one) to fill `max_input_tokens`/`max_output_tokens` when unset.
- **Function calling**: `is_function_calling_active()` is true when `native_tool_calling` is `True`, or when it is `None` and `get_features(model).supports_function_calling` matches `FUNCTION_CALLING_PATTERNS` (Claude 3.5/3.7/4, GPT-4o/4.1/5, o3/o4-mini, Gemini 2.5 Pro, Kimi K2, Qwen3 Coder, DeepSeek chat). Otherwise tools are injected as text and stop words (`</function`) are used unless `supports_stop_words` is false or `disable_stop_word` is set.
- **Reasoning models**: when `supports_reasoning_effort`, `reasoning_effort` is sent and `temperature`/`top_p` are dropped. Gemini 2.5 Pro maps `low`/`none` to `thinking={'budget_tokens': 128}`.
- **Provider quirks**: Azure uses `max_tokens` instead of `max_completion_tokens`; `safety_settings` only for Mistral/Gemini; Claude Opus 4.1 disables thinking and drops `top_p`.
- **OpenHands provider**: models prefixed `openhands/` are rewritten to `litellm_proxy/<name>` with `base_url=https://llm-proxy.app.all-hands.dev/`.
- **Vision and caching**: `vision_is_active()` (unless `disable_vision`) and `is_caching_prompt_active()` (`caching_prompt` plus `PROMPT_CACHE_PATTERNS`) control message formatting in `format_messages_for_llm`.
- **Empty responses**: an empty choice list raises `LLMNoResponseError`, which is retried; on retry the temperature is bumped from 0 to 1.0.
- **Token counting**: `get_token_count` uses `custom_tokenizer` when set, else LiteLLM's counter.

## Where LLMs are created

`LLMRegistry` (one per conversation) is the only factory. Service IDs in use include `agent` (the main agent LLM), `llm_for_routing.<name>`, `draft_editor_llm`, `condenser`, and ad-hoc services requested with `request_extraneous_completion` (e.g. conversation title generation in `openhands/utils/conversation_summary.py`). Requesting an existing `service_id` with a different config raises `ValueError`. `ConversationStats` (`openhands/server/services/conversation_stats.py`) subscribes to registry events so every LLM's `Metrics` is persisted and restored with the conversation.

Subpages:
- [4.1-LLM Providers, API and Self-Hosted]
- [4.2-Retries, Named LLM Configs, Model Routing and Cost Control]
