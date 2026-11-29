4-Language Models
# Language Models

The model layer adapts agents to providers and tracks completion usage. [LLM](../openhands/llm/llm.py) wraps LiteLLM-backed completions; agents send formatted messages and tool definitions rather than dispatching provider HTTP requests themselves. [LLMConfig](../openhands/core/config/llm_config.py) holds provider/model identifiers, API endpoint and credentials, context limits, retry settings, and capability overrides.

## Service assembly and metrics

[LLMRegistry](../openhands/llm/llm_registry.py) tracks LLM services and registry events. Keeping services separate lets the conversation account for calls by the agent, an LLM-backed condenser, and other consumers. [Metrics](../openhands/llm/metrics.py) records costs and usage; the controller synchronizes budget flags with conversation statistics. [RetryMixin](../openhands/llm/retry_mixin.py) and [DebugMixin](../openhands/llm/debug_mixin.py) handle cross-cutting completion behavior.

## Related pages

- [Tool Calling and Model Routing](4.1-Tool-Calling-and-Model-Routing.md)
- [Configuration](11-Configuration-and-Extension.md)
