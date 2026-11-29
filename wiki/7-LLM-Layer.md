7-LLM Layer

# LLM Layer

The LLM layer (`openhands/llm/`) is the single gateway between OpenHands agents and large language model providers. It wraps [LiteLLM](https://docs.litellm.ai/) so that every agent, condenser, and server-side helper talks to models through one class, `LLM`, which adds:

- provider- and model-specific parameter normalization (reasoning effort, Azure `max_tokens`, Bedrock credentials, Gemini/Mistral safety settings, Anthropic Opus 4.1 quirks),
- capability detection (native function calling, vision, prompt caching, stop words, reasoning effort) via `openhands/llm/model_features.py`,
- **mocked function calling** for models without native tool support (`openhands/llm/fn_call_converter.py`),
- automatic **retries** with exponential backoff (`openhands/llm/retry_mixin.py`),
- **cost, token, and latency metrics** (`openhands/llm/metrics.py`),
- debug logging of prompts/responses (`openhands/llm/debug_mixin.py`) and optional JSON completion logs,
- a per-conversation **registry** of LLM instances keyed by service ID (`openhands/llm/llm_registry.py`),
- experimental **model routing** between several LLMs (`openhands/llm/router/`).

The provider-agnostic message model that agents build before calling the LLM lives in `openhands/core/message.py`.

Function-calling conversion, retry policy, and the metrics data model are covered in depth in [Function Calling Retries and Metrics](7.1-Function-Calling-Retries-and-Metrics.md). LLM configuration keys are described in [LLM Agent and Sandbox Configuration](3.1-LLM-Agent-and-Sandbox-Configuration.md).

## Architecture overview

```mermaid
flowchart TD
    subgraph Callers
        AG["Agent (e.g. CodeActAgent)"]
        CD["Condensers"]
        SV["Server helpers (conversation title)"]
    end

    subgraph LLMPkg["openhands/llm"]
        REG["LLMRegistry"]
        RT["RouterLLM / MultimodalRouter"]
        LLM["LLM (RetryMixin, DebugMixin)"]
        ALLM["AsyncLLM"]
        SLLM["StreamingLLM"]
        FEAT["model_features.get_features()"]
        FCC["fn_call_converter"]
        MET["Metrics"]
        UT["llm_utils.check_tools()"]
    end

    MSG["core/message.py Message"]
    LIT["litellm.completion / acompletion"]
    PROV["LLM providers (Anthropic, OpenAI, Gemini, Bedrock, Ollama, LiteLLM proxy...)"]
    CS["ConversationStats (server/services)"]

    AG -->|"get_router(agent_config)"| REG
    CD -->|"get_llm(service_id, config)"| REG
    SV -->|"request_extraneous_completion()"| REG
    REG --> LLM
    REG --> RT
    RT -->|"delegates completion"| LLM
    ALLM -->|inherits| LLM
    SLLM -->|inherits| ALLM
    AG -->|"list of Message"| MSG
    MSG -->|"format_messages_for_llm()"| LLM
    AG --> UT
    LLM --> FEAT
    LLM -->|"no native tool calling"| FCC
    LLM --> LIT --> PROV
    LLM --> MET
    REG -->|"RegistryEvent"| CS
    CS -->|"holds per-service"| MET
```

## Key classes

| Class / function | File | Responsibility |
|---|---|---|
| `LLM` | `openhands/llm/llm.py` | Synchronous LiteLLM wrapper; builds a `functools.partial` around `litellm.completion`, wraps it with retries, mocked function calling, metrics and logging. Exposes the `completion` property. |
| `LLM_RETRY_EXCEPTIONS` | `openhands/llm/llm.py` | Tuple of exceptions retried automatically (see [7.1](7.1-Function-Calling-Retries-and-Metrics.md)). |
| `AsyncLLM` | `openhands/llm/async_llm.py` | Subclass of `LLM` exposing `async_completion` (wraps `litellm.acompletion`), with cancellation polling. |
| `StreamingLLM` | `openhands/llm/streaming_llm.py` | Subclass of `AsyncLLM` exposing `async_streaming_completion`, an async generator yielding chunks. |
| `RetryMixin` | `openhands/llm/retry_mixin.py` | `retry_decorator()` built on `tenacity`, and `log_retry_attempt()`. |
| `DebugMixin` | `openhands/llm/debug_mixin.py` | `log_prompt()` / `log_response()` to `llm_prompt_logger` / `llm_response_logger` when DEBUG logging is on. |
| `Metrics`, `Cost`, `TokenUsage`, `ResponseLatency` | `openhands/llm/metrics.py` | Accumulated cost, per-call token usage, latencies; merge/diff/copy. |
| `ModelFeatures`, `get_features()` | `openhands/llm/model_features.py` | Glob-pattern capability tables keyed by normalized model name. |
| `convert_fncall_messages_to_non_fncall_messages()` / `convert_non_fncall_messages_to_fncall_messages()` | `openhands/llm/fn_call_converter.py` | Prompt-based emulation of tool calling. |
| `LLMRegistry`, `RegistryEvent` | `openhands/llm/llm_registry.py` | Per-conversation map `service_id -> LLM`; notifies a subscriber on creation. |
| `RouterLLM`, `ROUTER_LLM_REGISTRY` | `openhands/llm/router/base.py` | Abstract `LLM` subclass routing each `completion` call to one of several LLMs. |
| `MultimodalRouter` | `openhands/llm/router/rule_based/impl.py` | Routes to primary model for images/long contexts, else to `secondary_model`. |
| `check_tools()` | `openhands/llm/llm_utils.py` | Strips `default` and unsupported `format` fields from tool schemas for Gemini models. |
| Tool name constants | `openhands/llm/tool_names.py` | `execute_bash`, `str_replace_editor`, `browser`, `finish`, `edit_file`, `task_tracker`. |
| `list_foundation_models()` | `openhands/llm/bedrock.py` | Lists on-demand text Bedrock models via `boto3` (prefixed `bedrock/`). |
| `Message`, `TextContent`, `ImageContent` | `openhands/core/message.py` | Provider-agnostic chat message with dual (string/list) serialization. |
| `get_token_usage_for_event()` | `openhands/core/message_utils.py` | Look up the `TokenUsage` that produced an event by response ID. |

`openhands/llm/__init__.py` exports only `LLM`, `AsyncLLM` and `StreamingLLM`.

## The `LLM` class

### Construction

`LLM.__init__(config: LLMConfig, service_id: str, metrics: Metrics | None = None, retry_listener: Callable[[int, int], None] | None = None)` performs the following steps (all in `openhands/llm/llm.py`):

1. Deep-copies the `LLMConfig`, stores `service_id`, and creates a `Metrics(model_name=config.model)` unless one is supplied.
2. If `log_completions` is enabled, requires `log_completions_folder` and creates it.
3. Calls `init_model_info()` (see below), which also fills `max_input_tokens`, `max_output_tokens` and the cached function-calling flag.
4. Loads a custom tokenizer through `litellm.utils.create_pretrained_tokenizer` when `custom_tokenizer` is set.
5. Builds call kwargs: `temperature`, `max_completion_tokens`, and optionally `top_k` / `top_p`.
6. Applies model-specific rewrites:

| Condition | Effect |
|---|---|
| `model` starts with `openhands/` | Rewritten to `litellm_proxy/<name>` with `base_url = https://llm-proxy.app.all-hands.dev/`. |
| `get_features(model).supports_reasoning_effort` | Sends `reasoning_effort`; removes `temperature` and `top_p`. For `gemini-2.5-pro` with `reasoning_effort` in `{None, 'low', 'none'}` it instead sends `thinking={'budget_tokens': 128}` and `allowed_openai_params=['thinking']`. |
| `model` starts with `azure` | Uses `max_tokens` instead of `max_completion_tokens`. |
| `mistral` or `gemini` in model and `safety_settings` set | Passes `safety_settings`. |
| Always | Passes `aws_region_name`, and `aws_access_key_id` / `aws_secret_access_key` if configured (Bedrock). |
| `claude-opus-4-1` in model | Sends `thinking={'type': 'disabled'}`; drops `top_p` if both `temperature` and `top_p` are present. |

7. Creates `self._completion = partial(litellm_completion, model=..., api_key=..., base_url=..., api_version=..., custom_llm_provider=..., timeout=..., drop_params=..., seed=..., **kwargs)`.
8. Wraps that partial in an inner `wrapper` decorated with `self.retry_decorator(...)` and assigns it back to `self._completion`. The public `completion` property returns this wrapper.

### Model info discovery (`init_model_info`)

`init_model_info()` runs once (`_tried_model_info` guard) and populates `self.model_info` (a LiteLLM `ModelInfo`):

- `openrouter*` models: `litellm.get_model_info(model)`.
- `litellm_proxy/*` models: `GET {base_url}/v1/model/info` with a bearer token, then picks the entry whose `model_name` equals the model without the `litellm_proxy/` prefix.
- Fallbacks: `litellm.get_model_info(model.split(':')[0])`, then `litellm.get_model_info(model.split('/')[-1])`.

It then derives:

- `huggingface*` models: `top_p` defaults to `0.9` if it was `1`.
- `max_input_tokens` from `model_info['max_input_tokens']` when not set.
- `max_output_tokens`: `64000` for Claude 3.7 Sonnet; else `model_info['max_output_tokens']`, else `model_info['max_tokens']`.
- `_function_calling_active`: `config.native_tool_calling` if set, otherwise `get_features(model).supports_function_calling`.

### Capability checks

| Method | Logic |
|---|---|
| `is_function_calling_active()` | Returns the cached `_function_calling_active`. |
| `vision_is_active()` | `not config.disable_vision and _supports_vision()`. `_supports_vision()` returns `True` if env var `OPENHANDS_FORCE_VISION` is `1/true/yes/on`, or if `litellm.supports_vision()` is true for the full or basename model, or `model_info['supports_vision']`. |
| `is_caching_prompt_active()` | `config.caching_prompt and get_features(model).supports_prompt_cache` (Anthropic Claude families). |
| `_is_local()` | `base_url` contains `localhost`, `127.0.0.1` or `0.0.0.0`, or the model starts with `ollama`. |

### The completion wrapper

```mermaid
sequenceDiagram
    participant A as "Agent"
    participant W as "LLM.completion (wrapper)"
    participant R as "tenacity retry"
    participant C as "fn_call_converter"
    participant L as "litellm.completion"
    participant M as "Metrics"

    A->>W: "completion(messages=[Message...], tools=[...], extra_body=...)"
    W->>R: "invoke under retry_decorator"
    R->>W: "attempt n"
    W->>W: "format_messages_for_llm() if Message objects"
    alt "function calling not active and tools given"
        W->>C: "convert_fncall_messages_to_non_fncall_messages()"
        C-->>W: "prompt-only messages"
        W->>W: "set stop=STOP_WORDS, pop tools / tool_choice"
    end
    W->>W: "log_prompt(), set litellm.modify_params from config"
    W->>W: "drop extra_body unless litellm_proxy"
    W->>L: "_completion_unwrapped(**kwargs)"
    L-->>W: "ModelResponse"
    W->>M: "add_response_latency()"
    alt "mocked function calling"
        W->>C: "convert_non_fncall_messages_to_fncall_messages()"
        C-->>W: "assistant message with tool_calls"
    end
    W->>W: "raise LLMNoResponseError if no choices"
    W->>W: "log_response(), then _post_completion() cost + tokens"
    opt "log_completions"
        W->>W: "write JSON to log_completions_folder"
    end
    W-->>A: "ModelResponse"
```

Notable behaviours of the wrapper:

- Callers may pass `messages` as a keyword argument or positionally as `completion(model, messages, ...)`; the positional model is ignored because the configured model is already bound in the partial.
- `Message` objects are serialized via `format_messages_for_llm()`; plain dicts are passed through.
- `extra_body` (CodeAct puts `state.to_llm_metadata(...)` there) is removed unless the model is a `litellm_proxy` model.
- `litellm.modify_params` is a **global** LiteLLM setting assigned on every call from `config.modify_params`.
- When `log_completions` is on, a file `<model with / replaced by __>-<timestamp>.json` is written containing `messages`, `response`, `args`, `kwargs` (minus `messages`/`client`), `timestamp`, `cost`, and — for mocked function calling — `fncall_messages` and `fncall_response`.

### Message formatting

`format_messages_for_llm(messages)` sets, on every `Message`:

- `cache_enabled = is_caching_prompt_active()`
- `vision_enabled = vision_is_active()`
- `function_calling_enabled = is_function_calling_active()`
- `force_string_serializer = True` for models containing `deepseek`, Groq `kimi-k2-instruct`, or `openrouter/anthropic/claude-sonnet-4`

and returns `[m.model_dump() for m in messages]`.

### Token counting and cost

- `get_token_count(messages)` converts `Message` lists to dicts and calls `litellm.token_counter(model=..., messages=..., custom_tokenizer=self.tokenizer)`; on error it logs and returns `0`. It is used, for example, by `MultimodalRouter` to compare against the secondary model's `max_input_tokens`.
- `_post_completion(response)` computes cost and records token usage; `_completion_cost(response)` prefers the `llm_provider-x-litellm-response-cost` header, then `litellm.completion_cost()`, then a retry with the provider prefix stripped. If all fail, `cost_metric_supported` is set to `False` for the rest of the instance's life. Custom pricing is used when both `input_cost_per_token` and `output_cost_per_token` are set. Details in [7.1](7.1-Function-Calling-Retries-and-Metrics.md#metrics).

## Message model (`openhands/core/message.py`)

```mermaid
classDiagram
    class Content {
        +str type
        +bool cache_prompt
        +serialize_model()
    }
    class TextContent {
        +str text
    }
    class ImageContent {
        +list~str~ image_urls
    }
    class Message {
        +role: user|system|assistant|tool
        +list content
        +bool cache_enabled
        +bool vision_enabled
        +bool function_calling_enabled
        +tool_calls
        +str tool_call_id
        +str name
        +bool force_string_serializer
        +contains_image
        +serialize_model()
        -_string_serializer()
        -_list_serializer()
        -_add_tool_call_keys()
    }
    Content <|-- TextContent
    Content <|-- ImageContent
    Message o-- Content
```

- `TextContent` serializes to `{'type': 'text', 'text': ...}` and adds `cache_control: {'type': 'ephemeral'}` when `cache_prompt` is set.
- `ImageContent` serializes to a **list** of `{'type': 'image_url', 'image_url': {'url': ...}}`, putting `cache_control` on the last image.
- `Message.serialize_model()` uses the **list serializer** when any of `cache_enabled`, `vision_enabled`, `function_calling_enabled` is true and `force_string_serializer` is false; otherwise the **string serializer** joins text items with newlines (images dropped).
- The list serializer drops images unless `vision_enabled`, and for `role == 'tool'` moves `cache_control` from content items up to the message level (LiteLLM requirement).
- `_add_tool_call_keys()` adds `tool_calls` (assistant side) or `tool_call_id` + `name` (tool result side) in both serializers.

Messages are produced from events by `ConversationMemory` (`openhands/memory/conversation_memory.py`), which also sets `cache_prompt` breakpoints in `apply_prompt_caching()` on the system message and the last user/tool message. See [Memory and Context Condensation](8-Memory-and-Context-Condensation.md) and [CodeAct Agent](6.1-CodeAct-Agent.md).

Note: `openhands/core/message_format.md` is an older design note; its snippet lists fields (`condensable`, `event_id`) that are not present on the current `Message` class.

## Async and streaming variants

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
        +completion
        +format_messages_for_llm()
        +get_token_count()
        +vision_is_active()
        +is_caching_prompt_active()
        +is_function_calling_active()
    }
    class AsyncLLM {
        +async_completion
        -_call_acompletion()
    }
    class StreamingLLM {
        +async_streaming_completion
    }
    class RouterLLM {
        <<abstract>>
        +completion
        #_select_llm(messages)
        +from_config()
    }
    class MultimodalRouter
    RetryMixin <|-- LLM
    DebugMixin <|-- LLM
    LLM <|-- AsyncLLM
    AsyncLLM <|-- StreamingLLM
    LLM <|-- RouterLLM
    RouterLLM <|-- MultimodalRouter
