# Claude Code의 숨은 기능, 잘 안 쓰이는 기능 15가지 — Boris Cherny

Claude Code를 만든 Boris Cherny([@bcherny](https://x.com/bcherny))가 2026년 3월 30일에 공유한 팁을 정리했습니다.

<table width="100%">
<tr>
<td><a href="../">← Claude Code 베스트 프랙티스로 돌아가기</a></td>
<td align="right"><img src="../!/claude-jumping.svg" alt="Claude" width="60" /></td>
</tr>
</table>

---

## 배경

Boris는 Claude Code에서 자신이 좋아하는 숨은 기능과 잘 활용되지 않는 기능들을 소개했습니다. 그중에서도 본인이 가장 자주 쓰는 기능 위주입니다.

<a href="https://x.com/bcherny/status/2038454336355999749"><img src="assets/boris-26-3-30/0.png" alt="Boris Cherny의 소개 게시글" width="50%" /></a>

---

## 1/ Claude Code에는 모바일 앱이 있습니다

Claude Code에 모바일 앱이 있다는 것을 알고 계셨나요? Boris는 코드의 상당 부분을 iOS 앱에서 작성합니다 — 노트북을 열지 않고도 수정할 수 있어 편리합니다.

- iOS/Android용 Claude 앱을 내려받으세요
- 왼쪽의 **Code** 탭으로 이동하세요
- 휴대폰에서 바로 변경 사항을 검토하고, PR(코드 변경 요청)을 승인하고, 코드를 작성할 수 있습니다

<a href="https://x.com/bcherny/status/2038454337811386436"><img src="assets/boris-26-3-30/1.png" alt="Claude Code 모바일 앱" width="50%" /></a>

---

## 2/ 모바일/웹/데스크톱과 터미널 사이에서 세션 옮기기

`claude --teleport` 또는 `/teleport`를 실행하면 클라우드에서 진행하던 세션을 내 컴퓨터에서 이어서 할 수 있습니다. 반대로 `/remote-control`을 실행하면 내 컴퓨터에서 돌아가는 세션을 휴대폰이나 웹에서 조종할 수 있습니다.

- **Teleport**: 클라우드 세션을 내 컴퓨터의 터미널로 가져옵니다
- **Remote Control**: 어떤 기기에서든 내 컴퓨터의 세션을 조종할 수 있게 해 줍니다
- Boris는 `/config`에서 **"Enable Remote Control for all sessions"**(모든 세션에 원격 조종 켜기)를 설정해 두었습니다

<a href="https://x.com/bcherny/status/2038454339933548804"><img src="assets/boris-26-3-30/2.png" alt="Teleport와 Remote Control" width="50%" /></a>

---

## 3/ /loop와 /schedule — 가장 강력한 기능 두 가지

이 기능을 쓰면 Claude가 정해진 간격마다 자동으로 실행되도록 예약할 수 있으며, 한 번에 최대 일주일까지 가능합니다. Boris는 자기 컴퓨터에서 여러 개의 반복 작업을 돌리고 있습니다.

- `/loop 5m /babysit` — 코드 리뷰 의견을 자동으로 반영하고, 자동으로 리베이스(최신 코드에 맞춰 다시 정리)하고, PR이 실제 서비스에 반영될 때까지 챙깁니다
- `/loop 30m /slack-feedback` — 30분마다 Slack에 올라온 피드백을 반영한 PR을 자동으로 올립니다
- `/loop /post-merge-sweeper` — 본인이 놓친 코드 리뷰 의견을 처리하는 PR을 올립니다
- `/loop 1h /pr-pruner` — 오래되었거나 더 이상 필요 없는 PR을 닫습니다
- ...그 밖에도 아주 많습니다!

반복되는 업무 흐름을 스킬 + 반복 작업으로 바꿔 보세요. 효과가 큽니다.

<a href="https://x.com/bcherny/status/2038454341884154269"><img src="assets/boris-26-3-30/3.png" alt="/loop와 /schedule" width="50%" /></a>

---

## 4/ 훅(Hooks)으로 정해진 동작을 확실하게 실행하기

훅을 쓰면 에이전트가 작동하는 각 단계에서 원하는 동작을 실행할 수 있습니다. 예를 들면 다음과 같습니다.

- Claude를 시작할 때마다 필요한 정보를 **자동으로 불러오기** (`SessionStart`)
- 모델이 실행하는 **모든 bash 명령을 기록하기** (`PreToolUse`)
- **권한 확인 요청을 WhatsApp으로 보내** 승인/거절하기 (`PermissionRequest`)
- Claude가 멈출 때마다 **계속하라고 재촉하기** (`Stop`)

<a href="https://x.com/bcherny/status/2038454343519932844"><img src="assets/boris-26-3-30/4.png" alt="훅 사용하기" width="50%" /></a>

---

## 5/ Cowork Dispatch

Boris는 컴퓨터 앞에 없을 때 Slack과 이메일을 확인하고, 파일을 관리하고, 노트북에서 여러 일을 처리하려고 매일 Dispatch를 씁니다. 코딩을 하지 않을 때는 Dispatch로 일을 맡깁니다.

- Dispatch는 Claude Desktop 앱을 위한 **안전한 원격 조종** 기능입니다
- 사용자의 허락을 받아 MCP, 브라우저, 컴퓨터를 사용할 수 있습니다
- 어디서든 코딩이 아닌 일을 Claude에게 맡기는 방법이라고 생각하면 됩니다

<a href="https://x.com/bcherny/status/2038454345419936040"><img src="assets/boris-26-3-30/5.png" alt="Cowork Dispatch" width="50%" /></a>

---

## 6/ 프런트엔드 작업에는 Chrome 확장 프로그램 쓰기

Claude Code를 쓸 때 가장 중요한 팁: **Claude가 자기 결과물을 확인할 수 있는 방법을 주세요.** 그렇게 하면 Claude는 결과가 훌륭해질 때까지 계속 고쳐 나갑니다.

- 누군가에게 웹사이트를 만들어 달라고 하면서 브라우저는 못 쓰게 한다고 생각해 보세요 — 결과물이 보기 좋게 나오기 어렵겠죠
- Claude에게 브라우저를 주면, 코드를 작성하고 보기 좋아질 때까지 계속 다듬습니다
- Boris는 웹 코드를 작업할 때마다 Chrome 확장 프로그램을 씁니다 — 비슷한 다른 MCP보다 더 안정적으로 동작하는 편입니다

<a href="https://x.com/bcherny/status/2038454347156398333"><img src="assets/boris-26-3-30/6.png" alt="프런트엔드용 Chrome 확장 프로그램" width="50%" /></a>

---

## 7/ Claude Desktop 앱으로 웹 서버를 자동 실행하고 테스트하기

같은 맥락에서, Desktop 앱에는 Claude가 **웹 서버를 자동으로 실행하고 내장 브라우저에서 테스트까지 하는 기능**이 들어 있습니다.

- CLI나 VSCode에서도 Chrome 확장 프로그램으로 비슷하게 설정할 수 있습니다
- 아니면 모든 것이 통합된 Desktop 앱을 그냥 쓰면 됩니다

<a href="https://x.com/bcherny/status/2038454348804714642"><img src="assets/boris-26-3-30/7.png" alt="Desktop 앱의 웹 서버 테스트" width="50%" /></a>

---

## 8/ 세션 갈라 내기(Fork)

기존 세션을 어떻게 갈라 내는지(복제해서 따로 이어 가는지) 묻는 분이 많습니다. 방법은 두 가지입니다.

1. 세션 안에서 `/branch`를 실행합니다
2. CLI에서 `claude --resume <session-id> --fork-session`을 실행합니다

`/branch`는 갈라진 대화를 만들고, 이제 그 갈라진 대화 안에 있게 됩니다. 원래 대화로 돌아가려면 `claude -r <original-session-id>`를 쓰세요.

<a href="https://x.com/bcherny/status/2038454350214041740"><img src="assets/boris-26-3-30/8.png" alt="세션 갈라 내기" width="50%" /></a>

---

## 9/ 곁가지 질문에는 /btw 쓰기

Boris는 에이전트가 일하는 동안 간단한 질문을 할 때 이 기능을 늘 씁니다. `/btw`를 쓰면 에이전트가 하던 작업을 방해하지 않고 곁가지 질문을 할 수 있습니다.

예시:
```
/btw how do I spell dachshund?
> dachshund — German for "badger dog" (dachs + badger, hund + dog).
↑/↓ to scroll · Space, Enter, or Escape to dismiss
```

<a href="https://x.com/bcherny/status/2038454351849787485"><img src="assets/boris-26-3-30/9.png" alt="곁가지 질문용 /btw" width="50%" /></a>

---

## 10/ Git 워크트리(Worktree) 쓰기

Claude Code는 git 워크트리를 깊이 지원합니다. 워크트리는 같은 저장소에서 여러 작업을 동시에 진행할 때 꼭 필요합니다. Boris는 **항상 수십 개의 Claude를 동시에 돌리는데**, 바로 이 방법을 씁니다.

- `claude -w`로 워크트리에서 새 세션을 시작하세요
- 또는 Claude Desktop 앱에서 **"worktree" 체크박스**를 누르세요
- git이 아닌 다른 버전 관리 도구를 쓴다면, `WorktreeCreate` 훅으로 워크트리를 만드는 방식을 직접 정할 수 있습니다

<a href="https://x.com/bcherny/status/2038454353787519164"><img src="assets/boris-26-3-30/10.png" alt="Git 워크트리" width="50%" /></a>

---

## 11/ /batch로 대규모 변경 작업을 나눠서 처리하기

`/batch`는 먼저 사용자에게 몇 가지를 물어본 뒤, Claude가 작업을 필요한 만큼 많은 **워크트리 에이전트**(수십, 수백, 심지어 수천 개)에게 나눠 맡겨 끝내게 합니다.

- 대규모 코드 이전(마이그레이션)이나 동시에 나눠서 할 수 있는 다른 작업에 쓰세요
- 각 워크트리 에이전트는 자기만의 코드 사본에서 독립적으로 일합니다

<a href="https://x.com/bcherny/status/2038454355469484142"><img src="assets/boris-26-3-30/11.png" alt="대규모 변경 작업용 /batch" width="50%" /></a>

---

## 12/ --bare로 SDK 시작 속도를 최대 10배 높이기

기본적으로 `claude -p`(또는 TypeScript나 Python SDK)를 실행하면, Claude는 내 컴퓨터에 있는 CLAUDE.md 파일, 설정, MCP를 찾아봅니다. 하지만 사람이 대화하지 않는 자동 실행에서는, 대부분 `--system-prompt`, `--mcp-config`, `--settings` 등으로 무엇을 불러올지 직접 지정하고 싶을 것입니다.

- 이것은 SDK를 처음 만들 때 설계에서 놓친 부분이었습니다
- 앞으로 나올 버전에서는 기본값이 `--bare`로 바뀔 예정입니다
- 지금은 이 플래그를 직접 붙이면 **최대 10배 빠르게 시작**할 수 있습니다

```bash
claude -p "summarize this codebase" \
    --output-format=stream-json \
    --verbose \
    --bare
```

<a href="https://x.com/bcherny/status/2038454357088457168"><img src="assets/boris-26-3-30/12.png" alt="SDK 시작용 --bare 플래그" width="50%" /></a>

---

## 13/ --add-dir로 Claude가 더 많은 폴더에 접근하게 하기

여러 저장소를 넘나들며 작업할 때, Boris는 보통 한 저장소에서 Claude를 시작한 뒤 `--add-dir`(또는 `/add-dir`)로 다른 저장소도 볼 수 있게 합니다.

- 이렇게 하면 Claude에게 그 저장소의 존재를 알려 줄 뿐 아니라, 그 저장소에서 작업할 **권한도 줍니다**
- 또는 팀의 `settings.json`에 `"additionalDirectories"`를 추가하면, Claude Code를 시작할 때마다 추가 폴더를 항상 불러옵니다

<a href="https://x.com/bcherny/status/2038454359047156203"><img src="assets/boris-26-3-30/13.png" alt="여러 저장소용 --add-dir" width="50%" /></a>

---

## 14/ --agent로 Claude Code에 맞춤 시스템 프롬프트와 도구 주기

맞춤 에이전트는 강력한 기본 기능인데도 자주 간과됩니다. 쓰는 방법은 간단합니다. `.claude/agents/`에 새 에이전트를 정의한 다음, 이렇게 실행하세요.

```bash
claude --agent=<your agent's name>
```

- 에이전트마다 쓸 수 있는 도구를 제한하고, 설명을 따로 붙이고, 특정 모델을 지정할 수 있습니다
- 읽기 전용 에이전트, 리뷰 전문 에이전트, 특정 분야 전용 도구를 만들 때 아주 좋습니다

<a href="https://x.com/bcherny/status/2038454360418787764"><img src="assets/boris-26-3-30/14.png" alt="맞춤 시스템 프롬프트용 --agent" width="50%" /></a>

---

## 15/ /voice로 음성 입력 켜기

재미있는 사실: Boris는 코딩의 대부분을 타이핑 대신 Claude에게 말로 해서 합니다.

- CLI에서 `/voice`를 실행한 뒤 스페이스바를 누른 채로 말하세요
- Desktop에서는 음성 버튼을 누르세요
- 또는 iOS 설정에서 받아쓰기를 켜세요

<a href="https://x.com/bcherny/status/2038454362226467112"><img src="assets/boris-26-3-30/15.png" alt="음성 입력용 /voice" width="50%" /></a>

---

## 출처

- [X의 Boris Cherny (@bcherny) — 2026년 3월 30일](https://x.com/bcherny/status/2038454336355999749)
