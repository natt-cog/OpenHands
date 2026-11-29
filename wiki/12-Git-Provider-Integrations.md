12-Git Provider Integrations

# Git Provider Integrations

`openhands/integrations/` connects OpenHands to hosted Git providers: GitHub (including GitHub Enterprise), GitLab (gitlab.com or self-managed) and Bitbucket (Cloud). It is used to:

- list, search and verify repositories and branches;
- read repository microagents (`.openhands/microagents/*.md`, `.cursorrules`) without cloning;
- build authenticated clone URLs for the runtime;
- inject provider tokens into the sandbox as environment variables, and keep those tokens masked in the event stream;
- compute "suggested tasks" (failing checks, merge conflicts, review comments, assigned issues) for the home screen;
- read issue and PR comments for resolver-style integrations, plus open PRs/MRs.

The same package also contains Jinja2 prompt templates used by the resolver and suggested-task flows, and the source of the OpenHands VS Code extension (`openhands/integrations/vscode/`).

## Architecture overview

```mermaid
flowchart TB
    subgraph Callers
        GR["/api/user/* routes<br/>openhands/server/routes/git.py"]
        MC["manage_conversations.py"]
        SR["secrets.py<br/>validate_provider_token()"]
        AS["AgentSession"]
        RT["Runtime (openhands/runtime/base.py)"]
    end

    PH["ProviderHandler<br/>openhands/integrations/provider.py"]

    subgraph Services["GitService implementations"]
        GH["GitHubService<br/>(GithubServiceImpl)"]
        GL["GitLabService<br/>(GitLabServiceImpl)"]
        BB["BitBucketService<br/>(BitBucketServiceImpl)"]
    end

    BASE["BaseGitService + HTTPClient<br/>service_types.py / protocols/http_client.py"]

    GR --> PH
    MC --> PH
    AS --> PH
    RT --> PH
    SR --> GH
    SR --> GL
    SR --> BB
    PH -->|service_class_map| GH
    PH --> GL
    PH --> BB
    GH --> BASE
    GL --> BASE
    BB --> BASE
    GH -->|REST v3 + GraphQL| GHAPI[("api.github.com<br/>or {host}/api/v3")]
    GL -->|REST v4 + GraphQL| GLAPI[("gitlab.com/api/v4<br/>or {host}/api/v4")]
    BB -->|REST 2.0| BBAPI[("api.bitbucket.org/2.0")]
```

## Core types (`openhands/integrations/service_types.py`)

### Enums

| Enum | Values |
|---|---|
| `ProviderType` | `GITHUB='github'`, `GITLAB='gitlab'`, `BITBUCKET='bitbucket'`, `ENTERPRISE_SSO='enterprise_sso'` |
| `TaskType` | `MERGE_CONFLICTS`, `FAILING_CHECKS`, `UNRESOLVED_COMMENTS`, `OPEN_ISSUE`, `OPEN_PR`, `CREATE_MICROAGENT` |
| `OwnerType` | `user`, `organization` |
| `RequestMethod` | `post`, `get` |

`ProviderHandler.service_class_map` contains only GitHub, GitLab and Bitbucket. No `GitService` implementation is registered for `ENTERPRISE_SSO` in this package.

### Pydantic models

| Model | Fields |
|---|---|
| `User` | `id`, `login`, `avatar_url`, `company?`, `name?`, `email?` |
| `Repository` | `id`, `full_name`, `git_provider`, `is_public`, `stargazers_count?`, `link_header?`, `pushed_at?`, `owner_type?`, `main_branch?` |
| `Branch` | `name`, `commit_sha`, `protected`, `last_push_date?` |
| `PaginatedBranchesResponse` | `branches`, `has_next_page`, `current_page`, `per_page`, `total_count?` |
| `Comment` | `id`, `body`, `author`, `created_at`, `updated_at`, `system` |
| `SuggestedTask` | `git_provider`, `task_type`, `repo`, `issue_number`, `title` |
| `CreateMicroagent` | `repo`, `git_provider?`, `title?` |
| `TokenResponse` | `token` (response of the token-refresh endpoint) |

