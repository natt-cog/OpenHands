6-LLM Integration
# LLM Integration

All model calls go through the `LLM` class in `openhands/llm/llm.py`, a wrapper around LiteLLM's `completion` that adds retries, function-calling emulation, prompt caching, cost and token metrics, and completion logging. Because LiteLLM supports many providers, OpenHands can use Anthropic, OpenAI, Gemini, Bedrock, OpenRouter, Ollama, LiteLLM proxies and other OpenAI-compatible endpoints with the same code.

Subpage: [Model Routing and LLM Registry](6.1-Model%20Routing%20and%20LLM%20Registry.md).

## Module map

| Module | Contents |
|---|---|
| `llm.py` | `LLM(RetryMixin, DebugMixin)`; `LLM_RETRY_EXCEPTIONS`; `completion` property |
| `async_llm.py` | `AsyncLLM`: `async_completion` using `litellm.acompletion`, cancellable through `should_continue` |
| `streaming_llm.py` | `StreamingLLM`: async streaming completion |
| `retry_mixin.py` | `RetryMixin.retry_decorator` built on `tenacity` (exponential backoff, retry listener) |
| `debug_mixin.py` | Prompt and response logging |
| `fn_call_converter.py` | Function-calling emulation for models without native tool calls (see [Tools and Function Calling](5.3-Tools%20and%20Function%20Calling.md)) |
| `model_features.py` | `ModelFeatures` and pattern tables for capability detection |
| `metrics.py` | `Metrics`, `Cost`, `ResponseLatency`, `TokenUsage` |
| `llm_registry.py` | `LLMRegistry`, `RegistryEvent` |
| `router/` | `RouterLLM`, `MultimodalRouter`, `ROUTER_LLM_REGISTRY` |
| `llm_utils.py` | `check_tools` (strips schema parts unsupported by some providers) |
| `bedrock.py` | Lists AWS Bedrock foundation models |
| `tool_names.py` | Constants for built-in tool names |

Message types live in `openhands/core/message.py`: `Message` (role, content list, tool calls, tool call id, name, flags for caching, vision and function calling) with `TextContent` and `ImageContent` parts. `Message.serialize_model()` produces either the list format (for vision and caching) or the plain string format.

## Initialization

`LLM.__init__(config, service_id, metrics=None, retry_listener=None)`:

