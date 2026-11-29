4-LLM Integration
# LLM Integration

All model calls go through `openhands/llm/`. The `LLM` class wraps [LiteLLM](https://github.com/BerriAI/litellm), which gives OpenHands access to Anthropic, OpenAI, Google, AWS Bedrock, OpenRouter, Ollama, any OpenAI-compatible endpoint and more, with a single interface.

# Module map

| File | Purpose |
|---|---|
| `llm.py` | `LLM(RetryMixin, DebugMixin)`: configured, retrying, metered completion function |
| `async_llm.py`, `streaming_llm.py` | `AsyncLLM` and `StreamingLLM` variants built on the same config |
| `retry_mixin.py` | Tenacity-based retry decorator with exponential backoff and retry listeners |
| `debug_mixin.py` | Prompt/response debug logging |
| `fn_call_converter.py` | Emulates function calling for models that lack native tool calls |
| `model_features.py` | `get_features(model)` → `ModelFeatures(supports_function_calling, supports_reasoning_effort, supports_prompt_cache, supports_stop_words)` via model-name pattern matching |
| `metrics.py` | `Metrics`, `Cost`, `ResponseLatency`, `TokenUsage` |
| `llm_registry.py` | `LLMRegistry`: creates and caches `LLM` instances per service |
| `router/` | `RouterLLM` base, `ROUTER_LLM_REGISTRY`, `MultimodalRouter` |
| `bedrock.py` | Lists AWS Bedrock foundation models |
| `llm_utils.py`, `tool_names.py` | Helpers and tool-name constants |

# The `LLM` class

```mermaid
flowchart TB
    subgraph LLM
        CFG[LLMConfig] --> INIT[__init__: model features, init_model_info, tokenizer]
        INIT --> PART[functools.partial litellm.completion<br/>model, api_key, base_url, api_version,<br/>timeout, temperature, top_p, max_tokens, seed, ...]
        PART --> WRAP[wrapper: retry decorator]
    end
    MSGS[messages + tools] --> WRAP
    WRAP --> FC{native function calling active?}
    FC -- no, tools given --> CONV[convert_fncall_messages_to_non_fncall_messages<br/>+ stop words]
    CONV --> CALL[litellm completion]
    FC -- yes --> CALL
    CALL --> BACK{emulated?}
    BACK -- yes --> PARSE[convert_non_fncall_messages_to_fncall_messages]
    BACK -- no --> POST
    PARSE --> POST[_post_completion: cost, tokens, latency -> Metrics]
    POST --> LOG[optional log_completions to log_completions_folder]
    LOG --> RESP[ModelResponse]
```

Key behaviors from `llm.py`:

- **Retries.** Retries on `APIConnectionError`, `RateLimitError`, `ServiceUnavailableError`, `litellm.Timeout`, `litellm.InternalServerError` and `LLMNoResponseError`, using `num_retries`, `retry_min_wait`, `retry_max_wait`, `retry_multiplier`. A `retry_listener` lets the server notify the UI of retries.
- **OpenHands provider.** Models prefixed `openhands/` are rewritten to `litellm_proxy/<model>` with base URL `https://llm-proxy.app.all-hands.dev/`.
- **Feature detection.** `init_model_info()` queries LiteLLM model info (or the LiteLLM proxy's `/model/info`) to fill `max_input_tokens`/`max_output_tokens`. `vision_is_active()`, `is_caching_prompt_active()` and `is_function_calling_active()` combine model features with config flags (`disable_vision`, `caching_prompt`, `native_tool_calling`).
- **Reasoning models.** `reasoning_effort` is passed when supported; some parameters (e.g. temperature/top_p) are dropped for models that reject them.
- **Cost.** `_completion_cost()` uses LiteLLM pricing, the response's hidden cost header, or `input_cost_per_token`/`output_cost_per_token` overrides.
- **Token counting.** `get_token_count()` uses LiteLLM token counters, optionally with `custom_tokenizer`.
- **Message formatting.** `format_messages_for_llm()` serializes `Message` objects, honoring vision, prompt caching and function-calling flags.

# Function-calling emulation

When a model does not support native tool calls (or `native_tool_calling = false`), `fn_call_converter.py`:

1. Appends a textual description of the tools and an in-context example to the system/user message.
2. Converts previous assistant tool calls and tool results into tagged text (`<function=...><parameter=...>`).
3. Sets stop words so the model stops after one function call.
4. Parses the model's text back into OpenAI-style `tool_calls`, so agents always see a uniform response.

# Messages

`openhands/core/message.py` defines `Message` (role, content list, `tool_calls`, `tool_call_id`, `name`, flags `cache_enabled`, `vision_enabled`, `function_calling_enabled`, `force_string_serializer`) with `TextContent` and `ImageContent`. `ConversationMemory` produces these from events (see [5.1-Conversation Memory and Condensers](5.1-Conversation%20Memory%20and%20Condensers.md)).

See [4.1-LLM Registry Routing and Metrics](4.1-LLM%20Registry%20Routing%20and%20Metrics.md) for how instances are created and shared.