`SuggestedTask.get_prompt_for_task()` loads a template from `openhands/integrations/templates/suggested_task/` (`merge_conflict_prompt.j2`, `failing_checks_prompt.j2`, `unresolved_comments_prompt.j2`, `open_issue_prompt.j2`). It renders the template with `issue_number`, `repo` and the provider vocabulary from `get_provider_terms()`. For example, GitHub gets `requestType='Pull Request'`, `tokenEnvVar='GITHUB_TOKEN'` and `ciSystem='GitHub Actions'`; GitLab gets `Merge Request`, `GITLAB_TOKEN` and `CI pipelines`.

### Exceptions

All derive from `ValueError`: `AuthenticationError`, `UnknownException`, `RateLimitError`, `ResourceNotFoundError`, `MicroagentParseError`.

### `GitService` protocol

`GitService` is a `typing.Protocol` that defines the provider contract:

| Method | Purpose |
|---|---|
| `__init__(user_id, token, external_auth_id, external_auth_token, external_token_manager, base_domain)` | Construct with credentials and an optional self-hosted domain. |
| `get_latest_token()` | Return the current working token. |
| `get_user()` | Authenticated user as `User`. |
| `search_repositories(query, per_page, sort, order, public)` | Repository search. |
| `get_all_repositories(sort, app_mode)` | All repositories visible to the user. |
| `get_paginated_repos(page, per_page, sort, installation_id, query=None)` | One page of repositories. |
| `get_suggested_tasks()` | Tasks for the home screen. |
| `get_repository_details_from_repo_name(repository)` | Resolve `owner/repo` to a `Repository`. |
| `get_branches`, `get_paginated_branches`, `search_branches` | Branch listing and search. |
| `get_microagents(repository)` / `get_microagent_content(repository, file_path)` | Repository microagents. |
| `get_pr_details(repository, pr_number)` / `is_pr_open(repository, pr_number)` | PR/MR status. |

`InstallationsService` is a second protocol with a single `get_installations() -> list[str]`. It returns GitHub App installation IDs or Bitbucket workspace slugs.

### `BaseGitService` (ABC)

`BaseGitService` contains the provider-independent microagent discovery:

- `_determine_microagents_path(repository_name)` returns `microagents` when the repository's own name is `.openhands` or `openhands-config`, and `.openhands/microagents` otherwise.
- `get_microagents(repository)` first runs `_check_cursorrules_file()`, then `_process_microagents_directory()`. It handles list, Bitbucket `{'values': ...}` and GraphQL `{'nodes': ...}` response shapes, and returns `MicroagentResponse`s without content.
- `_parse_microagent_content()` uses `BaseMicroagent.load()` to extract `triggers` and returns a `MicroagentContentResponse`. Failures raise `MicroagentParseError`.
- Each provider implements these abstract hooks: `_make_request`, `_get_cursorrules_url`, `_get_microagents_directory_url`, `_get_microagents_directory_params`, `_is_valid_microagent_file`, `_get_file_name_from_item`, `_get_file_path_from_item`.
- `_truncate_comment()` limits comment bodies to 500 characters by default.

For how microagents are used once loaded, see [Microagents](8.1-Microagents.md).

### `HTTPClient` (`openhands/integrations/protocols/http_client.py`)

An ABC mixed into every provider base. It holds the shared attributes `token`, `refresh`, `external_auth_id`, `external_auth_token`, `external_token_manager` and `base_domain`.

- `execute_request()` sends a JSON body for POST and query parameters for GET.
- `_has_token_expired()` returns true for HTTP 401.
- `handle_http_status_error()` maps 401 to `AuthenticationError`, 404 to `ResourceNotFoundError`, 429 to `RateLimitError` and anything else to `UnknownException`.
- `handle_http_error()` maps transport errors to `UnknownException`.

