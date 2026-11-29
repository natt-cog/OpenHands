1-Overview
# Overview

OpenHands is an agent platform for working on software. A user describes a task; an agent turns the conversation and workspace evidence into model requests; a runtime performs the resulting actions and returns observations. The same core is used by the Web application, terminal CLI, headless batch runs, and benchmark harnesses.

## Reading guide

- [System Architecture](2-System-Architecture.md): processes, boundaries, and event flow.
- [Agent Hub](3-Agent-Hub.md) and [Language Models](4-Language-Models.md): agent decisions and model integration.
- [Runtime Architecture](5-Runtime-Architecture.md): workspace execution, provisioning, and tools.
- [Memory and Context](6-Memory-and-Context.md): prompt inputs and history management.
- [Web Backend](7-Web-Backend.md) and [Web Frontend](8-Web-Frontend.md): browser-facing service and UI.
- [Entry Points](9-Entry-Points.md): terminal and programmatic task runs.
- [Integrations](10-Integrations.md): repository services, issue resolution, and MCP.
- [Configuration and Extension](11-Configuration-and-Extension.md): operator and contributor interfaces.
- [Evaluation and Development](12-Evaluation-and-Development.md): benchmarks, testing, and delivery.
- [Enterprise Edition](13-Enterprise-Edition.md): optional hosted-service layer.

## Source map

| Path | Responsibility |
| --- | --- |
| `openhands/core/` | Common configuration, construction, and headless orchestration |
| `openhands/controller/`, `openhands/events/` | Agent state machine and event protocol |
| `openhands/agenthub/`, `openhands/llm/`, `openhands/memory/` | Decisions, model calls, and context |
| `openhands/runtime/`, `third_party/runtime/` | Execution and runtime backends |
| `openhands/server/`, `openhands/storage/` | HTTP and real-time sessions, persistence |
| `frontend/`, `openhands-ui/` | Web app and shared UI package |
| `evaluation/`, `tests/`, `enterprise/` | Benchmarks, regression coverage, and optional SaaS layer |

Read [README.md](../README.md) for product entry points and [Development.md](../Development.md) for developer setup. This wiki describes this checkout; deployment-specific values and enabled features can differ.