1. stores the `LLMConfig` and creates a `Metrics(model_name=config.model)`;
2. calls `init_model_info()`, which queries LiteLLM (or a LiteLLM proxy's `/v1/model/info` when the model starts with `litellm_proxy/`) to fill `max_input_tokens` and `max_output_tokens`, and decides `_function_calling_active` from `model_features.get_features(model)` unless `native_tool_calling` is set;
3. builds a `functools.partial(litellm_completion, ...)` with model, API key, base URL, API version, custom provider, timeout, temperature, `top_p`, `top_k`, `drop_params`, `seed` and AWS credentials. Model-specific adjustments are made here, for example `reasoning_effort` for reasoning models (mapped to Gemini "thinking" budgets for Gemini 2.5 Pro), removing `temperature`/`top_p` for models that reject them, and Azure `max_tokens` handling;
4. wraps it with `retry_decorator(num_retries, retry_exceptions=LLM_RETRY_EXCEPTIONS, retry_min_wait, retry_max_wait, retry_multiplier, retry_listener)`.

## A completion call

```mermaid
flowchart TD
    A["llm.completion(messages, tools, ...)"] --> B["format Message objects to dicts"]
    B --> C{"function calling active?"}
    C -- no, tools given --> D["convert_fncall_messages_to_non_fncall_messages; add STOP_WORDS"]
    C -- yes --> E
    D --> E["log_prompt"]
    E --> F["litellm completion (with retries)"]
    F --> G{"empty choices?"}
    G -- yes --> X["raise LLMNoResponseError (retried)"]
    G -- no --> H{"emulated?"}
    H -- yes --> I["convert_non_fncall_messages_to_fncall_messages"]
    H -- no --> J
    I --> J["log_response; _post_completion: cost, latency, tokens"]
    J --> K{"log_completions?"}
    K -- yes --> L["write JSON to log_completions_folder"]
    K -- no --> M["return ModelResponse"]
    L --> M
```

Retries cover `APIConnectionError`, `RateLimitError`, `ServiceUnavailableError`, `litellm.Timeout`, `litellm.InternalServerError` and `LLMNoResponseError`. The `retry_listener` (set by the server session) lets the UI show retry progress; the controller sets `RATE_LIMITED` while retries for rate limits are in progress.

## Capabilities

| Method | Logic |
|---|---|
| `is_function_calling_active()` | Feature table or `native_tool_calling` override |
| `vision_is_active()` | Not `disable_vision` and LiteLLM reports vision support |
| `is_caching_prompt_active()` | `caching_prompt` and the model matches the prompt-cache pattern table |
| `get_token_count(messages)` | LiteLLM `token_counter`, or a `custom_tokenizer` |

`model_features.py` normalizes model names (dropping provider prefixes) and matches them against glob tables: `FUNCTION_CALLING_PATTERNS`, `REASONING_EFFORT_PATTERNS`, `PROMPT_CACHE_PATTERNS` and `SUPPORTS_STOP_WORDS_FALSE_PATTERNS`.

## Metrics

`Metrics` (`metrics.py`) holds `accumulated_cost`, a list of `Cost` entries, `ResponseLatency` entries and `TokenUsage` entries (prompt, completion, cache read, cache write, context window, per-turn tokens), plus `accumulated_token_usage`. `_post_completion` computes cost with LiteLLM's `completion_cost`, or from `input_cost_per_token`/`output_cost_per_token` when configured, or from the `x-litellm-response-cost` header of a proxy.

Metrics are aggregated per conversation by `ConversationStats` (`openhands/server/services/conversation_stats.py`), which subscribes to the `LLMRegistry`, keeps one `Metrics` per service id (`agent`, condenser, title generation, ...) and persists them to `conversation_stats.pkl`. The controller reads `get_combined_metrics()` to enforce the budget limit, and attaches a metrics snapshot to each action so the frontend can show cost.

## Configuration

`LLMConfig` (`openhands/core/config/llm_config.py`) is read from `[llm]` and named `[llm.<name>]` TOML sections or `LLM_*` environment variables. Main fields:

| Field | Default | Notes |
|---|---|---|
| `model` | `claude-sonnet-4-20250514` | LiteLLM model string |
| `api_key`, `base_url`, `api_version` | `None` | Provider credentials and endpoint |
| `aws_access_key_id`, `aws_secret_access_key`, `aws_region_name` | `None` | Bedrock |
| `num_retries`, `retry_multiplier`, `retry_min_wait`, `retry_max_wait` | 5, 8, 8, 64 | Backoff |
| `timeout` | `None` | Request timeout |
| `temperature`, `top_p`, `top_k`, `seed` | 0.0, 1.0, `None`, `None` | Sampling |
| `max_input_tokens`, `max_output_tokens`, `max_message_chars` | auto, auto, 30000 | Limits; long observations are truncated to `max_message_chars` |
| `input_cost_per_token`, `output_cost_per_token` | `None` | Custom pricing |
| `custom_llm_provider`, `ollama_base_url` | `None` | Provider overrides |
| `drop_params`, `modify_params` | `true` | Let LiteLLM drop or adjust unsupported params |
| `disable_vision`, `disable_stop_word`, `caching_prompt` | `None`, `false`, `true` | Feature switches |
| `native_tool_calling` | `None` | Force native tool calling on or off |
| `reasoning_effort` | `None` | Passed to reasoning models |
| `log_completions`, `log_completions_folder` | `false`, `logs/completions` | Write every request and response to disk |
| `custom_tokenizer` | `None` | Hugging Face tokenizer name |
| `safety_settings` | `None` | Gemini safety settings |
| `for_routing` | `false` | Marks a config as a routing target |

Named sections inherit unset fields from the generic `[llm]` section (`LLMConfig.from_toml_section`). An agent selects a named config with `[agent.<Name>] llm_config = "<name>"`, and some components (condensers, the resolver) refer to named configs too.
