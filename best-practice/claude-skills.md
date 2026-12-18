# 스킬 모범 사례

![Last Updated](https://img.shields.io/badge/Last_Updated-Dec%2016%2C%202026%2010%3A03%20AM%20PKT-white?style=flat&labelColor=555) ![Version](https://img.shields.io/badge/Claude_Code-v2.1.348-blue?style=flat&labelColor=555)<br>
[![Implemented](https://img.shields.io/badge/Implemented-2ea44f?style=flat)](../implementation/claude-skills-implementation.md)

Claude Code 스킬 — frontmatter 필드와 공식 기본 포함 스킬을 정리했습니다.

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
| `name` | string | 아니요 | 화면에 보이는 이름이자 `/slash-command` 이름입니다. 생략하면 폴더 이름을 씁니다 |
| `description` | string | 권장 | 스킬이 하는 일입니다. 자동 완성에 보이고, Claude가 알아서 스킬을 찾을 때 사용합니다 |
| `when_to_use` | string | 아니요 | Claude가 언제 이 스킬을 불러 써야 하는지 덧붙이는 설명 — 호출을 일으키는 문구와 요청 예시. 스킬 목록에서 `description` 뒤에 붙으며, 1,536자 제한에 함께 포함됩니다 |
| `argument-hint` | string | 아니요 | 자동 완성 중에 보여 줄 입력 힌트 (예: `[issue-number]`, `[filename]`) |
| `arguments` | string/list | 아니요 | 스킬 내용 안의 `$name`을 바꿔 넣을 때 쓰는 이름 붙은 순서형 인자입니다. 공백으로 구분한 문자열이나 YAML 목록을 받으며, 이름은 순서대로 인자 위치에 연결됩니다 |
| `disable-model-invocation` | boolean | 아니요 | `true`로 하면 Claude가 이 스킬을 자동으로 불러 쓰지 못합니다 |
| `user-invocable` | boolean | 아니요 | `false`로 하면 `/` 메뉴에서 숨겨집니다 — 스킬은 배경 지식으로만 쓰이며, 에이전트에 미리 넣어 두는 용도입니다 |
| `allowed-tools` | string/list | 아니요 | 이 스킬이 작동 중일 때 권한 확인 없이 쓸 수 있는 도구 |
| `disallowed-tools` | string/list | 아니요 | 스킬이 작동하는 동안 Claude가 쓸 수 있는 도구에서 빼 버릴 도구 (예: 백그라운드 반복 작업에서 `AskUserQuestion` 막기). 공백/쉼표로 구분한 문자열이나 YAML 목록을 받으며, 다음 메시지에서 제한이 풀립니다 |
| `model` | string | 아니요 | 이 스킬을 실행할 때 쓸 모델 (예: `haiku`, `sonnet`, `opus`) |
| `effort` | string | 아니요 | 불러 쓸 때 모델의 생각 강도를 바꿉니다 (`low`, `medium`, `high`, `xhigh`, `max`) |
| `context` | string | 아니요 | `fork`로 하면 따로 분리된 서브에이전트 맥락에서 스킬을 실행합니다 |
| `agent` | string | 아니요 | `context: fork`일 때 쓸 서브에이전트 종류 (기본값: `general-purpose`) |
| `background` | boolean | 아니요 | `context: fork`일 때만 적용됩니다. `false`로 하면 백그라운드로 돌리지 않고, 갈라져 나온 서브에이전트의 결과를 호출한 차례 안에서 기다립니다 (기본값: `true`). v2.1.218 이상 필요 |
| `hooks` | object | 아니요 | 이 스킬에만 적용되는 단계별 훅 |
| `paths` | string/list | 아니요 | 스킬이 자동으로 켜지는 조건을 제한하는 Glob 패턴입니다. 쉼표로 구분한 문자열이나 YAML 목록을 받으며, Claude는 패턴에 맞는 파일을 다룰 때만 스킬을 불러옵니다 |
| `shell` | string | 아니요 | `` !`command` `` 블록에 쓸 셸 — `bash`(기본값) 또는 `powershell`. `CLAUDE_CODE_USE_POWERSHELL_TOOL=1` 필요 |
| `metadata` | YAML map | 아니요 | 내가 만든 도구가 `SKILL.md`에서 읽어 갈 자유 형식의 키-값 데이터(예: 사용 권한이나 카탈로그 정보)를 담는 YAML 맵입니다. Claude Code는 이 내용을 사용하지 않으며, 맵이 아닌 값은 버립니다. frontmatter 필드 이름(예: `paths`)을 키로 다시 쓰지 마세요 |
| `license` | string | 아니요 | 스킬에 적용되는 라이선스. [Agent Skills](https://agentskills.io) 명세의 일부입니다. Claude Code는 이 필드를 받아들이지만 실제로 사용하지는 않습니다 |
| `compatibility` | string | 아니요 | 스킬이 돌아가는 데 필요한 환경 조건(최대 500자). 예를 들어 대상 제품이나 시스템 사전 조건 등입니다. [Agent Skills](https://agentskills.io) 명세의 일부입니다. Claude Code는 이 필드를 받아들이지만 실제로 사용하지는 않습니다 |

---

## ![Official](../!/tags/official.svg) **(31)**

| # | 스킬 | 설명 |
|---|-------|-------------|
| 1 | `code-review` | 지금 바뀐 내용(diff)에 오류가 없는지 원하는 강도로 검토합니다 (low/medium: 확실한 문제 위주로 적게, high→max: 더 넓게 살펴봄) — `--comment`를 쓰면 찾은 내용을 PR에 줄 단위 댓글로 남깁니다 |
| 2 | `batch` | 여러 파일에 명령을 한꺼번에 실행합니다 |
| 3 | `debug` | 실패하는 명령이나 코드 문제를 찾아 고칩니다 |
| 4 | `loop` | 프롬프트나 슬래시 명령어를 정해진 간격으로 반복 실행합니다 (최대 3일) |
| 5 | `claude-api` | Claude API나 Anthropic SDK로 앱을 만듭니다 — `anthropic` / `@anthropic-ai/sdk`를 불러오는 코드가 있으면 작동합니다 |
| 6 | `fewer-permission-prompts` | 대화 기록에서 자주 쓰는 읽기 전용 Bash/MCP 호출을 찾아, 우선순위를 매긴 허용 목록을 `.claude/settings.json`에 추가해 권한 확인 창을 줄여 줍니다 |
| 7 | `run` | 프로젝트 앱을 실제로 실행하고 조작해서, 바꾼 내용이 (테스트뿐 아니라) 실제 앱에서 잘 작동하는지 확인합니다. v2.1.145 필요 |
| 8 | `verify` | 앱을 빌드하고 실행해서, 코드 변경이 의도대로 작동하는지 확인합니다. 테스트나 타입 검사로 대신하지 않습니다. v2.1.145 필요 |
| 9 | `run-skill-generator` | `/run`과 `/verify`에 프로젝트를 빌드하고 실행하는 방법을 알려 줍니다 — 프로젝트별 실행 방법을 `.claude/skills/run-<name>/`에 기록합니다. v2.1.145 필요 |
| 10 | `simplify` | 바뀐 코드에서 정리할 부분(재사용, 단순화, 효율, 추상화 수준)을 검토 에이전트 네 개가 동시에 살펴봅니다. v2.1.154부터는 오류를 찾지 **않습니다** — 오류 검토는 `/code-review`를 쓰세요 |
| 11 | `design` | 화면 시안, 화면 흐름, 랜딩 페이지, 포스터를 한 캔버스 위의 아트보드로 초안 작성하고, Claude Design 편집기의 연구 미리보기 버전으로 실행되는 아티팩트로 게시합니다. 계정에 저장 기능이 켜져 있으면 캔버스에서 아트보드를 고치고 저장해 새 버전을 게시할 수 있고, 아니면 보기와 PNG/PDF 내보내기만 됩니다. 아티팩트를 쓸 수 있는 세션이 필요합니다. Anthropic API에서 쓸 수 있고, Amazon Bedrock, Google Cloud Agent Platform, Microsoft Foundry에서는 쓸 수 없습니다. v2.1.234에서 처음 나옴 |
| 12 | `design-sync` | 저장소의 React 디자인 시스템을 변환해 Claude Design에 올립니다 — 원하면 디자인 시스템 이름을 붙일 수 있습니다 (예: `/design-sync Acme DS`). 처음 동기화할 때는 모든 구성 요소를 확인하므로 큰 저장소에서는 몇 시간이 걸릴 수 있습니다. Anthropic API에서만 쓸 수 있습니다 (Bedrock, Google Cloud Agent Platform, Microsoft Foundry에서는 불가). 단독 Claude Design 서비스는 2026년 12월 14일에 종료됩니다 |
| 13 | `dataviz` | 색 팔레트 검증 도구로 누구나 보기 쉽고 일관된 차트, 그래프, 대시보드를 디자인합니다 — 어떤 출력 형태든 차트, 그래프, 플롯, 데이터 시각화를 요청하면 작동합니다. v2.1.198에서 처음 나옴 |
| 14 | `doctor` | Claude Code 설정을 점검하는 건강 검진입니다. `disableBundledSkills`의 영향을 받지 않는 유일한 기본 포함 스킬로, 이 설정이 켜져 있어도 입력해서 쓸 수 있습니다. v2.1.205에서 내장 명령어에서 기본 포함 스킬로 바뀌었습니다 |
| 15 | `review` | GitHub 풀 리퀘스트를 한 번에 빠르게 읽기만 하며 검토합니다. 여러 에이전트로 깊이 살펴보려면 `/code-review <level> <pr#>`를 쓰세요. v2.1.186–v2.1.201에서는 `/code-review medium` 엔진을 썼지만, v2.1.202에서 빠른 한 번 검토 방식으로 돌아갔습니다. v2.1.108부터 Skill 도구로 불러 쓸 수 있습니다 |
| 16 | `security-review` | 지금 바뀐 내용(diff)에서 보안 취약점을 찾아 고칠 방법을 제안합니다. `--fix`를 쓰면 바로 고치고, `--comment`를 쓰면 GitHub PR에 줄 단위 댓글로 남깁니다. v2.1.108부터 Skill 도구로 불러 쓸 수 있습니다 |
| 17 | `workflow-authoring` | 동적 워크플로 스크립트 작성용 참고 자료를 불러옵니다: 스크립트 API, 이어서 실행하기 동작, 품질 패턴, 실제 예시. 보통은 Claude가 스크립트를 쓰기 전에 알아서 불러옵니다. 동적 워크플로가 켜져 있을 때만 쓸 수 있습니다. v2.1.248 필요 |
| 18 | `skill-doctor` | 불러온 스킬 중 쓰이지 않는 것과 각각이 맥락을 얼마나 차지하는지 알려 줘서 정리할 수 있게 합니다. v2.1.261에서 처음 나옴 |
| 19 | `update-config` | `settings.json`으로 Claude Code 실행 환경을 설정합니다 — 원하는 설정 변경(명령 허용, 환경 변수 설정, 훅 추가)을 말로 설명하면 Claude가 해당 설정 파일을 고칩니다. 테마나 모델 같은 간단한 옵션은 `/config`를 쓰세요 |
| 20 | `slides` | 요청 내용을 바탕으로 Claude Slides 아티팩트로 새 발표 자료를 만듭니다 (예: `/slides a quarterly review for the sales team`) |
| 21 | `artifact-capabilities` | 게시된 아티팩트가 쓸 수 있는 실행 기능(커넥터 호출, 파일 다운로드 제공 등)과 내 계정에서 쓸 수 있는 기능에 대한 참고 자료를 불러옵니다. 보통은 Claude가 이런 기능을 쓰는 페이지를 만들기 전에 알아서 불러옵니다. 아티팩트를 쓸 수 있는 곳에서 사용 가능 |
| 22 | `artifact-diagramming` | 아티팩트용 도표 작성 안내를 불러옵니다: 언제 도표가 도움이 되는지, 무엇을 그릴지, 밝은 테마와 어두운 테마 모두에서 잘 보이는 인라인 SVG를 쓰는 방법. 보통은 아티팩트에 도표가 도움이 될 때 Claude가 알아서 불러옵니다. v2.1.221 이상 필요 |
| 23 | `claude-in-chrome` | Claude in Chrome을 통해 Claude가 내 브라우저에서 작업(페이지 테스트, 양식 입력, 콘솔 로그 읽기)을 하게 합니다. Chrome 연동이 켜져 있을 때 쓸 수 있습니다 (예: `claude --chrome`) |
| 24 | `artifact-design` | 게시용 아티팩트 페이지의 디자인 안내와 기본 원칙(배치, 테마, 크기, 글쓰기 방식)을 불러옵니다. 보통은 Claude가 아티팩트를 만들기 전에 알아서 불러옵니다. v2.1.281에서 처음 나옴 |
| 25 | `plugin-authoring` | 모드(mod)를 만듭니다 — 실시간 창이나 패널, 입력창 위의 띠, 상태 표시줄, 알림(toast), 슬래시 명령어, 도구 호출이나 프롬프트에 거는 훅처럼 Claude 자체의 화면이나 동작을 바꾸는 것입니다. 모드나 그 훅 모듈을 만들거나 고치거나 문제를 찾을 때 씁니다. v2.1.287 이상 필요 |
| 26 | `ship` | 작업을 커밋하고 푸시한 뒤 (브랜치에 PR이 없으면) GitHub 풀 리퀘스트를 열고 변경 내용을 검토합니다. Claude는 이 세션에서 PR을 지켜보다가 리뷰 의견이나 실패한 검사가 있으면 고쳐서 푸시합니다. `/ship stop`으로 지켜보기를 끝냅니다. `/ship [level] [pr] [+bot]` 형태로 사용 |
| 27 | `steward` | `/ship`이 처음에 하는 검토 없이, 이 세션에서 열려 있는 GitHub 풀 리퀘스트를 지켜보다가 리뷰 의견이나 실패한 검사가 있으면 고쳐서 푸시합니다. `/steward stop`으로 지켜보기를 끝냅니다. 별칭: `/ship:steward`. `/steward [pr] [+bot]` 형태로 사용 |
| 28 | `claude-approvals` | Claude Approvals 정책 파일이나 분류기를 수정하거나, 설명하거나, 조정합니다. `/claude-approvals [what to change or explain]` 형태로 사용. v2.1.331 이상 필요 |
| 29 | `motion` | 요청 내용을 바탕으로 Claude Motion 아티팩트로 새 애니메이션을 만듭니다 (예: `/motion an explainer of how our deploy pipeline works`). 내 컴퓨터의 Desktop 앱 세션과 Anthropic이 운영하는 클라우드 세션에서만 쓸 수 있고, 터미널이나 IDE 확장에서는 쓸 수 없습니다. Motion 템플릿을 쓸 수 있는 Team 또는 Enterprise 계정이 필요합니다. v2.1.323 이상 필요 |
| 30 | `whiteboard` | 요청 내용을 바탕으로 Claude Whiteboards 아티팩트로 새 화이트보드를 만듭니다 (예: `/whiteboard a service map of the checkout flow`). 아티팩트를 쓸 수 있고 Whiteboards 템플릿이 켜진 세션이 필요하며, 조직에서 이 템플릿을 끄면 보이지 않습니다. v2.1.323 이상 필요 |
| 31 | `eval-builder` | 저장소에서 과거에 있었던 버그로 `/code-review`를 시험해 보고 그 결과로 `REVIEW.md`를 다듬거나, Claude Approvals 맞춤 분류기를 시험합니다. Claude 구독 계정 로그인과 v2.1.346 이상 필요 |

함께 보기: 커뮤니티에서 관리하는 설치형 스킬은 [공식 스킬 저장소](https://github.com/anthropics/skills/tree/main/skills)에서 볼 수 있습니다.

---

## 출처

- [Claude Code 스킬 — 문서](https://code.claude.com/docs/en/skills)
- [모노레포에서 스킬 찾기](../reports/claude-skills-for-larger-mono-repos.md)
- [Claude Code CHANGELOG](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)
