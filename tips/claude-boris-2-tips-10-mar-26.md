# 코드 리뷰와 테스트 타임 컴퓨트 — Boris Cherny의 팁

Claude Code를 만든 Boris Cherny([@bcherny](https://x.com/bcherny))가 2026년 3월 10일에 공유한 내용을 정리했습니다.

<table width="100%">
<tr>
<td><a href="../">← Claude Code 베스트 프랙티스로 돌아가기</a></td>
<td align="right"><img src="../!/claude-jumping.svg" alt="Claude" width="60" /></td>
</tr>
</table>

---

## 1/ Code Review 기능 소개

Claude Code의 새 기능: **Code Review**. 여러 에이전트가 한 팀처럼 움직이며 모든 PR(코드 변경 요청)을 꼼꼼하게 검토합니다.

- 원래는 Anthropic 내부 팀을 위해 먼저 만들었습니다 — 올해 엔지니어 한 명이 만들어 내는 코드 양이 **200% 늘었고**, 리뷰가 병목이 되었기 때문입니다
- Boris는 몇 주 동안 이 기능을 써 왔는데, 혼자서는 놓쳤을 실제 버그를 많이 찾아 준다고 합니다
- PR이 열리면 Claude가 에이전트 팀을 보내 버그를 찾아냅니다

<a href="https://x.com/bcherny/status/2031089411820228645"><img src="assets/boris-26-3-10/0.png" alt="Code Review를 발표하는 Boris Cherny" width="50%" /></a>

---

## 2/ 테스트 타임 컴퓨트와 여러 개의 컨텍스트 창

대략 말하면, 코딩 문제에 토큰(AI가 처리하는 작업량)을 많이 쓸수록 결과가 좋아집니다. Boris는 이것을 **테스트 타임 컴퓨트(test time compute)**라고 부릅니다.

- **컨텍스트 창(대화 기억 공간)을 따로 나눠 쓰면** 결과가 더 좋아집니다 — 서브에이전트가 효과적인 이유가 바로 이것이며, 똑같은 모델을 쓰더라도 한 에이전트가 만든 버그를 다른 에이전트가 찾아낼 수 있는 이유이기도 합니다
- 엔지니어 팀과 비슷합니다: Boris가 버그를 만들면, 그 코드를 리뷰하는 동료가 Boris 본인보다 더 확실하게 버그를 찾아낼 수 있습니다
- 궁극적으로는 에이전트가 버그 없는 완벽한 코드를 쓰게 되겠지만 — 그때까지는 **서로 독립된 여러 컨텍스트 창**을 쓰는 것이 좋은 방법인 경우가 많습니다

<a href="https://x.com/bcherny/status/2031151689219321886"><img src="assets/boris-26-3-10/1.png" alt="테스트 타임 컴퓨트에 대해 설명하는 Boris Cherny" width="50%" /></a>

---

## 출처

- [X의 Boris Cherny (@bcherny) — 2026년 3월 10일](https://x.com/bcherny)
