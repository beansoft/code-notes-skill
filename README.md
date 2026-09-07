# Code Notes Skill for Claude Code

**English** · [简体中文](./README.zh-CN.md) · [繁體中文](./README.zh-TW.md) · [日本語](./README.ja.md) · [한국어](./README.ko.md)

> Talk to your JetBrains **Code Notes** from Claude Code — search, create, and update notes without leaving the chat.

This repo ships a [Claude Code skill](https://docs.claude.com/en/docs/claude-code/skills) that routes note operations through the JetBrains MCP bridge into the [Code Notes (Code Scratch)](https://plugins.jetbrains.com/plugin/13931-json-formatter) IntelliJ plugin.

Once installed, Claude Code understands prompts like:

- *"save the steps in English and Chinese to Code Notes"*
- *"explain the current file and save to Code Notes"
- *"save this snippet as a note called `oauth refresh quirk`"*
- *"find my note about the JGit push retry"*
- *"update the deployment checklist — append the new smoke test step"*
- *"加一个待办：轮换 staging API key"* (Chinese triggers supported)

...and turns each into the correct MCP tool call against your running IDE.

---

## Screenshots


![Notes guide](./screenshots/notes-guide.gif)

---

## Why this skill exists

The Code Notes plugin already exposes an `NotesMcp` toolset over the JetBrains MCP server. Raw tool names like `mcp__jetbrains__search_code_notes_title` are functional but:

- Claude needs to know **when** to reach for them vs. `Grep` / `Glob` / filesystem reads.
- Trigger phrasing spans English + Chinese, TODO vs. plain notes, pin-notes vs. markdown.
- Result shape (`NoteLeafData`) has fields worth surfacing (`id`, `code`, `url:line`, `deleted`) and fields to hide.
- Write tools need guardrails (disambiguate multi-hit searches, never touch trash silently, overwrite semantics on update).

The skill packages that context so Claude routes cleanly the first time.

---

## Quickstart

1. Install the **Code Notes** plugin in your JetBrains IDE (2025.x or newer). See [INSTALL.md](./INSTALL.md#1-install-the-code-notes-plugin).
2. Make sure the **JetBrains MCP Server** plugin is enabled (bundled in 2025.x). See [INSTALL.md](./INSTALL.md#2-enable-the-jetbrains-mcp-server-plugin).
3. Configure the JetBrains MCP bridge in Claude Code. See [INSTALL.md](./INSTALL.md#3-add-the-jetbrains-mcp-bridge-to-claude-code).
4. Drop `skills/code-notes/SKILL.md` into your Claude Code skills directory. See [INSTALL.md](./INSTALL.md#4-install-the-skill).
5. Restart Claude Code, then ask: *"list my recent notes about vditor"*.

Full walkthrough → **[INSTALL.md](./INSTALL.md)**.

---

## What's in this repo

```
code-notes-skill/
├── README.md                      # you are here
├── README.zh-CN.md                # Simplified Chinese
├── README.zh-TW.md                # Traditional Chinese
├── README.ja.md                   # Japanese
├── README.ko.md                   # Korean
├── INSTALL.md                     # step-by-step setup
├── INSTALL.zh-CN.md               # setup, Simplified Chinese
├── INSTALL.zh-TW.md               # setup, Traditional Chinese
├── INSTALL.ja.md                  # setup, Japanese
├── INSTALL.ko.md                  # setup, Korean
├── LICENSE                        # Apache-2.0
├── skills/
│   └── code-notes/
│       └── SKILL.md               # the skill itself (drop into ~/.claude/skills/)
├── docs/
│   ├── FEATURES.md                # detailed feature tour
│   ├── ARCHITECTURE.md            # how skill → MCP bridge → plugin fits together
│   ├── TROUBLESHOOTING.md         # common failure modes + fixes
│   └── ROADMAP.md                 # planned tools + upgrades
└── screenshots/                   # imagery used in docs
```

---

## Tool surface

Three tools registered by the plugin under the `mcp__jetbrains__` namespace:

| Tool | Purpose |
|------|---------|
| `search_code_notes_title` | Case-insensitive substring search across note titles + bodies |
| `create_code_note` | Create a note; supports `title`, `body`, `parent_id`, `type`, `todo`, `done` |
| `update_code_note_content` | Overwrite an existing note's body by UUID |

Full parameter reference and patterns live inside [`skills/code-notes/SKILL.md`](./skills/code-notes/SKILL.md).

---

## Bilingual triggers

The skill recognizes both English and Chinese phrasing without translation. A few examples:

| User says | Skill does |
|-----------|-----------|
| *"find my note on JGit push retry"* | `search_code_notes_title(q="JGit push retry")` |
| *"记一下: 周报模板 ..."* | `create_code_note(body="周报模板 ...")` |
| *"add a TODO: rotate the staging API key"* | `create_code_note(todo=True, ...)` |
| *"加待办：轮换 staging API key"* | `create_code_note(todo=True, ...)` |
| *"更新我那条关于 OAuth 的笔记 ..."* | `search_code_notes_title` → confirm → `update_code_note_content` |

The full trigger map is in [`SKILL.md`](./skills/code-notes/SKILL.md#trigger-map-english).

---

## License

Apache License 2.0 — see [LICENSE](./LICENSE).

The skill itself is a documentation artifact; it does not vendor any plugin source. Plugin source lives at [beansoft/CodeScratch](https://github.com/beansoft/CodeScratch).
