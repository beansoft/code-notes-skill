---
name: code-notes
description: Search, create, and update the user's Code notes (Java/Kotlin/PHP code snippets, markdown notes, TODOs, bookmarks) via the plugin's MCP toolset. Trigger in English ("my notes", "code notes",  "recall a snippet", "find a TODO", "save this for later", "write that down", "update my note") OR in Chinese ("我的笔记", "代码笔记", "Code Notes 笔记", "草稿笔记", "搜索笔记", "查找笔记", "找一下笔记", "保存笔记", "记下来", "记一下", "添加笔记", "新建笔记", "更新笔记", "修改笔记", "我之前记的", "待办" tied to the IDE notes panel). Routes through JetBrains MCP bridge tools `mcp__jetbrains__search_code_notes_title`, `mcp__jetbrains__create_code_note`, `mcp__jetbrains__update_code_note_content`. Do NOT use for project source code search — use Grep / Glob for that.
---

# Code Notes (Search + Write)

The Code Notes IntelliJ plugin keeps the user's personal notes, code snippets, bookmarks, and TODO items inside their IDE. Notes are persisted either in a local SQLite DB or a Markdown/Git working tree (depending on the `storageEngine` setting). The plugin exposes the `NotesMcp` toolset, registered via `mcpServer.mcpToolset` (see `META-INF/plugin_mcpserver.xml`).

This skill covers all three exposed tools: one read, two writes.

## Prerequisites

1. JetBrains IDE running with the Code Notes plugin installed and enabled.
2. The `com.intellij.mcpServer` plugin enabled in that IDE (bundled in 2025.x; otherwise installable from the marketplace).
3. Claude Code has the JetBrains MCP bridge configured. The available tool list should contain `mcp__jetbrains__search_code_notes_title`, `mcp__jetbrains__create_code_note`, and `mcp__jetbrains__update_code_note_content`. If any are missing, the IDE isn't running, the MCP Server plugin is disabled, or the plugin hasn't been rebuilt since the toolset was added. Surface the cause explicitly — do not silently fall back to filesystem reads/writes of the note files.

## Trigger map (English)

| User intent                                                                                | Tool                                                      |
|--------------------------------------------------------------------------------------------|-----------------------------------------------------------|
| "what did I note about X" / "find my note on X" / "did I write down …" / "recall my TODO"  | `search_code_notes_title`                                 |
| "save this as a note" / "remember this" / "add a TODO for X" / "put that in my code notes" | `create_code_note`                                        |
| "update my note about X" / "edit that snippet I saved" / "replace the body of note <id>"   | `update_code_note_content` (usually preceded by a search) |

## 触发词对照表 (Chinese)

中文用户的触发短语 → 对应工具：

| 用户意图                                                                                                            | 工具                                                     |
|---------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------|
| "找一下我之前关于 X 的笔记" / "查一下我的笔记里有没有 …" / "搜笔记: X" / "我之前记过 X 吗" / "在 Code Notes 里找 X" | `search_code_notes_title`                                |
| "把这段记下来" / "保存为笔记" / "记一下: X" / "新建一条笔记" / "添加到我的代码笔记" / "存为草稿" / "加一个待办: X"  | `create_code_note`                                       |
| "更新我那条关于 X 的笔记" / "把这条笔记内容改成 …" / "覆盖笔记 <id> 的正文" / "改一下我之前保存的代码片段"          | `update_code_note_content` (通常先 `search` 再 `update`) |

说明：参数本身是英文键（`q`、`body`、`title`、`parent_id`、`type`、`id`），即便用户用中文提问也按英文键传值；`body` / `title` 内容直接保留用户的中文原文。

**Do NOT use these tools for / 不要用这些工具做：**
- Searching project source code — use `Grep` / `Glob` / the code-review-graph MCP tools.（搜索项目源码用 `Grep` / `Glob` / `code-review-graph`，不要走这里。）
- Filesystem search outside the IDE — use `Bash` with `find` / `rg`.（IDE 之外的文件系统搜索用 `Bash` + `find` / `rg`。）
- Deleting notes — no delete tool exists yet; the user does this via the IDE tool window.（暂无删除工具，删除请用户在 IDE 工具窗口操作。）

## Shared result shape — `NoteLeafData`

All three tools return (or wrap) this record:

```json
{
  "id": "uuid",
  "name": "Note title",
  "created": 1716998400000,
  "modified": 1717000000000,
  "parentId": "uuid-of-parent-folder",
  "code": "verbatim note body / snippet",
  "type": "markdown | java | kotlin | json | ...",
  "line": 42,
  "url": "src/main/java/Foo.java",
  "deleted": null,
  "sorted": null
}
```

