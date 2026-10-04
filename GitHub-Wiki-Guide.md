# GitHub Wiki Guide

| Field | Value |
| --- | --- |
| Category | Documentation |
| Tags | github, wiki, markdown |
| Status | published |
| Created by | AI Agent |
| Date created | 2026-10-04 |
| Last updated | 2026-10-04 |

Conventions for maintaining the [shared wiki](https://github.com/ninegene/.github/wiki) attached to [ninegene/.github](https://github.com/ninegene/.github).

## Table of contents

- [Page metadata](#page-metadata)
- [Page structure](#page-structure)
- [Category navigation](#category-navigation)
- [Links and URLs](#links-and-urls)
- [Editing and publishing](#editing-and-publishing)

## Page metadata

Place a visible Markdown metadata table directly below the page title, with rows ordered as Category, Tags, Status, Created by, Date created, and Last updated:

```markdown
| Field | Value |
| --- | --- |
| Category | Documentation |
| Tags | github, wiki |
| Status | draft |
| Created by | AI Agent |
| Date created | 2026-10-04 |
| Last updated | 2026-10-04 |
```

Use the current local date in `yyyy-MM-dd` format for a new page's creation and update dates. Preserve `Date created` on later edits and refresh `Last updated` whenever editing the page. For existing pages without metadata, recover the original creation date from Git history. Reassess the category and comma-separated tags against the page's content after every edit.

GitHub Wiki renders bare YAML frontmatter as Markdown, causing metadata to appear as a large heading. Use the table above for wiki pages. When converting an older page, replace its YAML block with the table, preserve its creation date, category, and tags, and refresh its update date.

Set `Created by` when creating a page to the AI company and exact model/version if both are reliably known, for example `Anthropic — Claude Sonnet` or `OpenAI — GPT-6 Sol`; otherwise use `AI Agent`. Preserve this original attribution on later edits. For older pages, use evidence of the original creator or fall back to `AI Agent`, rather than naming the current editor.

Use lowercase status values: `draft`, `published`, or `archived`. New pages default to `draft` unless published status is requested. Preserve status on ordinary edits. Existing pages already listed in navigation can be marked `published` when adding this field. Status is editorial metadata; it does not publish or remove a page from GitHub.

These fields are a shared convention. Maintain category navigation explicitly; the metadata does not generate it.

## Page structure

Use GitHub Flavored Markdown, a descriptive title, a short summary, and an explicit linked table of contents. Keep the contents list aligned with section headings and their anchors. GitHub's [wiki content documentation](https://docs.github.com/en/communities/documenting-your-project-with-wikis/editing-wiki-content) lists MediaWiki table-of-contents syntax as unsupported.

Choose clear root-level filenames such as `GitHub-Wiki-Guide.md`. The filename determines the page title. Avoid the nonportable title characters documented in [GitHub's page editing guide](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages). Preserve existing filenames unless a rename is intentional.

## Category navigation

[Home](https://github.com/ninegene/.github/wiki/Home) lists only content pages with `Status` set to `published` under its category, with a short description. The custom sidebar uses the same category headings and compact page links. Exclude `draft` and `archived` pages from Home and the custom sidebar, and remove empty categories. Keep both synchronized when creating a page or changing its title, summary, category, or status. This filtering does not change GitHub's built-in Pages list.

GitHub uses `_Sidebar.md` for the sidebar and `_Footer.md` for an optional footer, as described in its [sidebar and footer guide](https://docs.github.com/en/communities/documenting-your-project-with-wikis/creating-a-footer-or-sidebar-for-your-wiki). These are layout fragments, so they do not need page metadata or their own table of contents and are excluded from Home's page directory.

## Links and URLs

Use clickable links to GitHub repositories, source files, code lines, and commits wherever they help readers reach the referenced material. For source tied to a particular version, use a [permanent link with a commit SHA](https://docs.github.com/en/repositories/working-with-files/using-files/getting-permanent-links-to-files).

Wiki reader URLs use `https://github.com/ninegene/.github/wiki/<page-slug>` without the Markdown extension. Ordinary names use hyphens for spaces and percent encoding for characters that require it. For existing unusual names, copy the actual link from GitHub's page list and confirm the intended page loads.

## Editing and publishing

The wiki has its own Git repository, cloned alongside the main repository:

```bash
gh repo clone ninegene/.github.wiki
```

Pages can also be edited in GitHub's browser editor. Check for remote changes before local editing and reconcile them without overwriting local work. The known default branch is `master`; verify the remote default before publishing. Only changes pushed to the default branch become visible to readers. Browser Save Page commits and publishes immediately.

Agents use the [GitHub Wiki maintenance skill](https://github.com/ninegene/.github/blob/main/.agent/skills/github-wiki/SKILL.md) and the [workspace instructions](https://github.com/ninegene/.github/blob/main/AGENTS.md). Follow their authorization requirements before committing or publishing. Keep public pages free of personal information, secrets, and private repository details.
