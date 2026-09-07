# Code Notes Skill for Claude Code

**繁體中文** · [English](./README.md) · [简体中文](./README.zh-CN.md) · [日本語](./README.ja.md) · [한국어](./README.ko.md)

> 在 Claude Code 中直接操作 JetBrains **Code Notes** —— 搜尋、建立與更新筆記，無需離開對話。

本儲存庫提供一個 [Claude Code skill](https://docs.claude.com/en/docs/claude-code/skills)，透過 JetBrains MCP 橋接將筆記操作路由到 [Code Notes (Code Scratch)](https://plugins.jetbrains.com/plugin/13931-json-formatter) IntelliJ 外掛。

安裝完成後，Claude Code 就能理解如下提示：

- *「把中英文步驟儲存到 Code Notes」*
- *「解釋目前檔案並儲存到 Code Notes」*
- *「把這段程式碼儲存為一則名為 `oauth refresh quirk` 的筆記」*
- *「查一下我關於 JGit push retry 的那則筆記」*
- *「更新部署清單 —— 追加新的煙霧測試步驟」*
- *「加一個待辦：輪換 staging API key」*（支援中文觸發）

……並將每一條轉換為對正在執行的 IDE 的正確 MCP 工具呼叫。

---

## 螢幕截圖


![Notes guide](./screenshots/notes-guide.gif)

---

## 為什麼需要這個 skill

Code Notes 外掛已經透過 JetBrains MCP server 暴露了 `NotesMcp` 工具集。像 `mcp__jetbrains__search_code_notes_title` 這樣的原始工具名雖然可用，但：

- Claude 需要知道**何時**該呼叫它們，而不是 `Grep` / `Glob` / 檔案系統讀取。
- 觸發語句橫跨中英文、TODO 與普通筆記、置頂筆記與 markdown。
- 結果結構（`NoteLeafData`）中有值得呈現的欄位（`id`、`code`、`url:line`、`deleted`），也有需要隱藏的欄位。
- 寫入工具需要護欄（消解多命中搜尋的歧義、絕不無聲觸碰回收桶、update 的覆寫語意）。

這個 skill 把這些脈絡打包好，讓 Claude 第一次就能正確路由。

---

## 快速開始

1. 在 JetBrains IDE（2025.x 或更新版本）中安裝 **Code Notes** 外掛。見 [INSTALL.zh-TW.md](./INSTALL.zh-TW.md#1-安裝-code-notes-外掛)。
2. 確認 **JetBrains MCP Server** 外掛已啟用（2025.x 內建）。見 [INSTALL.zh-TW.md](./INSTALL.zh-TW.md#2-啟用-jetbrains-mcp-server-外掛)。
3. 在 Claude Code 中設定 JetBrains MCP 橋接。見 [INSTALL.zh-TW.md](./INSTALL.zh-TW.md#3-把-jetbrains-mcp-橋接加到-claude-code)。
4. 把 `skills/code-notes/SKILL.md` 放入 Claude Code 的 skills 目錄。見 [INSTALL.zh-TW.md](./INSTALL.zh-TW.md#4-安裝-skill)。
5. 重新啟動 Claude Code，然後詢問：*「列一下最近關於 vditor 的筆記」*。

完整流程 → **[INSTALL.zh-TW.md](./INSTALL.zh-TW.md)**。

---

## 儲存庫結構

```
code-notes-skill/
├── README.md                      # 英文說明
├── README.zh-CN.md                # 簡體中文說明
├── README.zh-TW.md                # 你正在看的這份
├── README.ja.md                   # 日文說明
├── README.ko.md                   # 韓文說明
├── INSTALL.md                     # 英文安裝指南
├── INSTALL.zh-CN.md               # 簡體中文安裝指南
├── INSTALL.zh-TW.md               # 繁體中文安裝指南
├── INSTALL.ja.md                  # 日文安裝指南
├── INSTALL.ko.md                  # 韓文安裝指南
├── LICENSE                        # Apache-2.0
├── skills/
│   └── code-notes/
│       └── SKILL.md               # skill 本體（放入 ~/.claude/skills/）
├── docs/
│   ├── FEATURES.md                # 詳細功能介紹
│   ├── ARCHITECTURE.md            # skill → MCP 橋接 → 外掛 如何協作
│   ├── TROUBLESHOOTING.md         # 常見故障與修復
│   └── ROADMAP.md                 # 規劃中的工具與升級
└── screenshots/                   # 文件使用的圖片
```

---

## 工具清單

外掛在 `mcp__jetbrains__` 命名空間下註冊了三個工具：

| 工具 | 用途 |
|------|------|
| `search_code_notes_title` | 對筆記標題+內文做不分大小寫的子字串搜尋 |
| `create_code_note` | 建立筆記；支援 `title`、`body`、`parent_id`、`type`、`todo`、`done` |
| `update_code_note_content` | 依 UUID 覆寫既有筆記內文 |

完整參數說明與用法模式見 [`skills/code-notes/SKILL.md`](./skills/code-notes/SKILL.md)。

---

## 雙語觸發

skill 無需翻譯就能識別中英文表述。範例：

| 使用者輸入 | Skill 行為 |
|-----------|-----------|
| *"find my note on JGit push retry"* | `search_code_notes_title(q="JGit push retry")` |
| *"记一下: 周报模板 ..."* | `create_code_note(body="周报模板 ...")` |
| *"add a TODO: rotate the staging API key"* | `create_code_note(todo=True, ...)` |
| *"加待办：轮换 staging API key"* | `create_code_note(todo=True, ...)` |
| *"更新我那条关于 OAuth 的笔记 ..."* | `search_code_notes_title` → 確認 → `update_code_note_content` |

完整觸發對照表見 [`SKILL.md`](./skills/code-notes/SKILL.md#trigger-map-english)。

---

## 授權

Apache License 2.0 —— 見 [LICENSE](./LICENSE)。

skill 本身是一份文件產物；它不內附任何外掛原始碼。外掛原始碼位於 [beansoft/CodeScratch](https://github.com/beansoft/CodeScratch)。
