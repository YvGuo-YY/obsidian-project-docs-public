# Configuration Template

Use this file as the shareable baseline. Replace the example values with each user's own vault layout.

```yaml
vault:
  root: "/path/to/obsidian-vault"
  project_root: "11 - 项目"
  template_root: "📑-模版/新项目模板"
  template_entry_note: "📑-模版/新项目模板/00 - 新项目模板入口.md"
  homepage_entry_note: "🏠-HomePage/项目文档入口.md"

workflow:
  ask_before_init: true
  default_tier: "standard"
  language: "zh-CN"
  directory_selection_mode: "chooser"
  initialize_only_for_explicit_new_projects: true

sync:
  event_driven_log: true
  update_on:
    - "计划发生实质变化"
    - "架构或边界变化"
    - "重要技术决策"
    - "联调阶段性结论"
    - "部署或发布动作"
    - "关键问题修复或排障结论"
    - "里程碑完成"
  prefer_update_existing_notes: true

plugins:
  templater: true
  buttons: true
  dataview: true
  excalidraw: true
  calendar: true
  git: true

artifacts:
  allow_html_exhibits: true
  allow_generated_images: true
  allow_excalidraw: true
  heavy_artifacts_only_for_major_topics: true

git:
  enabled: true
  repository_scope: "whole-vault"
  commit_strategy: "event-driven"
  remote_required_for_backup: true
  private_repo_recommended: true
```

## Fields That Usually Differ Per User

- `vault.root`
- `vault.project_root`
- `vault.template_root`
- `vault.template_entry_note`
- `vault.homepage_entry_note`
- `workflow.language`
- `workflow.default_tier`
- `plugins.*`
- `git.*`

## Good Sharing Practice

When publishing this workflow:

1. Replace all private absolute paths with placeholders.
2. Keep folder names configurable even if your own vault uses a strong convention.
3. Do not bake personal repo names, usernames, or cloud-storage paths into the templates.
4. Document which plugins are required and which are optional.
5. Keep private automation rules in local `AGENTS.md`, and keep the reusable workflow in this skill.
