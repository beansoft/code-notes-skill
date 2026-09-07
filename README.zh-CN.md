# Code Notes Skill for Claude Code

**简体中文** · [English](./README.md) · [繁體中文](./README.zh-TW.md) · [日本語](./README.ja.md) · [한국어](./README.ko.md)

> 在 Claude Code 中直接操作 JetBrains **Code Notes** —— 搜索、创建和更新笔记，无需离开对话。

本仓库提供一个 [Claude Code skill](https://docs.claude.com/en/docs/claude-code/skills)，通过 JetBrains MCP 桥接将笔记操作路由到 [Code Notes (Code Scratch)](https://plugins.jetbrains.com/plugin/13931-json-formatter) IntelliJ 插件。

安装完成后，Claude Code 就能理解如下提示：

- *"把中英文步骤保存到 Code Notes"*
- *"解释当前文件并保存到 Code Notes"*
- *"把这段代码保存为一条名为 `oauth refresh quirk` 的笔记"*
- *"查一下我关于 JGit push retry 的那条笔记"*
- *"更新部署清单 —— 追加新的冒烟测试步骤"*
- *"加一个待办：轮换 staging API key"*（支持中文触发）

……并将每一条转换为对正在运行的 IDE 的正确 MCP 工具调用。

---

## 截图


![Notes guide](./screenshots/notes-guide.gif)

---

## 为什么需要这个 skill

Code Notes 插件已经通过 JetBrains MCP server 暴露了 `NotesMcp` 工具集。像 `mcp__jetbrains__search_code_notes_title` 这样的原始工具名虽然可用，但：

- Claude 需要知道**何时**该调用它们，而不是 `Grep` / `Glob` / 文件系统读取。
- 触发短语跨越中英文、TODO 与普通笔记、置顶笔记与 markdown。
- 结果结构（`NoteLeafData`）里有值得暴露的字段（`id`、`code`、`url:line`、`deleted`）也有需要隐藏的字段。
- 写入工具需要护栏（消解多命中搜索的歧义、绝不静默触碰回收站、update 的覆盖语义）。

该 skill 把这些上下文打包好，让 Claude 第一次就能正确路由。

---

## 快速开始

1. 在 JetBrains IDE（2025.x 或更新）中安装 **Code Notes** 插件。见 [INSTALL.zh-CN.md](./INSTALL.zh-CN.md#1-安装-code-notes-插件)。
2. 确认 **JetBrains MCP Server** 插件已启用（2025.x 内置）。见 [INSTALL.zh-CN.md](./INSTALL.zh-CN.md#2-启用-jetbrains-mcp-server-插件)。
3. 在 Claude Code 中配置 JetBrains MCP 桥接。见 [INSTALL.zh-CN.md](./INSTALL.zh-CN.md#3-把-jetbrains-mcp-桥接加到-claude-code)。
4. 把 `skills/code-notes/SKILL.md` 放入 Claude Code 的 skills 目录。见 [INSTALL.zh-CN.md](./INSTALL.zh-CN.md#4-安装-skill)。
5. 重启 Claude Code，然后询问：*"列一下最近关于 vditor 的笔记"*。

完整流程 → **[INSTALL.zh-CN.md](./INSTALL.zh-CN.md)**。

---

## 仓库结构

```
code-notes-skill/
├── README.md                      # 英文说明
├── README.zh-CN.md                # 你在看的这份
├── README.zh-TW.md                # 繁体中文说明
├── README.ja.md                   # 日文说明
├── README.ko.md                   # 韩文说明
├── INSTALL.md                     # 英文安装指南
├── INSTALL.zh-CN.md               # 简体中文安装指南
├── INSTALL.zh-TW.md               # 繁体中文安装指南
├── INSTALL.ja.md                  # 日文安装指南
├── INSTALL.ko.md                  # 韩文安装指南
├── LICENSE                        # Apache-2.0
├── skills/
│   └── code-notes/
│       └── SKILL.md               # skill 本体（放入 ~/.claude/skills/）
├── docs/
│   ├── FEATURES.md                # 详细功能介绍
│   ├── ARCHITECTURE.md            # skill → MCP 桥接 → 插件 如何协作
│   ├── TROUBLESHOOTING.md         # 常见故障与修复
│   └── ROADMAP.md                 # 计划中的工具与升级
└── screenshots/                   # 文档使用的图片
```

---

## 工具清单

插件在 `mcp__jetbrains__` 命名空间下注册了三个工具：

| 工具 | 用途 |
|------|------|
| `search_code_notes_title` | 对笔记标题+正文做大小写不敏感的子串搜索 |
| `create_code_note` | 创建笔记；支持 `title`、`body`、`parent_id`、`type`、`todo`、`done` |
| `update_code_note_content` | 按 UUID 覆盖已有笔记正文 |

完整参数说明与用法模式见 [`skills/code-notes/SKILL.md`](./skills/code-notes/SKILL.md)。

---

## 双语触发

skill 无需翻译就能识别中英文表述。示例：

| 用户输入 | Skill 行为 |
|-----------|-----------|
| *"find my note on JGit push retry"* | `search_code_notes_title(q="JGit push retry")` |
| *"记一下: 周报模板 ..."* | `create_code_note(body="周报模板 ...")` |
| *"add a TODO: rotate the staging API key"* | `create_code_note(todo=True, ...)` |
| *"加待办：轮换 staging API key"* | `create_code_note(todo=True, ...)` |
| *"更新我那条关于 OAuth 的笔记 ..."* | `search_code_notes_title` → 确认 → `update_code_note_content` |

完整触发映射见 [`SKILL.md`](./skills/code-notes/SKILL.md#trigger-map-english)。

---

## 许可证

Apache License 2.0 —— 见 [LICENSE](./LICENSE)。

skill 本身是一份文档制品；它不打包任何插件源码。插件源码位于 [beansoft/CodeScratch](https://github.com/beansoft/CodeScratch)。
