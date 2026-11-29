6-LLM Layer
# LLM Layer

`openhands/llm/` hides model providers behind one interface built on [LiteLLM](https://github.com/BerriAI/litellm). Agents, condensers, the LLM-based file editor, conversation-title generation and the LLM security analyzer all call models through it.

# Module map

| Module | Contents |
|---|---|
| `llm.py` | `LLM(RetryMixin, DebugMixin)` — main synchronous wrapper |
| `async_llm.py`, `streaming_llm.py` | `AsyncLLM` (`acompletion`) and `StreamingLLM` variants |
| `retry_mixin.py` | Tenacity-based retry decorator with exponential backoff |
| `debug_mixin.py` | Prompt/response logging |
| `fn_call_converter.py` | Function-calling emulation for non-tool models (see 5.3) |
| `model_features.py` | Pattern-based capability detection |
| `metrics.py` | `Metrics`, `Cost`, `ResponseLatency`, `TokenUsage` |
| `llm_registry.py` | `LLMRegistry` — creates and caches LLMs per service id (6.1) |
| `router/` | `RouterLLM` base and `MultimodalRouter` (6.1) |
| `bedrock.py` | AWS Bedrock model listing |
| `llm_utils.py` | Tool-compatibility checks (`check_tools`) |
| `tool_names.py` | Shared tool-name constants |

# `LLM` construction

`LLM(config: LLMConfig, service_id: str, metrics: Metrics | None = None, retry_listener=None)`:

- Calls `init_model_info()` to fetch LiteLLM model info (max input/output tokens) and to fill defaults.
- Model names with the `openhands/` prefix are rewritten to `litellm_proxy/` with base URL `https://llm-proxy.app.all-hands.dev/`.
- Handles provider-specific parameters: `reasoning_effort` for reasoning models (with a thinking budget for Gemini 2.5 Pro), `max_tokens` vs `max_completion_tokens`, Azure `api_version`, AWS credentials, OpenRouter headers, `safety_settings`, `seed`, `drop_params`, `modify_params`.
- Builds `self._completion = partial(litellm.completion, ...)` and wraps it with retry and logging.

# The completion pipeline

```mermaid
flowchart TB
    A[llm.completion messages, tools] --> B{function calling active?}
    B -- no and tools given --> C[convert to text prompt<br/>+ stop words]
    B -- yes --> D[format_messages_for_llm]
    C --> D
    D --> E[retry decorator<br/>num_retries, min/max wait, multiplier]
    E --> F[litellm.completion]
    F --> G{text-mode tools?}
    G -- yes --> H[convert text back to tool_calls]
    G -- no --> I
    H --> I[_post_completion<br/>cost, tokens, latency → Metrics]
    I --> J{log_completions?}
    J -- yes --> K[write JSON to log_completions_folder]
    J -- no --> L[return ModelResponse]
    K --> L
```

- **Retries** (`retry_mixin.py`) apply to `APIConnectionError`, `RateLimitError`, `ServiceUnavailableError`, `litellm.Timeout`, `InternalServerError` and `LLMNoResponseError`, using `LLMConfig.num_retries` (5), `retry_min_wait` (8 s), `retry_max_wait` (64 s), `retry_multiplier` (8). A `retry_listener` callback lets the server show `STATUS$LLM_RETRY` in the UI.
- **Cost** is computed with LiteLLM pricing or the `input_cost_per_token` / `output_cost_per_token` overrides.
- **Token counting** (`get_token_count`) uses LiteLLM or `custom_tokenizer`.

# Capability detection

`model_features.py` matches the model name against pattern lists and returns `ModelFeatures`:

| Feature | Effect |
|---|---|
| `supports_function_calling` | Native tool calls; otherwise emulation. Overridable by `native_tool_calling` |
| `supports_reasoning_effort` | Send `reasoning_effort` instead of temperature/top_p |
| `supports_prompt_cache` | Enables Anthropic-style `cache_control` markers when `caching_prompt` is on |
| `supports_stop_words` | Disabled for models that reject `stop` |

`vision_is_active()` combines LiteLLM vision support with `disable_vision`.

# Messages

`openhands/core/message.py` defines `Message(role, content: list[TextContent | ImageContent], cache_enabled, vision_enabled, function_calling_enabled, tool_calls, tool_call_id, name, force_string_serializer)`. Serialization switches between a list format (images, caching, tools) and a plain string format depending on the model's capabilities. `LLM.format_messages_for_llm` applies the flags of the current model before sending.

# Metrics

`Metrics` (`metrics.py`) records `accumulated_cost`, per-call `Cost`, `ResponseLatency`, and `TokenUsage` (`prompt_tokens`, `completion_tokens`, `cache_read_tokens`, `cache_write_tokens`, `context_window`, `per_turn_token`, `response_id`). It supports `merge`, `diff`, `copy` and `get()` (dict for the frontend). Metrics flow into `State.metrics`, event `llm_metrics`, `ConversationStats` and `ConversationMetadata` cost/token fields.
