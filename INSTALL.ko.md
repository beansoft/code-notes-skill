# 설치 가이드

**한국어** · [English](./INSTALL.md) · [简体中文](./INSTALL.zh-CN.md) · [繁體中文](./INSTALL.zh-TW.md) · [日本語](./INSTALL.ja.md)

엔드투엔드 설정: JetBrains 플러그인 → MCP server → Claude Code 브리지 → skill 배치 → 검증.

예상 소요 시간: IDE가 이미 2025.x라면 **5~10분**.

---

## 사전 요구 사항

| 요구 사항                     | 최소 버전             | 비고                                                                    |
|-------------------------------|-----------------------|-------------------------------------------------------------------------|
| JetBrains IDE                 | 2025.2 (build 252+)   | IntelliJ IDEA, PyCharm, WebStorm, GoLand, Rider 등 모두 지원            |
| JetBrains MCP Server 플러그인 | 2025.x에 번들 포함    | 이전 빌드는 Marketplace에서 설치 가능                                   |
| Claude Code                   | 최근 릴리스면 무엇이든 | `claude --version` 으로 확인                                            |
| OS                            | macOS, Linux, Windows | MCP 브리지는 크로스 플랫폼                                              |

---

## 1. Code Notes 플러그인 설치

방법은 두 가지.

### 방법 A —— JetBrains Marketplace에서 (권장)

1. JetBrains IDE를 엽니다.
2. `Settings` → `Plugins` → `Marketplace` 탭.
3. **Code Notes** 검색 (플러그인 ID `com.github.beansoft.iscratch`, 과거에는 "Notes / Code Scratch" 이름으로 등록되어 있었음).
4. **Install** 클릭 후 **Restart IDE**.

### 방법 B —— 로컬 ZIP에서

1. 플러그인 저장소에서 최신 릴리스 ZIP을 받습니다: <https://plugins.jetbrains.com/plugin/17501-code-notes-symbol-notes-markdown-symbol-preview/versions>.
2. `Settings` → `Plugins` → 톱니바퀴 아이콘 → **Install Plugin from Disk...**.
3. 다운로드한 ZIP을 선택합니다.
4. IDE를 재시작합니다.

### 설치 확인

- **Notes** 도구 창을 엽니다 (기본값은 IDE 하단, 또는 `View` → `Tool Windows` → `Code Notes`).
- 제목 `hello`, 본문 `world` 인 임시 노트를 만듭니다.
- IDE 재시작 후에도 노트가 남아 있으면 플러그인이 정상 동작하는 것입니다.

---

## 2. JetBrains MCP Server 플러그인 활성화

Code Notes의 MCP 도구는 IDE 전역 MCP server 안에서 동작합니다.

1. `Settings` → `Plugins` → **MCP Server** 검색 (공급자: JetBrains).
2. **Bundled** 로 표시되고 비활성화되어 있지 않다면 완료. 3단계로 이동.
3. 없다면 (IDE가 2025.x보다 오래된 경우): Marketplace에서 설치 후 재시작.
4. server 실행 확인: `Settings` → `Tools` → **MCP Server**. 상태가 **Running** 이고 포트가 표시되어야 합니다 (기본값은 자동 선택).

> **IDE 창이 여러 개인 경우?** MCP server는 project 단위로 바인딩됩니다. Claude Code는 아래 브리지에 등록된 IDE 창과 통신합니다.

---

## 3. JetBrains MCP 브리지를 Claude Code에 추가

Claude Code에는 JetBrains server와 통신할 MCP 클라이언트가 필요합니다. 공식 브리지는 `@jetbrains/mcp-proxy` 입니다.

### 일회성 설치

server를 Claude Code MCP 설정에 추가합니다. 동등한 두 가지 방법:

**CLI:**

```bash
claude mcp add jetbrains -- npx -y @jetbrains/mcp-proxy
```

