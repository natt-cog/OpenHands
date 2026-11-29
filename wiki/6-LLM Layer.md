6-LLM Layer
# LLM Layer

Package: `openhands/llm/`

OpenHands reaches every model provider through **LiteLLM**. The `LLM` class wraps `litellm.completion` and adds configuration handling, retries, metrics, logging, provider-specific parameter fixes, and function-calling emulation for models without native tool support.

## Components

| File | Contents |
|------|----------|
| `llm.py` | `LLM(RetryMixin, DebugMixin)`: the synchronous completion wrapper |
| `async_llm.py` | `AsyncLLM`: `acompletion` wrapper that can be cancelled when the user stops the agent |
| `streaming_llm.py` | `StreamingLLM`: async streaming completions |
| `llm_registry.py` | `LLMRegistry`: creates and caches `LLM` instances per *service ID*, notifies subscribers |
| `router/` | `RouterLLM` base class and `MultimodalRouter` |
| `fn_call_converter.py` | Converts between native tool calls and a text-based tool-call format |
| `model_features.py` | Glob-pattern tables: `supports_function_calling`, `supports_reasoning_effort`, `supports_prompt_cache`, `supports_stop_words` |
| `metrics.py` | `Metrics`, `Cost`, `TokenUsage`, `ResponseLatency` |
| `retry_mixin.py` | Tenacity-based exponential backoff |
| `debug_mixin.py` | Prompt/response logging |
| `bedrock.py` | AWS Bedrock model listing |
| `tool_names.py` | Canonical tool name constants |

## Completion pipeline

```mermaid
flowchart TD
    A["agent: llm.completion(messages, tools)"] --> R["RetryMixin: retry on APIConnectionError, RateLimitError, ServiceUnavailableError, Timeout, InternalServerError, LLMNoResponseError"]
    R --> F["format_messages_for_llm (Message -> dict)"]
    F --> N{"native function calling active?"}
    N -- yes --> C["litellm.completion(model, api_key, base_url, tools, ...)"]
    N -- no --> M["convert_fncall_messages_to_non_fncall_messages (+ in-context example, stop words)"]
    M --> C
    C --> B{"emulated?"}
    B -- yes --> P["convert_non_fncall_messages_to_fncall_messages -> tool_calls"]
    B -- no --> O["response"]
    P --> O
    O --> MET["_post_completion: cost, tokens, latency -> Metrics"]
    MET --> LOG["optional log_completions to folder"]
```

What `LLM.__init__` does:
- Deep-copies `LLMConfig` and calls `init_model_info()`, which loads LiteLLM model info (context window, vision support) and decides whether native function calling is active (`native_tool_calling` config or `model_features`).
- Applies provider quirks: rewrites `openhands/<model>` to `litellm_proxy/<model>` with the All Hands proxy base URL; maps `reasoning_effort` (including Gemini 2.5 Pro's thinking budget); drops `temperature`/`top_p` for reasoning models; uses `max_tokens` for Azure; adds safety settings for Gemini/Mistral and AWS credentials for Bedrock.
- Builds `self._completion` as a `functools.partial(litellm.completion, ...)` wrapped by the retry decorator.

Other public helpers: `vision_is_active()`, `is_caching_prompt_active()`, `is_function_calling_active()`, `get_token_count(messages)` (with an optional custom tokenizer), and `format_messages_for_llm()`.

## LLMRegistry

```mermaid
flowchart LR
    CFG["OpenHandsConfig"] --> REG["LLMRegistry"]
    REG -- "service 'agent'" --> L1["LLM (agent)"]
    REG -- "service 'condenser'" --> L2["LLM (summarizer)"]
    REG -- "llm_for_routing.secondary_model" --> L3["LLM (secondary)"]
    REG -- "extraneous e.g. title generation" --> L4["LLM (aux)"]
    REG -- "RegistryEvent" --> CS["ConversationStats.register_llm"]
```

- Every LLM is identified by a **service ID**. Asking for an existing ID with a different config raises an error.
- `get_llm_from_agent_config('agent', agent_config)` resolves the agent's `llm_config` name to an `LLMConfig` and reuses the cached instance.
- `get_router(agent_config)` returns the plain agent LLM for `noop_router`, and otherwise `RouterLLM.from_config(...)`.
- `request_extraneous_completion(service_id, llm_config, messages)` handles one-off calls, such as conversation title generation.
- `subscribe(callback)`: `ConversationStats` subscribes so it can aggregate the metrics of every LLM in a conversation and persist them to `conversation_stats.pkl`.

`utils/utils.py:create_registry_and_conversation_stats(config, sid, user_id, settings)` is the factory that the server, CLI, and `main.py` all use. It applies user settings (`llm_model`, `llm_api_key`, `llm_base_url`) to a copy of the config.

## Model routing

`RouterLLM` (`router/base.py`) is itself an `LLM`. It holds a primary LLM and named `llms_for_routing`, and dispatches each `completion` to the LLM picked by `_select_llm(messages)`. Routers register in `ROUTER_LLM_REGISTRY`.

`MultimodalRouter` (`router_name = "multimodal_router"`) sends a request to the **primary** model if any message contains an image or if the request exceeds the secondary model's `max_input_tokens`. Otherwise it uses `secondary_model`. Once the token limit has been exceeded, it keeps routing to the primary model.

Configured via `[model_routing]` and `[llm.<name>] for_routing = true` in TOML (see [17-Configuration](17-Configuration.md)).

## Metrics and budget

`Metrics` tracks `accumulated_cost`, `costs[]`, `token_usages[]` (prompt, completion, cache read/write, context window, per response ID), `response_latencies[]`, and `max_budget_per_task`. The controller syncs these into `BudgetControlFlag` before every step. Metrics are attached to actions (`llm_metrics`) so the frontend can show cost and token usage.

## Errors

LLM-related exceptions live in `core/exceptions.py`: `LLMNoResponseError`, `LLMMalformedActionError`, `LLMNoActionError`, `LLMResponseError`, `LLMContextWindowExceedError`, `FunctionCallValidationError`, `FunctionCallNotExistsError`, `AgentStuckInLoopError`, and others. See [3-Agent Controller](3-Agent%20Controller.md) for how each is handled.
