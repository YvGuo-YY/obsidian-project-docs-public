---
name: obsidian-project-docs
description: Use when a user wants to initialize, update, standardize, or share structured project documentation in an Obsidian vault, especially with project folders, template tiers, Templater, Buttons, Dataview, Excalidraw, or Obsidian Git.
---

# Obsidian Project Docs

## Overview

Use this skill to build or maintain a shareable Obsidian project-documentation workflow. Keep user-specific paths, folder names, plugin assumptions, and sync rules in configuration instead of hardcoding them into templates.

## Workflow

1. Use `obsidian-markdown` for `.md` edits and Obsidian syntax.
2. Read [configuration-template.md](references/configuration-template.md) before changing paths, template entry notes, project roots, or sync behavior.
3. If the request is about a new project:
   - Ask once whether to initialize Obsidian project docs.
   - Default to the standard tier unless the user asks for light or complete.
   - Prefer a directory chooser prompt over free-text path input when the plugin flow supports it.
4. If the request is about ongoing maintenance:
   - Update existing notes first.
   - Sync only on key events defined in configuration.
   - Keep logs event-driven rather than daily by default.
5. Treat `HTML`, Excalidraw, and generated images as heavy artifacts. Create them only for major visual explanations or presentation needs.

## Configuration

Every shared setup should define its own:

- vault root
- project-doc root
- template root
- template entry note
- default tier
- language preference
- plugin set
- key-event sync triggers

Use [configuration-template.md](references/configuration-template.md) as the portable baseline.
Use [my-local-config-example.md](references/my-local-config-example.md) as a personal mapping example.

## Default Project Shape

For the recommended light, standard, and complete structures, read [project-template-structure.md](references/project-template-structure.md).

## Shareable Template Pack

A copyable template bundle lives at the repository root: `template-pack/`.
It includes:

- a ready-to-copy `📑-模版/新项目模板/`
- an optional `🏠-HomePage/项目文档入口.md`
- install notes
- an optional agent-rules snippet
- plugin and Git recommendations

## Shareability Rules

- Keep human-facing text localized if the user wants it.
- Keep machine-facing frontmatter keys stable if Dataview, Templater, or other automation depends on them.
- Separate the template area from the live project area.
- Never store secrets, tokens, or sensitive raw logs in vault notes.
- If Obsidian Git is enabled, prefer private repositories and event-based commits.

Before publishing or sharing, read [sharing-checklist.md](references/sharing-checklist.md).

## Validation

- Verify the template root, entry note, and project root paths before claiming setup is ready.
- After editing Templater templates, validate embedded JS if possible.
- After renaming paths or notes, scan for stale wikilinks and Dataview queries.
- If the workflow depends on Obsidian UI interactions, tell the user exactly what to click and what result to expect.
