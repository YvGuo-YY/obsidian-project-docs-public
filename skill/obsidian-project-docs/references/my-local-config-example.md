# My Local Config Example

This is a personal example that maps the workflow to the current environment shape without exposing absolute private paths.

```yaml
vault:
  root: "<你的 Obsidian vault 根目录>"
  project_root: "11 - 📄项目"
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

## Notes

- Keep `vault.root` local and private.
- The relative note paths above match the current working structure.
- If the template note or homepage note gets renamed later, update only these fields rather than rewriting the whole workflow.
- If you share the workflow publicly, publish [configuration-template.md](configuration-template.md) instead of this file.
