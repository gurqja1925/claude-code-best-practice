# 설정 모범 사례

![Last Updated](https://img.shields.io/badge/Last_Updated-Nov%2011%2C%202026%2010%3A47%20AM%20PKT-white?style=flat&labelColor=555) ![Version](https://img.shields.io/badge/Claude_Code-v2.1.322-blue?style=flat&labelColor=555)<br>
[![Implemented](https://img.shields.io/badge/Implemented-2ea44f?style=flat)](../.claude/settings.json)

Claude Code의 `settings.json` 파일에서 쓸 수 있는 모든 설정 옵션을 정리한 종합 안내서입니다. v2.1.322 기준으로 Claude Code에는 **249개 이상의 설정**과 **403개 이상의 환경 변수**가 있습니다(별도의 실행 스크립트를 만들지 않으려면 `settings.json`의 `"env"` 항목을 사용하세요).

<table width="100%">
<tr>
<td><a href="../">← Claude Code 모범 사례로 돌아가기</a></td>
<td align="right"><img src="../!/claude-jumping.svg" alt="Claude" width="60" /></td>
</tr>
</table>

## 목차

1. [설정 우선순위](#settings-hierarchy)
2. [핵심 설정](#core-configuration)
3. [권한](#permissions)
4. [훅(Hooks)](#hooks)
5. [MCP 서버](#mcp-servers)
6. [샌드박스](#sandbox)
7. [플러그인](#plugins)
8. [모델 설정](#model-configuration)
9. [화면 표시 및 사용 환경](#display--ux)
10. [AWS 및 클라우드 인증 정보](#aws--cloud-credentials)
11. [환경 변수](#environment-variables-via-env)
12. [유용한 명령어](#useful-commands)

---

## 설정 우선순위 <a id="settings-hierarchy"></a>

설정은 다음 우선순위대로 적용됩니다(높은 것부터 낮은 것 순):

| 우선순위 | 위치 | 적용 범위 | 공유 여부 | 용도 |
|----------|----------|-------|---------|---------|
| 1 | 관리형 설정(Managed settings) | 조직 | 예 (IT 부서가 배포) | 다른 곳에서 바꿀 수 없는 보안 정책 |
| 2 | 명령줄 인수 | 세션 | 해당 없음 | 한 번의 세션에만 임시로 덮어쓰기 |
| 3 | `.claude/settings.local.json` | 프로젝트 | 아니요 (git에서 제외) | 프로젝트별 개인 설정 |
| 4 | `.claude/settings.json` | 프로젝트 | 예 (저장소에 커밋) | 팀이 함께 쓰는 설정 |
| 5 | `~/.claude/settings.json` | 사용자 | 해당 없음 | 모든 곳에 적용되는 개인 기본값 |

**관리형 설정**은 조직이 강제로 적용하는 설정으로, 명령줄 인수를 포함한 다른 어떤 단계에서도 덮어쓸 수 없습니다. 배포 방법은 다음과 같습니다:
- **서버 관리형** 설정 (원격으로 전달)
- **MDM 프로필** — macOS의 `com.anthropic.claudecode` plist
- **레지스트리 정책** — Windows의 `HKLM\SOFTWARE\Policies\ClaudeCode`(관리자용) 및 `HKCU\SOFTWARE\Policies\ClaudeCode`(사용자 단위, 정책 중 가장 낮은 우선순위)
- **파일** — `managed-settings.json` 및 `managed-mcp.json` (macOS: `/Library/Application Support/ClaudeCode/`, Linux/WSL: `/etc/claude-code/`, Windows: `C:\Program Files\ClaudeCode\`)
- **드롭인 폴더** — 정책 조각을 따로따로 두기 위해 `managed-settings.json` 옆에 두는 `managed-settings.d/` 폴더 (v2.1.83). systemd 방식을 따라, 먼저 `managed-settings.json`을 기본으로 합친 뒤 드롭인 폴더 안의 모든 `*.json` 파일을 알파벳 순으로 정렬해 그 위에 합칩니다. 단일 값은 나중 파일이 앞 파일을 덮어쓰고, 배열은 이어 붙인 뒤 중복을 제거하며, 객체는 깊은 단계까지 합쳐집니다. `.`으로 시작하는 숨김 파일은 무시됩니다. 합치는 순서를 정하려면 숫자 접두어를 붙이세요(예: `10-telemetry.json`, `20-security.json`)

관리형 단계 안에서의 우선순위는 서버 관리형 > MDM/OS 수준 정책 > 파일 기반(`managed-settings.d/*.json` + `managed-settings.json`) > HKCU 레지스트리(Windows 전용) 순입니다. 대부분의 항목은 관리형 출처 중 하나만 적용되며, 서로 다른 단계의 출처끼리는 합쳐지지 않습니다. 단, 파일 기반 단계 안에서는 드롭인 파일과 기본 파일이 함께 합쳐집니다.

**예외 — 관리자 출처 합집합 항목:** 다음 항목들은 가장 우선하는 출처뿐 아니라 관리자가 제어하는 *어떤* 관리형 출처에서 설정하더라도 적용됩니다: `sandbox.network.allowManagedDomainsOnly`, `sandbox.network.allowedDomains`(`allowManagedDomainsOnly`가 설정된 경우), `sandbox.filesystem.allowManagedReadPathsOnly`, `sandbox.filesystem.allowRead`(`allowManagedReadPathsOnly`가 설정된 경우), `allowAllClaudeAiMcps`, `sandbox.bwrapPath`, `sandbox.socatPath`, `forceRemoteSettingsRefresh`, 그리고 `env`(가장 우선하는 출처의 객체 전체를 가져오는 대신 모든 관리자 출처에서 **항목별로** 합쳐짐).

> **참고:** v2.1.75부터 더 이상 쓰이지 않던 Windows 예비 경로 `C:\ProgramData\ClaudeCode\managed-settings.json`이 삭제되었습니다. 대신 `C:\Program Files\ClaudeCode\managed-settings.json`을 사용하세요.

> **참고 (v2.1.126):** 이제 `/config`에서 바꾼 내용이 메모리에만 남지 않고 `~/.claude/settings.json`에 저장됩니다. 대화형 설정 화면에서 바꾼 내용은 다시 시작해도 유지됩니다.

**관리형 전용 정책 항목:**

| 항목 | 유형 | 기본값 | 설명 |
|-----|------|---------|-------------|
| `parentSettingsBehavior` | string | `"first-wins"` | 상위 프로그램(SDK 부모 프로세스)이 코드로 전달한 관리형 설정을, 관리자가 배포한 관리형 단계도 함께 있을 때 적용할지 정합니다. `"first-wins"`: 상위 프로그램이 준 설정은 버리고 관리자 단계만 적용합니다. `"merge"`: 상위 프로그램이 준 설정을 관리자 단계 아래에 적용하되, 정책을 **더 엄격하게** 만드는 것만 허용하고 느슨하게 만드는 것은 걸러냅니다. v2.1.133 이상 필요 |
| `policyHelper` | object | - | 관리자가 배포하는 실행 파일로, 시작할 때 관리형 설정을 동적으로 계산합니다. 객체 형태: `{path: string, timeoutMs?: number, refreshIntervalMs?: number}` — `path`는 도우미 프로그램 위치, `timeoutMs`는 최대 대기 시간(생략하거나 `0`이면 제한 없음), `refreshIntervalMs`는 세션 시작 시 다시 실행하는 주기(생략하면 시작할 때만, `0`이면 끔, 그 외에는 `60000` 이상이어야 함)입니다. MDM이나 시스템 `managed-settings.json` 파일에서 설정한 경우에만 적용됩니다(사용자/프로젝트 설정에서는 절대 적용 안 됨). **이 항목이 설정되면 `policyHelper`의 결과만이 유일한 관리형 출처가 되며, 그 실행 동안 다른 관리형 출처(서버 관리형, MDM, 파일)는 무시됩니다.** v2.1.136 이상 필요 |
| `requiredMinimumVersion` | string | - | **(관리형 전용)** 설치된 버전이 이 최소 버전보다 낮으면 Claude Code가 시작되지 않게 막습니다. CLI가 오류와 함께 종료되며 업그레이드를 안내합니다. 자동 업데이트 최저선을 정하는 `minimumVersion`과 함께 쓰는 항목으로, 이것은 시작 시점에 강제합니다. 예: `"2.1.163"` |
| `requiredMaximumVersion` | string | - | **(관리형 전용)** 설치된 버전이 이 최대 버전보다 높으면 Claude Code가 시작되지 않게 막습니다. 버전이 너무 새로우면 CLI가 오류와 함께 종료됩니다. `requiredMinimumVersion`과 함께 써서 관리 환경에서 특정 버전 범위로 고정할 수 있습니다. 예: `"2.1.165"` |
| `browserExternalPageTools` | string | - | **(관리형 전용)** `"disabled"`로 설정하면 데스크톱 앱의 브라우저 창에서 Claude가 외부 페이지를 읽거나 조작하는 도구를 쓰지 못합니다. 사용자는 여전히 직접 외부 사이트로 이동할 수 있고, 로컬 개발 서버 미리보기에는 영향이 없습니다 |
| `disableBrowserExternalNavigation` | boolean | - | **(관리형 전용)** `true`(JSON 불리언만 해당 — 문자열 `"true"`는 아무 알림 없이 무시됨)로 설정하면 Claude가 데스크톱 앱의 브라우저 창을 외부 URL로 이동시키지 못합니다. JSON 불리언 `true`만 인정됩니다 |
| `disableMobileSimulatorTools` | boolean | - | **(관리형 전용)** `true`(JSON 불리언만 해당 — 잘못된 값은 경고를 남김)로 설정하면 Claude에서 모바일 시뮬레이터 도구를 없앱니다. JSON 불리언 `true`만 인정됩니다 |

**중요**:
- `deny`(거부) 규칙은 안전상 가장 높은 우선순위를 가지며, 우선순위가 낮은 allow/ask 규칙으로 덮어쓸 수 없습니다.
- 로컬 파일에 다른 값이 적혀 있어도 관리형 설정이 로컬 동작을 잠그거나 덮어쓸 수 있습니다.
- 배열 설정(예: `permissions.allow`)은 여러 범위에 걸쳐 **이어 붙인 뒤 중복을 제거**합니다 — 모든 단계의 항목이 바뀌는 게 아니라 합쳐집니다. **예외:** `fallbackModel`, `availableModels`, `modelPicker`, `modelSettings`는 합쳐지지 **않습니다** — 이 항목을 정의한 설정 파일 중 우선순위가 가장 높은 파일의 값이 통째로 쓰입니다. `availableModels`의 경우 관리형 출처의 값이 그대로 적용되며 낮은 범위에서 늘릴 수 없습니다.

---

## 핵심 설정 <a id="core-configuration"></a>

### 일반 설정

| 항목 | 유형 | 기본값 | 설명 |
|-----|------|---------|-------------|
| `$schema` | string | - | IDE에서 검사와 자동 완성을 하기 위한 JSON Schema URL (예: `"https://json.schemastore.org/claude-code-settings.json"`) |
| `model` | string | - | 기본 모델을 바꿉니다. 별칭(`sonnet`, `opus`, `haiku`)이나 전체 모델 ID를 쓸 수 있습니다. 설정하지 않으면 계정의 기본 모델을 사용합니다 |
| `agent` | string | - | 메인 대화의 기본 에이전트를 정합니다. 값은 `.claude/agents/`에 있는 에이전트 이름입니다. `--agent` CLI 플래그로도 지정할 수 있습니다 |
| `language` | string | - | Claude가 답할 때 쓸 언어입니다. 음성 받아쓰기 언어와 **자동으로 만들어지는 세션 제목**의 언어도 함께 정합니다(v2.1.121; 설정하지 않으면 제목은 대화 언어를 따름) |
| `claudeMdExcludes` | array | - | [메모리](https://code.claude.com/docs/en/memory)를 불러올 때 건너뛸 `CLAUDE.md` 파일의 글로브 패턴 또는 절대 경로입니다. 패턴은 파일의 절대 경로와 비교합니다. 사용자, 프로젝트, 로컬 메모리에만 적용되며 관리형 정책 파일은 제외할 수 없습니다. 예: `["**/vendor/**/CLAUDE.md"]` |
| `claudeMd` | string | - | **(관리형 전용)** 조직이 관리하는 [메모리](https://code.claude.com/docs/en/memory)로 넣는 CLAUDE.md 형식의 지시문입니다. 관리형 또는 정책 설정에 있을 때만 적용되고, 사용자·프로젝트·로컬 설정에서는 무시됩니다. 예: `"Always run make lint before committing."` |
| `cleanupPeriodDays` | number | `30` | 시작할 때 실행되는 정리 작업의 기준 기간입니다(최소 1). 사용하지 않는 세션 기록과 주인 없는 하위 에이전트 작업 트리가 삭제되며, v2.1.117부터는 `~/.claude/tasks/`, `~/.claude/shell-snapshots/`, `~/.claude/backups/`도 정리 대상입니다. `0`으로 설정하면 검사 오류로 거부됩니다. 비대화형 모드(`-p`)에서 기록 저장을 끄려면 `--no-session-persistence` 또는 SDK의 `persistSession: false` 옵션을 쓰세요 |
| `autoUpdatesChannel` | string | `"latest"` | 업데이트 채널: `"stable"` 또는 `"latest"` |
| `minimumVersion` | string | - | 자동 업데이트가 특정 버전 아래로 내려가지 않게 막습니다. stable 채널로 바꾸면서 stable이 따라올 때까지 현재 버전에 머물기로 하면 자동으로 설정됩니다. `autoUpdatesChannel`과 함께 쓰입니다 |
| `alwaysThinkingEnabled` | boolean | - | 확장 사고(extended thinking)는 **기본으로 켜져 있습니다**. `false`로 설정하면 모든 세션에서 끕니다. `true`로 설정해도 아무 변화가 없습니다. **참고:** Claude Opus 5.5, Sonnet 5.5, Haiku 5.5, Fable에서는 효과가 없습니다 — 이 모델들은 사고 기능을 끌 수 없습니다 |
| `thinkingBudgetTokens` | number | - | 응답마다 확장 사고에 쓸 토큰 예산을 고정합니다. 설정하면 사고 토큰 수가 지정한 값으로 제한됩니다. 설정하지 않으면 Claude Code가 모델과 노력 수준에 맞춰 예산을 그때그때 정합니다. `alwaysThinkingEnabled`와 함께 동작합니다 *(공식 설정 페이지에 없음 — 확인되지 않음)* |
| `skipWebFetchPreflight` | boolean | `false` | WebFetch가 가져오기 전에 요청한 호스트 이름을 `api.anthropic.com`으로 보내 확인하는 도메인 안전 점검을 건너뜁니다. Anthropic으로 나가는 통신이 막힌 환경(외부 통신이 제한된 Bedrock, Vertex AI, Foundry 배포 등)에서는 `true`로 설정하세요 |
| `availableModels` | array | - | 사용자가 `/model`, `--model`, Config 도구, `ANTHROPIC_MODEL`로 고를 수 있는 모델을 제한합니다. 기본(Default) 옵션에는 영향을 주지 않습니다. v2.1.172부터는 하위 에이전트 실행용 모델 선택과 `advisorModel` 선택도 제한합니다. 기본 모델 옵션까지 제한하려면 `enforceAvailableModels: true`를 함께 쓰세요. 예: `["sonnet", "haiku"]` |
| `enforceAvailableModels` | boolean | `false` | `true`이면 `availableModels` 허용 목록이 기본 모델 옵션까지 제한합니다 — 사용자는 기본 슬롯을 통해서도 허용 목록 밖의 모델을 고를 수 없습니다. 이 옵션이 없으면 `availableModels`는 기본 옵션을 제한하지 않습니다. 모델을 완전히 잠그려면 `availableModels`와 함께 쓰세요 (v2.1.175) |
| `fastModePerSessionOptIn` | boolean | `false` | 사용자가 세션마다 빠른 모드를 직접 켜도록 요구합니다 |
| `fastMode` | boolean | `false` | 모든 세션에서 빠른 모드를 켭니다. `true`이면 Claude Code가 기본으로 더 빠른 모델 등급을 씁니다. 사용자는 `/fast`로 세션마다 빠른 모드를 켜고 끌 수도 있습니다. `fastModePerSessionOptIn`과 함께 쓰입니다 |
| `defaultShell` | string | `"bash"` | 입력창 `!` 명령에 쓸 기본 셸입니다. `"bash"`(기본) 또는 `"powershell"`을 쓸 수 있습니다. `"powershell"`로 설정하면 Windows에서 대화형 `!` 명령이 PowerShell로 실행됩니다. `CLAUDE_CODE_USE_POWERSHELL_TOOL=1`이 필요합니다 (v2.1.84). **v2.1.120:** PowerShell이 있으면 Git for Windows가 설치되지 않았어도 Windows에서 예비 셸로 PowerShell을 씁니다. **v2.1.126:** PowerShell이 켜져 있으면 Bash 대신 PowerShell을 *주* 셸로 취급합니다. 이제 PowerShell 7 감지가 Microsoft Store 설치, PATH에 없는 MSI 설치, `.NET` 전역 도구 설치까지 지원합니다 |
| `includeGitInstructions` | boolean | `true` | Claude의 시스템 프롬프트에 기본 내장된 커밋·PR 작업 지침과 git 상태 요약을 포함합니다. `CLAUDE_CODE_DISABLE_GIT_INSTRUCTIONS` 환경 변수가 설정되어 있으면 이 설정보다 우선합니다 |
| `voice` | object | - | 음성 받아쓰기 설정입니다. 세 가지 항목을 가진 객체입니다: `enabled`(boolean — 눌러서 말하기 켜기/끄기), `mode`(string — 누르고 있는 동안 말하기 `"hold"` 또는 눌러서 켜고 끄기 `"tap"`), `autoSubmit`(boolean — 받아쓰기가 끝나면 바로 전송). `/voice`를 실행하면 자동으로 기록됩니다. Claude.ai 계정이 필요합니다 (v2.1.118에서 구조 확장) |
| `voiceEnabled` | boolean | - | **더 이상 사용 안 함** — `voice.enabled`의 예전 별칭입니다. `mode`와 `autoSubmit`을 조절하려면 `voice` 객체를 쓰세요 |
| `showClearContextOnPlanAccept` | boolean | `false` | 계획 승인 화면에 "맥락 지우기" 옵션을 보여 줍니다. 이 옵션을 다시 보이게 하려면 `true`로 설정하세요(v2.1.81부터 기본으로 숨겨짐) |
| `viewMode` | string | - | 시작할 때의 대화 기록 보기 방식: `"default"`, `"verbose"`, `"focus"`. 설정하면 마지막으로 고른 `/focus` 전환 상태보다 우선합니다 |
| `disableDeepLinkRegistration` | string | - | `"disable"`로 설정하면 Claude Code가 시작할 때 운영체제에 `claude-cli://` 프로토콜 처리기를 등록하지 않습니다. 딥 링크를 쓰면 외부 도구가 `claude-cli://open?q=...`로 프롬프트가 미리 채워진 Claude Code 세션을 열 수 있습니다. `q` 값에는 URL 인코딩된 줄바꿈(`%0A`)으로 여러 줄 프롬프트를 넣을 수 있습니다. 프로토콜 처리기 등록이 제한되거나 따로 관리되는 환경에서 유용합니다 |
| `showThinkingSummaries` | boolean | `false` | 대화형 세션에서 확장 사고 요약을 보여 줍니다. 설정하지 않거나 `false`이면(대화형 모드 기본값) 사고 내용은 API가 가리고 접힌 형태로 표시됩니다. 가리는 것은 보이는 화면만 바꿀 뿐 모델이 만드는 내용은 바꾸지 않습니다 — 사고 비용을 줄이려면 예산을 낮추거나 사고 기능을 끄세요. 비대화형 모드(`-p`)와 SDK 호출에서는 이 설정과 상관없이 항상 요약을 받습니다 |
| `disableSkillShellExecution` | boolean | `false` | 사용자, 프로젝트, 플러그인, 추가 폴더에서 온 스킬과 사용자 정의 명령 안의 `` !`...` `` 및 `` ```! `` 블록에서 셸을 바로 실행하지 못하게 합니다. 명령은 실행되지 않고 `[shell command execution disabled by policy]`로 바뀝니다. 기본 내장 스킬과 관리형 스킬은 영향을 받지 않습니다 (v2.1.91) |
| `skillListingMaxDescChars` | number | `1536` | Claude가 매 턴 보는 [스킬 목록](https://code.claude.com/docs/en/skills)에서 스킬마다 `description`과 `when_to_use`를 합친 글자 수 상한입니다. 이보다 긴 글은 잘립니다 (v2.1.105) |
| `skillListingBudgetFraction` | number | `0.01` | Claude가 매 턴 보는 [스킬 목록](https://code.claude.com/docs/en/skills)에 할당할 모델 맥락 창의 비율입니다(`0.01` = 1%). 목록이 예산을 넘으면 가장 적게 쓰인 스킬의 설명이 이름만 남도록 접혀서, Claude가 실행은 할 수 있지만 왜 써야 하는지는 보지 못합니다 (v2.1.105) |
| `forceRemoteSettingsRefresh` | boolean | `false` | **(관리형 전용)** 원격 관리형 설정을 새로 받아올 때까지 CLI 시작을 멈춥니다. 받아오지 못하면 CLI가 종료됩니다(실패 시 차단). 어떤 세션이 시작되기 전에 정책이 반드시 최신이어야 하는 기업 환경에서 쓰세요 (v2.1.92) |
| `wslInheritsWindowsSettings` | boolean | `false` | **(Windows 관리형 설정 전용)** `true`이면 WSL의 Claude Code가 `/etc/claude-code`뿐 아니라 Windows 정책 체인(HKLM 레지스트리 + `C:\Program Files\ClaudeCode\managed-settings.json`)에서도 관리형 설정을 읽으며, Windows 쪽이 우선합니다. HKLM 레지스트리 키나 `C:\Program Files\ClaudeCode\managed-settings.json`에 설정한 경우에만 적용되는데, 둘 다 Windows 관리자 권한이 있어야 쓸 수 있습니다. HKCU 정책도 WSL에 적용하려면 HKCU 자체에도 이 플래그를 설정해야 합니다. 일반 Windows에서는 효과가 없습니다 (v2.1.118) |
| `tui` | string | - | 화면 표시 방식: `"fullscreen"` 또는 `"default"`. 설정하지 않으면 터미널에 맞춰 자동으로 고릅니다. 깜빡임 없는 전체 화면 표시를 원하면 `/tui fullscreen`으로 설정하세요 (v2.1.110) |
| `awaySummaryEnabled` | boolean | `true` | 사용자가 자리를 비웠다 돌아오면 "자리 비움 요약"(쉬고 있던 세션의 요점 정리)을 만듭니다. 원하지 않으면 `false`로 설정하세요. `CLAUDE_CODE_ENABLE_AWAY_SUMMARY` 환경 변수와 함께 쓰입니다 (v2.1.110) |
| `autoCompactEnabled` | boolean | `true` | 맥락이 모델 한도에 가까워지면 대화를 자동으로 압축합니다. 자동 압축을 끄고 직접 맥락을 관리하려면 `false`로 설정하세요. `DISABLE_AUTO_COMPACT` 환경 변수로도 끌 수 있습니다 |
| `autoCompactWindow` | number | 모델별 조정값 | 맥락 창이 얼마나 찼을 때 자동 압축을 시작할지 토큰 수로 정합니다(100,000–1,000,000). 설정하지 않으면 Claude Code가 모델에 맞춘 값을 씁니다. `/autocompact` 명령(사용자 설정에 기록)이나 `--autocompact` CLI 플래그로 설정하세요. `CLAUDE_CODE_AUTO_COMPACT_WINDOW` 환경 변수와 함께 쓰입니다 (v2.1.221+) |
| `skillOverrides` | object | - | 스킬 이름별로 표시 여부를 따로 정합니다. 값은 `"on"`(전부 보임), `"name-only"`(보이지만 자동 설명 없음), `"user-invocable-only"`(모델이 찾지는 못하지만 슬래시 명령으로는 실행 가능), `"off"`(완전히 숨김) 중 하나입니다. 예: `{"legacy-context": "name-only", "deploy": "off"}` (v2.1.129) |
| `disableRemoteControl` | boolean | `false` | [원격 제어(Remote Control)](https://code.claude.com/docs/en/remote-control)를 끕니다: `claude remote-control`, `--remote-control` 플래그, 자동 시작, 세션 안의 전환 버튼을 모두 막습니다. 보통 기기별 MDM 강제 적용을 위해 관리형 설정에 넣지만 어느 범위에서도 동작합니다 (v2.1.128) |
| `agentPushNotifEnabled` | boolean | `false` | Claude가 알릴 필요가 있다고 판단할 때(예: 작업 완료) [원격 제어](https://code.claude.com/docs/en/remote-control)로 먼저 푸시 알림을 보냅니다. `/config`에서는 **Push when Claude decides**로 표시됩니다 |
| `inputNeededNotifEnabled` | boolean | `false` | 권한 확인이나 질문이 사용자 입력을 기다릴 때 [원격 제어](https://code.claude.com/docs/en/remote-control)로 푸시 알림을 보냅니다. `/config`에서는 **Push when actions required**로 표시됩니다 |
| `remoteControlAtStartup` | boolean/null | - | 시작할 때 [원격 제어](https://code.claude.com/docs/en/remote-control)에 자동 연결합니다. `true`는 항상 자동 연결, `false`는 절대 자동 연결 안 함, 설정하지 않으면 조직 기본값을 따릅니다. **범위 예외:** 프로젝트나 로컬 설정의 `false`는 관리형 설정이 `true`여도 적용됩니다(사용자·프로젝트 설정에서 거부 가능). `true`로 설정할 수 있는 곳은 사용자 설정, `--settings`, 관리형 설정뿐입니다 (v2.1.119+) |
| `disableAgentView` | boolean | `false` | `true`로 설정하면 [백그라운드 에이전트와 에이전트 보기](https://code.claude.com/docs/en/agent-view)를 끕니다: `claude agents`, `--bg`, `/background`, 필요할 때 켜지는 감독 기능. 어느 범위에서나 설정할 수 있지만 보통 관리형 설정에 넣습니다. `CLAUDE_CODE_DISABLE_AGENT_VIEW` 환경 변수를 `1`로 설정한 것과 같습니다 |
| `disableWorkflows` | boolean | `false` | `true`로 설정하면 [동적 워크플로](https://code.claude.com/docs/en/workflows)(`/workflows`)와 기본 내장된 워크플로 슬래시 명령을 끕니다. 어느 범위에서나 설정할 수 있습니다. `CLAUDE_CODE_DISABLE_WORKFLOWS` 환경 변수와 같습니다. 워크플로는 v2.1.154에서 도입되었습니다 |
| `workflowKeywordTriggerEnabled` | boolean | `true` | 프롬프트에 "ultracode"라는 단어를 입력하면 [동적 워크플로](https://code.claude.com/docs/en/workflows)가 시작되게 할지 정합니다. `false`로 설정하면 반드시 `/workflows`로 직접 실행해야 합니다. Ultracode, `/workflows`, 저장된 워크플로 명령은 이 설정의 영향을 받지 않습니다. `/config`에서는 **Ultracode keyword trigger**로 표시됩니다 (v2.1.157; v2.1.160에서 실행 키워드가 workflow→ultracode로 바뀜) |
| `ultracode` | boolean | - | `true`이면 실행 환경이 비중 있는 모든 작업에 대해 기본으로 워크플로를 만들어 실행하며, 토큰 비용과 상관없이 최대한 꼼꼼하게 처리합니다. 계속 유지되는 불리언 값으로, 어느 설정 파일에나 넣을 수 있습니다(기본은 미설정). `/effort ultracode`나 `--settings`로 세션마다 켤 수도 있습니다 (v2.1.154) |
| `dynamicWorkflowSize` | string | - | [동적 워크플로](https://code.claude.com/docs/en/workflows)에서 만들 에이전트 수에 대한 권장 기준입니다. 값: `"small"`, `"medium"`, `"large"`. 설정하면 워크플로 실행 환경이 이 값을 기본 규모로 삼은 뒤 작업에 맞춰 늘리거나 줄입니다. `/config`에서 **Workflow size**로 설정합니다 (v2.1.202; v2.1.205에서 값이 정식화됨) *(공식 문서에 없음 — 확인되지 않음; v2.1.219에서 `workflowSizeGuideline`으로 대체됨)* |
| `workflowSizeGuideline` | string | `"medium"` | 동적 워크플로 에이전트 규모에 대한 권장 기준으로, 어느 설정 파일에서나 설정할 수 있습니다. 값: `"small"`, `"medium"`(v2.1.219부터 기본값), `"large"`, `"unrestricted"`. 이제 기본 규모가 실행 중인 워크플로 상태 표시줄에 나타납니다. `dynamicWorkflowSize` 대신 이 항목을 쓰세요 — 관리형 또는 사용자 설정에서 전달됩니다 (v2.1.219) |
| `disableBundledSkills` | boolean | `false` | Claude Code에 기본 내장된 기능(번들 스킬)을 모델에게 숨깁니다. `true`이면 모델이 내장 스킬을 실행할 수 없습니다. `CLAUDE_CODE_DISABLE_BUNDLED_SKILLS` 환경 변수와 짝을 이룹니다. 플러그인으로만 맞춤 설정해야 할 때 유용합니다 (v2.1.169) |
| `disableArtifact` | boolean | `false` | Artifact 웹 게시 도구를 끕니다. `true`이면 Claude가 웹 아티팩트를 만들거나 게시할 수 없습니다. 어느 범위에서나 설정할 수 있습니다 |
| `enableArtifact` | boolean | - | **(v2.1.196+)** Artifact 웹 게시 도구를 **끄는 것만** 가능합니다. `false`로 설정하면 어느 범위에서든 꺼지며, 한 번 꺼지면 다시 켤 방법이 없습니다. `true`로 설정하는 것은 설정하지 않은 것과 같아서 그 자체로는 아무 효과가 없습니다. `disableArtifact: true`도 똑같이 끄는 효과가 있습니다 |
| `feedbackSurveyRate` | number | - | 조건이 맞을 때 세션 품질 설문이 나타날 확률(0–1)입니다. 기업 관리자가 설문이 얼마나 자주 보일지 조절할 수 있습니다. 예: `0.05` = 조건이 맞는 세션의 5% |
| `advisorModel` | string | - | 서버 쪽 조언자(advisor) 도구에 쓸 모델입니다. 모델 별칭(`opus`, `sonnet`)이나 전체 모델 ID를 쓸 수 있습니다. **설정하지 않으면 조언자 기능은 꺼져 있습니다.** v2.1.98 이상 필요. 세션마다 켜려면 `--advisor` CLI 플래그를 쓰세요. **v2.1.210+:** `"fable"`로 설정해도 더 이상 조언자가 붙지 않습니다 — Fable은 조언자 선택에서 일시적으로 쓸 수 없으니 `"opus"`나 `"sonnet"`을 쓰세요 |
| `respondToBashCommands` | boolean | `true` | `!` 셸 명령이 끝난 뒤 Claude가 자동으로 응답할지 정합니다. `!` bash 명령이 끝났을 때 자동 후속 응답을 끄려면 `false`로 설정하세요 (v2.1.186) |
| `askUserQuestionTimeout` | string | `"never"` | 답하지 않은 AskUserQuestion 창이 사용자 없이 자동으로 진행되기까지 기다리는 시간입니다. 값: `"60s"`, `"5m"`, `"10m"`, `"never"`(자동 진행 안 함 — 기본값). `/config`에서 **Question auto-continue timeout**으로 설정합니다. `CLAUDE_AFK_TIMEOUT_MS` 환경 변수와 함께 쓰이며, 환경 변수는 이 설정이 시간 값으로 되어 있을 때만 적용됩니다. 사용자 설정과 관리형 설정에서만 인정되고, 프로젝트·로컬 설정 값은 무시됩니다. (v2.1.200) |
| `theme` | string | `"dark"` | 화면 색상 테마입니다. 값: `"auto"`(OS 설정 따름), `"dark"`, `"light"`, `"dark-daltonized"`, `"light-daltonized"`, `"dark-ansi"`, `"light-ansi"`, `"custom:<slug>"`, `"custom:<plugin>:<slug>"`. 플러그인이 제공하는 테마는 `custom:` 접두어를 씁니다 |
| `verbose` | boolean | `false` | 잘린 요약 대신 도구 출력 전체를 보여 줍니다. `--verbose`로 실행한 것과 같으며, 자세히 보기 상태가 세션이 바뀌어도 유지됩니다 |
| `switchModelsOnFlag` | boolean | `true` | 안전 분류기가 요청을 문제로 표시하면 자동으로 예비 모델로 바꿉니다. `false`이면 표시된 요청은 다른 모델로 넘기지 않고 차단됩니다 (v2.1.170) |
| `processWrapper` | string | - | 백그라운드 프로세스를 실행할 때 쓰는 회사용 실행 명령입니다(예: 인증 정보를 넣어 주는 래퍼). 관리형 설정, 사용자 설정(`~/.claude/settings.json`), `--settings`에서만 인정되며, 신뢰할 수 없는 저장소가 백그라운드 프로세스 실행을 가로채지 못하도록 프로젝트·로컬 설정에서는 무시됩니다 (v2.1.210) |
| `remote.defaultEnvironmentId` | string | - | 환경 ID를 따로 지정하지 않고 `--remote`로 원격 세션이나 백그라운드 에이전트를 실행할 때 쓸 기본 환경 ID입니다. 설정하면 Claude Code가 묻지 않고 이 환경을 자동으로 고릅니다. 사용자 설정과 관리형 설정에서만 인정됩니다 (v2.1.200+) |
| `crossSessionInbound` | string | - | 원격 제어를 통해 내 다른 Claude 세션에서 오는 메시지를 이 세션이 어떻게 처리할지 정합니다. 값: `"accept"`(다른 세션의 메시지 받기), `"hold"`(처리하지 않고 쌓아 두기), `"refuse"`(세션 간 메시지 거부). 범위 예외: 프로젝트나 로컬 설정의 더 엄격한 값은 관리형 설정이 있어도 적용됩니다(`accept` < `hold` < `refuse`). `/config`에서는 **Messages from your other sessions**로 표시됩니다 (v2.1.224) |
| `dialogExpiry` | string | `"5m"` | 다른 세션에서 들어온 대화창 요청이 자동으로 만료되기 전까지 대기열에 남아 있는 시간입니다. `"60s"`, `"5m"`, `"10m"`, `"never"`(만료 없음)를 쓸 수 있습니다. 범위: 사용자 또는 관리형. `crossSessionInbound: "hold"` 세션이 다시 시작되면 이 시간보다 오래된 요청은 버려집니다. 환경 변수로 덮어쓰기: `CLAUDE_CODE_USER_DIALOG_TIMEOUT_MS`. 원격 클라이언트 대화창, 보류된 세션 간 메시지, Fable 동의 창에 적용됩니다. `/config`에서는 **Dialog expiry**로 표시됩니다 (v2.1.246) |
| `autoContinueAtUsageLimit` | boolean | - | `true`이면 사용량 한도(API 요청 한도, 일일 한도)가 풀렸을 때 사용자 입력을 기다리지 않고 세션을 자동으로 이어 갑니다. `/config`에서는 **Auto-continue at usage limit**로 표시됩니다 (v2.1.234) |
| `feedbackDrafts` | string | `"notify"` | 버그 신고 초안을 백그라운드에서 쌓아 두는 방식을 정합니다. 값: `"notify"`(기본 — 초안을 쌓고 알림 표시), `"quiet"`(알림 없이 조용히 쌓기), `"off"`(완전히 끄기). 범위: 사용자 또는 관리형. `SendFeedback` 도구의 사용 여부를 결정합니다. 환경 변수로 끄기: `CLAUDE_CODE_SEND_FEEDBACK=0`. `/config`에서는 **Feedback drafts**로 표시됩니다 (v2.1.247) |
| `desktopSessionCleanupPeriodDays` | number | - | 데스크톱 세션 데이터를 정리하는 기준 일수입니다(`cleanupPeriodDays`가 담당하는 대화 기록 정리와는 별개). 이 기간보다 오래된 사용하지 않는 데스크톱 세션 파일은 시작 시 정리 작업에서 삭제됩니다 (v2.1.248) |
| `bashOutputMaxChars` | number | - | Claude가 Bash나 PowerShell 도구 응답에서 받아들이는 최대 글자 수를 바꿉니다. 설정하면 `BASH_MAX_OUTPUT_LENGTH` 환경 변수보다 우선합니다. 출력이 많은 명령을 위해 한도를 늘리거나, 맥락 사용량을 줄이기 위해 한도를 줄일 때 쓰세요. v2.1.261 이상 필요 |
| `syncClaudeAiSkills` | boolean | - | claude.ai의 스킬을 이 Claude Code 세션에 동기화합니다. 범위: 사용자, 로컬, 관리형, `--settings`. v2.1.275 이상 필요 |
| `syncClaudeAiPlugins` | boolean | - | claude.ai의 플러그인을 이 Claude Code 세션에 동기화합니다. 범위: 사용자, 로컬, 관리형, `--settings`. v2.1.275 이상 필요 |
| `idleCompaction` | boolean | `true` | 세션이 쉬고 있고 맥락 사용량이 높을 때 압축을 실행합니다. `false`이면 쉬는 동안의 압축은 하지 않고 턴이 바뀔 때의 압축만 적용됩니다. 어느 범위에서나 설정할 수 있습니다. `CLAUDE_CODE_IDLE_COMPACT_MIN_TOKENS`와 함께 쓰입니다. v2.1.299 이상 필요 |
| `promptSuggestionEnabled` | boolean | `true` | 맥락에 맞춰 입력창에 프롬프트 추천을 보여 줍니다. 프롬프트 자동 완성 추천을 끄려면 `false`로 설정하세요 |

**예시:**
```json
{
  "model": "opus",
  "agent": "code-reviewer",
  "language": "japanese",
  "cleanupPeriodDays": 60,
  "autoUpdatesChannel": "stable",
  "alwaysThinkingEnabled": true
}
```

### 계획 및 메모리 폴더

계획 파일과 자동 메모리 파일을 원하는 위치에 저장합니다.

| 항목 | 유형 | 기본값 | 설명 |
|-----|------|---------|-------------|
| `plansDirectory` | string | `~/.claude/plans` | `/plan` 결과를 저장하는 폴더 |
| `autoMemoryDirectory` | string | - | 자동 메모리를 저장할 사용자 지정 폴더입니다. `~/`로 시작하는 경로를 쓸 수 있습니다. 어느 설정 파일에나 넣을 수 있지만, 프로젝트·로컬 값은 작업 공간을 신뢰한 뒤에만 적용됩니다 |
| `autoMemoryEnabled` | boolean | `true` | [자동 메모리](https://code.claude.com/docs/en/memory)를 켭니다. `false`이면 Claude가 자동 메모리 폴더를 읽거나 쓰지 않습니다. 세션 중 `/memory`로 켜고 끄거나, `CLAUDE_CODE_DISABLE_AUTO_MEMORY` 환경 변수로 끌 수도 있습니다 |
| `fileCheckpointingEnabled` | boolean | `true` | 파일을 고치기 전마다 스냅숏을 남겨 `/rewind`로 되돌릴 수 있게 합니다. 체크포인트를 건너뛰고 디스크 공간을 아끼려면 `false`로 설정하세요. `CLAUDE_CODE_DISABLE_FILE_CHECKPOINTING` 환경 변수로도 끌 수 있습니다 |

**예시:**
```json
{
  "plansDirectory": "./my-plans"
}
```

**활용 사례:** 계획 관련 결과물을 Claude 내부 파일과 따로 정리하거나, 팀이 함께 쓰는 위치에 계획을 보관할 때 유용합니다.

### 작업 트리(Worktree) 설정

`--worktree`가 git 작업 트리를 만들고 관리하는 방식을 정합니다. 큰 모노레포에서 디스크 사용량과 시작 시간을 줄이는 데 유용합니다.

| 항목 | 유형 | 기본값 | 설명 |
|-----|------|---------|-------------|
| `worktree.symlinkDirectories` | array | `[]` | 큰 폴더를 디스크에 중복으로 만들지 않도록, 메인 저장소에서 각 작업 트리로 심볼릭 링크를 걸 폴더 목록 |
| `worktree.sparsePaths` | array | `[]` | git sparse-checkout(cone 모드)으로 각 작업 트리에 가져올 폴더 목록. 나열한 경로만 디스크에 기록됩니다 |
| `worktree.baseRef` | string | `"fresh"` | 새 작업 트리가 어디서 갈라져 나올지 정합니다. `"fresh"`는 `origin/<default-branch>`에서 갈라져 원격 저장소와 같은 깨끗한 상태가 됩니다. `"head"`는 현재 로컬 `HEAD`에서 갈라지며, 커밋하지 않았지만 추적 중인 변경 사항도 포함합니다 (v2.1.133) |
| `worktree.bgIsolation` | string | `"worktree"` | [백그라운드 세션](https://code.claude.com/docs/en/agent-view)의 격리 방식입니다. `"worktree"`(기본)는 `EnterWorktree`를 호출하기 전까지 메인 작업 폴더에서 `Edit`/`Write`를 막고, `"none"`은 백그라운드 작업이 작업 폴더를 직접 고치도록 허용합니다 (v2.1.143) |

**예시:**
```json
{
  "worktree": {
    "symlinkDirectories": ["node_modules", ".cache"],
    "sparsePaths": ["packages/my-app", "shared/utils"]
  }
}
```

### 작성자 표시(Attribution) 설정

git 커밋과 풀 리퀘스트에 붙는 작성자 표시 문구를 바꿉니다.

| 항목 | 유형 | 기본값 | 설명 |
|-----|------|---------|-------------|
| `attribution.commit` | string | Co-authored-by | git 커밋 작성자 표시 (트레일러 지원) |
| `attribution.pr` | string | 자동 생성 문구 | 풀 리퀘스트 설명의 작성자 표시 |
| `attribution.sessionUrl` | boolean | `true` | 웹 세션이나 원격 제어 세션에서 만든 커밋과 PR에 claude.ai 세션 URL 링크를 넣습니다. 링크를 빼려면 `false`로 설정하세요. 로컬 CLI 세션에서는 효과가 없습니다 (v2.1.183) |
| `prUrlTemplate` | string | - | Claude Code가 하단 배지와 도구 요약에 보여 주는 PR 링크를 사내 검토 도구 주소로 바꿔 주는 URL 템플릿입니다. 지원하는 자리 표시자: `{host}`, `{owner}`, `{repo}`, `{number}`, `{url}`. 자체 운영하는 GitHub Enterprise나 맞춤 검토 도구에 유용합니다. **참고:** GitLab MR 링크는 원래의 GitLab URL을 유지하며 이 템플릿으로 바뀌지 않습니다 (v2.1.119) |
| `includeCoAuthoredBy` | boolean | `true` | **더 이상 사용 안 함** - 대신 `attribution`을 쓰세요 |

**예시:**
```json
{
  "attribution": {
    "commit": "Generated with AI\n\nCo-Authored-By: Claude <noreply@anthropic.com>",
    "pr": "Generated with Claude Code"
  }
}
```

**참고:** 작성자 표시를 완전히 숨기려면 빈 문자열(`""`)로 설정하세요.

### 인증 도우미

인증 토큰을 그때그때 만들어 주는 스크립트입니다.

| 항목 | 유형 | 설명 |
|-----|------|-------------|
| `apiKeyHelper` | string | 인증 토큰을 출력하는 셸 스크립트 경로 (`X-Api-Key`와 `Authorization: Bearer` 헤더 양쪽으로 전송됨) |
| `forceLoginMethod` | string | 로그인을 `"claudeai"`, `"console"`, `"gateway"` 계정으로만 제한합니다. 조직이 관리하는 Claude 게이트웨이 배포에는 `"gateway"`를 쓰세요. `"gateway"` 값은 `forceLoginGatewayUrl`도 함께 제공하는 출처(관리형 또는 사용자 설정)에서 설정했을 때만 인정됩니다 |
| `forceLoginOrgUUID` | string \| array | 로그인 계정이 특정 조직에 속하도록 요구합니다. UUID 문자열 하나(로그인할 때 그 조직이 미리 선택됨) 또는 UUID 배열(목록에 있는 조직이면 어느 것이든 허용, 미리 선택 없음)을 쓸 수 있습니다. 관리형 설정에 넣으면 인증된 계정이 목록의 조직에 속하지 않을 때 로그인이 실패합니다. 빈 배열은 안전하게 차단 쪽으로 처리되어 설정 오류 메시지와 함께 로그인을 막습니다 |
| `forceLoginGatewayUrl` | string | `forceLoginMethod`가 `"gateway"`일 때 로그인 화면에 Claude 게이트웨이 URL을 미리 채워 넣습니다. 사용자가 게이트웨이 URL을 직접 입력하지 않아도 됩니다. 보통 `forceLoginMethod: "gateway"`와 함께 설정합니다. **범위:** 사용자 또는 관리형. v2.1.295부터는 기기 관리형 출처가 없으면 사용자 설정도 인정됩니다 |
| `gcpAuthRefresh` | string | GCP 애플리케이션 기본 인증 정보(ADC)가 만료되었거나 불러올 수 없을 때 이를 새로 고치는 사용자 지정 스크립트입니다. Claude Code가 인증을 다시 시도하기 전에 실행합니다. ADC 유효 기간이 짧아서 조직 전용 도우미로 갱신해야 할 때 유용합니다. 예: `"gcloud auth application-default login"` |

**예시:**
```json
{
  "apiKeyHelper": "/bin/generate_temp_api_key.sh",
  "forceLoginMethod": "console",
  "forceLoginOrgUUID": ["xxxxxxxx-xxxx-xxxx-xxxx-xxxxxxxxxxxx", "yyyyyyyy-yyyy-yyyy-yyyy-yyyyyyyyyyyy"]
}
```

### 회사 공지

시작할 때 사용자에게 원하는 공지를 보여 줍니다(무작위로 번갈아 표시).

| 항목 | 유형 | 설명 |
|-----|------|-------------|
| `companyAnnouncements` | array | 시작할 때 표시할 문자열 배열 |

**예시:**
```json
{
  "companyAnnouncements": [
    "Welcome to Acme Corp!",
    "Remember to run tests before committing!",
    "Check the wiki for coding standards"
  ]
}
```

---

## 권한 <a id="permissions"></a>

Claude가 쓸 수 있는 도구와 작업을 제어합니다.

### 권한 구조

```json
{
  "permissions": {
    "allow": [],
    "ask": [],
    "deny": [],
    "additionalDirectories": [],
    "defaultMode": "acceptEdits",
    "disableBypassPermissionsMode": "disable"
  }
}
```

### 권한 항목

| 항목 | 유형 | 설명 |
|-----|------|-------------|
| `permissions.allow` | array | 묻지 않고 도구 사용을 허용하는 규칙 |
| `permissions.ask` | array | 사용자 확인을 받아야 하는 규칙 |
| `permissions.deny` | array | 도구 사용을 막는 규칙 (가장 높은 우선순위) |
| `permissions.additionalDirectories` | array | Claude가 추가로 접근할 수 있는 폴더 |
| `permissions.defaultMode` | string | 기본 권한 모드입니다. 쓸 수 있는 값: `"default"`, `"manual"`(`"default"`의 별칭, v2.1.200), `"acceptEdits"`, `"dontAsk"`, `"bypassPermissions"`, `"auto"`, `"plan"`. 클라우드/원격 세션에서는 `acceptEdits`, `plan`, `default`, `auto`만 인정되고 `dontAsk`와 `bypassPermissions`는 인정되지 않습니다. **참고 (v2.1.142):** 프로젝트(`.claude/settings.json`)나 로컬 설정에 `"auto"`를 넣으면 무시됩니다 — 저장소가 스스로 자동 모드를 켤 수 없으니 `~/.claude/settings.json`을 쓰세요. **참고 (v2.1.257):** `"bypassPermissions"`도 프로젝트·로컬 설정에서는 무시됩니다 |
| `permissions.disableBypassPermissionsMode` | string | 권한 우회 모드를 켜지 못하게 막습니다 |
| `skipDangerousModePermissionPrompt` | boolean | **최상위 항목입니다(`permissions.` 아래에 넣지 않음).** `--dangerously-skip-permissions`나 `defaultMode: "bypassPermissions"`로 권한 우회 모드에 들어가기 전에 뜨는 확인 창을 건너뜁니다. 범위: 사용자, 로컬, 관리형 설정 및 `--settings`. 신뢰할 수 없는 저장소가 확인 창을 자동으로 건너뛰지 못하도록 프로젝트 설정(`.claude/settings.json`)에서는 무시됩니다 |
| `allowManagedPermissionRulesOnly` | boolean | **(관리형 전용)** 관리형 권한 규칙만 적용하고, 사용자/프로젝트의 `allow`, `ask`, `deny` 규칙은 무시합니다 |
| `permissions.blockReadsOutsideWorkingDirectories` | boolean | **(범위 예외: 모든 범위)** `true`이면 Claude Code가 현재 작업 폴더(작업 폴더 + `additionalDirectories`) 밖의 파일을 읽는 모든 작업을 막습니다. 프로젝트·로컬 설정을 포함해 어느 범위에서든 `true`이면 관리형 설정이 `false`여도 적용됩니다. 공유 환경이나 컨테이너 환경에서 읽기를 프로젝트 폴더 안으로 제한할 때 유용합니다 (v2.1.257+) |
| `permissions.blockWritesOutsideWorkingDirectories` | boolean | **(범위 예외: 모든 범위)** `true`이면 Write, Edit, NotebookEdit 도구가 모든 권한 모드에서 현재 작업 폴더 밖의 경로를 거부하고, 작업 트리 도구가 도구 목록에서 빠집니다. 어느 범위에서든 `true`가 우선합니다. `blockReadsOutsideWorkingDirectories`와 함께 쓰면 파일 시스템을 완전히 격리할 수 있습니다 (v2.1.314+) |
| `permissions.denyInsteadOfPrompting` | boolean | `true`이면 사용자 권한 확인을 기다려야 하는 도구 호출을 바로 거부해서, 멈추지 않고 턴이 계속 진행되게 합니다. 범위: 사용자, 관리형, `--settings`. 지켜보는 사람이 없는 세션이나 확인 창이 곤란한 SDK 연동에 유용합니다 (v2.1.319+) |
| `autoMode` | object | [자동 모드](https://code.claude.com/docs/en/permission-modes#eliminate-prompts-with-auto-mode) 분류기가 막고 허용하는 대상을 맞춤 설정합니다. `environment`(신뢰할 수 있는 인프라 설명), `allow`(차단 규칙의 예외), `soft_deny`(차단 규칙), `hard_deny`(무조건 차단 규칙 — `allow` 예외나 `$defaults` 표시로도 덮어쓸 수 없음, v2.1.136)를 담으며, 모두 문장으로 된 문자열 배열입니다. `classifyAllShell`(boolean, 기본 `false`)도 쓸 수 있습니다: `true`이면 임의 코드 실행 패턴만이 아니라 모든 Bash/PowerShell 명령을 자동 모드 분류기로 검사해, 분류기 호출이 늘어나는 대신 더 엄격하게 확인합니다 (v2.1.193). 저장소를 통한 끼워 넣기를 막기 위해 **공유 프로젝트 설정**(`.claude/settings.json`) **이나 로컬 설정**(`.claude/settings.local.json`) **에서는 읽지 않습니다**(v2.1.207에서 로컬 설정 범위 제거). 사용자 설정과 관리형 설정에서만 쓸 수 있으니 `~/.claude/settings.json`에 설정하세요. `allow`나 `soft_deny`를 설정하면 배열에 `"$defaults"`라는 문자열을 그대로 넣지 않는 한 해당 부분의 기본 목록 전체가 **바뀝니다** — 이 표시를 넣으면 그 위치에 기본 내장 규칙을 물려받아 직접 추가한 항목이 그 옆에 더해집니다 (v2.1.118). 맞춤 설정하기 전에 `claude auto-mode defaults`를 실행해 기본 규칙을 확인하세요 |
| `disableAutoMode` | string | `"disable"`로 설정하면 [자동 모드](https://code.claude.com/docs/en/permission-modes#eliminate-prompts-with-auto-mode)를 켜지 못하게 막습니다. `Shift+Tab` 전환 순서에서 `auto`를 빼고, 시작할 때 `--permission-mode auto`를 거부합니다. 어느 설정 단계에서나 설정할 수 있지만, 사용자가 덮어쓸 수 없는 관리형 설정에서 가장 유용합니다 |
| `useAutoModeDuringPlan` | boolean | 자동 모드를 쓸 수 있을 때 계획 모드가 자동 모드 방식을 따를지 정합니다. 기본값: `true`. 공유 프로젝트 설정(`.claude/settings.json`)에서는 읽지 않습니다. `/config`에서는 "Use auto mode during plan"으로 표시됩니다 |

### 권한 모드

| 모드 | 동작 |
|------|----------|
| `"default"` | 확인 창을 띄우는 일반적인 권한 검사 |
| `"manual"` | v2.1.200에서 도입된 `"default"`의 별칭으로, 똑같이 확인 창을 띄우는 일반 권한 검사입니다. CLI, VS Code, JetBrains 화면에서 이름을 더 알기 쉽게 바꾼 것입니다. `"default"`를 쓸 수 있는 곳이면 어디서나 쓸 수 있습니다 |
| `"acceptEdits"` | 작업 폴더나 `additionalDirectories` 안의 경로에 대해 파일 수정 **및 자주 쓰는 파일 시스템 명령**(`mkdir`, `touch`, `mv`, `cp` 등)을 자동으로 허용합니다. **v2.1.160:** 코드 실행 권한을 주는 빌드 도구 설정 파일(`.npmrc`, `.yarnrc*`, `bunfig.toml`, `.bazelrc`, `.pre-commit-config.yaml`, `.devcontainer/` 등)을 쓰기 전, 그리고 셸 시작 파일(`.zshenv`, `.zlogin`, `.bash_login`)과 `~/.config/git/`에 쓰기 전에는 항상 확인을 받습니다 |
| `"dontAsk"` | `/permissions`나 `permissions.allow` 규칙으로 미리 허용하지 않은 도구는 자동으로 거부합니다. MCP 서버 매니페스트에 `requiresUserInteraction`으로 표시된 도구와 조직이 확인 필요로 지정한 커넥터 도구는 직접 허용했더라도 **거부됩니다** |
| `"bypassPermissions"` | 모든 권한 검사를 건너뜁니다(위험). 경로 기반 확인 창이 모두 생략되어 `.git`, `.config/git`, `.claude`, `.vscode`, `.idea`, `.husky`, `.cargo`, `.devcontainer`, `.yarn`, `.mvn`에 쓸 때도 더 이상 묻지 않습니다(**v2.1.121**에서 `.claude/commands/`, `.claude/agents/`, `.claude/skills/`, `.claude/worktrees/`가 제외되었고, **v2.1.126**에서 남은 경로 기반 확인 창이 모두 제거됨). 다음 세 가지는 여전히 항상 확인을 받습니다: (1) 파일 시스템 루트나 홈 폴더를 지우는 명령(`rm -rf /`, `rm -rf ~`, 그리고 `$(...)`, 백틱 치환, `<(...)` 프로세스 치환을 쓰는 명령 포함), (2) MCP 서버 매니페스트에 `requiresUserInteraction`으로 표시된 도구, (3) 조직이 확인 필요로 지정한 커넥터 도구. 직접 넣은 `permissions.ask` 규칙도 여전히 확인을 받습니다 — 건너뛰는 것은 기본 내장 권한 검사뿐입니다 |
| `"auto"` | 작업이 요청 내용과 맞는지 백그라운드에서 안전 검사를 하면서 도구 호출을 자동으로 승인합니다. 연구 미리보기 기능입니다. 분류기가 읽기 전용 작업과 파일 수정은 자동 승인하고, 나머지는 모두 안전 검사를 거칩니다. 연속 3번 또는 총 20번 차단되면 다시 확인 창 방식으로 돌아갑니다. v2.1.111부터 기본 `Shift+Tab` 권한 모드 전환 순서에 들어 있습니다(`--enable-auto-mode` 플래그는 v2.1.111에서 제거됨 — 이 모드로 시작하려면 `--permission-mode auto`를 쓰세요). `autoMode` 설정으로 조정합니다 |
| `"plan"` | 읽기 전용 탐색 모드입니다. v2.1.136부터는 일치하는 `Edit(...)` 허용 규칙이 있어도 파일 쓰기가 막힙니다 — 읽기 전용을 보장하기 위해 계획 모드가 명시적 허용 규칙보다 우선합니다 |

### 도구 권한 작성법 <a id="tool-permission-syntax"></a>

| 도구 | 작성법 | 예시 |
|------|--------|----------|
| `Bash` | `Bash(command pattern)` | `Bash(npm run *)`, `Bash(* install)`, `Bash(git * main)` |
| `PowerShell` | `PowerShell(cmd *)` | `PowerShell(Get-ChildItem *)`, `PowerShell(git commit *)` — Bash와 같은 형태입니다. 자주 쓰는 별칭은 표준 이름으로 바뀌고(`gci`/`ls`/`dir` → `Get-ChildItem`), PowerShell 구문을 분석하므로 `|`/`;`/`&&`/`||`로 이어진 명령의 각 부분이 모두 일치해야 합니다 |
| `Read` | `Read(path pattern)` | `Read(.env)`, `Read(./secrets/**)` |
| `Edit` | `Edit(path pattern)` | `Edit(src/**)`, `Edit(*.ts)` |
| `Write` | `Write(path pattern)` | `Write(*.md)`, `Write(./docs/**)` — **`deny`와 `ask` 규칙에서만 유효**합니다. `allow` 규칙에 넣어도 읽을 때 오류는 나지 않지만 실제로는 전혀 확인되지 않습니다(아래 참고) |
| `NotebookEdit` | `NotebookEdit(pattern)` | `NotebookEdit(*)` — **`deny`와 `ask` 규칙에서만 유효**합니다. `allow` 규칙에 넣어도 읽을 때 오류는 나지 않지만 실제로는 전혀 확인되지 않습니다(아래 참고) |
| `WebFetch` | `WebFetch(domain:pattern)` | `WebFetch(domain:example.com)` |
| `WebSearch` | `WebSearch` | 전체 웹 검색 |
| `Task` | `Task(agent-name)` | `Task(Explore)`, `Task(my-agent)` — `Agent`의 예전 별칭입니다. 새 설정에는 `Agent(name)`을 쓰세요 |
| `Agent` | `Agent(name)` | `Agent(researcher)`, `Agent(*)` — 하위 에이전트 실행에 대한 권한 |
| `Skill` | `Skill(skill-name)` 또는 `Skill(prefix *)` | `Skill(weather-fetcher)`, `Skill(weather *)`는 `weather-fetcher`/`weather-svg-creator`와 일치 (v2.1.139) *(공식 권한 문서에 없음 — 확인되지 않음)* |
| `MCP` | `mcp__server__tool` | `mcp__memory__*`, `mcp__github__*` — 공식 문서에는 밑줄 두 개 형태만 나옵니다. `MCP(server:tool)` 줄임 형태 *(공식 권한 문서에 없음 — 확인되지 않음)* |
| `Tool` | `Tool(param:value)` | `Agent(model:opus)`, `Agent(isolation:worktree)`, `Bash(run_in_background:true)` — 도구의 입력값에 대해 **deny와 ask 규칙**을 맞춰 봅니다. 값 자리에 `*` 와일드카드를 쓸 수 있습니다. **allow 규칙은 이 작성법을 쓰지 않습니다** — 입력값 하나를 허용한다고 전체 안전이 보장되지는 않으므로, allow 규칙은 계속 각 도구 고유의 작성법을 씁니다. 도구의 주요 내용 항목(예: `Bash(command:rm *)`)에 맞추는 것도 금지되며, 시작할 때 경고가 뜹니다 (v2.1.178) |
| `Cd` | `Cd(path pattern)` | `Cd(/home/*)`, `Cd(~/projects/*)` — `/cd` 명령으로 이동할 수 있는 폴더를 제어합니다. **허용 목록 모드:** `Cd` 허용 규칙을 *하나라도* 넣으면 `/cd`가 허용 목록 모드로 바뀌어, 명시적으로 허용하지 않은 경로는 모두 거부됩니다. 인수 없는 `Cd` 거부 규칙은 `/cd`를 완전히 끕니다. **와일드카드 의미가 Read/Edit와 다릅니다:** `*`는 경로의 한 단계만, `**`는 여러 단계를 넘나듭니다. 끝에 붙은 `/**`는 지정한 루트 폴더 자체와도 일치합니다. 이 규칙은 gitignore 방식의 일치를 따르지 않습니다 |

> **v2.1.210:** **allow** 규칙의 `Write(path)`, `NotebookEdit(path)`, `Glob(path)`는 읽을 때 오류는 나지 않지만 **전혀 확인되지 않습니다** — Claude Code의 허용 규칙 판단은 `Edit(path)`와 `Read(path)`만 확인합니다. 시작할 때 이런 항목에 경고를 띄우고 올바른 대안을 알려 줍니다. **deny**와 **ask** 규칙에서는 `Write(path)`, `NotebookEdit(path)`, `Glob(path)`가 계속 예상대로 동작합니다.

**판단 순서:** 규칙은 deny 규칙 먼저, 그다음 ask, 그다음 allow 순서로 판단합니다. 처음 일치하는 규칙이 적용됩니다.

**거부 규칙 글로브 패턴 (v2.1.166):** `deny` 규칙에서 도구 이름 자리에 `"*"`를 쓰면 모든 도구와 일치합니다 — 전체 거부와 같습니다. 예를 들어 deny 배열에 `"*"`를 넣으면 모든 도구 호출이 막힙니다. 이렇게 접근을 완전히 잠근 뒤 특정 allow/ask 예외만 열어 줄 수 있습니다.

**허용 규칙 글로브 제한:** `allow` 규칙에서는 도구 이름 글로브를 **`mcp__<server>__` 접두어를 그대로 쓴 뒤에만** 쓸 수 있습니다 — 서버 부분에는 글로브를 쓸 수 없습니다. `"*"`, `"B*"`, `"mcp__*"`처럼 고정된 접두어가 없는 허용 글로브는 **시작할 때 경고와 함께 건너뛰어지며** 아무것도 자동 승인하지 않습니다. 예를 들어 `"allow": ["mcp__github__*"]`는 동작하지만 `"allow": ["mcp__*"]`는 동작하지 않습니다. 허용 목록 방식으로 쓰려면 `"deny": ["*"]`와 구체적인 allow 규칙을 함께 쓰세요.

**Read/Edit 경로 패턴:** `Read`, `Edit`, `Write`의 권한 규칙은 gitignore 방식 패턴을 지원하며, 접두어는 네 종류입니다:

| 접두어 | 의미 | 예시 |
|--------|---------|---------|
| `//` | 파일 시스템 루트부터의 절대 경로 | `Read(//Users/alice/file)` |
| `~/` | 홈 폴더 기준 | `Read(~/.zshrc)` |
| `/` | 프로젝트 루트 기준 | `Edit(/src/**)` |
| `./` 또는 없음 | 상대 경로(현재 폴더 기준) | `Read(.env)`, `Read(*.ts)` |

**심볼릭 링크 처리:** 권한 규칙은 심볼릭 링크 경로와 실제 대상 경로를 모두 확인합니다. **허용** 규칙은 링크와 대상이 *둘 다* 일치할 때만 적용됩니다 — 허용된 폴더 안에 있지만 바깥을 가리키는 링크는 여전히 확인을 받습니다. **거부** 규칙은 링크나 대상 중 *하나라도* 일치하면 적용됩니다 — 거부된 파일을 가리키는 링크도 거부됩니다.

**Bash 와일드카드 참고 사항:**
- `*`는 **어느 위치에나** 올 수 있습니다: 앞(`Bash(* install)`), 뒤(`Bash(npm *)`), 가운데(`Bash(git * main)`)
- **단어 경계:** `Bash(ls *)`(`*` 앞에 공백)는 `ls -la`와는 일치하지만 `lsof`와는 일치하지 않습니다. `Bash(ls*)`(공백 없음)는 둘 다 일치합니다
- `Bash(*)`는 `Bash`와 같게 취급됩니다(모든 bash 명령과 일치)
- 권한 규칙은 출력 리디렉션을 지원합니다: `Bash(python:*)`는 `python script.py > output.txt`와 일치합니다
- `:*` 접미어 작성법(예: `Bash(npm:*)`)은 끝 와일드카드를 쓰는 또 다른 방법입니다 — **더 이상 안 쓰는 방식이 아니지만** 끝에 있을 때만 인식됩니다(예: `Bash(git:* push)`는 콜론을 글자 그대로 취급). 권한 확인 창은 공백 형태로 기록합니다
- **복합 명령:** 셸 연산자(`&&`, `||`, `;`, `|`, `|&`, `&`, 줄바꿈)는 명령을 나누며, 나뉜 각 명령이 따로 일치해야 합니다 — `Bash(safe-cmd *)`는 `safe-cmd && other-cmd`를 허용하지 **않습니다**
- **프로세스 래퍼:** `timeout`, `time`, `nice`, `nohup`, `stdbuf`는 비교 전에 제거됩니다(그래서 `Bash(npm test *)`는 `timeout 30 npm test`와도 일치). 옵션 없는 `xargs`도 제거됩니다. 실행 래퍼인 `watch`, `setsid`, `ionice`, `flock`, 그리고 `-exec`/`-delete`를 쓴 `find`는 항상 확인을 받으며 접두어 규칙으로 승인할 수 없습니다

**예시:**
```json
{
  "permissions": {
    "allow": [
      "Edit(*)",
      "Bash(npm run *)",
      "Bash(git *)",
      "WebFetch(domain:*)",
      "mcp__memory__*"
    ],
    "ask": [
      "Bash(rm *)",
      "Bash(git push *)"
    ],
    "deny": [
      "Read(.env)",
      "Read(./secrets/**)",
      "Bash(curl *)"
    ],
    "additionalDirectories": ["../shared-libs/"]
  }
}
```

---

## 훅(Hooks) <a id="hooks"></a>

훅 설정(이벤트, 속성, 매처, 종료 코드, 환경 변수, HTTP 훅)은 별도의 저장소에서 관리합니다:

> **[claude-code-hooks](https://github.com/shanraisshan/claude-code-hooks)** — 소리 알림 시스템, 33가지 훅 이벤트 전체(`PostToolBatch`, `PostToolUseFailure`, `UserPromptExpansion`, `StopFailure`, `CwdChanged`, `DirectoryAdded`, `FileChanged`, `WorktreeCreate`, `WorktreeRemove`, `PostCompact`, `Elicitation`, `ElicitationResult`, `InstructionsLoaded`, `MessageDisplay`, `PermissionDenied`, `TaskCreated` 등 포함), HTTP 훅, `mcp_tool` 처리기 유형, `onFailure: "block"` 옵션(v2.1.295+), 매처 패턴, 종료 코드, 환경 변수를 모두 담은 훅 참고 자료입니다.

훅 관련 설정 항목(`hooks`, `disableAllHooks`(사용자 지정 상태 표시줄도 함께 끔), `allowManagedHooksOnly`, `allowedHttpHookUrls`, `httpHookAllowedEnvVars`)은 그곳에 설명되어 있습니다.

공식 훅 참고 자료는 [Claude Code 훅 문서](https://code.claude.com/docs/en/hooks)를 보세요.

---

## MCP 서버 <a id="mcp-servers"></a>

기능을 넓히기 위해 Model Context Protocol(MCP) 서버를 설정합니다.

> **OAuth (v2.1.111):** OAuth로 인증하는 MCP 서버는 보호된 리소스 정보를 찾을 때 [RFC 9728](https://datatracker.ietf.org/doc/rfc9728/)을 따릅니다. 표준을 지키는 서버는 `/.well-known/oauth-protected-resource` 아래에 인증 주소를 공개하며, Claude Code가 OAuth 과정을 자동으로 마칩니다 — 표준을 따르는 서버라면 `apiKeyHelper`나 `headersHelper` 스크립트를 따로 만들 필요가 없습니다.

> **예약된 서버 이름 (v2.1.128+):** `workspace`, `Claude Browser`, `Claude Preview`는 예약된 MCP 서버 이름입니다. 사용자가 이 이름으로 정의한 서버는 불러올 때 건너뛰고 세션 로그에 경고를 남깁니다. 이름이 겹치지 않도록 기존에 이 이름을 쓰던 서버는 이름을 바꾸세요.

> **`.mcp.json` 즉시 다시 읽기 (v2.1.139):** 이제 `/mcp`의 다시 연결(Reconnect) 기능이 다시 연결하기 전에 디스크에서 `.mcp.json`을 새로 읽으므로, 서버를 추가하거나 고쳐도 세션을 다시 시작할 필요가 없습니다. 또한 Claude Code는 stdio로 실행하는 MCP 서버 환경에 `CLAUDE_PROJECT_DIR`를 넣어 주어(v2.1.139), 서버가 프로젝트 루트 기준으로 경로를 찾을 수 있습니다.

> **서버별 제한 시간 최솟값 (v2.1.162):** 서버별 `timeout` 값이 1000ms보다 작으면 무시되고 전체 기본값인 `MCP_TOOL_TIMEOUT`이 대신 적용됩니다. 1000ms 이상의 값은 전과 같이 적용됩니다.

### MCP 설정

| 항목 | 유형 | 범위 | 설명 |
|-----|------|-------|-------------|
| `enableAllProjectMcpServers` | boolean | 모두 | `.mcp.json`의 모든 서버를 자동으로 승인합니다. **보안 참고 (v2.1.196):** `.mcp.json` 서버가 더 이상 스스로 승인되지 않습니다 — 이제 `enableAllProjectMcpServers: true`나 `enabledMcpjsonServers`로 직접 허용해야 합니다 |
| `enabledMcpjsonServers` | array | 모두 | 허용할 서버 이름 목록 |
| `disabledMcpjsonServers` | array | 모두 | 차단할 서버 이름 목록 |
| `allowedMcpServers` | array | 모두 | 이름/명령/URL로 맞춰 보는 허용 목록. 여러 설정 파일의 항목이 합쳐집니다 |
| `deniedMcpServers` | array | 모두 | 맞춰 보는 차단 목록. 여러 설정 파일의 항목이 합쳐집니다. **v2.1.318:** 이제 URL 기반 항목은 사용자가 추가한 서버뿐 아니라 클라우드 세션과 자체 운영 러너에서 Anthropic이 제공하는 서버와 커넥터 중 일치하는 것도 차단합니다 |
| `allowManagedMcpServersOnly` | boolean | 관리형 전용 | 관리형 허용 목록에 명시된 MCP 서버만 허용합니다 |
| `channelsEnabled` | boolean | 관리형 전용 | Team 및 Enterprise 사용자에게 [채널](https://code.claude.com/docs/en/channels)을 허용합니다. 설정하지 않거나 `false`이면 `--channels` 플래그와 상관없이 채널 메시지 전달이 막힙니다 |
| `allowedChannelPlugins` | array | 관리형 전용 | 메시지를 보낼 수 있는 채널 플러그인의 허용 목록입니다. 설정하면 Anthropic 기본 허용 목록을 대신합니다. 정의하지 않으면 기본값을 쓰고, 빈 배열이면 모든 채널 플러그인을 막습니다. `channelsEnabled: true`가 필요합니다. 각 항목은 `marketplace`와 `plugin` 항목을 가진 객체입니다 (v2.1.84) |
| `managedMcpServers` | object | 관리형 전용 | 관리자가 배포하는 MCP 서버 정의로, 사용자와 프로젝트의 `.mcp.json` 항목을 포함한 다른 모든 범위보다 우선합니다. `mcpServers`와 같은 형태입니다. 이 항목이 있으면 관리형 MCP 서버는 조건 없이 불러오며 사용자가 끌 수 없습니다. v2.1.259 이상 필요 |
| `allowAllClaudeAiMcps` | boolean | 관리형 전용 | `managed-mcp.json`과 함께 claude.ai 클라우드 MCP 커넥터도 불러옵니다. 켜면 관리자가 배포한 관리형 MCP 서버에 더해 claude.ai에서 제공하는 MCP 커넥터도 쓸 수 있습니다 |
| `disableClaudeAiConnectors` | boolean | 모두 | claude.ai MCP 커넥터를 자동으로 가져오지 않습니다. `true`이면 claude.ai 클라우드 커넥터를 불러오지 않습니다. **제한적인 값 예외:** `true`는 프로젝트 설정을 포함한 어느 범위에서든, 관리형 설정이 `false`여도 적용됩니다 — 우선순위가 낮은 범위에서 끌 수는 있지만 켤 수는 없습니다 (v2.1.182) |
| `allowClaudeInChromeWithManagedMcp` | boolean | `false` | **(관리형, 기기 출처 전용)** Chrome의 Claude가 관리형 MCP 서버에 접근하도록 허용합니다. `true`이면 Chrome 기반 Claude가 `managedMcpServers`에 있는 관리자 배포 MCP 서버에 접근할 수 있습니다. v2.1.282 이상 필요 |
| `allowedProviders` | array | 관리형 전용 | 사용할 수 있는 API 제공자(Anthropic, Bedrock, Vertex, Foundry)를 제한합니다. 각 항목은 제공자 식별자입니다. 설정하면 목록에 없는 제공자로는 Claude Code가 세션을 시작하지 않습니다. v2.1.285 이상 필요. 제공자를 강제하려면 `forceLoginMethod`와 함께 쓰세요 |

### MCP 서버 맞춰 보기 (관리형 설정)

```json
{
  "allowedMcpServers": [
    { "serverName": "github" },
    { "serverCommand": ["npx", "-y", "@modelcontextprotocol/server-filesystem"] },
    { "serverUrl": "https://mcp.company.com/*" }
  ],
  "deniedMcpServers": [
    { "serverName": "dangerous-server" }
  ]
}
```

> **`${VAR}` 값 채우기 (v2.1.219):** `allowedMcpServers`와 `deniedMcpServers` 항목에 `${VAR}` 자리 표시자를 쓸 수 있습니다. Claude Code가 불러올 때 시작 환경과 관리형 설정의 `env` 블록에서 값을 찾아 채웁니다. 관리형 설정에 직접 적지 않고 환경마다 다른 서버 이름이나 URL을 가리킬 때 쓰세요(예: `{ "serverUrl": "https://${MCP_HOST}/*" }`).

### 서버별 도구 불러오기 (`alwaysLoad`, v2.1.121)

기본적으로 MCP 도구 정의는 미뤄서 불러옵니다(필요할 때 도구 검색으로 맥락에 불러옴). `.mcp.json`(또는 직접 적은 `mcpServers`)의 개별 MCP 서버 항목에 `alwaysLoad: true`를 넣으면 그 서버는 미루지 않습니다 — `ENABLE_TOOL_SEARCH`와 상관없이 세션이 시작될 때 그 서버의 모든 도구를 처음부터 불러옵니다. 모든 서버 유형에서 쓸 수 있으며 Claude Code v2.1.121 이상이 필요합니다. 매 턴 꼭 필요한 소수의 도구에만 쓰세요 — 처음부터 불러오는 도구는 대화에 쓸 수 있는 맥락을 그만큼 차지합니다.

```json
{
  "mcpServers": {
    "always-on-server": {
      "type": "http",
      "url": "https://mcp.example.com",
      "alwaysLoad": true
    }
  }
}
```

MCP 서버는 도구의 `_meta` 객체에 `"anthropic/alwaysLoad": true`를 넣어 개별 도구만 항상 불러오게 표시할 수도 있습니다 — 서버의 도구 중 일부만 미루지 않아야 할 때 유용합니다.

**예시:**
```json
{
  "enableAllProjectMcpServers": true,
  "enabledMcpjsonServers": ["memory", "github", "filesystem"],
  "disabledMcpjsonServers": ["experimental-server"]
}
```

---

## 샌드박스 <a id="sandbox"></a>

보안을 위해 bash 명령을 샌드박스(격리된 공간)에서 실행하도록 설정합니다.

### 샌드박스 설정

| 항목 | 유형 | 기본값 | 설명 |
|-----|------|---------|-------------|
| `sandbox.enabled` | boolean | `false` | bash 샌드박스를 켭니다 |
| `sandbox.failIfUnavailable` | boolean | `false` | 샌드박스가 켜져 있는데 시작할 수 없으면, 샌드박스 없이 실행하지 않고 오류와 함께 종료합니다. 엄격한 샌드박스를 요구하는 기업 정책에 유용합니다 (v2.1.83) |
| `sandbox.autoAllowBashIfSandboxed` | boolean | `true` | 샌드박스 안에서는 bash를 자동 승인합니다. v2.1.139부터 셸 확장 형태(`$VAR`, `$(cmd)`)를 제대로 인식하므로, 샌드박스 자동 승인이 켜져 있으면 변수 치환이 들어간 명령도 더 이상 확인 창으로 넘어가지 않습니다 |
| `sandbox.excludedCommands` | array | `[]` | 샌드박스 밖에서 실행할 명령 |
| `sandbox.allowUnsandboxedCommands` | boolean | `true` | `dangerouslyDisableSandbox`를 허용합니다. `false`로 설정하면 이 비상 탈출구가 완전히 막혀서 모든 명령이 샌드박스 안에서 실행되어야 합니다(또는 `excludedCommands`에 들어 있어야 함). 엄격한 샌드박스를 요구하는 기업 정책에 유용합니다 |
| `sandbox.filesystem.disabled` | boolean | `false` | 네트워크 외부 통신 제어는 유지하면서 파일 시스템 격리만 건너뜁니다. `true`이면 샌드박스가 파일 접근은 제한하지 않지만 외부 통신은 계속 `sandbox.network.allowedDomains`로 제한됩니다. **사용자 설정, 관리형 설정, `--settings`에서만 인정** — `.claude/settings.json`과 `.claude/settings.local.json`에서는 무시됩니다 (v2.1.216) |
| `sandbox.ignoreViolations` | object | `{}` | 명령 패턴별 경로 배열 목록 — 위반 경고를 숨깁니다 *(JSON 스키마에는 있지만 공식 설정 페이지에는 없음)* |
| `sandbox.enableWeakerNestedSandbox` | boolean | `false` | **(Linux 및 WSL2 전용)** 권한 없는 Docker 환경을 위해 약한 샌드박스를 켭니다(보안이 낮아짐) |
| `sandbox.allowNestedUserNamespaces` | boolean | - | **(Linux 및 WSL2 전용, 사용자 또는 관리형 범위)** 샌드박스가 중첩된 사용자 네임스페이스를 만들 수 있게 합니다. 내부적으로 권한 없는 네임스페이스를 쓰는 도구에 필요합니다. **경고:** 켜면 샌드박스 격리가 약해집니다. 범위: 사용자 또는 관리형 설정만 (v2.1.305+) |
| `sandbox.network.allowUnixSockets` | array | `[]` | **(macOS 전용)** 샌드박스에서 접근할 수 있는 특정 Unix 소켓 경로입니다. Linux와 WSL2에서는 seccomp 필터가 소켓 경로를 확인할 수 없어 무시되니, 대신 `allowAllUnixSockets`를 쓰세요 |
| `sandbox.network.allowAllUnixSockets` | boolean | `false` | 모든 Unix 소켓을 허용합니다(`allowUnixSockets`보다 우선). Linux와 WSL2에서는 `socket(AF_UNIX, ...)` 호출을 막는 seccomp 필터를 건너뛰기 때문에, 이것이 Unix 소켓을 허용하는 유일한 방법입니다 |
| `sandbox.network.allowLocalBinding` | boolean | `false` | localhost 포트에 연결 대기(bind)를 허용합니다 (macOS) |
| `sandbox.network.allowedDomains` | array | `[]` | 샌드박스의 네트워크 도메인 허용 목록 |
| `sandbox.network.strictAllowlist` | boolean | `false` | `true`이면 `allowedDomains`에 **없는** 호스트로의 네트워크 접근을 사용자에게 묻지 않고 모두 거부합니다. 기본적으로는 목록에 없는 호스트에 대해 권한을 묻지만, 이 설정을 켜면 허용 목록이 확실한 차단벽이 됩니다. 실제 허용 목록에는 `WebFetch(domain:...)` 허용 규칙도 포함됩니다. 샌드박스 안의 bash 명령에서 나가는 연결에만 적용되며, Claude Code 자체의 API 호출과 WebFetch 호출은 영향을 받지 않습니다. **사용자 설정, 관리형 설정, `--settings`에서만 인정** — `.claude/settings.json`과 `.claude/settings.local.json`에서는 무시됩니다 (v2.1.219) |
| `sandbox.network.deniedDomains` | array | `[]` | bash 샌드박스의 네트워크 도메인 차단 목록입니다. `allowedDomains`의 와일드카드보다 우선합니다. 글로브 패턴을 지원합니다(예: `"*.example.com"`) (v2.1.113) |
| `sandbox.network.httpProxyPort` | number | - | HTTP 프록시 포트 1-65535 (사용자 지정 프록시) |
| `sandbox.network.socksProxyPort` | number | - | SOCKS5 프록시 포트 1-65535 (사용자 지정 프록시) |
| `sandbox.network.allowManagedDomainsOnly` | boolean | `false` | 관리형 허용 목록에 있는 도메인만 허용합니다 (관리형 설정) |
| `sandbox.network.allowMachLookup` | array | `[]` | (macOS 전용) 샌드박스가 찾아볼 수 있는 추가 XPC/Mach 서비스 이름입니다. 접두어 일치를 위해 끝에 `*` 하나를 쓸 수 있습니다. iOS 시뮬레이터나 Playwright처럼 XPC로 통신하는 도구에 필요합니다. 예: `["com.apple.coresimulator.*"]` |
| `sandbox.filesystem.allowWrite` | array | `[]` | 샌드박스 안의 명령이 추가로 쓸 수 있는 경로입니다. 배열은 모든 설정 범위에서 합쳐집니다. `Edit(...)` 허용 권한 규칙의 경로와도 합쳐집니다. 접두어: `/`(절대 경로), `~/`(홈), `./` 또는 없음(프로젝트 설정에서는 프로젝트 기준, 사용자 설정에서는 `~/.claude` 기준). 절대 경로를 뜻하는 예전 `//` 접두어도 여전히 동작합니다. **참고:** 이는 절대 경로에 `//`, 프로젝트 기준에 `/`를 쓰는 [Read/Edit 권한 규칙](#tool-permission-syntax)과 다릅니다 |
| `sandbox.filesystem.denyWrite` | array | `[]` | 샌드박스 안의 명령이 쓸 수 없는 경로입니다. 배열은 모든 설정 범위에서 합쳐집니다. `Edit(...)` 거부 권한 규칙의 경로와도 합쳐집니다. 경로 접두어 규칙은 `allowWrite`와 같습니다 |
| `sandbox.filesystem.denyRead` | array | `[]` | 샌드박스 안의 명령이 읽을 수 없는 경로입니다. 배열은 모든 설정 범위에서 합쳐집니다. `Read(...)` 거부 권한 규칙의 경로와도 합쳐집니다. 경로 접두어 규칙은 `allowWrite`와 같습니다 |
| `sandbox.filesystem.allowRead` | array | `[]` | `denyRead` 영역 안에서 다시 읽기를 허용할 경로입니다. 일치하는 `denyRead` 글로브 항목보다 우선하지만, 정확한 경로로 적은 `denyRead` 규칙은 여전히 정확히 일치하는 경로를 막습니다 — `allowRead`가 모든 `denyRead` 패턴을 이기는 것은 아닙니다. 배열은 모든 설정 범위에서 합쳐집니다. 경로 접두어 규칙은 `allowWrite`와 같습니다 |
| `sandbox.filesystem.allowManagedReadPathsOnly` | boolean | `false` | **(관리형 전용)** 관리형 설정의 `allowRead` 경로만 인정합니다. 사용자, 프로젝트, 로컬 설정의 `allowRead` 항목은 무시됩니다 |
| `sandbox.enableWeakerNetworkIsolation` | boolean | `false` | (macOS 전용) 시스템 TLS 신뢰 저장소(`com.apple.trustd.agent`) 접근을 허용합니다. 보안이 낮아집니다 |
| `sandbox.bwrapPath` | string | - | **(관리형 전용, Linux/WSL2)** bubblewrap(`bwrap`) 프로그램의 절대 경로입니다. 자동 `PATH` 탐지보다 우선합니다. 사용자·프로젝트 설정이 아닌 관리형 설정에서만 인정됩니다. 예: `/opt/admin/bwrap` (v2.1.133) |
| `sandbox.socatPath` | string | - | **(관리형 전용, Linux/WSL2)** 샌드박스 네트워크 프록시에 쓰는 `socat` 프로그램의 절대 경로입니다. 자동 `PATH` 탐지보다 우선합니다. 관리형 설정에서만 인정됩니다. 예: `/opt/admin/socat` (v2.1.133) |
| `sandbox.allowAppleEvents` | boolean | `false` | **(macOS 전용)** 샌드박스 안의 명령이 Apple Events를 보낼 수 있게 허용합니다. `open`, `osascript`, 또는 Apple Events 통신에 의존하는 브라우저 인증 과정을 쓰는 도구에 필요합니다. **경고:** 켜면 코드 실행 격리가 사라집니다 — Apple Events로 다른 앱에서 코드를 실행할 수 있기 때문입니다 (v2.1.181) |
| `sandbox.credentials` | object | — | 샌드박스 안의 하위 프로세스 환경에서 어떤 인증 정보 파일과 환경 변수를 막을지 세밀하게 정합니다. 두 배열을 가진 객체입니다: `files`(인증 정보 파일 항목 배열 — 아래 하위 항목 참고)와 `envVars`(`{name: string, mode: string, injectHosts?: string[]}` 항목 배열 — `mode`는 `"deny"`(기본, 변수를 제거) 또는 `"mask"`(자리 표시 값으로 바꿈, 사용자 설정/관리형/`--settings`에서만 인정; 같은 변수에 두 모드가 모두 있으면 `deny`가 우선)이고, `injectHosts`는 목록의 호스트에만 실제 값을 선택적으로 보여 줌). 잘못된 항목은 경고와 함께 빠지고 올바른 항목만 적용됩니다. (v2.1.187; 항목별 객체 형태는 v2.1.191부터; 항목별 `mode`와 `injectHosts`는 v2.1.199부터) |
| `sandbox.credentials.files[].path` | string | — | 보호할 인증 정보 파일의 절대 경로 또는 `~/`로 시작하는 경로 |
| `sandbox.credentials.files[].mode` | string | `"deny"` | `"deny"`는 샌드박스에서 이 파일을 읽지 못하게 막고, `"mask"`는 읽기를 가로채 자리 표시 값으로 바꿔서 명령은 실행되지만 실제 인증 정보를 빼낼 수는 없게 합니다. **`mask` 모드는 사용자 설정, 관리형 설정, `--settings`에서만 인정** (deny는 v2.1.187; mask는 v2.1.221) |
| `sandbox.credentials.files[].extract` | string | — | 가릴 인증 정보 값을 파일에서 찾기 위한, 캡처 그룹이 하나인 정규식입니다. `mode`가 `"mask"`이고 파일이 잘 알려진 형식이 아닐 때 필요합니다. 예: `"oauth_token:\\s*(\\S+)"` (v2.1.221) |
| `sandbox.credentials.files[].injectHosts` | array | — | `mode`가 `"mask"`여도 TLS 종단 프록시를 통해 실제 인증 정보 값을 받을 호스트 이름입니다. `sandbox.network.tlsTerminate`가 설정되어 있어야 합니다 (v2.1.199) |
| `sandbox.credentials.files[].onExtractNoMatch` | string | `"warn"` | `extract` 정규식이 아무것도 찾지 못했을 때의 동작: `"warn"`(경고를 남기고 읽기 허용), `"deny"`(읽기 차단), `"error"`(샌드박스 명령 중단) (v2.1.221) |
| `sandbox.credentials.files[].maskDuplicates` | boolean | `false` | `true`이면 같은 샌드박스 명령 중에 읽는 다른 파일과 환경 변수에 나타나는 같은 인증 정보 값도 가립니다 (v2.1.221) |
| `sandbox.credentials.files[].decode` | string | - | 인증 정보를 꺼낼 때의 해독 방식입니다. `"jwt"`로 설정하면 JWT를 인식해 가립니다 — 파일을 JWT로 해독한 뒤 개별 클레임을 가립니다. 어떤 클레임을 보호할지는 `maskClaims`로 정하세요 (v2.1.224) |
| `sandbox.credentials.files[].maskClaims` | array | - | `decode`가 `"jwt"`일 때, 샌드박스 명령 출력에서 값을 가릴 JWT 클레임 이름 목록입니다. 예: `["access_token", "id_token"]` (v2.1.224) |
| `sandbox.credentials.awsPairs` | object | - | 샌드박스 명령을 위한 AWS 인증 정보 쌍 가리기입니다. AWS 액세스 키 ID와 그에 맞는 비밀 액세스 키를 한 쌍으로 묶어 가립니다. 인증 정보가 가려진 환경에서 AWS SigV4 재서명을 위한 인증 정보 쌍 항목을 담은 객체입니다. 관련 인증 정보 파일에 `mask` 모드가 필요합니다 (v2.1.224) |
| `sandbox.credentials.sigv4` | object | - | 샌드박스 HTTP 요청을 위한 AWS SigV4 재서명 설정입니다. 설정하면 TLS 종단 프록시가 인증 정보를 가린 뒤 나가는 요청에 AWS 인증 정보로 다시 서명합니다 — 샌드박스 명령이 실제 인증 정보에 직접 접근하지 않고도 인증된 AWS API를 호출할 수 있습니다. `sandbox.network.tlsTerminate`가 필요합니다 (v2.1.224) |
| `sandbox.network.tlsTerminate` | object | — | 샌드박스 bash 명령을 위한 TLS 종단 설정입니다. 설정하면 Claude Code가 샌드박스에서 나가는 HTTPS 통신의 중간자 역할을 해서 인증 정보 가리기(`sandbox.credentials`의 `mask` 모드)를 할 수 있게 합니다. `{}`로 설정하면 세션용 임시 인증 기관(CA)을 만들고, `caCertPath`와 `caKeyPath`를 설정하면 직접 준비한 CA를 씁니다. **사용자 설정, 관리형 설정, `--settings`에서만 인정** — `.claude/settings.json`과 `.claude/settings.local.json`에서는 무시됩니다. 실험 기능 (v2.1.199) |
| `sandbox.credentials.allowPlaintextInject` | boolean | `false` | `mask` 인증 정보 치환을 **암호화되지 않은 일반 HTTP 요청**에도 적용하도록 허용합니다(이 경우 상대방 신원이 확인되지 않고 인증 정보가 평문으로 전달됨). `false`(기본)이면 `injectHosts`를 통한 인증 정보 주입이 TLS 종단된 HTTPS 연결로만 제한되어, 암호화되지 않은 경로로 인증 정보가 나가지 않습니다. 평문 노출이 괜찮은 신뢰할 수 있는 로컬 환경에서만 쓰세요 (v2.1.199) |

**예시:**
```json
{
  "sandbox": {
    "enabled": true,
    "autoAllowBashIfSandboxed": true,
    "excludedCommands": ["git", "docker", "gh"],
    "allowUnsandboxedCommands": false,
    "network": {
      "allowUnixSockets": ["/var/run/docker.sock"],
      "allowLocalBinding": true
    }
  }
}
```

---

## 플러그인 <a id="plugins"></a>

Claude Code 플러그인과 마켓플레이스를 설정합니다.

### 플러그인 설정

| 항목 | 유형 | 범위 | 설명 |
|-----|------|-------|-------------|
| `enabledPlugins` | object | 모두 | 특정 플러그인을 켜거나 끕니다 |
| `extraKnownMarketplaces` | object | 모두 | 사용자 지정 플러그인 마켓플레이스를 추가합니다. 프로젝트/로컬 설정에서는 신뢰 확인을 거쳐야 합니다. 별칭: `additionalMarketplaces`. `autoUpdate` 항목을 지원합니다. 우선순위가 가장 높은 설정 파일의 항목이 통째로 쓰입니다 |
| `strictKnownMarketplaces` | array | 관리형 전용 | 허용할 마켓플레이스 출처 객체의 배열입니다. 항목과 일치하는 마켓플레이스만 허용되며, **빈 배열이면 공식 마켓플레이스를 포함해 모두 막힙니다**. 각 항목은 `hostPattern`, `pathPattern`, `skills-dir` 출처 지정입니다. 별칭: `allowedMarketplaces`. **소유자 와일드카드 항목 (v2.1.223):** `"owner/*"`로 한 조직의 모든 저장소와 일치시킬 수 있습니다 |
| `strictPluginOnlyCustomization` | boolean \| array | 관리형 전용 | 사용자와 프로젝트 출처의 스킬, 에이전트, 훅, MCP 서버를 막아서 플러그인이나 관리형 설정에서만 오게 합니다. `true`는 네 가지를 모두 잠그고, `["skills", "hooks"]` 같은 배열은 지정한 것만 잠급니다 |
| `pluginSuggestionMarketplaces` | array | 관리형 전용 | 세션 중 상황에 맞는 설치 추천으로 플러그인이 나타날 수 있는 마켓플레이스 이름의 허용 목록입니다. "이 플러그인이 필요할 수 있어요" 추천을 띄울 수 있는 마켓플레이스를 제한합니다 (v2.1.152) |
| `skippedMarketplaces` | array | 모두 | 사용자가 설치를 거절한 마켓플레이스 *(JSON 스키마에는 있지만 공식 설정 페이지에는 없음)* |
| `skippedPlugins` | array | 모두 | 사용자가 설치를 거절한 플러그인 *(JSON 스키마에는 있지만 공식 설정 페이지에는 없음)* |
| `pluginConfigs` | object | 관리형 / 사용자 / --settings | 플러그인별 MCP 서버 설정(`plugin@marketplace`를 키로 사용). v2.1.207부터 프로젝트 수준의 `.claude/settings.json`이나 `.claude/settings.local.json`에서는 더 이상 읽지 않으며, 사용자, `--settings`, 관리형 설정만 인정됩니다 |
| `blockedMarketplaces` | array | 관리형 전용 | 특정 플러그인 마켓플레이스를 막습니다. 각 항목은 출처 문자열, `hostPattern`, `pathPattern`으로 맞춰 볼 수 있습니다 — v2.1.119부터는 `hostPattern`과 `pathPattern` 검사가 내려받기가 파일 시스템에 닿기 전에 제대로 적용되므로, 차단된 마켓플레이스는 디스크에 전혀 저장되지 않습니다 |
| `pluginTrustMessage` | string | 관리형 전용 | 사용자에게 플러그인을 신뢰할지 물을 때 보여 줄 사용자 지정 메시지 |
| `disableSideloadFlags` | boolean | 관리형 전용 | `--plugin-dir`, `--plugin-url`, `--agents`, `--mcp-config` 시작 플래그를 거부합니다. `true`이면 사용자가 실행할 때 사이드로드 플래그를 넣어 `strictKnownMarketplaces`를 우회할 수 없습니다. 관리 환경에서 플러그인을 마켓플레이스로만 배포하도록 강제할 때 쓰세요 (v2.1.193) |
| `disableCommandPluginSources` | boolean | 관리형 전용 | `command` 유형의 마켓플레이스 출처(로컬 명령으로 플러그인 폴더를 그때그때 찾는 방식)를 막습니다. `true`이면 플러그인 설정에 `command` 유형 출처 항목이 있어도 무시됩니다. 관리 환경에서 명령 출처를 쓰는 플러그인이 불러와지지 않게 할 때 쓰세요 (v2.1.229+) |
| `prependPlugins` | array | 관리형 (관리형 단계가 없으면 사용자) | 사용자 설정과 상관없이 플러그인 목록 맨 앞에 넣을 플러그인. Claude Mods와 함께 도입됨 (~v2.1.287) |
| `appendPlugins` | array | 관리형 (관리형 단계가 없으면 사용자) | 사용자 플러그인 뒤, 플러그인 목록 맨 끝에 넣을 플러그인. Claude Mods와 함께 도입됨 (~v2.1.287) |

**마켓플레이스 출처 유형:** `github`, `git`, `directory`, `settings`, `url`, `npm`, `file`, `archive`, `command`. 별도로 마켓플레이스 저장소를 운영하지 않고 몇 개의 플러그인을 설정 안에 바로 적으려면 `source: 'settings'`를 쓰세요. SHA-256으로 고정한 zip 기반 플러그인 설치에는 `source: 'archive'`를 쓰세요 (v2.1.224). 플러그인 폴더를 그때그때 찾으려면 `source: 'command'`를 쓰세요 — 로컬 명령이 플러그인 폴더 경로를 출력하고 세션마다 다시 찾으며, `mode: "link"`를 쓰면 복사하지 않고 그 자리에서 씁니다 (v2.1.229). 참고: `hostPattern`은 출처 유형이 아니라 `blockedMarketplaces`에서 쓰는 *맞춰 보기* 항목입니다.

**소유자 와일드카드 항목 (v2.1.223):** 이제 `strictKnownMarketplaces`와 `blockedMarketplaces`에서 `"owner/*"` 와일드카드 항목으로 특정 조직이나 사용자의 모든 저장소와 일치시킬 수 있습니다.

**예시:**
```json
{
  "enabledPlugins": {
    "formatter@acme-tools": true,
    "deployer@acme-tools": true,
    "experimental@acme-tools": false
  },
  "extraKnownMarketplaces": {
    "acme-tools": {
      "source": {
        "source": "github",
        "repo": "acme-corp/claude-plugins"
      }
    },
    "inline-tools": {
      "source": {
        "source": "settings",
        "name": "inline-tools",
        "plugins": [
          {
            "name": "code-formatter",
            "source": { "source": "github", "repo": "acme-corp/code-formatter" }
          }
        ]
      }
    }
  }
}
```

---

## 모델 설정 <a id="model-configuration"></a>

### 모델 별칭

| 별칭 | 설명 |
|-------|-------------|
| `"default"` | 계정 유형에 맞는 추천 모델 |
| `"sonnet"` | 최신 Sonnet 모델 (v2.1.284 기준 Anthropic API에서는 **Claude Sonnet 5.5**, Bedrock, Vertex, Agent Platform, Foundry에서는 Claude Sonnet 4.5). 기본 노력 수준은 `medium`. 기본으로 100만 토큰 맥락 지원 |
| `"opus"` | 최신 Opus 모델 (v2.1.280 기준 Anthropic API와 대부분의 제공자에서는 **Claude Opus 5.5**, Foundry에서는 Opus 4.6). 기본 노력 수준은 `medium`. 기본으로 100만 토큰 맥락 지원. `ultracode` 노력 수준 지원 |
| `"haiku"` | 빠른 Haiku 모델 (v2.1.293 기준 Anthropic API에서는 **Claude Haiku 5.5**, 다른 클라우드 제공자에서는 Haiku 4.5). 기본 노력 수준은 `medium` |
| `"sonnet[1m]"` | 100만 토큰 맥락의 Sonnet |
| `"opus[1m]"` | 100만 토큰 맥락의 Opus (v2.1.75부터 Max, Team, Enterprise의 기본값) |
| `"opusplan"` | 계획은 Opus, 실행은 Sonnet |
| `"fable"` | v2.1.321 기준 **Claude Fable 5.2** (`claude-fable-5-2`) — 긴 호흡의 추론에 특화된 모델입니다. Anthropic API와 대부분의 제공자에서 쓸 수 있습니다. Claude 앱 게이트웨이에서 `fable`은 Fable 5를 가리킵니다. 기본으로 100만 토큰 맥락을 포함하며 `[1m]` 접미어는 자동으로 제거됩니다 (v2.1.173; v2.1.321에서 Fable 5.2로 업데이트) |
| `"best"` | `opus`와 같은 모델 |

**예시:**
```json
{
  "model": "opus"
}
```

> **참고 (v2.1.144):** `/model`은 고른 모델을 새 세션의 **계속 유지되는 기본값**으로 저장합니다. 현재 세션에만 적용하려면 `/model` 선택 화면에서 `s`를 누르세요. `model` 설정과 `ANTHROPIC_MODEL`도 계속 유지되는 기본값을 정합니다.

### 모델 덮어쓰기

Bedrock, Vertex, Foundry 배포를 위해 Anthropic 모델 ID를 각 제공자의 모델 ID와 연결합니다.

| 항목 | 유형 | 기본값 | 설명 |
|-----|------|---------|-------------|
| `effortLevel` | string | - | 노력 수준을 세션이 바뀌어도 유지합니다. `"low"`, `"medium"`, `"high"`, `"xhigh"`를 쓸 수 있습니다(Fable 5, Opus 5, Sonnet 5, Opus 4.7, Opus 4.8, v2.1.111). **`"max"`와 `"ultracode"`는 세션 전용이라 여기에 쓸 수 없습니다** — 한 세션에만 `/effort`나 `--settings`로 설정하고 `settings.json`에는 적지 마세요. `/effort <level>`을 실행하면 자동으로 기록됩니다. 노력 수준을 지원하는 모든 모델의 기본값은 `high`이며, Opus 4.7만 `xhigh`가 기본입니다. 지원하지 않는 수준은 현재 모델이 지원하는 가장 높은 수준으로 대체됩니다. **v2.1.251 이전에는 `/effort`가 `effortLevel`에 기록했지만, v2.1.251부터는 `/effort`가 `modelSettings`를 통해 모델별 기본값을 저장합니다** — 모델마다 다른 기본 노력 수준을 원하면 `modelSettings`를 쓰세요. 참고: Opus 5.5 이후 5.x 모델은 사용자 설정의 최상위 `effortLevel`을 무시합니다 |
| `modelSettings` | object | - | 모델 별칭이나 ID별로 저장한 노력 수준과 설정입니다. 각 항목에는 `effortLevel`(그리고 `maxEffortLevel`, `autoCompactWindow` 항목)이 들어갑니다. v2.1.251부터 `/effort`가 이 항목에 기록하므로 모델마다 다른 기본 노력 수준을 쓸 수 있습니다. 모델별로 판단합니다("객체 전체" 단위가 아님). v2.1.251 이상 필요. 예: `{"opus": {"effortLevel": "xhigh"}, "sonnet": {"effortLevel": "high"}}` |
| `modelPicker` | object | - | `/model` 선택 화면에 이름표를 붙인 항목을 원하는 순서로 골라 넣습니다. 객체 형태: `{options: [{model: "opus", label: "Opus 5"}, ...], replaceBuiltInOptions?: boolean}`. **범위: 사용자 또는 관리형만** — 프로젝트·로컬 설정에서는 무시됩니다. **여러 설정 파일에서 합쳐지지 않습니다** — 이 항목을 정의한 파일 중 우선순위가 가장 높은 파일의 객체가 통째로 쓰입니다. 기본 내장 항목을 모두 없애려면 `replaceBuiltInOptions: true`를 쓰세요 (v2.1.242+) |
| `modelPricing` | object | - | **(관리형 전용)** 사용 비용 보고에 적용할, 계약된 모델별 요금과 할인 배율입니다. 공개 정가가 아닌 협상된 요금제를 쓰는 조직이 비용을 정확히 계산하도록 설정할 수 있습니다 (v2.1.243+) |
| `fallbackModel` | array | - | 주 모델을 쓸 수 없을 때(예: 요청 한도 초과나 용량 문제) 차례로 시도할 예비 모델 ID를 최대 3개까지 지정합니다. 각 항목은 모델 ID나 별칭이며, `"default"`는 계정 기본값으로 바뀝니다. Claude Code는 주 모델을 먼저 시도하고, 실패하면 예비 모델을 순서대로 시도합니다. 처음으로 성공한 응답에서 멈춥니다. **대부분의 배열 설정과 달리 이 항목은 여러 설정 파일에서 합쳐지지 않습니다** — 이 항목을 정의한 파일 중 우선순위가 가장 높은 파일이 순서 전체를 정하며, (중복 제거 후) 3개를 넘는 항목은 알림 없이 무시됩니다 (v2.1.166) |
| `modelOverrides` | object | - | 모델 선택 항목을 제공자별 ID(예: Bedrock 추론 프로필 ARN)와 연결합니다. 각 키는 모델 선택 항목 이름이고, 각 값은 제공자의 모델 ID입니다 |
| `maxEffortLevel` | string | 제한 없음 | **(범위 예외: 모든 범위)** 사용자가 `/effort`, `--effort`, `effortLevel`로 설정할 수 있는 최대 노력 수준입니다. `"low"`, `"medium"`, `"high"`, `"xhigh"`, `"max"`(`"max"` = 제한 없음)를 쓸 수 있습니다. 모든 범위 중 가장 낮은 상한이 적용됩니다 — 사용자나 관리형 설정의 더 엄격한 상한이 프로젝트 설정의 느슨한 상한보다 우선합니다. 관리 배포 환경에서 비용을 관리하는 데 유용합니다 (v2.1.267+) |
| `deniedModels` | array | - | **(관리형 전용)** 사용자가 고를 수 없는 모델 ID나 별칭 목록입니다. `availableModels` 허용 목록을 보완합니다 — `deniedModels`는 차단 목록 방식이라, 전체 허용 목록을 관리하지 않고도 특정 새 모델만 막을 수 있습니다. 항목은 `availableModelsMatch` 규칙으로 맞춰 봅니다 (v2.1.283+) |
| `availableModelsMatch` | string | `"prefix"` | **(관리형 전용)** `availableModels`와 `deniedModels` 항목을 맞춰 보는 규칙입니다. `"prefix"`(기본)는 항목으로 시작하는 모든 모델 ID와 일치하고, `"exact"`는 정확히 같아야 합니다. 정밀하게 고정해야 할 때 `"exact"`를 쓰세요(예: 앞으로 나올 Opus 5.x 모델은 막지 않고 `claude-opus-5-5`만 막을 때). v2.1.283 이상 필요 |

**예시:**
```json
{
  "modelOverrides": {
    "claude-opus-4-6": "arn:aws:bedrock:us-east-1:123456789:inference-profile/anthropic.claude-opus-4-6-v1:0",
    "claude-sonnet-4-6": "arn:aws:bedrock:us-east-1:123456789:inference-profile/anthropic.claude-sonnet-4-6-v1:0"
  }
}
```

### 노력 수준(Effort Level)

`/model` 명령에는 모델이 응답마다 얼마나 깊이 생각할지 조절하는 **노력 수준** 설정이 있습니다. `/model` 화면에서 ← → 화살표 키로 노력 수준을 바꿀 수 있습니다.

| 노력 수준 | 설명 |
|-------------|-------------|
| Ultracode | 세션 전용: ultracode 워크플로를 실행합니다. **v2.1.284부터** ultracode를 켜고 꺼도 노력 수준은 바뀌지 않습니다 — `--effort ultracode`(또는 `ultracode` 설정)만 `xhigh`로 설정합니다. `/effort ultracode`로 켭니다 — **settings.json의 `effortLevel` 값으로는 쓸 수 없습니다** (v2.1.203+) |
| Max | 세션 전용: 지원하는 모델(Fable 5, Opus 5, Sonnet 5, Opus 4.8, Opus 4.7, Opus 4.6, Sonnet 4.6)에서 가장 깊게 생각합니다. **settings.json의 `effortLevel` 값으로는 쓸 수 없습니다** |
| XHigh | 확장된 높은 수준의 사고 깊이입니다. Fable 5.1, Opus 5.5, Sonnet 5.5, Haiku 5.5, Opus 4.7, Opus 4.8에서 쓸 수 있습니다 (v2.1.111). 모든 요금제에서 Opus 4.7의 기본값이며, 이를 지원하는 다른 4.x 모델의 기본값은 `high`입니다 |
| High (Opus 4.7을 제외한, 노력 수준을 지원하는 4.x 모델의 기본값) | 최대한 깊이 생각하며, 복잡한 작업에 가장 좋습니다 |
| Medium | 균형 잡힌 사고로, 일상 작업에 적합합니다 |
| Low | 최소한으로 생각하며, 가장 빠르게 응답합니다 |

**사용 방법:**
1. `/effort low`, `/effort medium`, `/effort high`를 실행해 바로 설정합니다 (v2.1.76+)
2. 또는 `/model` 실행 → 모델 선택 → **← →** 화살표 키로 조절합니다
3. 설정은 `settings.json`의 `effortLevel` 항목으로 유지됩니다. **v2.1.243부터 `/effort`는 `modelSettings`를 통해 모델별 기본값을 저장합니다** — `modelSettings`에 현재 모델 항목이 없으면 전체 설정인 `effortLevel`이 대신 쓰입니다

**참고:** 노력 수준은 Opus 4.6, Sonnet 4.6, Opus 4.7, Opus 4.8과 모든 5.x 모델에서 쓸 수 있습니다. 기본값은 v2.1.68에서 High에서 Medium으로 바뀌었다가, v2.1.94에서 API 키, Bedrock/Vertex/Foundry, Team, Enterprise 사용자에 대해 다시 **High**로 바뀌었습니다. v2.1.117에서는 Opus 4.6과 Sonnet 4.6을 쓰는 Pro/Max 구독자의 기본값도 `medium`에서 `high`로 올라가 모든 등급이 `high`로 통일되었습니다. v2.1.111에서 **`xhigh`**(당시에는 Opus 4.7 전용)가 도입되어 모든 요금제에서 Opus 4.7의 기본 노력 수준이 되었습니다. **v2.1.154**에서 **Opus 4.8**이 추가되었으며, `xhigh`를 지원하지만 기본값은 `high`입니다. **Fable 5.2, Opus 5.5, Sonnet 5.5, Haiku 5.5의 기본 노력 수준은 `medium`입니다** — 4.x 모델의 기본값 `high`보다 낮습니다. Opus 5와 Sonnet 5의 기본값은 `high`입니다. v2.1.75부터 Max, Team, Enterprise 요금제에서는 Opus 4.6의 100만 토큰 맥락 창을 기본으로 쓸 수 있습니다.

**노력 수준 환경 변수 전달:** 스킬 파일 안에서 `${CLAUDE_EFFORT}`로 현재 노력 수준을 참조할 수 있습니다 (v2.1.120). v2.1.133부터는 같은 `$CLAUDE_EFFORT` 변수가 Bash 도구의 하위 프로세스와 훅 처리기 환경에도 들어가므로, 셸 스크립트와 훅 명령이 별도 설정 파일을 읽지 않고도 현재 노력 수준에 맞춰 동작을 바꿀 수 있습니다.

### 모델 환경 변수

`env` 항목으로 설정합니다:

```json
{
  "env": {
    "ANTHROPIC_MODEL": "sonnet",
    "ANTHROPIC_DEFAULT_HAIKU_MODEL": "custom-haiku-model",
    "ANTHROPIC_DEFAULT_SONNET_MODEL": "custom-sonnet-model",
    "ANTHROPIC_DEFAULT_OPUS_MODEL": "custom-opus-model",
    "CLAUDE_CODE_SUBAGENT_MODEL": "haiku",
    "MAX_THINKING_TOKENS": "10000"
  }
}
```

---

## 화면 표시 및 사용 환경 <a id="display--ux"></a>

### 화면 표시 설정

| 항목 | 유형 | 기본값 | 설명 |
|-----|------|---------|-------------|
| `statusLine` | object | - | 사용자 지정 상태 표시줄 설정 |
| `outputStyle` | string | `"default"` | 출력 스타일 (예: `"Explanatory"`) |
| `spinnerTipsEnabled` | boolean | `true` | 기다리는 동안 팁을 보여 줍니다 |
| `spinnerVerbs` | object | - | `mode`("append" 또는 "replace")와 `verbs` 배열로 정하는, 로딩 표시에 나오는 사용자 지정 동사 |
| `spinnerTipsOverride` | object | - | `tips`(문자열 배열)와 선택 항목 `excludeDefault`(boolean)로 정하는 사용자 지정 로딩 팁입니다. `excludeDefault`가 `true`이면 사용자 지정 팁만 보이고, `false`이거나 없으면 기본 팁과 섞입니다. v2.1.121부터 `excludeDefault: true`는 시간에 따라 나오는 로딩 팁도 숨깁니다 |
| `respectGitignore` | boolean | `true` | 파일 선택기에서 .gitignore를 따릅니다 |
| `prefersReducedMotion` | boolean | `false` | 화면의 애니메이션과 움직임 효과를 줄입니다 |
| `axScreenReader` | boolean | `false` | 화면 낭독기에 맞춘 출력 모드를 켭니다. `true`이면 Claude가 장식용 상자 그리기 문자, 색상, 기타 터미널 화면 요소 없이 단순한 텍스트로 출력합니다. `/config`에서는 **Screen reader mode**로 표시됩니다. `--ax-screen-reader` CLI 플래그로도 쓸 수 있습니다 (v2.1.181) |
| `syntaxHighlightingDisabled` | boolean | `false` | 변경 내역(diff), 코드 블록, 파일 미리보기에서 문법 강조 색상을 끕니다. diff 출력에만 적용되는 `CLAUDE_CODE_SYNTAX_HIGHLIGHT` 환경 변수와는 다릅니다 |
| `fileSuggestion` | object | - | 사용자 지정 파일 추천 명령 (아래 파일 추천 설정 참고) |
| `autoScrollEnabled` | boolean | `true` | 전체 화면 모드에서 대화를 자동으로 스크롤합니다. 자동 스크롤을 끄려면 `false`로 설정하세요 (v2.1.110). v2.1.119 이전 버전은 이 값을 `~/.claude.json`에 저장했습니다 |
| `editorMode` | string | `"normal"` | 입력창의 키 조작 방식: `"normal"` 또는 `"vim"`. `/config`에서는 **Editor mode**로 표시됩니다. v2.1.119 이전 버전은 이 값을 `~/.claude.json`에 저장했습니다 |
| `vimInsertModeRemaps` | object | - | vim 입력 모드에서 적용할 사용자 지정 키 바꾸기입니다. 키는 정확히 두 개의 출력 가능한 문자(입력 순서)이고 값은 바꿀 입력인 객체입니다 — 값으로 쓸 수 있는 것은 `<Esc>`뿐입니다. `editorMode`가 `"vim"`일 때만 적용됩니다. 예: `{"jk": "<Esc>", "jj": "<Esc>"}` (v2.1.208) |
| `showTurnDuration` | boolean | `true` | 응답 후 턴에 걸린 시간을 보여 줍니다(예: "Cooked for 1m 6s"). v2.1.119 이전 버전은 이 값을 `~/.claude.json`에 저장했습니다 |
| `teammateMode` | string | `"in-process"` | [에이전트 팀](https://code.claude.com/docs/en/agent-teams) 팀원의 표시 방식: `"auto"`(tmux나 iTerm2에서는 화면 분할, 그 외에는 in-process), `"in-process"`(v2.1.179부터 기본값), `"tmux"`, `"iterm2"`(자동 감지와 상관없이 iTerm2 화면 분할 강제, v2.1.186). [표시 방식 고르기](https://code.claude.com/docs/en/agent-teams#choose-a-display-mode)를 참고하세요. v2.1.119 이전 버전은 이 값을 `~/.claude.json`에 저장했습니다 |
| `terminalProgressBarEnabled` | boolean | `true` | 지원하는 터미널(ConEmu, Ghostty 1.2.0+, iTerm2 3.6.6+)에서 터미널 진행 막대를 보여 줍니다. `/config`에서는 **Terminal progress bar**로 표시됩니다. v2.1.119 이전 버전은 이 값을 `~/.claude.json`에 저장했습니다 |
| `preferredNotifChannel` | string | `"auto"` | 작업 완료와 권한 확인 알림 방식입니다. 값: `"auto"`, `"terminal_bell"`, `"iterm2"`, `"iterm2_with_bell"`, `"kitty"`, `"ghostty"`, `"notifications_disabled"`. 기본값 `"auto"`는 iTerm2, Ghostty, Kitty에서는 데스크톱 알림을 보내고 다른 터미널에서는 아무것도 하지 않습니다. 어느 터미널에서든 벨 소리를 울리려면 `"terminal_bell"`로 설정하세요. `/config`에서는 **Notifications**로 표시됩니다. [터미널 벨이나 알림 받기](https://code.claude.com/docs/en/terminal-config#get-a-terminal-bell-or-notification)를 참고하세요 |
| `wheelScrollAccelerationEnabled` | boolean | `true` | 전체 화면 모드에서 마우스 휠 스크롤 가속을 끕니다. OS의 가속 곡선 대신 한 칸마다 일정하게 스크롤하려면 `false`로 설정하세요 (v2.1.174) |
| `footerLinksRegexes` | array | - | **턴 출력**(도구 결과, 파일 내용, 가져온 페이지, Claude의 응답)과 맞춰 보아 하단 줄에 링크 배지로 보여 줄 객체 배열입니다. 각 항목은 `{type, pattern, url, label}`이며, `pattern`은 이름 붙은 캡처 그룹을 가진 정규식이고 `url`/`label`은 그 그룹을 참조할 수 있습니다. 일치한 패턴은 채팅 화면 아래에 클릭할 수 있는 배지가 됩니다. 턴마다 최대 5개 배지, URL 최대 2048자, 허용 스킴: `http`, `https`, `vscode`, `cursor`, `windsurf`, `zed`, `jetbrains`, `idea`, `slack`, `linear`, `notion`, `figma`, `vscode-insiders`. 사용자/`--settings`/관리형 전용 (v2.1.176) |
| `emojiCompletionEnabled` | boolean | `true` | 프롬프트 입력창에서 이모지 단축어 자동 완성을 켭니다(예: `:tada:` → 🎉). 끄려면 `false`로 설정하세요. v2.1.217 이상 필요 |
| `keybindingFlavor` | string | - | 단어 지우기 키보드 단축키 방식입니다. 값: `"readline"`(Bash/GNU readline 방식의 Ctrl+W — 공백 경계까지 앞 단어 지우기), `"classic"`(기본 단어 지우기 동작). 설정하지 않으면 classic 동작을 씁니다 (v2.1.236) |
| `spellcheck` | object | - | 프롬프트 입력창의 맞춤법 검사 밑줄입니다. 범위: 사용자 또는 관리형. `enabled`(boolean), `checker`(string — `"aspell"`, `"hunspell"`, `"ispell"`, `"auto"`), `language`(string — 예: `"en_US"`), `color`(string — 밑줄 색상)를 가진 객체입니다. `/config`에서 설정합니다. v2.1.235 이상 필요 |
| `promptCacheTtl` | string | - | 메인 대화의 프롬프트 캐시 유지 시간(TTL)을 바꿉니다. `"5m"` 또는 `"1h"`를 쓸 수 있습니다. 우선순위: `FORCE_PROMPT_CACHING_5M` > `CLAUDE_CODE_PROMPT_CACHE_TTL` > 이 항목 > `ENABLE_PROMPT_CACHING_1H`. `subagentPromptCacheTtl`과 함께 쓰입니다 (v2.1.243+) |
| `subagentPromptCacheTtl` | string | - | 하위 에이전트, 워크플로, 백그라운드/보조 요청의 프롬프트 캐시 유지 시간(TTL)을 바꿉니다. `"5m"` 또는 `"1h"`를 쓸 수 있습니다. 우선순위: `FORCE_PROMPT_CACHING_5M` > `CLAUDE_CODE_SUBAGENT_PROMPT_CACHE_TTL` > 이 항목 > `ENABLE_PROMPT_CACHING_1H`. `promptCacheTtl`과 함께 써서 따로따로 조절하세요 (v2.1.243+) |
| `timeFormat` | string | `"auto"` | 화면의 시간 표시 형식입니다. 값: `"auto"`, `"12-hour"`, `"24-hour"`, `"24-hour-utc"`, 또는 `strftime` 형식 문자열. 기본값 `"auto"`는 시스템 지역 설정을 따릅니다. v2.1.257 이상 필요 |
| `timeZone` | string | - | 시간 표시에 쓸 IANA 시간대 이름입니다(예: `"America/New_York"`, `"UTC"`). 설정하지 않으면 시스템 시간대를 씁니다. v2.1.257 이상 필요 |
| `maxProseWidth` | number | - | 글 출력의 최대 너비(글자 수, 최소 40)입니다. 설정하면 Claude가 긴 글을 이 너비에 맞춰 줄바꿈합니다. v2.1.282 이상 필요 |
| `subagentStatusLine` | object | - | 하위 에이전트가 실행 중일 때 보여 줄 사용자 지정 상태 표시줄입니다. `type`(`"command"`로 설정)과 `command`(셸 명령)를 가진 객체입니다. `disableAllHooks`/`allowManagedHooksOnly`의 영향을 받습니다. v2.1.214 이상 필요 |
| `bashEditDiffEnabled` | boolean | - | Bash 명령이 파일을 고칠 때 변경 내역(diff) 미리보기를 보여 줍니다. 범위: 사용자 또는 관리형. 환경 변수로 덮어쓰기: `CLAUDE_CODE_BASH_EDIT_DIFF`. v2.1.269 이상 필요 |

### 전역 설정 (`~/.claude.json`)

다음 IDE 관련 환경 설정은 `settings.json`이 **아니라** `~/.claude.json`에 저장됩니다.

> **v2.1.119 이전 참고:** v2.1.119부터 `autoScrollEnabled`, `editorMode`, `showTurnDuration`, `teammateMode`, `terminalProgressBarEnabled`는 `settings.json`으로 옮겨졌으며, 위의 화면 표시 설정 표에 설명되어 있습니다. 이전 버전은 이 값들을 여기에 저장했습니다.

| 항목 | 유형 | 기본값 | 설명 |
|-----|------|---------|-------------|
| `autoConnectIde` | boolean | `false` | 외부 터미널에서 Claude Code를 시작할 때 실행 중인 IDE에 자동으로 연결합니다. VS Code나 JetBrains 터미널 밖에서 실행할 때 `/config`에 **Auto-connect to IDE (external terminal)**로 표시됩니다 |
| `autoInstallIdeExtension` | boolean | `true` | VS Code 터미널에서 실행할 때 Claude Code IDE 확장 프로그램을 자동으로 설치합니다. `/config`에서는 **Auto-install IDE extension**으로 표시됩니다. `CLAUDE_CODE_IDE_SKIP_AUTO_INSTALL` 환경 변수로도 끌 수 있습니다 |
| `externalEditorContext` | boolean | `false` | `Ctrl+G`로 외부 편집기를 열 때 Claude의 이전 응답을 `#` 주석 형태의 참고 내용으로 맨 앞에 붙입니다. 켜려면 `true`로 설정하세요 |
| `teammateDefaultModel` | string | `null` | **v2.1.234에서 제거됨.** 이전에는 리더가 [에이전트 팀](https://code.claude.com/docs/en/agent-teams) 팀원을 보낼 때 쓸 기본 모델을 정했습니다. 이제 팀원은 기본으로 리더의 모델을 물려받습니다 |
| `diffTool` | string | `"auto"` | 변경 내역(diff) 보기 방식입니다. `"auto"`(기본)는 IDE에 연결되어 있으면 IDE에서 diff를 열고, `"terminal"`은 IDE 연결과 상관없이 내장 터미널 diff 보기를 씁니다 |
| `permissionExplainerEnabled` | boolean | `true` | **v2.1.257에서 제거됨.** 이전에는 권한 확인 창 옆에 왜 권한을 요청하는지 AI가 쉬운 말로 설명해 주었습니다. 이제 이 설정은 아무 효과가 없으며, 권한 설명 기능은 화면에서 제거되었습니다 |

### 작업 공간 및 팀

| 항목 | 유형 | 설명 |
|-----|------|-------------|
| `sshConfigs` | object[] | 데스크톱 앱에서 드롭다운으로 보여 줄 SSH 연결 정의입니다. 각 항목에는 `id`, `name`, `sshHost`가 반드시 있어야 하고, `sshPort`, `sshIdentityFile`, `startDirectory`는 선택입니다. 관리형 설정과 사용자 설정에서만 인정되며, 프로젝트 설정 값은 무시됩니다 |

**항목 설명:**

| 항목 | 필수 | 설명 |
|-------|----------|-------------|
| `id` | 예 | SSH 연결 항목의 고유 식별자 |
| `name` | 예 | 데스크톱 드롭다운에 보이는 이름 |
| `sshHost` | 예 | SSH 호스트 (예: `user@dev.example.com` 또는 `dev.example.com`) |
| `sshPort` | 아니요 | SSH 포트 번호 |
| `sshIdentityFile` | 아니요 | SSH 인증 파일(개인 키) 경로 |
| `startDirectory` | 아니요 | 연결 후 처음 작업할 폴더 |

**예시:**
```json
{
  "sshConfigs": [
    {
      "id": "dev-vm",
      "name": "Dev VM",
      "sshHost": "user@dev.example.com",
      "sshPort": 22,
      "sshIdentityFile": "~/.ssh/id_ed25519",
      "startDirectory": "/home/user/project"
    }
  ]
}
```

### 상태 표시줄 설정

```json
{
  "statusLine": {
    "type": "command",
    "command": "~/.claude/statusline.sh",
    "padding": 2,
    "refreshInterval": 5
  }
}
```

| 항목 | 설명 |
|-------|-------------|
| `type` | 셸 스크립트를 실행하려면 `"command"`로 설정 |
| `command` | 상태 표시줄 내용을 만드는 셸 명령이나 스크립트 경로 |
| `padding` | 상태 표시줄 내용에 더할 가로 여백(글자 수)입니다. 기본값은 `0`. 화면 기본 여백에 더해 들여쓰기 정도를 조절합니다 |
| `refreshInterval` | 이벤트가 있을 때 갱신하는 것과 별도로 N초마다 명령을 다시 실행합니다. 최솟값은 `1`. 상태 표시줄에 시간에 따라 바뀌는 정보(예: 시계)를 보여 주거나, 메인 세션이 쉬는 동안 백그라운드 하위 에이전트가 git 상태를 바꿀 때 유용합니다. 이벤트가 있을 때만 실행하려면 설정하지 마세요 (v2.1.97) |
| `hideVimModeIndicator` | `true`이면 상태 영역의 기본 vim 모드 표시를 숨겨서, 사용자 지정 상태 표시줄 명령이 대신 보여 줄 수 있게 합니다. `editorMode`가 `"vim"`일 때만 효과가 있습니다 |

**상태 표시줄 입력 항목:**

상태 표시줄 명령은 표준 입력(stdin)으로 JSON 객체를 받습니다. 전체 JSON 스키마와 예시는 [상태 표시줄 문서](https://code.claude.com/docs/en/statusline)를 보세요.

| 항목 | 설명 |
|-------|-------------|
| `model.id`, `model.display_name` | 현재 모델의 식별자와 표시 이름 |
| `cwd`, `workspace.current_dir` | 현재 작업 폴더 (둘 다 같은 값이며 `workspace.current_dir` 권장) |
| `workspace.project_dir` | Claude Code를 실행한 폴더 (작업 폴더가 바뀌면 `cwd`와 다를 수 있음) |
| `workspace.added_dirs` | `/add-dir`이나 `--add-dir`로 추가한 폴더 |
| `workspace.git_worktree` | `git worktree add`로 만든 연결 작업 트리 안에 있을 때의 작업 트리 이름. 메인 작업 트리에서는 없음 (v2.1.97) |
| `cost.total_cost_usd` | 세션 총비용 (USD) |
| `cost.total_duration_ms` | 세션 시작 후 실제로 흐른 총시간 (밀리초) |
| `cost.total_api_duration_ms` | API 응답을 기다린 총시간 (밀리초) |
| `cost.total_lines_added`, `cost.total_lines_removed` | 세션 동안 바뀐 코드 줄 수 |
| `context_window.total_input_tokens`, `context_window.total_output_tokens` | 세션 전체에서 누적된 토큰 수 |
| `context_window.context_window_size` | 최대 맥락 창 크기(토큰) (기본 200000, 확장 맥락은 1000000) |
| `context_window.used_percentage` | 미리 계산된 맥락 창 사용 비율 |
| `context_window.remaining_percentage` | 미리 계산된 맥락 창 남은 비율 |
| `context_window.current_usage` | 마지막 API 호출의 토큰 수 (입력, 출력, 캐시 토큰) |
| `exceeds_200k_tokens` | 가장 최근 API 응답의 총 토큰이 20만을 넘는지 여부 (고정 기준) |
| `rate_limits.five_hour.used_percentage` | 5시간 사용량 한도 사용 비율 (v2.1.80+) |
| `rate_limits.five_hour.resets_at` | 5시간 사용량 한도가 초기화되는 시각 (Unix epoch 초) |
| `rate_limits.seven_day.used_percentage` | 7일 사용량 한도 사용 비율 |
| `rate_limits.seven_day.resets_at` | 7일 사용량 한도가 초기화되는 시각 (Unix epoch 초) |
| `session_id` | 고유한 세션 식별자 |
| `session_name` | `--name`이나 `/rename`으로 정한 세션 이름. 정하지 않았으면 없음 |
| `transcript_path` | 대화 기록 파일 경로 |
| `version` | Claude Code 버전 |
| `output_style.name` | 현재 출력 스타일 이름 |
| `vim.mode` | vim 모드가 켜져 있을 때의 현재 vim 모드 (`NORMAL` 또는 `INSERT`) |
| `agent.name` | `--agent` 플래그나 에이전트 설정으로 실행할 때의 에이전트 이름 |
| `effort.level` | 현재 사고 노력 수준 (`low`, `medium`, `high`, `xhigh`, `max`). 세션 중 `/effort`로 바꾼 것까지 반영한 실시간 값입니다. 현재 모델이 노력 수준을 지원하지 않으면 없음 (v2.1.121) |
| `fast_mode` | 현재 세션에서 빠른 모드가 켜져 있는지 여부 |
| `prompt_cache.write_tokens`, `prompt_cache.read_tokens` | 가장 최근 API 호출의 프롬프트 캐시 쓰기·읽기 토큰 수. `prompt_cache.cache_creation_input_tokens`도 있음 (v2.1.251+) |
| `prompt_id` | 가장 최근 프롬프트의 식별자로, OTel 추적 기록과 연결할 때 유용 |
| `rate_limits.spend_limit.used_usd` | 현재 청구 기간의 지출 한도 사용액 (USD) (v2.1.284+) |
| `rate_limits.spend_limit.limit_usd` | 지출 한도 상한 (USD) |
| `rate_limits.spend_limit.period` | 청구 기간 이름 |
| `thinking.enabled` | 세션에서 확장 사고가 켜져 있는지 여부 (v2.1.121) |
| `worktree.name` | 현재 작업 트리 이름 (`--worktree` 세션에서만 있음) |
| `worktree.path` | 작업 트리 폴더의 절대 경로 |
| `worktree.branch` | 작업 트리의 git 브랜치 이름. 훅 기반 작업 트리에서는 없음 |
| `worktree.original_cwd` | 작업 트리에 들어가기 전의 폴더 |
| `worktree.original_branch` | 작업 트리에 들어가기 전에 체크아웃되어 있던 git 브랜치. 훅 기반 작업 트리에서는 없음 |
| `pr.number` | 현재 브랜치와 연결된 풀 리퀘스트 번호 (v2.1.145+) |
| `pr.url` | 풀 리퀘스트 URL |
| `pr.review_state` | PR의 현재 검토 상태 (`"approved"`, `"changes_requested"`, `"commented"`, `"pending"` 등) |
| `pr.kind` | PR 종류 (예: `"github"`, `"gitlab"`) |
| `workspace.repo.host` | git 호스팅 서비스 호스트 이름 (예: `"github.com"`) |
| `workspace.repo.owner` | 저장소 소유자 또는 조직 |
| `workspace.repo.name` | 저장소 이름 |

### 파일 추천 설정

파일 추천 스크립트는 표준 입력(stdin)으로 JSON 객체(예: `{"query": "src/comp"}`)를 받아, 파일 경로를 최대 15개(한 줄에 하나씩) 출력해야 합니다.

```json
{
  "fileSuggestion": {
    "type": "command",
    "command": "~/.claude/file-suggestion.sh"
  },
  "respectGitignore": true
}
```

**예시:**
```json
{
  "statusLine": {
    "type": "command",
    "command": "git branch --show-current 2>/dev/null || echo 'no-branch'"
  },
  "spinnerTipsEnabled": true,
  "spinnerVerbs": {
    "mode": "replace",
    "verbs": ["Cooking", "Brewing", "Crafting", "Conjuring"]
  },
  "spinnerTipsOverride": {
    "tips": ["Use /compact at ~50% context", "Start with plan mode for complex tasks"],
    "excludeDefault": true
  }
}
```

---

## AWS 및 클라우드 인증 정보 <a id="aws--cloud-credentials"></a>

### AWS 설정

| 항목 | 유형 | 설명 |
|-----|------|-------------|
| `awsAuthRefresh` | string | AWS 인증을 새로 고치는 스크립트 (`.aws` 폴더를 수정함) |
| `awsCredentialExport` | string | AWS 인증 정보를 JSON으로 출력하는 스크립트 |

**예시:**
```json
{
  "awsAuthRefresh": "aws sso login --profile myprofile",
  "awsCredentialExport": "/bin/generate_aws_grant.sh"
}
```

### OpenTelemetry

| 항목 | 유형 | 설명 |
|-----|------|-------------|
| `otelHeadersHelper` | string | OpenTelemetry 헤더를 그때그때 만들어 주는 스크립트 |

**예시:**
```json
{
  "otelHeadersHelper": "/bin/generate_otel_headers.sh"
}
```

---

## 환경 변수 (`env` 사용) <a id="environment-variables-via-env"></a>

모든 Claude Code 세션에 적용할 환경 변수를 설정합니다.

```json
{
  "env": {
    "ANTHROPIC_API_KEY": "...",
    "NODE_ENV": "development",
    "DEBUG": "true"
  }
}
```

### 자주 쓰는 환경 변수

| 변수 | 설명 |
|----------|-------------|
| `ANTHROPIC_API_KEY` | 인증용 API 키 |
| `ANTHROPIC_AUTH_TOKEN` | OAuth 토큰 |
| `CLAUDE_CODE_OAUTH_TOKEN` | Claude.ai 인증용 OAuth 액세스 토큰입니다. SDK나 자동화 환경에서 `/login` 대신 쓸 수 있습니다. 키체인에 저장된 인증 정보보다 우선합니다 |
| `CLAUDE_CODE_OAUTH_REFRESH_TOKEN` | Claude.ai 인증용 OAuth 갱신 토큰입니다. 설정하면 `claude auth login`이 브라우저를 열지 않고 이 토큰을 바로 교환합니다. `CLAUDE_CODE_OAUTH_SCOPES`가 필요합니다 |
| `CLAUDE_CODE_OAUTH_SCOPES` | 갱신 토큰을 발급받을 때 쓴 OAuth 범위를 공백으로 구분해 적습니다(예: `"user:profile user:inference user:sessions:claude_code"`). `CLAUDE_CODE_OAUTH_REFRESH_TOKEN`을 설정했다면 필수입니다 |
| `ANTHROPIC_WORKSPACE_ID` | [워크로드 ID 연동](https://platform.claude.com/docs/en/manage-claude/workload-identity-federation)용 작업 공간 ID입니다. 연동 규칙이 여러 작업 공간에 걸쳐 있을 때, 토큰 교환이 어느 작업 공간을 대상으로 할지 알 수 있게 설정합니다 (v2.1.141) |
| `ANTHROPIC_BASE_URL` | 사용자 지정 API 주소 |
| `ANTHROPIC_BEDROCK_BASE_URL` | Bedrock 주소 URL 덮어쓰기 |
| `ANTHROPIC_BEDROCK_MANTLE_BASE_URL` | Bedrock Mantle 주소 URL 덮어쓰기. [Mantle 주소](https://code.claude.com/docs/en/amazon-bedrock#use-the-mantle-endpoint) 참고 |
| `ANTHROPIC_BEDROCK_SERVICE_TIER` | Bedrock 서비스 등급: `default`, `flex`, `priority`. 모든 요청에 `X-Amzn-Bedrock-Service-Tier` 헤더로 보냅니다. [Amazon Bedrock 서비스 등급](https://code.claude.com/docs/en/amazon-bedrock#service-tiers) 참고 (v2.1.122) |
| `ANTHROPIC_AWS_API_KEY` | AWS의 Claude Platform용 작업 공간 API 키 |
| `ANTHROPIC_AWS_BASE_URL` | AWS의 Claude Platform 주소 URL 덮어쓰기 |
| `ANTHROPIC_AWS_WORKSPACE_ID` | AWS의 Claude Platform에 필요한 작업 공간 ID |
| `CLAUDE_CODE_PROVIDER_MANAGED_BY_HOST` | Claude Code를 내장하고 사용자 대신 모델 제공자 연결을 관리하는 호스트 플랫폼이 설정합니다. 설정되면 `settings.json`의 제공자 선택/주소/인증 환경 변수(예: `CLAUDE_CODE_USE_BEDROCK`, `ANTHROPIC_BASE_URL`, `ANTHROPIC_API_KEY`)를 무시해서 사용자 설정이 호스트의 연결 방식을 덮어쓸 수 없게 합니다. Bedrock/Vertex/Foundry의 자동 원격 측정 해제도 건너뛰므로, 원격 측정은 일반적인 `DISABLE_TELEMETRY` 해제 방식을 따릅니다 (v2.1.126) |
| `ANTHROPIC_VERTEX_BASE_URL` | Vertex AI 주소 URL 덮어쓰기 |
| `ANTHROPIC_BETAS` | 쉼표로 구분한 Anthropic 베타 헤더 값 |
| `ANTHROPIC_VERTEX_PROJECT_ID` | Vertex AI용 GCP 프로젝트 ID |
| `GCLOUD_PROJECT` | Vertex AI 요청용 GCP 프로젝트 ID (`ANTHROPIC_VERTEX_PROJECT_ID`보다 우선) |
| `GOOGLE_APPLICATION_CREDENTIALS` | Vertex AI 인증용 GCP 서비스 계정 인증 파일 경로 |
| `GOOGLE_CLOUD_PROJECT` | Vertex AI 요청용 GCP 프로젝트 ID (`ANTHROPIC_VERTEX_PROJECT_ID`보다 우선) |
| `ANTHROPIC_CUSTOM_MODEL_OPTION` | `/model` 선택 화면에 사용자 지정 항목으로 추가할 모델 ID입니다. 기본 별칭을 바꾸지 않고 표준이 아니거나 게이트웨이 전용인 모델을 고를 수 있게 할 때 쓰세요 |
| `ANTHROPIC_CUSTOM_MODEL_OPTION_NAME` | `/model` 선택 화면의 사용자 지정 모델 항목에 보일 이름입니다. 설정하지 않으면 모델 ID가 보입니다 |
| `ANTHROPIC_CUSTOM_MODEL_OPTION_DESCRIPTION` | `/model` 선택 화면의 사용자 지정 모델 항목에 보일 설명입니다. 설정하지 않으면 `Custom model (<model-id>)`이 보입니다 |
| `ANTHROPIC_CUSTOM_MODEL_OPTION_SUPPORTED_CAPABILITIES` | 사용자 지정 모델 항목의 기능 감지를 덮어씁니다. 쉼표로 구분한 값(예: `effort,thinking`)입니다. 자동 감지로 확인할 수 없는 기능을 사용자 지정 모델이 지원할 때 필요합니다. [모델 설정](https://code.claude.com/docs/en/model-config#customize-pinned-model-display-and-capabilities) 참고 |
| `ANTHROPIC_MODEL` | 사용할 모델 이름입니다. 별칭(`sonnet`, `opus`, `haiku`)이나 전체 모델 ID를 쓸 수 있습니다. `model` 설정보다 우선합니다 |
| `INIT_PROMPT` | 세션을 시작할 때 넣는 사용자 지정 시스템 프롬프트 |
| `ANTHROPIC_DEFAULT_HAIKU_MODEL` | Haiku 모델 별칭을 사용자 지정 모델 ID로 바꿉니다 (예: 타사 배포용) |
| `ANTHROPIC_DEFAULT_HAIKU_MODEL_NAME` | Bedrock/Vertex/Foundry에서 고정된 모델을 쓸 때 `/model` 선택 화면의 Haiku 항목 이름을 바꿉니다. 기본값은 모델 ID입니다 |
| `ANTHROPIC_DEFAULT_HAIKU_MODEL_DESCRIPTION` | `/model` 선택 화면의 Haiku 항목 설명을 바꿉니다. 기본값은 `Custom model (<model-id>)`입니다 |
| `ANTHROPIC_DEFAULT_HAIKU_MODEL_SUPPORTED_CAPABILITIES` | 고정된 Haiku 모델의 기능 감지를 덮어씁니다. 쉼표로 구분한 값(예: `effort,thinking`)입니다. 자동 감지로 확인할 수 없는 기능을 고정 모델이 지원할 때 필요합니다 |
| `CLAUDE_PID` | 읽기 전용. Claude Code가 실행하는 모든 하위 프로세스(Bash 도구, 훅, 상태 표시줄 명령, MCP stdio 서버)에 Claude Code 프로세스의 PID로 설정됩니다. 스크립트에서 상위 Claude Code 프로세스에 신호를 보내거나 Claude Code에서 실행되었는지 확인할 때 쓰세요. v2.1.214에서 도입 |
| `CLAUDECODE` | Claude Code가 실행하는 셸 환경(Bash 도구, tmux 세션)에서 `1`로 설정됩니다. 훅이나 상태 표시줄 명령에서는 설정되지 않습니다. 스크립트가 Claude Code 셸 안에서 실행 중인지 확인할 때 쓰세요 |
| `CLAUDE_CODE_CHILD_SESSION` | Claude Code가 Bash, PowerShell, Monitor 도구, 훅 명령, 상태 표시줄 명령으로 실행하는 하위 프로세스에서 `1`로 설정됩니다. stdio MCP 서버 하위 프로세스에는 설정되지 않습니다. `CLAUDECODE`와 달리 Claude Code 자체의 실행 경로에서만 설정되므로(IDE 확장 프로그램은 제외), 안쪽에 중첩된 `claude` 세션과 IDE 통합 터미널에서 실행한 최상위 `claude`를 확실히 구분할 수 있습니다. 중첩된 대화형 TUI 세션은 `--resume`, `--continue`, 위쪽 화살표 기록, `claude agents`에서 자동으로 빠집니다. 비대화형 `claude -p` 세션은 그대로 저장됩니다. 이 제외를 무시하려면 `CLAUDE_CODE_FORCE_SESSION_PERSISTENCE=1`로 설정하세요 (v2.1.172) |
| `CLAUDE_CODE_FORCE_SESSION_PERSISTENCE` | `1`로 설정하면 중첩된 대화형 TUI 세션이 `--resume`, `--continue`, 위쪽 화살표 기록, `claude agents`에서 자동으로 빠지는 것을 막습니다. 기본적으로 중첩 세션(`CLAUDE_CODE_CHILD_SESSION=1`인 경우)은 기록을 어지럽히지 않도록 빠집니다. 중첩 세션도 기록하고 싶을 때 설정하세요 |
| `CLAUDE_CODE_SESSION_ID` | 읽기 전용. Bash와 PowerShell 도구 하위 프로세스에 현재 세션 ID로 자동 설정됩니다. 훅에 전달되는 `session_id` 항목과 같습니다. `/clear`를 하면 바뀝니다. 스크립트와 외부 도구를 그것을 실행한 Claude Code 세션과 연결할 때 쓰세요 (v2.1.132). `--resume` 시에는 stdio MCP 서버 환경에도 들어갑니다 |
| `AI_AGENT` | Claude Code가 하위 프로세스 환경(Bash 도구, 훅, MCP stdio 서버)에 자동으로 설정합니다. 상위 프로세스가 AI 에이전트임을 알려 주는 범용 표시입니다 — `CLAUDECODE` 같은 에이전트별 변수를 하나하나 확인하지 않고, 어떤 AI 에이전트에서 호출되든 동작을 바꾸려는 도구에 유용합니다 *(v2.1.120 변경 기록에 있으며, 아직 공식 환경 변수 페이지에는 없음)* |
| `CLAUDE_CODE_SKIP_FAST_MODE_NETWORK_ERRORS` | `1`로 설정하면 네트워크 오류로 조직 상태 확인이 실패해도 빠른 모드를 허용합니다. 회사 프록시가 상태 확인 주소를 막을 때 유용합니다 |
| `CLAUDE_CODE_USE_BEDROCK` | AWS Bedrock 사용 (`1`이면 켬) |
| `CLAUDE_CODE_USE_VERTEX` | Google Vertex AI 사용 (`1`이면 켬) |
| `CLAUDE_CODE_USE_FOUNDRY` | Microsoft Foundry 사용 (`1`이면 켬) |
| `CLAUDE_CODE_USE_MANTLE` | Bedrock [Mantle 주소](https://code.claude.com/docs/en/amazon-bedrock#use-the-mantle-endpoint) 사용 (`1`이면 켬) |
| `CLAUDE_CODE_USE_POWERSHELL_TOOL` | `1`로 설정하면 Windows에서 PowerShell 도구를 켭니다(선택형 미리보기). 켜면 Claude가 Git Bash를 거치지 않고 PowerShell 명령을 직접 실행할 수 있습니다. WSL이 아닌 일반 Windows에서만 지원됩니다 (v2.1.84) |
| `CLAUDE_CODE_POWERSHELL_RESPECT_EXECUTION_POLICY` | `1`로 설정하면 도구 호출, 훅, 상태 표시줄 명령을 위해 PowerShell을 실행할 때 Claude Code가 `-ExecutionPolicy Bypass`를 넘기지 않고, 컴퓨터에 실제 적용된 실행 정책을 따릅니다. 기본적으로 Claude Code는 기본값이 Restricted인 Windows에서도 `.ps1` 스크립트와 모듈 불러오기가 동작하도록 프로세스 범위에서 실행 정책을 우회합니다. 그룹 정책 `MachinePolicy`/`UserPolicy`는 절대 덮어쓰지 않습니다 (v2.1.143) |
| `CLAUDE_CODE_REMOTE` | 읽기 전용. Claude Code가 클라우드 세션으로 실행 중이면 자동으로 `true`가 됩니다. 훅이나 설정 스크립트에서 읽어 클라우드 환경인지 확인하세요 |
| `CLAUDE_CODE_REMOTE_SESSION_ID` | 읽기 전용. 클라우드 세션에서 현재 세션 ID로 자동 설정됩니다. 세션 대화 기록으로 돌아가는 링크를 만들 때 읽으세요 |
| `CLAUDE_CODE_BRIDGE_SESSION_ID` | 읽기 전용. 세션이 원격 제어에 연결되어 있는 동안 Bash 도구와 훅 명령 하위 프로세스에 자동으로 설정됩니다. 값은 `session_` 형태의 세션 ID입니다(세션의 `claude.ai/code` URL에 있는 것과 같은 식별자). 연결이 끝나면 사라집니다. 스크립트가 자신을 실행한 세션으로 돌아가는 링크를 만들 수 있습니다. 클라우드 세션에서는 대신 `CLAUDE_CODE_REMOTE_SESSION_ID`를 읽으세요 (v2.1.199) |
| `CLAUDE_REMOTE_CONTROL_SESSION_NAME_PREFIX` | 자동으로 만들어지는 원격 제어 세션 이름의 접두어. 기본값은 컴퓨터의 호스트 이름입니다 |
| `CLAUDE_CLIENT_PRESENCE_FILE` | 이 파일이 있으면 사용 중인 클라이언트가 있다고 보고 원격 제어의 모바일 푸시 알림을 보내지 않습니다. 데스크톱 클라이언트가 항상 켜져 있어 모바일 알림이 필요 없는 환경에 유용합니다 |
| `CLAUDE_CODE_DISABLE_NOTIFICATION_PRESENCE_CHECK` | `1`로 설정하면 사용자가 세션에서 입력 중일 때도 푸시 알림을 보냅니다. 기본적으로는 사용자가 활동 중인 것이 감지되면 알림을 보내지 않습니다 (v2.1.193) |
| `CLAUDE_CODE_ENABLE_TELEMETRY` | 원격 측정 켜기/끄기 (`0` 또는 `1`) |
| `DISABLE_ERROR_REPORTING` | 오류 보고 끄기 (`1`이면 끔) |
| `DISABLE_AUTOUPDATER` | `1`로 설정하면 npm 저장소에서 자동으로 업데이트를 확인하지 않습니다. 시작 전용 변수로도 설정할 수 있습니다 — [CLI 시작 플래그](./claude-cli-startup-flags.md#environment-variables) 참고 |
| `DISABLE_UPDATES` | `1`로 설정하면 모든 업데이트 경로 — 자동 확인, 알림, 직접 실행하는 `claude update` — 를 완전히 막습니다. 백그라운드 확인만 끄는 `DISABLE_AUTOUPDATER`보다 엄격합니다. 직접 다시 켤 때까지 모든 업데이트를 막아야 하는 환경에서 쓰세요 |
| `CLAUDE_CODE_PACKAGE_MANAGER_AUTO_UPDATE` | `1`로 설정하면 새 버전이 나왔을 때 Claude Code가 백그라운드에서 패키지 관리자의 업그레이드 명령을 실행합니다. Homebrew와 WinGet 설치에 적용됩니다. 다른 패키지 관리자는 계속 업그레이드 명령만 보여 주고 실행하지는 않습니다. [자동 업데이트](https://code.claude.com/docs/en/setup#auto-updates) 참고 (v2.1.129) |
| `CLAUDE_CODE_ENABLE_GATEWAY_MODEL_DISCOVERY` | `ANTHROPIC_BASE_URL`이 LiteLLM, Kong, 사내 프록시 같은 Anthropic 호환 게이트웨이를 가리킬 때, `1`로 설정하면 게이트웨이의 `/v1/models` 주소에서 목록을 받아 `/model` 선택 화면을 채웁니다. 공유 API 키를 쓰는 게이트웨이는 그 키로 접근할 수 있는 모든 모델이 노출될 수 있으므로 기본으로 꺼져 있습니다. 찾은 모델도 `availableModels` 허용 목록으로 걸러집니다 (v2.1.129, 이전의 자동 탐색에서 선택형으로 바뀜) |
| `DISABLE_TELEMETRY` | 원격 측정 끄기 (`1`이면 끔) |
| `DO_NOT_TRACK` | 표준 거부 변수입니다. `1`로 설정하면 원격 측정 수집을 거부합니다. `DISABLE_TELEMETRY`와 같은 효과로 인정됩니다 |
| `MCP_TIMEOUT` | MCP 시작 제한 시간 (ms) |
| `MCP_CONNECT_TIMEOUT_MS` | MCP 서버 TCP/Unix 연결 단계의 제한 시간 (ms, 기본값: `5000`). `MCP_TIMEOUT`(시작)이나 `MCP_TOOL_TIMEOUT`(호출마다)과는 다릅니다 |
| `MCP_SERVER_CONNECTION_BATCH_SIZE` | 시작할 때 동시에 연결할 로컬(stdio) MCP 서버 수. 서버가 많은 컴퓨터에서 시작 부하를 조절할 때 쓰세요 |
| `MCP_REMOTE_SERVER_CONNECTION_BATCH_SIZE` | 시작할 때 동시에 연결할 원격(HTTP/SSE) MCP 서버 수. 네트워크 지연을 감안해 로컬 서버와 따로 정합니다 |
| `CLAUDE_CODE_MCP_ALLOWLIST_ENV` | stdio MCP 서버를 안전한 기본 환경만으로 실행하고, 물려받은 환경 변수 대부분을 제거해서 신뢰할 수 없는 서버 프로세스로 인증 정보가 새지 않게 합니다 |
| `MAX_MCP_OUTPUT_TOKENS` | MCP 출력 최대 토큰 수 (기본값: 25000). 출력이 10,000 토큰을 넘으면 경고가 표시됩니다 |
| `API_TIMEOUT_MS` | API 요청 제한 시간 (ms, 기본값: 600000) |
| `API_FORCE_IDLE_TIMEOUT` | 스트리밍 연결의 5분 대기 제한 시간을 바꿉니다. `0`이면 대기 제한을 완전히 끄고, `1`이면 모든 연결에 적용하며, 설정하지 않으면 기본값(자주 멈추는 느리거나 불안정한 게이트웨이에서 자동으로 켜짐)을 씁니다. 느린 API 게이트웨이에 유용합니다 (v2.1.169) |
| `CLAUDE_CODE_CONNECT_TIMEOUT_MS` | **v2.1.186에서 제거됨.** 이 변수는 아무 효과가 없습니다. 대신 `API_TIMEOUT_MS`를 쓰세요. 이전에는 스트리밍 API 요청의 연결, TLS, 응답 헤더 단계 제한 시간을 정했습니다 |
| `CLAUDE_AFK_TIMEOUT_MS` | `askUserQuestionTimeout`이 시간 값으로 설정되어 있을 때, 답하지 않은 AskUserQuestion 창이 자동으로 진행되기까지의 밀리초입니다. v2.1.200부터 기본값은 `askUserQuestionTimeout`이 정하는 `"never"`(자동 진행 안 함)이며, 이 환경 변수는 제한 시간이 켜져 있을 때만 적용됩니다. `0`으로 설정하면 창이 바로 닫힙니다. 질문을 계속 열어 두려면 `askUserQuestionTimeout: "never"`를 쓰는 것이 좋습니다 (v2.1.198; v2.1.200에서 기본값 변경) |
| `CLAUDE_AFK_COUNTDOWN_MS` | 답하지 않은 AskUserQuestion 창에서 자동 진행 몇 밀리초 전부터 화면에 카운트다운을 보여 줄지 정합니다 (기본값: `20000` / 20초) (v2.1.198) |
| `BASH_MAX_TIMEOUT_MS` | Bash 명령 제한 시간 |
| `BASH_MAX_OUTPUT_LENGTH` | bash 출력 최대 길이 |
| `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE` | 자동 압축 기준 비율(1-100)입니다. 기본값은 약 95%입니다. 더 일찍 압축하려면 낮게(예: `50`) 설정하세요. 95%보다 높은 값은 효과가 없습니다. 현재 사용량은 `/context`로 확인하세요. 예: `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE=50 claude` |
| `CLAUDE_CODE_MAX_CONTEXT_TOKENS` | Claude Code가 현재 모델의 맥락 창 크기로 간주하는 값을 바꿉니다. `DISABLE_COMPACT`도 설정되어 있을 때만 효과가 있습니다. `ANTHROPIC_BASE_URL`을 통해 연결한 모델의 맥락 창이 그 이름에 맞는 기본 크기와 다를 때 쓰세요 |
| `CLAUDE_BASH_MAINTAIN_PROJECT_WORKING_DIR` | `1`로 설정하면 Bash나 PowerShell 명령이 끝날 때마다 **원래 작업 폴더로 돌아갑니다**. 기본적으로는 명령 안에서 바꾼 폴더가 다음 명령까지 유지되는데, 이 변수는 매번 원래 폴더로 되돌립니다 |
| `CLAUDE_CODE_DISABLE_BACKGROUND_TASKS` | 백그라운드 작업 끄기 (`1`이면 끔) |
| `CLAUDE_CODE_DISABLE_BG_SHELL_PRESSURE_REAP` | `1`로 설정하면 메모리가 부족할 때 쉬고 있는 백그라운드 셸 명령을 자동으로 정리하지 않습니다. 설정하지 않으면 Claude Code가 메모리가 부족할 때 쉬고 있는 백그라운드 셸을 자동으로 정리해 자원을 확보합니다 |
| `CLAUDE_CODE_DISABLE_BG_EXIT_HANDOFF` | `1`로 설정하면 감독 기능이 백그라운드 세션의 프로세스를 멈추거나, 다시 시작하거나, 업데이트할 때 그 세션에서 실행 중인 백그라운드 셸 명령, 동적 워크플로, 백그라운드 하위 에이전트도 멈춥니다. 기본적으로는 세션의 다음 프로세스로 넘겨집니다 (v2.1.198) |
| `CLAUDE_CODE_DISABLE_ADVISOR_TOOL` | `1`로 설정하면 조언자 도구와 `/advisor` 명령을 끕니다. 조언자를 쓰지 않는 것과 같은 환경 변수 방식입니다. 조언자 설정은 `advisorModel`과 함께 쓰세요 (최소 v2.1.98) |
| `CLAUDE_CODE_DISABLE_AGENT_VIEW` | `1`로 설정하면 백그라운드 에이전트와 에이전트 보기(`claude agents`, `--bg`, `/background`, 필요할 때 켜지는 감독 기능)를 끕니다. `disableAgentView` 설정과 같은 환경 변수 방식입니다 |
| `CLAUDE_CODE_DISABLE_EXPLORE_PLAN_AGENTS` | `1`로 설정하면 기본 내장된 Explore와 Plan 하위 에이전트를 끕니다. Claude는 대신 검색 도구나 범용 하위 에이전트로 탐색합니다. 계획 모드는 Explore와 Plan 에이전트를 실행하지 않고 파일을 직접 읽습니다 (v2.1.198) |
| `CLAUDE_CODE_EXPERIMENTAL_AGENT_TEAMS` | 실험 기능인 에이전트 팀을 켭니다 (`1`이면 켬). 세션 안에서 서로 협력하는 하위 에이전트 팀을 만들 수 있습니다. 시작 전용 변수로도 설정할 수 있습니다 — [CLI 시작 플래그](./claude-cli-startup-flags.md#environment-variables) 참고 |
| `CLAUDE_CODE_DISABLE_WORKFLOWS` | `1`로 설정하면 [동적 워크플로](https://code.claude.com/docs/en/workflows)(`/workflows`)와 기본 내장된 워크플로 슬래시 명령을 끕니다. `disableWorkflows` 설정과 같은 환경 변수 방식입니다 |
| `CLAUDE_CODE_ENABLE_AUTO_MODE` | **v2.1.207부터 Bedrock, Vertex AI, Foundry에서 자동 모드를 기본으로 쓸 수 있으므로 더 이상 이 설정이 필요 없습니다.** 이전(v2.1.158–v2.1.206)에는 `1`로 설정해야 그 제공자들에서 [자동 모드](https://code.claude.com/docs/en/permission-modes#eliminate-prompts-with-auto-mode)를 쓸 수 있었습니다. 자동 모드를 끄려면 설정에서 `disableAutoMode: "disable"`을 쓰세요 |
| `CLAUDE_CODE_DISABLE_BUNDLED_SKILLS` | `1`로 설정하면 Claude Code에 기본 내장된 기능(번들 스킬)을 모델에게 숨깁니다. `disableBundledSkills` 설정과 같은 환경 변수 방식입니다 (v2.1.169) |
| `CLAUDE_CODE_DISABLE_ARTIFACT` | `1`로 설정하면 세션 결과물을 claude.ai의 비공개 웹 페이지로 게시하는 [Artifact](https://code.claude.com/docs/en/artifacts) 도구를 끕니다. `disableArtifact` 설정과 같습니다 |
| `CLAUDE_CODE_ARTIFACT_AUTO_OPEN` | `0`으로 설정하면 새 아티팩트를 게시할 때 Claude Code가 브라우저를 자동으로 열지 않습니다. 기존 아티팩트를 다시 게시할 때는 이 설정과 상관없이 브라우저를 열지 않습니다 |
| `ENABLE_TOOL_SEARCH` | MCP 도구 검색 기준값 (예: `auto:5`) |
| `ENABLE_PROMPT_CACHING_1H` | 프롬프트 캐시 유지 시간을 1시간으로 쓰도록 선택합니다. 더 이상 쓰지 않는 `ENABLE_PROMPT_CACHING_1H_BEDROCK`을 대신합니다 |
| `FORCE_PROMPT_CACHING_5M` | 프롬프트 캐시 유지 시간을 5분으로 강제합니다 |
| `CLAUDE_CODE_ENABLE_AWAY_SUMMARY` | 자리 비움 요약(쉬고 있던 세션의 요점 정리)을 거부합니다. 끄려면 `0`으로 설정하세요. `awaySummaryEnabled` 설정과 함께 쓰입니다 (v2.1.110) |
| `DISABLE_PROMPT_CACHING` | 모든 프롬프트 캐싱 끄기 (`1`이면 끔) |
| `DISABLE_PROMPT_CACHING_HAIKU` | Haiku 프롬프트 캐싱 끄기 |
| `DISABLE_PROMPT_CACHING_SONNET` | Sonnet 프롬프트 캐싱 끄기 |
| `DISABLE_PROMPT_CACHING_OPUS` | Opus 프롬프트 캐싱 끄기 |
| `ENABLE_PROMPT_CACHING_1H_BEDROCK` | **더 이상 사용 안 함.** Bedrock에서 1시간 캐시 유지 시간을 요청합니다 (`1`이면 켬). `ENABLE_PROMPT_CACHING_1H`로 대체되었습니다 |
| `CLAUDE_CODE_DISABLE_EXPERIMENTAL_BETAS` | 실험적 베타 기능 끄기 (`1`이면 끔) |
| `CLAUDE_CODE_SHELL` | 자동 셸 감지를 덮어씁니다 |
| `CLAUDE_CODE_FILE_READ_MAX_OUTPUT_TOKENS` | 파일 읽기 기본 토큰 한도를 바꿉니다 |
| `CLAUDE_CODE_GLOB_HIDDEN` | `false`로 설정하면 Claude가 Glob 도구를 쓸 때 점(.)으로 시작하는 파일을 결과에서 뺍니다. 기본으로는 포함됩니다. `@` 파일 자동 완성, `ls`, Grep, Read에는 영향이 없습니다 |
| `CLAUDE_CODE_GLOB_NO_IGNORE` | `false`로 설정하면 Glob 도구가 `.gitignore` 패턴을 따릅니다. 기본적으로 Glob은 gitignore에 있는 파일까지 일치하는 모든 파일을 돌려줍니다. 자체 `respectGitignore` 설정이 있는 `@` 파일 자동 완성에는 영향이 없습니다 |
| `CLAUDE_CODE_GLOB_TIMEOUT_SECONDS` | Glob 파일 찾기의 제한 시간 (초) |
| `CLAUDE_CODE_ENABLE_TASKS` | 세션이 구조화된 Task 도구(`TaskCreate`, `TaskUpdate`, `TaskGet`, `TaskList`)를 쓸지, 예전 `TodoWrite` 도구를 쓸지 정합니다. v2.1.142부터 모든 모드에서 Task 도구가 기본입니다. `TodoWrite`로 되돌리려면 `0`으로 설정하세요 |
| `CLAUDE_CODE_SIMPLE` | `1`로 설정하면 최소한의 시스템 프롬프트와 Bash, 파일 읽기, 파일 수정 도구만으로 실행합니다. 시작 전용 변수로도 설정할 수 있습니다 — [CLI 시작 플래그](./claude-cli-startup-flags.md#environment-variables) 참고 |
| `CLAUDE_CODE_EXIT_AFTER_STOP_DELAY` | 일정 시간(ms) 쉬면 SDK 모드를 자동으로 종료합니다 |
| `CLAUDE_CODE_DISABLE_ADAPTIVE_THINKING` | 적응형 사고 끄기 (`1`이면 끔) |
| `CLAUDE_CODE_DISABLE_THINKING` | 확장 사고를 강제로 끄기 (`1`이면 끔) |
| `DISABLE_INTERLEAVED_THINKING` | 교차 사고(interleaved-thinking) 베타 헤더를 보내지 않게 합니다 (`1`이면 끔) |
| `CLAUDE_CODE_DISABLE_1M_CONTEXT` | 100만 토큰 맥락 창을 가진 모든 모델을 자동 압축으로 20만 토큰 맥락 크기에 묶어 둡니다. v2.1.223부터 (한 모델이 아니라) 모든 100만 토큰 모델에 적용됩니다. 배포 전체에서 100만 토큰 맥락을 끄려면 `1`로 설정하세요 |
| `CLAUDE_CODE_ACCOUNT_UUID` | 인증에 쓸 계정 UUID를 덮어씁니다 |
| `CLAUDE_CODE_DISABLE_GIT_INSTRUCTIONS` | git 관련 시스템 프롬프트 지침을 끕니다 |
| `CLAUDE_CODE_ATTRIBUTION_HEADER` | `0`으로 설정하면 시스템 프롬프트에서 Claude Code 작성자 표시 부분을 뺍니다 |
| `CLAUDE_CODE_NEW_INIT` | `true`로 설정하면 `/init`이 대화형 설정 과정을 진행합니다. 코드베이스를 살펴보기 전에 어떤 파일(CLAUDE.md, 스킬, 훅)을 만들지 묻습니다. 이 설정이 없으면 `/init`은 CLAUDE.md를 자동으로 만듭니다 |
| `CLAUDE_CODE_PLUGIN_SEED_DIR` | 읽기 전용 플러그인 기본 폴더 하나 이상의 경로이며, Unix에서는 `:`, Windows에서는 `;`로 구분합니다. 미리 채워 둔 플러그인을 컨테이너 이미지에 묶어 넣을 때 씁니다. Claude Code는 시작할 때 이 폴더들에서 마켓플레이스를 등록하고, 다시 복제하지 않고 미리 저장된 플러그인을 씁니다 |
| `ENABLE_CLAUDEAI_MCP_SERVERS` | Claude.ai MCP 서버를 켭니다 |
| `CLAUDE_CODE_EFFORT_LEVEL` | 노력 수준을 정합니다: `low`, `medium`, `high`, `xhigh`(Fable 5.x, Opus 5.x, Sonnet 5.x, Haiku 5.x, Opus 4.7, Opus 4.8, v2.1.111+), `max`(노력 수준을 지원하는 모든 모델), `auto`(모델 기본값 사용). `/effort`와 `effortLevel` 설정보다 우선합니다. `maxEffortLevel` 상한이 적용됩니다. 시작 전용 변수로도 설정할 수 있습니다 — [CLI 시작 플래그](./claude-cli-startup-flags.md#environment-variables) 참고 |
| `CLAUDE_EFFORT` | 읽기 전용. Bash 도구 하위 프로세스와 훅 처리기에 현재 노력 수준으로 들어가서, 셸 스크립트와 훅이 현재 수준에 맞춰 동작할 수 있게 합니다(`CLAUDE_CODE_EFFORT_LEVEL`의 짝; v2.1.133). 스킬 파일 안에서는 `${CLAUDE_EFFORT}`를 쓰세요 *(변경 기록에는 있지만 공식 환경 변수 페이지에는 없음 — 읽기 전용이며 사용자가 설정할 수 없음)* |
| `CLAUDE_CODE_ALWAYS_ENABLE_EFFORT` | `1`로 설정하면 원래 노력 수준 선택을 지원하지 않는 모델을 포함해 모든 모델에서 노력 수준 값을 강제로 켭니다. 표준 지원 모델이 아닌 모델에서도 `/effort`와 `effortLevel` 설정이 적용되게 합니다 (v2.1.154) |
| `CLAUDE_CODE_MAX_TURNS` | 멈추기 전까지 에이전트가 진행할 수 있는 최대 턴 수 |
| `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC` | `DISABLE_AUTOUPDATER`, `DISABLE_FEEDBACK_COMMAND`, `DISABLE_ERROR_REPORTING`, `DISABLE_TELEMETRY`를 모두 설정한 것과 같습니다 |
| `CLAUDE_CODE_SKIP_SETTINGS_SETUP` | 처음 실행할 때의 설정 과정을 건너뜁니다 *(공식 문서에 없음 — 확인되지 않음)* |
| `CLAUDE_CODE_PROMPT_CACHING_ENABLED` | 프롬프트 캐싱 동작을 덮어씁니다 *(공식 문서에 없음 — 확인되지 않음)* |
| `CLAUDE_CODE_DISABLE_TOOLS` | 끌 도구 목록을 쉼표로 구분해 적습니다 *(공식 문서에 없음 — 확인되지 않음)* |
| `CLAUDE_CODE_DISABLE_MCP` | 모든 MCP 서버 끄기 (`1`이면 끔) *(공식 문서에 없음 — 확인되지 않음)* |
| `CLAUDE_CODE_MAX_OUTPUT_TOKENS` | 응답당 최대 출력 토큰 수입니다. 기본값과 상한은 모델마다 다르며, 알 수 없는 모델은 기본 32,000, 상한 128,000입니다. 모델별 기본값보다 우선합니다 |
| `CLAUDE_CODE_DISABLE_FAST_MODE` | 빠른 모드를 완전히 끄기 (`1`이면 끔) |
| `CLAUDE_CODE_OPUS_4_6_FAST_MODE_OVERRIDE` | **v2.1.160에서 제거됨** — 이제 이 환경 변수는 아무 효과가 없습니다. 이 변수와 상관없이 빠른 모드는 기본 모델에서 실행됩니다. 이전에는 [빠른 모드](https://code.claude.com/docs/en/fast-mode)를 기본 모델 대신 Claude Opus 4.6으로 고정했습니다 (v2.1.142–v2.1.159) |
| `CLAUDE_CODE_DISABLE_NONSTREAMING_FALLBACK` | `1`로 설정하면 스트리밍 요청이 중간에 실패했을 때 비스트리밍 방식으로 다시 시도하지 않습니다. 스트리밍 오류는 대신 재시도 단계로 넘어갑니다. 프록시나 게이트웨이 때문에 이 대체 방식이 도구를 두 번 실행할 때 유용합니다 (v2.1.83) |
| `CLAUDE_ENABLE_STREAM_WATCHDOG` | 멈춘 스트림을 중단시키는 스트림 대기 감시 기능입니다. v2.1.163부터 기본으로 켜져 있으며, 끄려면 `0`으로 설정하세요 |
| `CLAUDE_CODE_ENABLE_FINE_GRAINED_TOOL_STREAMING` | Anthropic API에서 기본으로 켜져 있습니다 (v2.1.139+). 끄려면 `0`으로 설정하세요 |
| `CLAUDE_CODE_DISABLE_AUTO_MEMORY` | 자동 메모리 끄기 (`1`이면 끔) |
| `CLAUDE_CODE_DISABLE_FILE_CHECKPOINTING` | `/rewind`를 위한 파일 체크포인트 끄기 (`1`이면 끔) |
| `CLAUDE_CODE_DISABLE_ATTACHMENTS` | 첨부 파일 처리 끄기 (`1`이면 끔) |
| `CLAUDE_CODE_DISABLE_CLAUDE_MDS` | CLAUDE.md 파일을 불러오지 않음 (`1`이면 끔) |
| `CLAUDE_CODE_ADDITIONAL_DIRECTORIES_CLAUDE_MD` | 시작할 때 `--add-dir`로 지정한 추가 폴더의 CLAUDE.md 메모리 파일도 불러옵니다 (`1`이면 켬). 시작 전용 변수로도 설정할 수 있습니다 — [CLI 시작 플래그](./claude-cli-startup-flags.md#environment-variables) 참고 |
| `CLAUDE_CODE_DISABLE_POLICY_SKILLS` | 시스템 전체의 관리형 스킬 폴더에서 스킬을 불러오지 않습니다 (`1`이면 끔) |
| `CLAUDE_CODE_RESUME_INTERRUPTED_TURN` | 이전 세션이 턴 도중에 끝났다면 자동으로 이어 갑니다 (`1`이면 켬) |
| `CLAUDE_CODE_RESUME_INTERRUPTED_TURN_MAX_AGE_MS` | 다시 시작할 때 자동으로 이어 갈 중단된 턴의 최대 경과 시간(ms)입니다. 이보다 오래된 턴은 건너뜁니다. `CLAUDE_CODE_RESUME_INTERRUPTED_TURN=1`일 때만 적용됩니다 |
| `CLAUDE_CODE_RESUME_PROMPT` | 중단된 턴을 자동으로 이어 갈 때 처음에 넣는 사용자 지정 프롬프트입니다. 기본값은 내장된 이어 가기 메시지입니다 |
| `CLAUDE_CODE_SAFE_MODE` | `1`로 설정하면 CLAUDE.md, 스킬, 플러그인, 훅, MCP 서버 등 외부 설정을 하나도 불러오지 않고 Claude Code를 시작합니다. `--safe-mode` CLI 플래그와 같습니다. 깨끗한 환경에서 세션을 점검하거나 문제를 해결할 때 유용합니다 |
| `CLAUDE_CODE_SKIP_PROMPT_HISTORY` | `1`로 설정하면 프롬프트 기록과 세션 대화 기록을 디스크에 저장하지 않습니다. 이 변수를 설정하고 시작한 세션은 `--resume`, `--continue`, 위쪽 화살표 기록에 나타나지 않습니다. 일회용 스크립트 세션에 유용합니다 |
| `CLAUDE_CODE_USER_EMAIL` | 인증에 쓸 사용자 이메일을 바로 제공합니다 |
| `CLAUDE_CODE_ORGANIZATION_UUID` | 인증에 쓸 조직 UUID를 바로 제공합니다 |
| `CLAUDE_CONFIG_DIR` | 사용자 지정 설정 폴더 (기본값 `~/.claude` 대신 사용) |
| `CLAUDE_CODE_TMPDIR` | 내부 임시 파일에 쓰는 임시 폴더를 바꿉니다. Claude Code는 이 경로 뒤에 `/claude/`를 붙입니다. 기본값: Unix/macOS는 `/tmp`, Windows는 `os.tmpdir()` |
| `ANTHROPIC_CUSTOM_HEADERS` | API 요청에 붙일 사용자 지정 헤더 (`Name: Value` 형식, 여러 개면 줄바꿈으로 구분) |
| `CLAUDE_CODE_EXTRA_BODY` | 모든 API 요청 본문의 최상위에 합칠 JSON 객체입니다. 업체별 항목(예: 사용자 지정 게이트웨이용 경로 지정 힌트)을 넣을 때 쓰세요 |
| `CLAUDE_CODE_PROPAGATE_TRACEPARENT` | `1`로 설정하면 사용자 지정 프록시를 거칠 때 W3C `traceparent` 헤더를 요청에 그대로 전달해, Claude Code 추적 기록을 상위 원격 측정 시스템과 연결합니다 |
| `ANTHROPIC_FOUNDRY_API_KEY` | Microsoft Foundry 인증용 API 키 |
| `ANTHROPIC_FOUNDRY_BASE_URL` | Foundry 리소스의 기본 URL |
| `ANTHROPIC_FOUNDRY_RESOURCE` | Foundry 리소스 이름 |
| `ANTHROPIC_FOUNDRY_AUTH_TOKEN` | Foundry용 Azure 인증 토큰 (서비스 주체 인증의 대안, v2.1.203+) |
| `AWS_BEARER_TOKEN_BEDROCK` | 인증용 Bedrock API 키 |
| `ANTHROPIC_SMALL_FAST_MODEL` | **더 이상 사용 안 함** — 대신 `ANTHROPIC_DEFAULT_HAIKU_MODEL`을 쓰세요 |
| `ANTHROPIC_SMALL_FAST_MODEL_AWS_REGION` | 더 이상 쓰지 않는 Haiku 등급 모델 덮어쓰기용 AWS 리전 |
| `CLAUDE_CODE_SHELL_PREFIX` | bash 명령 앞에 붙일 명령 접두어 |
| `BASH_DEFAULT_TIMEOUT_MS` | bash 명령의 기본 제한 시간 (ms) |
| `CLAUDE_CODE_SKIP_BEDROCK_AUTH` | Bedrock의 AWS 인증 건너뛰기 (`1`이면 건너뜀) |
| `CLAUDE_CODE_AWS_CHAIN_RESOLVE_TIMEOUT_MS` | Bedrock에서 AWS 인증 정보 체인을 찾는 제한 시간(밀리초)입니다. 인증 정보 출처가 없는 환경에서는 체인이 빨리 실패하도록 낮게(예: `5000`) 설정하세요. 기본값: `60000` (60초) (v2.1.207) |
| `CLAUDE_CODE_DISABLE_BEDROCK_CONTENT_TYPE_GUARD` | `1`로 설정하면 예상치 못한 MIME 유형의 응답을 거부하는 Bedrock 콘텐츠 유형 보호 기능을 끕니다. 게이트웨이가 표준이 아닌 콘텐츠 유형을 돌려주지만 응답 본문은 정상일 때 쓰세요 (v2.1.208) |
| `CLAUDE_CODE_SKIP_FOUNDRY_AUTH` | Foundry의 Azure 인증 건너뛰기 (`1`이면 건너뜀) |
| `CLAUDE_CODE_SKIP_MANTLE_AUTH` | Bedrock Mantle의 AWS 인증 건너뛰기 (예: LLM 게이트웨이를 쓸 때) |
| `CLAUDE_CODE_SKIP_VERTEX_AUTH` | Vertex의 Google 인증 건너뛰기 (`1`이면 건너뜀) |
| `CLAUDE_CODE_PROXY_RESOLVES_HOSTS` | 프록시가 DNS 조회를 하도록 허용 |
| `CLAUDE_CODE_API_KEY_HELPER_TTL_MS` | `apiKeyHelper`의 인증 정보 갱신 주기 (ms) |
| `CLAUDE_CODE_CLIENT_CERT` | mTLS용 클라이언트 인증서 경로 |
| `CLAUDE_CODE_CLIENT_KEY` | mTLS용 클라이언트 개인 키 경로 |
| `CLAUDE_CODE_CLIENT_KEY_PASSPHRASE` | 암호화된 mTLS 키의 암호 |
| `CLAUDE_CODE_CERT_STORE` | TLS 연결에 쓸 CA 인증서 출처를 쉼표로 구분해 적습니다: `bundled`(Claude Code에 함께 들어 있는 Mozilla CA 모음) 및/또는 `system`(OS 신뢰 저장소). 기본값: `bundled,system`. 시스템 저장소를 쓰려면 네이티브 실행 파일 배포판이 필요하며, Node.js 런타임에서는 이 값과 상관없이 함께 들어 있는 모음만 씁니다 (v2.1.101) |
| `CLAUDE_CODE_PLUGIN_GIT_TIMEOUT_MS` | 플러그인 마켓플레이스 git 복제 제한 시간 (ms, 기본값: 120000) |
| `CLAUDE_CODE_PLUGIN_PREFER_HTTPS` | `1`로 설정하면 GitHub `owner/repo` 줄임 형태의 플러그인 출처를 SSH 대신 HTTPS로 복제합니다. 플러그인 설치/업데이트와 `/plugin marketplace add`/`update`에 적용됩니다. `github.com`용 SSH 키가 설정되지 않은 CI 러너나 컨테이너에서 유용합니다 (v2.1.141) |
| `CLAUDE_CODE_PLUGIN_CACHE_DIR` | 플러그인 최상위 폴더를 바꿉니다 |
| `CLAUDE_CODE_DISABLE_OFFICIAL_MARKETPLACE_AUTOINSTALL` | 공식 마켓플레이스를 자동으로 추가하지 않음 (`1`이면 끔) |
| `CLAUDE_CODE_SYNC_PLUGIN_INSTALL` | 첫 질문 전에 플러그인 설치가 끝날 때까지 기다림 (`1`이면 켬) |
| `CLAUDE_CODE_SYNC_PLUGIN_INSTALL_TIMEOUT_MS` | 플러그인 동기 설치 제한 시간 (ms) |
| `CLAUDE_CODE_SYNC_SKILLS` | `1`로 설정하면 첫 질문 전에 스킬 동기화가 끝날 때까지 기다려, 세션이 시작되기 전에 스킬을 최신 상태로 만듭니다 |
| `CLAUDE_CODE_SYNC_SKILLS_INSTALL_TIMEOUT_MS` | 스킬 동기화 중 스킬 설치 단계의 제한 시간 (ms) |
| `CLAUDE_CODE_SYNC_SKILLS_WAIT_TIMEOUT_MS` | `CLAUDE_CODE_SYNC_SKILLS=1`일 때 모든 스킬 동기화가 끝나기를 기다리는 제한 시간 (ms) |
| `CLAUDE_CODE_PLUGIN_KEEP_MARKETPLACE_ON_FAILURE` | `1`로 설정하면 `git pull`이 실패했을 때 지우고 다시 복제하지 않고 기존 마켓플레이스 캐시를 유지합니다. 다시 복제해도 똑같이 실패할 오프라인이나 외부망 차단 환경에서 유용합니다 |
| `CLAUDE_CODE_ENABLE_BACKGROUND_PLUGIN_REFRESH` | 백그라운드 설치가 끝나면 세션의 턴이 바뀔 때 플러그인 상태를 새로 고칩니다 (`1`이면 켬). 이 설정이 없으면 새로 설치한 플러그인은 다음 세션부터 적용됩니다 |
| `CLAUDE_CODE_HIDE_ACCOUNT_INFO` | 화면에서 이메일/조직 정보를 숨깁니다 *(공식 문서에 없음 — 확인되지 않음)* |
| `CLAUDE_CODE_DISABLE_CRON` | 예약/cron 작업 끄기 (`1`이면 끔) |
| `DISABLE_INSTALLATION_CHECKS` | 설치 경고 끄기 |
| `DISABLE_FEEDBACK_COMMAND` | `/feedback` 명령을 끕니다. 예전 이름인 `DISABLE_BUG_COMMAND`도 인정됩니다 |
| `DISABLE_DOCTOR_COMMAND` | `/doctor` 명령 숨기기 (`1`이면 끔) |
| `DISABLE_LOGIN_COMMAND` | `/login` 명령 숨기기 (`1`이면 끔) |
| `DISABLE_LOGOUT_COMMAND` | `/logout` 명령 숨기기 (`1`이면 끔) |
| `DISABLE_UPGRADE_COMMAND` | `/upgrade` 명령 숨기기 (`1`이면 끔) |
| `DISABLE_EXTRA_USAGE_COMMAND` | `/extra-usage` 명령 숨기기 — v2.1.144에서 `/usage-credits`로 이름이 바뀌었지만 이 환경 변수 이름은 그대로입니다 (`1`이면 끔) |
| `DISABLE_INSTALL_GITHUB_APP_COMMAND` | `/install-github-app` 명령 숨기기 (`1`이면 끔) |
| `DISABLE_NON_ESSENTIAL_MODEL_CALLS` | 꾸밈용 문구와 꼭 필요하지 않은 모델 호출을 끕니다 *(공식 문서에 없음 — 확인되지 않음)* |
| `CLAUDE_CODE_DEBUG_LOGS_DIR` | 디버그 로그 파일 경로를 바꿉니다. 이름과 달리 폴더가 아니라 파일 경로입니다. `--debug`, `/debug`, `DEBUG` 환경 변수로 디버그 모드를 따로 켜야 하며, 이 변수만 설정해서는 로그가 기록되지 않습니다. 디버그 모드 켜기와 경로 지정을 한 번에 하려면 `--debug-file`을 쓰세요. 기본값: `~/.claude/debug/<session-id>.txt` |
| `CLAUDE_CODE_DEBUG_LOG_LEVEL` | 최소 디버그 로그 수준 |
| `CLAUDE_AUTO_BACKGROUND_TASKS` | 오래 걸리는 작업을 강제로 자동 백그라운드 처리 (`1`이면 켬) |
| `CLAUDE_CODE_DISABLE_LEGACY_MODEL_REMAP` | Opus 4.0/4.1을 더 새로운 모델로 바꿔 연결하지 않음 (`1`이면 끔) |
| `FALLBACK_FOR_ALL_PRIMARY_MODELS` | 기본 모델뿐 아니라 모든 주 모델에 예비 모델을 적용 (`1`이면 켬) |
| `CCR_FORCE_BUNDLE` | `1`로 설정하면 GitHub 접근이 가능해도 `claude --remote`가 로컬 저장소를 묶어서 올리도록 강제합니다. 시작 전용 변수로도 설정할 수 있습니다 — [CLI 시작 플래그](./claude-cli-startup-flags.md#environment-variables) 참고 |
| `CLAUDE_CODE_GIT_BASH_PATH` | Windows 전용: Git Bash 실행 파일(`bash.exe`) 경로. Git Bash가 설치되어 있지만 PATH에 없을 때 쓰세요 |
| `DISABLE_COST_WARNINGS` | 비용 경고 메시지 끄기 |
| `CLAUDE_CODE_SUBAGENT_MODEL` | 하위 에이전트의 기본 모델 (예: `haiku`, `sonnet`). **v2.1.238부터 (호환되지 않는 변경):** 덮어쓰기에서 기본값으로 바뀌었습니다 — 모델을 직접 지정한 에이전트 정의와 모델을 직접 넘기는 하위 에이전트 도구 호출이 이제 이 변수보다 우선합니다 |
| `CLAUDE_CODE_FORWARD_SUBAGENT_TEXT` | `1`로 설정하면 하위 에이전트의 스트리밍 텍스트 출력을 실시간으로 상위 세션에 전달합니다. 기본적으로 하위 에이전트 출력은 하위 에이전트가 끝날 때까지 모아 둡니다. v2.1.219부터 2단계 이상 중첩된 하위 에이전트에서도 전달됩니다 (v2.1.211) |
| `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB` | `1`로 설정하면 하위 프로세스 환경(Bash 도구, 훅, MCP stdio 서버)에서 Anthropic과 클라우드 제공자의 인증 정보를 제거합니다. 하위 프로세스가 API 키를 물려받지 않아야 할 때 다중 방어용으로 쓰세요 (v2.1.83) |
| `CLAUDE_CODE_SCRIPT_CAPS` | `CLAUDE_CODE_SUBPROCESS_ENV_SCRUB`가 설정되어 있을 때, 특정 스크립트를 세션당 몇 번까지 실행할 수 있는지 제한하는 JSON 객체입니다. 키는 명령 텍스트에서 찾을 부분 문자열이고, 값은 정수 호출 한도입니다. 예를 들어 `{"deploy.sh": 2}`는 `deploy.sh`를 최대 두 번까지만 실행하게 합니다. 부분 문자열로 맞춰 보며, `xargs`나 `find -exec`로 실행 중에 늘어나는 호출은 감지하지 못합니다 — 다중 방어용 통제 수단입니다 |
| `CLAUDE_CODE_PERFORCE_MODE` | `1`로 설정하면 Perforce를 고려한 쓰기 보호를 켭니다. 설정하면 대상 파일에 소유자 쓰기 권한이 없을 때(Perforce는 `p4 edit`으로 열기 전까지 동기화된 파일의 이 권한을 해제함) Edit, Write, NotebookEdit가 `p4 edit <file>` 안내와 함께 실패합니다. Claude Code가 Perforce 변경 추적을 우회하지 못하게 막습니다 (v2.1.98) |
| `CLAUDE_CODE_PROCESS_WRAPPER` | 시작할 때 Claude Code 프로세스를 감싸서 실행합니다. 래퍼 실행 파일과 인수를 지정하면 Claude Code가 마지막 인수로 붙습니다. 성능 분석 도구, 샌드박스, 추적에 유용합니다 (예: `CLAUDE_CODE_PROCESS_WRAPPER="strace -e trace=file"`) |
| `CLAUDE_CODE_MAX_RETRIES` | API 요청 재시도 횟수를 바꿉니다 (기본값: 10) |
| `CLAUDE_CODE_RETRY_WATCHDOG` | 용량 문제가 아닌 API 오류의 재시도 횟수를 300으로 올립니다. 용량 오류에는 여전히 표준 재시도 한도(`CLAUDE_CODE_MAX_RETRIES`, 기본값: 10)가 적용됩니다 (v2.1.199) |
| `CLAUDE_CODE_MAX_TOOL_USE_CONCURRENCY` | 동시에 실행할 수 있는 읽기 전용 도구 최대 수 (기본값: 10) |
| `CLAUDE_CODE_MAX_WEB_SEARCHES_PER_SESSION` | 세션당 허용되는 최대 웹 검색 수 (기본값: `200`). 긴 에이전트 세션에서 도구 사용이 폭주하지 않게 막습니다. v2.1.290부터 이 한도는 `CLAUDE_CODE_WEB_SEARCH_REFILLS_PER_HOUR` 비율로 매시간 다시 채워집니다 |
| `CLAUDE_CODE_MAX_SUBAGENTS_PER_SESSION` | 세션당 만들 수 있는 최대 하위 에이전트 수 (기본값: `200`). 깊게 중첩된 에이전트 워크플로에서 자원이 바닥나지 않게 막습니다 |
| `CLAUDE_CODE_MAX_CONCURRENT_SUBAGENTS` | 동시에 실행되는 최대 하위 에이전트 수 (기본값: `20`). 병렬 에이전트 수를 제한하며, 넘치는 에이전트는 대기했다가 자리가 나면 실행됩니다 (v2.1.217) |
| `CLAUDE_CODE_MAX_SUBAGENT_SPAWN_DEPTH` | 하위 에이전트의 최대 중첩 깊이 (v2.1.219부터 기본값: `3`). 깊이 한도에 도달한 하위 에이전트는 더 이상 하위 에이전트를 만들 수 없습니다 (v2.1.217) |
| `CLAUDE_AGENT_SDK_DISABLE_BUILTIN_AGENTS` | SDK 모드에서 기본 내장 하위 에이전트 유형 끄기 (`1`이면 끔) |
| `CLAUDE_AGENT_SDK_MCP_NO_PREFIX` | SDK 모드에서 MCP 도구에 `mcp__<server>__` 접두어를 붙이지 않음 (`1`이면 켬) |
| `CLAUDE_ASYNC_AGENT_STALL_TIMEOUT_MS` | 백그라운드 하위 에이전트의 멈춤 제한 시간 (ms, 기본값: 600000 / 10분). 이 시간 동안 아무 출력이 없으면 하위 에이전트를 종료합니다 |
| `MCP_CONNECTION_NONBLOCKING` | `-p` 모드에서 `true`로 설정하면 MCP 연결 대기를 완전히 건너뜁니다. 가장 느린 서버를 기다리며 멈추지 않고, `--mcp-config` 서버 연결을 5초로 제한합니다 |
| `CLAUDE_CODE_MCP_AUTO_BACKGROUND_MS` | 느린 MCP 도구 호출을 자동으로 백그라운드로 넘기기까지의 시간(밀리초) (기본값: `120000` / 2분). 이 기준을 넘는 MCP 호출은 에이전트 턴을 막지 않고 백그라운드에서 계속 실행됩니다 |
| `CLAUDE_CODE_MCP_TOOL_IDLE_TIMEOUT` | MCP 도구 호출의 대기 제한 시간 (ms). 이 시간 안에 스트리밍 응답이 없으면 도구 호출을 취소합니다. 게이트웨이나 MCP 서버가 아무 말 없이 멈출 때 쓰세요 — 전체 경과 시간 한도인 `MCP_TOOL_TIMEOUT`과는 다릅니다 (v2.1.187) |
| `CLAUDE_CODE_SESSIONEND_HOOKS_TIMEOUT_MS` | SessionEnd 훅 제한 시간 (ms) (고정된 1.5초 한도를 대신함) |
| `CLAUDE_CODE_STOP_HOOK_BLOCK_CAP` | Stop 훅이 세션 종료를 막을 수 있는 최대 횟수 (기본값: `8`). 이 횟수만큼 막은 뒤에는 훅 종료 코드와 상관없이 세션이 끝납니다 |
| `CLAUDE_CODE_DISABLE_FEEDBACK_SURVEY` | 피드백 설문 창 끄기 (`1`이면 끔) |
| `CLAUDE_CODE_ENABLE_FEEDBACK_SURVEY_FOR_OTEL` | `1`로 설정하면 Anthropic으로 가는 필수가 아닌 통신이 막혀 있을 때, 세션 품질 설문을 자체 OpenTelemetry 수집기로 보냅니다. 설문 평가는 설정한 수집기에 OTEL 이벤트로만 보내지며, Anthropic에는 설문 데이터가 전혀 가지 않습니다. `CLAUDE_CODE_DISABLE_NONESSENTIAL_TRAFFIC`, `DISABLE_TELEMETRY`, `DO_NOT_TRACK` 중 하나가 설정되어 있을 때 적용되며, 그렇지 않으면 효과가 없습니다. `CLAUDE_CODE_DISABLE_FEEDBACK_SURVEY`와 조직의 제품 피드백 정책이 우선합니다 (v2.1.136) |
| `CLAUDE_CODE_DISABLE_TERMINAL_TITLE` | 터미널 제목 바꾸기 끄기 (`1`이면 끔) |
| `CLAUDE_CODE_TMUX_TRUECOLOR` | `1`로 설정하면 tmux 안에서 24비트 트루컬러 출력을 허용합니다. tmux는 따로 설정하지 않으면 트루컬러 제어 문자를 전달하지 않기 때문에, 기본적으로 Claude Code는 `$TMUX`가 설정되어 있으면 256색으로 제한합니다. `~/.tmux.conf`에 `set -ga terminal-overrides ',*:Tc'`를 추가한 뒤 이 값을 설정하세요 |
| `CLAUDE_CODE_NO_FLICKER` | `1`로 설정하면 깜빡임 없는 전체 화면 표시를 켭니다. 전체 화면을 다시 그릴 때의 깜빡임을 없앱니다 (v2.1.88) |
| `CLAUDE_CODE_ALT_SCREEN_FULL_REPAINT` | `1`로 설정하면 전체 화면 표시에서 매 프레임마다 화면 전체를 다시 그립니다. 특이한 터미널 에뮬레이터에서 부분 다시 그리기 때문에 화면이 깨질 때 쓰세요 |
| `CLAUDE_CODE_DISABLE_ALTERNATE_SCREEN` | `1`로 설정하면 전체 화면 표시를 끄고 예전 메인 화면 방식을 씁니다. 대화가 터미널 자체의 스크롤 기록에 남아서 `Cmd+f`와 tmux 복사 모드를 평소처럼 쓸 수 있습니다. `CLAUDE_CODE_NO_FLICKER`와 `tui` 설정보다 우선합니다. `/tui default`로도 바꿀 수 있습니다 (v2.1.132) |
| `CLAUDE_CODE_FORCE_SYNC_OUTPUT` | `1`로 설정하면 터미널이 지원하지만 자동으로 감지되지 않을 때 DEC private mode 2026 동기화 출력을 강제로 켭니다. BSU/ESU를 지원하지만 기능 확인 요청에 답하지 않는 Emacs `eat` 같은 에뮬레이터에 유용합니다. tmux에서는 효과가 없습니다 (v2.1.129) |
| `CLAUDE_CODE_SCROLL_SPEED` | 전체 화면 표시에서 마우스 휠 스크롤 배율입니다. 더 빨리 스크롤하려면 높이고, 더 세밀하게 조절하려면 낮추세요 |
| `CLAUDE_CODE_DISABLE_VIRTUAL_SCROLL` | `1`로 설정하면 전체 화면 표시에서 가상 스크롤을 끄고 대화 기록의 모든 메시지를 그립니다. 전체 화면 모드에서 스크롤할 때 메시지가 있어야 할 곳이 비어 보이면 쓰세요 |
| `CLAUDE_CODE_DISABLE_MOUSE` | `1`로 설정하면 전체 화면 표시에서 마우스 추적을 끕니다. 마우스 이벤트가 터미널 멀티플렉서나 접근성 도구와 충돌할 때 유용합니다 |
| `CLAUDE_CODE_DISABLE_MOUSE_CLICKS` | `1`로 설정하면 전체 화면 표시에서 휠 스크롤은 유지하면서 마우스 클릭 동작만 끕니다. 마우스 추적 전체를 끄는 것(`CLAUDE_CODE_DISABLE_MOUSE`)과 달리 클릭 이벤트만 막습니다. 터미널의 텍스트 선택이나 외부 접근성 도구가 앱 안의 마우스 클릭과 충돌할 때 유용합니다 |
| `CLAUDE_CODE_HIDE_CWD` | `1`로 설정하면 Claude Code 시작 로고 배너에서 현재 작업 폴더를 숨깁니다. 화면 녹화, 시연, 공유 세션에서 작업 폴더 경로로 컴퓨터나 프로젝트 구조 정보가 드러나는 것을 막을 때 유용합니다 (v2.1.119) |
| `CLAUDE_CODE_ACCESSIBILITY` | `1`로 설정하면 화면 낭독기와 접근성 도구를 위해 터미널 자체 커서를 계속 보이게 합니다 |
| `CLAUDE_AX_SCREEN_READER` | `1`로 설정하면 화면 낭독기에 맞춘 출력(장식용 테두리나 애니메이션 없는 단순 텍스트)을 보여 줍니다. `0`으로 설정하면 `axScreenReader` 설정이 `true`여도 화면 낭독기 모드를 강제로 끕니다. `--ax-screen-reader` CLI 플래그가 우선합니다 (v2.1.181+) |
| `CLAUDE_CODE_NATIVE_CURSOR` | `1`로 설정하면 Claude Code의 자체 커서 문자 대신 입력 위치에 터미널 자체 커서를 보여 줍니다 |
| `CLAUDE_CODE_SYNTAX_HIGHLIGHT` | `0`으로 설정하면 diff 출력의 문법 강조 색상을 끕니다 |
| `CLAUDE_CODE_IDE_SKIP_AUTO_INSTALL` | IDE 확장 프로그램 자동 설치 건너뛰기 (`1`이면 건너뜀) |
| `CLAUDE_CODE_AUTO_CONNECT_IDE` | IDE 자동 연결 동작을 덮어씁니다 |
| `CLAUDE_CODE_IDE_HOST_OVERRIDE` | 연결할 IDE 호스트 주소를 덮어씁니다 |
| `CLAUDE_CODE_IDE_SKIP_VALID_CHECK` | IDE 잠금 파일 검사 건너뛰기 (`1`이면 건너뜀) |
| `CLAUDE_CODE_OTEL_HEADERS_HELPER_DEBOUNCE_MS` | OTel 헤더 도우미 스크립트의 연속 호출 방지 간격 (ms) |
| `CLAUDE_CODE_OTEL_FLUSH_TIMEOUT_MS` | OpenTelemetry 데이터 내보내기 제한 시간 (ms) |
| `CLAUDE_CODE_OTEL_SHUTDOWN_TIMEOUT_MS` | OpenTelemetry 종료 제한 시간 (ms) |
| `CLAUDE_ENABLE_BYTE_WATCHDOG` | `1`로 설정하면 바이트 단위 스트리밍 대기 감시 기능을 강제로 켜고, `0`이면 강제로 끕니다. 설정하지 않으면 Anthropic API 연결에서는 기본으로 켜져 있습니다. 바이트 감시 기능은 `CLAUDE_STREAM_IDLE_TIMEOUT_MS`로 정한 시간(최소 5분) 동안 한 바이트도 들어오지 않으면 연결을 끊으며, 이벤트 단위 감시 기능과는 별개입니다 |
| `CLAUDE_ENABLE_BYTE_WATCHDOG_BEDROCK` | `1`로 설정하면 Bedrock 연결에 바이트 단위 스트리밍 대기 감시 기능을 켭니다. 기본적으로 Bedrock에서는 바이트 감시 기능이 꺼져 있습니다. 제한 시간은 `CLAUDE_STREAM_IDLE_TIMEOUT_MS`로 정하세요 |
| `CLAUDE_STREAM_IDLE_TIMEOUT_MS` | 스트리밍 대기 감시 기능의 제한 시간 (ms). 감시 기능은 두 가지입니다: **바이트 단위**(기본값이자 최솟값 `300000` / 5분, 한 바이트도 들어오지 않으면 끊음)와 **이벤트 단위**(기본값 `90000` / 90초, 최솟값 없음, SSE 이벤트가 오지 않으면 끊음). 바이트 감시 기능은 Anthropic API 연결에서 기본으로 켜져 있으며 `CLAUDE_ENABLE_BYTE_WATCHDOG`로 조절합니다. 오래 걸리는 도구나 느린 네트워크 때문에 너무 일찍 시간 초과 오류가 나면 이벤트 제한 시간을 늘리세요 |
| `OTEL_LOG_TOOL_DETAILS` | `1`로 설정하면 OpenTelemetry 이벤트에 `tool_parameters`를 포함합니다. 개인정보 보호를 위해 기본으로는 빠져 있습니다 (v2.1.85) |
| `CLAUDE_CODE_OTEL_CONTENT_MAX_LENGTH` | OpenTelemetry 이벤트 데이터의 최대 내용 길이 (바이트, 기본값: `61440` / 60 KB). 데이터가 너무 커지지 않도록 큰 도구 입력, 출력, 메시지 본문을 OTel 이벤트로 보내기 전에 자릅니다 |
| `OTEL_LOG_RAW_API_BODIES` | `1`로 설정하면 API 요청과 응답 본문 전체를 OpenTelemetry 로그 이벤트로 보냅니다. 개인정보 보호와 데이터 크기 때문에 기본으로는 빠져 있습니다. 게이트웨이나 프록시에서 디버깅할 때 유용합니다 |
| `OTEL_RESOURCE_ATTRIBUTES` | Claude Code가 보내는 모든 OpenTelemetry 지표 데이터에 리소스 속성으로 붙일, 쉼표로 구분한 `key=value` 쌍입니다. 수집기에서 걸러 볼 수 있도록 모든 지표에 환경이나 배포 이름표(예: `environment=production,team=platform`)를 붙일 때 쓰세요 (v2.1.162) |
| `OTEL_LOG_USER_PROMPTS` | `1`로 설정하면 OpenTelemetry LLM 요청 구간에 `user_system_prompt` 항목을 포함합니다. 개인정보 보호를 위해 기본으로는 빠져 있습니다 — 사용자 프롬프트에는 민감한 정보가 있을 수 있으니, OTel 수집기를 직접 관리하고 관련 정책이 마련되어 있을 때만 켜세요 |
| `OTEL_LOG_ASSISTANT_RESPONSES` | `1`로 설정하면 OpenTelemetry 로그 이벤트에 모델 응답 텍스트를 포함합니다. 개인정보 보호와 데이터 크기 때문에 기본으로는 빠져 있습니다. OTel 수집기를 직접 관리하고 모델 출력 처리 정책이 있을 때만 쓰세요 |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | 지표와 로그를 보낼 OpenTelemetry 수집기 주소 URL. [모니터링](https://code.claude.com/docs/en/monitoring-usage) 참고 |
| `OTEL_EXPORTER_OTLP_HEADERS` | 수집기 인증을 위한 OpenTelemetry 내보내기 헤더 (`Name=Value` 형식, 쉼표로 구분) |
| `OTEL_LOG_TOOL_CONTENT` | `1`로 설정하면 도구 입력과 출력 전체를 OpenTelemetry 로그 이벤트로 보냅니다. 개인정보 보호를 위해 기본으로는 빠져 있습니다 |
| `OTEL_METRICS_EXPORTER` | OpenTelemetry 지표 내보내기 유형 (예: `otlp`). [모니터링](https://code.claude.com/docs/en/monitoring-usage) 참고 |
| `OTEL_TRACES_EXPORTER` | OpenTelemetry 추적 내보내기 유형 (예: `otlp`). [모니터링](https://code.claude.com/docs/en/monitoring-usage) 참고 |
| `OTEL_METRICS_INCLUDE_ENTRYPOINT` | `1`로 설정하면 모든 OpenTelemetry 지표 데이터에 세션 진입 방식(예: 대화형, `-p`, SDK)을 이름표로 붙입니다. Claude Code를 어떻게 실행했는지에 따라 지표를 나눠 볼 때 유용합니다 (v2.1.161) |
| `OTEL_ATTRIBUTE_VALUE_LENGTH_LIMIT` | OpenTelemetry 속성 값의 최대 길이 (바이트). 이 한도를 넘는 속성 값은 잘립니다. 큰 속성 값을 가진 구간을 보낼 때 메모리와 데이터 크기를 제한하려면 쓰세요 |
| `OTEL_METRICS_INCLUDE_ACCOUNT_UUID` | `1`로 설정하면 모든 OpenTelemetry 지표 데이터에 인증된 계정 UUID를 이름표로 붙입니다 |
| `OTEL_METRICS_INCLUDE_SESSION_ID` | `1`로 설정하면 모든 OpenTelemetry 지표 데이터에 세션 ID를 이름표로 붙입니다 |
| `OTEL_METRICS_INCLUDE_VERSION` | `1`로 설정하면 모든 OpenTelemetry 지표 데이터에 Claude Code 버전을 이름표로 붙입니다 |
| `OTEL_METRICS_INCLUDE_RESOURCE_ATTRIBUTES` | `1`로 설정하면 `OTEL_RESOURCE_ATTRIBUTES`의 키/값 쌍을 모든 지표 데이터의 분류 기준으로 올립니다 |
| `CLAUDE_CODE_OTEL_DIAG_STDERR` | `1`로 설정하면 OpenTelemetry SDK 진단 출력을 stderr로 내보냅니다. 수집기 연결이나 내보내기 설정 문제를 해결할 때 쓰세요 |
| `CLAUDE_CODE_FORK_SUBAGENT` | 분기(fork)된 하위 에이전트는 **기본으로 켜져 있습니다**. 끄려면 `0`으로 설정하세요. 분기된 하위 에이전트는 메인 에이전트의 맥락을 공유하지 않고 격리된 하위 프로세스에서 실행됩니다 |
| `CLAUDE_CODE_MCP_SERVER_NAME` | MCP 서버 이름으로, `headersHelper` 스크립트에 환경 변수로 전달되어 서버별 인증 헤더를 만들 수 있게 합니다 *(v2.1.85 변경 기록에 있으며, 아직 공식 환경 변수 페이지에는 없음)* |
| `CLAUDE_CODE_MCP_SERVER_URL` | MCP 서버 URL로, `CLAUDE_CODE_MCP_SERVER_NAME`과 함께 `headersHelper` 스크립트에 환경 변수로 전달됩니다 *(v2.1.85 변경 기록에 있으며, 아직 공식 환경 변수 페이지에는 없음)* |
| `ANTHROPIC_DEFAULT_OPUS_MODEL` | Opus 모델 별칭을 덮어씁니다 (예: `claude-opus-4-6[1m]`) |
| `ANTHROPIC_DEFAULT_OPUS_MODEL_NAME` | Bedrock/Vertex/Foundry에서 고정된 모델을 쓸 때 `/model` 선택 화면의 Opus 항목 이름을 바꿉니다. 기본값은 모델 ID입니다 |
| `ANTHROPIC_DEFAULT_OPUS_MODEL_DESCRIPTION` | `/model` 선택 화면의 Opus 항목 설명을 바꿉니다. 기본값은 `Custom model (<model-id>)`입니다 |
| `ANTHROPIC_DEFAULT_OPUS_MODEL_SUPPORTED_CAPABILITIES` | 고정된 Opus 모델의 기능 감지를 덮어씁니다. 쉼표로 구분한 값(예: `effort,thinking`)입니다. 자동 감지로 확인할 수 없는 기능을 고정 모델이 지원할 때 필요합니다 |
| `ANTHROPIC_DEFAULT_SONNET_MODEL` | Sonnet 모델 별칭을 덮어씁니다 (예: `claude-sonnet-4-6`) |
| `ANTHROPIC_DEFAULT_SONNET_MODEL_NAME` | Bedrock/Vertex/Foundry에서 고정된 모델을 쓸 때 `/model` 선택 화면의 Sonnet 항목 이름을 바꿉니다. 기본값은 모델 ID입니다 |
| `ANTHROPIC_DEFAULT_SONNET_MODEL_DESCRIPTION` | `/model` 선택 화면의 Sonnet 항목 설명을 바꿉니다. 기본값은 `Custom model (<model-id>)`입니다 |
| `ANTHROPIC_DEFAULT_SONNET_MODEL_SUPPORTED_CAPABILITIES` | 고정된 Sonnet 모델의 기능 감지를 덮어씁니다. 쉼표로 구분한 값(예: `effort,thinking`)입니다. 자동 감지로 확인할 수 없는 기능을 고정 모델이 지원할 때 필요합니다 |
| `ANTHROPIC_DEFAULT_FABLE_MODEL` | Fable 모델 별칭을 덮어씁니다 (예: `claude-fable-5`) |
| `ANTHROPIC_DEFAULT_FABLE_MODEL_NAME` | Bedrock/Vertex/Foundry에서 고정된 모델을 쓸 때 `/model` 선택 화면의 Fable 항목 이름을 바꿉니다. 기본값은 모델 ID입니다 |
| `ANTHROPIC_DEFAULT_FABLE_MODEL_DESCRIPTION` | `/model` 선택 화면의 Fable 항목 설명을 바꿉니다. 기본값은 `Custom model (<model-id>)`입니다 |
| `ANTHROPIC_DEFAULT_FABLE_MODEL_SUPPORTED_CAPABILITIES` | 고정된 Fable 모델의 기능 감지를 덮어씁니다. 쉼표로 구분한 값(예: `effort,thinking`)입니다. 자동 감지로 확인할 수 없는 기능을 고정 모델이 지원할 때 필요합니다 |
| `MAX_THINKING_TOKENS` | 응답당 최대 확장 사고 토큰 수입니다. `0`으로 설정하면 Anthropic API에서 확장 사고를 완전히 끕니다(`--thinking disabled`와 같음). 고정된 사고 예산을 쓸 때만 적용되며, 적응형 사고 모델(Opus 4.7+)에서는 대신 노력 수준이 사고 깊이를 정합니다 |
| `CLAUDE_CODE_AUTO_COMPACT_WINDOW` | 자동 압축 계산에 쓰는 맥락 용량(토큰)을 정합니다. 기본값은 모델의 맥락 창(표준 20만, 확장 맥락 모델은 100만)입니다. 100만 토큰 모델을 압축 기준상 50만으로 취급하려면 더 낮은 값(예: `500000`)을 쓰세요. 실제 맥락 창보다 커질 수 없습니다. `CLAUDE_AUTOCOMPACT_PCT_OVERRIDE`는 이 값에 대한 비율로 적용됩니다. 이 값을 설정하면 압축 기준이 상태 표시줄의 `used_percentage`와 따로 움직입니다 |
| `DISABLE_AUTO_COMPACT` | 자동 맥락 압축 끄기 (`1`이면 끔). 직접 실행하는 `/compact`는 계속 동작합니다 |
| `DISABLE_COMPACT` | 자동과 수동을 포함한 모든 압축 끄기 (`1`이면 끔) |
| `CLAUDE_CODE_ENABLE_PROMPT_SUGGESTION` | 프롬프트 추천 켜기 |
| `CLAUDE_CODE_PLAN_MODE_REQUIRED` | 세션에서 계획 모드를 필수로 요구 |
| `CLAUDE_CODE_TEAM_NAME` | 에이전트 팀의 팀 이름 |
| `CLAUDE_CODE_TASK_LIST_ID` | 작업 연동용 작업 목록 ID |
| `CLAUDE_ENV_FILE` | 사용자 지정 환경 파일 경로 |
| `FORCE_AUTOUPDATE_PLUGINS` | 플러그인 자동 업데이트 강제 (`1`이면 켬) |
| `HTTP_PROXY` | 네트워크 요청용 HTTP 프록시 URL |
| `HTTPS_PROXY` | 네트워크 요청용 HTTPS 프록시 URL |
| `NO_PROXY` | 프록시를 거치지 않을 호스트 목록 (쉼표로 구분) |
| `MCP_TOOL_TIMEOUT` | MCP 도구 실행 제한 시간 (ms) |
| `MCP_CLIENT_SECRET` | MCP OAuth 클라이언트 비밀 값 |
| `MCP_OAUTH_CALLBACK_PORT` | MCP OAuth 콜백 포트 |
| `IS_DEMO` | 시연 모드 켜기 |
| `SLASH_COMMAND_TOOL_CHAR_BUDGET` | 슬래시 명령 도구 출력에 허용하는 글자 수 |
| `TASK_MAX_OUTPUT_LENGTH` | 백그라운드 작업 결과의 최대 출력 길이 (바이트). 이 한도를 넘는 결과는 잘립니다 |
| `MAX_STRUCTURED_OUTPUT_RETRIES` | 구조화된 출력(스키마로 제한된 도구 호출)이 검사를 통과하지 못했을 때의 최대 재시도 횟수. 기본값: `3` |
| `DEBUG` | `claude:*` 또는 다른 디버그 이름 공간으로 설정하면 자세한 디버그 로그를 켭니다. 대부분의 경우 `--debug` 플래그와 같습니다 |
| `FORCE_HYPERLINK` | `1`로 설정하면 지원 여부를 명시적으로 알리지 않은 터미널에서도 OSC 8 하이퍼링크 표시를 강제합니다. `0`, `false`, `no`, `off`로 설정하면 지원하는 터미널에서도 하이퍼링크를 끕니다 (v2.1.314) |
| `DISABLE_GROWTHBOOK` | `1`로 설정하면 GrowthBook 기능 플래그 클라이언트를 꺼서 기능 플래그 CDN으로의 외부 호출을 막습니다. 외부망 차단 또는 방화벽 제한 환경에서 유용합니다 |
| `DISABLE_PROMPT_CACHING_FABLE` | `1`로 설정하면 Fable 모델 요청에 대해서만 프롬프트 캐싱을 끕니다 |
| `CLAUDE_CODE_FORCE_STRIKETHROUGH` | `1`로 설정하면 지원 여부가 확인되지 않은 터미널에서도 diff 출력의 삭제된 줄에 취소선 표시를 강제로 켭니다 |
| `CLAUDE_DISABLE_ADOPT` | `1`로 설정하면 같은 터미널에서 실행 중일 수 있는 기존 `claude` 프로세스를 Claude Code가 이어받지 않게 합니다. 프로세스 이어받기가 예상치 못한 동작을 일으키는 환경에서 씁니다 |
| `CLAUDE_CODE_PRINT_BG_WAIT_CEILING_MS` | 백그라운드 작업이 출력을 낼 때까지 기다리다가 대기 표시를 보여 주기 전까지의 최대 시간 (ms). 백그라운드 작업이 아직 실행 중이라고 사용자에게 알리기 전에 Claude Code가 조용히 기다리는 시간을 정합니다 |
| `CLAUDE_CODE_TEAM_TEARDOWN_PARK_TIMEOUT_MS` | 팀원을 대기시키며 에이전트 팀을 정리할 때의 제한 시간 (ms). 리더 에이전트가 다음으로 넘어가기 전에 팀원들의 정리가 끝나기를 얼마나 기다릴지 정합니다 |
| `CLAUDE_CODE_SIMPLE_SYSTEM_PROMPT` | 시스템 프롬프트 길이 방식을 덮어씁니다. `1`은 짧은/최소 시스템 프롬프트를 강제하고, `0`, `false`, `no`, `off`는 전체 시스템 프롬프트를 강제합니다. 설정하지 않으면 세션 유형에 따라 자동으로 고릅니다 (v2.1.312) |
| `CLAUDE_CODE_ENABLE_APPEND_SUBAGENT_PROMPT` | `1`로 설정하면 상위 에이전트의 시스템 프롬프트를 각 하위 에이전트의 시스템 프롬프트 뒤에 붙입니다. 설정하지 않으면 하위 에이전트는 자기 프롬프트만 받습니다 |
| `CLAUDE_CODE_SKIP_FAST_MODE_ORG_CHECK` | `1`로 설정하면 빠른 모드를 쓸 수 있는지 판단하는 조직 단위 확인을 건너뜁니다. 조직 상태 확인 주소에 접속할 수 없고 빠른 모드를 항상 쓸 수 있는 것으로 취급해야 하는 환경에서 쓰세요 |
| `CLAUDE_CODE_USE_ANTHROPIC_AWS` | `1`로 설정하면 API 요청에 AWS의 Claude Platform을 씁니다. `ANTHROPIC_AWS_API_KEY`와 `ANTHROPIC_AWS_WORKSPACE_ID`가 필요합니다 |
| `CLAUDE_CODE_SKIP_ANTHROPIC_AWS_AUTH` | `1`로 설정하면 AWS의 Claude Platform을 쓸 때 인증을 건너뜁니다. 인증 정보를 외부에서 넣어 주는 환경에서 쓰세요 |
| `CLAUDE_CODE_SKIP_AWS_CRED_CACHE` | `1`로 설정하면 AWS 인증 정보를 저장해 두지 않습니다. 요청할 때마다 인증 정보를 새로 찾습니다. 인증 정보가 자주 바뀔 때 유용합니다 |
| `CLAUDE_CODE_USE_NATIVE_FILE_SEARCH` | `1`로 설정하면 Glob 도구가 내장 검색 대신 macOS(Spotlight/mdfind)와 Windows(Windows Search)의 OS 자체 파일 검색을 씁니다. OS 색인이 설정된 큰 저장소에서 더 빠를 수 있습니다 |
| `VERTEX_REGION_CLAUDE_3_5_HAIKU` | Claude 3.5 Haiku용 Vertex AI 리전 덮어쓰기 |
| `VERTEX_REGION_CLAUDE_3_5_SONNET` | Claude 3.5 Sonnet용 Vertex AI 리전 덮어쓰기 |
| `VERTEX_REGION_CLAUDE_3_7_SONNET` | Claude 3.7 Sonnet용 Vertex AI 리전 덮어쓰기 |
| `VERTEX_REGION_CLAUDE_4_0_OPUS` | Claude 4.0 Opus용 Vertex AI 리전 덮어쓰기 |
| `VERTEX_REGION_CLAUDE_4_0_SONNET` | Claude 4.0 Sonnet용 Vertex AI 리전 덮어쓰기 |
| `VERTEX_REGION_CLAUDE_4_1_OPUS` | Claude 4.1 Opus용 Vertex AI 리전 덮어쓰기 |
| `VERTEX_REGION_CLAUDE_4_5_OPUS` | Claude 4.5 Opus용 Vertex AI 리전 덮어쓰기 |
| `VERTEX_REGION_CLAUDE_4_5_SONNET` | Claude 4.5 Sonnet용 Vertex AI 리전 덮어쓰기 |
| `VERTEX_REGION_CLAUDE_4_6_OPUS` | Claude 4.6 Opus용 Vertex AI 리전 덮어쓰기 |
| `VERTEX_REGION_CLAUDE_4_6_SONNET` | Claude 4.6 Sonnet용 Vertex AI 리전 덮어쓰기 |
| `VERTEX_REGION_CLAUDE_4_7_OPUS` | Claude 4.7 Opus용 Vertex AI 리전 덮어쓰기 |
| `VERTEX_REGION_CLAUDE_4_8_OPUS` | Claude 4.8 Opus용 Vertex AI 리전 덮어쓰기 |
| `VERTEX_REGION_CLAUDE_5_OPUS` | Claude 5 Opus용 Vertex AI 리전 덮어쓰기 |
| `VERTEX_REGION_CLAUDE_5_SONNET` | Claude 5 Sonnet용 Vertex AI 리전 덮어쓰기 |
| `VERTEX_REGION_CLAUDE_FABLE_5` | Claude Fable 5용 Vertex AI 리전 덮어쓰기 |
| `VERTEX_REGION_CLAUDE_FABLE_5_1` | Claude Fable 5.1용 Vertex AI 리전 덮어쓰기 |
| `VERTEX_REGION_CLAUDE_FABLE_5_2` | Claude Fable 5.2용 Vertex AI 리전 덮어쓰기 |
| `VERTEX_REGION_CLAUDE_5_5_OPUS` | Claude Opus 5.5용 Vertex AI 리전 덮어쓰기 |
| `VERTEX_REGION_CLAUDE_5_5_SONNET` | Claude Sonnet 5.5용 Vertex AI 리전 덮어쓰기 |
| `VERTEX_REGION_CLAUDE_HAIKU_5_5` | Claude Haiku 5.5용 Vertex AI 리전 덮어쓰기 |
| `VERTEX_REGION_CLAUDE_HAIKU_4_5` | Claude Haiku 4.5용 Vertex AI 리전 덮어쓰기 |
| `CLAUDE_BYTE_STREAM_IDLE_TIMEOUT_MS` | 멈춘 연결을 끊기 전까지 바이트 단위 스트리밍 대기 감시 기능이 기다리는 시간(밀리초)입니다. `CLAUDE_ENABLE_BYTE_WATCHDOG`가 켜져 있을 때 적용됩니다. 최솟값: 300,000 (5분) |
| `CLAUDE_CODE_DISABLE_ADMIN_ENV_UNION` | `1`로 설정하면 관리자가 제어하는 여러 관리형 출처에서 `env`를 항목별로 합치는 동작을 끕니다. 설정하면 우선하는 관리형 출처의 `env` 블록만 씁니다 (v2.1.223) |
| `CLAUDE_CODE_ENABLE_OPUS_4_7_FAST_MODE` | **v2.1.142에서 제거됨.** 이전에는 Opus 4.7에서 빠른 모드를 켰습니다. 이제 이 환경 변수는 아무 효과가 없습니다 |
| `MCP_DISCOVERY_CACHE` | MCP 서버 탐색 결과를 저장하는 로컬 캐시 파일 경로입니다. 설정하면 Claude Code가 시작할 때 탐색 주소에 묻지 않고 이 파일에서 탐색 결과를 읽어, MCP 서버가 많은 환경에서 지연을 줄입니다 |
| `USE_BUILTIN_RIPGREP` | `0`으로 설정하면 Grep 도구가 Claude Code에 함께 들어 있는 ripgrep 대신 시스템의 `rg` 프로그램을 씁니다. 기본적으로는 함께 들어 있는 프로그램을 씁니다. 시작 전용 변수로도 설정할 수 있습니다 — [CLI 시작 플래그](./claude-cli-startup-flags.md#environment-variables) 참고 |
| `ANTHROPIC_BEDROCK_REGION_PREFIX` | Bedrock 교차 리전 추론 프로필 ID의 리전 접두어입니다. 설정하면 Claude Code가 Bedrock 모델 ID 앞에 이 값을 붙여 교차 리전 추론 프로필 ARN을 자동으로 만듭니다 (v2.1.224) |
| `ANTHROPIC_DEFAULT_MODEL` | 어떤 설정 파일에도 `model` 항목이 없을 때 적용할 기본 모델 이름입니다. 항상 모델을 덮어쓰는 `ANTHROPIC_MODEL`과 달리, 이 변수는 어떤 설정 파일에도 모델이 지정되지 않았을 때 마지막 수단으로만 적용됩니다 (v2.1.236+) |
| `CLAUDE_CODE_PROJECT_DIR_NAME` | 세션 대화 기록 폴더 이름에 쓰는 현재 프로젝트의 짧은 표시 이름입니다. 설정하면 기록 경로에 자동으로 정해지는 프로젝트 이름(보통 저장소나 폴더 이름) 대신 이 값을 씁니다. 여러 프로젝트가 같은 폴더 이름을 쓸 때 유용합니다 (v2.1.234+) |
| `CLAUDE_CODE_TOOL_MEMORY_LIMIT` | Linux에서 샌드박스 도구 프로세스의 메모리 한도입니다(cgroup으로 강제). 폭주하는 빌드가 사용 가능한 메모리를 모두 쓰지 못하게 막습니다. 바이트 단위나 읽기 쉬운 크기(예: `"2G"`)를 쓸 수 있습니다. Linux 샌드박스가 켜져 있을 때만 적용됩니다 (v2.1.233) |
| `CLAUDE_CODE_WEBFETCH_CACHE_TTL_MS` | WebFetch 응답의 캐시 유지 시간(밀리초)입니다. 기본값: `900000` (15분). 설정하면 가져온 페이지를 이 시간 동안 저장해 둡니다. `0`으로 설정하면 기본값이 유지되며, 캐싱이 꺼지는 것은 **아닙니다** (v2.1.233) |
| `CLAUDE_CODE_ENABLE_TODO_TOOLS` | `1`로 설정하면 원래 받지 않는 모델을 포함해 모든 모델에 작업 추적 도구(`TodoWrite`/`TodoRead`/`TodoDone`)를 제공합니다. 이것들은 예전 도구이며, 기본 작업 도구는 `TaskCreate`/`TaskUpdate`/`TaskGet`입니다 (v2.1.234) |
| `CLAUDE_CODE_WORKFLOW_PREFIX_STAGGER_MS` | 동적 워크플로에서 같은 접두어를 가진 에이전트를 실행할 때 사이사이 둘 지연 시간(밀리초)입니다. 여러 에이전트가 같은 이름 접두어를 쓸 때, 동시에 시작해서 뒤쪽 서비스에 부담을 주는 것을 막습니다. 기본값: `0` (지연 없음) (v2.1.229) |
| `CLAUDE_CODE_DISABLE_STRUCTURED_OUTPUTS` | `1`로 설정하면 모델 응답의 구조화된 출력 형식을 끕니다. 구조화된 출력 기능을 지원하지 않는 예전 모델 버전이나 사용자 지정 API 프록시와의 호환성이 좋아질 수 있습니다 (v2.1.288) |
| `CLAUDE_CODE_WEB_SEARCH_REFILLS_PER_HOUR` | 시간당 WebSearch 한도 재충전 횟수 (기본값: `100`). 다시 채워지는 한도가 얼마나 빨리 회복될지 정합니다. v2.1.290 이상 필요 |
| `CLAUDE_CODE_OVERLOADED_RETRY_BASE_DELAY_MS` | API가 과부하 오류를 돌려줄 때 첫 재시도까지의 기본 지연 시간(밀리초)입니다. 이후 재시도는 이 값을 기준으로 지수적으로 늘어납니다 (v2.1.292) |
| `CLAUDE_CODE_OVERLOADED_RETRY_MAX_DELAY_MS` | 과부하 오류 재시도의 최대 지연 시간 상한(밀리초)입니다. 지수적으로 늘어나는 대기 시간이 끝없이 커지지 않게 막습니다 (v2.1.296) |
| `CLAUDE_CODE_RETRY_WATCHDOG_MAX_WAIT_MS` | 재시도 감시 기능이 멈춘 요청을 포기하기 전까지 기다리는 최대 총시간(밀리초)입니다. 재시도가 끝없이 멈춰 있는 것을 막습니다 (v2.1.295) |
| `CLAUDE_CODE_WORKFLOW_SUBAGENT_MODEL` | 워크플로 하위 에이전트에만 쓸 모델을 지정합니다. 동적 워크플로 안에서 실행되는 에이전트에 대해 `CLAUDE_CODE_SUBAGENT_MODEL`보다 우선합니다. 모델 별칭이나 전체 ID를 쓸 수 있습니다 (v2.1.296) |
| `MCP_PROTOCOL_NEGOTIATION` | MCP 프로토콜 버전 협상을 제어합니다. `"legacy"`로 설정하면 stdio MCP 서버와 커넥터가 2026-07-28 프로토콜 버전(v2.1.292부터 기본으로 협상됨)을 쓰지 않습니다. (v2.1.292) |
| `CLAUDE_CODE_DISABLE_FILE_MENTIONS` | `1`로 설정하면 Claude가 턴에서 언급한 내용을 바탕으로 관련 파일을 추천하는 파일 언급 기능을 끕니다. 설정하면 화면에 파일 추천이 나타나지 않습니다 (v2.1.299) |
| `CLAUDE_CODE_IDLE_COMPACT_MIN_TOKENS` | 쉬는 동안 실행되는 자동 압축의 최소 토큰 수 기준입니다. 대화가 이 토큰 수를 넘을 때만 대기 타이머에 의한 자동 압축이 실행됩니다. 기본값: `0` (대기 한도에 도달하면 항상 압축). `idleCompaction` 설정 항목과 함께 동작합니다 (v2.1.299) |
| `CLAUDE_CODE_RETRY_WATCHDOG_MAX_USAGE_LIMIT_WAIT_MS` | 사용량 한도에 걸린 요청을 재시도할 때 포기하기 전까지 기다리는 최대 총시간(밀리초)입니다. 사용량 한도 제한이 계속될 때 끝없이 기다리는 것을 막습니다 (v2.1.301) |
| `CLAUDE_CODE_AUTO_MODE_MODEL` | 자동화/비대화형 모드(예: GitHub Actions, CI)에서 쓸 모델입니다. 설정하면 화면 없는 세션에서 설정된 모델 대신 이 모델을 씁니다. 모델 별칭이나 전체 모델 ID를 쓸 수 있습니다 (v2.1.302) |
| `CLAUDE_CODE_RETRY_WATCHDOG_USAGE_LIMIT_RECHECK_MS` | 재시도 감시 기능에서 사용량 한도를 다시 확인하는 간격(밀리초)입니다. 사용량 한도가 다시 채워졌는지 Claude Code가 얼마나 자주 확인할지 정합니다 (v2.1.305) |
| `CLAUDE_CODE_DISABLE_REFUSAL_FALLBACK` | `1`로 설정하면 모델이 거절한 것이 감지되었을 때의 자동 대체 동작을 끕니다. 설정하면 프롬프트를 고쳐 재시도하지 않고 거절 내용을 사용자에게 그대로 보여 줍니다 (v2.1.312) |
| `CLAUDE_CODE_MODEL_CATALOG` | 사용자 지정 모델 목록을 정의한 로컬 JSON 파일 경로로, 기본 모델 목록을 덮어쓰거나 늘립니다. 기본 목록에 아직 없는 자체 모델이나 미리보기 모델을 추가할 수 있습니다 (v2.1.311) |
| `CLAUDE_CODE_DISABLE_LOOPED_CROSS_CERT_DROP` | `1`로 설정하면 반복/장시간 세션에서 교차 인증 기관 인증서를 자동으로 내려놓는 동작을 끕니다. 맥락이 초기화되어도 CA 인증서를 계속 유지합니다 (v2.1.316) |
| `CLAUDE_CODE_DISABLE_ULTRATHINK` | `1`로 설정하면 이를 지원하는 모델이 켜져 있고 원래 적용될 상황이어도 ultrathink 확장 추론 예산을 끕니다 (v2.1.316) |
| `CLAUDE_CODE_SUBAGENT_EFFORT` | Agent 도구로 실행하는 하위 에이전트의 기본 노력 수준입니다. 노력 수준 별칭 `low`, `medium`, `high`, `xhigh`, `max`를 쓸 수 있습니다. 설정하면 에이전트 정의에 자체 `effort` 항목이 없는 한 만들어지는 모든 하위 에이전트에 세션 노력 수준 대신 이 값을 씁니다 (v2.1.316) |
| `CLAUDE_CODE_DISABLE_NESTED_SESSION_ID` | `1`로 설정하면 Claude Code가 상위 세션 ID를 중첩/하위 에이전트 세션에 물려주지 않습니다. 설정하면 각 하위 에이전트가 상위의 것을 물려받지 않고 자기만의 세션 ID를 만듭니다 (v2.1.317) |
| `CLAUDE_CODE_AUTO_MODE_SERVER` | 자동화 모드 API 요청을 보낼 서버 주소 URL입니다. `CLAUDE_CODE_AUTO_MODE_MODEL`과 함께 설정하면 비대화형/CI 세션을 기본 Anthropic API 주소 대신 이 주소로 보냅니다 (v2.1.319) |
| `CLAUDE_CODE_DISABLE_FEATURE_FLAGS` | `1`로 설정하면 기능 플래그 클라이언트를 꺼서 기능 플래그 CDN으로의 외부 호출을 막습니다. `DISABLE_GROWTHBOOK`을 대신합니다(이전 버전과의 호환을 위해 그것도 계속 동작함). 외부망 차단 또는 방화벽 제한 환경에서 유용합니다 (v2.1.319) |
| `CLAUDE_CODE_DISABLE_MCP_TASK_BACKGROUND` | `1`로 설정하면 MCP 작업을 백그라운드에서 실행하지 않습니다. MCP 작업 도구 호출을 동기 방식으로 실행하도록 강제합니다 (v2.1.319) |
| `CLAUDE_CODE_DISABLE_MCP_TASKS` | `1`로 설정하면 MCP 작업 기능 전체를 끕니다. 설정하면 작업 관련 MCP 도구를 쓸 수 없습니다 (v2.1.319) |
| `CLAUDE_CODE_LOOP_KEEPALIVE` | `/loop` 세션의 연결 유지 신호 간격(밀리초)입니다. 대기 상태를 감지하는 프록시나 로드 밸런서에서 오래 걸리는 반복 작업이 시간 초과되지 않도록 주기적으로 신호를 보냅니다 (v2.1.319) |
| `CLAUDE_CODE_PLUGIN_DIR_WATCH` | `1`로 설정하면 플러그인 폴더의 파일 변화를 감시합니다. 켜져 있으면 Claude Code가 다시 시작하지 않고도 실행 중에 새로 생기거나 삭제된 플러그인 파일을 감지합니다 (v2.1.321) |
| `CLAUDE_CODE_SUBAGENT_MODEL_FORCE` | 모든 하위 에이전트가 특정 모델을 쓰도록 강제하며, 에이전트 정의의 `model` 항목과 `CLAUDE_CODE_SUBAGENT_MODEL`을 모두 덮어씁니다. 모델 별칭이나 전체 모델 ID를 쓸 수 있습니다. 테스트나 비용 관리 중에 여러 하위 에이전트를 한 모델로 고정할 때 쓰세요 |

---

## 유용한 명령어 <a id="useful-commands"></a>

| 명령어 | 설명 |
|---------|-------------|
| `/model` | 모델을 바꾸고 노력 수준을 조절합니다. 계속 유지되는 기본값으로 저장되며, 현재 세션에만 적용하려면 `s`를 누르세요 |
| `/effort` | 노력 수준을 바로 정합니다: `low`, `medium`, `high`, `xhigh`(Fable 5, Opus 5, Sonnet 5, Opus 4.7, 4.8), `max`(세션 전용; 노력 수준을 지원하는 모든 모델에서 사용 가능), `ultracode`(세션 전용; ultracode 워크플로를 켬, v2.1.203+) (v2.1.76+) |
| `/config` | 대화형 설정 화면입니다. 프롬프트로 설정할 수 있도록 `key=value` 형식도 받습니다: `/config model=sonnet` (v2.1.181) |
| `/autocompact` | 자동 압축 창 크기를 토큰 수로 정합니다. 사용자 설정에 `autoCompactWindow`를 기록합니다. 세션마다 같은 효과를 내려면 `--autocompact <tokens>` CLI 플래그를 쓰세요 (v2.1.221+) |
| `/memory` | 모든 메모리 파일 보기/편집 |
| `/agents` | 하위 에이전트 관리 |
| `/mcp` | MCP 서버 관리 |
| `/hooks` | 설정된 훅 보기 |
| `/plugin` | 플러그인 관리 |
| `claude plugin tag` | 배포를 위해 마켓플레이스에서 플러그인 버전에 태그를 붙입니다. 마켓플레이스 저장소에서 플러그인 이름과 버전을 넣어 실행하세요 (v2.1.118) |
| `claude plugin prune` | 마켓플레이스 출처가 더 이상 없는 플러그인을 제거합니다(예: 마켓플레이스가 삭제되었거나 `extraKnownMarketplaces` 항목이 빠진 경우). 로컬 캐시를 정리하고 주인 없는 플러그인을 끕니다 (v2.1.121) |
| `claude plugin details <plugin>` | 플러그인의 구성 요소 목록(명령, 에이전트, 스킬, 훅)과 세션마다 추가되는 맥락 토큰 비용을 보여 줍니다. 관리 환경에서 플러그인을 켜기 전에 토큰 사용량을 점검할 때 유용합니다 (v2.1.139) |
| `/keybindings` | 사용자 지정 키보드 단축키 설정 |
| `/skills` | 스킬 보기 및 관리 |
| `/permissions` | 권한 규칙 보기 및 관리 |
| `/usage-credits` | 남은 사용 크레딧과 한도를 봅니다. v2.1.144에서 `/extra-usage`에서 이름이 바뀌었습니다(예전 이름도 계속 동작) |
| `claude gateway` | 조직이 관리하는 배포를 위한 Claude Gateway 연결을 관리합니다. 관리형 설정에 `forceLoginMethod: "gateway"`가 필요합니다 (v2.1.195) |
| `claude auto-mode reset` | 현재 세션의 자동 모드 분류를 초기화합니다. 확인을 묻는데, 건너뛰려면 `--yes`를 붙이세요 (v2.1.212) |
| `/fork` | 현재 세션의 맥락을 새로운 격리된 하위 에이전트 세션으로 분기합니다 (v2.1.212) |
| `/subtask` | 별도의 맥락에서 격리된 하위 작업을 실행합니다. 하위 작업은 독립적으로 실행되고, 끝나면 결과를 돌려줍니다 (v2.1.212) |
| `claude doctor` / `/doctor` | 설정 문제 진단 |
| `--debug` | 훅 실행 세부 내용을 보여 주는 디버그 모드 |

---

## 빠른 참고: 전체 예시

```json
{
  "$schema": "https://json.schemastore.org/claude-code-settings.json",
  "model": "sonnet",
  "advisorModel": "opus",
  "agent": "code-reviewer",
  "language": "english",
  "cleanupPeriodDays": 30,
  "autoUpdatesChannel": "stable",
  "alwaysThinkingEnabled": false,
  "showThinkingSummaries": true,
  "viewMode": "default",
  "tui": "fullscreen",
  "awaySummaryEnabled": false,
  "includeGitInstructions": true,
  "defaultShell": "bash",
  "plansDirectory": "./plans",
  "claudeMdExcludes": ["**/vendor/**/CLAUDE.md"],
  "effortLevel": "high",
  "autoCompactWindow": 800000,
  "skillListingMaxDescChars": 1536,
  "skillListingBudgetFraction": 0.01,
  "disableAgentView": false,
  "disableWorkflows": false,
  "workflowKeywordTriggerEnabled": true,
  "workflowSizeGuideline": "medium",
  "syntaxHighlightingDisabled": false,
  "emojiCompletionEnabled": true,

  "worktree": {
    "symlinkDirectories": ["node_modules"],
    "sparsePaths": ["packages/my-app", "shared/utils"],
    "baseRef": "fresh",
    "bgIsolation": "worktree"
  },

  "skillOverrides": {
    "legacy-context": "name-only",
    "deploy": "off"
  },

  "modelOverrides": {
    "claude-opus-4-6": "arn:aws:bedrock:us-east-1:123456789:inference-profile/anthropic.claude-opus-4-6-v1:0"
  },

  "autoMode": {
    "classifyAllShell": false,
    "environment": [
      "Source control: github.example.com/acme-corp and all repos under it",
      "Trusted internal domains: *.internal.example.com"
    ],
    "soft_deny": ["$defaults", "Never run terraform apply"],
    "hard_deny": ["Never run rm -rf on directories outside the project"]
  },

  "permissions": {
    "allow": [
      "Edit(*)",
      "Bash(npm run *)",
      "Bash(git *)",
      "WebFetch(domain:*)",
      "mcp__memory__*",
      "Agent(*)"
    ],
    "deny": [
      "Read(.env)",
      "Read(./secrets/**)"
    ],
    "additionalDirectories": ["../shared/"],
    "defaultMode": "acceptEdits"
  },

  "enableAllProjectMcpServers": true,

  "sshConfigs": [
    {
      "id": "dev-vm",
      "name": "Dev VM",
      "sshHost": "user@dev.example.com"
    }
  ],

  "sandbox": {
    "enabled": true,
    "excludedCommands": ["git", "docker"],
    "filesystem": {
      "denyRead": ["./secrets/"],
      "denyWrite": ["./.env"]
    }
  },

  "attribution": {
    "commit": "Generated with Claude Code",
    "pr": ""
  },
  "prUrlTemplate": "https://github.example.com/{owner}/{repo}/pull/{number}",

  "statusLine": {
    "type": "command",
    "command": "git branch --show-current"
  },

  "spinnerTipsEnabled": true,
  "spinnerTipsOverride": {
    "tips": ["Custom tip 1", "Custom tip 2"],
    "excludeDefault": false
  },
  "prefersReducedMotion": false,
  "preferredNotifChannel": "terminal_bell",

  "env": {
    "NODE_ENV": "development",
    "CLAUDE_CODE_EFFORT_LEVEL": "medium",
    "ANTHROPIC_BEDROCK_SERVICE_TIER": "priority"
  }
}
```

---

## 참고 자료

- [Claude Code 설정 참고 자료](https://code.claude.com/docs/en/settings-reference) — 공식 항목 색인 (범위/유형/기본값 열을 갖춘 249개 이상의 항목)
- [Claude Code 설정 문서](https://code.claude.com/docs/en/settings)
- [Claude Code CLI 참고 자료](https://code.claude.com/docs/en/cli-reference)
- [Claude Code 모델 설정](https://code.claude.com/docs/en/model-config)
- [Claude Code 상태 표시줄 참고 자료](https://code.claude.com/docs/en/statusline)
- [Claude Code 환경 변수](https://code.claude.com/docs/en/env-vars)
- [Claude Code 설정 JSON 스키마](https://json.schemastore.org/claude-code-settings.json)
- [Claude Code 변경 기록](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)
- [Claude Code GitHub 설정 예시](https://github.com/feiskyer/claude-code-settings)
- [Claude Code 권한 참고 자료](https://code.claude.com/docs/en/permissions)
- [Claude Code 샌드박스 참고 자료](https://code.claude.com/docs/en/sandboxing)
