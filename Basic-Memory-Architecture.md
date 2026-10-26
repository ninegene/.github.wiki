# Basic Memory Architecture and Developer Guide

| Field | Value |
| --- | --- |
| Category | Documentation |
| Tags | basic-memory, architecture, mcp, knowledge-graph, self-hosting, developer-guide, cloud-api |
| Status | draft |
| Created by | AI Agent |
| Date created | 2026-10-24 |
| Last updated | 2026-10-25 |

[Basic Memory](https://github.com/basicmachines-co/basic-memory) gives AI assistants persistent knowledge through Markdown notes. Humans and agents can read and edit the same notes; the application builds a searchable graph from them. This guide explains the user experience, traces the implementation, separates free software from paid services, and proposes a practical way to build selected cloud conveniences yourself.

**Source baseline:** commit [4bcfc0665744960f514a0ff61f4f432aa8cfe54f](https://github.com/basicmachines-co/basic-memory/commit/4bcfc0665744960f514a0ff61f4f432aa8cfe54f), inspected on 2026-10-24. The checkout declares **0.24.1**, Python **≥3.12**, and **AGPL-3.0-or-later** in [src/basic_memory/__init__.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/__init__.py) and [pyproject.toml](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/pyproject.toml). Source links below are pinned to that commit. Commercial details come from official pages checked on the same date and can change independently. This is source analysis and an implementation proposal; it is not a deployed replacement or a performance benchmark.

## Table of contents

- [At a glance](#at-a-glance)
- [How to read this page](#how-to-read-this-page)
- [What Basic Memory does](#what-basic-memory-does)
- [Why use Basic Memory](#why-use-basic-memory)
- [Built-in memory in vendor AI tools](#built-in-memory-in-vendor-ai-tools)
- [Key terms and note format](#key-terms-and-note-format)
- [Architecture in one picture](#architecture-in-one-picture)
- [Free software and paid services](#free-software-and-paid-services)
- [Getting started locally](#getting-started-locally)
- [MCP tools, configuration and privacy](#mcp-tools-configuration-and-privacy)
- [How a note becomes memory](#how-a-note-becomes-memory)
- [Worked example: from Markdown to index](#worked-example-from-markdown-to-index)
- [Search and context retrieval](#search-and-context-retrieval)
- [Local and cloud routing](#local-and-cloud-routing)
- [Sharing across developers and teams](#sharing-across-developers-and-teams)
- [Codebase map and reading order](#codebase-map-and-reading-order)
- [Developer extension recipes](#developer-extension-recipes)
- [Reimplementing selected paid capabilities](#reimplementing-selected-paid-capabilities)
- [A practical implementation roadmap](#a-practical-implementation-roadmap)
- [Testing and debugging](#testing-and-debugging)
- [Tradeoffs and limits](#tradeoffs-and-limits)
- [Evidence and maintenance](#evidence-and-maintenance)

## At a glance

- **How it works:** notes are Markdown files. A parser turns `- [category] fact` lines into observations and `- relation [[Target]]` lines into graph edges, and stores them in SQLite (or Postgres) with full-text and vector indexes. AI clients reach all of this through MCP tools. No LLM is needed to build the graph.
- **What is free:** the whole engine. That covers storage, parsing, the graph, full-text search, semantic and hybrid search, reranking, schemas, importers, the file watcher, and MCP over stdio, streamable HTTP and SSE. It is AGPL-licensed and runs on your own machine.
- **What is paid:** hosted operation and collaboration. That covers the managed endpoint and storage, the web editor, file history, snapshots, share links, comments, teams and roles, the Pocketbook in-chat UI, SSO and audit.
- **How payment is enforced:** on the server only. The public CLI sends a Bearer token to a configurable `cloud_host`, and the hosted service answers `403 subscription_required` when there is no plan. The client has no license check. See [How paid access is enforced](#how-paid-access-is-enforced).
- **What to build first:** one always-on self-hosted server behind an authenticating gateway, plus Git-based history and database backups. That covers most of "my memory, from any agent, safely". See [A practical implementation roadmap](#a-practical-implementation-roadmap).

## How to read this page

| Goal | Start here |
| --- | --- |
| Decide whether to use it | [Why use Basic Memory](#why-use-basic-memory) |
| Understand the product | [What Basic Memory does](#what-basic-memory-does) → [Key terms](#key-terms-and-note-format) → [Architecture](#architecture-in-one-picture) |
| Decide whether to pay | [Free software and paid services](#free-software-and-paid-services) |
| Use it without a subscription | [Getting started locally](#getting-started-locally) → [MCP tools and configuration](#mcp-tools-configuration-and-privacy) → [Search](#search-and-context-retrieval) |
| Modify or integrate it | [How a note becomes memory](#how-a-note-becomes-memory) → [Codebase map](#codebase-map-and-reading-order) → [Extension recipes](#developer-extension-recipes) |
| Build your own cloud conveniences | [Hosted API surface](#hosted-api-surface-used-by-the-public-client) → [Reimplementing paid capabilities](#reimplementing-selected-paid-capabilities) → [Roadmap](#a-practical-implementation-roadmap) |

## What Basic Memory does

An assistant normally sees the conversation and whatever context its client supplies. Basic Memory adds an explicit external memory store. The assistant calls MCP tools to save notes, search previous work, read original material, and traverse related notes. A later conversation can retrieve those same notes, including from a different MCP client pointed at the same project.

The usual loop is **capture → retrieve → read → reason → update**. For example: ask an assistant to save a design decision; edit its Markdown in an editor; later ask another agent why that choice was made. The second agent searches, reads the decision, and follows its relations to supporting notes.

Basic Memory does not itself guarantee that every conversation is captured or that an assistant always searches first. Client instructions, agent skills, and host-specific hooks establish those behaviors. The core parses structured Markdown and serves retrieval operations; the connected model supplies the conversational reasoning. Embedding and reranking models serve retrieval, not general chat generation.

Sources: [README.md](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/README.md), [plugins/codex/README.md](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/plugins/codex/README.md), [plugins/claude-code/README.md](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/plugins/claude-code/README.md), [skills/README.md](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/skills/README.md), [src/basic_memory/mcp/tools/__init__.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/mcp/tools/__init__.py).

## Why use Basic Memory

An AI assistant forgets everything when the conversation ends. Basic Memory gives it a lasting memory that is a folder of Markdown files you own, can read, and can edit yourself.

### For an individual developer

- **Context carries over between sessions.** Decisions, conventions, debugging findings and the reasons behind a design survive the chat. A later session can search for an earlier conclusion instead of you explaining it again.
- **It works across tools.** Any MCP client, such as Claude Code, Claude Desktop, Codex, Cursor or ChatGPT connectors, can read the same project. The memory is not tied to one vendor's built-in memory feature.
- **You can see and edit what it remembers.** Memory is plain Markdown, not hidden embeddings in someone else's database. You can open it in an editor or Obsidian, fix a wrong fact, delete a stale note, search it with grep, or keep it in Git.
- **The structure costs no AI calls.** Facts (`- [decision] …`) and links (`- supports [[X]]`) are extracted by rules, not inferred by an LLM. Indexing makes no API calls, gives predictable results and works offline (see [Worked example](#worked-example-from-markdown-to-index)).
- **Retrieval is good without setup.** Keyword search, local semantic search (FastEmbed and sqlite-vec, no API key) and hybrid ranking come built in. Graph traversal lets an agent follow links to related notes, not only find similar text.
- **It is local-first and private.** The free version runs on your machine. Notes stay there unless you choose an external embedding provider; the CLI analytics and update checks can be turned off (see [Network calls](#network-calls-a-self-hoster-should-know-about)).
- **It is free and open.** The whole engine is AGPL-licensed, so you can self-host, extend or fork it.

### For a team

- **Shared, lasting context for agents.** A decision or gotcha recorded by one teammate's agent can be found by everyone's agents. Agents spend less time rediscovering facts or contradicting earlier decisions.
- **Onboarding.** A new developer or agent can ask why something is built a certain way and get the team's own decision notes, with links to the supporting notes.
- **The memory doubles as documentation.** The same human-readable files work as a lightweight knowledge base, not a separate system that drifts out of date.
- **Concurrent edits are handled safely.** Checksum guards stop one agent from silently overwriting another's newer edit, and hosted transfers stop on conflicts instead of guessing.
- **There are several ways to adopt it.** A hosted workspace, a self-hosted shared server or a Git repository of notes all use the same Markdown format, so a team can start for free and switch later without converting anything (see [Sharing across developers and teams](#sharing-across-developers-and-teams)).

### Compared with alternatives

| Alternative | Where Basic Memory differs |
| --- | --- |
| An assistant's built-in memory | Works across tools, everything is visible and editable, and you own the files |
| A plain vector database for retrieval-augmented generation (RAG) | Stores facts and links, not only text chunks, and the source is readable and editable |
| A wiki or Notion | Agents can both read and write it through MCP tools, and it stays plain files |
| A `CLAUDE.md` or `AGENTS.md` file | Grows past one file, is searchable and linked, and agents update it as they work |

### When it is not worth it

- **Short or one-off tasks.** If the work fits in one conversation, an external memory only adds overhead.
- **No habit of writing things down.** The memory is only as good as what gets written. Basic Memory does not record conversations or make agents search first; client instructions, skills or hooks have to set that up.
- **Strict team permissions without paying or building them.** The free core has no per-user permissions, so fine-grained access needs the paid service or your own gateway and permission layer.
- **Keeping things in sync takes some care.** Files, the database and the indexes have to stay in agreement. Indexing can briefly trail edits, and the indexer adds frontmatter to your files.

In short, a developer uses it so agents stop forgetting, and a team uses it so people and agents share one memory they can read and correct.

## Built-in memory in vendor AI tools

OpenAI, Anthropic and Google all build memory into their chat apps and coding tools. Each of these memories lives inside one vendor's product. The vendor details below were checked on **2026-10-25** against the sources listed at the end of this section. Vendor features change often, so recheck them before relying on a detail.

### OpenAI

- **ChatGPT (web, desktop and mobile)** has two kinds of memory. **Saved memories** are facts you ask it to remember, or that it saves on its own. **Reference chat history** brings in context from past chats. ChatGPT manages its memories automatically and can show which ones a reply used. You can view and delete them under Settings → Personalization → Memory, but they are stored in OpenAI's systems, not in files you own.
- **Codex (CLI and app)** has opt-in **Memories**, which are off by default. Codex writes generated notes from earlier sessions to `~/.codex/memories/` on your machine, separately from ChatGPT memory. OpenAI's documentation calls them a recall layer, and says rules that must always apply belong in `AGENTS.md` or checked-in documentation.

### Anthropic

- **Claude apps (web, Claude Desktop and mobile)** have **memory**. It is on by default for Free, Pro and Max plans. On Team and Enterprise plans, owners decide whether it is available, and members turn it on themselves. Claude saves memory as individual topics while you chat. **Each project has its own memory.** Paid plans can also **search past chats**.
- **Claude Code (CLI, desktop and IDE)** has two mechanisms. **`CLAUDE.md`** files, or `AGENTS.md`, are instructions you write. They can be set at organization, project, user and local scope, alongside `.claude/rules/`. The project file is shared with a team through Git. **Auto memory** is on by default and is written by Claude: a `MEMORY.md` index plus one Markdown file per topic in `~/.claude/projects/<project>/memory/`. Auto memory is machine-local. It is not shared across machines.

### Google

- **The Gemini app** has **Memory**, formerly called "past chats", which learns from your conversations. **Saved info**, also called instructions, holds facts you ask Gemini to remember; remembering specific facts needs a Google AI plan and a personal account. **Personal Intelligence** can also draw on Gmail, Photos and Search history if you grant access.
- **Gemini CLI** loads **`GEMINI.md`** files from global and project locations. When you ask it to remember something, the model calls a **`save_memory`** tool, which appends the fact to `~/.gemini/GEMINI.md` as plain Markdown you can edit.
- **Antigravity** has **Knowledge Items**. The agent creates them as it works, for example code snippets, architecture notes and steps that succeeded, and reuses them later. They are shown in the Agent Manager. Community write-ups say Knowledge Items are stored per repository under `~/.gemini/`, outside the project folder, and that moving the project can break the link. These storage details were not confirmed in official documentation.

### Comparison with Basic Memory

| | Vendor app memory (ChatGPT, Claude, Gemini) | Coding-tool memory (Codex, Claude Code, Gemini CLI, Antigravity) | Basic Memory |
| --- | --- | --- | --- |
| Where it lives | The vendor's cloud | Your machine (`~/.codex`, `~/.claude`, `~/.gemini`) | A folder you choose, or a server you choose |
| Works with other vendors' tools | No | No; each tool reads only its own store | Yes, through MCP |
| Readable and editable | Through the app | Mostly plain files; Codex discourages hand edits | Plain Markdown by design |
| Structure | Free-form text managed by the vendor | Free-form notes or instruction files | Typed facts and relations, a graph, and search indexes |
| Retrieval | The vendor's own | Mostly loaded into context at session start | Keyword, semantic and hybrid search, plus graph traversal |
| Team sharing | Depends on plan and admin settings | Instruction files through Git; learned memory stays on one machine | Hosted workspace, shared server or Git repository of notes (see [Sharing across developers and teams](#sharing-across-developers-and-teams)) |

These tools do different jobs and work well together:

- **Built-in memory is the easy default for one tool.** It needs no setup, and the vendor decides what to remember.
- **Instruction files hold the rules.** `CLAUDE.md`, `AGENTS.md` and `GEMINI.md` are where team rules belong, and they are shared through Git.
- **Basic Memory holds the shared knowledge.** It is the one memory that keeps growing as people work and that every MCP client can search. Claude Code, Codex and Gemini CLI then see the same notes, while each tool's own learned memory stays local to that tool and machine.

Sources, checked 2026-10-25:

- OpenAI: [Memory in ChatGPT](https://help.openai.com/en/articles/8590148-memory-faq), [ChatGPT release notes](https://help.openai.com/en/articles/6825453-chatgpt-release-notes), [Codex Memories](https://learn.chatgpt.com/docs/customization/memories?surface=app)
- Anthropic: [Claude chat search and memory](https://support.claude.com/en/articles/11817273-use-claude-s-chat-search-and-memory-to-build-on-previous-context), [Claude release notes](https://support.claude.com/en/articles/12138966-release-notes), [Claude Code memory](https://code.claude.com/docs/en/memory)
- Google: [Gemini memory and saved info](https://support.google.com/gemini/answer/16598625), [Gemini past chats announcement](https://blog.google/products-and-platforms/products/gemini/temporary-chats-privacy-controls/), [Gemini CLI save_memory](https://google-gemini.github.io/gemini-cli/docs/tools/memory.html), [GEMINI.md files](https://geminicli.com/docs/cli/gemini-md/), [Introducing Google Antigravity](https://antigravity.google/blog/introducing-google-antigravity/)
- Community sources for Antigravity storage details: [Antigravity rules, skills and knowledge](https://iceberglakehouse.com/posts/2026-03-context-google-antigravity/), [Antigravity knowledge storage notes](https://github.com/damadorPL/agent-memories/blob/main/google/antigravity.md)

## Key terms and note format

| Term | Meaning and ownership |
| --- | --- |
| Project | Knowledge boundary. A local project maps to a directory; entities and graph/search records belong to one project. |
| Workspace | Hosted access and organization boundary around projects. A workspace is not a project. |
| Note | User-facing Markdown document, optionally including YAML frontmatter. |
| Entity | Indexed representation of a note or another resource. Not every entity is Markdown. |
| Observation | A categorized fact owned by its source note, such as `- [decision] Use SQLite`. |
| Relation | A directed edge owned by its source note, such as `- supports [[Offline Mode]]`. |
| Permalink | Project-scoped semantic address written into Markdown frontmatter. |
| External ID | Stable API identity; preserved across normal edits and moves. Paths and titles can change. |
| Materialization | Writing already accepted Markdown bytes from operational DB state into durable file storage. |
| Derived projection | Search rows, graph rows, vectors, and navigation generated from canonical content. |
| MCP | Protocol through which the assistant discovers and calls tools. |

Example note; this frontmatter belongs to the **note format**, not to this wiki page's metadata:

```markdown
---
title: Storage Decision
type: note
permalink: decisions/storage-decision
tags: [architecture, storage]
---
# Storage Decision

Use SQLite for the first local deployment.

## Observations
- [decision] Use SQLite for the local index #storage
- [reason] Keep the first deployment easy to operate

## Relations
- supports [[Offline Mode]]
- relates_to [[Backup Plan]]
```

The parser extracts the facts and edges; it does not need an LLM to infer them. A link may remain unresolved until its target exists. Deleting a target preserves the source relation's text with an unresolved target, so missing references remain visible. Persistent graph edges stay within a project; explicit cross-project address resolution is a separate operation with its own authorization requirement in a hosted runtime.

Sources: [docs/DOMAIN_MODEL.md](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/docs/DOMAIN_MODEL.md), [src/basic_memory/markdown](https://github.com/basicmachines-co/basic-memory/tree/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/markdown), [src/basic_memory/models/knowledge.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/models/knowledge.py), [src/basic_memory/indexing/relation_resolution.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/indexing/relation_resolution.py).

## Architecture in one picture

```mermaid
flowchart TD
    Human["Human / Markdown editor"] --> Files["Project files: Markdown + resources"]
    Agent["AI client"] --> MCP["FastMCP tools"]
    CLI["Typer CLI"] --> Client["Typed clients / routing"]
    MCP --> Client
    Client -->|"local: in-process HTTPX ASGI"| API["FastAPI v2 routers"]
    Client -.->|"cloud: authenticated HTTP"| Hosted["Hosted proxy / tenant runtime"]
    API --> Services["Services + portable indexing workflows"]
    Services --> DB[("SQLite or Postgres\naccepted content + derived state")]
    Services --> Materialize["Versioned materialization"]
    Materialize --> Files
    Files --> Watch["Local watcher / reconciliation"]
    Watch --> Services
    Services --> Retrieval["FTS + vectors + graph context"]
    Retrieval --> DB
    Hosted -.->|"reuses core contracts; hosted adapters surround them"| Services
```

The three entrypoints are CLI, MCP, and API. Composition roots construct configuration and dependencies; services own domain operations, repositories own persistence, `indexing/` owns portable workflows, and `index/` supplies local adapters. The local MCP does not require a separately listening REST server: HTTPX calls the FastAPI app in-process.

The hosted box represents the public client/runtime boundary, not a claim that this checkout contains the vendor's complete control plane or frontend. Public core code includes substantial hosted integration contracts, but subscription administration, managed infrastructure, and the complete hosted UX are separate concerns.

Sources: [docs/ARCHITECTURE.md](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/docs/ARCHITECTURE.md), [src/basic_memory/api/container.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/api/container.py), [src/basic_memory/mcp/container.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/mcp/container.py), [src/basic_memory/cli/container.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/cli/container.py), [src/basic_memory/mcp/async_client.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/mcp/async_client.py).

## Free software and paid services

**The main distinction is operating the software yourself versus buying hosted convenience and collaboration.** Semantic retrieval, graph traversal, and Postgres support are already in the public core. Running them yourself may still incur hardware, hosting, or third-party model costs.

### Current commercial plans

The [official pricing page](https://www.basicmemory.com/pricing), checked 2026-10-24, lists:

| Offering | Listed price | Main paid scope |
| --- | --- | --- |
| Open source | Free to run yourself | Public application under AGPL |
| Team | $15/seat/month; $13 at 10+ seats, $12 at 20+ | Shared cloud workspaces, roles, device access, version history |
| Business | $30/seat/month | Team plus SSO/SAML, audit, administrative controls and priority support |
| Agent Infrastructure | Custom, metered credits | Agent fleets, higher limits, and custom deployment arrangements |

Cloud plans advertise a seven-day trial. The checked-in README still advertises older beta pricing and a single-plan description; use the current pricing page for purchase decisions. Plan names do not define which algorithms exist in the source.

### Capability matrix

“Available in source” means a relevant implementation exists in this public checkout. “Hosted” means the vendor supplies and operates the product experience; it does not mean the capability is impossible to implement independently.

| Capability | Free public core | Paid hosted value / boundary | Evidence |
| --- | --- | --- | --- |
| Markdown storage, projects, CRUD, observations, relations | Yes | Managed persistent storage | [docs/DOMAIN_MODEL.md](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/docs/DOMAIN_MODEL.md) |
| MCP tools and local CLI | Yes | Managed endpoint accessible away from your machine | [src/basic_memory/mcp/tools/__init__.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/mcp/tools/__init__.py); [Cloud guide](https://docs.basicmemory.com/cloud/cloud-guide) |
| Text and metadata search | Yes | Centrally operated retrieval | [src/basic_memory/services/search_service.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/services/search_service.py); [src/basic_memory/repository/metadata_filters.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/repository/metadata_filters.py) |
| Semantic and hybrid search | Yes; default dependencies include FastEmbed and sqlite-vec | Managed model/index operation | [docs/semantic-search.md](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/docs/semantic-search.md) |
| Cross-encoder reranking | Yes; optional, off by default | Hosted tuning and compute | [src/basic_memory/config_models.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/config_models.py); [src/basic_memory/repository/rerank_provider_factory.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/repository/rerank_provider_factory.py) |
| OpenAI/LiteLLM embeddings; custom API base | Yes | Provider charges may apply independently | [src/basic_memory/repository/embedding_provider_factory.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/repository/embedding_provider_factory.py); [src/basic_memory/config_models.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/config_models.py) |
| Postgres + pgvector; optional Milvus | Yes | Provisioning, scaling and maintenance | [docs/semantic-search.md](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/docs/semantic-search.md); [docker-compose-postgres.yml](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/docker-compose-postgres.yml) |
| Schemas: validate, infer, compare | Yes | UI and shared deployment convenience | [src/basic_memory/picoschema](https://github.com/basicmachines-co/basic-memory/tree/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/picoschema); [src/basic_memory/mcp/tools/note_schemas.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/mcp/tools/note_schemas.py) |
| Imports, agent skills and host integrations | Yes | Browser-side import and managed onboarding | [src/basic_memory/importers](https://github.com/basicmachines-co/basic-memory/tree/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/importers); [skills/README.md](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/skills/README.md); [integrations](https://github.com/basicmachines-co/basic-memory/tree/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/integrations) |
| Local file watching and index reconciliation | Yes | Hosted workers and shared retrieval state | [src/basic_memory/index](https://github.com/basicmachines-co/basic-memory/tree/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/index); [src/basic_memory/indexing](https://github.com/basicmachines-co/basic-memory/tree/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/indexing) |
| Generated wiki navigation | Yes; deterministic projector and CLI | Hosted adapter can consume the same contracts | [src/basic_memory/indexing/wiki_projector.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/indexing/wiki_projector.py); [src/basic_memory/cli/commands/wiki.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/cli/commands/wiki.py) |
| Remote MCP transport | Yes: streamable HTTP and SSE | Hosted identity, availability and connector onboarding | [src/basic_memory/cli/commands/mcp.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/cli/commands/mcp.py) |
| Cross-device transfer to vendor Cloud | Client code is public; vendor service access needs a subscription | Hosted storage and transfer endpoints | [docs/cloud-cli.md](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/docs/cloud-cli.md); [src/basic_memory/cli/commands/cloud/transfer.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/cli/commands/cloud/transfer.py) |
| Web editor and simultaneous collaboration | Complete hosted application not established by this checkout | Browser UX and collaboration service | [Cloud guide](https://docs.basicmemory.com/cloud/cloud-guide) |
| Per-note history | Current accepted content/version state exists; that is not complete revision history | Saved versions, diff and restore UX; documented Tigris object versioning | [File history](https://docs.basicmemory.com/cloud/file-history) |
| Snapshots and restore | Cloud CLI integration exists; local backup service is your responsibility | Managed snapshots and recovery | [Snapshots](https://docs.basicmemory.com/cloud/cloud-snapshots) |
| Team members, roles, isolated workspaces | Project scoping and routing are useful building blocks, not a complete team permission service | Membership, roles and hosted isolation | [Teams](https://docs.basicmemory.com/teams/about) |
| Public read-only note links | Core notes can be rendered by a separate application | Managed sharing and revocation | [Shared Notes](https://docs.basicmemory.com/cloud/shared-notes) |
| Comments and suggested edits | Portable note bytes can carry review syntax; core storage alone is not the review UI | Review UX using CriticMarkup | [Comments and Suggestions](https://docs.basicmemory.com/cloud/comments-and-suggestions) |
| Pocketbook interactive MCP App | Normal MCP tools are available; the hosted interactive UI is a separate product surface | Browse/edit/graph inside compatible AI clients | [Pocketbook](https://docs.basicmemory.com/cloud/mcp-app) |
| SSO, audit and enterprise operations | Not supplied as a complete stack by enabling a core flag | Business/contracted services | [Pricing](https://www.basicmemory.com/pricing) |

The repository's [docs/cloud-semantic-search-value.md](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/docs/cloud-semantic-search-value.md) describes cloud value as stronger managed embeddings, worker isolation, and centralized retrieval. That is positioning, not proof that a particular cloud model outperforms every self-hosted configuration. The public core exposes embedding, vector-index, and reranking choices; compare them on your own retrieval set.

### How paid access is enforced

The public code has no license key, feature flag, or local entitlement check. Paid features are paid because they run on the vendor's servers:

1. Every cloud request goes to `cloud_host`. The default is `https://cloud.basicmemory.com`, and the `BASIC_MEMORY_CLOUD_HOST` environment variable overrides it ([config_models.py#L685-L690](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/config_models.py#L685-L690)).
2. The client sends `Authorization: Bearer <token>`. The token is either a saved account API key (`cloud_api_key`, created by `bm cloud api-key save`) or an OAuth token from a WorkOS AuthKit device-authorization login (`bm cloud login`) ([api_client.py#L48-L73](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/cli/commands/cloud/api_client.py#L48-L73); [cli/auth.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/cli/auth.py)).
3. To target a workspace, the client adds an `X-Workspace-ID: <tenant UUID>` header ([shares.py#L124-L147](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/cli/commands/cloud/shares.py#L124-L147)).
4. When the account has no plan, the server returns HTTP 403 with `{"error": "subscription_required", "subscribe_url": ...}`. The CLI turns that into a "Subscription Required" message ([api_client.py#L116-L131](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/cli/commands/cloud/api_client.py#L116-L131)).

So the public client gives a reimplementer a reference contract. It does not give access to the vendor service. Pointing `cloud_host` at your own server sends your token and notes to that server, and that server then has to implement everything in the next table.

### Hosted API surface used by the public client

These endpoint families appear in the public client code at this baseline. Request and response shapes come from the calling code and from [schemas/cloud.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/schemas/cloud.py). The server side is not in this repository, so treat this table as an observed client contract, not a full specification.

| Endpoint (relative to `cloud_host`) | Methods | Feature | Called from |
| --- | --- | --- | --- |
| `/proxy/...` (for example `/proxy/v2/projects/...`) | All core API verbs | Remote MCP and CLI routing to a hosted copy of the core v2 API | [async_client.py#L348-L353](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/mcp/async_client.py#L348-L353); [cloud_utils.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/cli/commands/cloud/cloud_utils.py) |
| `/proxy/health` | GET | Connectivity and subscription check during setup | [core_commands.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/cli/commands/cloud/core_commands.py) |
| `/workspaces/` (control-plane client, not `/proxy`) | GET | List the workspaces the user can access | [project_context.py#L408](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/mcp/project_context.py#L408) |
| `/api/keys` | POST | Create an account API key | [core_commands.py#L373](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/cli/commands/cloud/core_commands.py#L373) |
| `/api/shares`, `/api/shares/{token}` | POST, GET, PATCH, DELETE | Public read-only share links (`project_name`, `note_permalink`, optional `expires_at`) | [shares.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/cli/commands/cloud/shares.py) |
| `/api/bucket-snapshots`, `/{id}`, `/{id}/browse`, `/{id}/restore` | POST, GET, DELETE | Storage snapshots, browsing them, and file-level restore | [snapshot.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/cli/commands/cloud/snapshot.py); [restore.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/cli/commands/cloud/restore.py) |
| `/tenant/mount/info`, `/tenant/mount/credentials` | GET, POST | Object-storage bucket and credentials for rclone transfers | [bisync_commands.py#L75-L100](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/cli/commands/cloud/bisync_commands.py#L75-L100) |
| `/admin/tenants/{id}/index-status` | GET | Hosted indexing progress | [project.py#L196-L201](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/cli/commands/project.py#L196-L201) |
| WebDAV endpoint | WebDAV | Team workspace file transfer | [webdav.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/cli/commands/cloud/webdav.py); [webdav_transfer.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/cli/commands/cloud/webdav_transfer.py) |

The web editor, comments, Pocketbook and team administration have no client in this repository, so their APIs are not observable here.

## Getting started locally

Use an installed release for ordinary usage, or a separate development clone for changes. Commands below are examples to run intentionally; this analysis did not install packages or change any memory project.

```bash
uv tool install basic-memory --prerelease=allow
bm --version
bm project add research ~/memory-notes
bm project list
bm reindex -p research
bm mcp
```

`bm mcp` defaults to stdio: the AI client normally starts that process and speaks MCP over it. For a client with command/args configuration, use command `bm` and args `["mcp"]` after installation, or the `uvx` configuration in the README. Client configuration formats vary.

Useful tool calls at this source baseline, shown as Python-like pseudocode rather than a standalone SDK script:

```python
bm_write(project="research", identifier="decisions/storage.md",
         content="# Storage\n\n- [decision] Use SQLite locally")
bm_search(project="research", query="storage choice", mode="hybrid")
bm_read(project="research", identifier="decisions/storage.md")
bm_context(project="research", identifier="decisions/storage.md", depth=1)
```

The registry includes both newer `bm_*` tools and older names such as `write_note`, `search_notes`, and `build_context`. Do not assume every released client exposes exactly the tool set in this commit. `bm_man` and the installed tool registry are the reference for your version.

Local FastEmbed inference avoids a paid embedding API, but first use may download model weights. An offline deployment must provision those first. Optional reranking adds another model and latency. Using an external embedding endpoint sends text to that provider according to its configuration.

Sources: [README.md](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/README.md), [src/basic_memory/cli/commands/mcp.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/cli/commands/mcp.py), [src/basic_memory/mcp/tools/write.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/mcp/tools/write.py), [src/basic_memory/mcp/tools/ranked_search.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/mcp/tools/ranked_search.py), [docs/semantic-search.md](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/docs/semantic-search.md).

## MCP tools, configuration and privacy

### MCP tool inventory

[mcp/tools/\_\_init\_\_.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/mcp/tools/__init__.py) registers four groups of tools at this baseline. The `bm_*` "1.0 surface" sits next to the legacy tools it replaces, and the code comment says the old ones will be removed later. New integrations should use `bm_*`.

| Group | Tools | Purpose |
| --- | --- | --- |
| 1.0 surface | `bm_write`, `bm_read`, `bm_edit`, `bm_move`, `bm_delete`, `bm_search`, `bm_context`, `bm_list`, `bm_find`, `bm_schema`, `bm_project`, `bm_project_delete`, `bm_man` | Path-addressed note CRUD with checksums, ranked search, graph context, listing, schemas, projects and built-in manual pages |
| Legacy | `write_note`, `read_note`, `view_note`, `edit_note`, `move_note`, `delete_note`, `read_content`, `search_notes`, `build_context`, `recent_activity`, `list_directory`, `list_memory_projects`, `create_memory_project`, `delete_project`, `list_workspaces`, `basic_memory_diagnostics` | The older tool names that existing prompts and clients still use |
| POSIX-style reads | `cat`, `ls`, `find`, `grep`, `tail`, `man` | Familiar shell-style read access to project files, on by default |
| Compatibility and schemas | `search`, `fetch`; `schema_validate`, `schema_infer`, `schema_diff` | The search/fetch pair that ChatGPT connectors expect, and Picoschema checks |

### Configuration and data locations

| Item | Location or control |
| --- | --- |
| Config directory | `BASIC_MEMORY_CONFIG_DIR` if set, else `$XDG_CONFIG_HOME/basic-memory` if set, else `~/.basic-memory` ([config_models.py#L63-L80](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/config_models.py#L63-L80)) |
| Settings file | `config.json` in the config directory. Any field can be overridden with a `BASIC_MEMORY_<FIELD>` environment variable, and environment values are not written back to the file ([config.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/config.py)) |
| SQLite database | `memory.db` in the config directory. It is derived state that can be rebuilt from the notes, except for accepted writes that have not been written to disk yet ([config_models.py#L21-L22](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/config_models.py#L21-L22)) |
| Notes | Each project's own directory, registered with `bm project add <name> <path>` |
| Isolated test or second instance | Set a separate `BASIC_MEMORY_CONFIG_DIR` per process |

### Network calls a self-hoster should know about

A local install is not fully offline by default:

- **CLI analytics:** the CLI sends fire-and-forget events, without cookies, to an Umami collector. Turn this off with `BASIC_MEMORY_NO_PROMOS=1`; the same setting hides the cloud promo messages ([cli/analytics.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/cli/analytics.py)).
- **Auto-update:** `auto_update` defaults to `true` and checks for updates once a day (`update_check_interval` is 86400 seconds) ([config_models.py#L707-L716](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/config_models.py#L707-L716)). Turn it off to pin a version.
- **Model downloads:** FastEmbed downloads embedding weights the first time it runs, and the optional reranker downloads its own.
- **External embeddings:** if you choose OpenAI or LiteLLM, note text goes to that provider.

## How a note becomes memory

### Direct file edits

1. A human or external tool changes a file under a local project.
2. The watcher or an explicit indexing pass notices its path and content.
3. Markdown parsing produces entity metadata, observations, relations and sections.
4. Reconciliation updates indexed state while preserving stable external identity.
5. Full-text rows and vectors are refreshed; relation resolution links targets that now exist.

A file on disk is not necessarily searchable immediately. `bm reindex` discovers/indexes project files before building embeddings. `bm reindex --embeddings` rebuilds vectors for already indexed entities and deliberately skips file discovery.

Sources: [src/basic_memory/index/watch_coordinator.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/index/watch_coordinator.py), [src/basic_memory/indexing/file_indexer.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/indexing/file_indexer.py), [src/basic_memory/indexing/project_index_workflow.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/indexing/project_index_workflow.py), [docs/semantic-search.md](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/docs/semantic-search.md).

### New path-addressed note writes

The newer `bm_write` path is more specific than the older description “write file, then index”:

```mermaid
sequenceDiagram
    participant A as Agent
    participant T as bm_write / typed client
    participant API as FastAPI write router
    participant S as Mutation service
    participant DB as Database
    participant M as Local materializer
    participant F as Markdown storage
    A->>T: Content + path + optional expected_checksum
    T->>API: POST /v2/projects/{UUID}/knowledge/write
    API->>S: Validate placement and mutation
    S->>DB: Accept Markdown + version + change journal
    DB-->>S: Accepted change or conflict
    S-->>API: Typed outcome
    API->>M: Materialize accepted change
    M-->>API: Schedule work; return accepted response
    API-->>T: Created / updated / refused
    T-->>A: Identity, path and accepted checksum
    M->>F: Write accepted bytes with guards
    M->>DB: Publish status, graph/search updates
    Note over M,DB: Embeddings can complete later
```

This diagram shows the production deferred path. The local adapter runs inline in test mode so tests can inspect file/index state synchronously; production intentionally defers the work. The acceptance record is `NoteContent`: Markdown bytes, a DB version/checksum, file version/checksum, and write status. The write router returns typed outcomes such as already-exists, moved-target, locked-note, and revision-conflict instead of reporting all of them as successful writes.

The returned checksum identifies accepted content. A caller can pass `expected_checksum` on its next write to reject replacement of a newer revision. It is not the same as assuming the disk file has already caught up. The local materializer uses bounded worker queues, routes work for a note to the same worker, and separately queues embeddings. One-shot clients drain pending work before closing; startup recovery retries stuck materializations.

Sources: [src/basic_memory/mcp/tools/write.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/mcp/tools/write.py), [src/basic_memory/mcp/clients/knowledge.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/mcp/clients/knowledge.py), [src/basic_memory/api/v2/routers/note_write_router.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/api/v2/routers/note_write_router.py), [src/basic_memory/services/note_content_writes.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/services/note_content_writes.py), [src/basic_memory/indexing/accepted_note_mutation_runner.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/indexing/accepted_note_mutation_runner.py), [src/basic_memory/index/note_content_materialization.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/index/note_content_materialization.py).

### Consistency and the accepted change journal

Markdown remains the canonical knowledge representation. In file-first reconciliation, the file supplies durable authority. During a DB-first mutation, accepted Markdown in `NoteContent` is operational authority until those same bytes reach storage. Losing accepted bytes is a correctness problem; temporary projection lag is expected.

The accepted change journal and per-project `partition_position` order accepted DB-first mutations. They support consumers such as generated wiki navigation. This baseline does **not** journal every external file change, and its recent-activity feed is still built from search state. Neither the latest `NoteContent` row nor that activity feed is a complete historical revision store or security audit log.

Sources: [docs/DOMAIN_MODEL.md](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/docs/DOMAIN_MODEL.md), [src/basic_memory/runtime/project_partition.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/runtime/project_partition.py), [src/basic_memory/indexing/accepted_note_mutation_runner.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/indexing/accepted_note_mutation_runner.py), [src/basic_memory/services/context_service.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/services/context_service.py).

## Worked example: from Markdown to index

This section follows one hand-written note through the file-edit path, from bytes on disk to graph rows, full-text rows and vectors. It was traced by reading the code at the source baseline, not by running it. Slugs marked "≈" are a reading of the slug function, not captured output.

### The example note

The file `decisions/Storage Decision.md` is created in a project named `research`. It has no frontmatter:

```markdown
# Storage Decision

We picked SQLite for the first release. See [[Backup Plan]].

## Observations
- [decision] Use SQLite for the local index #storage (keeps setup simple)
- [risk] Single writer under heavy agent load

## Relations
- supports [[Offline Mode]]
- implements [[Search Design]] (FTS5 + sqlite-vec)
```

```mermaid
flowchart TD
    Bytes["File bytes + checksum"] --> Same{"Checksum unchanged?"}
    Same -->|yes| Stop["Skip"]
    Same -->|no| Parse["Frontmatter + markdown-it plugins"]
    Parse --> Permalink["Permalink, written back to the file if missing"]
    Permalink --> Graph["entity, observation, relation, note_section rows"]
    Graph --> Resolve["Link resolution"]
    Graph --> FTS["FTS5 rows: 1 entity + N observations + M relations"]
    FTS --> Chunks["Chunks: heading split, 900-character packing"]
    Chunks --> Embed["Embed only changed chunk hashes, store in sqlite-vec"]
```

### Step 1: detect the change

The watcher or `bm reindex` calls `index_current_markdown_file` ([local_dependencies.py#L536](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/index/local_dependencies.py#L536)). It reads the bytes and their storage checksum. If the existing entity already has that checksum, normal indexing stops there, which is why unchanged files cost almost nothing.

### Step 2: parse frontmatter

`parse_markdown_content` ([entity_parser.py#L282](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/markdown/entity_parser.py#L282)) finds no frontmatter and sets `frontmatter_state = "absent"`.

- **The title comes from the file name, not from the `# H1` heading:** here it is `Storage Decision`. A file named `storage-decision.md` would get the title `storage-decision`.
- `type` defaults to `note`.
- `created` and `modified` come from frontmatter when present, and from the file's timestamps otherwise.

### Step 3: extract observations and relations

The body goes through markdown-it with two plugins ([plugins.py#L373-L468](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/markdown/plugins.py#L373-L468)). They tag inline tokens, and `parse()` collects the tags ([entity_parser.py#L175](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/markdown/entity_parser.py#L175)):

| Line | Rule that matches | Result |
| --- | --- | --- |
| `We picked SQLite… See [[Backup Plan]].` | Not a list item, so it is scanned for inline links | Relation `links_to` → `Backup Plan` |
| `- [decision] Use SQLite… #storage (keeps setup simple)` | `[category] text` | Observation with category `decision`, content `Use SQLite for the local index #storage`, tags `storage`, and context `keeps setup simple` |
| `- [risk] Single writer…` | `[category] text` | Observation with category `risk` |
| `- supports [[Offline Mode]]` | List item with one word before `[[` | Relation `supports` → `Offline Mode` |
| `- implements [[Search Design]] (FTS5 + sqlite-vec)` | Same, followed by a single `(…)` | Relation `implements` → `Search Design`, with context `FTS5 + sqlite-vec` |

Rules that are easy to miss:

- **The `## Observations` and `## Relations` headings are a convention only.** The parser does not look at sections. Any line outside a blockquote that has the shape `[category] text` becomes an observation, and so does any line containing a `#hashtag`; a line with a hashtag but no category gets category `note` ([plugins.py#L54-L81](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/markdown/plugins.py#L54-L81)).
- A trailing `(…)` becomes the context. A trailing `@effective(...)` qualifier is parsed as validity time ([plugins.py#L84](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/markdown/plugins.py#L84)).
- Task markers (`[ ]`, `[x]`, `[-]`), timecodes such as `[00:01:02]`, and Obsidian callouts (`> [!info]`) do not create observations.
- An explicit relation needs one word, or a quoted multi-word label, before the first `[[`. Any other sentence containing a wikilink becomes `links_to`, and so does an ordinary `[text](path.md)` link ([plugins.py#L253](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/markdown/plugins.py#L253); [plugins.py#L327](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/markdown/plugins.py#L327)).
- Headings are also scanned into `note_section` rows, with heading path and line and byte offsets, so a note can be read one section at a time.

### Step 4: assign a permalink and rewrite the file

`_normalize_markdown_file` ([batch_indexer.py#L435](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/indexing/batch_indexer.py#L435)) needs a stable address. The note has none, so `resolve_permalink` ([note_preparation.py#L233](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/services/note_preparation.py#L233)) builds one from the path. Because `permalinks_include_project` defaults to `true`, the project slug comes first: `research/decisions/storage-decision`.

The frontmatter was absent, so **the indexer writes frontmatter into the file**. `ensure_frontmatter_on_sync` is on by default, so title and type are added too ([config_models.py#L631-L639](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/config_models.py#L631-L639)):

```yaml
---
title: Storage Decision
type: note
permalink: research/decisions/storage-decision
---
```

That rewrite changes the file's checksum. The indexer keeps both the new checksum and the original sync checksum, so it does not mistake its own rewrite for a user edit. A permalink you write yourself is kept unless another file already owns it. A collision gets a `-1`, `-2` … suffix. Frontmatter that is not valid YAML is never rewritten.

### Step 5: write the graph rows

`_persist_markdown_file` ([batch_indexer.py#L1039](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/indexing/batch_indexer.py#L1039)) creates or updates the rows in [models/knowledge.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/models/knowledge.py):

| Table | Rows for this note |
| --- | --- |
| `entity` | One row with `title`, `note_type`, `permalink`, `file_path`, `checksum`, `mtime`, the frontmatter as JSON, and a stable `external_id` UUID |
| `observation` | Two rows. Each permalink is derived, not stored, for example ≈ `research/decisions/storage-decision/observations/decision/use-sqlite-for-the-local-index-storage`. Content over 200 characters gets a short hash suffix ([knowledge.py#L380](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/models/knowledge.py#L380)) |
| `relation` | Three rows. Each has `from_id` set to this entity, `to_name` set to `Backup Plan`, `Offline Mode` or `Search Design`, and `to_id` set once the target resolves (NULL until then) |
| `note_section` | Three rows: `Storage Decision`, `Observations`, `Relations` |

Link resolution ([link_resolver.py#L372](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/services/link_resolver.py#L372)) tries these in order:

1. A path relative to the source note's folder
2. An exact permalink
3. An exact title; if several notes share it, the one closest to the source
4. The file path
5. The file path with `.md` added

If `Offline Mode` does not exist yet, its relation stays unresolved. It is linked when a matching note appears.

### Step 6: write the full-text search rows

`index_entity_markdown` ([search_service.py#L996](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/services/search_service.py#L996)) deletes and replaces the note's search rows in one transaction. This note gets six rows:

- **One entity row.** Its `content_stems` holds the title (as written, lowercased, and word by word), the full body, the permalink and each path segment (`research`, `decisions`, `storage-decision`), the file path, and the frontmatter tags. Its `content_snippet` holds the body for previews.
- **Two observation rows,** titled like `decision: Use SQLite for the local index…`, each with its `category` and `metadata.tags`.
- **Three relation rows,** titled `Storage Decision -> Offline Mode` once resolved and `Storage Decision` before that, each with `relation_type`, `from_id` and `to_id`.

The SQLite FTS5 table uses `tokenize='unicode61 tokenchars 0x2F'`, which keeps `/` inside tokens so whole paths match, plus prefix indexes of lengths 1–4 ([models/search.py#L137-L167](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/models/search.py#L137-L167)). Postgres uses its own full-text tables with the same row model.

### Step 7: build vectors

Embeddings run on a separate queue, so a note can be found by keyword before it can be found semantically ([semantic_chunking.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/repository/semantic_chunking.py)):

1. Each of the six search rows becomes source text: its title, permalink, category or relation type, and snippet ([semantic_chunking.py#L71](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/repository/semantic_chunking.py#L71)).
2. That text is split at **headings only**, then the sections are packed back together up to 900 characters ([semantic_chunking.py#L178](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/repository/semantic_chunking.py#L178)). This body is about 300 characters, so it becomes one chunk.
3. Each chunk gets the key `type:sha256(text):occurrence` ([semantic_chunking.py#L99](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/repository/semantic_chunking.py#L99)). After an edit, a chunk whose hash has not changed is not embedded again, and an entity fingerprint skips the whole note when nothing changed.
4. Chunks are embedded locally with FastEmbed `bge-small-en-v1.5` (the default) and stored in `sqlite-vec`. On Postgres they go to pgvector or Milvus.

Because observations are embedded as separate rows, hybrid search can match `[decision] Use SQLite…` for a query like "what database did we choose?" even though the word "database" never appears in the note.

### The same note written by an agent

When an agent writes the note with `bm_write`, the order is reversed. The tool prepares the final Markdown, frontmatter included, and accepts it into `note_content` with a version and checksum. The caller gets its answer at that point. A background worker then writes those exact bytes to disk and runs steps 2–7 on them, as described in [New path-addressed note writes](#new-path-addressed-note-writes).

## Search and context retrieval

### Retrieval pipeline

| Stage | What happens | Where to read |
| --- | --- | --- |
| Query shaping | Parse mode, query terms, project/path scope and metadata filters | [src/basic_memory/mcp/tools/ranked_search.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/mcp/tools/ranked_search.py); [src/basic_memory/schemas/search.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/schemas/search.py) |
| Lexical candidates | SQLite full-text search or Postgres full-text retrieval | [src/basic_memory/repository/sqlite_search_repository.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/repository/sqlite_search_repository.py); [src/basic_memory/repository/postgres_search_repository.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/repository/postgres_search_repository.py) |
| Semantic candidates | Embed query; retrieve similar chunks through configured vector index | [src/basic_memory/repository/search_reader.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/repository/search_reader.py); [src/basic_memory/repository/embedding_provider_factory.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/repository/embedding_provider_factory.py) |
| Fusion | Combine lexical and vector evidence | [docs/semantic-search.md](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/docs/semantic-search.md); [src/basic_memory/repository/search_reader.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/repository/search_reader.py) |
| Optional reranking | Cross-encoder rescores candidate documents | [src/basic_memory/repository/rerank_provider_factory.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/repository/rerank_provider_factory.py) |
| Result shaping | Return bounded previews and matching chunks; read full notes separately | [src/basic_memory/services/search_service.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/services/search_service.py); [src/basic_memory/mcp/tools/ranked_search.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/mcp/tools/ranked_search.py) |
| Context expansion | Follow relations from the chosen note or pattern, with depth/time/page bounds | [src/basic_memory/services/context_service.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/services/context_service.py); [src/basic_memory/mcp/tools/context.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/mcp/tools/context.py) |

Vectors are computed from chunks. Each search row (entity, observation or relation) is split at headings only, and the sections are packed back together up to 900 characters. Bullets are never chunks of their own; facts get their own vectors through their observation and relation rows. A section over the limit is split at line boundaries, and only a single line longer than 900 characters is split with a sliding window that overlaps by 120 characters. Chunks whose hash has not changed are not embedded again. Hybrid fusion uses `max(vector, normalized_fts) + 0.3 * min(vector, normalized_fts)`. It preserves the strongest signal and rewards agreement; it is not reciprocal-rank fusion.

SQLite uses `sqlite-vec`. Postgres defaults to pgvector, with optional Milvus through `basic-memory[milvus]`. Selecting Milvus does not move all persistence out of SQL: the SQL manifest still controls which chunks are current and ready. Pending or stale external vectors must not become visible search results.

`bm_context` expands a graph; it does not automatically synthesize an answer with an LLM. Its current tool contract bounds depth to 1–5 and defaults `since` to seven days, so missing older related items may reflect that filter rather than missing notes.

Changing embedding identity or dimensions requires a vector rebuild; changing reranking does not. Measure relevance and latency before upgrading models. The public extension points already support much of the retrieval tuning sometimes described as cloud value.

Sources: [docs/semantic-search.md](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/docs/semantic-search.md), [src/basic_memory/repository/semantic_chunking.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/repository/semantic_chunking.py), [src/basic_memory/repository/semantic_vector_sync.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/repository/semantic_vector_sync.py), [src/basic_memory/repository/semantic_vector_index.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/repository/semantic_vector_index.py), [src/basic_memory/mcp/tools/context.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/mcp/tools/context.py).

## Local and cloud routing

The normal local route is `MCP tool → typed client → local ASGI app → v2 router → service/workflow → repository/storage`. The cloud route uses an authenticated HTTP client to `cloud_host/proxy`; client factories can inject another runtime. Routes carry project external UUIDs, not mutable display names.

At this baseline, `get_client()` applies: **injected factory → explicit route flags → per-project mode → workspace selector → local default**. An explicit hosted workspace must not silently become a local operation. Authentication is prepared when the cloud client is created. Keep transport routing distinct from global runtime lifecycle.

**Documentation mismatch:** `docs/ARCHITECTURE.md` describes standard runtime resolution as TEST then LOCAL, but actual [src/basic_memory/runtime/mode.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/runtime/mode.py) checks `BASIC_MEMORY_CLOUD_MODE` between them. The code therefore resolves **TEST → CLOUD when the environment flag is true → LOCAL**. This runtime mode controls local indexing lifecycle; per-project cloud routing is separate.

Also distinguish three meanings of “sync”:

| Meaning | What it does |
| --- | --- |
| Local reconciliation | Brings disk content and derived DB/index state into agreement. |
| Current cloud push/pull | Additive byte transfer. Differing files are conflicts; destination-only files remain. No deletion propagation or three-way baseline. |
| Deprecated mirror/bisync | Older rclone mirror operations that can propagate deletion; not the recommended path and refused for Team workspaces. |

Personal cloud transfers use rclone/object storage, while Team transfers use the service's WebDAV surface. Public client code is not evidence that changing `cloud_host` turns an arbitrary MCP server into a compatible cloud control plane.

Sources: [src/basic_memory/mcp/async_client.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/mcp/async_client.py), [src/basic_memory/runtime/mode.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/runtime/mode.py), [src/basic_memory/mcp/project_context.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/mcp/project_context.py), [src/basic_memory/cli/commands/cloud/project_sync.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/cli/commands/cloud/project_sync.py), [src/basic_memory/cli/commands/cloud/transfer.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/cli/commands/cloud/transfer.py), [docs/cloud-cli.md](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/docs/cloud-cli.md).

## Sharing across developers and teams

Memory is shared **one project at a time**. A project is a single collection of notes, and graph edges never cross from one project to another. To share memory, everyone's AI client has to point at the **same copy** of a project. There are three ways to arrange that.

### Hosted Team workspace (paid)

The vendor keeps one copy of each team project: Markdown files in storage, a database and the indexes. Members reach it in two ways:

- **Through an AI client.** Each developer's agent connects to the hosted MCP endpoint, or a local project is switched to cloud routing with `bm project set-cloud <name>`. Every agent then reads and writes the same database, so a decision saved by one person's agent can be found by a teammate's agent right away. Requests carry an `X-Workspace-ID` header to pick the team workspace.
- **Through local files.** A developer who wants the notes on disk, for an editor or Obsidian, uses `bm cloud pull` and `bm cloud push`. For Team workspaces these run over WebDAV, and the service checks per-project access.
  - Both commands are **additive**: they never delete anything on the destination.
  - A file that differs on both sides **stops the transfer by default**, like a rejected `git push`. Choose an outcome with `--on-conflict keep-local | keep-cloud | keep-both`; `keep-both` writes a `name.conflict-<date>.md` copy.
  - The deprecated mirror commands (`bm cloud sync`, `bm cloud bisync`) refuse Team workspaces, because a mirror can delete a teammate's files.

**Concurrent edits** go through checksum guards. A write that passes `expected_checksum` is refused if someone else changed the note first, instead of silently overwriting it. On cloud writes, the server also stamps `created_by` and `updated_by` into the note's frontmatter from the caller's identity.

Membership, roles, isolated per-team storage, SSO and audit all live in the hosted service. None of them is in the public repository.

### Self-hosted shared server (free)

Run one `bm mcp --transport streamable-http` instance behind an authenticating gateway (see [Remote access and a small web editor](#remote-access-and-a-small-web-editor)), and connect every developer's agent to it. This works like the hosted model: one database, changes visible immediately, and the same checksum protection. Two things are missing:

- **No per-user permissions.** The core has no identities or access lists, so anyone the gateway admits can read and write every project on that server. Run one server per team, or give each team its own project, if you need separation.
- **No authorship by default.** In local mode, `created_by` and `updated_by` are ordinary frontmatter that agents may or may not fill in. To record who wrote what, the gateway has to pass along each caller's identity.

### Git repository of notes (free)

Each developer clones a shared repository of Markdown files and registers the clone as a local project, for example `bm project add team ~/team-notes`. Each person's Basic Memory watches its own clone and builds a private index. Notes move between developers with ordinary `git pull` and `git push`.

- **Advantages:** Git provides history, review and merge conflicts, and nothing needs hosting.
- **Disadvantages:**
  - A teammate's note is not visible until you pull.
  - Every machine indexes and embeds the notes separately.
  - Agents on different machines can create overlapping notes without noticing.
- **Practical rules:**
  - Commit only the notes. Never commit `~/.basic-memory/memory.db`.
  - The indexer writes `permalink`, plus `title` and `type`, into any note that lacks them (see [Step 4](#step-4-assign-a-permalink-and-rewrite-the-file)). Commit those frontmatter changes once, or every machine will produce the same diff.

### Choosing a model

| Need | Model |
| --- | --- |
| Agents see each other's notes immediately, with roles and SSO | Hosted Team workspace |
| Changes visible immediately, one trusted group, no subscription | Self-hosted shared server |
| Review, history and offline work matter more than seeing changes immediately | Git repository of notes |

The models can be combined. For example, a shared server can hold the live memory while a scheduled job commits its notes directory to Git for history and backup (see [History and snapshots](#history-and-snapshots)).

Sources: [docs/cloud-cli.md](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/docs/cloud-cli.md), [src/basic_memory/services/note_authorship.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/services/note_authorship.py), [src/basic_memory/cli/commands/cloud/webdav_transfer.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/cli/commands/cloud/webdav_transfer.py), [src/basic_memory/cli/commands/cloud/shares.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/cli/commands/cloud/shares.py), [Teams documentation](https://docs.basicmemory.com/teams/about).

## Codebase map and reading order

Read in this order to follow one operation rather than trying to understand every module first:

| Order | Area | Responsibility |
| --- | --- | --- |
| 1 | [docs/DOMAIN_MODEL.md](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/docs/DOMAIN_MODEL.md); [docs/ARCHITECTURE.md](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/docs/ARCHITECTURE.md) | Vocabulary, authority and dependency direction |
| 2 | [src/basic_memory/config_models.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/config_models.py); [src/basic_memory/config.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/config.py) | Validated settings and config access |
| 3 | [src/basic_memory/mcp/tools/write.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/mcp/tools/write.py); [src/basic_memory/mcp/tools/ranked_search.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/mcp/tools/ranked_search.py) | User-facing tool behavior |
| 4 | [src/basic_memory/mcp/clients](https://github.com/basicmachines-co/basic-memory/tree/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/mcp/clients); [src/basic_memory/mcp/async_client.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/mcp/async_client.py) | Typed HTTP contracts and routing |
| 5 | [src/basic_memory/api/v2/routers](https://github.com/basicmachines-co/basic-memory/tree/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/api/v2/routers) | API boundaries and dependencies |
| 6 | [src/basic_memory/services](https://github.com/basicmachines-co/basic-memory/tree/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/services) | Note preparation, mutation, reads, search, context, files and projects |
| 7 | [src/basic_memory/indexing](https://github.com/basicmachines-co/basic-memory/tree/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/indexing) | Portable accept/materialize/reconcile/index workflows |
| 8 | [src/basic_memory/index](https://github.com/basicmachines-co/basic-memory/tree/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/index) | Local watcher, schedulers, storage and materialization adapters |
| 9 | [src/basic_memory/runtime](https://github.com/basicmachines-co/basic-memory/tree/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/runtime) | Runtime capability contracts, payloads and planners |
| 10 | [src/basic_memory/repository](https://github.com/basicmachines-co/basic-memory/tree/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/repository); [src/basic_memory/models](https://github.com/basicmachines-co/basic-memory/tree/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/models); [src/basic_memory/alembic](https://github.com/basicmachines-co/basic-memory/tree/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/alembic) | SQL operations, persistence models and migrations |
| 11 | [src/basic_memory/markdown](https://github.com/basicmachines-co/basic-memory/tree/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/markdown); [src/basic_memory/picoschema](https://github.com/basicmachines-co/basic-memory/tree/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/picoschema) | Markdown semantics and schemas |
| 12 | [tests](https://github.com/basicmachines-co/basic-memory/tree/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/tests); [test-int](https://github.com/basicmachines-co/basic-memory/tree/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/test-int); [benchmarks](https://github.com/basicmachines-co/basic-memory/tree/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/benchmarks) | Contracts, integrated behavior and measurement |

Agent packaging lives in [plugins](https://github.com/basicmachines-co/basic-memory/tree/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/plugins), [skills](https://github.com/basicmachines-co/basic-memory/tree/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/skills) and [integrations](https://github.com/basicmachines-co/basic-memory/tree/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/integrations). There are Python and host-specific packages; changing a copied skill or manifest may require package checks beyond Python tests.

## Developer extension recipes

### Add an MCP operation

1. Define the user-level input, output and refusal contract. Decide project resolution and whether the tool changes canonical state.
2. Put the tool in `src/basic_memory/mcp/tools/`, register it in `tools/__init__.py`, and set truthful read-only/destructive/idempotency hints.
3. Follow the current `open_project_target` pattern for the newer note tools. Older tools use `get_project_client`; preserve correct workspace/project authorization rather than manually constructing auth headers.
4. Put HTTP transport in a typed client and domain behavior in a service/workflow. Do not add direct SQL or storage writes to the MCP wrapper.
5. Add a manual page and focused contract tests. Check local and remote routing, malformed arguments, ambiguous identifiers, and stable response shape.

Starting points: [src/basic_memory/mcp/tools/write.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/mcp/tools/write.py), [src/basic_memory/mcp/note_targets.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/mcp/note_targets.py), [src/basic_memory/mcp/clients/knowledge.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/mcp/clients/knowledge.py), [tests/mcp/test_tool_bm_write.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/tests/mcp/test_tool_bm_write.py).

### Change note semantics or persistence

Follow the change through Markdown parsing → prepared bytes → accepted content → file materialization → graph/search projections → reads and serialization. Preserve external identity, semantic timestamps and project boundaries. Schema changes require Alembic migrations. Do not maintain one Markdown formatter for API writes and another incompatible formatter for workers.

Exercise stale-checksum refusal, duplicate paths, move/delete races, external file changes, and interrupted materialization. Read the repository's engineering instructions before implementation; the current source has strong consistency rules around canonical content and permits projection lag.

Starting points: [src/basic_memory/services/note_preparation.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/services/note_preparation.py), [src/basic_memory/indexing/accepted_note_mutation_runner.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/indexing/accepted_note_mutation_runner.py), [src/basic_memory/indexing/note_materialization_runner.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/indexing/note_materialization_runner.py), [docs/ENGINEERING_STYLE.md](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/docs/ENGINEERING_STYLE.md), [AGENTS.md](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/AGENTS.md).

### Tune retrieval or add a provider

Try configuration first: `semantic_embedding_provider`, `semantic_embedding_model`, `semantic_embedding_api_base`, `semantic_embedding_dimensions`, `reranker_enabled`, and `reranker_provider`. Default FastEmbed runs locally; OpenAI and experimental LiteLLM adapters enable other endpoints. Rebuild embeddings after model/identity changes.

For a new provider, implement the narrow embedding/reranker/vector-index contract and wire its factory. A vector-store adapter must preserve project isolation, manifest ownership, pending/ready visibility, idempotent retries and cleanup behavior. Replacing nearest-neighbor storage should not replace Markdown ownership or SQL repositories.

Starting points: [src/basic_memory/repository/embedding_provider.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/repository/embedding_provider.py), [src/basic_memory/repository/embedding_provider_factory.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/repository/embedding_provider_factory.py), [src/basic_memory/repository/rerank_provider.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/repository/rerank_provider.py), [src/basic_memory/repository/semantic_vector_index.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/repository/semantic_vector_index.py), [src/basic_memory/repository/milvus_index.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/repository/milvus_index.py).

## Reimplementing selected paid capabilities

The following are **proposed independent designs**, not claims about undisclosed vendor internals. Reuse the free core where it already solves the problem; implement a surrounding service for the convenience you actually need.

### Summary: paid feature to self-built replacement

| Paid feature | Free building blocks already in core | What you build | Relative effort |
| --- | --- | --- | --- |
| Remote MCP endpoint | `bm mcp --transport streamable-http`, Docker image | Always-on host plus an authenticating gateway or private network | Low |
| Per-note file history | Markdown files, accepted checksums | Git commits on a schedule or at each write | Low |
| Snapshots and restore | Notes directory, `memory.db`, `bm reindex` | Scheduled backups and a tested restore procedure | Low |
| Cross-device access | One authoritative server | Point every client at that server instead of syncing replicas | Low to medium |
| Public share links | v2 read API, stable entity IDs | Token table, read-only render endpoint, revocation | Medium |
| Web editor | v2 read/write/search API, `expected_checksum` | Browser UI with conflict handling | Medium |
| `bm cloud` against your own server | Public client contract (see [Hosted API surface](#hosted-api-surface-used-by-the-public-client)) | A server that implements the endpoints you need | Medium to high |
| Teams, roles, SSO, audit | Project scoping, workspace routing headers | Identity provider, ACL enforcement on every path, audit log | High |
| Live collaboration, comments, Pocketbook | Markdown storage, CriticMarkup-compatible text | Collaboration engine, review UI, MCP App resource | High |

### Remote access and a small web editor

For personal use, run one always-on core instance with persistent notes/config/database. The public `bm mcp --transport streamable-http --host 127.0.0.1 --port 8000` already provides the MCP transport. Add an authenticated HTTPS gateway if remote clients need access. The CLI implementation explicitly states its HTTP transports have no inbound authentication; host/origin protection is not user authentication. Keep both MCP and any REST listener behind the chosen access boundary.

**Docker warning:** the published image runs `basic-memory mcp --transport sse --host 0.0.0.0 --port 8000` ([Dockerfile#L62](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/Dockerfile#L62)), and [docker-compose.yml](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/docker-compose.yml) publishes `8000:8000`. Anyone who can reach that port can read and change every note, with no login. Bind it to loopback (`127.0.0.1:8000:8000`), or keep it on a private Docker network that only the gateway can reach. See [docs/Docker.md](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/docs/Docker.md).

Two access designs that are workable for one person:

| Design | How | Fits |
| --- | --- | --- |
| Private network | Reach the loopback-bound server over a VPN or mesh network, through a local port forward or a reverse proxy that listens only on the private interface | Desktop and CLI agents on your own devices |
| Public HTTPS gateway | A reverse proxy that terminates TLS and requires authentication before forwarding to the loopback MCP port. OAuth is needed for hosted connectors | Hosted AI clients that need an internet-reachable URL |

For a browser editor, build project/file browsing, Markdown read/write and search against a backend that calls the v2 API. Use accepted checksums for stale-edit protection and show materialization/conflict states when they affect the user. Start with one writer per note or explicit conflict resolution. Simultaneous editing requires a separate collaboration design; a textarea plus autosave is not equivalent.

Compatibility with a local client over a private network does not establish compatibility with hosted ChatGPT/Claude connectors. Those clients may need internet-reachable HTTPS, OAuth discovery and consent flows. Treat connector compatibility as its own acceptance test.

Public seams: [src/basic_memory/cli/commands/mcp.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/cli/commands/mcp.py), [src/basic_memory/api/app.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/api/app.py), [src/basic_memory/api/v2/routers/note_write_router.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/api/v2/routers/note_write_router.py), [src/basic_memory/runtime/note_content_responses.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/runtime/note_content_responses.py).

### Cross-device access and synchronization

The lowest-complexity design is several clients querying **one authoritative server**, avoiding independent writable replicas. If local files are required, add deliberate file replication and reconcile each local index from its files. Do not synchronize a live SQLite DB file between machines.

A robust independent synchronizer needs a per-path baseline/checksum, rename and deletion semantics, conflict copies, ignore rules, interrupted-transfer recovery and atomic writes. Timestamp-only last-writer-wins can discard edits. The current cloud transfer vocabulary and tests are useful references, but vendor `bm cloud` commands expect vendor auth, workspace and storage contracts.

Public seams: [src/basic_memory/cli/commands/cloud/transfer.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/cli/commands/cloud/transfer.py), [src/basic_memory/cli/commands/cloud/webdav_transfer.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/cli/commands/cloud/webdav_transfer.py), [tests/cli/cloud/test_webdav_transfer.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/tests/cli/cloud/test_webdav_transfer.py), [src/basic_memory/indexing/change_detector.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/indexing/change_detector.py).

### History and snapshots

The hosted [File History](https://docs.basicmemory.com/cloud/file-history) uses storage object versions and restores content as a new version. A personal alternative can capture immutable Markdown revisions in Git or content-addressed storage, recording entity ID, path, actor/source, checksum and timestamp. Save the revision at the accepted-write boundary if every accepted edit must be retained; periodically snapshotting materialized files can miss intermediate versions. External file edits need their own capture path.

A minimal Git-based version, run on a schedule from the notes directory:

```bash
git -C ~/memory-notes add -A
git -C ~/memory-notes diff --cached --quiet || git -C ~/memory-notes commit -q -m "snapshot $(date -u +%Y-%m-%dT%H:%M:%SZ)"
```

`git log -p -- <note>.md` then shows a note's history, and `git restore --source=<commit> -- <note>.md` brings back an old version. If the file watcher is running, it picks up the restored file; otherwise run `bm reindex`. A schedule can miss short-lived intermediate versions. To keep every accepted write, commit from a hook at the accepted-write boundary instead.

For snapshots, add scheduled immutable backups of the notes and required configuration plus an appropriate database backup. Protect recoverable accepted-but-unmaterialized content: copying only the files can omit it. Use database-consistent backup methods, such as `sqlite3 ~/.basic-memory/memory.db ".backup '<dest>.db'"` for SQLite or `pg_dump` for Postgres, rather than copying a live database file. Because the database is derived, a restore can also bring back the notes and then run `bm reindex`. That is slower but simpler. Any identifiers that live only in the database can change in that case, so anything you build on top of them, such as share tokens, also needs a backup. Test restoration into a separate directory and database. The vendor's [Snapshots](https://docs.basicmemory.com/cloud/cloud-snapshots) cover broader recovery than one-note history; independently rebuilding that outcome requires a restore workflow, not just retaining old blobs.

Public seams: [src/basic_memory/runtime/project_partition.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/runtime/project_partition.py), [src/basic_memory/indexing/accepted_note_mutation_runner.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/indexing/accepted_note_mutation_runner.py), [src/basic_memory/index/note_content_materialization.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/index/note_content_materialization.py). The current accepted-change journal is useful ordered evidence, but it is not a ready-made all-version archive.

### Sharing, teams and collaboration

| Desired outcome | Proposed independent implementation | Main difficulty |
| --- | --- | --- |
| Public note link | Random revocable token bound to stable entity ID; sanitized read-only HTML/raw endpoint | Authorize creation, control linked-note/asset exposure, invalidate revoked content |
| Team knowledge | Identity provider, workspace membership, project ACLs enforced on every API and MCP access | Tenant selection must be authorized; a header alone is not permission |
| Live editing | Collaborative document engine with a defined Markdown serialization/save boundary | Reconcile concurrent agent writes and preserve accepted versions |
| Comments/suggestions | Portable review syntax plus editor widgets and author/permission checks | Stable anchors, attribution and safe accept/reject under concurrent edits |
| In-chat UI | An MCP App resource and UI bridge calling authorized operations | Client support, resource policy and host-specific integration |
| SSO/audit | Identity federation plus durable security events around authorized operations | Full coverage, retention and administrative controls |

The documented hosted behaviors provide useful acceptance criteria: [Shared Notes](https://docs.basicmemory.com/cloud/shared-notes) has revocable public read-only links; [Comments and Suggestions](https://docs.basicmemory.com/cloud/comments-and-suggestions) uses CriticMarkup; [Pocketbook](https://docs.basicmemory.com/cloud/mcp-app) adds an interactive UI to the cloud connector. These are separate surfaces from ordinary core note CRUD.

For a personal replacement, team billing, seat accounting and enterprise controls can usually wait. If team access becomes necessary, introduce an explicit authorization layer; the public core's project-scoped repositories and workspace routing do not establish a complete multi-user permission system. The [Teams documentation](https://docs.basicmemory.com/teams/about) describes isolated hosted databases/storage and membership around projects.

### Option: a server the stock `bm cloud` CLI can talk to

Instead of writing new client tools, you can implement the [hosted API surface](#hosted-api-surface-used-by-the-public-client) yourself and point the CLI at it with `BASIC_MEMORY_CLOUD_HOST=https://<your-host>`. Start small:

1. **Authentication:** accept `Authorization: Bearer <key>` and check it against keys you issue, then save a key with `bm cloud api-key save`. API keys take priority over OAuth in the client, so you do not need to run the WorkOS device flow.
2. **`/proxy/health` and `/proxy/...`:** strip the `/proxy` prefix and forward authenticated requests to a core FastAPI app (`basic_memory.api.app`, whose routes start at `/v2/projects/{project_id}`) running behind the gateway. For a single user the core API needs no changes. Several tenants would need one isolated core instance or database each.
3. **`/workspaces/`:** if you use workspace routing, return one workspace in the `WorkspaceListResponse` shape.
4. **`/api/shares` and `/api/bucket-snapshots`:** add only the features you want. Each has a small CRUD contract that the CLI code above shows.
5. **Return `403 {"detail": {"error": "subscription_required"}}`** for anything you have not built, so the CLI fails with a clear message.

Limits: this approach follows the client at one commit, and the vendor can change the contract in any release. `bm cloud login`, Team WebDAV transfers and the web editor need more work. Test against the exact CLI version you run, and pin it.

### Reuse and licensing boundary

The repository declares AGPL-3.0-or-later; copied/adapted code remains subject to that license. Read [LICENSE](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/LICENSE), including its network-use provisions, before choosing a distribution or hosted-service design. This guide's implementation proposals do not establish permission to reuse a separate hosted frontend, its branding, or other code absent from this checkout. A personal service also has operating costs even when its software has no subscription fee.

## A practical implementation roadmap

This is an engineering recommendation based on the source boundaries above, ordered by dependency rather than speculative effort estimates.

| Phase | Build | Concrete completion criterion |
| --- | --- | --- |
| 0. Establish core | Local project, MCP client, search and recovery fixture | Save → search → read works; direct file edit becomes retrievable; restore fixture works |
| 1. Personal remote service | One persistent server, authenticated access, restart recovery | Two clients see the same notes; unauthenticated requests fail; accepted writes survive restart |
| 2. Recovery | Immutable history, scheduled backups and restoration | Recover a previous note and a deleted folder without damaging current content |
| 3. Web editor | Browse/read/write/search with checksum conflict handling | A stale browser save refuses instead of overwriting a newer agent edit |
| 4. Optional replicas | File sync with baseline, deletions and explicit conflicts | Offline edits, concurrent edits and interrupted transfers preserve both sides |
| 5. Optional sharing/team/UI | Revocable links, project ACLs, then live editing or MCP App | Permission changes affect reads/search/context/assets; concurrent edits remain recoverable |

For the common goal “my own memory accessible from multiple agents,” phases 0–2 provide most of the foundation. Better retrieval should first use the existing embedding/reranking configuration rather than a rewrite. A full clone of the paid team application expands scope into identity, collaboration and operations.

## Testing and debugging

### Development setup and verification

In a development copy of the upstream project, Python 3.12+ and `uv` are required. The root justfile is the command reference:

```bash
just install
# Focused checks after changing a tool or write contract:
BASIC_MEMORY_ENV=test uv run pytest -p pytest_mock --no-cov --import-mode=importlib \
  tests/mcp/test_tool_bm_write.py tests/mcp/test_note_writes.py
just test-smoke
just doctor
# Broader checks when the change requires them:
just typecheck
just test-sqlite
just test-postgres
# Agent packaging changes:
just package-check
```

Postgres tests use testcontainers and require Docker. `just doctor` uses an isolated temporary HOME/config and exercises a file/DB loop; it is diagnostic, not a repair command for an existing project. The regular integration recipes exclude semantic and benchmark markers, so retrieval-quality work needs the dedicated semantic tests/benchmarks as well. This documentation task did not run upstream application tests or contact a paid endpoint.

### Useful contract tests

| Symptom/change | Trace first | Source tests |
| --- | --- | --- |
| Note exists but search misses it | File discovery → entity row → FTS row → vector manifest/status | [tests/indexing/test_file_indexer.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/tests/indexing/test_file_indexer.py); [tests/services/test_semantic_search.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/tests/services/test_semantic_search.py) |
| Write succeeds but file lags | Accepted checksum/status → worker queue → storage guard → recovery | [tests/cloud/test_note_content_materialization.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/tests/cloud/test_note_content_materialization.py); [tests/indexing/test_note_materialization_runner.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/tests/indexing/test_note_materialization_runner.py) |
| Newer edit overwritten | Expected checksum, CAS and materialization generation | [tests/repository/test_note_content_repository.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/tests/repository/test_note_content_repository.py); [tests/mcp/test_tool_bm_write.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/tests/mcp/test_tool_bm_write.py) |
| Graph relation disappears or fails to resolve | Source Markdown → unresolved target text → resolution | [tests/indexing/test_relation_resolution.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/tests/indexing/test_relation_resolution.py); [tests/services/test_context_service.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/tests/services/test_context_service.py) |
| Wrong local/cloud target | Project/workspace selection and client routing precedence | [tests/mcp/test_async_client_modes.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/tests/mcp/test_async_client_modes.py); [tests/mcp/test_async_client_force_local.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/tests/mcp/test_async_client_force_local.py) |
| Retrieval ranking regresses | Mode, filters, embedding identity, fusion and reranking | [tests/repository/test_rerank_pipeline.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/tests/repository/test_rerank_pipeline.py); [tests/repository/test_stable_rerank_pagination.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/tests/repository/test_stable_rerank_pagination.py) |
| Schemas behave unexpectedly | Parsed schema and inference/validation rules | [tests/picoschema/test_inference.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/tests/picoschema/test_inference.py); [tests/picoschema/test_validator.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/tests/picoschema/test_validator.py) |
| Generated navigation stale | Journal coverage, materialization watermark and projector state | [tests/indexing/test_wiki_projector.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/tests/indexing/test_wiki_projector.py); [tests/cli/test_wiki_command.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/tests/cli/test_wiki_command.py) |
| File transfers conflict | Compare content and strategy; do not assume timestamps establish a baseline | [tests/cli/cloud/test_project_sync_command.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/tests/cli/cloud/test_project_sync_command.py); [tests/cli/cloud/test_webdav_transfer.py](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/tests/cli/cloud/test_webdav_transfer.py) |

For a self-hosted extension, add failure-oriented checks: crash after acceptance but before file write; duplicate job delivery; disk full; stale browser checksum; external edit during materialization; tenant mismatch; revoked share; backup restore with pending content. These test the boundaries that a normal happy-path CRUD demo misses.

Sources: [AGENTS.md](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/AGENTS.md), [justfile](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/justfile), [tests/README.md](https://github.com/basicmachines-co/basic-memory/blob/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/tests/README.md).

## Tradeoffs and limits

- **Portable content, more synchronization work.** Markdown is easy to inspect and export, but file state, accepted state and derived indexes must converge.
- **No automatic perfect memory.** Capture policy and retrieval quality depend on the client workflow and the notes actually written. Similarity is not a truth or duplicate detector.
- **Eventual consistency is explicit.** Graph/vector/file status may trail acceptance. Preserve accepted bytes while allowing projections to catch up.
- **SQLite simplifies one deployment.** Its single-writer constraints still matter; bounded workers reduce contention. Postgres and external vector stores add operating work.
- **Cache state needs invalidation.** Optional Redis read caching is public code; inspect [src/basic_memory/read_cache](https://github.com/basicmachines-co/basic-memory/tree/4bcfc0665744960f514a0ff61f4f432aa8cfe54f/src/basic_memory/read_cache) rather than assuming TTL alone guarantees freshness.
- **History, activity and audit are different.** Latest accepted content supports coordination; search-based recent activity supports discovery; full revisions and security events need separate retention contracts.
- **A self-hosted core is smaller than a managed team product.** Hosting, authentication, backups, upgrades, multi-user permissions, collaboration and client onboarding remain real work.

These are interpretations of the linked contracts. They should be rechecked against source and tests when upgrading.

## Evidence and maintenance

Source evidence is pinned to the inspected commit. Current hosted behavior was checked through official pricing, cloud, Teams, history, snapshots, sharing, review and MCP App documentation linked above. The complete hosted backend/frontend was not inspected, so proposed substitutes are labeled as designs rather than vendor implementation facts. The hosted endpoint table and the enforcement description come from the public client code only. Recheck them first after an upgrade, because they are the part a self-built server depends on most.

Two discrepancies matter when maintaining this guide: the README's beta pricing differs from the current pricing page, and the runtime mode implementation has a CLOUD environment branch missing from the architecture document's simplified resolution example. Prefer implementation/tests for behavior and current official plans for subscription terms. Record a new commit baseline and verification date on the next substantive update.
