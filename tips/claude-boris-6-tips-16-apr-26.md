# Opus 4.7을 더 잘 활용하는 6가지 팁 — Boris Cherny

Claude Code를 만든 Boris Cherny([@bcherny](https://x.com/bcherny))가 지난 몇 주 동안 Opus 4.7을 직접 써 본 뒤, 2026년 4월 16일에 연속 게시글로 공유한 팁입니다.

<table width="100%">
<tr>
<td><a href="../">← Claude Code 베스트 프랙티스로 돌아가기</a></td>
<td align="right"><img src="../!/claude-jumping.svg" alt="Claude" width="60" /></td>
</tr>
</table>

---

## 배경

몇 주 동안 Opus 4.7을 사내에서 직접 써 보면서 Boris는 "엄청나게 생산적"이라고 느꼈고, 새 모델을 더 잘 활용하는 여섯 가지 방법을 공유했습니다 — 권한 자동화부터 노력 수준 조정, 결과 검증 방식까지 다룹니다.

<a href="https://x.com/bcherny"><img src="assets/boris-26-4-16/0.png" alt="Boris Cherny의 소개 게시글 — Opus 4.7 직접 사용기" width="50%" /></a>

---

## 1/ 자동 모드 — 더 이상 권한 확인 창이 없습니다

Opus 4.7은 복잡하고 오래 걸리는 작업을 아주 잘합니다: 깊이 있는 조사, 코드 정리(리팩터링), 복잡한 기능 개발, 성능 목표를 달성할 때까지 반복하는 작업 등입니다. 예전에는 모델이 이런 긴 작업을 하는 동안 옆에서 계속 지켜보며 승인해 주거나, `--dangerously-skip-permissions`를 써야 했습니다.

Anthropic은 최근 더 안전한 대안으로 **자동 모드(auto mode)**를 내놓았습니다. 이 모드에서는 권한 확인 요청이 AI 기반 판별기로 넘어가고, 판별기가 그 명령을 실행해도 안전한지 판단합니다.

- 안전하면 자동으로 승인합니다
- 위험하면 멈추고 사용자에게 물어봅니다

즉, 모델이 일하는 동안 옆에서 지켜볼 필요가 없어집니다. 게다가 여러 개의 Claude를 동시에 돌릴 수도 있습니다 — 안전하다면 다음 Claude로 관심을 옮기면 됩니다.

자동 모드는 이제 Max, Teams, Enterprise 사용자의 Opus 4.7에서 쓸 수 있습니다. CLI에서는 **Shift+Tab**을 눌러 `Ask permissions` → `Plan mode` → `Auto mode` 사이를 전환하고, Desktop이나 VS Code에서는 드롭다운 메뉴에서 고르면 됩니다.

<a href="https://x.com/bcherny"><img src="assets/boris-26-4-16/1.png" alt="자동 모드에 대해 설명하는 Boris Cherny" width="50%" /></a>

---

## 2/ 새로운 /fewer-permission-prompts 스킬

Anthropic은 새로운 `/fewer-permission-prompts` 스킬을 공개했습니다. 이 스킬은 지난 세션 기록을 훑어보면서, 안전한데도 계속 권한을 물어보는 자주 쓰는 bash 및 MCP 명령을 찾아냅니다. 그런 다음 권한 허용 목록(allowlist)에 추가할 명령 목록을 추천해 줍니다.

특히 자동 모드를 쓰지 않는다면, 이 스킬로 권한 설정을 다듬어 불필요한 권한 확인 창을 줄이세요.

<a href="https://x.com/bcherny"><img src="assets/boris-26-4-16/2.png" alt="/fewer-permission-prompts 스킬에 대해 설명하는 Boris Cherny" width="50%" /></a>

---

## 3/ 요약(Recaps)

Anthropic은 Opus 4.7 출시를 준비하며 이번 주 초에 **요약(recaps)** 기능을 내놓았습니다. 요약은 에이전트가 무엇을 했고 다음에 무엇을 할지 짧게 정리해 주는 기능입니다.

몇 분 또는 몇 시간 뒤에 오래 돌아가던 세션으로 돌아왔을 때 아주 유용합니다.

```
* Cogitated for 6m 27s

* recap: Fixing the post-submit transcript shift bug. The styling-flash
  part is shipped as PR #29869 (auto-merge on, posted to stamps). Next:
  I need a screen recording of the remaining horizontal rewrap on `cc -c`
  to target that separate cause. (disable recaps in /config)
```

요약이 필요 없다면 `/config`에서 끌 수 있습니다.

<a href="https://x.com/bcherny"><img src="assets/boris-26-4-16/3.png" alt="요약 기능에 대해 설명하는 Boris Cherny" width="50%" /></a>

---

## 4/ 집중 모드(Focus Mode)

Boris는 CLI의 새로운 **집중 모드(focus mode)**를 아주 마음에 들어 합니다. 이 모드는 중간 작업 과정을 모두 숨기고 최종 결과에만 집중하게 해 줍니다. 이제 모델이 알맞은 명령을 실행하고 알맞게 수정할 것이라고 대체로 믿을 수 있는 수준이 되었기 때문에, 그는 최종 결과만 확인합니다.

`/focus`로 켜고 끌 수 있습니다.

<a href="https://x.com/bcherny"><img src="assets/boris-26-4-16/4.png" alt="집중 모드에 대해 설명하는 Boris Cherny" width="50%" /></a>

---

## 5/ 노력 수준(Effort Level) 설정하기

Opus 4.7은 생각할 양을 미리 정해 두는 방식(thinking budget) 대신 **적응형 사고(adaptive thinking)**를 씁니다. 모델이 생각을 더 많이 또는 더 적게 하도록 하려면 노력 수준(effort)을 조정하세요.

- **낮은 노력 수준** — 응답이 더 빠르고 토큰(사용량)을 덜 씁니다
- **높은 노력 수준** — 가장 높은 지능과 능력을 발휘합니다

슬라이더에는 다섯 단계가 있습니다: `low` · `medium` · `high` · `xhigh` · `max` — 왼쪽은 속도, 오른쪽은 지능 쪽입니다.

<a href="https://x.com/bcherny"><img src="assets/boris-26-4-16/5.png" alt="노력 수준에 대해 설명하는 Boris Cherny" width="50%" /></a>

---

## 6/ Claude가 스스로 작업을 검증할 수 있게 하기

마지막으로, Claude가 자기 작업을 확인할 방법을 꼭 마련해 주세요. 이것은 늘 중요했지만 — 이제 4.7은 Claude에서 얻을 수 있는 성과를 2~3배로 높여 주기 때문에, 그 어느 때보다 더 중요해졌습니다.

검증 방법은 작업 종류에 따라 다릅니다.

- **백엔드 작업** — Claude가 서버나 서비스를 직접 실행해 처음부터 끝까지 테스트하게 하세요
- **프런트엔드 작업** — [Claude Chromium 확장 프로그램](https://code.claude.com/docs/en/chrome)을 써서 Claude가 브라우저를 직접 조작할 수 있게 하세요
- **데스크톱 앱** — Computer Use를 쓰세요

요즘 Boris의 프롬프트는 `Claude do blah blah /go` 같은 형태입니다. 여기서 `/go`는 다음을 수행하는 스킬입니다.

1. bash, 브라우저, 또는 Computer Use로 처음부터 끝까지 스스로 테스트합니다
2. `/simplify`를 실행합니다
3. PR을 올립니다

오래 걸리는 작업일수록 검증이 더 중요합니다 — 나중에 작업으로 돌아왔을 때 코드가 제대로 동작한다는 것을 알 수 있기 때문입니다.

<a href="https://x.com/bcherny"><img src="assets/boris-26-4-16/6.png" alt="검증에 대해 설명하는 Boris Cherny" width="50%" /></a>

---

## 출처

- [X의 Boris Cherny (@bcherny) — 2026년 4월 16일](https://x.com/bcherny)
