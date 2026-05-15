# Project Template Structure

This skill assumes a tiered structure so the workflow can stay light for small projects and richer for long-running ones.

## Light Tier

Create only the smallest useful skeleton:

- `00 - 项目总览.md`
- `01 - 架构与数据流.md`
- `03 - 开发计划与里程碑.md`
- `06 - 开发日志.md`
- `assets/`
- `diagrams/`
- `exhibits/`
- `logs/`

Use for short, exploratory, or low-risk work.

## Standard Tier

Use as the default for most projects:

- `00 - 项目总览.md`
- `01 - 架构与数据流.md`
- `02 - 需求、范围与预期.md`
- `03 - 开发计划与里程碑.md`
- `04 - 决策、边界与坑点.md`
- `05 - 联调、测试与排障.md`
- `06 - 开发日志.md`
- `07 - 发布与运维.md`
- `adr/`
- `assets/`
- `diagrams/`
- `exhibits/`
- `logs/`

Use for most internal delivery projects.

## Complete Tier

Use when the project has more moving parts:

- everything in standard tier
- `08 - API 与数据契约.md`
- `09 - 可视化与展示资产.md`
- `10 - 复盘与后续路线.md`
- `api/`
- `deployment/`
- richer asset subfolders such as:
  - `assets/generated/`
  - `assets/screenshots/`
  - `assets/reference/`
  - `assets/exports/`

Use for multi-team, multi-stage, integration-heavy, or presentation-heavy work.

## Recommended Behavior

- Ask once before initializing docs for a new project.
- Prefer the standard tier if the user does not choose.
- Use event-driven logging instead of mandatory daily logging.
- Use `HTML`, Excalidraw, and generated images only when Markdown is clearly not enough.
- Prefer directory picker prompts to path typing when the plugin flow supports it.
