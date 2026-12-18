# 서브에이전트 모범 사례

![Last Updated](https://img.shields.io/badge/Last_Updated-Dec%2016%2C%202026%2011%3A32%20AM%20PKT-white?style=flat&labelColor=555) ![Version](https://img.shields.io/badge/Claude_Code-v2.1.348-blue?style=flat&labelColor=555)<br>
[![Implemented](https://img.shields.io/badge/Implemented-2ea44f?style=flat)](../implementation/claude-subagents-implementation.md)

Claude Code 서브에이전트 — frontmatter 필드와 공식 기본 제공 에이전트 종류를 정리했습니다.

<table width="100%">
<tr>
<td><a href="../">← Claude Code 모범 사례로 돌아가기</a></td>
<td align="right"><img src="../!/claude-jumping.svg" alt="Claude" width="60" /></td>
</tr>
</table>

---

## Frontmatter 필드 (16개)

| 필드 | 타입 | 필수 여부 | 설명 |
|-------|------|----------|-------------|
| `name` | string | 예 | 영어 소문자와 하이픈으로 만든 고유한 이름 |
| `description` | string | 예 | 언제 불러 쓸지 적습니다. Claude가 알아서 불러 쓰게 하려면 `"PROACTIVELY"`를 넣으세요 |
| `tools` | string/list | 아니요 | 쓸 수 있는 도구 목록을 쉼표로 구분해 적습니다 (예: `Read, Write, Edit, Bash`). 생략하면 모든 도구를 물려받습니다. `Agent(agent_type)` 문법으로 만들 수 있는 서브에이전트를 제한할 수 있으며, 예전 별칭인 `Task(agent_type)`도 여전히 작동합니다 |
| `disallowedTools` | string/list | 아니요 | 막을 도구 목록으로, 물려받았거나 지정한 목록에서 빠집니다 |
| `model` | string | 아니요 | 사용할 모델: `sonnet`, `opus`, `haiku`, 전체 모델 ID(예: `claude-opus-4-6`), 또는 `inherit` (기본값: `inherit`) |
| `permissionMode` | string | 아니요 | 권한 모드: `default`, `acceptEdits`, `auto`, `dontAsk`, `bypassPermissions`, 또는 `plan` |
| `maxTurns` | integer | 아니요 | 서브에이전트가 멈추기 전까지 스스로 진행할 수 있는 최대 차례 수 |
| `skills` | list | 아니요 | 시작할 때 에이전트 맥락에 미리 넣어 둘 스킬 이름 (단순히 쓸 수 있게 하는 게 아니라 전체 내용을 넣음) |
| `mcpServers` | list | 아니요 | 이 서브에이전트가 쓸 MCP 서버 — 서버 이름 문자열 또는 인라인 `{name: config}` 객체 |
| `hooks` | object | 아니요 | 이 서브에이전트에만 적용되는 단계별 훅. 모든 훅 이벤트를 지원하며, `PreToolUse`, `PostToolUse`, `Stop`을 가장 많이 씁니다 |
| `memory` | string | 아니요 | 계속 유지되는 메모리의 범위: `user`, `project`, 또는 `local` |
| `background` | boolean | 아니요 | `true`로 하면 항상 백그라운드 작업으로 실행됩니다 (기본값: `false`) |
| `effort` | string | 아니요 | 이 서브에이전트가 일할 때 쓸 생각 강도: `low`, `medium`, `high`, `xhigh`, `max` (Opus 4.6 전용). 기본값: 세션 설정을 물려받음 |
| `isolation` | string | 아니요 | `"worktree"`로 하면 임시 git worktree에서 실행됩니다 (바뀐 내용이 없으면 자동 정리) |
| `initialPrompt` | string | 아니요 | 이 에이전트가 메인 세션 에이전트로 실행될 때(`--agent` 또는 `agent` 설정 사용) 사용자의 첫 입력으로 자동 제출됩니다. 명령어와 스킬도 처리됩니다. 사용자가 입력한 프롬프트 앞에 붙습니다 |
| `color` | string | 아니요 | 작업 목록과 대화 기록에서 서브에이전트를 표시할 색: `red`, `blue`, `green`, `yellow`, `purple`, `orange`, `pink`, 또는 `cyan` |

---

## ![Official](../!/tags/official.svg) **(5)**

| # | 에이전트 | 모델 | 도구 | 설명 |
|---|-------|-------|-------|-------------|
| 1 | `general-purpose` | inherit | 전체 | 여러 단계로 된 복잡한 작업 — 조사, 코드 검색, 스스로 진행하는 작업에 쓰는 기본 에이전트 |
| 2 | `Explore` | haiku | 읽기 전용 (Write, Edit 없음) | 빠른 코드 검색과 탐색 — 파일 찾기, 코드 검색, 코드에 대한 질문 답변에 맞춰져 있습니다 |
| 3 | `Plan` | inherit | 읽기 전용 (Write, Edit 없음) | plan 모드에서 미리 조사하는 역할 — 코드를 쓰기 전에 코드를 살펴보고 구현 방법을 설계합니다 |
| 4 | `statusline-setup` | sonnet | Read, Edit | 사용자의 Claude Code 상태 표시줄 설정을 맞춰 줍니다 |
| 5 | `claude-code-guide` | haiku | Glob, Grep, Read, WebFetch, WebSearch | Claude Code 기능, Agent SDK, Claude API에 대한 질문에 답합니다 |

---

## 출처

- [맞춤 서브에이전트 만들기 — Claude Code 문서](https://code.claude.com/docs/en/sub-agents)
- [CLI 참고 자료 — Claude Code 문서](https://code.claude.com/docs/en/cli-reference)
- [Claude Code CHANGELOG](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)
