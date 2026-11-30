10-Git Provider Integrations

# Git Provider Integrations

Package: `openhands/integrations/`.

## Provider types and tokens

`ProviderType` (`openhands/integrations/service_types.py`): `github`, `gitlab`, `bitbucket`, `enterprise_sso`. Tokens are stored per provider as `ProviderToken(token: SecretStr, user_id, host)` in `UserSecrets.provider_tokens` (`PROVIDER_TOKEN_TYPE`); `host` supports self-hosted GitHub Enterprise / GitLab / Bitbucket instances (`--base-domain` in the resolver). Arbitrary user secrets are `CustomSecret(secret, description)` (`CUSTOM_SECRETS_TYPE`).

## Services

Each provider has a service class composed of mixins, implementing the `GitService` protocol (`BaseGitService` provides shared helpers):

| Provider | Service | Mixins (`service/`) | API |
|----------|---------|---------------------|-----|
| GitHub | `GitHubService` (`github/github_service.py`) | `GitHubReposMixin`, `GitHubBranchesMixin`, `GitHubPRsMixin`, `GitHubFeaturesMixin`, `GitHubResolverMixin` | REST + GraphQL (`github/queries.py`) |
| GitLab | `GitLabService` (`gitlab/gitlab_service.py`) | `GitLabReposMixin`, `GitLabBranchesMixin`, `GitLabPRsMixin`, `GitLabFeaturesMixin`, `GitLabResolverMixin` | REST + GraphQL |
| Bitbucket | `BitBucketService` (`bitbucket/bitbucket_service.py`) | `BitBucketReposMixin`, `BitBucketBranchesMixin`, `BitBucketPRsMixin`, `BitBucketFeaturesMixin` | `BASE_URL = 'https://api.bitbucket.org/2.0'` |

Each module ends with `<Name>ServiceImpl = get_impl(<Name>Service, os.environ.get('OPENHANDS_<NAME>_SERVICE_CLS', ...))` (e.g. `OPENHANDS_BITBUCKET_SERVICE_CLS`), which is how the enterprise server injects SaaS-specific subclasses (token refresh through Keycloak). Features include user info, repository listing/search with pagination, branches, suggested tasks (`SuggestedTask`, `TaskType` such as `MERGE_CONFLICTS`, failing checks, unresolved comments, open issues - prompts in `integrations/templates/suggested_task/`), microagent discovery in repositories, and PR/MR creation used by the built-in MCP server.

## `ProviderHandler`

`ProviderHandler(provider_tokens, external_auth_id, external_auth_token, external_token_manager, session_api_key, sid)` in `openhands/integrations/provider.py` is the facade used by the server, runtime and resolver:

- `_get_service(provider)` builds the right `*ServiceImpl` with token and `base_domain=token.host`; `_get_latest_provider_token` refreshes tokens through the external auth service.
- `get_user`, `get_github_installations`, `get_bitbucket_workspaces`, `get_repositories`, `search_repositories` (also accepts a repository URL, `_is_repository_url` using `PROVIDER_DOMAINS` `github.com` / `gitlab.com` / `bitbucket.org` or the custom host), `search_branches`, `get_branches`, `get_suggested_tasks`, `verify_repo_provider`, `get_microagents`.
- `get_authenticated_git_url(repo)` returns the clone URL with the token, used by `Runtime.clone_or_init_repo`.
- `get_env_vars` / `expose_env_vars` / `set_event_stream_secrets`: tokens are exported in the sandbox as `github_token`, `gitlab_token`, `bitbucket_token` (`get_provider_env_key` = `f'{provider.value}_token'.lower()`) and registered as event-stream secrets so they are masked (`<secret_hidden>`).
- `check_cmd_action_for_provider_token_ref(action)` detects commands that reference a token variable; `Runtime._export_latest_git_provider_tokens` then refreshes the value before running.

```mermaid
flowchart LR
    S[UserSecrets.provider_tokens] --> PH[ProviderHandler]
    PH --> GH[GitHubServiceImpl]
    PH --> GL[GitLabServiceImpl]
    PH --> BB[BitBucketServiceImpl]
    PH -->|get_authenticated_git_url| RT[Runtime.clone_or_init_repo]
    PH -->|env github_token ...| SB[Sandbox env]
    PH -->|set_event_stream_secrets| ES[EventStream masking]
    API["/api/user/* routes"] --> PH
    MCP["/mcp create_pr / create_mr / create_bitbucket_pr"] --> PH
```

## VS Code extension

`openhands/integrations/vscode/` is a VS Code extension (TypeScript, `package.json`) that starts OpenHands in a terminal from the editor; the CLI can install it (`openhands/cli/vscode_extension.py` downloads the latest `.vsix` from GitHub releases).

See also [10.1-Issue Resolver](10.1-Issue%20Resolver.md) and [12.2-Git Provider Webhooks](12.2-Git%20Provider%20Webhooks.md).