```

| Aspect | `AsyncLLM.async_completion` | `StreamingLLM.async_streaming_completion` |
|---|---|---|
| Underlying call | `litellm.acompletion` via `_call_acompletion` | same |
| Bound params | `model`, `api_key`, `base_url`, `api_version`, `custom_llm_provider`, `max_tokens`, `timeout`, `temperature`, `top_p`, `drop_params`, `seed` | same |
| Retries | `retry_decorator(...)` with `LLM_RETRY_EXCEPTIONS` (no `retry_listener`) | same |
| Reasoning effort | Sets `reasoning_effort` if supported | same |
| Cancellation | Background task polls `config.on_cancel_requested_fn` every 0.1 s while `should_continue()` | Checks `config.on_cancel_requested_fn` before each chunk and raises `UserCancelledError` |
| Output | Full response; logs `choices[0].message.content` and calls `_post_completion` | Yields chunks; logs `delta.content`; calls `_post_completion(chunk)` per chunk |
| Mocked function calling | Not applied | Not applied |

Within `openhands/` (outside `openhands/llm/`), the agents and server use the synchronous `LLM` obtained from the registry; the async classes are exported for library consumers and exercised by `tests/unit/llm/test_acompletion.py`.

## LLM registry

`LLMRegistry` (`openhands/llm/llm_registry.py`) is created once per conversation (e.g. by `create_registry_and_conversation_stats()` in `openhands/utils/utils.py`, `openhands/core/setup.py`, `openhands/resolver/issue_resolver.py`). It owns every `LLM` used in that conversation, keyed by a string `service_id`.

| Method | Behaviour |
|---|---|
| `__init__(config, agent_cls=None, retry_listener=None)` | Deep-copies `OpenHandsConfig`, resolves the LLM config for `agent_cls` (or `config.default_agent`) and eagerly creates the `'agent'` LLM as `active_agent_llm`. |
| `get_llm(service_id, config=None)` | Returns the existing LLM for `service_id`; raises `ValueError` if called again with a different config or without config for a new ID. |
| `get_llm_from_agent_config(service_id, agent_config)` | Resolves the agent's LLM config and returns/creates the LLM (config mismatch for an existing ID is currently ignored, see TODO). |
| `get_router(agent_config)` | Returns the plain agent LLM when `model_routing.router_name == 'noop_router'`, otherwise `RouterLLM.from_config(...)`. |
| `request_extraneous_completion(service_id, llm_config, messages)` | One-shot helper (creates LLM without retry listener) returning stripped `choices[0].message.content`; used for conversation titles (`openhands/utils/conversation_summary.py`) and by `StandaloneConversationManager`. |
| `subscribe(callback)` / `notify(event)` | Single subscriber receives a `RegistryEvent(llm, service_id)` for every LLM created; on subscribe it is immediately notified of the active agent LLM. |

```mermaid
sequenceDiagram
    participant U as "create_registry_and_conversation_stats()"
    participant R as "LLMRegistry"
    participant S as "ConversationStats"
    participant A as "CodeActAgent"
    participant C as "Condenser"

    U->>R: "LLMRegistry(user_config, agent_cls)"
    R->>R: "get_llm('agent', llm_config)"
    U->>S: "ConversationStats(file_store, sid, user_id)"
    U->>R: "subscribe(S.register_llm)"
    R->>S: "RegistryEvent(agent LLM)"
    S->>S: "restore pickled Metrics for 'agent' if any"
    A->>R: "get_router(agent_config)"
    R-->>A: "LLM or RouterLLM"
    C->>R: "get_llm(condenser service_id, config)"
    R->>S: "RegistryEvent(condenser LLM)"
