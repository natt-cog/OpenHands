1-Overview
# Overview

**OpenHands** (formerly OpenDevin, package `openhands-ai`) is a platform for AI software-development agents. An agent powered by an LLM can do anything a developer does: edit code, run shell commands and Python, browse the web, call APIs and MCP tools, and open pull requests. This repository (`natt-cog/OpenHands`) contains the Python backend and agents, the React GUI, sandbox runtimes, the SaaS (OpenHands Cloud) server, the issue resolver, and the evaluation harness. Docs: `README.md`, `docs/usage/about.mdx`, `docs/usage/getting-started.mdx`, `docs/usage/installation.mdx`.

## What it does

- Runs a **conversation**: a user task becomes a stream of `Action`/`Observation` events between an **agent** (default `CodeActAgent`) and a sandboxed **runtime**.
- Supports any LLM reachable through **LiteLLM** (hosted APIs or self-hosted servers), with retries, named configs, routing and cost limits.
- Executes actions in isolated sandboxes (Docker by default; remote, Kubernetes, local, CLI, E2B, Runloop, Daytona, Modal).
- Injects knowledge via **microagents** and repository files in `.openhands/`, and extends tools via **MCP**.
- Guards actions with **security analyzers** and **confirmation mode**.
- Offers GUI, CLI, headless, GitHub Action / resolver, and Cloud API interfaces, plus Slack, GitHub, GitLab, Bitbucket, Jira and Linear integrations in the SaaS.

## Page map

| Page | Topic |
|---|---|
| [2-System Architecture] | Components and end-to-end data flows |
| [3-Agent System] | Agents, events, controller, memory, microagents (3.1–3.4) |
| [4-LLM Layer] | LLM wrapper, providers, retries, named configs, routing, cost (4.1–4.2) |
| [5-Runtime Architecture] | Runtimes, action execution server, plugins, image build (5.1–5.6) |
| [6-Security Analyzers and Confirmation Mode] | Risk levels, analyzers, confirmation |
| [7-Model Context Protocol] | MCP transports, proxy, built-in server |
| [8-Configuration System] | Precedence, env vars, settings; [8.1-config.toml Reference] |
| [9-Server and API] | FastAPI/Socket.IO server, sessions, storage, frontend (9.1–9.3) |
| [10-SaaS and Enterprise] | OpenHands Cloud, Slack, Git providers, Jira, Linear |
| [11-Evaluation Harness] | Benchmarks and evaluation pipeline |
| [12-Feedback and Privacy] | Feedback upload, analytics consent, secret handling |
| [13-Interfaces] | GUI, CLI, headless, resolver, GitHub Action |
| [14-Development, Debugging and Troubleshooting] | Dev workflow, debugging, extension points |

## Licensing

Everything outside `enterprise/` is MIT-licensed (`LICENSE`); `enterprise/` uses the Polyform Free Trial License (`enterprise/LICENSE`).
