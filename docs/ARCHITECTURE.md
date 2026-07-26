# Architecture

How Claude Code, the JetBrains MCP bridge, and the Code Notes plugin fit together.

---

## Data flow at a glance

```
┌──────────────┐  natural-language request     ┌───────────────────┐
│  User        │──────────────────────────────▶│  Claude Code       │
└──────────────┘                                │  (skill routes)   │
                                                └────────┬──────────┘
                                                         │  MCP tool call
                                                         │  (JSON-RPC over stdio)
                                                         ▼
                                              ┌─────────────────────┐
                                              │ @jetbrains/mcp-proxy │
                                              │  (bridge client)    │
                                              └────────┬────────────┘
                                                       │  HTTP
                                                       ▼
                                              ┌─────────────────────┐
                                              │  JetBrains MCP       │
                                              │  Server plugin       │
                                              │  (in-IDE process)   │
                                              └────────┬────────────┘
                                                       │  in-process call
                                                       ▼
                                              ┌─────────────────────┐
                                              │  Code Notes plugin   │
                                              │  NotesMcp toolset    │
                                              └────────┬────────────┘
                                                       │
                                          ┌────────────┴────────────┐
                                          ▼                         ▼
                                  ┌───────────────┐        ┌────────────────┐
                                  │  SQLite DB    │        │  Git working   │
                                  │  (default)    │        │  tree /notes   │
                                  └───────────────┘        └────────────────┘
```

Every layer is loosely coupled — swap Claude Code for any MCP client, swap the SQLite backend for the Git backend, and nothing else changes.

---

## Components

### Claude Code (the client)

- Loads `~/.claude/skills/code-notes/SKILL.md` at startup.
- On each user turn, the model reads the skill and decides whether to invoke `mcp__jetbrains__search_code_notes_title`, `mcp__jetbrains__create_code_note`, or `mcp__jetbrains__update_code_note_content` — or something else entirely.
- Tool call params are validated by the JSON Schema advertised by the JetBrains server.

### `@jetbrains/mcp-proxy` (the bridge)

- Small Node package published by JetBrains.
- Started per Claude Code session via `npx -y @jetbrains/mcp-proxy`.
- Auto-discovers running JetBrains IDEs on `localhost` by scanning the MCP Server plugin's ports.
- Forwards MCP requests over HTTP; forwards tool results back verbatim.

### JetBrains MCP Server plugin

- Bundled in 2025.x IDEs; separately installable on older builds.
- Owns the HTTP endpoint and dispatches to registered toolsets.
- **Registration is XML-driven.** The Code Notes plugin declares `mcpServer.mcpToolset` in `META-INF/plugin_mcpserver.xml`, pointing at the `NotesMcp` Kotlin class. Every method annotated for exposure becomes a callable tool.

### Code Notes plugin — `NotesMcp` toolset

- Three methods currently exposed:
  - `searchByTitle(q, limit)` → wraps `NotesDataService.queryByTitle`.
  - `create(body, title?, parent_id?, type?, todo?, done?)` → wraps `NotesDataService.createLeaf`.
  - `updateContent(id, body)` → wraps `NotesDataService.updateContent`.
- All three return (or wrap) the shared `NoteLeafData` record.
- Errors bubble up as structured MCP tool errors — Claude sees the exact message (`"Search text is empty"`, `"No note found with id ..."`, etc.).

### Storage engines

- **SQLite** — default. Single-file DB in the IDE config directory. Fast; no external process.
- **Markdown + Git** — notes stored on disk as `<gitRepoPath>/notes/<folder>/<uuid>.md`, each file prefaced with YAML frontmatter (title, type, created, modified, parent). Sync via any Git remote you own.

The MCP surface is engine-agnostic — both backends expose the same `NoteLeafData` shape.

---

## Why the skill exists (vs. calling raw tools)

Nothing stops you from prompting *"call `mcp__jetbrains__create_code_note` with body='...'"* — the tool is already there. The skill earns its keep by encoding:

1. **When** to reach for a note tool vs. `Grep`, `Glob`, or filesystem reads.
2. **Trigger recognition** across bilingual phrasing, TODO variants, pin-note vs. plain-note, etc.
3. **Result framing** — which `NoteLeafData` fields to surface (`id`, `code`, `url:line`) and which to suppress (`deleted`, `sorted`).
4. **Write guardrails** — disambiguate multi-hit searches, treat update as overwrite, don't touch trash silently.
5. **Failure diagnosis** — surface tool-registration issues loudly instead of silently falling back to reading `~/notes/*.md`.

Without the skill, the model reinvents these rules turn-by-turn and gets it wrong often enough to matter.

---

## Extension surface

Want to add a new tool (e.g. `delete_code_note`, `list_folders`, `move_note`)? Sequence:

1. Add the method on `NotesMcp` in the plugin.
2. Add / update the toolset registration in `plugin_mcpserver.xml`.
3. Rebuild + reinstall the plugin.
4. Update `skills/code-notes/SKILL.md` — parameter table, trigger phrases, result framing, failure modes.
5. Bump the version in this repo, cut a release.

The bridge and Claude Code don't need any changes — they pick up new tools automatically on next MCP handshake.

---

## Non-goals

- **No filesystem fallback.** If MCP is down, the skill refuses to read notes off disk. Users get an explicit error, not stale/duplicated data.
- **No cross-IDE aggregation.** One Claude Code session talks to one JetBrains IDE at a time (the one the bridge attaches to). If you run two IDEs simultaneously, only one wins.
- **No delete tool (yet).** By design — deletion is destructive and current UX pushes it into the IDE tool window where the user sees what they're removing. Tracked in [ROADMAP.md](./ROADMAP.md).
