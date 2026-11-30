3-LLM Integration

# LLM Integration

All model calls in OpenHands go through the `LLM` class in `openhands/llm/llm.py`, a thin wrapper around [LiteLLM](https://github.com/BerriAI/litellm)'s `completion()`. LiteLLM provides the provider abstraction (OpenAI, Anthropic, Azure, Bedrock, Gemini, Ollama, any OpenAI-compatible server, ...); OpenHands adds configuration, retries, function-calling emulation, prompt caching, cost and token metrics, completion logging and model routing.

## Module map

| File | Contents |
|------|----------|
| `openhands/core/config/llm_config.py` | `LLMConfig` (the `[llm]` section) |
| `openhands/llm/llm.py` | `LLM(RetryMixin, DebugMixin)`, `LLM_RETRY_EXCEPTIONS` |
| `openhands/llm/async_llm.py`, `streaming_llm.py` | `AsyncLLM` (`litellm.acompletion`, cancellable via `check_stopped`) and `StreamingLLM` |
| `openhands/llm/retry_mixin.py` | `RetryMixin.retry_decorator` (tenacity) |
| `openhands/llm/debug_mixin.py` | `DebugMixin` prompt/response logging |
| `openhands/llm/fn_call_converter.py` | Converts tool calls to/from plain-text prompts for models without native function calling |
| `openhands/llm/model_features.py` | `ModelFeatures`, `get_features(model)` |
| `openhands/llm/metrics.py` | `Metrics`, `Cost`, `TokenUsage`, `ResponseLatency` |
| `openhands/llm/llm_registry.py` | `LLMRegistry`: one `LLM` per `service_id` |
| `openhands/llm/router/` | `RouterLLM`, `MultimodalRouter`, `ROUTER_LLM_REGISTRY` |
| `openhands/llm/bedrock.py` | `list_foundation_models`, `remove_error_modelId` |
| `openhands/utils/llm.py` | `get_supported_llm_models(config)` for the UI model picker |
| `openhands/server/services/conversation_stats.py` | `ConversationStats`: per-conversation metrics persistence |

## Call path

```mermaid
sequenceDiagram
    participant Agent as CodeActAgent.step
    participant LLM as LLM.completion (wrapper)
    participant Retry as RetryMixin (tenacity)
    participant Conv as fn_call_converter
    participant Lite as litellm.completion
    participant Met as Metrics
    Agent->>LLM: completion(messages, tools)
    LLM->>Retry: retry_decorator(num_retries, wait_exponential)
    alt model has no native function calling
        LLM->>Conv: convert_fncall_messages_to_non_fncall_messages
    end
    Retry->>Lite: partial(model, api_key, base_url, api_version, custom_llm_provider, timeout, drop_params, seed, ...)
    Lite-->>LLM: ModelResponse
    alt mocked function calling
        LLM->>Conv: convert_non_fncall_messages_to_fncall_messages
    end
    LLM->>Met: add_response_latency, _post_completion (cost, tokens)
    LLM-->>Agent: response with tool_calls
```

## `LLMRegistry` and service ids

`LLMRegistry` (`openhands/llm/llm_registry.py`) is created per conversation and owns every `LLM` instance, keyed by `service_id` (`'agent'`, `'condenser'`, `'draft_editor_llm'`, `'llm_for_routing.<name>'`, ...). `get_llm_from_agent_config('agent', agent_config)` resolves the agent's LLM (or a router, see [3.3](3.3-Named%20LLM%20Configs%20and%20Model%20Routing.md)); `request_extraneous_completion(service_id, llm_config, messages)` is used for one-off calls such as conversation-title generation. Each new LLM fires `RegistryEvent(llm, service_id)` to the subscriber, which is `ConversationStats.register_llm`, so all spend is tracked per service.

## Model capability detection

`get_features(model)` matches the normalized model name against glob lists in `model_features.py`:

| Feature | List | Effect |
|---------|------|--------|
| Native function calling | `FUNCTION_CALLING_PATTERNS` (Claude 3.5+/4, `gpt-4o*`, `gpt-4.1`, `gpt-5*`, `o3*`, `o4-mini*`, `gemini-2.5-pro*`, `qwen3-coder*`, `kimi-k2-*`, `deepseek-chat`, ...) | `_function_calling_active`, overridable with `native_tool_calling` |
| Reasoning effort | `REASONING_EFFORT_PATTERNS` (`o1`, `o3*`, `o4-mini`, `gemini-2.5-*`, `gpt-5*`, `deepseek-r1-0528*`) | Sends `reasoning_effort`, drops `temperature` / `top_p`; Gemini 2.5 Pro with effort `None/low/none` uses `thinking={'budget_tokens': 128}` |
| Prompt cache | `PROMPT_CACHE_PATTERNS` (Anthropic Claude models) | `is_caching_prompt_active()` when `caching_prompt=true`; messages get `cache_control` markers |
| Stop words | not in `SUPPORTS_STOP_WORDS_FALSE_PATTERNS` (`o1*`, `grok-4-0709`, `grok-code-fast-1`, `deepseek-r1-0528*`) | `STOP_WORDS` added in mocked function calling unless `disable_stop_word` |

`init_model_info()` loads `litellm.get_model_info` (or, for `litellm_proxy/` models, `GET <base_url>/v1/model/info` from the proxy) and fills `max_input_tokens` / `max_output_tokens` when they are not configured.

## Function-calling emulation

When the model lacks native tool calling (`mock_function_calling`), `convert_fncall_messages_to_non_fncall_messages` describes the tools in the system prompt and optionally adds an in-context example (skipped for `openhands-lm` and `devstral`); the response text is parsed back into tool calls by `convert_non_fncall_messages_to_fncall_messages`. Agents therefore always work with OpenAI-style tool calls.

## Completion logging

With `log_completions = true`, each call is written as JSON to `log_completions_folder` (`<model>-<timestamp>.json`, `/` replaced by `__`) containing `messages`, `response`, `kwargs`, `timestamp`, `cost` and, for mocked function calling, the original `fncall_messages` / `fncall_response`. `finalize_config` makes the folder path absolute.

Subpages: [3.1-LLM Providers](3.1-LLM%20Providers.md), [3.2-Retries and Error Handling](3.2-Retries%20and%20Error%20Handling.md), [3.3-Named LLM Configs and Model Routing](3.3-Named%20LLM%20Configs%20and%20Model%20Routing.md), [3.4-Cost Control and Metrics](3.4-Cost%20Control%20and%20Metrics.md).
