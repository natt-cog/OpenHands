4-Language Models
# Language Models

The model layer adapts agents to providers and tracks completion usage. [LLM](../openhands/llm/llm.py) wraps LiteLLM-backed completions; agents send formatted messages and tool definitions rather than dispatching provider HTTP requests themselves. [LLMConfig](../openhands/core/config/llm_config.py) holds provider/model identifiers, API endpoint and credentials, context limits, retry settings, and capability overrides.

## Service assembly and metrics

[LLMRegistry](../openhands/llm/llm_registry.py) tracks LLM services and registry events. Keeping services separate lets the conversation account for calls by the agent, an LLM-backed condenser, and other consumers. [Metrics](../openhands/llm/metrics.py) records costs and usage; the controller synchronizes budget flags with conversation statistics. [RetryMixin](../openhands/llm/retry_mixin.py) and [DebugMixin](../openhands/llm/debug_mixin.py) handle cross-cutting completion behavior.

## Related pages

- [Tool Calling and Model Routing](4.1-Tool-Calling-and-Model-Routing.md)
- [Configuration](11-Configuration-and-Extension.md)

## A completion is a service call, not an action

```mermaid
flowchart LR
    A["Agent, condenser or editor"] --> R["LLMRegistry"]
    R --> L["LLM service"]
    L --> P["Provider via LiteLLM"]
    P --> L
    L --> M["Metrics and completion result"]
    M --> A
    M --> C["ConversationStats"]
```

[LLMRegistry.get_llm](../openhands/llm/llm_registry.py) connects service IDs and configuration. [LLM.init_model_info](../openhands/llm/llm.py) resolves metadata used by feature and token checks. The completion wrapper formats input, applies provider/tool handling, and records output statistics through `_post_completion`. [ConversationStats](../openhands/server/services/conversation_stats.py) registers services and aggregates metrics; it does not choose a model tool. The calling agent handles conversion to actions, while the condenser or editor may consume a completion differently.

## Configuration and errors

See [LLMConfig](../openhands/core/config/llm_config.py) and [config.template.toml](../config.template.toml).

| Key | Default | Effect |
| --- | --- | --- |
| `llm.model` | `claude-sonnet-4-20250514` | Provider-facing model identifier. |
| `llm.base_url` | Unset | Overrides the provider endpoint where supported. |
| `llm.num_retries` | `5` | Controls retry attempts for supported failure classes. |
| `llm.timeout` | Unset | Optional completion request timeout override. |
| `llm.temperature` | `0.0` | Model sampling parameter where supported. |

An invalid provider credential, transient upstream failure and unsupported tool shape have different remedies. Retry behavior belongs around the completion request, not around already executed workspace actions. Extend provider/capability adaptation in the model layer; keep common accounting by using registry-managed services. See [Logging and Telemetry](11.3-Logging-and-Telemetry.md) for metrics and optional logs.
