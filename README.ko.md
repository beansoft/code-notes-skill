# Code Notes Skill for Claude Code

**한국어** · [English](./README.md) · [简体中文](./README.zh-CN.md) · [繁體中文](./README.zh-TW.md) · [日本語](./README.ja.md)

> Claude Code에서 JetBrains **Code Notes**를 바로 조작 —— 대화창을 벗어나지 않고 노트를 검색·생성·수정.

이 저장소는 JetBrains MCP 브리지를 통해 노트 작업을 [Code Notes (Code Scratch)](https://plugins.jetbrains.com/plugin/13931-json-formatter) IntelliJ 플러그인으로 라우팅하는 [Claude Code skill](https://docs.claude.com/en/docs/claude-code/skills)을 제공합니다.

설치하면 Claude Code가 다음과 같은 프롬프트를 이해합니다:

- *"단계를 영어와 한국어로 Code Notes에 저장해줘"*
- *"현재 파일을 설명하고 Code Notes에 저장해줘"*
- *"이 스니펫을 `oauth refresh quirk` 라는 이름의 노트로 저장해줘"*
- *"JGit push retry 관련 노트를 찾아줘"*
- *"배포 체크리스트 업데이트 —— 새 스모크 테스트 단계를 덧붙여줘"*
- *"TODO 추가: staging API key 교체"*

……그리고 각 요청을 실행 중인 IDE에 대한 올바른 MCP 도구 호출로 변환합니다.

---

## 스크린샷


![Notes guide](./screenshots/notes-guide.gif)

---

## 이 skill이 필요한 이유

Code Notes 플러그인은 이미 JetBrains MCP server 위에 `NotesMcp` 도구 세트를 노출합니다. `mcp__jetbrains__search_code_notes_title` 같은 원시 도구 이름도 동작하지만:

- Claude는 `Grep` / `Glob` / 파일시스템 읽기 대신 **언제** 이 도구를 써야 하는지 알아야 합니다.
- 트리거 표현이 영어와 중국어에 걸쳐 있고, TODO와 일반 노트, 고정 노트와 markdown도 구분해야 합니다.
- 결과 구조(`NoteLeafData`)에는 드러낼 필드(`id`, `code`, `url:line`, `deleted`)와 감출 필드가 섞여 있습니다.
- 쓰기 도구에는 가드레일이 필요합니다(다중 히트 검색의 모호성 해소, 휴지통을 조용히 건드리지 않기, update의 덮어쓰기 의미).

이 skill은 그런 컨텍스트를 묶어 제공해, Claude가 처음부터 정확히 라우팅하도록 합니다.

---

## 빠른 시작

1. JetBrains IDE(2025.x 이상)에 **Code Notes** 플러그인을 설치합니다. [INSTALL.ko.md](./INSTALL.ko.md#1-code-notes-플러그인-설치) 참고.
2. **JetBrains MCP Server** 플러그인이 활성화되어 있는지 확인합니다(2025.x에 번들 포함). [INSTALL.ko.md](./INSTALL.ko.md#2-jetbrains-mcp-server-플러그인-활성화) 참고.
3. Claude Code에서 JetBrains MCP 브리지를 설정합니다. [INSTALL.ko.md](./INSTALL.ko.md#3-jetbrains-mcp-브리지를-claude-code에-추가) 참고.
4. `skills/code-notes/SKILL.md`를 Claude Code skills 디렉터리에 넣습니다. [INSTALL.ko.md](./INSTALL.ko.md#4-skill-설치) 참고.
5. Claude Code를 재시작한 뒤 *"vditor 관련 최근 노트를 나열해줘"* 라고 물어봅니다.

전체 절차 → **[INSTALL.ko.md](./INSTALL.ko.md)**.

---

## 저장소 구조

```
code-notes-skill/
├── README.md                      # 영어 문서
├── README.zh-CN.md                # 중국어 간체 문서
├── README.zh-TW.md                # 중국어 번체 문서
├── README.ja.md                   # 일본어 문서
├── README.ko.md                   # 지금 보고 있는 문서
├── INSTALL.md                     # 영어 설치 가이드
├── INSTALL.zh-CN.md               # 중국어 간체 설치 가이드
├── INSTALL.zh-TW.md               # 중국어 번체 설치 가이드
├── INSTALL.ja.md                  # 일본어 설치 가이드
├── INSTALL.ko.md                  # 한국어 설치 가이드
├── LICENSE                        # Apache-2.0
├── skills/
│   └── code-notes/
│       └── SKILL.md               # skill 본체 (~/.claude/skills/ 에 배치)
├── docs/
│   ├── FEATURES.md                # 상세 기능 소개
│   ├── ARCHITECTURE.md            # skill → MCP 브리지 → 플러그인 연동 방식
│   ├── TROUBLESHOOTING.md         # 흔한 장애와 해결법
│   └── ROADMAP.md                 # 예정된 도구와 개선 사항
└── screenshots/                   # 문서에 쓰이는 이미지
```

---

## 도구 목록

플러그인은 `mcp__jetbrains__` 네임스페이스에 세 개의 도구를 등록합니다:

| 도구 | 용도 |
|------|------|
| `search_code_notes_title` | 노트 제목+본문에 대한 대소문자 구분 없는 부분 문자열 검색 |
| `create_code_note` | 노트 생성; `title`, `body`, `parent_id`, `type`, `todo`, `done` 지원 |
| `update_code_note_content` | UUID로 기존 노트 본문 덮어쓰기 |

전체 파라미터 레퍼런스와 패턴은 [`skills/code-notes/SKILL.md`](./skills/code-notes/SKILL.md) 안에 있습니다.

---

## 이중 언어 트리거

skill은 번역 없이 영어와 중국어 표현을 모두 인식합니다. 예시:

| 사용자 입력 | Skill 동작 |
|-----------|-----------|
| *"find my note on JGit push retry"* | `search_code_notes_title(q="JGit push retry")` |
| *"记一下: 周报模板 ..."* | `create_code_note(body="周报模板 ...")` |
| *"add a TODO: rotate the staging API key"* | `create_code_note(todo=True, ...)` |
| *"加待办：轮换 staging API key"* | `create_code_note(todo=True, ...)` |
| *"更新我那条关于 OAuth 的笔记 ..."* | `search_code_notes_title` → 확인 → `update_code_note_content` |

전체 트리거 매핑은 [`SKILL.md`](./skills/code-notes/SKILL.md#trigger-map-english)에 있습니다.

---

## 라이선스

Apache License 2.0 —— [LICENSE](./LICENSE) 참고.

skill 자체는 문서 산출물이며, 플러그인 소스는 포함하지 않습니다. 플러그인 소스는 [beansoft/CodeScratch](https://github.com/beansoft/CodeScratch)에 있습니다.
