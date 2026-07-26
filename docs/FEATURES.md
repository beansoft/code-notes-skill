# Features

The Code Notes plugin does a lot; the MCP skill only exposes a slice of it. This page covers **both** so you know what you get in-IDE vs. what Claude Code can drive remotely.

---

## MCP-driven (what this skill exposes)

The skill wires Claude Code into three verbs against your notes store.

### 1. Search notes by keyword

- Case-insensitive substring match over **title + body**.
- Backed by `NotesDataService.queryByTitle(q)`.
- Returns up to `limit` (default 1000, clamped ≤ 5000) plus a `more` flag when truncated.
- Chinese keywords passed through verbatim — no transliteration.

**Example:**

```
User: "did I save anything about the OAuth refresh quirk?"
→ mcp__jetbrains__search_code_notes_title(q="OAuth refresh")
```

### 2. Create notes

- Body required; title auto-derived from the body's first 100 chars when omitted.
- `type` drives syntax highlight (`markdown`, `java`, `kotlin`, `json`, ...).
- `parent_id` targets a folder; omit for Uncategorized / 未分类.
- `todo=True` promotes the note to a TODO item; combine with `done=True` when logging a completed action.

**Example:**

```
User: "add a TODO: rotate the staging API key"
→ mcp__jetbrains__create_code_note(
    title="Rotate staging API key",
    body="Rotate STAGING_API_KEY in Vault and redeploy api-gateway.",
    todo=True)
```

### 3. Update note content

- Overwrites the body by UUID. Requires a prior `search` to find the id.
- No native append — the skill emulates it by fetching current body + concatenating + writing back.
- Skill enforces disambiguation when the search returns multiple hits.

**Example:**

```
User: "append '## 2026-05 update — Also works with PKCE.' to my OAuth note"
→ search → confirm hit → update_code_note_content(id=..., body=existing+append)
```

---

## In-IDE only (not yet MCP)

Everything below is available in the IDE tool window today but has **no** corresponding MCP tool. If the user asks Claude to do one of these, the skill should surface that limitation instead of pretending to do it.

### Notes & organization

- Hierarchical folders / trees with drag-drop reorder.
- Pin notes to a source symbol (Java / Kotlin / PHP). Gutter icons appear next to the pinned symbol.
- Bookmarks list — jump back to a `path:line` anchor.
- Tag support with a dedicated tag panel.
- SpeedSearch on the tree.
- Language filter — narrow the tree to `.java`, `.kt`, `.md`, etc.

### Storage engines

Two backends, switchable in settings:

- **SQLite** — local `.db` file, single-user, zero-setup.
- **Markdown + Git** — notes stored as `<gitRepoPath>/notes/<folder>/<uuid>.md` with YAML frontmatter. Sync via any Git remote.

Legacy: **Evernote** cloud sync exists in the codebase but is deprecated by Evernote's API changes; treat it as best-effort.

### Editors

- **Vditor**-based visual Markdown editor (WYSIWYG or split view).
- Syntax-highlighted code editor for language snippets.
- Inline diagram rendering: **PlantUML**, **MindMap**, **Mermaid** (via Vditor).
- Font, theme, and dark-mode support inherited from the IDE.

### AI Assistant integration

The optional `plugin_aia.xml` module wires notes into the JetBrains AI Assistant. Independent of this Claude Code skill.

### Import / Export

- Paste image → auto-save + embed as Markdown reference.
- Copy note as HTML / Markdown / Plain text.
- Import from clipboard, file, or another notes tree.

---

## Bilingual support

Every trigger phrase in the skill is documented in **both English and Chinese**. The plugin UI, error messages, and note bodies preserve UTF-8 throughout — you can freely mix `中文`, English, and code in a single note.

The skill's language-matching rule: **mirror the user's language when replying**. User asks in Chinese → Claude replies in Chinese. Never auto-translate the note body when echoing it back.

---

## Guardrails baked into the skill

- **Multi-hit disambiguation:** if search returns >1 note, Claude asks the user to pick before writing.
- **Trash-safe:** notes with `deleted == 1` are skipped unless the user explicitly asks for trashed items.
- **Overwrite awareness:** update is described as overwrite; append pattern is documented so Claude reaches for it when the user says "add to" rather than "replace".
- **Fallback ban:** if the JetBrains MCP tools aren't registered, the skill tells the user to fix the bridge instead of silently reading `~/notes/*.md` off disk.

See the [Write-tool guardrails](../skills/code-notes/SKILL.md#write-tool-guardrails) section of SKILL.md for the source.
