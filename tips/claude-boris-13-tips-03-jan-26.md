# 내가 Claude Code를 쓰는 법 — Boris Cherny의 팁 13가지

Claude Code를 만든 Boris Cherny([@bcherny](https://x.com/bcherny))가 2026년 1월 3일에 공유한 설정 팁을 정리한 글입니다.

<table width="100%">
<tr>
<td><a href="../">← Claude Code Best Practice로 돌아가기</a></td>
<td align="right"><img src="../!/claude-jumping.svg" alt="Claude" width="60" /></td>
</tr>
</table>

---

## 배경

Boris는 자신의 Claude Code 설정을 공유하면서 "의외로 아주 기본적"이라고 말했습니다. Claude Code는 설치한 그대로도 잘 작동하기 때문에 그는 설정을 많이 바꾸지 않습니다. 쓰는 방법에 정답은 하나가 아닙니다. 팀은 일부러 누구나 원하는 대로 쓰고, 바꾸고, 뜯어고칠 수 있도록 만들고 있습니다. Claude Code 팀원들도 저마다 아주 다르게 씁니다.

<a href="https://x.com/bcherny/status/2007179832300581177"><img src="assets/boris-26-1-3/0.png" alt="Boris Cherny의 소개 트윗" width="50%" /></a>

---

## 1/ Claude 5개를 동시에 돌리기

터미널에서 Claude 5개를 동시에 돌리세요. 탭에 1~5번 번호를 붙이고, Claude가 내 입력을 기다릴 때는 시스템 알림으로 알 수 있게 해 두세요.

참고: [터미널 설정 문서](https://code.claude.com/docs/en/terminal)

<a href="https://x.com/bcherny/status/2007179833990885678"><img src="assets/boris-26-1-3/1.png" alt="Claude 5개를 동시에 돌리기" width="50%" /></a>

---

## 2/ claude.ai/code로 더 많이 동시에 돌리기

내 컴퓨터의 Claude와 함께 claude.ai/code에서도 Claude 5~10개를 동시에 돌리세요. `claude.ai/code`를 이용해 내 컴퓨터에서 하던 세션을 웹 세션으로 넘기고, Chrome에서 직접 세션을 시작하고, 두 환경 사이를 자유롭게 오가세요(teleport).

<a href="https://x.com/bcherny/status/2007179836704600237"><img src="assets/boris-26-1-3/2.png" alt="claude.ai/code로 동시 작업하기" width="50%" /></a>

---

## 3/ 모든 작업에 Opus와 Thinking 쓰기

모든 작업에 Opus 4.5를 thinking(깊이 생각하기) 기능과 함께 쓰세요. Boris가 써 본 코딩 모델 중 최고입니다. Sonnet보다 크고 느리긴 하지만, 일일이 방향을 잡아 줄 일이 적고 도구도 더 잘 다루기 때문에 결국에는 작은 모델을 쓰는 것보다 거의 항상 더 빠릅니다.

<a href="https://x.com/bcherny/status/2007179838864666847"><img src="assets/boris-26-1-3/3.png" alt="Opus와 Thinking 쓰기" width="50%" /></a>

---

## 4/ 팀 전체가 CLAUDE.md 하나를 함께 쓰기

저장소마다 `CLAUDE.md` 하나를 팀이 함께 쓰세요. git에 넣어 두고, 팀원 모두가 일주일에 여러 번 내용을 보태게 하세요. Claude가 무언가를 잘못할 때마다 그 내용을 `CLAUDE.md`에 추가하면, 다음부터는 Claude가 같은 일을 하지 않습니다.

<a href="https://x.com/bcherny/status/2007179840848597422"><img src="assets/boris-26-1-3/4.png" alt="함께 쓰는 CLAUDE.md" width="50%" /></a>

---

## 5/ PR에서 @claude를 태그해 CLAUDE.md 업데이트하기

코드 리뷰를 할 때 동료의 PR(코드 변경 요청)에 `@claude`를 태그해서, 그 PR의 일부로 `CLAUDE.md`에 내용을 추가하게 하세요. 이때 Claude Code GitHub action([install-@hub-action](https://github.com/apps/claude))을 쓰면 됩니다. Boris는 이것을 자기 방식의 "복리 엔지니어링(Compounding Engineering)", 즉 경험이 쌓일수록 점점 더 좋아지는 방식이라고 부릅니다.

<a href="https://x.com/bcherny/status/2007179842928947333"><img src="assets/boris-26-1-3/5.png" alt="PR에서 @claude 태그하기" width="50%" /></a>

---

## 6/ 대부분의 세션은 Plan 모드로 시작하기

대부분의 세션은 Plan 모드(shift+tab 두 번)로 시작하세요. Pull Request를 만드는 것이 목표라면, Plan 모드에서 Claude와 의견을 주고받으며 계획이 마음에 들 때까지 다듬으세요. 그다음 편집 자동 승인 모드로 바꾸면 Claude가 대개 한 번에 끝냅니다. 좋은 계획이 정말 중요합니다.

<a href="https://x.com/bcherny/status/2007179845336527000"><img src="assets/boris-26-1-3/6.png" alt="Plan 모드" width="50%" /></a>

---

## 7/ 반복 작업에는 슬래시 명령 쓰기

하루에도 여러 번 반복하는 "일상 작업 흐름"마다 슬래시 명령을 만들어 쓰세요. 같은 프롬프트를 매번 입력하지 않아도 되고, Claude도 이 작업 흐름을 쓸 수 있게 됩니다. 명령은 git에 저장되며 `.claude/commands/`에 들어 있습니다.

예: `/commit-push-pr` — 커밋하고, 푸시하고, PR을 엽니다.

<a href="https://x.com/bcherny/status/2007179847949500714"><img src="assets/boris-26-1-3/7.png" alt="슬래시 명령" width="50%" /></a>

---

## 8/ 서브에이전트로 자주 하는 작업 자동화하기

서브에이전트 몇 개를 꾸준히 쓰세요. 예를 들어 `code-simplifier`는 Claude가 작업을 마친 뒤 코드를 더 단순하게 정리하고, `verify-app`에는 Claude Code를 처음부터 끝까지 테스트하는 자세한 지침이 들어 있습니다. 서브에이전트는 슬래시 명령처럼 가장 자주 하는 작업 흐름을 자동화하는 도구라고 생각하면 됩니다.

서브에이전트는 `.claude/agents/`에 들어 있습니다.

<a href="https://x.com/bcherny/status/2007179850139000872"><img src="assets/boris-26-1-3/8.png" alt="서브에이전트" width="50%" /></a>

---

## 9/ PostToolUse Hook으로 코드 서식 자동 정리하기

`PostToolUse` hook을 써서 Claude가 쓴 코드의 서식을 정리하세요. Claude는 보통 처음부터 서식이 잘 맞는 코드를 만들지만, 나머지 10%를 hook이 처리해 주면 나중에 CI(자동 검사)에서 서식 오류가 나는 일을 막을 수 있습니다.

```json
"PostToolUse": [
  {
    "matcher": "Write|Edit",
    "hooks": [
      {
        "type": "command",
        "command": "bun run format || true"
      }
    ]
  }
]
```

<a href="https://x.com/bcherny/status/2007179852047335529"><img src="assets/boris-26-1-3/9.png" alt="서식 정리용 PostToolUse hook" width="50%" /></a>

---

## 10/ --dangerously-skip-permissions 대신 권한을 미리 허용하기

`--dangerously-skip-permissions`는 쓰지 마세요. 대신 `/permissions`로 내 환경에서 안전하다고 알고 있는 자주 쓰는 bash 명령을 미리 허용해서, 불필요한 권한 확인 요청을 피하세요. 이런 설정은 대부분 `.claude/settings.json`에 저장되어 팀과 공유됩니다.

<a href="https://x.com/bcherny/status/2007179854077407667"><img src="assets/boris-26-1-3/10.png" alt="권한 미리 허용하기" width="50%" /></a>

---

## 11/ MCP로 Claude가 모든 도구를 쓰게 하기

Claude Code는 내가 쓰는 모든 도구를 씁니다. (MCP 서버를 통해) Slack에서 검색하고 글을 올리기도 하고, (`bq` CLI로) BigQuery 쿼리를 돌려 분석 질문에 답하기도 하고, Sentry에서 오류 기록을 가져오기도 합니다. Slack MCP 설정은 `.mcp.json`에 저장되어 팀과 공유됩니다.

<a href="https://x.com/bcherny/status/2007179856266789204"><img src="assets/boris-26-1-3/11.png" alt="MCP 도구" width="50%" /></a>

---

## 12/ 오래 걸리는 작업은 백그라운드 에이전트로 확인하기

아주 오래 걸리는 작업이라면 다음 중 하나를 쓰세요. (a) 작업이 끝나면 백그라운드 에이전트로 결과를 확인하라고 Claude에게 지시하거나, (b) 에이전트 Stop hook을 써서 이 확인을 더 확실하게 자동으로 하거나, (c) ralph-wiggum 플러그인(원래 @GeoffreyHuntley가 고안한 것)을 쓰세요.

<a href="https://x.com/bcherny/status/2007179858435281082"><img src="assets/boris-26-1-3/12.png" alt="오래 걸리는 작업 확인하기" width="50%" /></a>

---

## 13/ Claude가 스스로 결과를 확인할 방법 주기

Claude Code로 좋은 결과를 얻는 데 아마 가장 중요한 것은, Claude가 자기 작업을 스스로 확인할 수 있는 방법을 주는 것입니다. Claude에게 이런 피드백 과정이 있으면 최종 결과물의 품질이 2~3배 좋아집니다.

Boris가 반영하는 모든 변경 사항은 하나도 빠짐없이 Claude가 테스트합니다.

<a href="https://x.com/bcherny/status/2007179861115511237"><img src="assets/boris-26-1-3/13.png" alt="Claude에게 확인 방법 주기" width="50%" /></a>

---

## 출처

- [Boris Cherny (@bcherny) X 게시물 — 2026년 1월 3일](https://x.com/bcherny/status/2007179832300581177)