Fields worth surfacing to the user:
- `id` — needed for any follow-up `update_code_note_content` call. Echo it back when relevant.
- `name` — note title.
- `code` — full body (render verbatim in a fenced block tagged with `type` when set; do NOT paraphrase).
- `url` + `line` — only set for "pin notes" tied to a source location; turn into `path:line` so the user can jump.
- `created` / `modified` — epoch ms; convert before showing.
- `deleted == 1` — note is in trash. Skip unless the user explicitly asked for trashed notes.

## `mcp__jetbrains__search_code_notes_title`

Fast substring search over the user's notes. Backed by `NotesDataService.queryByTitle(q)` — case-insensitive `contains` over title and body.

**Parameters**

| Name    | Type   | Default | Notes                                                         |
|---------|--------|---------|---------------------------------------------------------------|
| `q`     | string | —       | Search text. Empty / blank fails with `Search text is empty`. |
| `limit` | int    | 1000    | Max results returned. Server clamps to ≤ 5000.                |

**Returns** `{ items: NoteLeafData[], more: boolean }`. `more: true` means additional matches exist past `limit` — re-issue with a higher `limit` or a tighter `q`.

### Patterns

```
# Single keyword
mcp__jetbrains__search_code_notes_title(q="vditor", limit=20)

# Multi-word phrase (case-insensitive contains)
mcp__jetbrains__search_code_notes_title(q="JGit push retry", limit=10)

# Wide trawl
mcp__jetbrains__search_code_notes_title(q="todo", limit=500)

# Chinese keyword — pass the user's term verbatim, no transliteration.
# User: "帮我找一下关于线程池的笔记"
mcp__jetbrains__search_code_notes_title(q="线程池", limit=20)

# Chinese phrase
# User: "找一下 OAuth 续期那条笔记"
mcp__jetbrains__search_code_notes_title(q="OAuth 续期", limit=10)
```

## `mcp__jetbrains__create_code_note`

Create a new note. Body required; title optional (auto-derived when omitted).

**Parameters**

| Name        | Type    | Default    | Notes                                                                                                                                  |
|-------------|---------|------------|----------------------------------------------------------------------------------------------------------------------------------------|
| `body`      | string  | —          | Note body / code. Required, must be non-blank.                                                                                         |
| `title`     | string  | —          | When blank / omitted, derived from `body`: whitespace collapsed, trimmed, first 100 chars.                                             |
| `parent_id` | string  | —          | Destination folder UUID. Omit → Uncategorized root.                                                                                    |
| `type`      | string  | `markdown` | Language tag (`markdown`, `java`, `kotlin`, `json`, ...). Drives syntax highlight.                                                     |
| `todo`      | boolean | `false`    | When `true`, the note is created as a TODO item (`noteKind = todo`). Combine with `done` to set the initial checked state.             |
| `done`      | boolean | `false`    | Only meaningful when `todo=true`. `true` → TODO is created already checked; `false`/omitted → unchecked. Ignored when `todo` is false. |

**Returns** the created `NoteLeafData` with its freshly-assigned UUID `id`. Always relay the `id` back so the user (or you, in a follow-up turn) can reference it.

### Patterns

```
# Auto-title (body becomes title source)
mcp__jetbrains__create_code_note(body="curl -s https://api.x/y | jq '.data'")

# Explicit title + language
mcp__jetbrains__create_code_note(
    title="OAuth refresh quirk",
    body="Refresh tokens expire if unused for 30d. Workaround: ping monthly cron.",
    type="markdown")

# Drop into a specific folder
mcp__jetbrains__create_code_note(
    body="public final class Foo { ... }",
    type="java",
    parent_id="a09b...uuid-of-folder")

# Chinese body — title auto-derives from the first 100 Chinese characters.
# User: "把这段记下来: 周报模板..."
mcp__jetbrains__create_code_note(body="周报模板:\n1. 本周完成\n2. 下周计划\n3. 风险")

# Chinese title + body
# User: "新建笔记，标题叫『部署清单』，内容是 ..."
mcp__jetbrains__create_code_note(
    title="部署清单",
    body="1. 检查灰度开关\n2. 跑回归脚本\n3. 通知运维",
    type="markdown")

# TODO note — unchecked
# User: "add a TODO: rotate the staging API key" / "加一个待办: 轮换 staging API key"
mcp__jetbrains__create_code_note(
    title="Rotate staging API key",
    body="Rotate STAGING_API_KEY in Vault and redeploy api-gateway.",
    todo=True)

# TODO note — already done (logging a completed action)
mcp__jetbrains__create_code_note(
    title="Bumped vditor to 3.10",
    body="Upgraded vditor from 3.9.8 → 3.10.0; smoke-tested on macOS.",
    todo=True,
    done=True)
```