```

`ConversationStats` (`openhands/server/services/conversation_stats.py`) keeps `service_to_metrics`, restores and persists them (pickled + base64) at `conversation_stats.pkl` in the conversation directory, and provides `get_combined_metrics()`, which the `AgentController` uses to attach `llm_metrics` to actions and enforce budgets. See [Agent Controller](4-Agent-Controller.md) and [7.1](7.1-Function-Calling-Retries-and-Metrics.md#conversation-level-aggregation).

## Model routing (experimental)

`RouterLLM` (`openhands/llm/router/base.py`) is itself an `LLM` so it can be used anywhere an `LLM` is expected:

- In `__init__` it fetches the primary LLM (`'agent'`) and one LLM per entry of `agent_config.model_routing.llms_for_routing`, registered as `llm_for_routing.<name>`. `available_llms = {'primary': ..., **llms_for_routing}`.
- Its own config is a copy of the primary config with `model = "router(<primary>,<others>)"`.
- The overridden `completion` property calls the abstract `_select_llm(messages)`, records `_current_llm`/`_last_routing_decision`, and delegates to `selected_llm.completion(...)` — so retries, mocked function calling and metrics happen in the underlying LLM.
- `__getattr__` forwards unknown attributes to `_current_llm`.
- `from_config()` looks up `ROUTER_LLM_REGISTRY[model_routing.router_name]`.

`MultimodalRouter` (`router_name = "multimodal_router"`) requires a `secondary_model` entry and routes to `'primary'` when any message `contains_image`, when the secondary model's `max_input_tokens` is exceeded (per `get_token_count`), or permanently once that limit has been exceeded (`max_token_exceeded`). Otherwise it routes to `secondary_model`. `vision_is_active()` reports the primary LLM's value.

```mermaid
flowchart LR
    IN["completion(messages)"] --> IMG{"any message contains_image?"}
    IMG -->|yes| P["primary"]
    IMG -->|no| EX{"max_token_exceeded already?"}
    EX -->|yes| P
    EX -->|no| TOK{"tokens > secondary max_input_tokens?"}
    TOK -->|yes| SET["max_token_exceeded = True"] --> P
    TOK -->|no| S["secondary_model"]