```mermaid
classDiagram
    class GitService {
        <<Protocol>>
        +get_user()
        +search_repositories()
        +get_paginated_repos()
        +get_suggested_tasks()
        +get_microagents()
        +is_pr_open()
    }
    class InstallationsService {
        <<Protocol>>
        +get_installations()
    }
    class BaseGitService {
        <<abstract>>
        +get_microagents(repository)
        #_parse_microagent_content()
    }
    class HTTPClient {
        <<abstract>>
        +execute_request()
        +handle_http_status_error()
    }
    class GitHubMixinBase {
        +BASE_URL
        +GRAPHQL_URL
        +execute_graphql_query()
        +verify_access()
    }
    class GitLabMixinBase {
        +execute_graphql_query()
        #_extract_project_id()
    }
    class BitBucketMixinBase {
        #_fetch_paginated_data()
        #_extract_owner_and_repo()
    }
    class GitHubService
    class GitLabService
    class BitBucketService
    BaseGitService <|-- GitHubMixinBase
    HTTPClient <|-- GitHubMixinBase
    BaseGitService <|-- GitLabMixinBase
    HTTPClient <|-- GitLabMixinBase
    BaseGitService <|-- BitBucketMixinBase
    HTTPClient <|-- BitBucketMixinBase
    GitHubMixinBase <|-- GitHubService : via 5 mixins
    GitLabMixinBase <|-- GitLabService : via 5 mixins
    BitBucketMixinBase <|-- BitBucketService : via 4 mixins
    GitService <|.. GitHubService
    GitService <|.. GitLabService
    GitService <|.. BitBucketService
    InstallationsService <|.. GitHubService
    InstallationsService <|.. BitBucketService
```

## `ProviderHandler` (`openhands/integrations/provider.py`)

`ProviderHandler` is the facade used everywhere else. It holds the user's provider tokens and sends each call to the right service. Where no provider is given, it tries each configured provider in turn.

### Token types

| Type | Definition |
|---|---|
| `ProviderToken` | Frozen pydantic model: `token: SecretStr \| None`, `user_id: str \| None`, `host: str \| None`. `from_value()` accepts a `ProviderToken` or a dict. |
| `CustomSecret` | Frozen model: `secret: SecretStr`, `description: str`. |
| `PROVIDER_TOKEN_TYPE` | `MappingProxyType[ProviderType, ProviderToken]` (read-only mapping) |
| `CUSTOM_SECRETS_TYPE` | `MappingProxyType[str, CustomSecret]` |
| `*_WITH_JSON_SCHEMA` | `Annotated` variants with an explicit JSON schema, used in `UserSecrets` ([Storage](11-Storage.md)) |

The `ProviderToken.host` field is what makes self-hosted providers work. It is passed to the service as `base_domain` and used in place of the default domain when building clone URLs.

### Constructor

```python
ProviderHandler(
    provider_tokens: PROVIDER_TOKEN_TYPE,          # must be MappingProxyType, else TypeError
    external_auth_id: str | None = None,
    external_auth_token: SecretStr | None = None,
    external_token_manager: bool = False,
    session_api_key: str | None = None,
    sid: str | None = None,
)
```

- `service_class_map` maps each `ProviderType` to `GithubServiceImpl`, `GitLabServiceImpl` or `BitBucketServiceImpl`.
- `PROVIDER_DOMAINS` gives the default hosts: `github.com`, `gitlab.com`, `bitbucket.org`.
- `REFRESH_TOKEN_URL` is `https://{WEB_HOST}/api/refresh-tokens` when the `WEB_HOST` environment variable is set, otherwise `None`.
- `_get_service(provider)` creates the service class with the token's `user_id`, `token` and `host` (as `base_domain`).

### Methods

