# PR-Agent Architecture and Developer Guide

| Field | Value |
| --- | --- |
| Category | Documentation |
| Tags | pr-agent, architecture, python, code-review, llm |
| Status | draft |
| Date created | 2026-10-04 |
| Last updated | 2026-10-04 |

A source-based guide to [PR-Agent](https://github.com/The-PR-Agent/pr-agent): how a request becomes a review, description, answer, or code suggestion; where the implementation lives; and how to extend it. This covers the community open-source repository, whose README distinguishes it from the commercial Qodo offering.

**Source baseline:** commit [b1a98145e5a7bc560489b6f481a12511e88ce546](https://github.com/The-PR-Agent/pr-agent/commit/b1a98145e5a7bc560489b6f481a12511e88ce546), inspected on 2026-10-04. The package declares version **0.47.0** and Python **≥3.12** in [pyproject.toml](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pyproject.toml). All source links below are pinned to that commit. Diagrams describe code paths at this baseline; optional branches are identified explicitly. This is static code analysis, not a benchmark or a claim that every provider/LLM combination was exercised.

## Table of contents

- [Architecture at a glance](#architecture-at-a-glance)
- [Codebase map and reading order](#codebase-map-and-reading-order)
- [Entrypoints and request lifecycle](#entrypoints-and-request-lifecycle)
- [Configuration and request isolation](#configuration-and-request-isolation)
- [Git provider abstraction and data contracts](#git-provider-abstraction-and-data-contracts)
- [Diff processing and token budgets](#diff-processing-and-token-budgets)
- [Prompts, context, and model execution](#prompts-context-and-model-execution)
- [Review internals](#review-internals)
- [Description internals](#description-internals)
- [Code suggestion internals](#code-suggestion-internals)
- [Questions and supporting features](#questions-and-supporting-features)
- [Output, persistence, and observability](#output-persistence-and-observability)
- [Deployment and operational boundaries](#deployment-and-operational-boundaries)
- [Developer extension recipes](#developer-extension-recipes)
- [Testing and debugging guide](#testing-and-debugging-guide)
- [Design tradeoffs and limitations](#design-tradeoffs-and-limitations)

## Architecture at a glance

PR-Agent is a Python application that dispatches commands to feature-specific tools. Each tool orchestrates its own context collection, model calls, response parsing, and publication. Shared helpers provide diff preparation, budgets, model routing, prompt rendering, and comment identity. There is no universal tool pipeline superclass: understanding a feature requires reading its `run()` and prediction methods.

```mermaid
flowchart TB
    User[Developer or automation] --> Entry[CLI, GitHub Action, webhook, polling, or A2A]
    Entry --> Agent[PRAgent.handle_request]
    Agent --> Config[Repository settings and validated command overrides]
    Config --> Dispatch[command2class lookup]
    Dispatch --> Tool[Feature tool]
    Tool --> Provider[GitProvider adapter]
    Provider <--> Git[Git hosting API or local diff]
    Tool --> Context[Diff, tickets, repository instructions, skills]
    Context --> Budget[TokenHandler and AttemptTokenBudget]
    Budget --> Prompt[Jinja system and user prompts]
    Prompt --> Handler[BaseAiHandler implementation]
    Handler <--> LLM[Model API through LiteLLM]
    Handler --> Parse[Feature schema validation and postprocessing]
    Parse --> Output[Markdown, structured data, and comment state]
    Output --> Provider
    Output --> Sinks[Optional outputs and telemetry]
```

The architectural separation is between **transport**, **feature policy**, **shared algorithms**, and **external adapters**. Git adapters encapsulate platform differences; AI handlers encapsulate model transport differences. Tools still own decisions such as whether to chunk, preserve a description, publish inline, or retain successful partial results.

Sources: [pr_agent/agent/pr_agent.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/agent/pr_agent.py), [pr_agent/git_providers/git_provider.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/git_providers/git_provider.py), [pr_agent/algo/ai_handlers/base_ai_handler.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/ai_handlers/base_ai_handler.py).

## Codebase map and reading order

| Area | Responsibility | Start here |
| --- | --- | --- |
| `pr_agent/cli.py` | CLI parsing, invocation scope, plain-diff input and output options | [pr_agent/cli.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/cli.py) |
| `pr_agent/servers/` | Event authentication, filtering, automatic commands, server entrypoints | [pr_agent/servers/github_app.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/servers/github_app.py), [pr_agent/servers/github_action_runner.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/servers/github_action_runner.py) |
| `pr_agent/agent/` | Normalize, validate, configure, dispatch, report command outcome | [pr_agent/agent/pr_agent.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/agent/pr_agent.py) |
| `pr_agent/tools/` | Feature orchestration and publication policy | [pr_agent/tools/pr_reviewer.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/tools/pr_reviewer.py), [pr_agent/tools/pr_description.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/tools/pr_description.py), [pr_agent/tools/pr_code_suggestions.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/tools/pr_code_suggestions.py) |
| `pr_agent/git_providers/` | PR metadata, diffs, comments, labels, guarded writes | [pr_agent/git_providers/git_provider.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/git_providers/git_provider.py), [pr_agent/git_providers/github_provider.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/git_providers/github_provider.py) |
| `pr_agent/algo/` | Patch manipulation, context, budget, merge, state, output helpers | [pr_agent/algo/pr_processing.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/pr_processing.py), [pr_agent/algo/token_budget.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/token_budget.py) |
| `pr_agent/algo/ai_handlers/` | Model request normalization, credentials, retries, response handling | [pr_agent/algo/ai_handlers/litellm_ai_handler.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/ai_handlers/litellm_ai_handler.py) |
| `pr_agent/settings/` | Runtime defaults, prompt templates, language and ignore data | [pr_agent/settings/configuration.toml](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/settings/configuration.toml), [pr_agent/config_loader.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/config_loader.py) |
| `pr_agent/mosaico/` | A2A interface, routing, task lifecycle, diff-only provider | [pr_agent/mosaico/server.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/mosaico/server.py), [pr_agent/mosaico/dispatch.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/mosaico/dispatch.py) |
| `pr_agent/telemetry/` and `pr_agent/log/` | Tracing, counters, exporters, logging | [pr_agent/telemetry/registry.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/telemetry/registry.py), [pr_agent/log/__init__.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/log/__init__.py) |
| Identity and secret providers | Eligibility policy and optional external secret retrieval | [pr_agent/identity_providers/identity_provider.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/identity_providers/identity_provider.py), [pr_agent/secret_providers/__init__.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/secret_providers/__init__.py) |
| `tests/`, `docker/`, `docs/` | Behavioral contracts, packaging/deployment, Docusaurus documentation | [AGENTS.md](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/AGENTS.md), [docker/Dockerfile](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/docker/Dockerfile), [docs/sidebars.js](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/docs/sidebars.js) |

**Recommended reading:** dispatcher → `GitProvider` and `FilePatchInfo` → one tool's constructor and `run()` → that tool's prompt TOML → `get_pr_diff()` and budget helpers → AI handler → concrete provider publishing methods → relevant unit tests. This follows the actual data flow and avoids starting in the much larger model compatibility layer.

## Entrypoints and request lifecycle

### Common command dispatch

`PRAgent` accepts an AI-handler factory, defaulting to `LiteLLMAIHandler`. `handle_request(pr_url, request, ...)` accepts either a command string or an argv-like list; the URL may identify an issue for issue-scoped tools. `_run_command()`:

1. Calls `apply_repo_settings()` before parsing and applying command-level settings.
2. Parses string requests with `shlex`; keeps `#` as text rather than a shell comment, so questions can mention issue numbers.
3. Validates override keys with `CliArgs.validate_user_args()` and removes/applies allowed settings via `update_settings_from_args()`.
4. Adds response-language instructions to applicable feature settings, strips the leading `/`, and lowercases the action.
5. Resolves `command2class`, reapplies injected CI artifact context, and starts per-command metrics/run collection.
6. Instantiates the tool and awaits `run()`. Reviewer aliases receive `is_answer` or `is_auto` where appropriate.
7. Records usage, restores explicit error-propagation overrides, and flushes telemetry at the outer request boundary.

Unknown commands and forbidden arguments return `False`. Unhandled exceptions also return `False`. Some tools catch their own failures, so this boolean alone does not always establish successful feature output; run-details failure tracking and `propagate_tool_errors` matter for strict callers. The Action runner checks both dispatcher outcome and recorded tool failure.

Sources: [pr_agent/agent/pr_agent.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/agent/pr_agent.py), [pr_agent/algo/cli_args.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/cli_args.py), [pr_agent/algo/utils.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/utils.py), [pr_agent/servers/github_action_runner.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/servers/github_action_runner.py).

### GitHub webhook example

```mermaid
sequenceDiagram
    participant GH as GitHub
    participant Web as github_app
    participant Cfg as Request context
    participant Agent as PRAgent
    participant Tool as PRReviewer
    participant Prov as GithubProvider
    participant AI as LiteLLMAIHandler
    GH->>Web: POST event and signature
    Web->>Web: Read body and verify webhook secret/signature
    Web->>Cfg: Deep-copy settings; set installation and provider cache
    Web-->>GH: HTTP acknowledgement
    Web->>Web: Background task filters event and actor eligibility
    Web->>Agent: handle_request(url, command)
    Agent->>Prov: Load allowed repository settings
    Agent->>Tool: Instantiate and run
    Tool->>Prov: Read metadata and changed files
    Tool->>Tool: Build context, budget, and prompts
    Tool->>AI: chat_completion(model, system, user)
    AI-->>Tool: Response and finish reason
    Tool->>Tool: Parse, validate, format, reconcile findings
    Tool->>Prov: Publish or update review
    Agent->>Agent: Record metrics and flush telemetry
```

`github_app.get_body()` rejects PR webhooks if the secret is missing and verifies `x-hub-signature-256`. The route schedules `handle_request()` with Starlette background tasks. Event handlers handle PR lifecycle events, comment commands, review-thread commands, and configured automatic commands. The marketplace route is a separate no-op path; it is not a command ingress.

A background task is in the server process. HTTP acknowledgement does not mean the review completed, and this code path is not a durable queue. Eligibility checks are delegated to the identity provider. Sources: [pr_agent/servers/github_app.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/servers/github_app.py), [pr_agent/servers/github_common.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/servers/github_common.py), [pr_agent/identity_providers/default_identity_provider.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/identity_providers/default_identity_provider.py).

### Other entrypoints

- **CLI:** `pr-agent` resolves to the console script declared in `pyproject.toml`. The CLI creates a settings scope and clears target-derived caches. Hosted PR commands publish through the selected provider.
- **GitHub Action:** reads CI event/environment data, sets up authentication and settings, then dispatches automatic or comment commands. Its policy can fail the workflow on recorded tool errors.
- **Other webhooks:** GitLab, Bitbucket, Bitbucket Server, Azure DevOps, and Gitea have separate event/authentication code. GitHub's exact event filters and signature mechanism should not be assumed to apply to them.
- **Polling/Lambda:** dedicated modules support GitHub polling and GitHub/GitLab Lambda entrypoints.
- **Mosaico A2A:** a Starlette app exposes an agent card, JSON-RPC routes, and health checking. The executor resolves conversational input into commands/targets, deep-copies settings, emits an artifact, then completes or fails the task. It can route hosted URLs or unified-diff input through a registered `mosaico_diff` provider. The default task store is in memory.

Sources: [pr_agent/cli.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/cli.py), [pyproject.toml](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pyproject.toml), [pr_agent/servers](https://github.com/The-PR-Agent/pr-agent/tree/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/servers), [pr_agent/mosaico/server.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/mosaico/server.py), [pr_agent/mosaico/executor.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/mosaico/executor.py), [pr_agent/mosaico/dispatch.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/mosaico/dispatch.py), [pr_agent/mosaico/diff_provider.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/mosaico/diff_provider.py).

## Configuration and request isolation

`config_loader.py` constructs module-level Dynaconf `global_settings` from defaults, prompt files, ignore/language data, and optional secret files. A custom loader merges fields across files; list values replace rather than append. Environment loading follows file loading. Automatic `.env` loading is disabled. Local `[tool.pr-agent]` settings in the discovered repository's `pyproject.toml` are also loaded.

Despite its `use_context` parameter, the baseline `get_settings()` implementation always first tries `starlette_context.context["settings"]` and falls back to globals. Do not assume `get_settings(use_context=False)` bypasses the request scope.

### Effective settings order

| Layer | When/why it applies |
| --- | --- |
| Packaged defaults, prompt files, local host configuration | Initialize Dynaconf; define schemas, model/provider routing, and defaults |
| Optional secret-manager configuration | Operator-controlled credential/config loading where invoked by the entrypoint |
| Extra/shared config source | Applied before provider construction so adapter credentials are available |
| Provider-supplied global/root repository config | Applied source by source; local config can override shared values |
| Optional per-directory config | Applied after root config, shallowest first, with a narrower allowlist |
| Environment overrides | Replayed after file merges to preserve environment precedence |
| Validated command overrides | Applied by the dispatcher after repository loading |
| Caller-enforced runtime flags | Explicit error propagation and artifact context are restored/reapplied at command boundaries |

This describes procedural order, not unrestricted last-write-wins: each source has key restrictions. Config branch selection is provider-aware; follow `get_config_branch()` and the concrete provider rather than assuming config comes from the PR head.

### Monorepo configuration is request-wide

When enabled, per-directory settings are discovered from ancestors of changed files. More specific directories are applied later. Equal-depth directories sort by path; the lexicographically last sibling wins conflicting keys, with a warning. **The resulting settings apply to the entire PR**, rather than giving each changed file a separate configuration. Fetch counts and retained config bytes are capped. Original nested-layer values are restored before the next application.

### Trust boundaries

`config_security.py` distinguishes host-only settings, allowed repository settings, argument restrictions, and a tighter per-directory allowlist. Examples: output sinks and prompt fragments remain host-controlled; local skill paths cannot be supplied by reviewed repositories; sibling repository allowlists remain host-controlled; commenters cannot choose repository-context file targets. Nested files cannot increase selected call-count/budget controls or enable selected bot-side writes. `custom_merge_loader.py` rejects dangerous loader/include directives and handles bounded TOML input.

Settings copies and request-local caches are necessary because tools mutate Dynaconf and maintain provider/context state. CLI, webhook middleware, and A2A each establish scopes. An integration calling internals directly must preserve this isolation, rather than sharing a mutable settings object between concurrent requests.

Sources: [pr_agent/config_loader.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/config_loader.py), [pr_agent/custom_merge_loader.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/custom_merge_loader.py), [pr_agent/config_security.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/config_security.py), [pr_agent/git_providers/utils.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/git_providers/utils.py), [pr_agent/algo/cli_args.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/cli_args.py), [tests/unittest/test_per_directory_settings.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_per_directory_settings.py), [tests/unittest/test_apply_repo_settings_security.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_apply_repo_settings_security.py).

## Git provider abstraction and data contracts

The lazy registry in `git_providers/__init__.py` selects providers from `config.git_provider` and imports only the chosen adapter. Built-ins include GitHub, GitLab, Bitbucket cloud/server, Azure DevOps, CodeCommit, local Git, Gerrit, Gitea, and plain diff. `register_git_provider()` supports external adapters and rejects replacing an existing provider ID with a different class. `get_git_provider_with_context()` caches an instance by target URL in a request scope.

`GitProvider` supplies the interface plus shared publication and capability behavior. Its surface includes:

- Metadata: title/body, user-authored description, language, branch, commits, HEAD b1a98145e5a7bc560489b6f481a12511e88ce546, tickets.
- Input: file lists, normalized diffs, repository settings and selected repository files.
- Output: comments, persistent comments, inline comments/suggestions, descriptions, labels, and optional guarded file updates.
- Capabilities: `is_supported("feature")` plus specific methods such as `supports_review_finding_state()`, `supports_thread_resolution()`, and artifact-publication support.

Capability checks select appropriate behavior. Provider registration does not imply every feature is available. Base methods may be unsupported, stubbed, or have a safe fallback; inspect the actual adapter override before relying on it.

### Normalized diff object

[pr_agent/algo/types.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/types.py) defines `FilePatchInfo`:

| Field | Meaning/use |
| --- | --- |
| `filename`, `old_filename`, `edit_type` | Path and change identity, including renames |
| `base_file`, `head_file`, `patch` | Before/after content and unified patch |
| `tokens`, plus/minus counts, `language` | Budget estimates and formatting metadata |
| `ai_file_summary` | Optional per-file AI metadata used when enriching later prompts |
| `head_file_is_complete` | Whether head content can support trustworthy context expansion/anchors |
| `content_fetch_failed` | A side could not be fetched; retain an explicit unreadable-file notice |

Two failures have different semantics: an individual unreadable file can remain in the diff inventory with a notice; an incomplete provider PR-file inventory raises a provider-neutral completeness error. The dispatcher can publish one sanitized, identity-marked notice instead of presenting an incomplete inventory as a complete review.

### Plain-diff and local Git modes

`PlainDiffGitProvider` parses supplied unified diffs and can enrich file content only under a detected Git root, rejecting absolute/traversal paths. Without a Git root it works from patch input alone. CLI `--output` writes supported Markdown results; `--json-output` is restricted to plain-diff review commands. These options must precede the command. Plain-diff provider selection is retained even if extra configuration tries to select a hosted provider, and publication is forced on to deliver local output. `LocalGitProvider` is a separate checkout-oriented adapter.

Sources: [pr_agent/git_providers/__init__.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/git_providers/__init__.py), [pr_agent/git_providers/git_provider.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/git_providers/git_provider.py), [pr_agent/git_providers/diff_parsing.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/git_providers/diff_parsing.py), [pr_agent/git_providers/plain_diff_provider.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/git_providers/plain_diff_provider.py), [pr_agent/git_providers/local_git_provider.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/git_providers/local_git_provider.py), [tests/unittest/test_git_provider_code_suggestions.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_git_provider_code_suggestions.py), [tests/unittest/test_plain_diff_provider.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_plain_diff_provider.py).

## Diff processing and token budgets

`pr_processing.py` is the shared bridge from normalized files to model-ready diff text. `get_pr_diff()` builds an `AttemptTokenBudget` for the model being attempted, obtains diffs and language ordering, extends hunks with configured surrounding lines, optionally adds line numbers, and tests the usable input capacity.

```mermaid
flowchart TD
    Files[Provider FilePatchInfo list] --> Order[Language ordering and filtered-file inventory]
    Order --> Extend[Extend hunks from trustworthy file content]
    Extend --> Fit{Extended diff fits input budget?}
    Fit -->|Yes| Full[Return complete rendered diff]
    Fit -->|No| Compress[Compress context and pack within soft/hard limits]
    Compress --> Coverage[Keep omitted, deleted, filtered, and unreadable-file metadata]
    Coverage --> Mode{Feature large-PR policy}
    Mode -->|Single prompt| One[Prompt with explicit coverage limits]
    Mode -->|Review or improve chunks| Multi[get_pr_multi_diffs]
    Mode -->|Description chunks| Describe[get_pr_diff_multiple_patchs]
    Multi --> Calls[Bounded model calls and feature-specific reduction]
    Describe --> Calls
```

`git_patch_processing.py` implements hunk parsing, context extension, deletion-only processing, and conversion to numbered hunk representations. `language_handler.py` and `file_filter.py` provide language grouping and ignore/generated-file handling. Filtering is not evidence that a file was reviewed; filtered paths and unreadable/omitted files are represented separately where capacity and feature rendering allow.

### Budget calculations

Conceptually, available diff capacity is **context window − output reserve − fixed prompt**, additionally constrained by a configured input limit. `AttemptTokenBudget` binds the tokenizer and capacity to the actual attempted model and can account for handler-specific output/reasoning reserves. It also validates normalized rendered prompts, so overhead beyond the diff matters.

`TokenHandler` uses `tiktoken`, with fallback encodings and optional provider-native counting through LiteLLM. Accurate counting can require an API call; failures or local-only estimates fall back to configurable estimation factors. This means budgeting itself can involve external I/O. Fallback attempts use their own tokenizer/context limits, rather than assuming the primary model's budget applies.

### Large-PR policy differs by feature

| Feature | Reduction strategy | Relevant settings |
| --- | --- | --- |
| `/review` | Optional chunked review; merge findings and conservative verdicts | `pr_reviewer.enable_large_pr_chunking`, `max_number_of_calls` |
| `/describe` | File-level chunk summaries followed by description synthesis when needed | `pr_description.enable_large_pr_handling`, `max_ai_calls`, `async_ai_calls` |
| `/improve` | Chunked suggestion generation, reflection, failed-chunk recovery, filtering | `pr_code_suggestions.max_number_of_calls`, `parallel_calls`, `decouple_hunks` |

Always inspect remaining-file lists, failed-chunk counts, and coverage footers. A syntactically valid answer is not proof the entire PR fit the prompt.

Sources: [pr_agent/algo/pr_processing.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/pr_processing.py), [pr_agent/algo/git_patch_processing.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/git_patch_processing.py), [pr_agent/algo/token_handler.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/token_handler.py), [pr_agent/algo/token_budget.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/token_budget.py), [pr_agent/algo/language_handler.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/language_handler.py), [pr_agent/algo/file_filter.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/file_filter.py), [tests/unittest/test_diff_attempt_budget.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_diff_attempt_budget.py).

## Prompts, context, and model execution

### Prompt construction

Tools assemble variables such as title, branch, language, description, commit messages, diff, questions, tickets, and instructions. System/user templates live in TOML files loaded by `config_loader.py`. Jinja uses a sandboxed environment with `StrictUndefined`; optional values should be explicitly supplied and optional sections guarded. Token counting and the actual rendered request must remain synchronized. `prompt_fragments.py` renders shared diff-format instructions from host-controlled fragments.

Model responses are generally parsed text/YAML, not universally enforced API-level JSON schemas. `output_models.py` supplies typed contracts, while tool-specific parsing and validation remain essential. Update templates, variables, validators, renderers, and tests together when changing fields.

### Four distinct context sources

| Source | Builder | Design |
| --- | --- | --- |
| Repository instructions | `build_repo_context()` | Selected repository files, bounded line rendering, revision-aware caching; optional allowlisted sibling reads |
| Host-installed skills | `get_skills_context()` | Discover/parse `SKILL.md` and supporting resources, format under a token cap, cache by effective settings/model within request |
| Linked tickets | `extract_and_cache_pr_tickets()` and fitting helpers | Extract provider-supported references, fetch/cache ticket content, fit it into each model attempt |
| CI artifacts | `inject_artifact_context()` | Read bounded allowed local artifact content, append to selected tool instructions, reapply after repo/argument settings |

Skills are prompt content here; loading a skill is not executing its scripts. Repository context defaults to configured branch behavior and caches by resolved revision. Builds that can fetch sibling-repository content bypass the single-repository revision cache, because sibling state changes independently; failed fetches are not cached as successful empty content.

Sources: [pr_agent/algo/repo_context.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/repo_context.py), [pr_agent/algo/skills_loader.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/skills_loader.py), [pr_agent/tools/ticket_pr_compliance_check.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/tools/ticket_pr_compliance_check.py), [pr_agent/algo/artifacts.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/artifacts.py), [pr_agent/algo/prompt_fragments.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/prompt_fragments.py), [pr_agent/algo/output_models.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/output_models.py).

### AI handler and retry hierarchy

`BaseAiHandler` defines the completion interface. The dispatcher injects a factory, allowing alternate or test handlers. The default `LiteLLMAIHandler` normalizes model names, provider credentials/endpoints, reasoning parameters, output limits, streaming behavior, cache-related options, and response metadata before calling LiteLLM `acompletion`. Cloud authentication logic has dedicated helpers.

There are separate retry layers:

1. The handler's Tenacity policy can retry the same model; timeout and length behavior are configurable.
2. `retry_with_fallback_models()` tries the primary then configured fallbacks with deployment IDs. Only API errors, timeouts, and `FallbackEligibleError` advance the chain; programming/configuration errors outside these classes propagate.
3. Feature-specific chunk recovery can retry failed work while retaining successful chunks.

`model_routing.py` optionally picks a cheaper **regular-tier** primary based on ordered rules over changed-file and hunk counts. The first matching rule wins; weak/reasoning requests are not rerouted by this function, and configured fallbacks follow the selected primary. Deployment IDs must remain consistent with Azure routing.

Sources: [pr_agent/algo/ai_handlers/base_ai_handler.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/ai_handlers/base_ai_handler.py), [pr_agent/algo/ai_handlers/litellm_ai_handler.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/ai_handlers/litellm_ai_handler.py), [pr_agent/algo/ai_handlers/litellm_helpers.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/ai_handlers/litellm_helpers.py), [pr_agent/algo/ai_handlers/cloud_auth.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/ai_handlers/cloud_auth.py), [pr_agent/algo/model_routing.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/model_routing.py), [pr_agent/algo/pr_processing.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/pr_processing.py).

## Review internals

`PRReviewer` handles `review`, `review_pr`, `auto_review`, and `answer`. Its constructor gathers provider/PR context, review settings, skills/repository context, prompt variables, and incremental/previous-finding state. `run()` gates empty/incremental input, fetches tickets, creates optional progress output, obtains validated predictions, prepares Markdown, and publishes according to configured/provider behavior.

### Prediction and chunk merge

`_prepare_prediction(model)` resets attempt-owned output, fits context for that model, and obtains a numbered diff. If chunking is enabled and the full coverage does not fit, `_prepare_chunked_prediction()` builds a bounded plan. Completed chunks are cached during the run; fallback attempts resize pending work and can include newly reviewable files. `_load_valid_review_yaml()` rejects malformed schema so eligible fallback behavior can apply.

`review_merge.py` performs deterministic reduction rather than asking another model to merge:

- Union findings/security/TODO/ticket lists in chunk order, dropping repeats.
- Keep conservative PR-level judgments: highest risk/effort or least favorable score/recommendation as appropriate to the field.
- Sum contribution-time estimates across partitions.
- Preserve the first nonempty value for unrecognized fields.

If all fallbacks fail after some successful chunks, the reviewer can publish merged partial results and coverage information. Partial coverage must not silently resolve earlier findings.

### Incremental review versus finding lifecycle

Incremental review (`-i`) asks the provider for changes since prior review/commit state and checks eligibility thresholds. It can skip when no new files exist or fall back to full review where incremental state is unusable. It is distinct from **tracking findings across full reviews**.

For compatible persistent-review providers, `review_finding_state.py` serializes versioned state into a comment marker. A normalized finding has identity, location/content, active/resolved state, timestamps, and relevant run/HEAD metadata. Reconciliation updates active findings, reopens returned findings, and retains bounded resolved history.

```mermaid
stateDiagram-v2
    [*] --> ACTIVE: New normalized finding
    ACTIVE --> ACTIVE: Present in later review
    ACTIVE --> RESOLVED: Absent in complete full review at a different known HEAD
    RESOLVED --> ACTIVE: Finding returns
    ACTIVE --> ACTIVE: Partial, failed, incremental, or same-HEAD review
```

Resolution is conservative: successful complete full-review coverage, usable prior/current state, and different known HEADs are required. State publication verifies agent authorship and canonical comment identity; invalid/unreadable/oversized state and publication failure have explicit fallback behavior. Some paths publish a non-authoritative result rather than overwriting canonical state.

### Inline key issues and labels

The reviewer can format key issues as inline comments where supported. Fingerprints and existing-comment stores reduce duplicates; exact changed-line anchors and publication confirmation matter. Review labels (for example effort/security) are configurable. These are provider writes, separate from generating a review narrative.

Sources: [pr_agent/tools/pr_reviewer.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/tools/pr_reviewer.py), [pr_agent/settings/pr_reviewer_prompts.toml](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/settings/pr_reviewer_prompts.toml), [pr_agent/algo/review_merge.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/review_merge.py), [pr_agent/algo/review_finding_state.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/review_finding_state.py), [pr_agent/algo/comment_identity.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/comment_identity.py), [pr_agent/algo/inline_comment_dedup.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/inline_comment_dedup.py), [tests/unittest/test_review_large_diff_chunking.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_review_large_diff_chunking.py), [tests/unittest/test_review_finding_persistence.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_review_finding_persistence.py).

## Description internals

`PRDescription` uses the weak model tier and generates structured title/type/summary/file information. `_prepare_data()` and schema validation turn predictions into description data; rendering can group semantic file types, create a changes walkthrough, generate a diagram, and derive labels. GFM-dependent sections are capability-gated.

### Small and large PRs

For a fitting diff, the normal description prompt returns the structured result. Where semantic file types are enabled, `extend_uncovered_files()` can add information for uncovered paths.

For a large PR that cannot fit the normal path, file-only prompts process compressed chunks. Results are validated and successful file summaries accumulated; a description-only prompt synthesizes PR-level information. Call limits, serial/async mode, failed-file tracking, and coverage footers make this a bounded multi-stage design. Separate prompt handlers are needed because file-summary and synthesis templates have different fixed overhead.

### Publication and preservation

The feature can update title/body or publish a comment, including a persistent-comment option. Marker mode updates designated `pr_agent:` regions and avoids prediction when markers are required but absent. User-description handling helps avoid feeding a previously generated agent description back as if it were human-authored context. AI title generation and label publication are separate settings. Diagram output is sanitized and its direction can be adjusted by dedicated helpers.

Sources: [pr_agent/tools/pr_description.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/tools/pr_description.py), [pr_agent/settings/pr_description_prompts.toml](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/settings/pr_description_prompts.toml), [pr_agent/settings/pr_description_only_files_prompts.toml](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/settings/pr_description_only_files_prompts.toml), [pr_agent/settings/pr_description_only_description_prompts.toml](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/settings/pr_description_only_description_prompts.toml), [tests/unittest/test_pr_description_lifecycle.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_pr_description_lifecycle.py), [tests/unittest/test_pr_description.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_pr_description.py).

## Code suggestion internals

`PRCodeSuggestions` implements `/improve`. Its flow is more elaborate than one model call: prepare numbered/unnumbered chunk pairs, generate suggestions, reflect on their quality and line ranges, recover failed chunks, filter/rank, and publish.

```mermaid
flowchart TD
    Start[PR context and configured prompt variant] --> Pack[Pack bounded diff chunks]
    Pack --> Predict[Generate structured code suggestions per chunk]
    Predict --> Reflect[Reflection call checks scores and line ranges]
    Reflect --> Recover[Recover failed chunks with fallback models]
    Recover --> Validate[Parse, validate files and anchors, normalize suggestions]
    Validate --> Filter[Score threshold, ranking, per-file limits, deduplication]
    Filter --> Kind{Publication mode and provider support}
    Kind --> Summary[Summary or persistent PR comment]
    Kind --> Inline[Committable inline suggestions]
    Kind --> Both[Dual publication above configured threshold]
    Kind --> Artifact[Provider artifact for diff-only integrations]
    Summary --> Coverage[Include omitted-file and failed-chunk coverage]
    Inline --> Coverage
    Both --> Coverage
    Artifact --> Coverage
```

`prepare_prediction_main()` owns chunk planning and aggregation. Depending on `decouple_hunks`, patches are already separated/numbered or converted into that form. `AttemptTokenBudget` fits both diff representations. `_get_prediction()` renders the selected prompt, parses `code_suggestions`, and invokes `_self_reflect_with_fallback()`; reflection can correct line numbers and assign quality scores. If reflection fails, configured fallback scoring is used rather than assuming verified quality.

`_predict_chunks()` honors serial/parallel policy. `_recover_failed_chunks()` retains successful work and attempts failed work through recovery paths. The final result tracks failed chunks and parse failures, applies score thresholds, and limits suggestions per file.

Publication can be a compact summary, inline suggestions, or both. The canonical option is `committable_code_suggestions`; the implementation still recognizes a deprecated spelling. Provider validation ensures replacements and target lines can be represented safely. Unusable anchors can fall back to PR-level output; diff-only providers can publish a suggestions artifact. `InlineCommentStore` tracks body/code fingerprints so a rerun does not repeatedly emit identical suggestions.

Thread context and PR-chat paths can supply discussion context or clarify prior suggestions, with bounded history. Optional self-review checklist/approval behavior is additional workflow policy, not a prerequisite for ordinary suggestion generation.

Sources: [pr_agent/tools/pr_code_suggestions.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/tools/pr_code_suggestions.py), [pr_agent/settings/code_suggestions/pr_code_suggestions_prompts.toml](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/settings/code_suggestions/pr_code_suggestions_prompts.toml), [pr_agent/settings/code_suggestions/pr_code_suggestions_reflect_prompts.toml](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/settings/code_suggestions/pr_code_suggestions_reflect_prompts.toml), [pr_agent/algo/inline_comment_dedup.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/inline_comment_dedup.py), [tests/unittest/test_suggestion_chunk_recovery.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_suggestion_chunk_recovery.py), [tests/unittest/test_code_suggestion_thread_context.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_code_suggestion_thread_context.py), [tests/unittest/test_pr_code_suggestions_filtering.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_pr_code_suggestions_filtering.py).

## Questions and supporting features

| Command | Implementation and feature design |
| --- | --- |
| `/ask` | [pr_agent/tools/pr_questions.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/tools/pr_questions.py): question + PR metadata/diff + optional skills; fit per-model context, run completion, publish answer; provider-dependent discussion history and image input handling |
| `/ask_line` | [pr_agent/tools/pr_line_questions.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/tools/pr_line_questions.py): focused file/line-range question, selected code/hunk context, bounded thread history; distinct from a whole-PR answer |
| `/add_docs` | [pr_agent/tools/pr_add_docs.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/tools/pr_add_docs.py): generate structured code documentation and publish code suggestions; failed batch publication can retry individual docs |
| `/update_changelog` | [pr_agent/tools/pr_update_changelog.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/tools/pr_update_changelog.py): read existing changelog, generate additions with weak-tier model, publish narrative or guarded file update; unsupported/restricted writes and read/write failures have comment fallbacks |
| `/generate_labels` | [pr_agent/tools/pr_generate_labels.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/tools/pr_generate_labels.py): infer labels from configurable label taxonomy; preserve existing labels and skip mutation when they cannot be read safely |
| `/config`, `/settings` | [pr_agent/tools/pr_config.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/tools/pr_config.py): expose relevant configurable settings through provider output |
| `/help` | [pr_agent/tools/pr_help_message.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/tools/pr_help_message.py): static help or question-driven documentation help using packaged docs, bounded prompt fitting, validated source references |
| `/similar_issue` | [pr_agent/tools/pr_similar_issue.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/tools/pr_similar_issue.py): issue-scoped embedding/index/query workflow rather than PR diff review |

### Similar-issue retrieval

The tool checks provider issue-indexing support, gathers issue text and optionally comments, embeds through OpenAI `text-embedding-ada-002`, and indexes/searches via configured Pinecone, LanceDB, or Qdrant backend. Backend packages are imported as needed. Repository scoping separates search results: Pinecone namespaces and other backend filters/identities prevent mixing unrelated repositories. LanceDB explicitly selects cosine distance to align similarity semantics; Pinecone has readiness checking after upsert. Batch embedding can fall back per text, but an all-failed embedding set is rejected.

This path can scan/index substantial repository data and has separate scan/refresh controls. It does not use the generic chat model handler for embeddings, so changing the chat model does not automatically replace the embedding model or backend.

### Disabled versus implemented code

`pr_help_docs.py` remains in the tree and its prompt files are loaded, but `/help_docs` is absent from `command2class` at this baseline, with a security-related comment explaining the temporary disablement. File presence or settings presence alone is not an availability guarantee. `/help` is a separate active tool. Sources: [pr_agent/agent/pr_agent.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/agent/pr_agent.py), [pr_agent/tools/pr_help_docs.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/tools/pr_help_docs.py), [pr_agent/tools/pr_help_message.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/tools/pr_help_message.py).

## Output, persistence, and observability

Publication is part of the feature lifecycle. Tools render Markdown, attach coverage/help/run details as configured, call provider methods, and clean up temporary progress comments. `ChunkProgressReporter` can update progress during multi-call work. With hosted publication disabled, core tools can place results in `settings.data`; this artifact path is used by integrations such as A2A. Plain-diff mode uses its provider's local output path instead.

**Persistent comments** update prior agent output rather than creating a new top-level comment every run. `GitProvider.publish_persistent_comment_full()` centralizes matching, identity/authorship checks, edits, and fallback behavior. Review finding state is embedded in the canonical comment, so read/edit semantics and safe identity are part of correctness, not merely formatting.

`run_output.py` also supports optional external channels: stdout JSON, append-only JSONL files, generic HTTPS webhooks, and Slack-compatible HTTPS hooks. Failures are nonfatal; local channels run before network channels, and POST redirects are disabled. These channels are host-configured. Core features separately expose GitHub Action output keys where enabled.

`run_details.py` tracks actual model/fallback use, AI-call counts, token categories, timing/cost metadata, and command failure. Optional rendered run details make multi-call work visible. Costs depend on provider usage/pricing metadata; missing usage should not be treated as measured zero cost.

The telemetry package supplies OpenTelemetry spans/counters, optional OTLP export, and Prometheus integration including multiprocess handling for server workers. Dispatcher attributes use validated commands; sensitive PR URLs/error details are opt-in. Telemetry flushes at request boundaries for serverless environments. A2A also has dedicated observability metadata and optional Langfuse handling.

Sources: [pr_agent/tools/progress_comment.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/tools/progress_comment.py), [pr_agent/git_providers/git_provider.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/git_providers/git_provider.py), [pr_agent/algo/run_output.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/run_output.py), [pr_agent/algo/run_details.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/run_details.py), [pr_agent/telemetry](https://github.com/The-PR-Agent/pr-agent/tree/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/telemetry), [pr_agent/mosaico/observability.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/mosaico/observability.py), [tests/unittest/test_chunk_progress_reporting.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_chunk_progress_reporting.py), [tests/unittest/test_review_persistent_comment_authorship.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_review_persistent_comment_authorship.py).

## Deployment and operational boundaries

The main Dockerfile has a shared Python base and named stages for CLI, GitHub Action, GitHub App, GitLab/Bitbucket webhooks, polling, Azure DevOps, Gitea, Mosaico, and tests. Dependencies are installed with `uv sync --frozen` from `uv.lock`; the package floor is Python 3.12, while this Dockerfile uses a newer pinned interpreter. The image uses LiteLLM's bundled local cost map to keep runtime metadata tied to the build.

Webhook workers can use Gunicorn/Uvicorn. Their request contexts are in process, and provider SDK calls are often synchronous even though tool orchestration/model calls are async. Parallel model work can improve throughput, but provider I/O, token counting, and nested retries can still occupy workers. A2A's default task store does not survive process restarts.

External boundaries include git-host APIs, model APIs, optional ticket systems, vector databases, secret managers, output sinks, and telemetry collectors. Default review paths do not require a repository-wide vector index: ordinary review context is selected metadata, diffs, and configured instructions. Similar-issue retrieval is the explicit embedding/indexing feature.

Sources: [docker/Dockerfile](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/docker/Dockerfile), [docker/Dockerfile.lambda](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/docker/Dockerfile.lambda), [pr_agent/servers/gunicorn_config.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/servers/gunicorn_config.py), [pr_agent/mosaico/server.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/mosaico/server.py), [uv.lock](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/uv.lock).

## Developer extension recipes

### Add a command/tool

1. Create the tool in `pr_agent/tools/`, matching constructor injection and async `run()` conventions. Decide empty-input, failure, cleanup, coverage, and output contracts explicitly.
2. Reuse provider lookup, capability checks, diff/budget helpers, and the injected AI factory.
3. Add tool defaults and system/user prompt TOML; register the prompt file in `config_loader.py`.
4. Supply all Jinja variables, validate the response shape, and make rendering consistent with that schema.
5. Register the command/aliases in `command2class`, update command descriptions and entrypoint/help exposure where needed.
6. Add focused behavioral tests and public tool docs/navigation. Verify whether A2A routing/card and automatic command configuration should expose it.

Starting references: [pr_agent/agent/pr_agent.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/agent/pr_agent.py), [pr_agent/command_descriptions.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/command_descriptions.py), [pr_agent/tools/pr_generate_labels.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/tools/pr_generate_labels.py), [pr_agent/config_loader.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/config_loader.py), [docs/sidebars.js](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/docs/sidebars.js).

### Add a provider or capability

Implement normalized metadata/diffs and publication on `GitProvider`, then register the adapter. Advertise only supported capabilities. Define URL/ref/auth behavior, missing-file versus incomplete-inventory handling, comment authorship, line-link/anchor semantics, batch publish confirmation, and fallback behavior. A new webhook transport is separate work from a new git adapter. External registration can avoid eager imports or modifying built-in adapter imports.

Starting references: [pr_agent/git_providers/__init__.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/git_providers/__init__.py), [pr_agent/git_providers/git_provider.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/git_providers/git_provider.py), [pr_agent/mosaico/provider_registration.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/mosaico/provider_registration.py), [tests/unittest/test_git_provider_line_link_contract.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_git_provider_line_link_contract.py), [tests/unittest/test_git_provider_code_suggestions.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_git_provider_code_suggestions.py).

### Change a review field or prompt

Follow the field through prompt → variables → parse/schema validation → chunk-merge rule → Markdown → state/inline output where relevant. Define whether the field is a finding list, conservative judgment, additive measure, or another aggregation. A new field surviving via first-nonempty merge is not necessarily the right semantic result. Include malformed model output, fallback, multilingual control values, and multi-chunk cases in verification.

Starting references: [pr_agent/settings/pr_reviewer_prompts.toml](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/settings/pr_reviewer_prompts.toml), [pr_agent/tools/pr_reviewer.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/tools/pr_reviewer.py), [pr_agent/algo/output_models.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/output_models.py), [pr_agent/algo/review_merge.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/review_merge.py), [tests/unittest/test_pr_reviewer_prompt_contract.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_pr_reviewer_prompt_contract.py).

### Change model support or budgets

First determine whether the change is a configured model name/routing rule, request normalization, credential transport, token counting, or context/output budget. Keep handler request limits and `AttemptTokenBudget` reserves consistent. Verify fallback to a smaller window, provider-specific prompt normalization, reasoning reserves, length errors, and retry multiplication. Avoid adding model-specific branches to every tool when the handler can encapsulate them.

Starting references: [pr_agent/algo/ai_handlers/litellm_ai_handler.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/ai_handlers/litellm_ai_handler.py), [pr_agent/algo/ai_handlers/cloud_auth.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/ai_handlers/cloud_auth.py), [pr_agent/algo/token_handler.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/token_handler.py), [pr_agent/algo/token_budget.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/token_budget.py), [tests/unittest/test_attempt_token_budget.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_attempt_token_budget.py).

## Testing and debugging guide

The repository's instructions call for `uv sync`, Python ≥3.12, and `PYTHONPATH=.` when running pytest. From the PR-Agent repository root:

```bash
uv sync
PYTHONPATH=. uv run pytest tests/unittest -v
# Focus on a contract relevant to the change:
PYTHONPATH=. uv run pytest tests/unittest/test_review_large_diff_chunking.py -q
PYTHONPATH=. uv run pytest tests/unittest/test_attempt_token_budget.py -q
```

The default pytest test path is the unit suite. End-to-end tests require provider credentials and external systems; health tests exercise the principal describe/review/improve flows. Docker's `test` stage mirrors the CI environment. Docusaurus docs have a separate Node build and URL/nav checks. These commands are guidance for developers; the analysis that produced this page did not run API-backed reviews or upstream test suites.

| Symptom/change area | Trace/check | Useful contract tests |
| --- | --- | --- |
| Unknown or unexpectedly disabled command | `command2class`, entrypoint filter, argument validation | [tests/unittest/test_command_descriptions.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_command_descriptions.py), [tests/unittest/test_cli_args_security.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_cli_args_security.py) |
| Wrong effective settings | Source order, env replay, nested-directory conflict, request copies | [tests/unittest/test_per_directory_settings.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_per_directory_settings.py), [tests/unittest/test_mosaico_isolation.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_mosaico_isolation.py) |
| Missing files or token overflow | Provider completeness, filters, rendered overhead, actual attempted model | [tests/unittest/test_diff_attempt_budget.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_diff_attempt_budget.py), [tests/unittest/test_attempt_token_budget.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_attempt_token_budget.py) |
| Bad YAML accepted or fallback not attempted | Tool validator and exception eligibility | [tests/unittest/test_pr_reviewer_fallback_validation.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_pr_reviewer_fallback_validation.py), [tests/unittest/test_pr_reviewer_prompt_contract.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_pr_reviewer_prompt_contract.py) |
| Review result weaker after chunking | Merge rule for each field and failed-chunk coverage | [tests/unittest/test_review_chunk_merge.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_review_chunk_merge.py), [tests/unittest/test_review_merge_field_shapes.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_review_merge_field_shapes.py) |
| Old findings wrongly resolved or canonical output replaced | Coverage, HEADs, state marker, verified authorship, publish result | [tests/unittest/test_review_finding_state.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_review_finding_state.py), [tests/unittest/test_review_persistent_comment_authorship.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_review_persistent_comment_authorship.py) |
| Incorrect/repeated suggestions | Reflection score, exact anchor, fingerprints, partial publish behavior | [tests/unittest/test_inline_comment_exact_line_match.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_inline_comment_exact_line_match.py), [tests/unittest/test_inline_comment_dedup.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_inline_comment_dedup.py), [tests/unittest/test_suggestion_chunk_recovery.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_suggestion_chunk_recovery.py) |
| Unexpected API-call count/cost | Chunk plan, reflection, handler retries, fallbacks, token-count calls | [tests/unittest/test_show_run_details.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_show_run_details.py), [tests/unittest/test_model_routing.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_model_routing.py) |
| Plain-diff output or A2A lifecycle failure | CLI option position, forced provider, artifact-before-terminal-status | [tests/unittest/test_cli_plain_diff_mode.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_cli_plain_diff_mode.py), [tests/unittest/test_mosaico_a2a_roundtrip.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_mosaico_a2a_roundtrip.py) |

A productive debugger path is: inspect ingress command → effective settings after `apply_repo_settings()` → normalized provider files → prepared diff/remaining-file list → rendered prompts and budget → raw response/validator → final publication result. Prompt/code logging can contain repository content; use configured logging controls when inspecting it.

Sources: [AGENTS.md](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/AGENTS.md), [pyproject.toml](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pyproject.toml), [.github/workflows/build-and-test.yaml](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/.github/workflows/build-and-test.yaml), [tests/health_test/main.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/health_test/main.py), [scripts/check_docs_urls.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/scripts/check_docs_urls.py).

## Design tradeoffs and limitations

- **Feature-specific orchestration offers flexibility, with repeated lifecycle logic.** Cleanup, failure tracking, parsing, and publication differ between tools; reuse helpers but inspect the actual tool path before assuming uniform behavior.
- **Provider neutrality depends on truthful capabilities.** Base interfaces make tools portable, but comment threading, labels, local artifacts, guarded writes, and line anchors differ by platform.
- **Bounded prompts trade completeness for cost/latency.** Compression, selected context, call caps, and partial results are explicit policies. Coverage annotations should accompany developer interpretation.
- **Multi-call features complicate retry cost.** `/improve` includes reflection and can involve chunk recovery; `/describe` can synthesize chunk summaries; `/review` can chunk. A blanket one-call assumption does not match all code paths.
- **Comment-based state avoids a separate review-state database but inherits API constraints.** Size limits, identity, edits, concurrent runs, and corrupt markers affect finding persistence. There is no basis here to claim globally serialized or exactly-once review publication.
- **Async orchestration is not a durable work system.** In-process background work and default in-memory A2A tasks need deployment-level choices for persistence/recovery requirements.
- **The source baseline matters.** Commands, adapters, schemas, and defaults evolve. Revisit linked implementation/tests when upgrading rather than treating this page as a timeless API contract.

These tradeoffs are architectural interpretations of the linked implementation. The primary contracts remain source, settings, and behavioral tests at the pinned commit.