```

Configuration (`openhands/llm/router/README.md`, `openhands/core/config/model_routing_config.py`):

```toml
[llm]
model = "claude-sonnet-4"

[llm.secondary_model]
model = "kimi-k2"
for_routing = true

[model_routing]
router_name = "multimodal_router"
```

`ModelRoutingConfig` has `router_name` (default `noop_router`) and `llms_for_routing: dict[str, LLMConfig]`; it is exposed on `AgentConfig.model_routing`.

## Model feature detection

`get_features(model)` returns a frozen `ModelFeatures(supports_function_calling, supports_reasoning_effort, supports_prompt_cache, supports_stop_words)`. Matching is done by `model_matches(model, patterns)`:

- `normalize_model_name()` lowercases, keeps the basename after the last `/`, strips an Ollama-style `:tag` and a `-gguf` suffix.
- Patterns without `/` are `fnmatch`ed against the normalized basename; patterns containing `/` are matched against the full lowercased model string.

| Table | Examples of patterns |
|---|---|
| `FUNCTION_CALLING_PATTERNS` | `claude-3-7-sonnet*`, `claude-sonnet-4*`, `claude-opus-4*`, `gpt-4o*`, `gpt-4.1`, `gpt-5*`, `o3*`, `o4-mini*`, `gemini-2.5-pro*`, `kimi-k2-instruct`, `qwen3-coder*`, `deepseek-chat` |
| `REASONING_EFFORT_PATTERNS` | `o1`, `o3`, `o3-mini`, `o4-mini`, `gemini-2.5-flash`, `gemini-2.5-pro`, `gpt-5*`, `deepseek-r1-0528*` |
| `PROMPT_CACHE_PATTERNS` | `claude-3-5-sonnet*`, `claude-3-7-sonnet*`, `claude-3-haiku-20240307`, `claude-3-opus-20240229`, `claude-sonnet-4*`, `claude-opus-4*` |
| `SUPPORTS_STOP_WORDS_FALSE_PATTERNS` | `o1*`, `grok-4-0709`, `grok-code-fast-1`, `deepseek-r1-0528*` |

## Configuration summary

The `LLM` reads these `LLMConfig` fields (`openhands/core/config/llm_config.py`, `[llm]` / `[llm.<name>]` TOML sections or `LLM_*` environment variables). Full reference: [LLM Agent and Sandbox Configuration](3.1-LLM-Agent-and-Sandbox-Configuration.md).

| Key | Default | Used for |
|---|---|---|
| `model` | `claude-sonnet-4-20250514` | Model string passed to LiteLLM; drives feature detection. |
| `api_key`, `base_url`, `api_version`, `custom_llm_provider` | `None` | Bound into the LiteLLM partial. Azure models get `api_version = 2024-12-01-preview` if unset. |
| `aws_access_key_id`, `aws_secret_access_key`, `aws_region_name` | `None` | Bedrock; also exported to `AWS_*` env vars by `model_post_init`. |
| `openrouter_site_url`, `openrouter_app_name` | docs URL / `OpenHands` | Exported as `OR_SITE_URL` / `OR_APP_NAME`. |
| `num_retries`, `retry_multiplier`, `retry_min_wait`, `retry_max_wait` | `5`, `8`, `8`, `64` | Retry policy ([7.1](7.1-Function-Calling-Retries-and-Metrics.md#retries)). |
| `timeout` | `None` | LiteLLM request timeout. |
| `temperature`, `top_p`, `top_k`, `seed` | `0.0`, `1.0`, `None`, `None` | Sampling. |
| `max_input_tokens`, `max_output_tokens` | `None` | Filled from model info if unset. |
| `input_cost_per_token`, `output_cost_per_token` | `None` | Custom pricing for cost metrics. |
| `drop_params`, `modify_params` | `True`, `True` | LiteLLM parameter handling (`modify_params` is global). |
| `disable_vision` | `None` | Turns vision off even if supported. |
| `caching_prompt` | `True` | Enables Anthropic prompt-cache breakpoints when supported. |
| `native_tool_calling` | `None` | Force native (`True`) or mocked (`False`) tool calling; `None` = auto. |
| `disable_stop_word` | `False` | Do not send `STOP_WORDS` in mocked mode. |
| `reasoning_effort` | `'high'` (set in `model_post_init` for non-`gemini-2.5-pro`) | Reasoning models. |
| `safety_settings` | `None` | Mistral / Gemini. |
| `log_completions`, `log_completions_folder` | `False`, `<LOG_DIR>/completions` | Raw completion JSON logs. |
| `custom_tokenizer` | `None` | HF tokenizer for `get_token_count`. |
| `max_message_chars` | `30000` | Observation truncation in `ConversationMemory` (not used inside `LLM`). |
| `for_routing` | `False` | Marks LLMs used by model routing. |

Environment variable: `OPENHANDS_FORCE_VISION` forces `_supports_vision()` to `True`.

## Interaction with other components

- **Agents** ([Agents](6-Agents.md)): `Agent.__init__` (`openhands/controller/agent.py`) gets `self.llm = llm_registry.get_llm_from_agent_config('agent', config)`; `CodeActAgent` replaces it with `llm_registry.get_router(self.config)` and calls `self.llm.completion(messages=..., tools=check_tools(self.tools, self.llm.config), extra_body={'metadata': ...})`, then converts the response via `response_to_actions()`.
- **Controller** ([Agent Controller](4-Agent-Controller.md)): catches LiteLLM errors after retries are exhausted, maps them to `RuntimeStatus` values, turns context-window errors into a `CondensationRequestAction` when `enable_history_truncation` is on, and attaches combined metrics to actions.
- **Memory** ([Memory and Context Condensation](8-Memory-and-Context-Condensation.md)): `ConversationMemory` produces `Message` objects; LLM-based condensers obtain their own LLMs from the registry, so their costs are tracked under separate service IDs.
- **Server** ([Conversation Manager and Sessions](10.1-Conversation-Manager-and-Sessions.md)): creates the registry and `ConversationStats` per conversation and persists metrics via [Storage](11-Storage.md).

## Extension points

- **New router**: subclass `RouterLLM`, implement `_select_llm(messages) -> str` returning a key of `available_llms`, and register it in `ROUTER_LLM_REGISTRY['<name>']`; select it with `[model_routing] router_name`.
- **New model capabilities**: add glob patterns to the tables in `openhands/llm/model_features.py`.
- **Provider quirks**: add parameter rewrites in `LLM.__init__`, serialization quirks in `format_messages_for_llm()`, or tool-schema fixes in `llm_utils.check_tools()`.
- **Observing LLM creation**: `LLMRegistry.subscribe()` (one subscriber; used by `ConversationStats`).
- **Retry notifications**: `LLM(..., retry_listener=fn)` / `LLMRegistry(..., retry_listener=fn)`; `fn(attempt_number, num_retries)` is called before each retry sleep.

## Key source files

| File | Contents |
|---|---|
| `openhands/llm/llm.py` | `LLM`, `LLM_RETRY_EXCEPTIONS` |
| `openhands/llm/async_llm.py` | `AsyncLLM` |
| `openhands/llm/streaming_llm.py` | `StreamingLLM` |
| `openhands/llm/retry_mixin.py` | `RetryMixin` |
| `openhands/llm/debug_mixin.py` | `DebugMixin` |
| `openhands/llm/fn_call_converter.py` | Mocked function calling |
| `openhands/llm/metrics.py` | `Metrics`, `TokenUsage`, `Cost`, `ResponseLatency` |
| `openhands/llm/model_features.py` | `get_features()`, pattern tables |
| `openhands/llm/llm_registry.py` | `LLMRegistry`, `RegistryEvent` |
| `openhands/llm/router/base.py`, `openhands/llm/router/rule_based/impl.py` | `RouterLLM`, `MultimodalRouter` |
| `openhands/llm/llm_utils.py`, `openhands/llm/tool_names.py`, `openhands/llm/bedrock.py` | Helpers |
| `openhands/core/message.py`, `openhands/core/message_utils.py` | `Message` model, token-usage lookup |
| `openhands/core/config/llm_config.py`, `openhands/core/config/model_routing_config.py` | Configuration models |
| `openhands/server/services/conversation_stats.py` | Per-conversation metrics persistence |
