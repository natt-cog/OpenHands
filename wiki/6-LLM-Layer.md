6-LLM Layer

# LLM Layer

## Purpose

`openhands/llm/` wraps [LiteLLM](https://docs.litellm.ai/) to give every OpenHands component (agents, condensers, the LLM-based editor, title generation, the resolver) one uniform completion interface. The layer is responsible for:

- building a pre-configured `litellm.completion` call from an `LLMConfig` (model, keys, base URL, sampling parameters, provider quirks);
- retrying transient failures with exponential backoff;
- emulating function calling for models without native tool support ([Function Calling and Message Formatting](6.2-Function-Calling-and-Message-Formatting.md));
- serializing OpenHands `Message` objects into provider-compatible dicts (vision, prompt caching, tool calls);
- discovering model capabilities (context window, max output tokens, vision, prompt caching, reasoning effort);
- recording cost, token usage and latency in a `Metrics` object ([LLM Registry and Metrics](6.1-LLM-Registry-and-Metrics.md));
- optional debug logging of prompts/responses and raw completion dumps;
- optional routing between several models ([Model Routing](6.3-Model-Routing.md)).

## Files

| File | Contents |
|---|---|
| `openhands/llm/llm.py` | `LLM` class, `LLM_RETRY_EXCEPTIONS` |
| `openhands/llm/async_llm.py` | `AsyncLLM(LLM)` - `async_completion` via `litellm.acompletion` |
| `openhands/llm/streaming_llm.py` | `StreamingLLM(AsyncLLM)` - `async_streaming_completion` (async generator) |
| `openhands/llm/retry_mixin.py` | `RetryMixin.retry_decorator()`, `log_retry_attempt()` (tenacity) |
| `openhands/llm/debug_mixin.py` | `DebugMixin.log_prompt()`, `log_response()` |
| `openhands/llm/model_features.py` | `ModelFeatures`, `get_features()`, `normalize_model_name()`, `model_matches()`, pattern tables |
| `openhands/llm/llm_utils.py` | `check_tools()` - Gemini-specific tool schema sanitizing |
| `openhands/llm/tool_names.py` | Tool name constants (`EXECUTE_BASH_TOOL_NAME`, `STR_REPLACE_EDITOR_TOOL_NAME`, `BROWSER_TOOL_NAME`, `FINISH_TOOL_NAME`, `LLM_BASED_EDIT_TOOL_NAME`, `TASK_TRACKER_TOOL_NAME`) |
| `openhands/llm/bedrock.py` | `list_foundation_models()`, `remove_error_modelId()` for AWS Bedrock model listing |
| `openhands/llm/fn_call_converter.py` | Function-calling emulation (see 6.2) |
| `openhands/llm/metrics.py` | `Metrics`, `Cost`, `TokenUsage`, `ResponseLatency` (see 6.1) |
| `openhands/llm/llm_registry.py` | `LLMRegistry`, `RegistryEvent` (see 6.1) |
| `openhands/llm/router/` | `RouterLLM`, `MultimodalRouter` (see 6.3) |
| `openhands/core/config/llm_config.py` | `LLMConfig` |
| `openhands/core/message.py` | `Message`, `TextContent`, `ImageContent` (see 6.2) |

`openhands/llm/__init__.py` exports `LLM`, `AsyncLLM`, `StreamingLLM`.

```mermaid
classDiagram
    class RetryMixin {
        +retry_decorator(**kwargs)
        +log_retry_attempt(retry_state)
    }
    class DebugMixin {
        +log_prompt(messages)
        +log_response(resp)
    }
    class LLM {
        +config: LLMConfig
        +service_id: str
        +metrics: Metrics
        +model_info
        +completion
        +init_model_info()
        +vision_is_active()
        +is_caching_prompt_active()
        +is_function_calling_active()
        +format_messages_for_llm(messages)
        +get_token_count(messages)
    }
    class AsyncLLM {
        +async_completion
    }
    class StreamingLLM {
        +async_streaming_completion
    }
    class RouterLLM
    RetryMixin <|-- LLM
    DebugMixin <|-- LLM
    LLM <|-- AsyncLLM
    AsyncLLM <|-- StreamingLLM
    LLM <|-- RouterLLM
    LLM --> Metrics
    LLM --> LLMConfig
```

## Creating an LLM

```python
LLM(config: LLMConfig, service_id: str, metrics: Metrics | None = None,
    retry_listener: Callable[[int, int], None] | None = None)
```

In practice most code obtains LLMs through `LLMRegistry` (`get_llm`, `get_llm_from_agent_config`, `get_router`, `request_extraneous_completion`) so that every LLM is tracked under a `service_id` for metrics. Exceptions are the resolver (`openhands/resolver/interfaces/issue_definitions.py`, `openhands/resolver/send_pull_request.py`), which instantiates `LLM(llm_config, service_id='resolver')` directly.

Constructor steps (`LLM.__init__`):

1. Deep-copies `config`; creates `Metrics(model_name=config.model)` unless one is passed.
2. If `log_completions` is set, requires and creates `log_completions_folder`.
3. `init_model_info()` (see below) - fills `max_input_tokens`, `max_output_tokens`, and decides whether function calling is active.
4. Loads a `custom_tokenizer` via `litellm.utils.create_pretrained_tokenizer` if configured.
5. Builds base kwargs: `temperature`, `max_completion_tokens`, plus `top_k` / `top_p` if set.
6. Applies provider and model quirks:

| Condition | Adjustment |
|---|---|
| model starts with `openhands/` | rewritten to `litellm_proxy/<name>` with `base_url = https://llm-proxy.app.all-hands.dev/` |
| `get_features(model).supports_reasoning_effort` | sets `reasoning_effort`; removes `temperature` and `top_p`. For `gemini-2.5-pro` with effort `None`/`low`/`none`, uses `thinking={'budget_tokens': 128}` and `allowed_openai_params=['thinking']` instead |
| model starts with `azure` | uses `max_tokens` instead of `max_completion_tokens` |
| `mistral` or `gemini` with `safety_settings` | passes `safety_settings` |
| always | `aws_region_name`; `aws_access_key_id` / `aws_secret_access_key` if set (Bedrock) |
| `claude-opus-4-1` | `thinking={'type': 'disabled'}`; drops `top_p` if both `temperature` and `top_p` are present |

7. Creates `self._completion = partial(litellm.completion, model, api_key, base_url, api_version, custom_llm_provider, timeout, drop_params, seed, **kwargs)`.
8. Wraps it in a retrying `wrapper` (below) and exposes it through the `completion` property.

`LLMConfig.model_post_init` (`openhands/core/config/llm_config.py`) also mutates config and environment: sets `OR_SITE_URL` / `OR_APP_NAME` for OpenRouter, defaults `reasoning_effort` to `'high'` for non-`gemini-2.5-pro` models, defaults `api_version='2024-12-01-preview'` for Azure, and exports AWS credentials as environment variables for LiteLLM Bedrock.

## The completion wrapper

`LLM.completion(**kwargs)` is the synchronous entry point used by agents (`self.llm.completion(messages=..., tools=..., ...)`).

```mermaid
flowchart TD
    A["completion(messages, tools, ...)"] --> B{"messages are Message objects?"}
    B -- yes --> C["format_messages_for_llm()"]
    B -- no --> D["use dicts as-is"]
    C --> E{"tools given and native FC inactive?"}
    D --> E
    E -- yes --> F["convert_fncall_messages_to_non_fncall_messages(); set stop=STOP_WORDS; pop tools"]
    E -- no --> G["keep tools"]
    F --> H["log_prompt(); litellm.modify_params; drop extra_body unless litellm_proxy"]
    G --> H
    H --> I["litellm.completion (retry decorated)"]
    I --> J["metrics.add_response_latency()"]
    J --> K{"mocked FC?"}
    K -- yes --> L["convert_non_fncall_messages_to_fncall_messages(); replace choices[0].message"]
    K -- no --> M["check choices non-empty"]
    L --> M
    M --> N["log_response(); _post_completion() cost and tokens"]
    N --> O{"log_completions?"}
    O -- yes --> P["write JSON to log_completions_folder"]
    O -- no --> Q["return ModelResponse"]
    P --> Q
```

Notes:

- Positional `(model, messages)` calls are tolerated; the model argument is ignored (the configured model always wins).
- Function-calling emulation: when `is_function_calling_active()` is false and `tools` are passed, messages are rewritten into a text protocol, `stop=['</function']` is added if `get_features(model).supports_stop_words` and `disable_stop_word` is false, and `tool_choice` is removed (or set to `'none'` for `openhands-lm`). The in-context learning example is skipped for `openhands-lm` and `devstral` models. The text response is parsed back into `tool_calls`, so callers always see native-looking responses.
- `litellm.modify_params` is set globally from `config.modify_params` before each call.
- `extra_body` (used by CodeAct for trace metadata) is removed unless the model contains `litellm_proxy`.
- An empty `choices` list raises `LLMNoResponseError` (retried).
- With `log_completions`, a JSON file `<model with / replaced by __>-<timestamp>.json` contains messages, response, kwargs, cost and, in mock mode, both the raw text and the converted function-calling versions.

## Retries (`RetryMixin`)

`retry_decorator(num_retries, retry_exceptions, retry_min_wait, retry_max_wait, retry_multiplier, retry_listener)` builds a tenacity `retry(...)`:

- `stop = stop_after_attempt(num_retries) | stop_if_should_exit()` (the latter aborts on process shutdown, `openhands/utils/tenacity_stop.py`);
- `wait = wait_exponential(multiplier, min, max)`;
- `retry = retry_if_exception_type(retry_exceptions)`, `reraise=True`.
- `before_sleep` logs the attempt (`log_retry_attempt` annotates the exception with `retry_attempt` / `max_retries`), calls `retry_listener(attempt, max)` (the server uses this to notify the UI, see `Session._notify_on_llm_retry`), and on `LLMNoResponseError` with temperature 0 bumps temperature to 1.0 for the next attempt.

Retried exceptions (`LLM_RETRY_EXCEPTIONS`): `APIConnectionError`, `RateLimitError`, `ServiceUnavailableError`, `litellm.Timeout`, `litellm.InternalServerError`, `LLMNoResponseError`.

Other errors (e.g. `ContextWindowExceededError`, `BadRequestError`, authentication errors) propagate to the caller; the [Agent Controller](4-Agent-Controller.md) handles context-window errors by requesting condensation.

## Model capability detection

### `init_model_info()`

Runs once per instance:

1. For `openrouter*` models: `litellm.get_model_info(model)`.
2. For `litellm_proxy/*` models: `GET {base_url}/v1/model/info` with the API key; picks the entry whose `model_name` matches.
3. Fallbacks: `litellm.get_model_info(model.split(':')[0])`, then `litellm.get_model_info(model.split('/')[-1])`.
4. For `huggingface*` models, changes `top_p` from 1 to 0.9.
5. Sets `config.max_input_tokens` from model info if unset.
6. Sets `config.max_output_tokens` if unset: 64000 for Claude 3.7 Sonnet; otherwise `max_output_tokens` or `max_tokens` from model info.
7. `_function_calling_active = config.native_tool_calling` if explicitly set, otherwise `get_features(model).supports_function_calling`.

### `model_features.py`

`get_features(model) -> ModelFeatures(supports_function_calling, supports_reasoning_effort, supports_prompt_cache, supports_stop_words)` matches the model against glob pattern lists:

| Table | Examples |
|---|---|
| `FUNCTION_CALLING_PATTERNS` | `claude-3-7-sonnet*`, `claude-3-5-sonnet*`, `claude-sonnet-4*`, `claude-opus-4*`, `gpt-4o*`, `gpt-4.1`, `gpt-5*`, `o3*`, `o4-mini*`, `gemini-2.5-pro*`, `kimi-k2-instruct`, `qwen3-coder*`, `deepseek-chat` |
| `REASONING_EFFORT_PATTERNS` | `o1`, `o3`, `o3-mini`, `o4-mini`, `gemini-2.5-flash`, `gemini-2.5-pro`, `gpt-5*`, `deepseek-r1-0528*` |
| `PROMPT_CACHE_PATTERNS` | Claude 3.x Sonnet/Haiku/Opus variants, `claude-sonnet-4*`, `claude-opus-4*` |
| `SUPPORTS_STOP_WORDS_FALSE_PATTERNS` | `o1*`, `grok-4-0709`, `grok-code-fast-1`, `deepseek-r1-0528*` |

`model_matches()` matches patterns without `/` against `normalize_model_name()` (lowercased basename after the last `/`, with an Ollama-style `:tag` and a `-gguf` suffix removed), and patterns containing `/` against the full lowercased model string.

### Other capability checks

| Method | Logic |
|---|---|
| `vision_is_active()` | `not config.disable_vision and _supports_vision()`; `_supports_vision()` returns true if `OPENHANDS_FORCE_VISION` is truthy, or `litellm.supports_vision(model)` / basename, or `model_info['supports_vision']` |
| `is_caching_prompt_active()` | `config.caching_prompt and get_features(model).supports_prompt_cache` |
| `is_function_calling_active()` | cached result from `init_model_info()` |
| `_is_local()` | `base_url` contains `localhost`/`127.0.0.1`/`0.0.0.0`, or model starts with `ollama` |

## Message formatting

`format_messages_for_llm(messages)` sets per-message serialization flags then calls `model_dump()`:

- `cache_enabled = is_caching_prompt_active()`, `vision_enabled = vision_is_active()`, `function_calling_enabled = is_function_calling_active()`;
- `force_string_serializer = True` for models containing `deepseek`, for `kimi-k2-instruct` on `groq`, and for `openrouter/anthropic/claude-sonnet-4`.

Details of the list vs. string serializers are on [Function Calling and Message Formatting](6.2-Function-Calling-and-Message-Formatting.md).

## Cost, tokens and latency

`_post_completion(response)` is called after every successful completion:

- `_completion_cost(response)`: uses the `llm_provider-x-litellm-response-cost` header if present, else `litellm.completion_cost(...)`, then retries with the provider prefix stripped. Custom `input_cost_per_token` / `output_cost_per_token` from config are passed as `custom_cost_per_token`. If cost cannot be computed, `cost_metric_supported` is turned off for that instance. Cost is added to `self.metrics` via `add_cost()`.
- Usage: reads `prompt_tokens`, `completion_tokens`, `prompt_tokens_details.cached_tokens` (cache reads), `model_extra['cache_creation_input_tokens']` (Anthropic cache writes) and the context window from `model_info['max_input_tokens']`, then calls `metrics.add_token_usage(..., response_id=response.id)`.
- Latency is recorded in the wrapper via `metrics.add_response_latency(latency, response_id)`.

`get_token_count(messages)` uses `litellm.token_counter(model, messages, custom_tokenizer)`; `Message` objects are first formatted to dicts. It returns 0 on error.

## Async and streaming variants

`AsyncLLM` builds `_async_completion = partial(litellm.acompletion, ...)` with the same retry decorator (no retry listener) and exposes `async_completion`. The wrapper sets `reasoning_effort` for supported models, logs the prompt, runs a background `check_stopped()` task polling `config.on_cancel_requested_fn` (if present), and calls `_post_completion()` on the response. It does not perform message formatting or function-calling emulation.

`StreamingLLM` adds `async_streaming_completion` with `stream=True`; it yields chunks, checks `on_cancel_requested_fn` before each chunk (raising `UserCancelledError`), logs `delta.content`, and calls `_post_completion(chunk)` per chunk.

Within the core repository the agents and server use the synchronous `LLM`; the async classes are public API for other consumers.

## Debug logging (`DebugMixin`)

When the OpenHands logger is at `DEBUG`, `log_prompt()` writes all message contents (text, or image URLs if vision is active) separated by `----------` to `llm_prompt_logger`, and `log_response()` writes the reply text plus `Function call: name(args)` lines to `llm_response_logger` (`openhands/core/logger.py`). Nothing is built when debug logging is off.

## Bedrock model listing

`openhands/llm/bedrock.py` is used by `get_supported_llm_models()` in `openhands/utils/llm.py`: `remove_error_modelId()` strips LiteLLM's built-in `bedrock*` entries, and `list_foundation_models(region, key, secret)` uses `boto3` to list on-demand text models, returning ids prefixed with `bedrock/` (or `[]` with a warning when AWS credentials are missing).

## Configuration (`[llm]`)

`LLMConfig` (`openhands/core/config/llm_config.py`, `extra='forbid'`). `[llm]` is the default; `[llm.<name>]` sections inherit from it and can be referenced by `AgentConfig.llm_config`, condenser configs, or routing.

| Key | Default | Notes |
|---|---|---|
| `model` | `claude-sonnet-4-20250514` | LiteLLM model string (`provider/model`); `openhands/<m>` uses the All Hands proxy |
| `api_key`, `base_url`, `api_version`, `custom_llm_provider` | `None` | Passed to LiteLLM |
| `aws_access_key_id`, `aws_secret_access_key`, `aws_region_name` | `None` | Bedrock |
| `openrouter_site_url`, `openrouter_app_name` | docs URL, `OpenHands` | Exported as `OR_SITE_URL`, `OR_APP_NAME` |
| `num_retries`, `retry_multiplier`, `retry_min_wait`, `retry_max_wait` | 5, 8, 8, 64 | Retry policy |
| `timeout` | `None` | Request timeout |
| `max_message_chars` | 30000 | Observation truncation in memory |
| `temperature`, `top_p`, `top_k`, `seed` | 0.0, 1.0, `None`, `None` | Sampling |
| `max_input_tokens`, `max_output_tokens` | `None` | Filled from model info if unset |
| `input_cost_per_token`, `output_cost_per_token` | `None` | Custom pricing |
| `ollama_base_url` | `None` | Ollama |
| `drop_params`, `modify_params` | `True`, `True` | LiteLLM behaviors |
| `disable_vision` | `None` | Turn off image inputs |
| `disable_stop_word` | `False` | Disable `</function` stop word in mock FC mode |
| `caching_prompt` | `True` | Enable prompt caching for supported models |
| `log_completions`, `log_completions_folder` | `False`, `<LOG_DIR>/completions` | Raw completion dumps |
| `custom_tokenizer` | `None` | HF tokenizer name for token counting |
| `native_tool_calling` | `None` | Force native (`True`) or emulated (`False`) function calling |
| `reasoning_effort` | `None` (becomes `high` except Gemini 2.5 Pro) | For reasoning models |
| `safety_settings` | `None` | Mistral / Gemini |
| `for_routing` | `False` | Marks the section as a routing candidate ([Model Routing](6.3-Model-Routing.md)) |

See [Configuration Reference](17.1-Configuration-Reference.md).

## Interactions

- [Agents](5-Agents.md) call `llm.completion()` in `step()`.
- [Condensers](7.2-Condensers.md) obtain `llm_registry.get_llm('condenser', ...)`.
- The runtime's LLM-based file editor uses `llm_registry.get_llm(...)` in `openhands/runtime/utils/edit.py`.
- Conversation titles use `llm_registry.request_extraneous_completion('conversation_title_creator', ...)` (`openhands/utils/conversation_summary.py`).
- The [Agent Controller](4-Agent-Controller.md) reads combined metrics through `ConversationStats` for budget control.

## Extension points

- New model support usually needs only LiteLLM support plus, if relevant, a pattern in `model_features.py` (function calling, reasoning effort, caching, stop words).
- Provider-specific request tweaks go in `LLM.__init__` (kwargs) or `format_messages_for_llm` (serialization flags).
- Tool schema sanitizing for a provider goes in `llm_utils.check_tools()`.
- Custom routing: subclass `RouterLLM` ([Model Routing](6.3-Model-Routing.md)).