| Method | Behavior |
|---|---|
| `get_user()` | First provider whose `get_user()` succeeds. Raises `AuthenticationError` if none does. |
| `get_repositories(sort, app_mode, selected_provider, page, per_page, installation_id)` | With `selected_provider`: one page from `get_paginated_repos` (`page`/`per_page` required). Without it: concatenation of `get_all_repositories` across providers. |
| `search_repositories(selected_provider, query, per_page, sort, order)` | Sets `public=True` when the query is an `http(s)` URL containing the provider's default or custom host (`_is_repository_url`). |
| `get_branches(...)`, `search_branches(...)` | Uses the selected provider, or resolves the provider through `verify_repo_provider`. Returns empty results on failure. |
| `get_suggested_tasks()` | Aggregated across providers. |
| `get_github_installations()`, `get_bitbucket_workspaces()` | `InstallationsService.get_installations()` for GitHub / Bitbucket. |
| `verify_repo_provider(repository, specified_provider=None)` | Tries the specified provider, then every provider, using `get_repository_details_from_repo_name`. Raises `AuthenticationError` with the collected errors logged. |
| `get_microagents(repository)` | First provider that returns a non-empty list. Raises `AuthenticationError` if every provider failed. |
| `get_microagent_content(repository, file_path)` | Skips `ResourceNotFoundError`, records parse and other errors, and raises `AuthenticationError` if nothing is found. |
| `get_authenticated_git_url(repo_name)` | Builds the clone URL (see below). |
| `is_pr_open(repository, pr_number, git_provider)` | Returns `True` if the status cannot be determined. |
| `get_env_vars(expose_secrets, providers, get_latest)` | Provider tokens as `{ProviderType: SecretStr}`, or as `{'github_token': '...'}` when exposed. |
| `expose_env_vars(env_secrets)` | Converts to plain strings, keyed by `get_provider_env_key()`. |
| `set_event_stream_secrets(event_stream, env_vars=None)` | Calls `event_stream.set_secrets(...)` so token values are masked in events. |
| `check_cmd_action_for_provider_token_ref(event)` | Returns the providers whose env key (e.g. `github_token`) appears in a `CmdRunAction.command`, compared lowercase. |
| `get_provider_env_key(provider)` | `f'{provider.value}_token'.lower()`, e.g. `github_token`, `gitlab_token`, `bitbucket_token`. |

### Authenticated clone URLs

`get_authenticated_git_url()` first calls `verify_repo_provider()` to find the provider and canonical `full_name`. The domain is the token's `host`, or the value from `PROVIDER_DOMAINS` if no host is set.

| Provider | URL template |
|---|---|
| GitHub | `https://{token}@{domain}/{repo}.git` |
| GitLab | `https://oauth2:{token}@{domain}/{repo}.git` |
| Bitbucket (token contains `:`, i.e. `username:app_password`) | `https://{username:app_password}@{domain}/{repo}.git` |
| Bitbucket (access token) | `https://x-token-auth:{token}@{domain}/{repo}.git` |
| No token | `https://{domain}/{repo}.git` |

### Token refresh

When `get_env_vars(get_latest=True)` is called and both `REFRESH_TOKEN_URL` and `sid` are set, `_get_latest_provider_token()` sends `GET {REFRESH_TOKEN_URL}?provider=...&sid=...` with an `X-Session-API-Key` header. It parses the response as a `TokenResponse`. A failure is logged and returns `None`.

