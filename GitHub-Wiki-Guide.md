---
date_created: '2026-10-04'
last_updated: '2026-10-04'
category: Documentation
tags: [github, wiki, markdown]
---

# GitHub Wiki Guide

Conventions for maintaining the [shared wiki](https://github.com/ninegene/.github/wiki) attached to [ninegene/.github](https://github.com/ninegene/.github).

## Table of contents

- [Page metadata](#page-metadata)
- [Page structure](#page-structure)
- [Category navigation](#category-navigation)
- [Links and URLs](#links-and-urls)
- [Editing and publishing](#editing-and-publishing)

## Page metadata

Start content pages with YAML frontmatter:

```yaml
---
date_created: '2026-10-04'
last_updated: '2026-10-04'
category: Documentation
tags: [github, wiki]
---
```

Use the current local date in `yyyy-MM-dd` format for a new page's creation and update dates. Preserve `date_created` on later edits and refresh `last_updated` whenever editing the page. For existing pages without metadata, recover the original creation date from Git history. Reassess the category and tags against the page's content after every edit.

These fields are a shared convention. Maintain category navigation explicitly; the metadata does not generate it.

## Page structure

Use GitHub Flavored Markdown, a descriptive title, a short summary, and an explicit linked table of contents. Keep the contents list aligned with section headings and their anchors. GitHub's [wiki content documentation](https://docs.github.com/en/communities/documenting-your-project-with-wikis/editing-wiki-content) lists MediaWiki table-of-contents syntax as unsupported.

Choose clear root-level filenames such as `GitHub-Wiki-Guide.md`. The filename determines the page title. Avoid the nonportable title characters documented in [GitHub's page editing guide](https://docs.github.com/en/communities/documenting-your-project-with-wikis/adding-or-editing-wiki-pages). Preserve existing filenames unless a rename is intentional.

## Category navigation

[Home](https://github.com/ninegene/.github/wiki/Home) lists every content page under its category, with a short description. The custom sidebar uses the same category headings and compact page links. Keep both synchronized when creating a page or changing its title, summary, or category.

GitHub uses `_Sidebar.md` for the sidebar and `_Footer.md` for an optional footer, as described in its [sidebar and footer guide](https://docs.github.com/en/communities/documenting-your-project-with-wikis/creating-a-footer-or-sidebar-for-your-wiki). These are layout fragments, so they do not need page metadata or their own table of contents and are excluded from Home's page directory.

## Links and URLs

Use clickable links to GitHub repositories, source files, code lines, and commits wherever they help readers reach the referenced material. For source tied to a particular version, use a [permanent link with a commit SHA](https://docs.github.com/en/repositories/working-with-files/using-files/getting-permanent-links-to-files).

Wiki reader URLs use `https://github.com/ninegene/.github/wiki/<page-slug>` without the Markdown extension. Ordinary names use hyphens for spaces and percent encoding for characters that require it. For existing unusual names, copy the actual link from GitHub's page list and confirm the intended page loads. The [punctuation example](https://github.com/ninegene/.github/wiki/My-Name-%E2%80%90-%7C.--%E2%80%90%E2%80%90..) demonstrates why the live link is preferable to guessing from a filename.

## Editing and publishing

The wiki has its own Git repository, cloned alongside the main repository:

```bash
gh repo clone ninegene/.github.wiki
```

Pages can also be edited in GitHub's browser editor. Check for remote changes before local editing and reconcile them without overwriting local work. The known default branch is `master`; verify the remote default before publishing. Only changes pushed to the default branch become visible to readers. Browser Save Page commits and publishes immediately.

Agents use the [GitHub Wiki maintenance skill](https://github.com/ninegene/.github/blob/main/.agent/skills/github-wiki/SKILL.md) and the [workspace instructions](https://github.com/ninegene/.github/blob/main/AGENTS.md). Follow their authorization requirements before committing or publishing. Keep public pages free of personal information, secrets, and private repository details.
