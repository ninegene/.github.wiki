# PR-Agent Architecture and Developer Guide

| Field | Value |
| --- | --- |
| Category | Documentation |
| Tags | pr-agent, architecture, github-app, code-review, llm, onboarding |
| Status | draft |
| Created by | AI Agent |
| Date created | 2026-10-04 |
| Last updated | 2026-10-04 |

[PR-Agent](https://github.com/The-PR-Agent/pr-agent) is an open-source bot that reads a pull request and uses a large language model (LLM) to write a PR description, a review guide with possible problems, and code suggestions. This page starts with plain-language explanations: who uses the bot, the key terms, how to set it up on GitHub, and what happens from opening a PR to merging it. It then covers the code architecture for developers. It describes the community open-source repository, which is separate from the commercial Qodo product.

**Source baseline:** commit [b1a98145e5a7bc560489b6f481a12511e88ce546](https://github.com/The-PR-Agent/pr-agent/commit/b1a98145e5a7bc560489b6f481a12511e88ce546), inspected on 2026-10-04. The package declares version **0.47.0** and Python **≥3.12** in [pyproject.toml](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pyproject.toml). All source links are pinned to that commit. This page is based on reading the code. It is not a benchmark, and not every git-provider and LLM combination was tested.

## Table of contents

- [How to read this page](#how-to-read-this-page)
- [Who uses PR-Agent](#who-uses-pr-agent)
- [Key terms](#key-terms)
- [PR-Agent in one picture](#pr-agent-in-one-picture)
- [Ways to run PR-Agent on GitHub](#ways-to-run-pr-agent-on-github)
- [Setting up the GitHub App](#setting-up-the-github-app)
  - [Setup flow for a personal account or an organization](#setup-flow-for-a-personal-account-or-an-organization)
  - [Personal account versus organization](#personal-account-versus-organization)
  - [Configuring the bot per repository or account](#configuring-the-bot-per-repository-or-account)
  - [Alternative: GitHub Action setup](#alternative-github-action-setup)
- [End-to-end flow: from opening a PR to merging it](#end-to-end-flow-from-opening-a-pr-to-merging-it)
  - [The full lifecycle as a sequence diagram](#the-full-lifecycle-as-a-sequence-diagram)
  - [What happens at each PR event](#what-happens-at-each-pr-event)
  - [The PR author's experience](#the-pr-authors-experience)
  - [The PR reviewer's experience](#the-pr-reviewers-experience)
- [How the bot generates review findings](#how-the-bot-generates-review-findings)
  - [What a finding contains](#what-a-finding-contains)
  - [What happens to findings after new commits](#what-happens-to-findings-after-new-commits)
  - [Why findings can be wrong or incomplete](#why-findings-can-be-wrong-or-incomplete)
- [Commands cheat sheet](#commands-cheat-sheet)
- [Developer deep dive](#developer-deep-dive)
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

## How to read this page

You don't need to read everything. Start with the part for your role:

| If you are… | Read |
| --- | --- |
| New to PR-Agent | [Who uses PR-Agent](#who-uses-pr-agent), [Key terms](#key-terms), [PR-Agent in one picture](#pr-agent-in-one-picture) |
| Setting the bot up | [Ways to run PR-Agent on GitHub](#ways-to-run-pr-agent-on-github), [Setting up the GitHub App](#setting-up-the-github-app) |
| Opening or reviewing PRs | [End-to-end flow](#end-to-end-flow-from-opening-a-pr-to-merging-it), [How the bot generates review findings](#how-the-bot-generates-review-findings), [Commands cheat sheet](#commands-cheat-sheet) |
| Changing PR-Agent's code | Everything above, then the [Developer deep dive](#developer-deep-dive) |

## Who uses PR-Agent

Five groups of people work with PR-Agent. Each needs a different level of detail.

| User group | Who they are | What they do with PR-Agent | Access they need |
| --- | --- | --- | --- |
| **Administrator** | A personal account owner, an organization owner, or a platform engineer acting for one | Chooses how to run the bot, creates and hosts the GitHub App (or adds the GitHub Action), stores the LLM API key and other secrets, chooses which repositories the bot can access, and pays for LLM usage | Owner of the GitHub account or organization; access to the server or cloud where the bot runs |
| **Repository maintainer** | A person with admin or write access to a repository; often the same person as the administrator in personal projects | Adjusts bot behavior for a repository with a `.pr_agent.toml` file, or for every repository in the account through the `pr-agent-settings` repository | Write access to the repository, or to `pr-agent-settings` |
| **PR author** | A developer who opens a pull request | Gets an automatic description, review guide, and code suggestions; fixes real problems; can ask the bot questions or rerun it with slash commands | Permission to open PRs in the repository |
| **PR reviewer** | A developer asked to review a PR | Uses the bot's output to decide where to look first, checks each finding, asks follow-up questions, and makes the final approve or request-changes decision | Permission to review and comment on PRs |
| **PR-Agent developer** | A person who maintains or extends the `pr-agent` codebase | Adds commands, git providers, prompts, or model support; runs tests; debugs wrong output | A clone of the `pr-agent` repository and a Python 3.12+ environment |

> **The bot never approves or merges a PR.** It posts comments, edits the PR description, and adds labels. A person always decides whether the code is merged.

## Key terms

| Term | Meaning in this page |
| --- | --- |
| **Pull request (PR)** | A request to merge one branch (the *source* or *head* branch) into another (the *target* or *base* branch, for example `main`). |
| **Diff / patch** | The list of lines added and removed by the PR. PR-Agent sends the diff, not the whole repository, to the LLM. |
| **Hunk** | One continuous block of changed lines inside a diff, with a few unchanged lines around it for context. |
| **HEAD SHA** | The commit ID of the newest commit on the PR branch. PR-Agent compares HEAD SHAs to tell whether new code was pushed since its last review. |
| **LLM (large language model)** | The AI model that writes the review text, for example a GPT, Claude, or Gemini model. PR-Agent calls it through an API using the [LiteLLM](https://github.com/BerriAI/litellm) library. |
| **Prompt** | The instructions plus PR data sent to the LLM. Prompt templates are TOML files under `pr_agent/settings/`. |
| **Token / context window** | LLMs measure text in *tokens* (pieces of words). The *context window* is the most tokens a model can read in one request. A large PR may not fit and must be shortened or split. |
| **Chunk** | One piece of a large diff. Large PRs can be split into several chunks, with one LLM call per chunk. |
| **Fallback model** | A second model the bot tries if the main model fails or times out. |
| **Tool / command** | One feature of the bot, started with a *slash command* such as `/review`, `/describe`, `/improve`, or `/ask`. Each command maps to a Python class in `pr_agent/tools/`. |
| **Finding** | One possible problem reported by `/review` (shown under *Key issues to review*), such as a possible bug, security issue, or performance problem, linked to a file and line range. |
| **Code suggestion** | A concrete code change proposed by `/improve`. A *committable* suggestion can be applied with GitHub's "Commit suggestion" button. |
| **Persistent comment** | A bot comment that is edited in place on each rerun, instead of a new comment every time. The review comment titled *PR Reviewer Guide* is persistent by default. |
| **Inline comment** | A comment attached to a specific line in the PR's *Files changed* tab. |
| **Webhook** | An HTTP request GitHub sends to a server when something happens, such as a PR being opened or a comment being posted. The request is signed with a shared *webhook secret* so the server can confirm it came from GitHub. |
| **GitHub App** | A GitHub integration with its own identity (a bot account such as `my-pr-agent[bot]`), its own permissions, and a webhook URL. It is *installed* on a personal account or an organization. |
| **Installation** | Adding a GitHub App to an account or organization, and choosing *all repositories* or *only select repositories*. |
| **GitHub Action** | A workflow job that runs on GitHub's servers when an event happens in one repository. PR-Agent can run this way without hosting a server. |
| **Git provider** | PR-Agent's adapter for one hosting platform (GitHub, GitLab, Bitbucket, Azure DevOps, Gitea, and others). Tools call the adapter instead of calling the platform API directly. |
| **`.pr_agent.toml`** | A configuration file in a repository's default branch that changes the bot's settings for that repository. |
| **`pr-agent-settings` repository** | An optional repository named exactly `pr-agent-settings` under the same owner (`<owner>/pr-agent-settings`) whose `.pr_agent.toml` applies to every repository of that owner. |
| **Incremental review** | A review of only the commits added since the last review (`/review -i`). |
| **Reflection** | A second LLM call made by `/improve` that scores and checks the suggestions from the first call. |

## PR-Agent in one picture

```mermaid
flowchart LR
    Author["PR author<br/>opens or updates a PR"] --> GitHub[(GitHub)]
    Reviewer["PR reviewer<br/>reads output, types /commands"] --> GitHub
    GitHub -- "webhook event" --> Bot["PR-Agent<br/>GitHub App server or Action"]
    Bot -- "read PR, diff, settings" --> GitHub
    Bot -- "prompt with diff" --> LLM["LLM API<br/>OpenAI, Anthropic, Gemini, ..."]
    LLM -- "structured answer" --> Bot
    Bot -- "description, review guide,<br/>suggestions, labels" --> GitHub
    Admin["Administrator<br/>hosts bot, stores API keys"] -.-> Bot
    Maintainer["Repository maintainer<br/>.pr_agent.toml"] -.-> GitHub
```

1. Something happens on a PR (it is opened, a commit is pushed, or someone posts `/review`).
2. GitHub notifies PR-Agent.
3. PR-Agent reads the PR title, description, changed files, and configuration from GitHub.
4. It builds a prompt that fits within the model's size limit and sends it to the LLM.
5. It checks the LLM's answer, formats it as Markdown, and posts it back to the PR.

## Ways to run PR-Agent on GitHub

| Option | How it works | Best for | You must provide |
| --- | --- | --- | --- |
| **GitHub App (self-hosted)** | You create a GitHub App and run the PR-Agent server (a Docker container) somewhere reachable from the internet. GitHub sends webhooks to it. | Organizations, or anyone who wants one bot identity across many repositories | A server or container platform, the App private key, the webhook secret, and an LLM API key |
| **GitHub Action** | A workflow file in each repository runs PR-Agent on GitHub-hosted runners for each PR event. | Personal projects or a few repositories; no server to maintain | A workflow file and an LLM API key stored as a repository or organization secret |
| **CLI** | A developer runs `pr-agent --pr_url <url> review` on their own machine. | Trying the bot out, or developing PR-Agent itself | A GitHub token and an LLM API key in the local environment |

The rest of this page focuses on the **GitHub App**, because it has the most moving parts. The PR lifecycle is almost the same for the Action. The differences are listed in [Alternative: GitHub Action setup](#alternative-github-action-setup).

## Setting up the GitHub App

Sources: [docs/docs/installation/github.md](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/docs/docs/installation/github.md), [pr_agent/servers/github_app.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/servers/github_app.py), [docker/Dockerfile](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/docker/Dockerfile).

### Setup flow for a personal account or an organization

The administrator does all these steps. The only difference between a personal account and an organization is *where the App is created* and *who may install it*.

```mermaid
flowchart TD
    Start([Administrator wants PR-Agent on GitHub]) --> Q1{"Owner of the<br/>repositories?"}
    Q1 -- "Personal account" --> P1["Settings → Developer settings<br/>→ GitHub Apps → New GitHub App"]
    Q1 -- "Organization" --> O1["Organization settings → Developer settings<br/>→ GitHub Apps → New GitHub App<br/>(organization owner or app manager)"]
    P1 --> Perm
    O1 --> Perm
    Perm["Set permissions:<br/>Pull requests R/W, Issues R/W,<br/>Contents read, Metadata read<br/>Subscribe to events:<br/>Pull request, Issue comment,<br/>Pull request review, Pull request review comment"]
    Perm --> Secret["Generate a webhook secret<br/>and a private key, note the App ID"]
    Secret --> Build["Build the Docker image:<br/>docker build --target github_app -f docker/Dockerfile ."]
    Build --> Host["Run the container on a server, container platform,<br/>or serverless function with:<br/>App ID, private key, webhook secret,<br/>LLM API key, deployment_type = app"]
    Host --> Url["In the App settings, set the Webhook URL to<br/>https://YOUR-HOST/api/v1/github_webhooks<br/>and paste the webhook secret"]
    Url --> Install{"Install the App on"}
    Install -- "Personal account" --> PI["Install App → your account<br/>→ All or selected repositories"]
    Install -- "Organization" --> OI["Install App → the organization<br/>→ All or selected repositories"]
    PI --> Cfg
    OI --> Cfg
    Cfg["Optional: create OWNER/pr-agent-settings<br/>with a .pr_agent.toml for shared defaults,<br/>and include it in the installation"]
    Cfg --> Test["Open a test PR and check that the bot posts<br/>a description, a PR Reviewer Guide, and suggestions"]
    Test --> Done([Ready for PR authors and reviewers])
```

Step details:

1. **Create the App.** For a personal account, use *Settings → Developer settings → GitHub Apps*. For an organization, use the organization's *Settings → Developer settings → GitHub Apps*. Creating it under the organization means the App keeps working if the person who created it leaves.
2. **Permissions and events.** Grant *Pull requests: Read & write*, *Issues: Read & write* (PR conversation comments use the Issues API), *Contents: Read-only*, and *Metadata: Read-only*. Subscribe to *Pull request*, *Issue comment*, *Pull request review*, and *Pull request review comment*. Grant *Contents: Read & write* only if you enable features that need it, such as `pr_questions.resolve_threads` or writing changelog files.
3. **Secrets.** Generate a random webhook secret. The server rejects every webhook with HTTP 403 when `github.webhook_secret` is missing or the signature does not match. Download the App's private key and note its App ID.
4. **Build and host.** Build the `github_app` Docker target. Provide secrets at runtime through environment variables (for example `OPENAI.KEY`, `GITHUB.APP_ID`, `GITHUB.PRIVATE_KEY`, `GITHUB.WEBHOOK_SECRET`, `GITHUB.DEPLOYMENT_TYPE=app`) or a mounted `.secrets.toml`. Never bake secrets into the image. For local testing, a webhook forwarder such as smee.io can send events to your laptop.
5. **Webhook URL.** Point the App at `https://<your-host>/api/v1/github_webhooks`, the route defined in [github_app.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/servers/github_app.py#L56).
6. **Install.** On the App's *Install App* tab, choose the account or organization, then choose *All repositories* or *Only select repositories*.
7. **Verify.** Open a small test PR. Within a minute or two, the bot should update the description and post its review and suggestions.

> **Cost and abuse warning for administrators.** The default identity provider treats every GitHub user as eligible ([default_identity_provider.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/identity_providers/default_identity_provider.py)). On a public repository, anyone who can comment can trigger LLM calls that you pay for. Use spending limits on the LLM account, limit the installation to selected repositories, and consider the `ignore_*` settings.

### Personal account versus organization

| Topic | Personal account | Organization |
| --- | --- | --- |
| Who creates the App | The account owner | An organization owner (or a member granted the *GitHub App manager* role) |
| Who can install it | The account owner, on their own repositories | Organization owners. Members can request installation; an owner must approve |
| App visibility | A *private* App can be installed only on the account that owns it. To install the same App on another account, make it *public* | Usually private to the organization, which is the safest choice |
| Shared configuration repository | `<your-username>/pr-agent-settings` | `<org-name>/pr-agent-settings` |
| Bot comments appear as | `<app-name>[bot]` | `<app-name>[bot]` |
| Typical hosting | A small container, VM, or serverless function | A shared container platform with monitoring, secret management, and enough workers for many repositories |

### Configuring the bot per repository or account

Settings are merged in layers. A later layer overrides an earlier one, within security limits. Some settings, such as output destinations and local skill paths, can only be set by the administrator on the host.

```mermaid
flowchart LR
    A["Built-in defaults<br/>configuration.toml"] --> B["Host settings and secrets<br/>set by the administrator"]
    B --> C["OWNER/pr-agent-settings<br/>.pr_agent.toml"]
    C --> D["Repository .pr_agent.toml<br/>on the default branch"]
    D --> E["Command arguments, for example<br/>/review --pr_reviewer.num_max_findings=5"]
```

A small repository `.pr_agent.toml` example:

```toml
[pr_reviewer]
num_max_findings = 5
extra_instructions = "Focus on error handling and SQL injection."
inline_key_issues = true          # also post each finding as an inline comment

[pr_code_suggestions]
suggestions_score_threshold = 6   # hide low-confidence suggestions

[github_app]
handle_push_trigger = true        # re-run review when new commits are pushed
```

Useful defaults to know, from [configuration.toml](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/settings/configuration.toml):

| Setting | Default | Effect |
| --- | --- | --- |
| `github_app.handle_pr_actions` | `opened`, `reopened`, `ready_for_review` | PR events that start the automatic commands |
| `github_app.pr_commands` | `/describe`, `/review`, `/improve` | Automatic commands; the defaults live in [servers/utils.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/servers/utils.py#L19) |
| `github_app.feedback_on_draft_pr` | `false` | Draft PRs are skipped until marked *Ready for review* |
| `github_app.handle_push_trigger` | `false` | New commits do **not** re-run the bot unless enabled |
| `github_app.push_commands` | `/describe`, `/review` | Commands run on new commits when the push trigger is on |
| `github_app.review_commands` | empty | Commands run when a human submits a *changes requested* review |
| `config.ignore_pr_title` | `^\[Auto\]`, `^Auto` | PR titles that the bot ignores; see also `ignore_pr_authors`, `ignore_pr_labels`, and branch filters |
| `pr_reviewer.num_max_findings` | `3` | Maximum findings per review |
| `pr_reviewer.persistent_comment` | `true` | Update one review comment instead of posting new ones |

### Alternative: GitHub Action setup

With the Action, there is no App or server. The administrator or repository maintainer:

1. Adds the LLM API key as a repository secret (or an organization secret shared with selected repositories).
2. Adds `.github/workflows/pr_agent.yml` that triggers on `pull_request` and `issue_comment`, uses `the-pr-agent/pr-agent@main`, and passes the key plus the built-in `GITHUB_TOKEN`.
3. Merges the workflow to the default branch.

Differences from the App: comments appear as `github-actions[bot]`; each repository needs its own workflow file; the job runs on GitHub's runners, so there is nothing to host. Pull requests from forks do not receive secrets under the plain `pull_request` event. Read the security notes in the [installation guide](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/docs/docs/installation/github.md) before switching to `pull_request_target`. The Action's code path is [github_action_runner.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/servers/github_action_runner.py).

## End-to-end flow: from opening a PR to merging it

This section follows one PR through its life on a repository where the GitHub App is installed with default settings. The cast is the **PR author**, one or more **PR reviewers**, **GitHub**, the **PR-Agent server**, and the **LLM API**.

### The full lifecycle as a sequence diagram

```mermaid
sequenceDiagram
    autonumber
    actor Author as PR author
    actor Reviewer as PR reviewer
    participant GH as GitHub
    participant Bot as PR-Agent server
    participant LLM as LLM API

    Author->>GH: Push branch and open PR (not draft)
    GH->>Bot: Webhook pull_request "opened" (signed)
    Bot->>Bot: Verify signature, reply HTTP 200 right away
    Bot->>Bot: Skip bots, ignored titles, branches, labels, authors
    Bot->>GH: Read .pr_agent.toml (repo and pr-agent-settings)
    Bot->>GH: Read PR metadata and changed files
    Bot->>LLM: /describe prompt
    LLM-->>Bot: Title, type, summary, file walkthrough
    Bot->>GH: Update PR description and labels
    Bot->>LLM: /review prompt
    LLM-->>Bot: Effort, tests, security, key issues (findings)
    Bot->>GH: Post or update "PR Reviewer Guide" comment
    Bot->>LLM: /improve prompt, then reflection prompt
    LLM-->>Bot: Scored code suggestions
    Bot->>GH: Post code suggestions comment

    Reviewer->>GH: Read description, guide, and suggestions
    Reviewer->>GH: Comment "/ask Is this cache thread-safe?"
    GH->>Bot: Webhook issue_comment "created"
    Bot->>GH: Add 👀 reaction to the comment
    Bot->>LLM: Question with PR diff
    LLM-->>Bot: Answer
    Bot->>GH: Post answer comment
    Reviewer->>GH: Submit review "Request changes"

    Author->>GH: Push fix commits
    GH->>Bot: Webhook pull_request "synchronize"
    alt github_app.handle_push_trigger = true
        Bot->>LLM: Re-run push_commands (/describe, /review)
        Bot->>GH: Update the same review comment, fixed findings become resolved
    else default (false)
        Bot->>Bot: Ignore the event
        Author->>GH: Optionally comment "/review" to re-run by hand
    end

    Reviewer->>GH: Approve
    Author->>GH: Merge the PR (or close it without merging)
    GH->>Bot: Webhook pull_request "closed"
    Bot->>Bot: If merged, log PR statistics. Nothing is posted
```

### What happens at each PR event

| PR event (GitHub webhook) | Who causes it | What PR-Agent does by default | Code |
| --- | --- | --- | --- |
| PR opened as **draft** | Author | Nothing (`feedback_on_draft_pr = false`) | [`_perform_auto_commands_github`](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/servers/github_app.py#L474) |
| PR **opened**, **reopened**, or marked **ready for review** | Author | Runs `/describe`, `/review`, `/improve` one after another | [`handle_new_pr_opened`](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/servers/github_app.py#L174) |
| Comment starting with `/` (for example `/review`, `/ask ...`, `/improve`) | Author or reviewer | Adds 👀, runs that command, and posts the result | [`handle_comments_on_pr`](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/servers/github_app.py#L121) |
| `/ask` on a code line in *Files changed* | Reviewer | Answers about those specific lines in the same thread | Same handler, line-comment branch |
| New commits pushed (**synchronize**) | Author | Nothing, unless `handle_push_trigger = true`; then runs `push_commands` | [`handle_push_trigger_for_new_commits`](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/servers/github_app.py#L291) |
| Review submitted with **changes requested** | Reviewer | Nothing, unless `review_commands` is set | [`handle_pull_request_review_submitted`](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/servers/github_app.py#L243) |
| PR **closed** and **merged** | Author or maintainer | Logs statistics for analytics; posts nothing | [`handle_closed_pr`](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/servers/github_app.py#L329) |
| PR **closed** without merging | Author or maintainer | Nothing | Same function |

All events go through [`_dispatch_request`](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/servers/github_app.py#L380), which first drops events from other bots and PRs matched by the `ignore_*` settings.

> **Important:** GitHub gets its HTTP 200 reply *before* the review runs. The work happens in a background task inside the server process. If the server restarts mid-review, that review is lost and nobody is told. Re-run it with a `/review` comment.

### The PR author's experience

1. **Open the PR** as ready for review. Use a draft while the work is unfinished, so the bot doesn't spend tokens on it.
2. **Read the generated description.** `/describe` rewrites the PR title and body with a summary, a change type, and a per-file walkthrough. Edit it if anything is wrong; it's your PR.
3. **Read the PR Reviewer Guide.** It shows estimated review effort (1–5), whether tests were added, security concerns, and up to three *key issues to review*. Each key issue links to a file and lines.
4. **Act on each finding.** Fix real problems. If a finding is wrong, reply in the PR to explain, so human reviewers don't spend time on it.
5. **Use the code suggestions.** Apply the useful ones, by hand or with *Commit suggestion* when they are committable.
6. **Push fixes.** If the push trigger is off (the default), comment `/review` to get an updated review. The existing guide comment is updated in place.
7. **Respond to human reviewers** as usual. The bot's output is input to the review, not a replacement for it.

### The PR reviewer's experience

1. **Start with the description and the PR Reviewer Guide** to understand what changed and where the risk is.
2. **Check every finding against the code.** Findings are LLM guesses about the diff. They can be false positives, and real problems can be missing.
3. **Ask the bot about anything unclear.** Use `/ask <question>` for the whole PR, or `/ask` on a line in *Files changed* for one spot.
4. **Look beyond the diff.** The bot only sees the changed hunks plus a little surrounding context, the PR text, and configured instructions. It doesn't run the code or the tests, and it misses most cross-file effects.
5. **Make the decision.** Approve, comment, or request changes in GitHub as usual. Only humans approve and merge.

## How the bot generates review findings

This is what `/review` does internally, simplified. The code is in [pr_reviewer.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/tools/pr_reviewer.py), and the prompt is in [pr_reviewer_prompts.toml](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/settings/pr_reviewer_prompts.toml).

```mermaid
flowchart TD
    A["1. Load settings<br/>defaults + pr-agent-settings + .pr_agent.toml + command args"] --> B
    B["2. Collect PR context from GitHub<br/>title, description, branch, commit messages,<br/>changed files, linked tickets"] --> C
    C["3. Build the diff<br/>add surrounding lines, add line numbers,<br/>skip ignored or generated files"] --> D{"4. Fits the model's<br/>token budget?"}
    D -- Yes --> E["Use the full diff"]
    D -- No --> F["Compress the diff, or split it<br/>into chunks if chunking is enabled"]
    E --> G
    F --> G
    G["5. Render the prompt<br/>system instructions + schema + PR data<br/>+ repository instructions + previous findings"] --> H
    H["6. Call the LLM<br/>retry, then try fallback models on failure"] --> I
    I["7. Parse and validate the YAML answer<br/>bad shape → try the next model"] --> J
    J["8. Merge chunk results<br/>union of findings, most cautious verdicts"] --> K
    K["9. Compare with stored finding state<br/>new / still active / resolved"] --> L
    L["10. Publish<br/>update the PR Reviewer Guide comment,<br/>optional inline comments, effort and security labels"]
```

In plain words:

- The LLM gets a **structured form to fill in**. The prompt describes a schema with fields such as `estimated_effort_to_review_[1-5]`, `relevant_tests`, `security_concerns`, and `key_issues_to_review`. The model answers in YAML, and the bot rejects answers that don't match the schema.
- The prompt tells the model to report only issues it is **confident about**, each with a **realistic trigger scenario**, and allows an empty list. The limit is `num_max_findings` (3 by default).
- **Previous findings** from earlier reviews are added to the prompt (`max_previous_findings_chars`), so the model can keep the same wording instead of raising the same issue in new words.
- For a **large PR**, the diff may be shortened or split. The comment footer reports coverage, so a reviewer can see which files the model did not read.

### What a finding contains

Each item under *Key issues to review* follows the `KeyIssuesComponentLink` schema in the prompt:

| Field | Meaning | Example |
| --- | --- | --- |
| `relevant_file` | Path of the file | `app/cache.py` |
| `issue_header` | A one- or two-word title | `Possible Bug` |
| `issue_content` | What is wrong, why it matters, and what triggers it | "Two requests can write the cache key at the same time…" |
| `start_line`, `end_line` | Line range in the new version of the file; rendered as a link to those lines | `42`–`57` |

Besides the key issues, the guide contains PR-level fields: review effort, tests, security concerns, and, when enabled, ticket compliance, risk level, and merge recommendation.

### What happens to findings after new commits

With `persistent_finding_state = true` (the default), the bot saves its findings in a hidden marker inside the review comment and compares them on the next full review ([review_finding_state.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/review_finding_state.py)):

| Situation on the next review | Result |
| --- | --- |
| The same issue is reported again | Stays **active** |
| The issue is gone, the review covered the whole PR, and HEAD SHA changed | Becomes **resolved** |
| A resolved issue appears again | Becomes **active** again |
| The review was partial, failed, incremental (`-i`), or ran on the same HEAD SHA | Nothing is resolved; the bot can't be sure |

### Why findings can be wrong or incomplete

- The model sees **only the diff and selected context**, not the whole program, so it can miss effects in other files.
- Large PRs may be **compressed or partly skipped**. Read the coverage footer.
- LLMs can **hallucinate**: they may report problems that don't exist or point at the wrong lines.
- The output depends on the **model**, the **prompt**, and the **settings**, so two runs can differ.

Treat findings as hints that tell you where to look, not as verdicts.

## Commands cheat sheet

Type these as a PR comment. The comment must start with `/`. Settings can be overridden after the command, for example `/review --pr_reviewer.num_max_findings=5`.

| Command | What it does | Typical user |
| --- | --- | --- |
| `/describe` | Writes or updates the PR title, type, summary, and file walkthrough | Author |
| `/review` | Posts or updates the PR Reviewer Guide with findings | Author, reviewer |
| `/review -i` | Reviews only the commits added since the last review | Author, reviewer |
| `/improve` | Posts scored code suggestions | Author |
| `/ask <question>` | Answers a question about the whole PR | Reviewer |
| `/ask <question>` on a line | Answers about the selected lines | Reviewer |
| `/add_docs` | Suggests docstrings or comments for changed code | Author |
| `/update_changelog` | Proposes a changelog entry | Author, maintainer |
| `/generate_labels` | Suggests labels for the PR | Maintainer |
| `/config` | Shows the effective configuration | Maintainer |
| `/help` | Lists the commands, or answers questions about PR-Agent | Anyone |

## Developer deep dive

The rest of this page is for **PR-Agent developers**. It explains how the code is organized and why. Each section starts with a short summary. Read the [Key terms](#key-terms) first if a word is unfamiliar.

### Architecture at a glance

**In short:** A command arrives from an entrypoint, is dispatched to one tool class, and that tool talks to GitHub through a provider adapter and to the LLM through an AI handler.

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

### Codebase map and reading order

**In short:** This table shows which folder owns which job, and what order to read the code in.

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

### Entrypoints and request lifecycle

**In short:** Every entrypoint (webhook, Action, CLI, A2A) ends up calling `PRAgent.handle_request()`, which loads settings, checks the command, and runs the matching tool.

#### Common command dispatch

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

#### GitHub webhook example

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
    Web->>Cfg: Deep-copy settings, set installation and provider cache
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

#### Other entrypoints

- **CLI:** `pr-agent` resolves to the console script declared in `pyproject.toml`. The CLI creates a settings scope and clears target-derived caches. Hosted PR commands publish through the selected provider.
- **GitHub Action:** reads CI event/environment data, sets up authentication and settings, then dispatches automatic or comment commands. Its policy can fail the workflow on recorded tool errors.
- **Other webhooks:** GitLab, Bitbucket, Bitbucket Server, Azure DevOps, and Gitea have separate event/authentication code. GitHub's exact event filters and signature mechanism should not be assumed to apply to them.
- **Polling/Lambda:** dedicated modules support GitHub polling and GitHub/GitLab Lambda entrypoints.
- **Mosaico A2A:** a Starlette app exposes an agent card, JSON-RPC routes, and health checking. The executor resolves conversational input into commands/targets, deep-copies settings, emits an artifact, then completes or fails the task. It can route hosted URLs or unified-diff input through a registered `mosaico_diff` provider. The default task store is in memory.

Sources: [pr_agent/cli.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/cli.py), [pyproject.toml](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pyproject.toml), [pr_agent/servers](https://github.com/The-PR-Agent/pr-agent/tree/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/servers), [pr_agent/mosaico/server.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/mosaico/server.py), [pr_agent/mosaico/executor.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/mosaico/executor.py), [pr_agent/mosaico/dispatch.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/mosaico/dispatch.py), [pr_agent/mosaico/diff_provider.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/mosaico/diff_provider.py).

### Configuration and request isolation

**In short:** Settings come from several layers. Each request gets its own copy so concurrent PRs can't change each other's settings.

`config_loader.py` constructs module-level Dynaconf `global_settings` from defaults, prompt files, ignore/language data, and optional secret files. A custom loader merges fields across files; list values replace rather than append. Environment loading follows file loading. Automatic `.env` loading is disabled. Local `[tool.pr-agent]` settings in the discovered repository's `pyproject.toml` are also loaded.

Despite its `use_context` parameter, the baseline `get_settings()` implementation always first tries `starlette_context.context["settings"]` and falls back to globals. Do not assume `get_settings(use_context=False)` bypasses the request scope.

#### Effective settings order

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

#### Monorepo configuration is request-wide

When enabled, per-directory settings are discovered from ancestors of changed files. More specific directories are applied later. Equal-depth directories sort by path; the lexicographically last sibling wins conflicting keys, with a warning. **The resulting settings apply to the entire PR**, rather than giving each changed file a separate configuration. Fetch counts and retained config bytes are capped. Original nested-layer values are restored before the next application.

#### Trust boundaries

`config_security.py` distinguishes host-only settings, allowed repository settings, argument restrictions, and a tighter per-directory allowlist. Examples: output sinks and prompt fragments remain host-controlled; local skill paths cannot be supplied by reviewed repositories; sibling repository allowlists remain host-controlled; commenters cannot choose repository-context file targets. Nested files cannot increase selected call-count/budget controls or enable selected bot-side writes. `custom_merge_loader.py` rejects dangerous loader/include directives and handles bounded TOML input.

Settings copies and request-local caches are necessary because tools mutate Dynaconf and maintain provider/context state. CLI, webhook middleware, and A2A each establish scopes. An integration calling internals directly must preserve this isolation, rather than sharing a mutable settings object between concurrent requests.

Sources: [pr_agent/config_loader.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/config_loader.py), [pr_agent/custom_merge_loader.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/custom_merge_loader.py), [pr_agent/config_security.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/config_security.py), [pr_agent/git_providers/utils.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/git_providers/utils.py), [pr_agent/algo/cli_args.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/cli_args.py), [tests/unittest/test_per_directory_settings.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_per_directory_settings.py), [tests/unittest/test_apply_repo_settings_security.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_apply_repo_settings_security.py).

### Git provider abstraction and data contracts

**In short:** Tools never call the GitHub API directly; they use a `GitProvider` object that turns any platform's PR into the same Python data shapes.

The lazy registry in `git_providers/__init__.py` selects providers from `config.git_provider` and imports only the chosen adapter. Built-ins include GitHub, GitLab, Bitbucket cloud/server, Azure DevOps, CodeCommit, local Git, Gerrit, Gitea, and plain diff. `register_git_provider()` supports external adapters and rejects replacing an existing provider ID with a different class. `get_git_provider_with_context()` caches an instance by target URL in a request scope.

`GitProvider` supplies the interface plus shared publication and capability behavior. Its surface includes:

- Metadata: title/body, user-authored description, language, branch, commits, HEAD SHA, tickets.
- Input: file lists, normalized diffs, repository settings and selected repository files.
- Output: comments, persistent comments, inline comments/suggestions, descriptions, labels, and optional guarded file updates.
- Capabilities: `is_supported("feature")` plus specific methods such as `supports_review_finding_state()`, `supports_thread_resolution()`, and artifact-publication support.

Capability checks select appropriate behavior. Provider registration does not imply every feature is available. Base methods may be unsupported, stubbed, or have a safe fallback; inspect the actual adapter override before relying on it.

#### Normalized diff object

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

#### Plain-diff and local Git modes

`PlainDiffGitProvider` parses supplied unified diffs and can enrich file content only under a detected Git root, rejecting absolute/traversal paths. Without a Git root it works from patch input alone. CLI `--output` writes supported Markdown results; `--json-output` is restricted to plain-diff review commands. These options must precede the command. Plain-diff provider selection is retained even if extra configuration tries to select a hosted provider, and publication is forced on to deliver local output. `LocalGitProvider` is a separate checkout-oriented adapter.

Sources: [pr_agent/git_providers/__init__.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/git_providers/__init__.py), [pr_agent/git_providers/git_provider.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/git_providers/git_provider.py), [pr_agent/git_providers/diff_parsing.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/git_providers/diff_parsing.py), [pr_agent/git_providers/plain_diff_provider.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/git_providers/plain_diff_provider.py), [pr_agent/git_providers/local_git_provider.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/git_providers/local_git_provider.py), [tests/unittest/test_git_provider_code_suggestions.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_git_provider_code_suggestions.py), [tests/unittest/test_plain_diff_provider.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_plain_diff_provider.py).

### Diff processing and token budgets

**In short:** The diff is expanded with context, measured in tokens, and shortened or split so the prompt fits the model's context window.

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

#### Budget calculations

Conceptually, available diff capacity is **context window − output reserve − fixed prompt**, additionally constrained by a configured input limit. `AttemptTokenBudget` binds the tokenizer and capacity to the actual attempted model and can account for handler-specific output/reasoning reserves. It also validates normalized rendered prompts, so overhead beyond the diff matters.

`TokenHandler` uses `tiktoken`, with fallback encodings and optional provider-native counting through LiteLLM. Accurate counting can require an API call; failures or local-only estimates fall back to configurable estimation factors. This means budgeting itself can involve external I/O. Fallback attempts use their own tokenizer/context limits, rather than assuming the primary model's budget applies.

#### Large-PR policy differs by feature

| Feature | Reduction strategy | Relevant settings |
| --- | --- | --- |
| `/review` | Optional chunked review; merge findings and conservative verdicts | `pr_reviewer.enable_large_pr_chunking`, `max_number_of_calls` |
| `/describe` | File-level chunk summaries followed by description synthesis when needed | `pr_description.enable_large_pr_handling`, `max_ai_calls`, `async_ai_calls` |
| `/improve` | Chunked suggestion generation, reflection, failed-chunk recovery, filtering | `pr_code_suggestions.max_number_of_calls`, `parallel_calls`, `decouple_hunks` |

Always inspect remaining-file lists, failed-chunk counts, and coverage footers. A syntactically valid answer is not proof the entire PR fit the prompt.

Sources: [pr_agent/algo/pr_processing.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/pr_processing.py), [pr_agent/algo/git_patch_processing.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/git_patch_processing.py), [pr_agent/algo/token_handler.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/token_handler.py), [pr_agent/algo/token_budget.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/token_budget.py), [pr_agent/algo/language_handler.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/language_handler.py), [pr_agent/algo/file_filter.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/file_filter.py), [tests/unittest/test_diff_attempt_budget.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_diff_attempt_budget.py).

### Prompts, context, and model execution

**In short:** Templates are filled with PR data and extra context, sent through LiteLLM, and retried on the same model or fallback models if a call fails.

#### Prompt construction

Tools assemble variables such as title, branch, language, description, commit messages, diff, questions, tickets, and instructions. System/user templates live in TOML files loaded by `config_loader.py`. Jinja uses a sandboxed environment with `StrictUndefined`; optional values should be explicitly supplied and optional sections guarded. Token counting and the actual rendered request must remain synchronized. `prompt_fragments.py` renders shared diff-format instructions from host-controlled fragments.

Model responses are generally parsed text/YAML, not universally enforced API-level JSON schemas. `output_models.py` supplies typed contracts, while tool-specific parsing and validation remain essential. Update templates, variables, validators, renderers, and tests together when changing fields.

#### Four distinct context sources

| Source | Builder | Design |
| --- | --- | --- |
| Repository instructions | `build_repo_context()` | Selected repository files, bounded line rendering, revision-aware caching; optional allowlisted sibling reads |
| Host-installed skills | `get_skills_context()` | Discover/parse `SKILL.md` and supporting resources, format under a token cap, cache by effective settings/model within request |
| Linked tickets | `extract_and_cache_pr_tickets()` and fitting helpers | Extract provider-supported references, fetch/cache ticket content, fit it into each model attempt |
| CI artifacts | `inject_artifact_context()` | Read bounded allowed local artifact content, append to selected tool instructions, reapply after repo/argument settings |

Skills are prompt content here; loading a skill is not executing its scripts. Repository context defaults to configured branch behavior and caches by resolved revision. Builds that can fetch sibling-repository content bypass the single-repository revision cache, because sibling state changes independently; failed fetches are not cached as successful empty content.

Sources: [pr_agent/algo/repo_context.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/repo_context.py), [pr_agent/algo/skills_loader.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/skills_loader.py), [pr_agent/tools/ticket_pr_compliance_check.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/tools/ticket_pr_compliance_check.py), [pr_agent/algo/artifacts.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/artifacts.py), [pr_agent/algo/prompt_fragments.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/prompt_fragments.py), [pr_agent/algo/output_models.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/output_models.py).

#### AI handler and retry hierarchy

`BaseAiHandler` defines the completion interface. The dispatcher injects a factory, allowing alternate or test handlers. The default `LiteLLMAIHandler` normalizes model names, provider credentials/endpoints, reasoning parameters, output limits, streaming behavior, cache-related options, and response metadata before calling LiteLLM `acompletion`. Cloud authentication logic has dedicated helpers.

There are separate retry layers:

1. The handler's Tenacity policy can retry the same model; timeout and length behavior are configurable.
2. `retry_with_fallback_models()` tries the primary then configured fallbacks with deployment IDs. Only API errors, timeouts, and `FallbackEligibleError` advance the chain; programming/configuration errors outside these classes propagate.
3. Feature-specific chunk recovery can retry failed work while retaining successful chunks.

`model_routing.py` optionally picks a cheaper **regular-tier** primary based on ordered rules over changed-file and hunk counts. The first matching rule wins; weak/reasoning requests are not rerouted by this function, and configured fallbacks follow the selected primary. Deployment IDs must remain consistent with Azure routing.

Sources: [pr_agent/algo/ai_handlers/base_ai_handler.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/ai_handlers/base_ai_handler.py), [pr_agent/algo/ai_handlers/litellm_ai_handler.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/ai_handlers/litellm_ai_handler.py), [pr_agent/algo/ai_handlers/litellm_helpers.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/ai_handlers/litellm_helpers.py), [pr_agent/algo/ai_handlers/cloud_auth.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/ai_handlers/cloud_auth.py), [pr_agent/algo/model_routing.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/model_routing.py), [pr_agent/algo/pr_processing.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/pr_processing.py).

### Review internals

**In short:** `/review` asks the model to fill a review schema, merges chunk results without another LLM call, and tracks findings across runs.

`PRReviewer` handles `review`, `review_pr`, `auto_review`, and `answer`. Its constructor gathers provider/PR context, review settings, skills/repository context, prompt variables, and incremental/previous-finding state. `run()` gates empty/incremental input, fetches tickets, creates optional progress output, obtains validated predictions, prepares Markdown, and publishes according to configured/provider behavior.

#### Prediction and chunk merge

`_prepare_prediction(model)` resets attempt-owned output, fits context for that model, and obtains a numbered diff. If chunking is enabled and the full coverage does not fit, `_prepare_chunked_prediction()` builds a bounded plan. Completed chunks are cached during the run; fallback attempts resize pending work and can include newly reviewable files. `_load_valid_review_yaml()` rejects malformed schema so eligible fallback behavior can apply.

`review_merge.py` performs deterministic reduction rather than asking another model to merge:

- Union findings/security/TODO/ticket lists in chunk order, dropping repeats.
- Keep conservative PR-level judgments: highest risk/effort or least favorable score/recommendation as appropriate to the field.
- Sum contribution-time estimates across partitions.
- Preserve the first nonempty value for unrecognized fields.

If all fallbacks fail after some successful chunks, the reviewer can publish merged partial results and coverage information. Partial coverage must not silently resolve earlier findings.

#### Incremental review versus finding lifecycle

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

#### Inline key issues and labels

The reviewer can format key issues as inline comments where supported. Fingerprints and existing-comment stores reduce duplicates; exact changed-line anchors and publication confirmation matter. Review labels (for example effort/security) are configurable. These are provider writes, separate from generating a review narrative.

Sources: [pr_agent/tools/pr_reviewer.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/tools/pr_reviewer.py), [pr_agent/settings/pr_reviewer_prompts.toml](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/settings/pr_reviewer_prompts.toml), [pr_agent/algo/review_merge.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/review_merge.py), [pr_agent/algo/review_finding_state.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/review_finding_state.py), [pr_agent/algo/comment_identity.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/comment_identity.py), [pr_agent/algo/inline_comment_dedup.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/inline_comment_dedup.py), [tests/unittest/test_review_large_diff_chunking.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_review_large_diff_chunking.py), [tests/unittest/test_review_finding_persistence.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_review_finding_persistence.py).

### Description internals

**In short:** `/describe` writes the PR title, summary, and file walkthrough; for large PRs it summarizes files in batches first.

`PRDescription` uses the weak model tier and generates structured title/type/summary/file information. `_prepare_data()` and schema validation turn predictions into description data; rendering can group semantic file types, create a changes walkthrough, generate a diagram, and derive labels. GFM-dependent sections are capability-gated.

#### Small and large PRs

For a fitting diff, the normal description prompt returns the structured result. Where semantic file types are enabled, `extend_uncovered_files()` can add information for uncovered paths.

For a large PR that cannot fit the normal path, file-only prompts process compressed chunks. Results are validated and successful file summaries accumulated; a description-only prompt synthesizes PR-level information. Call limits, serial/async mode, failed-file tracking, and coverage footers make this a bounded multi-stage design. Separate prompt handlers are needed because file-summary and synthesis templates have different fixed overhead.

#### Publication and preservation

The feature can update title/body or publish a comment, including a persistent-comment option. Marker mode updates designated `pr_agent:` regions and avoids prediction when markers are required but absent. User-description handling helps avoid feeding a previously generated agent description back as if it were human-authored context. AI title generation and label publication are separate settings. Diagram output is sanitized and its direction can be adjusted by dedicated helpers.

Sources: [pr_agent/tools/pr_description.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/tools/pr_description.py), [pr_agent/settings/pr_description_prompts.toml](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/settings/pr_description_prompts.toml), [pr_agent/settings/pr_description_only_files_prompts.toml](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/settings/pr_description_only_files_prompts.toml), [pr_agent/settings/pr_description_only_description_prompts.toml](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/settings/pr_description_only_description_prompts.toml), [tests/unittest/test_pr_description_lifecycle.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_pr_description_lifecycle.py), [tests/unittest/test_pr_description.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_pr_description.py).

### Code suggestion internals

**In short:** `/improve` generates suggestions per chunk, asks the model to score its own suggestions (reflection), filters them, and publishes them.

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

### Questions and supporting features

**In short:** Smaller commands (`/ask`, `/add_docs`, labels, changelog, and others) reuse the same building blocks.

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

#### Similar-issue retrieval

The tool checks provider issue-indexing support, gathers issue text and optionally comments, embeds through OpenAI `text-embedding-ada-002`, and indexes/searches via configured Pinecone, LanceDB, or Qdrant backend. Backend packages are imported as needed. Repository scoping separates search results: Pinecone namespaces and other backend filters/identities prevent mixing unrelated repositories. LanceDB explicitly selects cosine distance to align similarity semantics; Pinecone has readiness checking after upsert. Batch embedding can fall back per text, but an all-failed embedding set is rejected.

This path can scan/index substantial repository data and has separate scan/refresh controls. It does not use the generic chat model handler for embeddings, so changing the chat model does not automatically replace the embedding model or backend.

#### Disabled versus implemented code

`pr_help_docs.py` remains in the tree and its prompt files are loaded, but `/help_docs` is absent from `command2class` at this baseline, with a security-related comment explaining the temporary disablement. File presence or settings presence alone is not an availability guarantee. `/help` is a separate active tool. Sources: [pr_agent/agent/pr_agent.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/agent/pr_agent.py), [pr_agent/tools/pr_help_docs.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/tools/pr_help_docs.py), [pr_agent/tools/pr_help_message.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/tools/pr_help_message.py).

### Output, persistence, and observability

**In short:** Results are posted through the provider, edited in place where possible, and measured with run details and telemetry.

Publication is part of the feature lifecycle. Tools render Markdown, attach coverage/help/run details as configured, call provider methods, and clean up temporary progress comments. `ChunkProgressReporter` can update progress during multi-call work. With hosted publication disabled, core tools can place results in `settings.data`; this artifact path is used by integrations such as A2A. Plain-diff mode uses its provider's local output path instead.

**Persistent comments** update prior agent output rather than creating a new top-level comment every run. `GitProvider.publish_persistent_comment_full()` centralizes matching, identity/authorship checks, edits, and fallback behavior. Review finding state is embedded in the canonical comment, so read/edit semantics and safe identity are part of correctness, not merely formatting.

`run_output.py` also supports optional external channels: stdout JSON, append-only JSONL files, generic HTTPS webhooks, and Slack-compatible HTTPS hooks. Failures are nonfatal; local channels run before network channels, and POST redirects are disabled. These channels are host-configured. Core features separately expose GitHub Action output keys where enabled.

`run_details.py` tracks actual model/fallback use, AI-call counts, token categories, timing/cost metadata, and command failure. Optional rendered run details make multi-call work visible. Costs depend on provider usage/pricing metadata; missing usage should not be treated as measured zero cost.

The telemetry package supplies OpenTelemetry spans/counters, optional OTLP export, and Prometheus integration including multiprocess handling for server workers. Dispatcher attributes use validated commands; sensitive PR URLs/error details are opt-in. Telemetry flushes at request boundaries for serverless environments. A2A also has dedicated observability metadata and optional Langfuse handling.

Sources: [pr_agent/tools/progress_comment.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/tools/progress_comment.py), [pr_agent/git_providers/git_provider.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/git_providers/git_provider.py), [pr_agent/algo/run_output.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/run_output.py), [pr_agent/algo/run_details.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/run_details.py), [pr_agent/telemetry](https://github.com/The-PR-Agent/pr-agent/tree/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/telemetry), [pr_agent/mosaico/observability.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/mosaico/observability.py), [tests/unittest/test_chunk_progress_reporting.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_chunk_progress_reporting.py), [tests/unittest/test_review_persistent_comment_authorship.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_review_persistent_comment_authorship.py).

### Deployment and operational boundaries

**In short:** One Dockerfile builds every server variant; background work is in-process, so it doesn't survive restarts.

The main Dockerfile has a shared Python base and named stages for CLI, GitHub Action, GitHub App, GitLab/Bitbucket webhooks, polling, Azure DevOps, Gitea, Mosaico, and tests. Dependencies are installed with `uv sync --frozen` from `uv.lock`; the package floor is Python 3.12, while this Dockerfile uses a newer pinned interpreter. The image uses LiteLLM's bundled local cost map to keep runtime metadata tied to the build.

Webhook workers can use Gunicorn/Uvicorn. Their request contexts are in process, and provider SDK calls are often synchronous even though tool orchestration/model calls are async. Parallel model work can improve throughput, but provider I/O, token counting, and nested retries can still occupy workers. A2A's default task store does not survive process restarts.

External boundaries include git-host APIs, model APIs, optional ticket systems, vector databases, secret managers, output sinks, and telemetry collectors. Default review paths do not require a repository-wide vector index: ordinary review context is selected metadata, diffs, and configured instructions. Similar-issue retrieval is the explicit embedding/indexing feature.

Sources: [docker/Dockerfile](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/docker/Dockerfile), [docker/Dockerfile.lambda](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/docker/Dockerfile.lambda), [pr_agent/servers/gunicorn_config.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/servers/gunicorn_config.py), [pr_agent/mosaico/server.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/mosaico/server.py), [uv.lock](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/uv.lock).

### Developer extension recipes

**In short:** Checklists for the most common changes: a new command, a new provider, a new review field, or new model support.

#### Add a command/tool

1. Create the tool in `pr_agent/tools/`, matching constructor injection and async `run()` conventions. Decide empty-input, failure, cleanup, coverage, and output contracts explicitly.
2. Reuse provider lookup, capability checks, diff/budget helpers, and the injected AI factory.
3. Add tool defaults and system/user prompt TOML; register the prompt file in `config_loader.py`.
4. Supply all Jinja variables, validate the response shape, and make rendering consistent with that schema.
5. Register the command/aliases in `command2class`, update command descriptions and entrypoint/help exposure where needed.
6. Add focused behavioral tests and public tool docs/navigation. Verify whether A2A routing/card and automatic command configuration should expose it.

Starting references: [pr_agent/agent/pr_agent.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/agent/pr_agent.py), [pr_agent/command_descriptions.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/command_descriptions.py), [pr_agent/tools/pr_generate_labels.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/tools/pr_generate_labels.py), [pr_agent/config_loader.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/config_loader.py), [docs/sidebars.js](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/docs/sidebars.js).

#### Add a provider or capability

Implement normalized metadata/diffs and publication on `GitProvider`, then register the adapter. Advertise only supported capabilities. Define URL/ref/auth behavior, missing-file versus incomplete-inventory handling, comment authorship, line-link/anchor semantics, batch publish confirmation, and fallback behavior. A new webhook transport is separate work from a new git adapter. External registration can avoid eager imports or modifying built-in adapter imports.

Starting references: [pr_agent/git_providers/__init__.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/git_providers/__init__.py), [pr_agent/git_providers/git_provider.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/git_providers/git_provider.py), [pr_agent/mosaico/provider_registration.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/mosaico/provider_registration.py), [tests/unittest/test_git_provider_line_link_contract.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_git_provider_line_link_contract.py), [tests/unittest/test_git_provider_code_suggestions.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_git_provider_code_suggestions.py).

#### Change a review field or prompt

Follow the field through prompt → variables → parse/schema validation → chunk-merge rule → Markdown → state/inline output where relevant. Define whether the field is a finding list, conservative judgment, additive measure, or another aggregation. A new field surviving via first-nonempty merge is not necessarily the right semantic result. Include malformed model output, fallback, multilingual control values, and multi-chunk cases in verification.

Starting references: [pr_agent/settings/pr_reviewer_prompts.toml](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/settings/pr_reviewer_prompts.toml), [pr_agent/tools/pr_reviewer.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/tools/pr_reviewer.py), [pr_agent/algo/output_models.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/output_models.py), [pr_agent/algo/review_merge.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/review_merge.py), [tests/unittest/test_pr_reviewer_prompt_contract.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_pr_reviewer_prompt_contract.py).

#### Change model support or budgets

First determine whether the change is a configured model name/routing rule, request normalization, credential transport, token counting, or context/output budget. Keep handler request limits and `AttemptTokenBudget` reserves consistent. Verify fallback to a smaller window, provider-specific prompt normalization, reasoning reserves, length errors, and retry multiplication. Avoid adding model-specific branches to every tool when the handler can encapsulate them.

Starting references: [pr_agent/algo/ai_handlers/litellm_ai_handler.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/ai_handlers/litellm_ai_handler.py), [pr_agent/algo/ai_handlers/cloud_auth.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/ai_handlers/cloud_auth.py), [pr_agent/algo/token_handler.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/token_handler.py), [pr_agent/algo/token_budget.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/pr_agent/algo/token_budget.py), [tests/unittest/test_attempt_token_budget.py](https://github.com/The-PR-Agent/pr-agent/blob/b1a98145e5a7bc560489b6f481a12511e88ce546/tests/unittest/test_attempt_token_budget.py).

### Testing and debugging guide

**In short:** How to run the tests, and which test file covers each kind of bug.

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

### Design tradeoffs and limitations

**In short:** The main design choices and their costs.

- **Feature-specific orchestration offers flexibility, with repeated lifecycle logic.** Cleanup, failure tracking, parsing, and publication differ between tools; reuse helpers but inspect the actual tool path before assuming uniform behavior.
- **Provider neutrality depends on truthful capabilities.** Base interfaces make tools portable, but comment threading, labels, local artifacts, guarded writes, and line anchors differ by platform.
- **Bounded prompts trade completeness for cost/latency.** Compression, selected context, call caps, and partial results are explicit policies. Coverage annotations should accompany developer interpretation.
- **Multi-call features complicate retry cost.** `/improve` includes reflection and can involve chunk recovery; `/describe` can synthesize chunk summaries; `/review` can chunk. A blanket one-call assumption does not match all code paths.
- **Comment-based state avoids a separate review-state database but inherits API constraints.** Size limits, identity, edits, concurrent runs, and corrupt markers affect finding persistence. There is no basis here to claim globally serialized or exactly-once review publication.
- **Async orchestration is not a durable work system.** In-process background work and default in-memory A2A tasks need deployment-level choices for persistence/recovery requirements.
- **The source baseline matters.** Commands, adapters, schemas, and defaults evolve. Revisit linked implementation/tests when upgrading rather than treating this page as a timeless API contract.

These tradeoffs are architectural interpretations of the linked implementation. The primary contracts remain source, settings, and behavioral tests at the pinned commit.
