7-LLM Layer

# LLM Layer

`openhands/llm/` wraps [LiteLLM](https://github.com/BerriAI/litellm) so that agents can call any supported provider (Anthropic, OpenAI, Gemini, Bedrock, OpenRouter, Ollama, OpenHands' own proxy, and others) through one interface, with retries, cost tracking, prompt caching and a fallback for models without native tool calling.

## Components

| Module | Class / function | Role |
|---|---|---|
| `llm.py` | `LLM(RetryMixin, DebugMixin)` | Synchronous completion wrapper around `litellm.completion` |
| `async_llm.py` | `AsyncLLM` | Async completion, cancellable through `should_continue` |
| `streaming_llm.py` | `StreamingLLM` | Async streaming completion |
| `retry_mixin.py` | `RetryMixin` | `tenacity` retry decorator with exponential backoff |
| `debug_mixin.py` | `DebugMixin` | Prompt and response logging |
| `fn_call_converter.py` | `convert_fncall_messages_to_non_fncall_messages` and reverse | Prompt-based tool calling |
| `model_features.py` | `get_features(model)` → `ModelFeatures` | Pattern tables: `supports_function_calling`, `supports_reasoning_effort`, `supports_prompt_cache`, `supports_stop_words` |
| `llm_utils.py` | `check_tools` | Provider-specific tool schema fixes (Gemini) |
| `metrics.py` | `Metrics`, `Cost`, `ResponseLatency`, `TokenUsage` | Usage accounting |
| `llm_registry.py` | `LLMRegistry`, `RegistryEvent` | Creates and caches LLMs per service id |
| `router/` | `RouterLLM`, `MultimodalRouter`, `ROUTER_LLM_REGISTRY` | Per-request model selection |
| `bedrock.py` | `list_foundation_models` | Bedrock model listing |
| `tool_names.py` | Constants | Tool names shared by agents and runtime |

## Completion pipeline

```mermaid
flowchart TD
    A[agent calls llm.completion messages, tools] --> B{native function calling?}
    B -- no --> C[fn_call_converter: tools to text prompt, add stop words]
    B -- yes --> D[pass tools as is]
    C --> E[apply caching flags, reasoning_effort, metadata]
    D --> E
    E --> F[litellm.completion with RetryMixin]
    F -- retryable error --> F
    F --> G{mocked function calling?}
    G -- yes --> H[parse text back into tool_calls]
    G -- no --> I[response]
    H --> I
    I --> J[_post_completion: cost, tokens, latency into Metrics]
    J --> K[optional log_completions JSON file]
```

Notes from `LLM.__init__` and the `completion` wrapper:

- The model name, keys, base URL, API version, timeouts, temperature, `top_p`, `top_k`, `max_output_tokens`, `seed`, `drop_params` and `custom_llm_provider` come from `LLMConfig`.
- `is_function_calling_active()` uses `native_tool_calling` from config, or `ModelFeatures.supports_function_calling` when unset.
- `is_caching_prompt_active()` requires `caching_prompt` and `supports_prompt_cache`; `ConversationMemory` then marks cache breakpoints on messages.
- `vision_is_active()` checks `disable_vision` and LiteLLM's `supports_vision`.
- `init_model_info()` reads LiteLLM model info (or the LiteLLM proxy model info endpoint for `litellm_proxy/` models; `openhands/<model>` is rewritten to `litellm_proxy/<model>` on the All Hands LLM proxy) to set `max_input_tokens` and `max_output_tokens`.
- Retries cover `APIConnectionError`, `RateLimitError`, `ServiceUnavailableError`, `litellm.Timeout`, `litellm.InternalServerError` and `LLMNoResponseError`, with `num_retries` (5), `retry_min_wait` (8 s), `retry_max_wait` (64 s) and `retry_multiplier` (8). A `retry_listener` lets the server report retry progress to the UI.
- `_completion_cost` uses `input_cost_per_token` / `output_cost_per_token` if configured, otherwise LiteLLM's cost tables or a cost header returned by a LiteLLM proxy.
- `format_messages_for_llm` serializes `Message` objects (`openhands/core/message.py`) with flags for vision, caching, function calling and string-only content.

## LLMRegistry

`LLMRegistry` is created once per conversation by `create_registry_and_conversation_stats` (`openhands/server/services/conversation_stats.py` and `openhands/core/setup.py`). It maps a **service id** to an `LLM`:

| Method | Use |
|---|---|
| `get_llm_from_agent_config('agent', agent_config)` | Main agent LLM, using the LLM config mapped to the agent |
| `get_llm(service_id, config)` | Other users: condensers (`condenser`), security analyzer, title generation, etc. Reusing a service id with another config raises an error |
| `get_router(agent_config)` | Returns the plain agent LLM for `noop_router`, otherwise `RouterLLM.from_config` |
| `request_extraneous_completion` | One-off completion (for example conversation titles) |
| `subscribe(callback)` / `notify` | Emits `RegistryEvent` on every new LLM |

`ConversationStats` subscribes to the registry, keeps one `Metrics` per service id, and saves them to `conversation_stats.pkl`. The controller's budget flag reads the combined cost.

## Model routing

`RouterLLM` extends `LLM` and holds a primary LLM plus `llms_for_routing` from `[model_routing]`. Each `completion` call runs `_select_llm(messages)` and forwards to the chosen LLM. `ROUTER_LLM_REGISTRY` maps router names to classes.

`MultimodalRouter` (`router/rule_based/impl.py`) routes to the primary model when a message contains images or when the conversation has exceeded the secondary model's `max_input_tokens` (sticky after the first overflow), and otherwise to the secondary model (config name `secondary_model`).

```mermaid
flowchart LR
    A[CodeActAgent] --> R[RouterLLM]
    R -->|images or too many tokens| P[primary LLM]
    R -->|otherwise| S[secondary_model LLM]
```

## Metrics

`Metrics` stores `accumulated_cost`, `max_budget_per_task`, `accumulated_token_usage`, and lists of `Cost`, `ResponseLatency` and `TokenUsage` (prompt, completion, cache read, cache write, context window, per-turn tokens). It supports `merge`, `diff`, `copy` and `get()` for serialization. The controller attaches a metrics snapshot to events (`llm_metrics`) so the UI can show cost and context usage.

## Related pages

- [3-Configuration](3-Configuration.md)
- [6.1-CodeActAgent and Tools](6.1-CodeActAgent_and_Tools.md)
