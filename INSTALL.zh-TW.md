# 安裝指南

**繁體中文** · [English](./INSTALL.md) · [简体中文](./INSTALL.zh-CN.md) · [日本語](./INSTALL.ja.md) · [한국어](./INSTALL.ko.md)

端到端設定：JetBrains 外掛 → MCP server → Claude Code 橋接 → skill 放入 → 驗證。

預計用時：**5–10 分鐘**（若 IDE 已是 2025.x）。

---

## 前置需求

| 需求                        | 最低版本              | 備註                                                                       |
|-----------------------------|-----------------------|----------------------------------------------------------------------------|
| JetBrains IDE               | 2025.2（build 252+）  | IntelliJ IDEA、PyCharm、WebStorm、GoLand、Rider 等皆支援                   |
| JetBrains MCP Server 外掛   | 2025.x 已內建         | 舊版可從 Marketplace 安裝                                                  |
| Claude Code                 | 任意近期版本          | 用 `claude --version` 驗證                                                 |
| 作業系統                    | macOS、Linux、Windows | MCP 橋接跨平台                                                             |

---

## 1. 安裝 Code Notes 外掛

兩種方式。

### 方式 A —— 從 JetBrains Marketplace（推薦）

1. 開啟 JetBrains IDE。
2. `Settings` → `Plugins` → `Marketplace` 標籤頁。
3. 搜尋 **Code Notes**（外掛 ID `com.github.beansoft.iscratch`，歷史上曾以 "Notes / Code Scratch" 名稱上架）。
4. 點擊 **Install**，然後 **Restart IDE**。

### 方式 B —— 從本機 ZIP

1. 從外掛儲存庫取得最新版本 ZIP：<https://plugins.jetbrains.com/plugin/17501-code-notes-symbol-notes-markdown-symbol-preview/versions>。
2. `Settings` → `Plugins` → 齒輪圖示 → **Install Plugin from Disk...**。
3. 選取下載好的 ZIP。
4. 重新啟動 IDE。

### 驗證安裝

- 開啟 **Notes** 工具視窗（預設在 IDE 底部，或 `View` → `Tool Windows` → `Code Notes`）。
- 建立一則臨時筆記，標題 `hello`，內文 `world`。
- 若 IDE 重新啟動後該筆記仍存在，代表外掛運作正常。

---

## 2. 啟用 JetBrains MCP Server 外掛

Code Notes 的 MCP 工具執行在整個 IDE 範圍的 MCP server 內。

1. `Settings` → `Plugins` → 搜尋 **MCP Server**（發行方：JetBrains）。
2. 若標記為 **Bundled** 且未被停用，直接跳到第 3 步。
3. 若找不到（IDE 舊於 2025.x）：從 Marketplace 安裝並重新啟動。
4. 確認 server 已執行：`Settings` → `Tools` → **MCP Server**。狀態應為 **Running** 並顯示連接埠（預設自動選擇）。

> **多個 IDE 視窗？** MCP server 依 project 綁定。Claude Code 會與下面橋接中註冊的那個 IDE 視窗通訊。

---

## 3. 把 JetBrains MCP 橋接加到 Claude Code

Claude Code 需要一個能與 JetBrains server 對話的 MCP 用戶端。官方橋接是 `@jetbrains/mcp-proxy`。

### 一次性安裝

把 server 加到 Claude Code MCP 設定。兩種等價方式：

**CLI：**

```bash
claude mcp add jetbrains -- npx -y @jetbrains/mcp-proxy
```

**手動編輯** `~/.claude.json`（或 project 層級的 `.mcp.json`）：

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

### 驗證橋接

啟動 Claude Code 並執行：

```
/mcp
```

應看到 `jetbrains` 列為 **connected**。接著確認 Code Notes 工具已暴露：

```
/mcp jetbrains
```

預期工具（在其他工具之中）：

- `mcp__jetbrains__search_code_notes_title`
- `mcp__jetbrains__create_code_note`
- `mcp__jetbrains__update_code_note_content`

若有缺失，跳到 [TROUBLESHOOTING → 工具未註冊](./docs/TROUBLESHOOTING.md#tool-name-not-registered)。

---

## 4. 安裝 skill

把 skill 資料夾放入 Claude Code skills 目錄。兩種作用範圍：

### 使用者範圍（每個專案都可用）

```bash
mkdir -p ~/.claude/skills
cp -R skills/code-notes ~/.claude/skills/code-notes
```

### 專案範圍（僅限某個儲存庫）

```bash
mkdir -p /path/to/your/project/.claude/skills
cp -R skills/code-notes /path/to/your/project/.claude/skills/code-notes
```

驗證檔案到位：

```bash
ls ~/.claude/skills/code-notes/SKILL.md
```

重新啟動 Claude Code（或執行 `/skills` 並確認 `code-notes` 出現在清單中）。

---

## 5. 煙霧測試

在 Claude Code 執行中、IDE 已開啟的情況下：

```
list my recent notes about "hello"
```

預期：Claude 呼叫 `mcp__jetbrains__search_code_notes_title(q="hello", ...)` 並顯示第 1 步的臨時筆記。

然後：

```
save this as a note titled "install-check": Code Notes MCP wired up on 2026-07-26
```

預期：Claude 呼叫 `mcp__jetbrains__create_code_note(...)` 並回傳新配置的 UUID。
開啟 **Notes** 工具視窗 —— 該筆記應立即出現。

兩者都成功：**安裝完成。**

---

## 升級

- **外掛：** 透過 `Settings` → `Plugins` → `Installed` → Update 升級，或用 *Install from Disk* 匯入更新的 ZIP。
- **MCP 橋接：** `npx` 每次啟動都會抓取最新的 `@jetbrains/mcp-proxy`。除非想鎖定版本，否則無需固定版號。
- **Skill：** 對本儲存庫執行 `git pull`，然後把 `skills/code-notes/SKILL.md` 覆寫到已安裝的位置。覆寫是安全的 —— skill 無狀態。

---

## 卸載

- Skill：`rm -rf ~/.claude/skills/code-notes`
- MCP 橋接：`claude mcp remove jetbrains`
- 外掛：`Settings` → `Plugins` → `Installed` → 卸載 Code Notes。

以上任何操作**都不會**刪除儲存在外掛內部的筆記。要刪除資料，請使用 IDE 工具視窗（SQLite 後端），或刪除 `<gitRepoPath>/notes/` 處的 Git 工作樹（Git/Markdown 後端）。

---

## 下一步

- 瀏覽 [SKILL.md](./skills/code-notes/SKILL.md) —— 它是 Claude 對每種表述如何回應的權威來源。
- 閱讀 [FEATURES.md](./docs/FEATURES.md) 了解完整外掛能力。
- 遇到問題？[TROUBLESHOOTING.md](./docs/TROUBLESHOOTING.md)。
