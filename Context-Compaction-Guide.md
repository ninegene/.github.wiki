# Context Compaction Guide

| Field | Value |
| --- | --- |
| Category | Documentation |
| Tags | ai-agents, claude-code, codex, context-window, compaction, developer-guide |
| Status | published |
| Created by | Anthropic — Claude Opus 5.5 |
| Date created | 2026-11-21 |
| Last updated | 2026-11-21 |

A guide for developers who use Claude Code or Codex for long sessions. It explains what context compaction is, how each tool decides when to compact, which settings control it, what research says about a good threshold, and how to keep important instructions from getting lost when a conversation is summarized. Settings and defaults were checked against the Claude Code documentation and the Codex source on 2026-11-21; both tools change often, so check the current versions before relying on a number here.

## Table of contents

- [At a glance](#at-a-glance)
- [What compaction is](#what-compaction-is)
- [Why it matters](#why-it-matters)
- [How Claude Code compacts](#how-claude-code-compacts)
- [How Codex compacts](#how-codex-compacts)
- [Context windows by model](#context-windows-by-model)
- [Choosing a threshold](#choosing-a-threshold)
- [Configure Claude Code](#configure-claude-code)
- [Configure Codex](#configure-codex)
- [Keep instructions across compaction](#keep-instructions-across-compaction)
- [Day-to-day habits](#day-to-day-habits)
- [Troubleshooting](#troubleshooting)
- [Sources](#sources)

## At a glance

| Tool | Default trigger | Main setting | Suggested starting value |
| --- | --- | --- | --- |
| Claude Code, 1M-context models | About 967K tokens | `autoCompactWindow` (tokens) | `400000` |
| Claude Code, 200K-context models | At the model's limit | `autoCompactWindow` or `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` | Leave the default, or about 70–80% |
| Claude Code cloud sessions | Set by the platform | `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | Same token count as local |
| Codex | 90% of the model's context window | `model_post_turn_compact_threshold_percent` | `70`–`80` |

The key point: **a percentage means different things on different models.** On a 1M-token model, 70% is about 677K tokens, far more than most tasks need. Think in tokens when the window is large.

## What compaction is

An AI coding agent sends the whole conversation to the model on every turn: the system prompt, instruction files such as `AGENTS.md` or `CLAUDE.md`, your messages, its replies, every file it read and every command output. This is the **context window**, and every model has a maximum size for it.

When the conversation gets close to a limit, the agent **compacts** it. It asks the model to write a structured summary of the conversation so far, then replaces the old messages with that summary and continues the same task. Compaction lets one session run far longer than the window would otherwise allow.

Compaction is lossy. The summary keeps what the model judges important at that moment. Details it leaves out, such as an exact error message, a rule you gave in passing, or why a decision was made, are gone from the working context.

There are two kinds:

- **Automatic compaction** runs when usage crosses a threshold.
- **Manual compaction** runs when you type `/compact`. In Claude Code you can add a focus, such as `/compact keep the failing test output and the migration plan`.

## Why it matters

Two problems pull in opposite directions.

**Long context lowers quality ("context rot").** Research across many models shows accuracy falls as input length grows, even well inside the advertised window, and information in the middle of a long context is used less reliably than information at the start or end. In one study, frontier models missed subtly dangerous coding-agent actions 2–30× more often when the action came after 800K tokens of normal activity. A long context also costs more per turn and responds more slowly.

**Each compaction loses some instructions.** Studies of compaction in agents found:

- The first summary dropped about a third of the task's anti-cheating rules on average, and each later compaction lost more.
- Instructions about *how* to work and what to avoid were dropped about 6× more often than descriptions of *what* to build.
- Rule violations rose from 0% to 30% after compaction (59% for some models), but stayed at 0% when the rule survived in the summary.
- On long-horizon benchmarks, the threshold made no measurable difference for 1M-context models, while the model with the smallest window did worse when it compacted earlier.

So the goal is not "compact as early as possible". Compact before the context is long enough to hurt quality, and protect the instructions that compaction tends to drop.

## How Claude Code compacts

Claude Code compacts when the conversation fills the **auto-compact window**, a token count that defaults to:

| Session | Default |
| --- | --- |
| Models with a native 1M window (Fable models, Sonnet 5 and later, Haiku 5.5, Opus 4.7 and later) | About 967K tokens |
| Sonnet 4.6 and Opus 4.6 without the `[1m]` variant | The 200K boundary |
| `CLAUDE_CODE_DISABLE_1M_CONTEXT=1` set | The 200K boundary |
| Cloud sessions | Partway through the window, set by the platform |

After compaction, Claude Code reloads several things from disk instead of relying on the summary:

| Reloaded or kept | Summarized away |
| --- | --- |
| System prompt and output style | Your earlier messages and its replies |
| Project-root `CLAUDE.md` and rules without `paths:` | Rules with `paths:` and nested `CLAUDE.md` (reloaded only when a matching file is touched again) |
| Auto memory | Context that hooks added earlier |
| The plan written in plan mode | Instructions you gave only in chat |
| Up to five recently changed files it read or edited (files over 5,000 tokens come back as a path only) | |
| Invoked skill bodies, up to 5,000 tokens each and 25,000 in total | |
| Output of `SessionStart` hooks that match `compact` | |

Background commands and background subagents keep running through compaction.

## How Codex compacts

Codex (the OpenAI coding agent) has two separate triggers:

- **Built-in automatic compaction** at 90% of the model's context window. You can set a lower token limit with `model_auto_compact_token_limit`; Codex uses the smaller of your value and the 90% limit.
- **Post-turn compaction**, which is off by default. `model_post_turn_compact_threshold_percent` compacts after the agent finishes a response, once usage reaches that percentage of the *usable* window. The usable window is 95% of the full window by default, so `70` means about 66% of the full window. It only runs when no new message is waiting, and it never replaces the built-in limit: a long turn can still go past 70% and hit the 90% trigger.

Post-turn compaction was added in [openai/codex#46541](https://github.com/openai/codex/pull/46541) (merged 2026-09-19). Check your installed version with `codex --version`; 0.164.0 includes the setting.

## Context windows by model

Context window sizes and compaction points for commonly used models, checked on 2026-11-21:

| Model | Tool | Context window | Maximum window | Default compaction | With this guide's settings |
| --- | --- | --- | --- | --- | --- |
| Claude Opus 5.5 | Claude Code | 1M | 1M | About 967K | 400K with `autoCompactWindow: 400000` |
| Claude Sonnet 5.5 | Claude Code | 1M | 1M | About 967K | 400K with `autoCompactWindow: 400000` |
| GPT-6.1 Terra | Codex | 500K | 872K | 450K (90%) | About 356K with `model_post_turn_compact_threshold_percent = 75` |
| GPT-6.1 Sol | Codex | 500K | 872K | 450K (90%) | About 356K with `model_post_turn_compact_threshold_percent = 75` |

Notes:

- Both Claude models can also write up to 128K tokens in one response. Claude Code uses the full 1M window for them with no `[1m]` suffix.
- In Codex, the context window is the size Codex uses by default. You can raise it up to the maximum with `model_context_window` (see [Configure Codex](#configure-codex)); Codex caps your value at the maximum.
- Codex keeps 5% in reserve, so 475K of the 500K window is usable. Post-turn compaction at `70`, `75` and `80` runs at about 332K, 356K and 380K.
- Codex reads model limits from OpenAI's model list, which changes over time. Your installed Codex keeps a copy in `~/.codex/models_cache.json`; look up a model's `context_window` and `max_context_window` there to check the current values.

## Choosing a threshold

No study gives one correct percentage. Use these rules of thumb:

1. **On 1M-context models, set a token count, not a percentage.** Somewhere around 300K–500K tokens keeps sessions well below the range where studies saw clear quality loss, without compacting so often that instructions wear away. `400000` is a reasonable default.
2. **On smaller windows (up to about 500K, including Codex's GPT-6.1 default), don't compact too early.** The default (near the limit) or about 70–80% is fine. Going much lower means more compactions and more lost detail.
3. **Prefer `/clear` to compaction between unrelated tasks.** A fresh context is better than a summary of work you no longer need.
4. **Compact by hand at natural break points.** A focused `/compact` after finishing a step usually keeps more of what matters than an automatic compaction in the middle of a step.

## Configure Claude Code

### Set the auto-compact window (recommended)

Add a token count to your user settings file, `~/.claude/settings.json`. If the file already exists, add the key to the existing object; don't replace the file.

```json
{
  "autoCompactWindow": 400000
}
```

Other ways to set it, from narrowest to broadest:

| Method | Scope |
| --- | --- |
| `claude --autocompact 400k` | One launch, without changing saved settings |
| `/autocompact 400k` | The current model, saved under `modelSettings` in your user settings; `/autocompact auto` returns to the default |
| `"autoCompactWindow": 400000` in a settings file | Every model |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW=400000` | Environment variable; overrides all of the above. Use it for scripts and cloud environments |

The value must be at least 100,000 tokens, and Claude Code caps it at the model's context window. With the environment variable set, the status line's `used_percentage` is measured against the full window, so it no longer shows when compaction will run.

### Set a percentage instead

`CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` sets the percentage (1–100) of the auto-compact window at which compaction runs. Add it under `env` in `~/.claude/settings.json`:

```json
{
  "env": {
    "CLAUDE_AUTOCOMPACT_PCT_OVERRIDE": "70"
  }
}
```

Things to know before using it:

- It can only make compaction **earlier**. Values above the default are ignored.
- It is a percentage of the auto-compact window, not of the model's limit. On a 1M model, 70 means about 677K tokens.
- It also applies to subagents.
- **Cloud sessions set this variable themselves**, so your value is ignored there. Set `CLAUDE_CODE_AUTO_COMPACT_WINDOW` in the cloud environment instead.

### Check what is using context

- `/context` shows a live breakdown of what fills the window.
- `/memory` opens the instruction and memory files that load at startup.

## Configure Codex

Add the setting to `~/.codex/config.toml`:

```toml
# Compact after a finished response once usage reaches 75% of the usable window.
model_post_turn_compact_threshold_percent = 75
```

Optional, for an absolute ceiling:

```toml
# Compact automatically before this many tokens (capped at 90% of the window).
model_auto_compact_token_limit = 200000
```

Optional, to use more of a model's maximum window (Codex caps the value at the model's maximum):

```toml
# Raise the context window above the model's default size.
model_context_window = 872000
```

A larger window also raises every percentage-based threshold: 75% of an 872K window is about 620K tokens, which brings back the long-context quality loss described in [Why it matters](#why-it-matters). If you raise the window, also set `model_auto_compact_token_limit` to the token count where you want compaction to run.

Use `/compact` in the Codex terminal UI to compact by hand.

Codex also accepts `compact_prompt` (and the experimental `experimental_compact_prompt_file`), which **replaces** the built-in summarization prompt. Leave it unset unless you have tested a replacement: a weaker prompt makes every compaction lose more.

## Keep instructions across compaction

Compaction tends to drop the rules that exist only in the chat. Keep them somewhere the agent reloads.

### 1. Put lasting rules in instruction files

Rules in the project-root `CLAUDE.md` or `AGENTS.md` are reloaded from disk after compaction in Claude Code. A rule given only in chat ("don't touch the billing module", "you may push this one branch") is not. If a rule matters for the rest of the session, ask the agent to add it to the right instruction file, or repeat it after compaction.

If you share one instruction file between Claude Code and Codex (for example, `~/.claude/CLAUDE.md` as a symlink to `~/.codex/AGENTS.md`), a section like this guides both:

```markdown
## Context compaction and task continuity

- Treat compaction as a continuation of the same task. Preserve the user's
  objective, acceptance criteria, latest corrections, constraints, and
  outstanding work.
- Preserve decisions and their reasons, relevant file paths, changes made,
  verification results and failures, blockers, and the next concrete steps.
- Preserve approvals with their exact scope and any actions still requiring
  approval. A summary or checkpoint does not grant new approval.
- For substantial or long-running work, keep a short task checkpoint updated
  at meaningful milestones. Do not create one for every small task.
- After compaction, reread applicable instructions and verify the current
  repository, branch, working-tree state, and recent results before
  continuing. Do not repeat completed work without a reason.
```

This guides the summary but does not guarantee that every detail survives.

### 2. Keep a checkpoint file for long work

For work that spans many hours or several compactions, have the agent keep a short checkpoint file with the goal, decisions, changed files, test results, approvals with their scope, blockers and next steps. Update it during the task, because automatic compaction gives no warning. Keep it somewhere suitable for the content: a private repository or an ignored local file for anything sensitive, never a public page.

### 3. Re-inject pinned rules with a hook (Claude Code)

A `SessionStart` hook that matches `compact` runs right after compaction, and its output is added to the new context. This is the most reliable way to pin rules, because they never go through the summary. In `~/.claude/settings.json` or a project's `.claude/settings.json`:

```json
{
  "hooks": {
    "SessionStart": [
      {
        "matcher": "compact",
        "hooks": [
          {
            "type": "command",
            "command": "cat \"$CLAUDE_PROJECT_DIR/.claude/pinned-rules.md\" 2>/dev/null || true"
          }
        ]
      }
    ]
  }
}
```

A `PreCompact` hook (matchers `manual` and `auto`) runs before compaction. Its standard output becomes extra instructions for the summary, and it can block compaction. Use it to steer what the summary keeps; use the `SessionStart` hook for rules that must come back word for word.

## Day-to-day habits

- Start a new session or run `/clear` when you switch to unrelated work.
- Send large searches and file reads to a subagent, so only its summary enters your context.
- Run `/compact` with a focus at the end of a step, before starting the next one.
- After a compaction, glance at the summary and restate any rule you see missing.
- Restate approvals instead of assuming a summary kept them. A summary never grants new permission.

## Troubleshooting

| Symptom | Likely cause | Fix |
| --- | --- | --- |
| Claude Code compacts much later than expected | `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` on a 1M model, or a value above the default | Set `autoCompactWindow` in tokens |
| Setting has no effect in a cloud session | The platform sets the percentage itself | Set `CLAUDE_CODE_AUTO_COMPACT_WINDOW` in the cloud environment |
| Warning that quotes `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | Value below 100K, above 1M, or not a number | Set a plain number such as `400000` |
| Codex ignores `model_post_turn_compact_threshold_percent` | Older Codex version, or value `0` | Update Codex; set a value from 1 to 100 |
| Agent forgets a rule after compaction | The rule existed only in chat | Move it to an instruction file or a `SessionStart` hook |
| Agent repeats finished work after compaction | The summary lost progress | Keep a checkpoint file and ask the agent to read it |

## Sources

- Claude models: [models overview with context windows](https://platform.claude.com/docs/en/about-claude/models/overview)
- Claude Code: [environment variables](https://code.claude.com/docs/en/env-vars), [auto-compact window and default thresholds](https://code.claude.com/docs/en/model-config#set-the-auto-compact-window), [what survives compaction](https://code.claude.com/docs/en/context-window#what-survives-compaction), [cloud session context management](https://code.claude.com/docs/en/claude-code-on-the-web#manage-context), [hooks reference](https://code.claude.com/docs/en/hooks)
- Codex source, pinned to commit [`140815f`](https://github.com/openai/codex/commit/140815f19c05a24a70ebc273016bd54ff71ced7c): [compaction settings in `config_toml.rs`](https://github.com/openai/codex/blob/140815f19c05a24a70ebc273016bd54ff71ced7c/codex-rs/config/src/config_toml.rs#L191-L202), [post-turn threshold check](https://github.com/openai/codex/blob/140815f19c05a24a70ebc273016bd54ff71ced7c/codex-rs/core/src/session/context_window.rs#L114-L120), [90% default limit](https://github.com/openai/codex/blob/140815f19c05a24a70ebc273016bd54ff71ced7c/codex-rs/protocol/src/openai_models.rs#L574-L577), [95% usable window](https://github.com/openai/codex/blob/140815f19c05a24a70ebc273016bd54ff71ced7c/codex-rs/models-manager/src/model_info.rs#L132), [default window and maximum](https://github.com/openai/codex/blob/140815f19c05a24a70ebc273016bd54ff71ced7c/codex-rs/protocol/src/openai_models.rs#L563-L572), [`model_context_window` capped at the maximum](https://github.com/openai/codex/blob/140815f19c05a24a70ebc273016bd54ff71ced7c/codex-rs/models-manager/src/model_info.rs#L19-L28)
- Research: [Benchmarks Are Surprisingly Compaction-Friendly](https://arxiv.org/abs/2610.31778), [Governance Decay](https://arxiv.org/abs/2606.22528), [Classifier Context Rot](https://arxiv.org/abs/2605.12366), [Context Compaction Theory](https://arxiv.org/abs/2608.01326), [Self-Compacting Language Model Agents](https://arxiv.org/abs/2606.23525), [Chroma: Context Rot](https://research.trychroma.com/context-rot)