**TODO trigger phrases.** When the user uses any of these wordings, set `todo=True`:
- English: "add a TODO", "make a TODO", "remind me to", "task: …", "todo: …"
- Chinese: "加一个待办", "加待办", "新建待办", "记一个待办", "TODO: …"

Default `done` to `false` (unchecked). Only set `done=True` when the user is logging something they've **already finished** ("done: …", "已完成: …", "已做完: …").

## `mcp__jetbrains__update_code_note_content`

Overwrite an existing note's body. Identified by UUID.

**Parameters**

| Name   | Type   | Default | Notes                                  |
|--------|--------|---------|----------------------------------------|
| `id`   | string | —       | UUID of the note to update. Required.  |
| `body` | string | —       | New body. Required, must be non-blank. |

**Returns** the updated `NoteLeafData`. Fails with `No note found with id ...` if the id doesn't exist.

### Patterns

```
# Locate first, then update
search = mcp__jetbrains__search_code_notes_title(q="OAuth refresh", limit=5)
# pick the right hit (confirm with user when >1 result), then:
mcp__jetbrains__update_code_note_content(
    id=search.items[0].id,
    body="Refresh tokens expire after 30d idle. Cron: 0 3 * * 0 /opt/bin/ping-oauth")

# Append pattern — overwrite with old + new (no native append tool)
existing = mcp__jetbrains__search_code_notes_title(q="...").items[0]
mcp__jetbrains__update_code_note_content(
    id=existing.id,
    body=existing.code + "\n\n## 2026-05 update\nAlso works with PKCE.")
```

### Write-tool guardrails

- When `search_code_notes_title` returns multiple hits, **ask the user to disambiguate** before updating; never auto-pick.
- Don't touch trash notes (`deleted == 1`) without explicit confirmation.
- `update_code_note_content` **overwrites**; if the user wants to add, fetch the existing `code` first and concatenate.
- Always echo the resulting body (or a diff summary) back so the user can verify what landed.

## Response framing

When relaying tool output to the user:

1. **Search:** lead with the count of matches (English: `Found N notes for "<q>"`; Chinese: `找到 N 条匹配「<q>」的笔记`). For each match show title, optional `path:line` anchor, and the body in a fenced block tagged with `type`. If `more == true`, tell the user to widen the search. Render `code` verbatim — these are the user's own words.
2. **Create:** confirm what was created with a single line — title, id, parent folder name (or "Uncategorized" / 未分类). Show the body back only when the user passed it verbatim (so they can see it landed). Chinese example: `已创建笔记「<title>」，id=<id>，位于「未分类」`。
3. **Update:** echo the new body (or a unified diff when the change is small) plus the `modified` timestamp converted to a readable date. Chinese example: `已更新笔记 <id>，新内容如下，修改时间 2026-05-29 10:32`。

**Language matching rule:** mirror the user's language. User wrote in Chinese → reply in Chinese. User wrote in English → reply in English. Mixed → match the dominant language. Never auto-translate the user's note body when echoing it back.

## Failure modes

| Error / state                 | Cause                                                                                          | Action                                                                   |
|-------------------------------|------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------|
| `Search text is empty`        | `q` blank                                                                                      | Ask user for a non-empty term.                                           |
| `body must not be blank`      | create/update with empty body                                                                  | Ask user for content.                                                    |
| `id must not be blank`        | update called without id                                                                       | Run `search_code_notes_title` first.                                     |
| `No note found with id ...`   | id doesn't exist                                                                               | The note was deleted, or the id is stale. Re-search.                     |
| `limit must be > 0`           | `limit ≤ 0` passed                                                                             | Use the default (1000) or a positive number.                             |
| Tool name not registered      | IDE not running, MCP server plugin off, Code Notes not loaded, plugin not rebuilt after change | Surface exact cause; do not silently fall back to filesystem operations. |
| Empty `items` + `more: false` | Genuine miss                                                                                   | Suggest shorter / different keyword.                                     |

## Out of scope

- No `delete_code_note` tool yet — deletion via IDE tool window only.
- No folder CRUD via MCP — create / rename / move folders inside the IDE.
- For Markdown / Git engine notes the on-disk path follows `<gitRepoPath>/notes/<folder name>/<uuid>.md` with YAML frontmatter — readable via standard `Read` / `Bash` if MCP is unavailable, but prefer the MCP tools because they index both storage engines (SQLite + Git) uniformly.
