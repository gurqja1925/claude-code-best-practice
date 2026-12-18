# CLI 시작 플래그 모범 사례

![Last Updated](https://img.shields.io/badge/Last_Updated-Mar%2002%2C%202026-white?style=flat&labelColor=555)

터미널에서 Claude Code를 실행할 때 쓰는 시작 플래그, 최상위 하위 명령어, 시작용 환경 변수를 정리한 참고 자료입니다.

<table width="100%">
<tr>
<td><a href="../">← Claude Code 모범 사례로 돌아가기</a></td>
<td align="right"><img src="../!/claude-jumping.svg" alt="Claude" width="60" /></td>
</tr>
</table>

---

## 목차

1. [세션 관리](#session-management)
2. [모델 및 설정](#model--configuration)
3. [권한 및 보안](#permissions--security)
4. [출력 및 형식](#output--format)
5. [시스템 프롬프트](#system-prompt)
6. [에이전트 및 서브에이전트](#agent--subagent)
7. [MCP 및 플러그인](#mcp--plugins)
8. [디렉터리 및 작업 공간](#directory--workspace)
9. [예산 및 한도](#budget--limits)
10. [연동](#integration)
11. [초기화 및 유지 관리](#initialization--maintenance)
12. [디버그 및 진단](#debug--diagnostics)
13. [설정 덮어쓰기](#settings-override)
14. [버전 및 도움말](#version--help)
15. [하위 명령어](#subcommands)
16. [환경 변수](#environment-variables)

---

## 세션 관리 <a id="session-management"></a>

| 플래그 | 짧은 형태 | 설명 |
|------|-------|-------------|
| `--continue` | `-c` | 현재 폴더에서 가장 최근에 나눈 대화를 이어서 진행합니다 |
| `--resume` | `-r` | ID나 이름으로 특정 세션을 다시 열거나, 목록에서 고를 수 있는 선택 화면을 보여 줍니다 |
| `--from-pr <NUMBER\|URL>` | | 특정 GitHub PR과 연결된 세션을 다시 엽니다 |
| `--fork-session` | | 세션을 다시 열 때 새 세션 ID를 만듭니다 (`--resume` 또는 `--continue`와 함께 사용) |
| `--session-id <UUID>` | | 지정한 세션 ID를 사용합니다 (올바른 UUID여야 함) |
| `--no-session-persistence` | | 세션을 저장하지 않습니다 (print 모드 전용) |
| `--remote` | | claude.ai에 새 웹 세션을 만듭니다 |
| `--teleport` | | 웹 세션을 내 컴퓨터의 터미널로 가져와 이어서 진행합니다 |

---

## 모델 및 설정 <a id="model--configuration"></a>

| 플래그 | 짧은 형태 | 설명 |
|------|-------|-------------|
| `--model <NAME>` | | 별칭(`sonnet`, `opus`, `haiku`)이나 전체 모델 ID로 사용할 모델을 정합니다 |
| `--fallback-model <NAME>` | | 기본 모델이 붐빌 때 자동으로 대신 쓸 모델입니다 (print 모드 전용) |
| `--betas <LIST>` | | API 요청에 넣을 베타 헤더입니다 (API 키 사용자 전용) |

---

## 권한 및 보안 <a id="permissions--security"></a>

| 플래그 | 짧은 형태 | 설명 |
|------|-------|-------------|
| `--dangerously-skip-permissions` | | 모든 권한 확인 창을 건너뜁니다. 매우 조심해서 사용하세요 |
| `--allow-dangerously-skip-permissions` | | 권한 건너뛰기를 바로 켜지는 않고, 선택할 수 있는 옵션으로만 열어 둡니다 |
| `--permission-mode <MODE>` | | 지정한 권한 모드로 시작합니다: `default`, `plan`, `acceptEdits`, `bypassPermissions` |
| `--allowedTools <TOOLS>` | | 묻지 않고 바로 실행할 도구 목록입니다 (권한 규칙 문법 사용) |
| `--disallowedTools <TOOLS>` | | 모델이 아예 볼 수 없도록 빼 버릴 도구 목록입니다 |
| `--tools <TOOLS>` | | Claude가 쓸 수 있는 기본 내장 도구를 제한합니다 (모두 끄려면 `""` 사용) |
| `--permission-prompt-tool <TOOL>` | | 대화형이 아닌 모드에서 권한 확인을 대신 처리할 MCP 도구를 지정합니다 |

---

## 출력 및 형식 <a id="output--format"></a>

| 플래그 | 짧은 형태 | 설명 |
|------|-------|-------------|
| `--print` | `-p` | 대화형 화면 없이 답변만 출력합니다 (headless/SDK 모드) |
| `--output-format <FORMAT>` | | 출력 형식: `text`, `json`, `stream-json` |
| `--input-format <FORMAT>` | | 입력 형식: `text`, `stream-json` |
| `--json-schema <SCHEMA>` | | 지정한 스키마에 맞는지 검증된 JSON을 받습니다 (print 모드 전용) |
| `--include-partial-messages` | | 스트리밍 중간 이벤트까지 포함합니다 (`--print`와 `--output-format=stream-json`이 필요) |
| `--verbose` | | 한 차례씩 주고받은 내용을 모두 보여 주는 자세한 로그를 켭니다 |

---

## 시스템 프롬프트 <a id="system-prompt"></a>

| 플래그 | 짧은 형태 | 설명 |
|------|-------|-------------|
| `--system-prompt <TEXT>` | | 시스템 프롬프트 전체를 직접 쓴 내용으로 바꿉니다 |
| `--system-prompt-file <PATH>` | | 파일에서 시스템 프롬프트를 불러와 기본값을 대체합니다 (print 모드 전용) |
| `--append-system-prompt <TEXT>` | | 기본 시스템 프롬프트 뒤에 직접 쓴 내용을 덧붙입니다 |
| `--append-system-prompt-file <PATH>` | | 기본 프롬프트 뒤에 파일 내용을 덧붙입니다 (print 모드 전용) |

---

## 에이전트 및 서브에이전트 <a id="agent--subagent"></a>

| 플래그 | 짧은 형태 | 설명 |
|------|-------|-------------|
| `--agent <NAME>` | | 현재 세션에서 사용할 에이전트를 지정합니다 |
| `--agents <JSON>` | | JSON으로 맞춤 서브에이전트를 그때그때 정의합니다 |
| `--teammate-mode <MODE>` | | 에이전트 팀을 보여 주는 방식을 정합니다: `auto`, `in-process`, `tmux` |

---

## MCP 및 플러그인 <a id="mcp--plugins"></a>

| 플래그 | 짧은 형태 | 설명 |
|------|-------|-------------|
| `--mcp-config <PATH\|JSON>` | | JSON 파일이나 문자열에서 MCP 서버를 불러옵니다 |
| `--strict-mcp-config` | | `--mcp-config`에 있는 MCP 서버만 쓰고 나머지는 모두 무시합니다 |
| `--plugin-dir <PATH>` | | 이번 세션에서만 해당 폴더의 플러그인을 불러옵니다 (여러 번 지정 가능) |

---

## 디렉터리 및 작업 공간 <a id="directory--workspace"></a>

| 플래그 | 짧은 형태 | 설명 |
|------|-------|-------------|
| `--add-dir <PATH>` | | Claude가 접근할 수 있는 작업 폴더를 추가합니다 |
| `--worktree` | `-w` | 따로 분리된 git worktree(HEAD에서 갈라져 나온 작업 공간)에서 Claude를 시작합니다 |

---

## 예산 및 한도 <a id="budget--limits"></a>

| 플래그 | 짧은 형태 | 설명 |
|------|-------|-------------|
| `--max-budget-usd <AMOUNT>` | | API 호출에 쓸 수 있는 최대 금액(달러)으로, 넘으면 멈춥니다 (print 모드 전용) |
| `--max-turns <NUMBER>` | | 에이전트가 스스로 진행하는 차례 수를 제한합니다 (print 모드 전용) |

---

## 연동 <a id="integration"></a>

| 플래그 | 짧은 형태 | 설명 |
|------|-------|-------------|
| `--chrome` | | 웹 자동화를 위해 Chrome 브라우저 연동을 켭니다 |
| `--no-chrome` | | 이번 세션에서 Chrome 브라우저 연동을 끕니다 |
| `--ide` | | 사용할 수 있는 IDE가 딱 하나일 때 시작과 동시에 자동으로 연결합니다 |

---

## 초기화 및 유지 관리 <a id="initialization--maintenance"></a>

| 플래그 | 짧은 형태 | 설명 |
|------|-------|-------------|
| `--init` | | 초기화 훅을 실행한 뒤 대화형 모드를 시작합니다 |
| `--init-only` | | 초기화 훅만 실행하고 종료합니다 (대화형 세션 없음) |
| `--maintenance` | | 유지 관리 훅을 실행하고 종료합니다 |

---

## 디버그 및 진단 <a id="debug--diagnostics"></a>

| 플래그 | 짧은 형태 | 설명 |
|------|-------|-------------|
| `--debug <CATEGORIES>` | | 디버그 모드를 켭니다. 원하면 분야별로 걸러 볼 수 있습니다 (예: `"api,hooks"`) |

---

## 설정 덮어쓰기 <a id="settings-override"></a>

| 플래그 | 짧은 형태 | 설명 |
|------|-------|-------------|
| `--settings <PATH\|JSON>` | | 불러올 설정 JSON 파일 경로 또는 JSON 문자열입니다 |
| `--setting-sources <LIST>` | | 불러올 설정 출처를 쉼표로 구분해 적습니다: `user`, `project`, `local` |
| `--disable-slash-commands` | | 이번 세션에서 모든 스킬과 슬래시 명령어를 끕니다 |

---

## 버전 및 도움말 <a id="version--help"></a>

| 플래그 | 짧은 형태 | 설명 |
|------|-------|-------------|
| `--version` | `-v` | 버전 번호를 보여 줍니다 |
| `--help` | `-h` | 도움말을 보여 줍니다 |

---

## 하위 명령어 <a id="subcommands"></a>

다음은 `claude <subcommand>` 형태로 실행하는 최상위 명령어입니다:

| 하위 명령어 | 설명 |
|------------|-------------|
| `claude` | 대화형 REPL(입력하면 바로 답하는 대화 화면)을 시작합니다 |
| `claude "query"` | 첫 질문을 넣은 상태로 REPL을 시작합니다 |
| `claude agents` | 설정된 에이전트 목록을 보여 줍니다 |
| `claude auth` | Claude Code 로그인(인증)을 관리합니다 |
| `claude doctor` | 명령줄에서 문제 진단을 실행합니다 |
| `claude install` | Claude Code 네이티브 빌드를 설치하거나 바꿉니다 |
| `claude mcp` | MCP 서버를 설정합니다 (`add`, `remove`, `list`, `get`, `enable`) |
| `claude plugin` | Claude Code 플러그인을 관리합니다 |
| `claude remote-control` | 원격 제어 세션을 관리합니다 |
| `claude setup-token` | 구독 사용을 위한 오래 쓰는 토큰을 만듭니다 |
| `claude update` / `claude upgrade` | 최신 버전으로 업데이트합니다 |

---

## 환경 변수 <a id="environment-variables"></a>

다음 환경 변수는 시작할 때만 읽히므로, Claude Code를 실행하기 전에 셸에서 미리 설정해야 합니다 (`settings.json`으로는 설정할 수 없습니다):

| 변수 | 설명 |
|----------|-------------|
| `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS=1` | 실험 기능인 에이전트 팀을 켭니다. env로도 설정 가능 — [설정 참고 자료](./claude-settings.md#environment-variables) 참고 |
| `CLAUDE_CODE_TMPDIR` | 내부 파일용 임시 폴더 위치를 바꿉니다. `env` 키로도 설정 가능 — [설정 참고 자료](./claude-settings.md#environment-variables-via-env) 참고 |
| `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD=1` | 추가한 폴더의 CLAUDE.md도 불러오도록 합니다. `env` 키로도 설정 가능 — [설정 참고 자료](./claude-settings.md#environment-variables-via-env) 참고 |
| `DISABLE_AUTOUPDATER=1` | 자동 업데이트를 끕니다. `env` 키로도 설정 가능 — [설정 참고 자료](./claude-settings.md#environment-variables-via-env) 참고 |
| `CLAUDE_CODE_EFFORT_LEVEL` | 생각하는 깊이를 조절합니다 — [설정 참고 자료](./claude-settings.md#environment-variables-via-env) 참고 |
| `USE_BUILTIN_RIPGREP=0` | 내장 ripgrep 대신 시스템에 설치된 ripgrep을 씁니다 (Alpine Linux) |
| `CLAUDE_CODE_SIMPLE` | 간단 모드(Bash + Edit 도구만 사용)를 켭니다. `env` 키로도 설정 가능 — [설정 참고 자료](./claude-settings.md#environment-variables-via-env) 참고 |
| `CLAUDE_BASH_NO_LOGIN=1` | BashTool에서 로그인 셸을 건너뜁니다 |
| `CCR_FORCE_BUNDLE=1` | `claude --remote`를 쓸 때 내 컴퓨터의 저장소를 반드시 묶어서 올리도록 합니다. `env` 키로도 설정 가능 — [설정 참고 자료](./claude-settings.md#environment-variables-via-env) 참고 |

`settings.json`의 `"env"` 키로 설정할 수 있는 환경 변수(`MAX_THINKING_TOKENS`, `CLAUDE_CODE_SHELL`, `CLAUDE_CODE_ENABLE_TASKS`, `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS`, `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS` 등)는 [Claude 설정 참고 자료](./claude-settings.md#environment-variables-via-env)를 확인하세요.

---

## 출처

- [Claude Code CLI 참고 자료](https://code.claude.com/docs/en/cli-reference)
- [Claude Code Headless 모드](https://code.claude.com/docs/en/headless)
- [Claude Code 설치](https://code.claude.com/docs/en/setup)
- [Claude Code CHANGELOG](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)
- [Claude Code 자주 쓰는 작업 흐름](https://code.claude.com/docs/en/common-workflows)
