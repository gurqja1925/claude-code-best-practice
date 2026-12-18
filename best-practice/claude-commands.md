# 명령어 모범 사례

![Last Updated](https://img.shields.io/badge/Last_Updated-Dec%2016%2C%202026%2011%3A04%20AM%20PKT-white?style=flat&labelColor=555) ![Version](https://img.shields.io/badge/Claude_Code-v2.1.348-blue?style=flat&labelColor=555)<br>
[![Implemented](https://img.shields.io/badge/Implemented-2ea44f?style=flat)](../implementation/claude-commands-implementation.md)

Claude Code 명령어 — frontmatter 필드와 공식 내장 슬래시 명령어를 정리했습니다.

<table width="100%">
<tr>
<td><a href="../">← Claude Code 모범 사례로 돌아가기</a></td>
<td align="right"><img src="../!/claude-jumping.svg" alt="Claude" width="60" /></td>
</tr>
</table>

---

## Frontmatter 필드 (20개)

| 필드 | 타입 | 필수 여부 | 설명 |
|-------|------|----------|-------------|
| `name` | string | 아니요 | `/` 메뉴에 보이는 명령어 이름입니다. 기본값은 폴더 이름입니다 |
| `description` | string | 권장 | 명령어가 하는 일입니다. 자동 완성에 보이고, Claude가 알아서 명령어를 찾을 때 사용합니다. 생략하면 마크다운 내용에서 비어 있지 않은 첫 줄을 씁니다. 가장 중요한 용도를 앞에 쓰세요: 목록에서는 `description`과 `when_to_use`를 합친 글이 1,536자에서 잘립니다 |
| `when_to_use` | string | 아니요 | Claude가 언제 이 스킬을 불러 써야 하는지 덧붙이는 설명 — 호출을 일으키는 문구나 요청 예시. 목록에서 `description` 뒤에 붙으며 1,536자 제한에 함께 포함됩니다 |
| `argument-hint` | string | 아니요 | 어떤 인자를 넣어야 하는지 자동 완성 중에 보여 주는 힌트 (예: `[issue-number]`, `[filename] [format]`) |
| `arguments` | string/list | 아니요 | 명령어 내용 안의 `$name`을 바꿔 넣을 때 쓰는 이름 붙은 순서형 인자입니다. 공백으로 구분한 문자열이나 YAML 목록을 받으며, 이름은 순서대로 인자 위치에 연결됩니다 |
| `disable-model-invocation` | boolean | 아니요 | `true`로 하면 Claude가 이 명령어를 자동으로 불러 쓰지 못합니다. 서브에이전트에 미리 넣어 두는 것도 막고, 이 스킬을 프롬프트로 하는 세션 범위 예약 작업이 실행될 때도 돌아가지 않습니다. 기본값: `false` |
| `user-invocable` | boolean | 아니요 | `false`로 하면 `/` 메뉴에서 숨겨집니다 — 명령어는 배경 지식으로만 쓰입니다. `/name`을 입력해도 Claude Code가 실행하지 않습니다. 기본값: `true` |
| `paths` | string/list | 아니요 | 이 스킬이 켜지는 조건을 제한하는 Glob 패턴입니다. 쉼표로 구분한 문자열이나 YAML 목록을 받습니다. 설정하면 Claude는 패턴에 맞는 파일을 다룰 때만 스킬을 자동으로 불러옵니다. 패턴은 Claude의 현재 작업 폴더를 기준으로 하며, 그 폴더 밖의 파일은 해당되지 않습니다 |
| `allowed-tools` | string/list | 아니요 | 이 스킬을 불러 쓴 차례 동안 Claude가 허락을 구하지 않고 쓸 수 있는 도구입니다. 다음 메시지를 보내면 허용이 풀립니다. 공백이나 쉼표로 구분한 문자열, 또는 YAML 목록을 받습니다 |
| `disallowed-tools` | string/list | 아니요 | 이 명령어가 작동하는 동안 Claude가 쓸 수 있는 도구에서 빼 버릴 도구입니다. 특정 도구를 절대 쓰면 안 되는 자동 실행 스킬에 쓰세요. 공백이나 쉼표로 구분한 문자열, 또는 YAML 목록을 받습니다. 다음 메시지를 보내면 제한이 풀립니다. 다른 도구가 하나라도 남아 있으면 `EndConversation`은 뺄 수 없습니다 |
| `model` | string | 아니요 | 이 스킬을 실행할 때 쓸 모델입니다. `/name`으로 직접 불러 쓸 때 적용되며, Claude가 스킬을 자동으로 실행할 때는 세션의 현재 모델을 그대로 씁니다. `context: fork`와 함께 쓰면 그 호출에서 갈라져 나온 서브에이전트의 모델이 됩니다. 다음 메시지부터는 세션 모델로 돌아갑니다. `/model`과 같은 값을 받으며, `inherit`를 쓰면 현재 모델을 유지합니다. 조직의 `availableModels` 허용 목록에서 빠진 값이나 auto 모드에서 지원하지 않는 값은 무시되고 세션은 현재 모델을 유지합니다 |
| `effort` | string | 아니요 | 이 스킬 차례에서 쓸 생각 강도입니다. 현재 차례가 끝날 때까지만 적용됩니다. `CLAUDE_CODE_EFFORT_LEVEL` 환경 변수보다 우선하지 않습니다. `context: fork`와 함께 쓰면 그 호출에서 갈라져 나온 서브에이전트의 생각 강도를 정합니다. 옵션: `low`, `medium`, `high`, `xhigh`, `max`. 쓸 수 있는 단계는 모델에 따라 다릅니다 |
| `context` | string | 아니요 | `fork`로 하면 갈라져 나온 서브에이전트 맥락에서 실행합니다 |
| `agent` | string | 아니요 | `context: fork`일 때 쓸 서브에이전트 종류 |
| `background` | boolean | 아니요 | `context: fork`일 때만 적용됩니다. `false`로 하면 백그라운드로 돌리지 않고, 갈라져 나온 서브에이전트의 결과를 스킬을 불러 쓴 차례 안에서 기다립니다. 기본값: `true` |
| `shell` | string | 아니요 | `` !`command` `` 블록에 쓸 셸 — `bash`(기본값) 또는 `powershell`을 받습니다. PowerShell 도구는 Git Bash가 없는 Windows, 그리고 claude.ai 및 Console 계정을 쓰는 Git Bash가 있는 Windows에서 기본으로 켜져 있습니다. Bedrock, Agent Platform, Foundry, 그리고 macOS, Linux, WSL에서는 `CLAUDE_CODE_USE_POWERSHELL_TOOL=1`이 필요합니다 |
| `metadata` | object | 아니요 | 내가 만든 도구가 `SKILL.md`에서 읽어 갈 자유 형식의 키-값 데이터를 담는 YAML 맵입니다. Claude Code는 이 내용을 사용하지 않으며, 맵이 아닌 값은 버립니다. `paths` 같은 예약된 필드 이름을 키로 다시 쓰지 마세요 |
| `license` | string | 아니요 | [Agent Skills](https://agentskills.io) 명세에 따른 스킬의 라이선스입니다. Claude Code는 이 필드를 받아들이지만 실제로 사용하지는 않습니다 |
| `compatibility` | string | 아니요 | [Agent Skills](https://agentskills.io) 명세에 따른 스킬의 환경 조건(대상 제품이나 시스템 사전 조건 등)입니다. 최대 500자까지 받습니다. Claude Code는 이 필드를 받아들이지만 실제로 사용하지는 않습니다 |
| `hooks` | object | 아니요 | 스킬을 불러 쓸 때 Claude Code가 등록하고, 세션이 끝날 때까지 계속 작동하는 훅입니다 |

---

## ![Official](../!/tags/official.svg) **(101)**

| # | 명령어 | 태그 | 설명 |
|---|---------|-----|-------------|
| 1 | `/access` | ![Auth](https://img.shields.io/badge/Auth-2980B9?style=flat) | Cyber Verification Program처럼 내 계정이 참여 중인 인증 프로그램 목록을 읽기 전용으로 엽니다. Claude 구독과 Claude Code v2.1.334 이상이 필요합니다 |
| 2 | `/design consent`, `/design revoke` | ![Auth](https://img.shields.io/badge/Auth-2980B9?style=flat) | Claude가 claude.ai/design의 단독 Claude Design(현재 종료됨)에 접근하도록 허락할지 관리합니다. Claude가 답변에서 `/design consent`를 실행하라고 하면, Claude Code 입력창에 직접 입력하세요 |
| 3 | `/design-login` | ![Auth](https://img.shields.io/badge/Auth-2980B9?style=flat) | claude.ai 계정으로 `/design-sync`의 디자인 시스템 접근을 허가합니다. `/design-sync`나 `/design consent`가 요청할 때마다 `/design-login`으로 로그인하세요. 이 로그인은 claude.ai/design의 단독 Claude Design 사이트(현재 종료됨)용입니다. 다른 곳으로 옮겨진 디자인 시스템과 동기화할 때 Claude가 여전히 요청할 수 있습니다 |
| 4 | `/login` | ![Auth](https://img.shields.io/badge/Auth-2980B9?style=flat) | Anthropic 계정에 로그인합니다 |
| 5 | `/logout` | ![Auth](https://img.shields.io/badge/Auth-2980B9?style=flat) | Anthropic 계정에서 로그아웃합니다 |
| 6 | `/setup-bedrock` | ![Auth](https://img.shields.io/badge/Auth-2980B9?style=flat) | 단계별 안내 화면으로 Amazon Bedrock 인증, 리전, 고정 모델을 설정합니다. `CLAUDE_CODE_USE_BEDROCK=1`을 설정하기 전에는 명령어 메뉴에 보이지 않으니 전체를 직접 입력하세요. Bedrock을 처음 쓰는 사용자는 로그인 화면에서도 이 안내를 열 수 있습니다 |
| 7 | `/setup-vertex` | ![Auth](https://img.shields.io/badge/Auth-2980B9?style=flat) | 단계별 안내 화면으로 Google Cloud Agent Platform 인증, 프로젝트, 리전, 고정 모델을 설정합니다. `CLAUDE_CODE_USE_VERTEX=1`을 설정하기 전에는 명령어 메뉴에 보이지 않으니 전체를 직접 입력하세요. 처음 쓰는 사용자는 로그인 화면에서도 이 안내를 열 수 있습니다 |
| 8 | `/upgrade` | ![Auth](https://img.shields.io/badge/Auth-2980B9?style=flat) | 더 높은 요금제로 바꿀 수 있도록 브라우저에서 업그레이드 페이지를 엽니다. SSH 접속처럼 브라우저를 열 수 없는 경우에는 로그인 안내 위에 페이지 URL을 보여 줍니다. URL 표시는 Claude Code v2.1.323 이상이 필요합니다 |
| 9 | `/auto-mode-setup` | ![Config](https://img.shields.io/badge/Config-F39C12?style=flat) | 내 프로젝트와 최근 세션을 바탕으로 `autoMode.environment` 항목 초안을 만든 뒤, 검토하고 사용자 설정에 저장합니다. Pro, Max, Ultra, Team 요금제에서는 Claude Code v2.1.228 이상(네이티브 Windows는 v2.1.233 이상)이 필요합니다. Enterprise 요금제나 Claude Console API 키를 쓰면 v2.1.283 이상이 필요합니다. 명령어가 없다면 '`/auto-mode-setup` returns 'Unknown command'' 문제 해결 페이지를 참고하세요 |
| 10 | `/buddy` | ![Config](https://img.shields.io/badge/Config-F39C12?style=flat) | 12월 15일부터 1월 3일(UTC)까지, 메시지 입력창 옆에 앉아 있는 가상 반려동물을 부화시키거나 고를 수 있습니다. Pro, Max, Ultra 요금제가 필요합니다. 터미널에서는 Claude Code v2.1.347 이상과 전체 화면 모드가 필요합니다 |
| 11 | `/color [color\|default]` | ![Config](https://img.shields.io/badge/Config-F39C12?style=flat) | 현재 세션의 입력창 색을 정합니다. 쓸 수 있는 색: `red`, `blue`, `green`, `yellow`, `purple`, `orange`, `pink`, `cyan`. 원래대로 돌리려면 `default`를 쓰세요. 인자 없이 실행하면 무작위 색을 고릅니다. Remote Control이 연결되어 있으면 색이 claude.ai/code와 맞춰집니다. 비대화형 모드(`-p`)에서도 쓸 수 있습니다 |
| 12 | `/config [key=value ...]` | ![Config](https://img.shields.io/badge/Config-F39C12?style=flat) | 환경 설정을 바꾸는 Settings 화면을 엽니다. `key=value` 형태로 넣으면 바로 설정을 바꿀 수 있습니다. 예: `/config verbose=true`, `/config theme=dark`, `/config model=sonnet`. 이 형태는 비대화형 모드(`-p`)와 Remote Control을 통한 Claude 모바일 앱에서도 작동합니다. 단, `autoContinueAtUsageLimit`처럼 설정 화면에서 확인이 필요한 설정은 켤 수 없습니다. 받을 수 있는 키 목록은 `/config --help`로 확인하세요. 별칭: `/settings` |
| 13 | `/focus` | ![Config](https://img.shields.io/badge/Config-F39C12?style=flat) | 집중 보기를 켜고 끕니다. 집중 보기에서는 마지막 프롬프트, 수정 통계를 포함한 한 줄짜리 도구 호출 요약, 최종 답변만 보입니다. 터미널에서 `/focus`는 전체 화면 표시가 필요하고 세션이 바뀌어도 유지됩니다. 설정의 `viewMode`로 덮어쓸 수 있습니다. Remote Control 클라이언트에서 쓰면 현재 세션에만 적용되며 Claude Code v2.1.281 이상이 필요합니다 |
| 14 | `/import [codex\|gemini\|cursor] [--dry-run] [--yes]` | ![Config](https://img.shields.io/badge/Config-F39C12?style=flat) | 내 컴퓨터에 있는 다른 코딩 에이전트(현재 OpenAI Codex, Google Gemini CLI, Cursor)의 설정을 Claude Code로 가져옵니다. 지침 파일, MCP 서버, 명령어, 서브에이전트, 스킬이 포함됩니다. 비대화형 모드(`-p`)에서는 찾은 항목을 보여 주고, 가져오기를 확정하는 명령어를 알려 줍니다. `--dry-run`은 실제로 쓰지 않고 미리 보기만 하고, `--yes`는 대화형 선택 화면을 건너뜁니다. Cursor에서 가져오려면 v2.1.265 이상이 필요합니다. Bedrock, Agent Platform (Vertex), Foundry, Claude Platform on AWS, Claude apps 게이트웨이를 쓰거나 기능 플래그 가져오기가 꺼져 있으면 쓸 수 없습니다 |
| 15 | `/keybindings` | ![Config](https://img.shields.io/badge/Config-F39C12?style=flat) | 키보드 단축키 파일을 엽니다 |
| 16 | `/output-style [style]` | ![Config](https://img.shields.io/badge/Config-F39C12?style=flat) | 출력 스타일 목록을 보거나 다른 스타일로 바꿉니다. 예: `/output-style concise`. Claude Code v2.1.269 이상이 필요합니다 |
| 17 | `/permissions` | ![Config](https://img.shields.io/badge/Config-F39C12?style=flat) | 도구 권한의 허용(allow), 확인(ask), 거부(deny) 규칙을 관리합니다. 범위별로 규칙을 보고, 규칙을 추가하거나 지우고, 작업 폴더를 관리하고, 최근 auto 모드에서 거부된 내역을 검토할 수 있는 대화형 창을 엽니다. 이 창의 Auto mode 탭에서 auto 모드 분류기 규칙도 보고 고칠 수 있습니다. 데스크톱 앱에서는 설정 파일을 직접 고치세요. 별칭: `/allowed-tools` |
| 18 | `/powerup` | ![Config](https://img.shields.io/badge/Config-F39C12?style=flat) | 움직이는 데모가 있는 짧은 대화형 강의로 Claude Code 기능을 알아봅니다 |
| 19 | `/privacy-settings` | ![Config](https://img.shields.io/badge/Config-F39C12?style=flat) | 개인정보 설정을 보고 바꾸거나, claude.ai의 설정 페이지 링크를 받습니다. Pro, Max, Ultra 요금제 구독자만 쓸 수 있습니다 |
| 20 | `/radio` | ![Config](https://img.shields.io/badge/Config-F39C12?style=flat) | 브라우저에서 Claude FM 로파이 라디오를 엽니다. 브라우저를 쓸 수 없으면 스트리밍 URL을 보여 줍니다 |
| 21 | `/sandbox` | ![Config](https://img.shields.io/badge/Config-F39C12?style=flat) | 샌드박스(격리 실행) 모드를 켜고 끕니다. 지원되는 플랫폼에서만 쓸 수 있습니다 |
| 22 | `/scroll-speed` | ![Config](https://img.shields.io/badge/Config-F39C12?style=flat) | 마우스 휠 스크롤 속도를 직접 확인하며 조절합니다. 전체 화면 표시에서만 쓸 수 있고, JetBrains 터미널에서는 쓸 수 없습니다 |
| 23 | `/statusline` | ![Config](https://img.shields.io/badge/Config-F39C12?style=flat) | Claude Code의 상태 표시줄을 설정합니다. 원하는 모습을 설명하거나, 인자 없이 실행하면 셸 프롬프트를 참고해 자동으로 설정합니다 |
| 24 | `/stickers` | ![Config](https://img.shields.io/badge/Config-F39C12?style=flat) | Claude Code 스티커를 받을 수 있는지 확인합니다 |
| 25 | `/terminal-setup` | ![Config](https://img.shields.io/badge/Config-F39C12?style=flat) | VS Code, Cursor, Devin Desktop, Alacritty, Zed에서 Shift+Enter로 줄을 바꿀 수 있도록 단축키를 설치합니다. Apple Terminal에서는 대신 알림음을 끄고, iTerm2에서는 `/copy`가 작동하도록 클립보드 접근을 켭니다 |
| 26 | `/theme` | ![Config](https://img.shields.io/badge/Config-F39C12?style=flat) | 색 테마를 바꿉니다. 밝은/어두운 테마, 색각 이상이 있는 사람도 보기 쉬운(daltonized) 테마, 터미널 색 팔레트를 쓰는 ANSI 테마, 터미널의 밝은/어두운 모드를 따라가는 `auto`(터미널과 맞춤) 옵션, `~/.claude/themes/`나 플러그인에서 불러오는 맞춤 테마가 있습니다. 직접 만들려면 "New custom theme…"를 고르세요 |
| 27 | `/tui [classic\|fullscreen]` | ![Config](https://img.shields.io/badge/Config-F39C12?style=flat) | 터미널 화면 표시 방식을 정하고, 대화를 그대로 둔 채 다시 실행합니다. `fullscreen`은 깜빡임 없는 전체 화면 방식을 켭니다. `classic`(v2.1.327 이상 필요)은 전체 화면이 아닌 방식을 고르며, `default`도 여전히 작동합니다. 인자 없이 실행하면 현재 표시 방식을 보여 줍니다 |
| 28 | `/voice [hold\|tap\|off]` | ![Config](https://img.shields.io/badge/Config-F39C12?style=flat) | 음성 받아쓰기를 켜고 끄거나, 특정 방식으로 켭니다. Claude.ai 계정이 필요합니다 |
| 29 | `/autocompact [auto\|<tokens>]` | ![Context](https://img.shields.io/badge/Context-8E44AD?style=flat) | 자동 압축 기준을 정합니다: 맥락 창이 얼마나 찼을 때 Claude Code가 대화를 자동으로 압축할지입니다. `500k` 같은 크기를 넣거나, `auto`를 넣으면 모델에 맞춘 기본값으로 돌아갑니다. Claude Code는 이 값을 사용자 설정에 저장하고 현재 세션에 적용합니다. 인자 없이 실행하면 현재 기준을 보여 주는 창이 열립니다. Claude Code v2.1.221 이상이 필요합니다 |
| 30 | `/context [all]` | ![Context](https://img.shields.io/badge/Context-8E44AD?style=flat) | 현재 맥락 사용량을 색깔 격자로 보여 줍니다. 맥락을 많이 차지하는 도구, 너무 커진 메모리, 용량 경고에 대한 개선 제안도 보여 줍니다. 대화가 맥락 창을 넘으면 얼마나 넘었는지, 어떤 명령어로 공간을 비울 수 있는지 경고가 함께 나옵니다. 전체 화면 모드에서는 격자가 잘 보이도록 항목별 상세 내역을 접어 둡니다. 펼치려면 `all`을 넣으세요 |
| 31 | `/cost` | ![Context](https://img.shields.io/badge/Context-8E44AD?style=flat) | `/usage`의 별칭입니다 |
| 32 | `/insights` | ![Context](https://img.shields.io/badge/Context-8E44AD?style=flat) | 이 컴퓨터의 Claude Code 세션을 분석한 HTML 보고서를 만듭니다. 어떤 프로젝트에서 일하는지, Claude Code를 어떻게 쓰는지, 어디서 문제가 생기는지, 써 볼 만한 기능은 무엇인지 담겨 있습니다. 클라우드 세션에서는 쓸 수 없습니다 |
| 33 | `/rate-limit-options` | ![Context](https://img.shields.io/badge/Context-8E44AD?style=flat) | claude.ai 사용 한도 때문에 요청이 막혔을 때 계속 일할 방법을 보여 줍니다: 한도가 초기화될 때까지 기다렸다가 자동으로 이어 하기, 사용 크레딧 추가, 요금제 업그레이드. 내 터미널에서 한도에 걸리면 Claude Code가 이 메뉴를 알아서 열기도 합니다. claude.ai 구독이 필요합니다. 기다렸다 이어 하기 항목은 Claude Code v2.1.234 이상이 필요합니다 |
| 34 | `/stats` | ![Context](https://img.shields.io/badge/Context-8E44AD?style=flat) | `/usage`의 별칭입니다. Stats 탭이 열린 상태로 시작합니다 |
| 35 | `/status` | ![Context](https://img.shields.io/badge/Context-8E44AD?style=flat) | Settings 화면을 Status 탭으로 열어 버전, 모델, 계정, 연결 상태를 보여 줍니다. 백그라운드 세션에서는 터미널이 연결되어 있는지에 따라 `Session kind` 줄에 `background job · attached` 또는 `background job · unattended`가 표시되고, 그 밖의 세션에서는 `interactive`가 표시됩니다. Claude가 답하는 중에도 작동합니다 |
| 36 | `/tags [tag=value ...\|clear]` | ![Context](https://img.shields.io/badge/Context-8E44AD?style=flat) | 일부 Enterprise 조직에서, 관리자가 만든 태그 중 최대 다섯 개를 골라 이 세션의 사용량에 붙입니다. `/tags`만 실행하면 목록에서 고를 수 있습니다. VS Code 채팅 패널에서는 창을 새로 고친 뒤 태그를 다시 골라야 합니다. Claude Code v2.1.345 이상, claude.ai 로그인, 기능 플래그 가져오기, 그리고 관리자가 **Chats and sessions**에 켜 둔 미리 정의된 값이 있는 태그가 필요합니다. 클라우드 세션에서는 쓸 수 없습니다 |
| 37 | `/usage` | ![Context](https://img.shields.io/badge/Context-8E44AD?style=flat) | 세션 비용, 요금제 사용 한도, 활동 통계를 보여 줍니다. Pro, Max, Ultra, Team, Enterprise 요금제에서는 무엇이 요금제 한도에 포함되는지 상세 내역도 보여 줍니다. 지출을 추적하는 Claude apps 게이트웨이를 거치는 경우, 게이트웨이를 통한 지출을 보여 줍니다. `/cost`와 `/stats`는 별칭입니다 |
| 38 | `/usage-credits` | ![Context](https://img.shields.io/badge/Context-8E44AD?style=flat) | 한도에 걸렸을 때 사용 크레딧을 설정하거나 관리자에게 요청합니다. 브라우저에서 사용 크레딧 결제 설정을 엽니다. 단, 결제 권한이 없는 Team 및 Enterprise 구성원은 대신 CLI에서 관리자에게 사용 크레딧 요청을 보냅니다. SSH 접속처럼 브라우저를 열 수 없으면 URL을 보여 줍니다 (Claude Code v2.1.205 이상 필요). 예전 이름은 `/extra-usage`입니다 |
| 39 | `/bug [report]` | ![Debug](https://img.shields.io/badge/Debug-E74C3C?style=flat) | 버그를 신고하거나 대화를 공유합니다. 세션 기록을 얼마나 포함할지 직접 고르고, 무엇이든 보내기 전에 동의 화면에서 확인합니다. Anthropic 직접 연결로 로그인한 상태라면 보고서가 Anthropic으로 갑니다. 외부 제공업체를 쓰거나 Anthropic 인증 정보가 없으면, Claude Code는 보고서를 `~/.claude/feedback-bundles/` 아래 로컬 압축 파일로 저장하고, 이를 직접 전달하면 됩니다. VS Code 확장에서는 확장 자체의 피드백 창을 엽니다 (Claude Code v2.1.229 이상 필요). Claude가 답하는 중에 실행하면 바로 창이 열립니다. v2.1.232 이전에는 차례가 끝날 때까지 명령어를 대기시켰습니다. v2.1.212 이전에는 `/bug`와 `/share`가 `/feedback`의 별칭이었습니다. 별칭: `/share` |
| 40 | `/feedback [report]` | ![Debug](https://img.shields.io/badge/Debug-E74C3C?style=flat) | Claude Code에 대한 제품 의견을 보냅니다. `/bug`와 같은 창을 열며, 동의 단계, 보내는 규칙, 답변 도중 동작도 같습니다. 인자 없이 실행하면, Claude가 의견 초안을 써 둔 세션에서는 초안 목록이 열려 검토, 수정, 전송, 삭제를 할 수 있습니다. 이 목록에는 창에서 새 보고서를 쓰는 옵션도 있습니다. 인자를 넣으면 바로 창이 열립니다 |
| 41 | `/heapdump` | ![Debug](https://img.shields.io/badge/Debug-E74C3C?style=flat) | 메모리를 많이 쓰는 문제를 진단할 수 있도록 JavaScript 힙 스냅샷과 메모리 상세 내역을 `~/Desktop`에 저장합니다. Linux에서 Desktop 폴더가 없으면 홈 폴더에 저장합니다. 명령어 메뉴에는 보이지 않으니 전체를 직접 입력하세요. `.heapsnapshot` 파일에는 대화 내용과 인증 정보가 들어 있으니 공유하지 마세요. 버그 신고를 할 때는 `-diagnostics.json` 파일만 공유하세요 |
| 42 | `/help` | ![Debug](https://img.shields.io/badge/Debug-E74C3C?style=flat) | 도움말과 쓸 수 있는 명령어를 보여 줍니다 |
| 43 | `/changelog` | ![Debug](https://img.shields.io/badge/Debug-E74C3C?style=flat) | 버전별 릴리스 노트를 둘러보고 검색합니다. Claude Code v2.1.345 이상이 필요합니다. 별칭: `/release-notes` |
| 44 | `/tasks` | ![Debug](https://img.shields.io/badge/Debug-E74C3C?style=flat) | 현재 세션의 백그라운드 작업(끝난 서브에이전트 포함)을 보고 관리합니다. `/bashes`로도 쓸 수 있습니다 |
| 45 | `/copy [N]` | ![Export](https://img.shields.io/badge/Export-7F8C8D?style=flat) | Claude의 마지막 답변을 클립보드에 복사합니다. 숫자 `N`을 넣으면 최근 N번째 답변을 복사합니다: `/copy 2`는 끝에서 두 번째 답변을 복사합니다. 코드 블록이나 인용 블록이 있으면 블록 하나씩 또는 답변 전체를 고를 수 있는 선택 화면을 보여 줍니다. 선택 화면에서 `w`를 누르면 클립보드 대신 파일로 저장하는데, SSH 접속 중에 유용합니다 |
| 46 | `/export [filename]` | ![Export](https://img.shields.io/badge/Export-7F8C8D?style=flat) | 현재 대화를 일반 텍스트로 내보냅니다. 파일 이름을 넣으면 그 파일에 바로 저장하며, v2.1.327 이상에서는 이미 있는 파일이면 저장하지 않습니다. 파일 이름이 없으면 클립보드 복사나 파일 저장을 고르는 창이 열립니다 |
| 47 | `/agents` | ![Extensions](https://img.shields.io/badge/Extensions-16A085?style=flat) | 서브에이전트를 만들거나 관리하려면 Claude에게 요청하거나 `.claude/agents/` 또는 `~/.claude/agents/`를 직접 고치라는 안내를 보여 줍니다. v2.1.197 이하에서는 서브에이전트 설정을 만들고 관리하는 대화형 화면을 엽니다 |
| 48 | `/chrome` | ![Extensions](https://img.shields.io/badge/Extensions-16A085?style=flat) | Claude in Chrome 설정을 바꿉니다 |
| 49 | `/hooks` | ![Extensions](https://img.shields.io/badge/Extensions-16A085?style=flat) | 훅 설정을 봅니다 |
| 50 | `/ide` | ![Extensions](https://img.shields.io/badge/Extensions-16A085?style=flat) | IDE 연동을 관리하고 상태를 보여 줍니다 |
| 51 | `/mcp [(reconnect\|enable\|disable) (<server>\|all)]` | ![Extensions](https://img.shields.io/badge/Extensions-16A085?style=flat) | MCP 서버 연결과 OAuth 인증을 관리합니다. 인자 없이 실행하면 대화형 목록이 열리고, `reconnect`, `enable`, `disable`과 함께 서버 이름이나 `all`을 넣으면 목록을 열지 않고 연결 상태를 바꿉니다. `reconnect all`은 실패했거나 인증이 필요한 모든 서버에 다시 연결을 시도합니다. 비대화형 모드(`-p`)에서 인자 없이 `/mcp`를 실행하면 서버 상태를 글로 요약해 보여 줍니다 |
| 52 | `/plugin [subcommand]` | ![Extensions](https://img.shields.io/badge/Extensions-16A085?style=flat) | Claude Code 플러그인을 관리합니다. 인자 없이 실행하면 플러그인 메뉴가 열리고, `list`, `install`, `enable`, `disable` 같은 하위 명령어를 넣으면 바로 실행합니다. 설치 중에 Claude Code가 플러그인을 바로 켤 수도 있는데, 설치 요약에서 켜졌는지 아니면 `/reload-plugins`를 실행해야 하는지 알려 줍니다. |
| 53 | `/plugin-authoring` | ![Extensions](https://img.shields.io/badge/Extensions-16A085?style=flat) | Claude가 모드(mod)를 만들 때 참고하는 자료를 불러옵니다. 모드를 요청하면 Claude가 알아서 불러올 수도 있습니다. 기본 내장 플러그인에 들어 있는 스킬이며, `/plugin`에서 끌 수 있습니다. Claude Code v2.1.287 이상이 필요합니다 |
| 54 | `/reload-plugins [--force]` | ![Extensions](https://img.shields.io/badge/Extensions-16A085?style=flat) | 다시 시작하지 않고 켜진 플러그인을 모두 다시 불러와 대기 중인 변경 사항을 적용합니다. 다시 불러온 구성 요소별 개수를 알려 주고, 불러오기 오류가 있으면 표시합니다. 다시 불러오면 불러온 MCP 도구가 바뀌어 프롬프트 캐시가 무효화되는 경우, `--force`를 넣지 않으면 경고하고 건너뜁니다. 비대화형 모드(`-p`), Agent SDK, 데스크톱 앱에서도 쓸 수 있는데, 이때는 세션에 직접 입력한 경우에만 실행되고 플러그인 MCP 서버 변경은 적용되지 않습니다. Claude Code v2.1.260 이상이 필요합니다 |
| 55 | `/reload-skills` | ![Extensions](https://img.shields.io/badge/Extensions-16A085?style=flat) | 스킬과 명령어 폴더를 다시 살펴, 세션 중에 디스크에서 추가되거나 바뀐 스킬을 다시 시작하지 않고 쓸 수 있게 합니다. 쓸 수 있는 스킬 수와 추가되거나 빠진 스킬 수를 알려 줍니다 |
| 56 | `/skill-doctor` | ![Extensions](https://img.shields.io/badge/Extensions-16A085?style=flat) | 각 스킬이 맥락을 얼마나 차지하는지, 얼마나 자주 쓰이는지 보여 줘서 끌 만한 스킬을 찾게 해 줍니다. Claude Code v2.1.252 이상과 기능 플래그 가져오기가 필요합니다 |
| 57 | `/skills` | ![Extensions](https://img.shields.io/badge/Extensions-16A085?style=flat) | 쓸 수 있는 스킬 목록을 보여 줍니다. 글자를 입력하면 이름, 설명, 출처로 걸러 볼 수 있습니다. `t`를 누르면 토큰 수로 정렬합니다. `Space`나 `Enter`를 누르면 스킬이 Claude와 `/` 메뉴에 보이는 방식을 차례로 바꿉니다. `Esc`를 누르면 저장하고 닫습니다. 플러그인 스킬, `disable-model-invocation: true`인 스킬, 관리되는 `skillOverrides` 항목이나 `--settings` 플래그로 지정된 스킬은 바꿀 수 없습니다 |
| 58 | `/memory` | ![Memory](https://img.shields.io/badge/Memory-3498DB?style=flat) | `CLAUDE.md` 파일을 고치고, 자동 메모리를 켜거나 끄고, 자동 메모리 항목을 봅니다 |
| 59 | `/advisor [model\|off]` | ![Model](https://img.shields.io/badge/Model-E67E22?style=flat) | 조언자(advisor) 도구를 켜거나 끕니다. 이 도구는 작업 중 중요한 순간에 두 번째 모델에게 조언을 구합니다. `fable`, `opus`, `sonnet` 또는 전체 모델 ID를 받습니다. `fable`은 Fable 사용 권한이 필요합니다. 인자 없이 실행하면 선택 화면이 열립니다. 대화형 터미널이 없는 세션이나 Remote Control에서는 모델이나 `off`를 인자로 넣으세요. 이런 환경에서 인자 없이 실행하면 현재 조언자를 글로 보여 줍니다. 이 형태들은 Claude Code v2.1.260 이상이 필요합니다 |
| 60 | `/effort [level\|auto\|status\|ultracode [on\|off]]` | ![Model](https://img.shields.io/badge/Model-E67E22?style=flat) | 생각 강도를 정합니다: `low`부터 `xhigh`, `max`, 또는 `auto`. `status`는 현재 값을 보여 줍니다. `ultracode` 또는 `ultracode on`은 이 세션에서 ultracode를 켜고, `ultracode off`는 끕니다. `ultracode` 설정은 계속 유지됩니다. `max`는 이번 세션에만 적용됩니다. `on`과 `off` 인자는 Claude Code v2.1.284 이상이 필요합니다. Claude가 작업 중일 때 `/effort`를 실행하면 새 강도가 언제부터 적용되는지 확인하세요. v2.1.205 이상에서는 `-p`에서도 작동합니다 |
| 61 | `/fast [on\|off]` | ![Model](https://img.shields.io/badge/Model-E67E22?style=flat) | 빠른 모드를 켜거나 끕니다. Claude가 답하는 중에 실행하면 차례가 끝나기를 기다리지 않고 바로 바꾸지만, 진행 중인 차례는 원래 속도로 끝납니다. v2.1.242 이전에는 기능 플래그에 따라 차례 도중에 실행할지 끝날 때까지 기다릴지를 정했고, 기능 플래그를 가져오지 않는 세션에서는 항상 기다렸습니다. `-p`를 쓰는 비대화형 모드에서는 제한적으로만 쓸 수 있습니다. |
| 62 | `/model [model]` | ![Model](https://img.shields.io/badge/Model-E67E22?style=flat) | AI 모델을 바꾸고, 새 세션의 기본값으로 저장합니다. 지원하는 모델에서는 왼쪽/오른쪽 화살표로 생각 강도를 조절할 수 있습니다. 인자 없이 실행하면 선택 화면이 열리며, 항목에서 `s`를 누르면 현재 세션에서만 바꿉니다. 새 모델이 언제부터 적용되는지 확인하세요. v2.1.242 이전에는 기다릴 수 있었습니다. `-p`에서는 모델 인자를 넣어야 하며, 이 값은 기본값으로 저장되지 않습니다. v2.1.205 이상이 필요합니다 |
| 63 | `/passes` | ![Model](https://img.shields.io/badge/Model-E67E22?style=flat) | 친구에게 Claude Code 일주일 무료 이용권을 나눠 줍니다. 계정이 대상일 때만 보입니다 |
| 64 | `/plan [description]` | ![Model](https://img.shields.io/badge/Model-E67E22?style=flat) | 작업을 시작하기 전에 Claude가 plan 모드나 사이드바에서 계획을 먼저 쓰게 합니다. 설명을 넣으면 그 작업으로 바로 시작합니다. 예: `/plan fix the auth bug` |
| 65 | `/add-dir <path>` | ![Project](https://img.shields.io/badge/Project-27AE60?style=flat) | 현재 세션에서 파일에 접근할 작업 폴더를 추가합니다. 경로를 일부만 입력하면 맞는 폴더를 추천해 주고, `Tab`을 눌러 고를 수 있습니다. 추가한 폴더의 `.claude/` 설정은 대부분 읽지 않습니다. `\\server\share` 같은 네트워크 경로는 대부분 추가할 수 없습니다. 추가에 성공하면 `DirectoryAdded` 훅이 실행됩니다. Claude가 답하는 중에 `/add-dir`을 실행하면, 추가를 확인한 뒤 Claude의 다음 도구 호출부터 그 폴더에 접근할 수 있습니다 |
| 66 | `/diff` | ![Project](https://img.shields.io/badge/Project-27AE60?style=flat) | 지금까지 Claude가 고친 내용을 포함해 작업 트리의 변경 사항을 검토합니다 |
| 67 | `/init` | ![Project](https://img.shields.io/badge/Project-27AE60?style=flat) | `CLAUDE.md` 안내서로 프로젝트를 초기 설정합니다. `CLAUDE_CODE_NEW_INIT=1`을 설정하면 스킬, 훅, 개인 메모리 파일까지 함께 안내하는 대화형 과정이 진행됩니다. `/init`이 OpenAI Codex나 Google Gemini CLI 설정을 찾으면 `/import`로 옮겨 오겠냐고 제안합니다 |
| 68 | `/review [low\|medium\|high\|xhigh\|max\|ultra] [--fix] [--comment] [--include-nits] [--include-pre-existing] [--max-findings n\|all\|default] [pr#\|branch\|path]` | ![Project](https://img.shields.io/badge/Project-27AE60?style=flat) | `/code-review`의 별칭입니다: 현재 바뀐 내용(diff), 또는 넣어 준 PR 번호, 브랜치, 경로(예: `/review 1234`)를 검토하며, 같은 강도 단계와 플래그를 받습니다. 단계를 넣지 않으면 마지막으로 입력한 `low`~`max` 단계를 다시 씁니다. 정확한 규칙은 Review locally with `/code-review` 문서를 참고하세요. 클라우드에서 깊이 검토하려면 `/code-review ultra`를 쓰세요 |
| 69 | `/security-review` | ![Project](https://img.shields.io/badge/Project-27AE60?style=flat) | 현재 브랜치의 변경 사항에서 보안 취약점을 분석합니다. 내 브랜치와 origin의 기본 브랜치 사이의 차이를 검토해 인젝션, 인증 문제, 데이터 노출 같은 위험을 찾아냅니다. `origin` 원격 저장소가 필요합니다. `ambiguous argument` 오류로 검토가 실패하면 오류 참고 문서를 확인하세요 |
| 70 | `/ship:review` | ![Project](https://img.shields.io/badge/Project-27AE60?style=flat) | `/code-review`의 별칭입니다 |
| 71 | `/team-onboarding` | ![Project](https://img.shields.io/badge/Project-27AE60?style=flat) | 내 Claude Code 사용 기록으로 팀 온보딩(신규 합류자 안내) 가이드를 만듭니다. Claude가 지난 30일간의 세션, 명령어, MCP 서버 사용 내역을 분석합니다. 팀원이 첫 메시지로 붙여 넣기만 하면 빠르게 준비할 수 있는 마크다운 안내서를 만들어 줍니다. Team 및 Enterprise 요금제의 claude.ai 구독자에게는 팀원이 Claude Code에서 바로 열 수 있는 공유 링크도 제공합니다 |
| 72 | `/ultrareview [PR or branch]` | ![Project](https://img.shields.io/badge/Project-27AE60?style=flat) | 클라우드 샌드박스에서 여러 에이전트가 깊이 있는 코드 리뷰를 합니다. PR을 지정하면 그 풀 리퀘스트를 검토하고, 기준 브랜치나 커밋을 지정하면 비교 기준을 바꿉니다. 권장하는 사용법은 `/code-review ultra`이며, `/ultrareview`는 별칭입니다. Pro, Max, Ultra에서는 3회 무료로 쓸 수 있고, 그 뒤에는 사용 크레딧이 필요합니다 |
| 73 | `/autofix-pr [prompt]` | ![Remote](https://img.shields.io/badge/Remote-5D6D7E?style=flat) | 현재 브랜치의 PR을 지켜보다가 CI가 실패하거나 리뷰어가 댓글을 남기면 수정 사항을 푸시하는 클라우드 세션을 만듭니다. 체크아웃한 브랜치에서 `gh pr view`로 열린 PR을 찾아냅니다. 다른 PR을 지켜보려면 먼저 그 브랜치를 체크아웃하세요. 기본적으로 클라우드 세션은 모든 CI 실패와 리뷰 댓글을 고치도록 지시받습니다. 다른 지시를 주려면 프롬프트를 넣으세요. 예: `/autofix-pr only fix lint and type errors`. `gh` CLI와 클라우드 세션 사용 권한이 필요합니다 |
| 74 | `/desktop` | ![Remote](https://img.shields.io/badge/Remote-5D6D7E?style=flat) | 현재 세션을 Claude Code Desktop 앱에서 이어서 진행합니다. Claude 구독이 필요합니다. 지원 플랫폼과 최소 버전은 `/desktop` 요구 사항 문서를 참고하세요. 별칭: `/app` |
| 75 | `/install-github-app` | ![Remote](https://img.shields.io/badge/Remote-5D6D7E?style=flat) | 저장소에 Claude GitHub App을 설치하며, 원하면 GitHub Actions 워크플로와 비밀 값도 설정할 수 있습니다. 저장소를 고르고 연동을 설정하는 과정을 단계별로 안내합니다. github.com 저장소에서만 작동합니다. 저장소의 git 원격 주소가 gitlab.com이나 bitbucket.org이면 설정을 시작하지 않고 안내만 보여 준 뒤 종료합니다. GitLab 파이프라인에서 Claude Code를 실행하려면 [GitLab CI/CD](https://code.claude.com/docs/en/gitlab-ci-cd.md)를 참고하세요 |
| 76 | `/install-slack-app` | ![Remote](https://img.shields.io/badge/Remote-5D6D7E?style=flat) | Claude Slack 앱을 설치합니다. 브라우저가 열려 OAuth 인증 과정을 마무리합니다 |
| 77 | `/mobile` | ![Remote](https://img.shields.io/badge/Remote-5D6D7E?style=flat) | Claude 모바일 앱을 내려받을 수 있는 QR 코드를 보여 줍니다. 별칭: `/ios`, `/android` |
| 78 | `/remote-control` | ![Remote](https://img.shields.io/badge/Remote-5D6D7E?style=flat) | 이 세션을 claude.ai에서 Remote Control로 조작할 수 있게 합니다. 로그아웃 상태에서 실행하면 Remote Control에는 claude.ai 구독이 필요하다는 안내와 로그인 방법을 보여 줍니다. 별칭: `/rc` |
| 79 | `/remote-env` | ![Remote](https://img.shields.io/badge/Remote-5D6D7E?style=flat) | CLI에서 시작하는 클라우드 세션의 기본 클라우드 환경을 고릅니다 |
| 80 | `/schedule [description]` | ![Remote](https://img.shields.io/badge/Remote-5D6D7E?style=flat) | 클라우드 예약 작업(예전 이름: routines)을 만들고, 고치고, 목록을 보거나, 실행합니다. Claude가 대화하듯 설정을 안내합니다. 예약 작업의 최근 실행 내역도 물어볼 수 있습니다. 별칭: `/routines` |
| 81 | `/teleport` | ![Remote](https://img.shields.io/badge/Remote-5D6D7E?style=flat) | 클라우드 세션을 이 터미널로 가져옵니다. 선택 화면이 열리고, 고르면 대화를 불러옵니다. `/tp`로도 쓸 수 있습니다. claude.ai 구독이 필요합니다 |
| 82 | `/web-setup` | ![Remote](https://img.shields.io/badge/Remote-5D6D7E?style=flat) | 내 컴퓨터의 `gh` CLI 인증 정보를 이용해, 클라우드 세션에서 쓸 GitHub 계정을 연결합니다 |
| 83 | `/artifacts` | ![Session](https://img.shields.io/badge/Session-4A90D9?style=flat) | 내가 가진 아티팩트나 나와 공유된 아티팩트 목록을 보여 주고, 하나를 골라 세션에 첨부하거나, 브라우저에서 열거나, 링크를 복사합니다. 아티팩트를 쓸 수 있는 곳에서 사용 가능 |
| 84 | `/background [prompt]` | ![Session](https://img.shields.io/badge/Session-4A90D9?style=flat) | 현재 세션을 떼어 내 백그라운드 에이전트로 돌리고 이 터미널을 비워 줍니다. 프롬프트를 넣으면 떼어 내기 전에 지시를 하나 더 보냅니다. 세션은 `claude agents`로 지켜볼 수 있습니다. 지금 세션은 계속 돌리면서 대화를 새 백그라운드 세션으로 복사하려면 `/fork`를 쓰세요. `/ship`이나 `/steward`로 지켜보는 중이라면 Messages during a watch 문서를 참고하세요. 별칭: `/bg` |
| 85 | `/branch [name]` | ![Session](https://img.shields.io/badge/Session-4A90D9?style=flat) | 현재 대화의 이 지점에서 갈래(branch)를 만들어, 지금까지의 대화를 잃지 않고 다른 방향을 시도할 수 있게 합니다. 새 갈래로 옮겨 가고 원래 대화는 그대로 남으며, `/resume`으로 돌아갈 수 있습니다. 옮겨 가지 않고 복사본을 별도 백그라운드 세션으로 돌리려면 `/fork`를, 곁가지 작업을 서브에이전트에게 맡기고 결과를 이 대화로 받으려면 `/subtask`를 쓰세요 |
| 86 | `/btw [question]` | ![Session](https://img.shields.io/badge/Session-4A90D9?style=flat) | 대화에 추가하지 않고 현재 세션에 대해 곁가지 질문을 합니다. 질문 없이 실행하면 가장 최근의 곁가지 질문을 보여 줘서 이전 답변을 둘러볼 수 있습니다. 아직 질문한 적이 없으면 사용법을 보여 줍니다 |
| 87 | `/cd <path>` | ![Session](https://img.shields.io/badge/Session-4A90D9?style=flat) | 대화는 유지한 채 이 세션의 작업 폴더를 옮깁니다. 경로를 일부만 입력하면 맞는 폴더를 추천해 주고, `Tab`을 눌러 고를 수 있습니다. 새 폴더에서 Claude Code가 무엇을 적용하는지, `/cd`와 `/add-dir`이 어떻게 다른지는 권한 안내서를 참고하세요 |
| 88 | `/clear [name]` | ![Session](https://img.shields.io/badge/Session-4A90D9?style=flat) | 빈 맥락으로 새 대화를 시작합니다. 이름을 넣으면 `/resume` 선택 화면에서 이전 대화에 그 이름이 붙습니다. 같은 대화를 이어 가면서 맥락만 비우려면 `/compact`를 쓰세요. 이전 대화는 `/resume`으로 다시 열거나, 같은 Claude Code 프로세스 안이라면 되감기(rewind) 메뉴의 이전 세션 항목에서 복원할 수 있습니다. 별칭: `/reset`, `/new` |
| 89 | `/compact [instructions]` | ![Session](https://img.shields.io/badge/Session-4A90D9?style=flat) | 지금까지의 대화를 요약해 맥락 공간을 비웁니다. 원하면 요약할 때 중점을 둘 내용을 지시할 수 있습니다 |
| 90 | `/exit` | ![Session](https://img.shields.io/badge/Session-4A90D9?style=flat) | CLI를 종료합니다. 연결된 백그라운드 세션에서는 연결만 끊고 세션은 계속 돌아갑니다. 별칭: `/quit` |
| 91 | `/fork [prompt]` | ![Session](https://img.shields.io/badge/Session-4A90D9?style=flat) | 현재 대화를 새 백그라운드 세션으로 복사하고, 나는 여기서 계속 작업합니다. 프롬프트를 넣으면 복사본이 바로 그 일을 시작하고, 넣지 않으면 에이전트 보기에서 첫 프롬프트를 기다립니다. 복사본이 제자리에서 수정하는 경우가 아니면, Claude Code는 코드를 바꾸기 전에 자신만의 worktree를 만들라고 지시합니다. 이 분리 지시는 Claude Code v2.1.221 이상이 필요합니다. 곁가지 작업을 서브에이전트에게 맡기고 결과를 이 대화로 받으려면 `/subtask`를, 직접 복사본으로 옮겨 가려면 `/branch`를 쓰세요. 에이전트 보기가 꺼져 있으면 `/fork`는 대신 갈라져 나온 서브에이전트를 시작합니다 |
| 92 | `/goal [condition\|clear]` | ![Session](https://img.shields.io/badge/Session-4A90D9?style=flat) | 목표를 정합니다: 조건이 충족되거나 다른 이유로 목표가 해제될 때까지 Claude가 여러 차례에 걸쳐 계속 일합니다. 인자 없이 실행하면 현재 목표나 가장 최근에 달성한 목표를 보여 줍니다. `clear`, `stop`, `off`, `reset`, `none`, `cancel`을 넣으면 진행 중인 목표를 일찍 해제합니다 |
| 93 | `/list-agents` | ![Session](https://img.shields.io/badge/Session-4A90D9?style=flat) | Claude가 메시지를 보낼 수 있는 서브에이전트, 에이전트 팀 동료, 다른 Claude Code 세션 목록과 각각을 부를 때 쓸 이름을 보여 줍니다. `/peers`로도 쓸 수 있습니다. 팀 동료 항목과 이 세션 자신의 이름을 보여 주는 첫 줄은 v2.1.239 이상이 필요합니다. 세션 간 메시지 기능이 켜진 곳에서만 쓸 수 있습니다 |
| 94 | `/recap` | ![Session](https://img.shields.io/badge/Session-4A90D9?style=flat) | 원할 때 현재 세션을 한 줄로 요약해 줍니다 |
| 95 | `/rename [name]` | ![Session](https://img.shields.io/badge/Session-4A90D9?style=flat) | 현재 세션 이름을 바꾸고 입력창에 그 이름을 보여 줍니다. 이름 없이 실행하면 대화 기록을 바탕으로 자동으로 만들어 줍니다. 비대화형 모드(`-p`)에서도 쓸 수 있습니다. Claude Code는 새 이름에 있는 제어 문자와 보이지 않는 문자를 공백으로 바꾸고, 이름을 200자로 제한합니다 (Claude Code v2.1.221 이상 필요). 보이지 않는 문자를 지운 뒤 이름이 비어 있으면 `That name is empty once invisible characters are removed. Usage: /rename <name>`라는 메시지와 함께 거부합니다. 이 규칙은 claude.ai와 Claude Code 데스크톱 앱을 포함해 이름을 바꾸는 모든 곳에 적용됩니다 |
| 96 | `/restart` | ![Session](https://img.shields.io/badge/Session-4A90D9?style=flat) | Claude Code를 다시 시작하고 이 세션을 이어서 열어, 설치된 업데이트를 적용합니다. 업데이트 설치 후 화면 아래쪽에서 권할 때 실행하세요. Pro, Max, Ultra 요금제와 macOS 또는 Linux의 네이티브 설치(WSL 제외)가 필요합니다. Claude Code v2.1.288 이상이 필요합니다. 별칭: `/update` |
| 97 | `/resume [session]` | ![Session](https://img.shields.io/badge/Session-4A90D9?style=flat) | ID나 이름으로 대화를 다시 열거나, 세션 선택 화면을 엽니다. 백그라운드 세션은 선택 화면에 `bg` 표시와 함께 나옵니다. 아직 돌아가고 있는 세션을 선택 화면이나 ID, 이름으로 다시 열면 그 세션이 열립니다: 현재 대화는 백그라운드로 옮겨지고 이 터미널은 돌아가는 세션에 연결됩니다. 빈 입력창에서 `←`를 누르면 에이전트 보기로 돌아가며, 방금 떠난 대화도 목록에 나옵니다. v2.1.285 이전에는 거부하면서 `claude attach`로 세션을 열거나 먼저 멈추라고 안내했습니다. 별칭: `/continue` |
| 98 | `/rewind` | ![Session](https://img.shields.io/badge/Session-4A90D9?style=flat) | 대화와 코드 중 하나 또는 둘 다를 이전 시점으로 되돌리거나, 선택한 메시지부터 요약합니다. checkpointing 문서를 참고하세요. 별칭: `/checkpoint`, `/undo` |
| 99 | `/stop` | ![Session](https://img.shields.io/badge/Session-4A90D9?style=flat) | 연결된 백그라운드 세션, 또는 미리 보기 답장으로 보낸 세션을 멈춥니다. 대화 기록과 worktree는 그대로 남습니다. 멈추지 않고 연결만 끊으려면 `/exit`를 쓰거나 `←`를 누르세요 |
| 100 | `/subtask <task>` | ![Session](https://img.shields.io/badge/Session-4A90D9?style=flat) | 갈라져 나온 서브에이전트를 만듭니다: 전체 대화를 물려받아 백그라운드에서 작업하는 서브에이전트로, 그동안 나는 계속 일할 수 있습니다. 끝나면 결과가 이 대화로 돌아옵니다. 대화를 별도 백그라운드 세션으로 복사하려면 `/fork`를 쓰세요. 에이전트 보기가 꺼져 있으면 `/subtask`는 쓸 수 없고 `/fork`가 대신 갈라져 나온 서브에이전트를 만듭니다 |
| 101 | `/workflows` | ![Session](https://img.shields.io/badge/Session-4A90D9?style=flat) | 워크플로 진행 화면을 열어, 실행 중이거나 끝난 워크플로를 지켜보거나, 일시 정지하거나, 다시 시작하거나, 저장합니다 |

`/debug` 같은 기본 포함 스킬도 슬래시 명령어 메뉴에 나올 수 있지만, 내장 명령어는 아닙니다.

---

## 출처

- [Claude Code 명령어](https://code.claude.com/docs/en/commands)
- [Claude Code 대화형 모드](https://code.claude.com/docs/en/interactive-mode)
- [Claude Code CHANGELOG](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)
