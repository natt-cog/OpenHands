6-Integrations & Automation
# Integrations & Automation

Besides the interactive web app, OpenHands connects to git hosting services and can run unattended.

```mermaid
graph TD
    subgraph OSS["openhands/ (MIT)"]
        PH["integrations/ ProviderHandler + GitHub/GitLab/Bitbucket services"]
        RES["resolver/ (issue & PR resolver)"]
        CLI["cli/ (interactive terminal UI)"]
        HL["core/main.py (headless run_controller)"]
        VSX["integrations/vscode (VS Code extension)"]
    end
    subgraph ENT["enterprise/ (Polyform license)"]
        SAAS["saas_server.py"]
        EI["integrations: GitHub app, GitLab, Jira, Jira DC, Linear, Slack"]
        DB["storage: SQLAlchemy / Postgres"]
    end
    PH --> Server["openhands/server"]
    RES --> HL
    CLI --> HL2["AgentController + Runtime"]
    HL --> HL2
    SAAS --> Server
    EI --> Server
    GHA["GitHub Actions: openhands-resolver.yml"] --> RES
```

| Page | Covers |
| --- | --- |
| [6.1 Git Provider Services](6.1-Git-Provider-Services.md) | `GitService` protocol, provider implementations, `ProviderHandler`, suggested tasks |
| [6.2 Issue Resolver](6.2-Issue-Resolver.md) | `openhands/resolver`, GitHub Action, patch/PR creation |
| [6.3 CLI & Headless Mode](6.3-CLI-and-Headless-Mode.md) | `openhands` console script, CLI commands, `run_controller` |
| [6.4 Enterprise SaaS Server](6.4-Enterprise-SaaS-Server.md) | `enterprise/` overrides and integrations |
