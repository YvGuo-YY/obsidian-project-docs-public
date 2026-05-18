# Obsidian 项目文档发布版

这个目录可以直接抽成一个独立 Git 仓库，用来分享一套可复用的 Obsidian 项目文档工作流。

## 目录结构

- `skill/obsidian-project-docs/`
- `template-pack/`

## 各部分作用

### `skill/obsidian-project-docs/`

给代理使用的可复用规则，适合处理这些事情：

- 初始化 Obsidian 项目文档
- 维护项目文档结构
- 把模板逻辑做成可分享版本
- 把私人本地配置和公共工作流规则分开

### `template-pack/`

给人直接复制进 vault 的模板包，里面包括：

- `📑-模版/新项目模板/`
- 可选的 `🏠-HomePage/项目文档入口.md`
- 安装与接入说明
- 可选的代理规则片段
- 插件与 Git 建议

## 推荐用法

1. 把 `template-pack/` 中的内容复制到自己的 Obsidian vault
2. 按自己的目录结构和插件情况调整配置
3. 如果你会使用 AI 代理，再接入或改写 `skill/obsidian-project-docs/`

## 快速开始

### 只用模板包

1. 复制 `template-pack/📑-模版/新项目模板/` 到自己的 vault
2. 按需复制 `template-pack/🏠-HomePage/项目文档入口.md`
3. 在 Obsidian 中安装并启用：
   - `Templater`
   - `Buttons`
   - `Dataview`
4. 把 `Templater` 的模板根目录设置为 `📑-模版`
5. 打开 `📑-模版/新项目模板/00 - 新项目模板入口.md`
6. 点击 `标准版` 先跑通一遍

### 同时接入代理 skill

1. 保留 `skill/obsidian-project-docs/`
2. 先看 `skill/obsidian-project-docs/references/configuration-template.md`
3. 按自己的 vault 结构调整路径、默认档位、插件开关和同步规则
4. 再把本地代理规则接到这套 skill 上

## 必需插件

- `Templater`
- `Buttons`
- `Dataview`

## 可选插件

- `Excalidraw`
- `Calendar`
- `Obsidian Git`

## 需要按人调整的内容

- vault 根目录
- 项目文档区目录
- 模板区目录
- 首页入口 note
- 默认模板档位
- 语言偏好
- Git 备份策略

建议先看：

- `skill/obsidian-project-docs/references/configuration-template.md`
- `skill/obsidian-project-docs/references/project-template-structure.md`
- `template-pack/00 - 安装与接入说明.md`

## 仓库内的常用文件

- `CHANGELOG.md`：记录公开版本变化
- `CONTRIBUTING.md`：贡献和维护约定
- `release-notes/`：存放版本发布说明
- `LICENSE`：当前使用 `MIT`

## 发布建议

- 只有确认模板内容里没有私人链接、敏感示例、密钥或内部信息时，才公开发布
- 个人 `AGENTS.md`、通知规则、备份策略，尽量放在这个仓库之外
- 把这个目录当成“发布成品区”，不要把它当成你唯一的日常编辑源

## 许可证

当前仓库默认附带 `MIT` 许可证，适合做宽松分享和二次修改。