**직접 편집** `~/.claude.json` (또는 project 범위의 `.mcp.json`):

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

### 브리지 확인

Claude Code를 시작하고 실행:

```
/mcp
```

`jetbrains` 가 **connected** 로 표시되어야 합니다. 이어서 Code Notes 도구가 노출되었는지 확인:

```
/mcp jetbrains
```

예상 도구 (다른 도구들과 함께):

- `mcp__jetbrains__search_code_notes_title`
- `mcp__jetbrains__create_code_note`
- `mcp__jetbrains__update_code_note_content`

하나라도 없으면 [TROUBLESHOOTING → 도구 미등록](./docs/TROUBLESHOOTING.md#tool-name-not-registered) 으로 이동.

---

## 4. skill 설치

skill 폴더를 Claude Code skills 디렉터리에 넣습니다. 범위는 두 가지:

### 사용자 범위 (모든 프로젝트에서 사용 가능)

```bash
mkdir -p ~/.claude/skills
cp -R skills/code-notes ~/.claude/skills/code-notes
```

### 프로젝트 범위 (특정 저장소 내에서만)

```bash
mkdir -p /path/to/your/project/.claude/skills
cp -R skills/code-notes /path/to/your/project/.claude/skills/code-notes
```

파일이 제대로 놓였는지 확인:

```bash
ls ~/.claude/skills/code-notes/SKILL.md
```

Claude Code를 재시작합니다 (또는 `/skills` 를 실행해 `code-notes` 가 목록에 나오는지 확인).

---

## 5. 스모크 테스트

Claude Code가 실행 중이고 IDE가 열려 있는 상태에서:

```
list my recent notes about "hello"
```

예상 동작: Claude가 `mcp__jetbrains__search_code_notes_title(q="hello", ...)` 를 호출하고 1단계의 임시 노트를 보여줍니다.

이어서:

```
save this as a note titled "install-check": Code Notes MCP wired up on 2026-07-26
```

예상 동작: Claude가 `mcp__jetbrains__create_code_note(...)` 를 호출하고 새로 배정된 UUID를 되돌려줍니다.
**Notes** 도구 창을 열면 노트가 즉시 나타나야 합니다.

둘 다 동작하면: **설치 완료.**

---

## 업그레이드

- **플러그인:** `Settings` → `Plugins` → `Installed` → Update 로 업그레이드하거나, *Install from Disk* 로 더 새로운 ZIP을 넣습니다.
- **MCP 브리지:** `npx` 가 실행할 때마다 최신 `@jetbrains/mcp-proxy` 를 가져옵니다. 버전을 고정하고 싶은 경우가 아니면 핀 고정은 필요 없습니다.
- **Skill:** 이 저장소를 `git pull` 한 뒤 `skills/code-notes/SKILL.md` 를 기존 설치 위치에 덮어씁니다. skill은 상태가 없으므로 덮어쓰기는 안전합니다.

---

## 제거

- Skill: `rm -rf ~/.claude/skills/code-notes`
- MCP 브리지: `claude mcp remove jetbrains`
- 플러그인: `Settings` → `Plugins` → `Installed` → Code Notes 제거.

위의 어떤 작업도 플러그인 내부에 저장된 노트를 **삭제하지 않습니다**. 데이터를 삭제하려면 IDE 도구 창을 사용하거나(SQLite 백엔드), `<gitRepoPath>/notes/` 의 Git 작업 트리를 삭제하세요(Git/Markdown 백엔드).

---

## 다음 단계

- [SKILL.md](./skills/code-notes/SKILL.md) 를 훑어보세요 —— 각 표현에 대해 Claude가 무엇을 할지에 대한 기준 문서입니다.
- 플러그인 전체 기능은 [FEATURES.md](./docs/FEATURES.md) 에서 확인하세요.
- 막혔다면? [TROUBLESHOOTING.md](./docs/TROUBLESHOOTING.md).
