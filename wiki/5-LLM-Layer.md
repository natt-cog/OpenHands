5-LLM Layer
# LLM Layer

`openhands/llm` wraps model access. All agents, condensers and helpers (titles, security analysis) go through it.

| File | Contents |
|---|---|
| `llm.py` | `LLM(RetryMixin, DebugMixin)`: the synchronous completion wrapper around `litellm.completion` |
| `async_llm.py`, `streaming_llm.py` | `AsyncLLM` and `StreamingLLM` variants |
| `llm_registry.py` | `LLMRegistry` and `RegistryEvent` |
| `metrics.py` | `Metrics`, `Cost`, `TokenUsage`, `ResponseLatency` |
| `retry_mixin.py` | Tenacity-based retry decorator |
| `debug_mixin.py` | Prompt/response logging |
| `model_features.py` | `ModelFeatures` and `get_features(model)`: function calling, prompt caching, reasoning effort, stop words |
| `fn_call_converter.py` | Emulated function calling for models without native tool calls (see 5.1) |
| `router/` | `RouterLLM` base and `MultimodalRouter` (see 5.1) |
| `bedrock.py`, `llm_utils.py`, `tool_names.py` | Provider helpers and shared tool-name constants |

# `LLM`

```mermaid
flowchart LR
    C[caller: completion messages, tools] --> W[wrapper]
    W --> FC{native function calling?}
    FC -- no --> CONV[convert_fncall_messages_to_non_fncall_messages + stop words]
    FC -- yes --> L
    CONV --> L[litellm.completion with retry]
    L --> BACK{converted?}
    BACK -- yes --> PARSE[convert_non_fncall_messages_to_fncall_messages]
    BACK -- no --> POST
    PARSE --> POST[_post_completion: cost, tokens, latency]
    POST --> LOG[optional log_completions to folder]
    LOG --> R[ModelResponse]
```

What the wrapper does (`LLM.__init__` and the `wrapper` inside it):

- Builds a `functools.partial(litellm.completion, ...)` from `LLMConfig`: model, API key, base URL, API version, custom provider, timeout, temperature, top-p, max tokens, drop params, seed, AWS settings for Bedrock, and `reasoning_effort` for reasoning models.
- `init_model_info()` reads `litellm.get_model_info` (or a LiteLLM proxy's `/model/info`) to fill `max_input_tokens` and `max_output_tokens` when they are not set.
- Retries on `LLM_RETRY_EXCEPTIONS` = `APIConnectionError`, `RateLimitError`, `ServiceUnavailableError`, `litellm.Timeout`, `litellm.InternalServerError`, and `LLMNoResponseError`. It uses `num_retries`, `retry_min_wait`, `retry_max_wait` and `retry_multiplier`. A `retry_listener` callback lets the UI show retry progress.
- `vision_is_active()`, `is_caching_prompt_active()` and `is_function_calling_active()` report model features. They respect the `disable_vision`, `caching_prompt` and `native_tool_calling` overrides.
- `_post_completion()` records cost (`_completion_cost`, from LiteLLM pricing or the configured per-token costs), token usage including cache read/write tokens, and latency in `Metrics`.
- `get_token_count()` uses LiteLLM's token counter, or `custom_tokenizer` when set.
- `format_messages_for_llm()` serializes `Message` objects with the right flags for vision, caching and function calling.

# `LLMRegistry`

```mermaid
flowchart TD
    AG[Agent] -->|get_llm_from_agent_config 'agent'| REG[LLMRegistry]
    CD[Condenser] -->|get_llm 'condenser'| REG
    SRV[Server helpers] -->|request_extraneous_completion| REG
    REG -->|service_id -> LLM| CACHE[(service_to_llm)]
    REG -->|RegistryEvent| CS[ConversationStats]
    CS --> PKL[(conversation_stats.pkl)]
```

- `get_llm(service_id, config)` returns the cached `LLM` for `service_id` or creates one. Asking for the same id with a different config is an error.
- `get_router(agent_config)` returns the plain agent LLM when `model_routing.router_name == 'noop_router'`, else `RouterLLM.from_config(...)`.
- `request_extraneous_completion(service_id, llm_config, messages)` runs one-off completions (for example conversation title generation) that still count toward cost.
- `subscribe(callback)` / `notify(event)`: `ConversationStats` (`openhands/server/services/conversation_stats.py`) listens and keeps per-service `Metrics`. These are saved to `conversation_stats.pkl` and used for budget limits.

`create_registry_and_conversation_stats(config, sid, user_id, user_settings)` in `openhands/utils/utils.py` creates both objects for a conversation.

# Metrics

`Metrics` holds `accumulated_cost`, a list of `Cost` entries, `ResponseLatency` entries, per-response `TokenUsage` (prompt, completion, cache read, cache write, context window, response id), and `accumulated_token_usage`. `merge()` and `diff()` support delegate accounting. The controller attaches a snapshot to each agent action (`llm_metrics`) so the UI can show cost.
