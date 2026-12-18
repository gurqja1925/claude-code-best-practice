# Claude Code를 내 입맛대로 바꾸는 12가지 방법 — Boris Cherny의 팁

Claude Code를 만든 Boris Cherny([@bcherny](https://x.com/bcherny))가 2026년 2월 12일에 공유한 맞춤 설정 팁을 정리한 글입니다.

<table width="100%">
<tr>
<td><a href="../">← Claude Code Best Practice로 돌아가기</a></td>
<td align="right"><img src="../!/claude-jumping.svg" alt="Claude" width="60" /></td>
</tr>
</table>

---

## 배경

Boris Cherny는 엔지니어들이 Claude Code에서 가장 좋아하는 점 중 하나가 마음대로 바꿀 수 있다는 점이라고 강조했습니다. hook, 플러그인, LSP, MCP, Skill, effort(작업 강도), 맞춤 에이전트, 상태 표시줄, 출력 스타일 등 많은 것을 바꿀 수 있습니다. 그는 개발자와 팀이 실제로 설정을 바꿔 쓰는 실용적인 방법 12가지를 공유했습니다.

<a href="https://x.com/bcherny/status/2021699851499798911"><img src="assets/boris-26-2-12/0.webp" alt="Boris Cherny의 소개 트윗" width="50%" /></a>

---

## 1/ 터미널 설정하기

Claude Code를 가장 편하게 쓸 수 있도록 터미널을 설정하세요.

- **테마**: `/config`를 실행해 밝은 화면/어두운 화면을 고르세요
- **알림**: iTerm2 알림을 켜거나, 직접 만든 알림 hook을 쓰세요
- **줄바꿈**: IDE 안의 터미널, Apple Terminal, Warp, Alacritty에서 Claude Code를 쓴다면 `/terminal-setup`을 실행하세요. shift+enter로 줄을 바꿀 수 있게 됩니다(`\`를 입력할 필요가 없어집니다)
- **Vim 모드**: `/vim`을 실행하세요

<a href="https://x.com/bcherny/status/2021699859359883608"><img src="assets/boris-26-2-12/1.webp" alt="터미널 설정하기" width="50%" /></a>

---

## 2/ Effort 수준 조절하기

`/model`을 실행해 원하는 effort(작업 강도) 수준을 고르세요.

- **Low** — 토큰을 적게 쓰고, 응답이 빠릅니다
- **Medium** — 균형 잡힌 방식으로 동작합니다
- **High** — 토큰을 더 쓰는 대신 더 똑똑하게 일합니다

Boris는 모든 작업에 High를 씁니다.

<a href="https://x.com/bcherny/status/2021699860869902424"><img src="assets/boris-26-2-12/2.webp" alt="Effort 수준 조절하기" width="50%" /></a>

---

## 3/ 플러그인, MCP, Skill 설치하기

플러그인을 쓰면 LSP(주요 프로그래밍 언어마다 제공되는 코드 분석 도구), MCP, Skill, 에이전트, 맞춤 hook을 설치할 수 있습니다.

Anthropic 공식 플러그인 마켓플레이스에서 설치하거나, 회사 전용 마켓플레이스를 직접 만들 수도 있습니다. `settings.json`을 코드 저장소에 넣어 두면 팀원들에게 마켓플레이스가 자동으로 추가됩니다.

시작하려면 `/plugin`을 실행하세요.

<a href="https://x.com/bcherny/status/2021699862522364149"><img src="assets/boris-26-2-12/3.webp" alt="플러그인, MCP, Skill 설치하기" width="50%" /></a>

---

## 4/ 맞춤 에이전트 만들기

`.claude/agents`에 `.md` 파일을 넣으면 맞춤 에이전트가 만들어집니다. 에이전트마다 이름, 색상, 쓸 수 있는 도구 목록, 미리 허용하거나 막아 둘 도구, 권한 모드, 모델을 따로 정할 수 있습니다.

`settings.json`의 `"agent"` 항목이나 `--agent` 플래그로 기본 대화에 쓸 에이전트를 정할 수도 있습니다.

시작하려면 `/agents`를 실행하세요.

<a href="https://x.com/bcherny/status/2021700144039903699"><img src="assets/boris-26-2-12/4.webp" alt="맞춤 에이전트 만들기" width="50%" /></a>

---

## 5/ 자주 쓰는 권한 미리 허용하기

Claude Code는 여러 안전장치를 합친 권한 시스템을 씁니다. 프롬프트 인젝션(악의적인 지시 끼워 넣기) 탐지, 정적 분석, 샌드박스, 그리고 사람의 확인이 함께 작동합니다.

처음부터 안전한 명령 몇 가지는 미리 허용되어 있습니다. 더 많이 허용하고 싶다면 `/permissions`를 실행해 허용 목록과 차단 목록에 추가하세요. 이 설정은 팀의 `settings.json`에 넣어 공유하세요.

와일드카드 문법도 모두 지원합니다. 예를 들어 `Bash(bun run *)`이나 `Edit(/docs/**)`처럼 쓸 수 있습니다.

<a href="https://x.com/bcherny/status/2021700332292911228"><img src="assets/boris-26-2-12/5.webp" alt="자주 쓰는 권한 미리 허용하기" width="50%" /></a>

---

## 6/ 샌드박스 켜기

Claude Code의 오픈소스 샌드박스(격리된 실행 환경)를 켜면 안전성은 높이면서 권한 확인 요청은 줄일 수 있습니다.

`/sandbox`를 실행해 켜세요. 샌드박스는 내 컴퓨터에서 돌아가며, 파일과 네트워크를 모두 격리해 줍니다.

<a href="https://x.com/bcherny/status/2021700506465579443"><img src="assets/boris-26-2-12/6.webp" alt="샌드박스 켜기" width="50%" /></a>

---

## 7/ 상태 표시줄 추가하기

맞춤 상태 표시줄은 입력창 바로 아래에 나타나며, 모델, 현재 폴더, 남은 컨텍스트(작업 기억 공간), 비용 등 작업하면서 보고 싶은 정보를 무엇이든 보여 줍니다.

팀원마다 상태 표시줄을 다르게 쓸 수 있습니다. `/statusline`을 쓰면 Claude가 내 `.bashrc`/`.zshrc`를 바탕으로 상태 표시줄을 만들어 줍니다.

<a href="https://x.com/bcherny/status/2021700784019452195"><img src="assets/boris-26-2-12/7.webp" alt="상태 표시줄 추가하기" width="50%" /></a>

---

## 8/ 단축키 바꾸기

Claude Code의 모든 단축키는 바꿀 수 있습니다. `/keybindings`를 실행해 원하는 키를 다시 지정하세요. 설정이 바로 반영되므로 어떤 느낌인지 즉시 확인할 수 있습니다.

<a href="https://x.com/bcherny/status/2021700883873165435"><img src="assets/boris-26-2-12/8.webp" alt="단축키 바꾸기" width="50%" /></a>

---

## 9/ Hook 설정하기

Hook을 쓰면 Claude가 일하는 과정의 정해진 시점마다 원하는 동작을 확실하게 끼워 넣을 수 있습니다.

- 권한 요청을 Slack이나 Opus로 자동으로 보내기
- Claude가 한 차례 응답을 마칠 때 계속 진행하도록 살짝 밀어 주기(에이전트를 띄우거나 프롬프트를 이용해 Claude가 계속할지 판단하게 할 수도 있습니다)
- 도구 사용 전후에 원하는 처리 넣기(예: 나만의 기록 남기기)

시작하려면 Claude에게 hook을 추가해 달라고 하세요.

<a href="https://x.com/bcherny/status/2021701059253874861"><img src="assets/boris-26-2-12/9.webp" alt="Hook 설정하기" width="50%" /></a>

---

## 10/ 로딩 문구 바꾸기

작업 중에 표시되는 로딩 문구(spinner verbs)를 바꿔서 기본 목록에 내 문구를 더하거나 아예 바꿀 수 있습니다. `settings.json`을 버전 관리 저장소에 넣어 두면 팀과 문구를 함께 쓸 수 있습니다.

<a href="https://x.com/bcherny/status/2021701145023197516"><img src="assets/boris-26-2-12/10.webp" alt="로딩 문구 바꾸기" width="50%" /></a>

---

## 11/ 출력 스타일 활용하기

`/config`를 실행해 출력 스타일을 정하면 Claude가 다른 말투나 형식으로 답하게 할 수 있습니다.

- **Explanatory**(설명형) — 새 코드베이스에 익숙해지는 중일 때 추천합니다. Claude가 일하면서 프레임워크와 코드 패턴을 설명해 줍니다
- **Learning**(학습형) — Claude가 코치처럼 내가 직접 코드를 고치도록 이끌어 줍니다
- **Custom**(맞춤형) — 나만의 출력 스타일을 만들어 Claude의 말투를 조정합니다

<a href="https://x.com/bcherny/status/2021701379409273093"><img src="assets/boris-26-2-12/11.webp" alt="출력 스타일 활용하기" width="50%" /></a>

---

## 12/ 무엇이든 내 입맛대로!

Claude Code는 설치한 그대로도 훌륭하게 작동합니다. 하지만 설정을 바꿨다면 `settings.json`을 git에 넣어 팀도 함께 혜택을 보게 하세요. 설정은 여러 단계로 할 수 있습니다.

- 코드베이스 전체
- 특정 하위 폴더
- 나 혼자만
- 회사 전체 정책

설정 항목이 37개, 환경 변수가 84개나 있으니(별도 실행 스크립트를 만들 필요 없이 `settings.json`의 `"env"` 항목을 쓰세요), 원하는 동작은 거의 다 설정할 수 있을 가능성이 큽니다.

<a href="https://x.com/bcherny/status/2021701636075458648"><img src="assets/boris-26-2-12/12.webp" alt="무엇이든 내 입맛대로" width="50%" /></a>

---

## 출처

- [Boris Cherny (@bcherny) X 게시물 — 2026년 2월 12일](https://x.com/bcherny)
- [Claude Code 터미널 설정 문서](https://code.claude.com/docs/en/terminal)
- [Claude Code 플러그인 및 찾아보기 문서](https://code.claude.com/docs/en/discover-plugins)
- [Claude Code 서브에이전트 문서](https://code.claude.com/docs/en/sub-agents)
- [Claude Code 권한 문서](https://code.claude.com/docs/en/permissions)
- [Claude Code 샌드박스 문서](https://code.claude.com/docs/en/sandbox)
- [Claude Code 상태 표시줄 문서](https://code.claude.com/docs/en/statusline)
- [Claude Code 키보드 단축키 문서](https://code.claude.com/docs/en/keybindings)
- [Claude Code Hooks 참고 문서](https://code.claude.com/docs/en/hooks)
- [Claude Code 출력 스타일 문서](https://code.claude.com/docs/en/output-styles)
- [Claude Code 설정 문서](https://code.claude.com/docs/en/settings)