Separately, each provider's `_make_request()` retries once after a 401 if the service's `refresh` flag is true. In the OSS services `refresh` defaults to `False` and `get_latest_token()` just returns the stored token. Subclasses can override both (see [Extension points](#extension-points)).

## Runtime integration flows

### Cloning a repository and exporting tokens

```mermaid
sequenceDiagram
    participant AS as AgentSession
    participant PH as ProviderHandler
    participant RT as Runtime
    participant SVC as GitService
    participant SB as Sandbox shell
    participant ESS as EventStream

    AS->>PH: ProviderHandler(git_provider_tokens)
    AS->>PH: set_event_stream_secrets(event_stream)
    PH->>ESS: set_secrets({"github_token": "..."})
    AS->>PH: get_env_vars(expose_secrets=True)
    PH-->>AS: {"github_token": "...", ...}
    AS->>RT: runtime_cls(..., env_vars, git_provider_tokens)
    RT->>PH: ProviderHandler(tokens, external_auth_id=user_id, external_token_manager=True)
    RT->>RT: initial_env_vars.update(get_env_vars(True))
    RT->>PH: clone_or_init_repo -> get_authenticated_git_url(repo)
    PH->>SVC: get_repository_details_from_repo_name(repo)
    SVC-->>PH: Repository(git_provider, full_name)
    PH-->>RT: https://<token>@host/owner/repo.git
    RT->>SB: git clone URL dir && cd dir && git checkout (branch or openhands-workspace-xxxx)
```

`Runtime.clone_or_init_repo()` (`openhands/runtime/base.py`) works as follows:

- With no repository selected, it runs `git init` only if `config.init_git_in_empty_workspace` is true.
- Otherwise it clones and then checks out `selected_branch`, or creates a random `openhands-workspace-<8 chars>` branch.

### Refreshing tokens on use

`Runtime._export_latest_git_provider_tokens()` runs for each `CmdRunAction`:

1. `check_cmd_action_for_provider_token_ref()` finds referenced tokens (e.g. `$GITHUB_TOKEN`; the match is case-insensitive).
2. It calls `get_env_vars(providers=..., expose_secrets=False, get_latest=True)`.
3. It re-masks the new values with `set_event_stream_secrets` and pushes them into the sandbox with `add_env_vars`.

```mermaid
sequenceDiagram
    participant Agent
    participant RT as Runtime
    participant PH as ProviderHandler
    participant Web as WEB_HOST /api/refresh-tokens
    Agent->>RT: CmdRunAction("git push https://$GITHUB_TOKEN@...")
    RT->>PH: check_cmd_action_for_provider_token_ref(action)
    PH-->>RT: [GITHUB]
    RT->>PH: get_env_vars(providers=[GITHUB], get_latest=True)
    PH->>Web: GET ?provider=github&sid=... (X-Session-API-Key)
    Web-->>PH: {"token": "..."}
    RT->>RT: set_event_stream_secrets + add_env_vars
    RT->>RT: execute action
```

The runtime also uses `verify_repo_provider()` in `_is_gitlab_repository()`. It needs this because GitLab org-level microagent repositories are named `openhands-config` rather than `.openhands`. See [Runtime](9-Runtime.md).

## Provider implementations

Each provider is assembled from feature mixins on a provider-specific base. The concrete class is exported as `*ServiceImpl` through `get_impl()`, so it can be overridden with an environment variable.

### GitHub (`openhands/integrations/github/`)

`GitHubService` is built from `GitHubBranchesMixin`, `GitHubFeaturesMixin`, `GitHubPRsMixin`, `GitHubReposMixin` and `GitHubResolverMixin`, on top of `BaseGitService`, `GitService` and `InstallationsService`.

| Item | Detail |
|---|---|
| Endpoints | `BASE_URL='https://api.github.com'`, `GRAPHQL_URL='https://api.github.com/graphql'`. For `base_domain` other than `github.com`: `https://{domain}/api/v3` and `https://{domain}/api/graphql` (GitHub Enterprise Server). |
| Auth headers | `Authorization: Bearer <token>`, `Accept: application/vnd.github.v3+json` (`GitHubMixinBase._get_headers`) |
| `service/base.py` | `_make_request` (returns JSON and the `Link` header), `execute_graphql_query` (raises `UnknownException` on GraphQL `errors`), `verify_access`, `get_user` |
| `service/repos.py` | `get_installations` (`/user/installations`), `get_paginated_repos`, `get_all_repositories`, `get_user_organizations`, `search_repositories` (adds `is:public` for public URL queries, fuzzy-matches org names), `get_repository_details_from_repo_name` |
| `service/branches_prs.py` | `get_branches`, `get_paginated_branches`, `search_branches` |
| `service/prs.py` | `create_pr(repo_name, source_branch, target_branch, title, body=None, draft=True, labels=None)`, `get_pr_details`, `is_pr_open` |
| `service/features.py` | `get_suggested_tasks` (GraphQL), microagent URL hooks, `get_microagent_content` |
| `service/resolver.py` | `get_issue_or_pr_title_and_body`, `get_issue_or_pr_comments(repository, issue_number, max_comments=10)`, `get_review_thread_comments(comment_id, repository, pr_number)` |
| `queries.py` | GraphQL strings such as `suggested_task_pr_graphql_query` and `suggested_task_issue_graphql_query` |

`get_suggested_tasks()` for GitHub sends two queries: up to 50 of the user's open PRs ordered by `UPDATED_AT`, and the user's assigned issues. Each PR is classified as follows:

- `mergeable == 'CONFLICTING'` → `MERGE_CONFLICTS`;
- the last commit's `statusCheckRollup.state == 'FAILURE'` → `FAILING_CHECKS`;
- any review in `CHANGES_REQUESTED` or `COMMENTED` → `UNRESOLVED_COMMENTS`;
- otherwise `OPEN_PR`, which is dropped.

Every assigned issue becomes an `OPEN_ISSUE` task.

### GitLab (`openhands/integrations/gitlab/`)

`GitLabService` is built from `GitLabBranchesMixin`, `GitLabFeaturesMixin`, `GitLabPRsMixin`, `GitLabReposMixin` and `GitLabResolverMixin`.

| Item | Detail |
|---|---|
| Endpoints | `https://gitlab.com/api/v4` and `https://gitlab.com/api/graphql`. With `base_domain`, `{domain}/api/v4`; an explicit `http://` or `https://` prefix is kept, otherwise `https://` is added. |
| Auth headers | `Authorization: Bearer <token>` |
| `service/base.py` | `_make_request` (keeps `Link` and `X-Total` headers; returns text for non-JSON responses), `execute_graphql_query`, `get_user`, `_extract_project_id` |
| `service/repos.py` | `_parse_gitlab_url`, `search_repositories`, `get_paginated_repos`, `get_all_repositories`, `get_repository_details_from_repo_name` |
| `service/branches.py` | `get_branches`, `get_paginated_branches`, `search_branches` |
| `service/prs.py` | `create_mr(id, source_branch, target_branch, title, description=None, labels=None)`, `get_pr_details`, `is_pr_open` |
| `service/features.py` | Microagent hooks, `get_suggested_tasks` (the user's MRs and assigned issues), `get_microagent_content` |
| `service/resolver.py` | `get_review_thread_comments`, `get_issue_or_mr_title_and_body`, `get_issue_or_mr_comments` |

GitLab has no `InstallationsService`, and `ProviderHandler` offers no GitLab installations method.

### Bitbucket (`openhands/integrations/bitbucket/`)

`BitBucketService` is built from `BitBucketReposMixin`, `BitBucketBranchesMixin`, `BitBucketPRsMixin` and `BitBucketFeaturesMixin`. It has no resolver mixin.

| Item | Detail |
|---|---|
| Endpoint | `BASE_URL='https://api.bitbucket.org/2.0'`. With `base_domain`, `https://api.{domain}/2.0`. |
| Auth headers | If the token contains `:`, `Authorization: Basic base64(username:app_password)`; otherwise `Bearer <token>`. Both send `Accept: application/json`. |
| `service/base.py` | `_extract_owner_and_repo` (`workspace/repo_slug`), `_make_request`, `_fetch_paginated_data`, `get_user`, `_parse_repository`, `get_repository_details_from_repo_name`, microagent URL hooks |
| `service/repos.py` | `search_repositories`, `get_installations(query=None, limit=100)` (workspace slugs from `/workspaces`), `get_paginated_repos`, `get_all_repositories`, `get_suggested_tasks` (returns `[]`, marked TODO) |
| `service/branches.py` | `get_branches`, `get_paginated_branches`, `search_branches` |
| `service/prs.py` | `create_pr`, `get_pr_details`, `is_pr_open` |
| `service/features.py` | `get_microagent_content` |

## Token validation: `validate_provider_token()`

`openhands/integrations/utils.py` detects which provider a raw token belongs to. It tries `GitHubService.verify_access()`, then `GitLabService.get_user()`, then `BitBucketService.get_user()`, and returns the first `ProviderType` that succeeds, or `None`. Callers:

- `openhands/server/routes/secrets.py` uses it to check a token before saving it to the secrets store (see [Authentication Settings and Secrets](10.3-Authentication-Settings-and-Secrets.md));
- `openhands/resolver/utils.py` uses it to identify the platform (see [Issue Resolver](17-Issue-Resolver.md)).

## REST endpoints that use the integrations

`openhands/server/routes/git.py` registers `APIRouter(prefix='/api/user')`. Each handler builds a `ProviderHandler` from the request's provider tokens, access token and user ID. Full API details are in [REST API and WebSocket Routes](10.2-REST-API-and-WebSocket-Routes.md).

| Route | Handler | `ProviderHandler` call |
|---|---|---|
| `GET /api/user/installations` | `get_user_installations` | `get_github_installations` / `get_bitbucket_workspaces` |
| `GET /api/user/repositories` | `get_user_repositories` | `get_repositories` |
| `GET /api/user/info` | `get_user` | `get_user` |
| `GET /api/user/search/repositories` | `search_repositories` | `search_repositories` |
| `GET /api/user/search/branches` | `search_branches` | `search_branches` |
| `GET /api/user/suggested-tasks` | `get_suggested_tasks` | `get_suggested_tasks` |
| `GET /api/user/repository/branches` | `get_repository_branches` | `get_branches` |
| `GET /api/user/repository/{repository_name:path}/microagents` | `get_repository_microagents` | `get_microagents` |
| `GET /api/user/repository/{repository_name:path}/microagents/content` | `get_repository_microagent_content` | `get_microagent_content` |

`openhands/server/routes/manage_conversations.py` also creates a `ProviderHandler`, for example to verify the selected repository and to check `is_pr_open` for conversations linked to PRs.

## Prompt templates (`openhands/integrations/templates/`)

| Directory | Templates | Used by |
|---|---|---|
| `suggested_task/` | `merge_conflict_prompt.j2`, `failing_checks_prompt.j2`, `unresolved_comments_prompt.j2`, `open_issue_prompt.j2` | `SuggestedTask.get_prompt_for_task()` |
| `resolver/github/` | `issue_prompt.j2`, `issue_conversation_instructions.j2`, `pr_update_prompt.j2`, `pr_update_conversation_instructions.j2` | Enterprise resolver integrations |
| `resolver/gitlab/` | `issue_prompt.j2`, `issue_conversation_instructions.j2`, `mr_update_prompt.j2`, `mr_update_conversation_instructions.j2` | Enterprise resolver integrations |
| `resolver/jira/`, `resolver/jira_dc/`, `resolver/linear/` | `*_instructions.j2`, `*_new_conversation.j2`, `*_existing_conversation.j2` | e.g. `enterprise/integrations/jira/jira_view.py` |
| `resolver/slack/` | `user_message_conversation_instructions.j2` | Slack integration |
| `resolver/summary_prompt.j2` | Summary instruction | `enterprise/integrations/utils.py` |

`enterprise/integrations/utils.py` defines `OPENHANDS_RESOLVER_TEMPLATES_DIR = 'openhands/integrations/templates/resolver/'`. Both template loaders use paths relative to the repository root, so the process must run from the repository root. See [Enterprise SaaS Server](19-Enterprise-SaaS-Server.md).

## VS Code extension (`openhands/integrations/vscode/`)

A TypeScript VS Code extension (`openhands-vscode`, version `0.0.1`) that launches the OpenHands CLI ([CLI](15-CLI.md)) in an integrated terminal.

| Command | Title | Where shown |
|---|---|---|
| `openhands.startConversation` | Start New Conversation | Command palette |
| `openhands.startConversationWithFileContext` | Start with File Content | Palette (`editorIsOpen`), editor context submenu |
| `openhands.startConversationWithSelectionContext` | Start with Selected Text | Palette and context submenu (`editorHasSelection`) |

How `src/extension.ts` runs the CLI:

- **Command line:** `buildOpenHandsCommand()` builds `openhands --file <path>` or `openhands --task "<text>"`. If `detectVirtualEnvironment()` finds a project virtualenv (`.venv`, `venv`, etc.), the activation command is put in front.
- **Terminal reuse:** `findOrCreateOpenHandsTerminal()` reuses the newest terminal named `OpenHands*`, but only if it is known to be idle. Idle tracking needs VS Code Shell Integration (`terminal.shellIntegration.executeCommand`). Without it, the extension falls back to `sendText` and never reuses the terminal.
- **Install:** the CLI installs the extension on first run inside VS Code (`openhands/cli/vscode_extension.py`, `attempt_vscode_extension_install()`). It tries a bundled `.vsix` first, then downloads the latest `.vsix` from GitHub releases.

## Configuration

| Setting | Where | Effect |
|---|---|---|
| `OPENHANDS_GITHUB_SERVICE_CLS` | env | Class loaded as `GithubServiceImpl` (default `openhands.integrations.github.github_service.GitHubService`) |
| `OPENHANDS_GITLAB_SERVICE_CLS` | env | Class loaded as `GitLabServiceImpl` |
| `OPENHANDS_BITBUCKET_SERVICE_CLS` | env | Class loaded as `BitBucketServiceImpl` |
| `WEB_HOST` | env | Enables `REFRESH_TOKEN_URL = https://{WEB_HOST}/api/refresh-tokens` |
| `GITHUB_APP_CLIENT_ID` | env, read into `ServerConfig.github_client_id` | GitHub App OAuth client ID exposed in server config |
| `ProviderToken.host` | stored per user in `secrets.json` / `SecretsStore` | Self-hosted domain for GitHub Enterprise, GitLab or Bitbucket |
| `init_git_in_empty_workspace` | `OpenHandsConfig` | Whether the runtime runs `git init` when no repository is selected |
| Sandbox env vars `github_token`, `gitlab_token`, `bitbucket_token` | runtime | Injected from provider tokens; the agent refers to them as `$GITHUB_TOKEN` etc. |

## Extension points

- **Override a provider service.** Subclass `GitHubService`, `GitLabService` or `BitBucketService` and set the matching `OPENHANDS_*_SERVICE_CLS` variable. `get_impl()` loads the class when the module is imported. The enterprise build does this with `SaaSGitHubService`, `SaaSGitLabService` and `SaaSBitBucketService` (`enterprise/integrations/*/`), for example to provide `get_latest_token()` from an external token manager.
- **Add a provider.** Add a `ProviderType` value. Implement a service that satisfies `GitService` (usually `BaseGitService` + `HTTPClient` + mixins). Register it in `ProviderHandler.service_class_map` and `PROVIDER_DOMAINS`, extend `get_authenticated_git_url()` and `SuggestedTask.get_provider_terms()`, and add a probe to `validate_provider_token()`.
- **Microagent discovery.** Implement the `_get_microagents_directory_*` and `_is_valid_microagent_file` hooks. Discovery and parsing in `BaseGitService` then work unchanged.

Also see [Extension Points](20-Extension-Points.md).

## Key source files

| File | Contents |
|---|---|
| `openhands/integrations/provider.py` | `ProviderToken`, `CustomSecret`, token mapping types, `ProviderHandler` |
| `openhands/integrations/service_types.py` | `ProviderType`, models, exceptions, `BaseGitService`, `GitService`, `InstallationsService` |
| `openhands/integrations/protocols/http_client.py` | `HTTPClient` ABC and error mapping |
| `openhands/integrations/utils.py` | `validate_provider_token()` |
| `openhands/integrations/github/github_service.py` | `GitHubService`, `GithubServiceImpl` |
| `openhands/integrations/github/service/*.py` | GitHub mixins (base, repos, branches, PRs, features, resolver) |
| `openhands/integrations/github/queries.py` | GraphQL queries |
| `openhands/integrations/gitlab/gitlab_service.py` | `GitLabService`, `GitLabServiceImpl` |
| `openhands/integrations/gitlab/service/*.py` | GitLab mixins |
| `openhands/integrations/bitbucket/bitbucket_service.py` | `BitBucketService`, `BitBucketServiceImpl` |
| `openhands/integrations/bitbucket/service/*.py` | Bitbucket mixins |
| `openhands/integrations/templates/` | Suggested-task and resolver Jinja2 templates |
| `openhands/integrations/vscode/src/extension.ts` | VS Code extension |
| `openhands/server/routes/git.py` | `/api/user/*` routes |
| `openhands/runtime/base.py` | `clone_or_init_repo`, token export on `CmdRunAction` |
