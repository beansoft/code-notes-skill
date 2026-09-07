# Installation Guide

**English** · [简体中文](./INSTALL.zh-CN.md) · [繁體中文](./INSTALL.zh-TW.md) · [日本語](./INSTALL.ja.md) · [한국어](./INSTALL.ko.md)

End-to-end setup: JetBrains plugin → MCP server → Claude Code bridge → skill drop-in → verification.

Estimated time: **5–10 minutes** if your IDE is already 2025.x.

---

## Prerequisites

| Requirement                 | Minimum               | Notes                                                               |
|-----------------------------|-----------------------|---------------------------------------------------------------------|
| JetBrains IDE               | 2025.2 (build 252+)   | IntelliJ IDEA, PyCharm, WebStorm, GoLand, Rider, etc. all supported |
| JetBrains MCP Server plugin | bundled in 2025.x     | Marketplace-installable on older builds                             |
| Claude Code                 | any recent release    | Verify with `claude --version`                                      |
| OS                          | macOS, Linux, Windows | The MCP bridge is cross-platform                                    |

---

## 1. Install the Code Notes plugin

Two options.

### Option A — from JetBrains Marketplace (recommended)

1. Open your JetBrains IDE.
2. `Settings` → `Plugins` → `Marketplace` tab.
3. Search for **Code Notes** (plugin ID `com.github.beansoft.iscratch`, historically listed under the "Notes / Code Scratch" name).
4. Click **Install**, then **Restart IDE**.

### Option B — from a local ZIP

1. Grab the latest release ZIP from the plugin repo: <https://plugins.jetbrains.com/plugin/17501-code-notes-symbol-notes-markdown-symbol-preview/versions>.
2. `Settings` → `Plugins` → gear icon → **Install Plugin from Disk...**.
3. Select the downloaded ZIP.
4. Restart the IDE.

### Verify install

- Open the **Notes** tool window (bottom of the IDE by default, or `View` → `Tool Windows` → `Code Notes`).
- Create a throwaway note titled `hello` with body `world`.
- If the note persists after an IDE restart, the plugin is working.

---

## 2. Enable the JetBrains MCP Server plugin

The Code Notes MCP tools live inside the JetBrains-wide MCP server.

1. `Settings` → `Plugins` → search **MCP Server** (vendor: JetBrains).
2. If it's marked **Bundled** and not disabled, you're done. Skip to step 3.
3. If missing (IDE older than 2025.x): install from the Marketplace, then restart.
4. Confirm the server is running: `Settings` → `Tools` → **MCP Server**. The status should read **Running** with a port shown (default is auto-selected).

> **Multiple IDE windows?** The MCP server binds per-project. Claude Code will talk to whichever IDE window is registered with the bridge below.

---

## 3. Add the JetBrains MCP bridge to Claude Code

Claude Code needs an MCP client that speaks to the JetBrains server. The official bridge is `@jetbrains/mcp-proxy`.

### One-time install

Add the server to your Claude Code MCP config. Two equivalent ways:

**CLI:**

```bash
claude mcp add jetbrains -- npx -y @jetbrains/mcp-proxy
```

**Manual edit** of `~/.claude.json` (or the project-scoped `.mcp.json`):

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

### Verify the bridge

Start Claude Code and run:

```
/mcp
```

You should see `jetbrains` listed as **connected**. Then confirm the Code Notes tools are exposed:

```
/mcp jetbrains
```

Expected tools (among others):

- `mcp__jetbrains__search_code_notes_title`
- `mcp__jetbrains__create_code_note`
- `mcp__jetbrains__update_code_note_content`

If any are missing, jump to [TROUBLESHOOTING → tools not registered](./docs/TROUBLESHOOTING.md#tool-name-not-registered).

---

## 4. Install the skill

Drop the skill folder into your Claude Code skills directory. Two scopes:

### User scope (available in every project)

```bash
mkdir -p ~/.claude/skills
cp -R skills/code-notes ~/.claude/skills/code-notes
```

### Project scope (only inside one repo)

```bash
mkdir -p /path/to/your/project/.claude/skills
cp -R skills/code-notes /path/to/your/project/.claude/skills/code-notes
```

Verify the file landed:

```bash
ls ~/.claude/skills/code-notes/SKILL.md
```

Restart Claude Code (or run `/skills` and confirm `code-notes` appears in the list).

---

## 5. Smoke test

With Claude Code running and your IDE open:

```
list my recent notes about "hello"
```

Expected: Claude invokes `mcp__jetbrains__search_code_notes_title(q="hello", ...)` and shows the throwaway note from step 1.

Then:

```
save this as a note titled "install-check": Code Notes MCP wired up on 2026-07-26
```

Expected: Claude invokes `mcp__jetbrains__create_code_note(...)` and echoes back the newly assigned UUID.
Open the **Notes** tool window — the note should appear immediately.

If both work: **install complete.**

---

## Upgrading

- **Plugin:** upgrade via `Settings` → `Plugins` → `Installed` → Update, or drop a newer ZIP via *Install from Disk*.
- **MCP bridge:** `npx` fetches the latest `@jetbrains/mcp-proxy` on each launch. No pinning required unless you want to freeze a version.
- **Skill:** `git pull` this repo, then re-copy `skills/code-notes/SKILL.md` on top of the previously installed one. Overwriting is safe — the skill is stateless.

---

## Uninstall

- Skill: `rm -rf ~/.claude/skills/code-notes`
- MCP bridge: `claude mcp remove jetbrains`
- Plugin: `Settings` → `Plugins` → `Installed` → Uninstall Code Notes.

Notes stored inside the plugin are **not** removed by any of the above. To delete data, use the IDE tool window (SQLite backend) or delete the Git working tree at `<gitRepoPath>/notes/` (Git/Markdown backend).

---

## Next steps

- Skim the [SKILL.md](./skills/code-notes/SKILL.md) — it's the source of truth for what Claude will do with each phrasing.
- Read [FEATURES.md](./docs/FEATURES.md) for the full plugin capability tour.
- Hit a snag? [TROUBLESHOOTING.md](./docs/TROUBLESHOOTING.md).
