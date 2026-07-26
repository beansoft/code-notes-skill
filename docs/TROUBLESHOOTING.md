# Troubleshooting

Most issues come from one of four places: **IDE not running**, **MCP server plugin disabled**, **bridge misconfigured**, **skill not loaded**. Walk the diagnosis in that order.

---

## Quick diagnostic

Run this inside Claude Code:

```
/mcp jetbrains
```

Expected output includes:

- `jetbrains: connected`
- Tool list containing `mcp__jetbrains__search_code_notes_title`, `mcp__jetbrains__create_code_note`, `mcp__jetbrains__update_code_note_content`.

Any deviation maps to a section below.

---

## `jetbrains: not connected` / bridge fails to start

**Cause candidates:**

1. Bridge command not installed. `npx -y @jetbrains/mcp-proxy` needs Node.js on `PATH`.
2. No JetBrains IDE running when Claude Code launched.
3. MCP Server plugin disabled inside the IDE.

**Fixes:**

- Confirm Node: `node --version` (any 18+ works).
- Open your JetBrains IDE first, **then** start Claude Code.
- `Settings` → `Tools` → `MCP Server` → confirm status = **Running**.
- If firewall / VPN interferes: check the IDE's MCP server port and allow localhost traffic on it.

---

## Tool name not registered

Symptom: bridge is connected but `mcp__jetbrains__search_code_notes_title` is missing from `/mcp jetbrains`.

**Cause candidates:**

1. Code Notes plugin not installed / disabled.
2. Code Notes plugin installed but built from a revision that predates the `NotesMcp` toolset.
3. `plugin_mcpserver.xml` not activated (e.g. optional dependency not met).

**Fixes:**

- `Settings` → `Plugins` → `Installed` → confirm **Code Notes** is enabled.
- Update to the latest plugin version — the MCP toolset was added in a recent release.
- If building from source: run `./gradlew buildPlugin` and reinstall from the generated ZIP.
- Restart the IDE **after** enabling — the MCP server registers toolsets on startup only.

> **Do not** work around this by having Claude read note files directly off disk. Silent fallback masks the root cause and can duplicate / desync data.

---

## `Search text is empty`

You (or the model) called `search_code_notes_title` with a blank `q`. Retry with a non-empty term.

---

## `body must not be blank` / `id must not be blank`

Required parameter omitted or whitespace-only.

- `create_code_note` needs a non-blank `body`.
- `update_code_note_content` needs both `id` and non-blank `body`.

Run `search_code_notes_title` first if you don't have the `id` in hand.

---

## `No note found with id ...`

The UUID is stale — the note was deleted or the id is from a prior IDE profile. Re-search to get a fresh id.

---

## `limit must be > 0`

Pass a positive integer for `limit`, or omit it (default 1000, capped ≤ 5000).

---

## Empty `items` + `more: false`

Genuine miss. Suggestions:

- Try a shorter substring (`"oauth"` instead of `"OAuth refresh 30d idle"`).
- Try Chinese variant if the note might be in Chinese, or vice versa.
- Check the trash — the plugin skips `deleted == 1` notes by default. You may need to restore via the IDE tool window first.

---

## `items` truncated (`more: true`)

Re-issue with a higher `limit` **or** tighten `q`. The server clamps `limit` to 5000; past that you need a narrower query.

---

## Skill isn't triggering

Symptom: Claude replies with generic text instead of invoking an MCP tool.

**Cause candidates:**

1. Skill file not in the expected directory.
2. Skill frontmatter malformed.
3. Model didn't recognize the trigger phrasing.

**Fixes:**

- `ls ~/.claude/skills/code-notes/SKILL.md` — must exist.
- Run `/skills` inside Claude Code — `code-notes` should be listed.
- Verify the `---` YAML frontmatter block at the top of `SKILL.md` parses cleanly (no tab indentation, no unclosed quotes).
- Try a canonical trigger from the skill:
  - English: *"find my note about vditor"*
  - Chinese: *"找一下关于 vditor 的笔记"*

---

## Notes appear in Claude but not in the IDE (or vice versa)

**Cause:** two IDE windows are open and the bridge attached to a different project than you're looking at.

**Fix:**

- Close the IDE window you're not using.
- Restart Claude Code so the bridge re-attaches to the surviving IDE.
- Confirm by asking Claude to `create_code_note` with a unique title, then watch **all** open IDE tool windows to see which one it lands in.

---

## Chinese input renders as `?????` or mojibake

**Cause:** an ancient plugin build with legacy encoding, or a terminal that isn't UTF-8.

**Fix:**

- Upgrade the plugin.
- Force UTF-8 in your terminal: `export LANG=en_US.UTF-8` (macOS/Linux) or set the codepage on Windows.
- Confirm the IDE's `Editor` → `File Encodings` is set to UTF-8.

---

## Still stuck?

Open an issue at the plugin repo with:

1. IDE product + build (e.g. `IntelliJ IDEA 2025.2.1`).
2. Plugin version (from `Settings` → `Plugins` → `Installed`).
3. Output of `/mcp jetbrains`.
4. Exact prompt you tried + Claude's response.

Repo: <https://github.com/beansoft/CodeScratch/issues>.
