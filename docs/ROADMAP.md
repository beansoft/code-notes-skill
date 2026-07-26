# Roadmap

Ideas queued for future MCP tools and skill upgrades. Nothing here is committed — this is a signal of intent, not a promise.

---

## Near term

### `delete_code_note`

Currently deletion is IDE-only by design (destructive, easy to fat-finger from a chat). If added, it needs:

- Confirmation-in-the-loop pattern — the skill must ask the user to confirm before invoking.
- Soft-delete (moves to trash) rather than hard-delete.
- A companion `restore_code_note` tool.

### `list_folders`

Read-only listing of the folder tree so Claude can suggest `parent_id` values instead of always defaulting to Uncategorized.

- Returns `[{id, name, parent_id}]`.
- Enables prompts like *"create a note under the `Deploys` folder"*.

### `append_code_note_content`

First-class append. Removes the current fetch-then-overwrite dance the skill emulates. Prevents lost-update races if two clients edit the same note.

---

## Medium term

### Structured search

- Filter by `type` (only Markdown, only Java, ...).
- Filter by tag.
- Filter by date range (`created_after`, `modified_before`).
- Filter by folder subtree.

Backend already supports most of this — just needs MCP surface.

### Pin-note support

Expose the pin-notes API so Claude can:

- Enumerate all pin notes attached to a source file.
- Create a pin note bound to a symbol (`file`, `line`, `symbol_fqn`).
- Follow a pin note back to `path:line`.

### Bulk operations

- `create_code_notes(batch=[...])` — one round-trip for many notes (great for importing).
- `search_and_update(q=..., replacement=...)` — with dry-run mode.

---

## Longer term

### Two-way sync signals

Push change events **from** the plugin **to** Claude Code so an in-IDE edit invalidates any cached ids the model is holding.

### Web / mobile client

The MCP transport is IDE-bound today. A headless daemon serving the same toolset would let Claude Code reach notes without a running IDE — useful for CI or remote workflows.

### AI-native features exposed via MCP

The plugin already has AI Assistant integration (`plugin_aia.xml`). A `summarize_folder` or `extract_todos_from_folder` MCP tool would let Claude drive those without duplicating the model calls.

---

## Explicit non-goals

- **No credential storage.** MCP tools will never hold API keys, OAuth tokens, or Evernote secrets. Those stay in the IDE's secure storage.
- **No public-network exposure.** The MCP server is `localhost`-only by design. Any remote-access story goes through a separate authenticated daemon, not by binding to `0.0.0.0`.
- **No auto-translation of note bodies.** Bilingual is a preservation contract, not a translation feature.

---

## Contributing an idea

Open a discussion / issue at <https://github.com/beansoft/CodeScratch/issues>. Include:

- The prompt you'd want Claude to handle.
- The current workaround (or lack thereof).
- Any privacy / safety considerations.
