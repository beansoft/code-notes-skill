# 安装指南

**简体中文** · [English](./INSTALL.md) · [繁體中文](./INSTALL.zh-TW.md) · [日本語](./INSTALL.ja.md) · [한국어](./INSTALL.ko.md)

端到端配置：JetBrains 插件 → MCP server → Claude Code 桥接 → skill 放入 → 验证。

预计用时：**5–10 分钟**（如果 IDE 已是 2025.x）。

---

## 前置要求

| 要求                        | 最低版本              | 备注                                                                       |
|-----------------------------|-----------------------|----------------------------------------------------------------------------|
| JetBrains IDE               | 2025.2（build 252+）  | IntelliJ IDEA、PyCharm、WebStorm、GoLand、Rider 等均支持                   |
| JetBrains MCP Server 插件   | 2025.x 已内置         | 老版本可从 Marketplace 安装                                                |
| Claude Code                 | 任意近期版本          | 用 `claude --version` 验证                                                 |
| 操作系统                    | macOS、Linux、Windows | MCP 桥接跨平台                                                             |

---

## 1. 安装 Code Notes 插件

两种方式。

### 方式 A —— 从 JetBrains Marketplace（推荐）

1. 打开 JetBrains IDE。
2. `Settings` → `Plugins` → `Marketplace` 标签页。
3. 搜索 **Code Notes**（插件 ID `com.github.beansoft.iscratch`，历史上曾以 "Notes / Code Scratch" 名字上架）。
4. 点击 **Install**，然后 **Restart IDE**。

### 方式 B —— 从本地 ZIP

1. 从插件仓库拿到最新版本 ZIP：<https://plugins.jetbrains.com/plugin/17501-code-notes-symbol-notes-markdown-symbol-preview/versions>。
2. `Settings` → `Plugins` → 齿轮图标 → **Install Plugin from Disk...**。
3. 选中下载好的 ZIP。
4. 重启 IDE。

### 验证安装

- 打开 **Notes** 工具窗口（默认在 IDE 底部，或 `View` → `Tool Windows` → `Code Notes`）。
- 建一条一次性笔记，标题 `hello`，正文 `world`。
- 若 IDE 重启后该笔记依旧存在，则插件工作正常。

---

## 2. 启用 JetBrains MCP Server 插件

Code Notes 的 MCP 工具运行在全 IDE 范围的 MCP server 内。

1. `Settings` → `Plugins` → 搜索 **MCP Server**（发行方：JetBrains）。
2. 若标记为 **Bundled** 且未被禁用，直接跳到第 3 步。
3. 若缺失（IDE 老于 2025.x）：从 Marketplace 安装并重启。
4. 确认 server 已运行：`Settings` → `Tools` → **MCP Server**。状态应为 **Running** 并显示端口（默认自动选择）。

> **多个 IDE 窗口？** MCP server 按 project 绑定。Claude Code 会与下面桥接里注册的那个 IDE 窗口通信。

---

## 3. 把 JetBrains MCP 桥接加到 Claude Code

Claude Code 需要一个能与 JetBrains server 对话的 MCP 客户端。官方桥接是 `@jetbrains/mcp-proxy`。

### 一次性安装

把 server 加到 Claude Code MCP 配置。两种等价方式：

**CLI：**

```bash
claude mcp add jetbrains -- npx -y @jetbrains/mcp-proxy
```

**手动编辑** `~/.claude.json`（或 project 级的 `.mcp.json`）：

```json
{
  "mcpServers": {
    "jetbrains": {
      "command": "npx",
      "args": ["-y", "@jetbrains/mcp-proxy"]
    }
  }
}
```

### 验证桥接

启动 Claude Code 并运行：

```
/mcp
```

应看到 `jetbrains` 列为 **connected**。然后确认 Code Notes 工具已暴露：

```
/mcp jetbrains
```

预期工具（在其他工具之中）：

- `mcp__jetbrains__search_code_notes_title`
- `mcp__jetbrains__create_code_note`
- `mcp__jetbrains__update_code_note_content`

如有缺失，跳转到 [TROUBLESHOOTING → 工具未注册](./docs/TROUBLESHOOTING.md#tool-name-not-registered)。

---

## 4. 安装 skill

把 skill 文件夹放入 Claude Code skills 目录。两种作用域：

### 用户作用域（每个项目都可用）

```bash
mkdir -p ~/.claude/skills
cp -R skills/code-notes ~/.claude/skills/code-notes
```

### 项目作用域（仅限某个仓库）

```bash
mkdir -p /path/to/your/project/.claude/skills
cp -R skills/code-notes /path/to/your/project/.claude/skills/code-notes
```

验证文件到位：

```bash
ls ~/.claude/skills/code-notes/SKILL.md
```

重启 Claude Code（或运行 `/skills` 并确认 `code-notes` 出现在列表中）。

---

## 5. 冒烟测试

在 Claude Code 运行、IDE 打开的情况下：

```
list my recent notes about "hello"
```

预期：Claude 调用 `mcp__jetbrains__search_code_notes_title(q="hello", ...)` 并显示第 1 步的一次性笔记。

然后：

```
save this as a note titled "install-check": Code Notes MCP wired up on 2026-07-26
```

预期：Claude 调用 `mcp__jetbrains__create_code_note(...)` 并回显新分配的 UUID。
打开 **Notes** 工具窗口 —— 该笔记应立即出现。

两者都成功：**安装完成。**

---

## 升级

- **插件：** 通过 `Settings` → `Plugins` → `Installed` → Update 升级，或用 *Install from Disk* 放入更新的 ZIP。
- **MCP 桥接：** `npx` 每次启动都会拉取最新的 `@jetbrains/mcp-proxy`。除非想锁定版本，否则无需固定版本号。
- **Skill：** 对本仓库 `git pull`，然后把 `skills/code-notes/SKILL.md` 覆盖到已安装位置。覆盖是安全的 —— skill 无状态。

---

## 卸载

- Skill：`rm -rf ~/.claude/skills/code-notes`
- MCP 桥接：`claude mcp remove jetbrains`
- 插件：`Settings` → `Plugins` → `Installed` → 卸载 Code Notes。

以上任何操作**都不会**删除存储在插件内部的笔记。要删除数据，请使用 IDE 工具窗口（SQLite 后端），或删除 `<gitRepoPath>/notes/` 处的 Git 工作树（Git/Markdown 后端）。

---

## 下一步

- 浏览 [SKILL.md](./skills/code-notes/SKILL.md) —— 它是 Claude 对每种表述如何响应的权威来源。
- 阅读 [FEATURES.md](./docs/FEATURES.md) 了解完整插件能力。
- 遇到问题？[TROUBLESHOOTING.md](./docs/TROUBLESHOOTING.md)。
