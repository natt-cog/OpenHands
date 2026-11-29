10-Integrations
# Integrations

Integration code connects the core agent loop to repository APIs, issue workflows, tool servers, and an editor bridge. Keep authentication, workspace cloning, and publication separate: they occur at different layers and can have different permissions.

- [Git Providers](10.1-Git-Providers.md)
- [Issue Resolver](10.2-Issue-Resolver.md)
- [Model Context Protocol](10.3-Model-Context-Protocol.md)
- [Editor Integration](10.4-Editor-Integration.md)

The optional [Enterprise Edition](13-Enterprise-Edition.md) adds hosted versions of some integration services and additional webhook-driven flows.
