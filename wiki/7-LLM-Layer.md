7-LLM Layer
# LLM Layer

`openhands/llm/` wraps **LiteLLM**, which lets OpenHands talk to any supported provider (Anthropic, OpenAI, Azure, Bedrock, Gemini, Mistral, OpenRouter, Ollama, any OpenAI-compatible endpoint, the OpenHands LLM proxy, and others) through one interface.

## Classes

```mermaid
classDiagram
    class RetryMixin {
        retry_decorator(num_retries, retry_exceptions, min/max wait, multiplier, listener)
    }
    class DebugMixin {
        log_prompt()
        log_response()
    }
    class LLM {
        config: LLMConfig
        service_id: str
        metrics: Metrics
        model_info
        completion  (property)
        init_model_info()
        vision_is_active()
        is_caching_prompt_active()
        is_function_calling_active()
        get_token_count(messages)
        format_messages_for_llm(messages)
    }
    RetryMixin <|-- LLM
    DebugMixin <|-- LLM
    LLM <|-- AsyncLLM
    AsyncLLM <|-- StreamingLLM
    LLM <|-- RouterLLM
    RouterLLM <|-- MultimodalRouter
    class LLMRegistry {
        service_to_llm: dict
        active_agent_llm
        get_llm(service_id, config)
        get_llm_from_agent_config(service_id, agent_config)
        get_router(agent_config)
        request_extraneous_completion(service_id, cfg, messages)
        subscribe(callback)
    }
    LLMRegistry --> LLM
```

| Module | Purpose |
|--------|---------|
| `llm.py` | Synchronous `LLM`. Builds a `functools.partial(litellm.completion, …)` with model, keys, base URL, timeouts, sampling parameters, then wraps it with retries and logging |
| `async_llm.py` / `streaming_llm.py` | `acompletion` and streaming variants, used by a few callers |
| `llm_registry.py` | Per-conversation registry of LLM instances keyed by `service_id` |
| `fn_call_converter.py` | Emulates function calling for models without native tool support. See [Function Calling Conversion](7.1-Function-Calling-Conversion.md) |
| `model_features.py` | Pattern tables that decide `supports_function_calling`, `supports_reasoning_effort`, `supports_prompt_cache`, `supports_stop_words` |
| `metrics.py` | `Metrics`, `Cost`, `TokenUsage`, `ResponseLatency` |
| `retry_mixin.py` | Tenacity-based retries that notify a `retry_listener` (the UI shows `STATUS$LLM_RETRY`) |
| `debug_mixin.py` | Prompt and response logging (`LOG_TO_FILE`, `DEBUG_LLM`) |
| `llm_utils.py` | `check_tools`: fixes tool schemas for providers such as Gemini |
| `bedrock.py` | Lists Bedrock foundation models for the model picker |
| `router/` | Model routing. See [Model Routing and Metrics](7.2-Model-Routing-and-Metrics.md) |
| `tool_names.py` | Canonical tool name constants (`execute_bash`, `str_replace_editor`, `browser`, `finish`, `edit_file`, `task_tracker`) |

## Initialization details (`LLM.__init__`)

* Deep-copies the `LLMConfig` and creates a `Metrics(model_name)`.
* `init_model_info()` queries LiteLLM (or a LiteLLM proxy's `/model/info`) for context window and cost info, and fills in `max_input_tokens` / `max_output_tokens` when they are unset.
* Model rewriting: `openhands/<model>` becomes `litellm_proxy/<model>` with base URL `https://llm-proxy.app.all-hands.dev/`.
* Reasoning models (`supports_reasoning_effort`) get `reasoning_effort` and drop `temperature` / `top_p`. Gemini 2.5 Pro maps low or no effort to a small `thinking` budget.
* Azure models use `max_tokens` in place of `max_completion_tokens`. AWS credentials and safety settings (Mistral and Gemini) are passed through.
* `_function_calling_active` is `config.native_tool_calling` if set, else `get_features(model).supports_function_calling`.

## The `completion` wrapper

```mermaid
flowchart TD
    A[completion messages, tools] --> B[Message objects → dicts<br/>format_messages_for_llm]
    B --> C{function calling active?}
    C -- no, tools given --> D[convert_fncall_messages_to_non_fncall_messages<br/>+ stop words, drop tools]
    C -- yes --> E
    D --> E[log_prompt]
    E --> F[litellm.completion<br/>with retries]
    F --> G[record latency]
    G --> H{mocked fn calling?}
    H -- yes --> I[convert_non_fncall_messages_to_fncall_messages<br/>rebuild tool_calls]
    H -- no --> J
    I --> J[check choices non-empty]
    J --> K[_post_completion:<br/>cost, tokens, cache hits → Metrics]
    K --> L[optional log_completions JSON]
    L --> M[ModelResponse]
```

* **Retries** cover `APIConnectionError`, `RateLimitError`, `ServiceUnavailableError`, `Timeout`, `InternalServerError` and `LLMNoResponseError`, with exponential backoff (`num_retries=5`, `retry_min_wait=8`, `retry_max_wait=64`, `retry_multiplier=8` by default).
* `extra_body` (used for LiteLLM proxy metadata) is removed unless the model goes through `litellm_proxy`.
* `litellm.modify_params` is set from config so LiteLLM can patch empty messages.
* Cost comes from `litellm.completion_cost`, or `input_cost_per_token` / `output_cost_per_token` overrides, or the proxy's response header.
* With `log_completions = true`, every request and response is written to `log_completions_folder` as JSON. Evaluation uses this.

## `Message` model

`openhands/core/message.py` defines `Message(role, content: list[TextContent | ImageContent], tool_calls, tool_call_id, name, cache_enabled, vision_enabled, function_calling_enabled, force_string_serializer, …)`. Its `serialize_model()` emits either the list-of-content-blocks format (vision, caching, tools) or a plain string, depending on provider needs. `ConversationMemory` builds these objects and `LLM.format_messages_for_llm` serializes them.

## `LLMRegistry`

Created once per conversation (`create_registry_and_conversation_stats` in `server/services` / `core/setup.py`):

* At construction it builds the **active agent LLM** (`service_id='agent'`) from the default agent's LLM config.
* `get_llm(service_id, config)` returns the cached instance, or creates and registers a new one. Asking for the same ID with a different config raises an error.
* `get_router(agent_config)` returns the plain agent LLM for `noop_router`, or a `RouterLLM` subclass.
* `request_extraneous_completion` runs a one-off completion under a separate service ID. It is used, for example, for conversation titles (`utils/conversation_summary.py`) and the `/remember-prompt` endpoint.
* `subscribe(callback)` notifies `ConversationStats` of every new LLM so its metrics are tracked and saved.
