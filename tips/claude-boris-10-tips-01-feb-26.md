# Claude Code 활용 팁 10가지 — Claude Code 팀이 직접 알려주는 방법

Claude Code를 만든 Boris Cherny([@bcherny](https://x.com/bcherny))가 2026년 2월 1일에 공유한 팀의 팁을 정리한 글입니다.

<table width="100%">
<tr>
<td><a href="../">← Claude Code Best Practice로 돌아가기</a></td>
<td align="right"><img src="../!/claude-jumping.svg" alt="Claude" width="60" /></td>
</tr>
</table>

---

## 배경

Boris는 Claude Code 팀에게서 직접 모은 Claude Code 활용 팁을 공유했습니다. 팀이 Claude를 쓰는 방식은 Boris 개인이 쓰는 방식과 다릅니다. 기억하세요. Claude Code를 쓰는 데 정답은 하나가 아닙니다. 사람마다 설정이 모두 다릅니다. 직접 이것저것 시도해 보면서 나에게 맞는 방법을 찾아보세요!

<a href="https://x.com/bcherny/status/2017742741636321619"><img src="assets/boris-26-2-1/0.png" alt="Boris Cherny의 소개 트윗" width="50%" /></a>

---

## 1/ 여러 작업을 동시에 진행하기

git worktree(같은 프로젝트를 여러 작업 공간으로 나눠 쓰는 기능)를 한 번에 3~5개 만들고, 각각에서 Claude 세션을 따로 동시에 돌리세요. 생산성을 가장 크게 끌어올리는 방법이자, 팀이 꼽은 최고의 팁입니다. Boris 개인은 git 체크아웃을 여러 개 쓰지만, Claude Code 팀원 대부분은 worktree를 더 좋아합니다. 그래서 `@amorisscode`가 Claude Desktop 앱에 worktree 기본 지원 기능을 직접 넣기도 했습니다!

어떤 사람들은 worktree마다 이름을 붙이고 셸 단축 명령(`2a`, `2b`, `2c`)을 만들어 키 한 번으로 오갈 수 있게 해 둡니다. 로그를 읽고 BigQuery를 돌리는 용도로만 쓰는 "분석 전용" worktree를 따로 두는 사람도 있습니다.

참고: [Worktrees 문서](https://code.claude.com/docs/en/common...)

<a href="https://x.com/bcherny/status/2017742743125299476"><img src="assets/boris-26-2-1/1.png" alt="여러 작업을 동시에 진행하기" width="50%" /></a>

---

## 2/ 복잡한 작업은 항상 Plan 모드로 시작하기

계획 세우는 데 힘을 쏟으세요. 그래야 Claude가 실제 구현을 한 번에 끝낼 수 있습니다.

어떤 팀원은 Claude 하나에게 계획을 쓰게 한 다음, 두 번째 Claude를 띄워 선임 엔지니어 입장에서 그 계획을 검토하게 합니다.

또 다른 팀원은 일이 꼬이기 시작하면 바로 Plan 모드로 돌아가 계획을 다시 세운다고 합니다. 억지로 밀어붙이지 마세요. 이 팀원은 만드는 단계뿐 아니라 결과를 확인하는 단계에서도 Plan 모드에 들어가라고 Claude에게 분명히 지시합니다.

<a href="https://x.com/bcherny/status/2017742745365057733"><img src="assets/boris-26-2-1/2.png" alt="복잡한 작업은 항상 Plan 모드로 시작하기" width="50%" /></a>

---

## 3/ CLAUDE.md에 공들이기

Claude의 실수를 바로잡을 때마다 마지막에 이렇게 말하세요. "같은 실수를 다시 하지 않도록 CLAUDE.md를 업데이트해 줘." Claude는 스스로 지킬 규칙을 놀라울 만큼 잘 씁니다.

시간을 두고 `CLAUDE.md`를 과감하게 다듬으세요. Claude의 실수가 눈에 띄게 줄어들 때까지 계속 고쳐 나가세요.

한 엔지니어는 작업이나 프로젝트마다 메모 폴더를 관리하게 하고, PR(코드 변경 요청)을 하나 마칠 때마다 그 메모를 업데이트하게 합니다. 그런 다음 `CLAUDE.md`가 그 폴더를 참고하도록 연결해 둡니다.

<a href="https://x.com/bcherny/status/2017742747067945390"><img src="assets/boris-26-2-1/3.png" alt="CLAUDE.md에 공들이기" width="50%" /></a>

---

## 4/ 나만의 Skill을 만들고 Git에 저장하기

이렇게 해 두면 모든 프로젝트에서 다시 쓸 수 있습니다. 팀의 팁은 다음과 같습니다.

- 하루에 두 번 이상 하는 일이 있다면 Skill이나 명령으로 만들어 두세요
- `/techdebt` 슬래시 명령을 만들어 매 세션이 끝날 때 실행하고, 중복된 코드를 찾아 없애세요
- Slack, GDrive, Asana, GitHub의 최근 7일치 내용을 한곳에 모아 주는 슬래시 명령을 만들어 두세요
- 데이터 분석 엔지니어처럼 일하는 에이전트를 만들어 dbt 모델 작성, 코드 리뷰, 개발 환경에서의 변경 사항 테스트를 맡기세요

참고: [Skill로 Claude 확장하기 — Claude Code 문서](https://code.claude.com/docs/en/skills)

<a href="https://x.com/bcherny/status/2017742748984742078"><img src="assets/boris-26-2-1/4.png" alt="나만의 Skill 만들기" width="50%" /></a>

---

## 5/ 버그 대부분은 Claude가 스스로 고친다

팀은 이렇게 합니다.

Slack MCP를 켜고, Slack에 올라온 버그 관련 대화 내용을 Claude에 붙여 넣은 다음 "고쳐 줘"라고만 하세요. 다른 화면으로 오갈 필요가 전혀 없습니다.

아니면 그냥 "실패하는 CI 테스트를 고쳐 줘"라고 하세요. 어떻게 고칠지 하나하나 지시하지 마세요.

여러 서버로 나뉜 시스템의 문제를 찾을 때는 Claude에게 docker 로그를 보게 하세요. 이 일을 생각보다 훨씬 잘합니다.

<a href="https://x.com/bcherny/status/2017742750473720121"><img src="assets/boris-26-2-1/5.png" alt="버그 대부분은 Claude가 스스로 고친다" width="50%" /></a>

---

## 6/ 프롬프트 실력 키우기

a. **Claude에게 도전하세요.** "이 변경 사항에 대해 나를 꼼꼼히 검증해 줘. 내가 네 테스트를 통과하기 전까지는 PR을 만들지 마."라고 말해 보세요. Claude를 나의 검토자로 만드는 것입니다. 또는 "이게 제대로 동작한다는 걸 증명해 줘"라고 하고, Claude가 main 브랜치와 내 작업 브랜치의 동작 차이를 비교하게 하세요.

b. **수정 결과가 그저 그렇다면** 이렇게 말하세요. "지금까지 알게 된 걸 다 고려해서, 이건 버리고 깔끔한 해결책으로 다시 구현해 줘."

c. **일을 맡기기 전에 요구사항을 자세히 적어** 애매한 부분을 줄이세요. 구체적으로 말할수록 결과가 좋아집니다.

<a href="https://x.com/bcherny/status/2017742752566632544"><img src="assets/boris-26-2-1/6.png" alt="프롬프트 실력 키우기" width="50%" /></a>

---

## 7/ 터미널과 작업 환경 설정

팀은 Ghostty를 정말 좋아합니다! 여러 사람이 화면 출력이 매끄럽고(synchronized rendering), 24비트 색상을 지원하며, 유니코드 문자를 제대로 표시해 준다는 점을 좋아합니다.

여러 Claude를 동시에 다루기 쉽게 하려면 `/statusline`으로 상태 표시줄을 바꿔서 컨텍스트(Claude가 기억하는 대화 분량) 사용량과 현재 git 브랜치가 항상 보이게 하세요. 많은 사람이 터미널 탭에 색과 이름을 붙이고, 때로는 tmux를 써서 작업이나 worktree 하나당 탭 하나씩 둡니다.

음성 받아쓰기를 쓰세요. 말하는 속도는 타이핑보다 3배 빠르고, 그 덕분에 프롬프트도 훨씬 자세해집니다. (macOS에서는 fn 키를 두 번 누르세요)

참고: [터미널 설정 문서](https://code.claude.com/docs/en/termin...)

<a href="https://x.com/bcherny/status/2017742753971769626"><img src="assets/boris-26-2-1/7.png" alt="터미널과 작업 환경 설정" width="50%" /></a>

---

## 8/ 서브에이전트 활용하기

a. Claude가 문제에 더 많은 계산 자원을 쓰게 하고 싶다면, 요청 끝에 "use subagents"(서브에이전트를 써 줘)를 붙이세요.

b. 개별 작업을 서브에이전트에게 넘기면 메인 에이전트의 컨텍스트 창(작업 기억 공간)을 깔끔하고 집중된 상태로 유지할 수 있습니다.

c. hook을 이용해 권한 요청을 Opus 4.5로 보내세요. Opus가 공격 시도가 있는지 살펴보고 안전한 요청은 자동으로 승인하게 할 수 있습니다. 참고: [Hooks 문서](https://code.claude.com/docs/en/hooks#...)

<a href="https://x.com/bcherny/status/2017742755737555434"><img src="assets/boris-26-2-1/8.png" alt="서브에이전트 활용하기" width="50%" /></a>

---

## 9/ 데이터와 분석에 Claude 활용하기

Claude Code에게 "bq" CLI를 써서 지표를 그때그때 가져오고 분석해 달라고 하세요. 팀은 BigQuery Skill을 코드 저장소에 넣어 두었고, 모두가 Claude Code 안에서 바로 분석 쿼리를 돌릴 때 이걸 씁니다. Boris 개인은 6개월 넘게 SQL을 한 줄도 직접 쓰지 않았습니다.

이 방법은 CLI, MCP, API 중 하나라도 있는 데이터베이스라면 어디든 통합니다.

<a href="https://x.com/bcherny/status/2017742757666902374"><img src="assets/boris-26-2-1/9.png" alt="데이터와 분석에 Claude 활용하기" width="50%" /></a>

---

## 10/ Claude와 함께 배우기

Claude Code를 학습에 활용하는 팀의 팁 몇 가지입니다.

a. `/config`에서 "Explanatory"(설명형) 또는 "Learning"(학습형) 출력 스타일을 켜세요. Claude가 무엇을 왜 바꿨는지 설명해 줍니다.

b. 낯선 코드를 설명하는 시각적인 HTML 발표 자료를 Claude에게 만들어 달라고 하세요. 슬라이드를 놀라울 만큼 잘 만듭니다!

c. 새로운 프로토콜이나 코드베이스를 이해하기 쉽도록 Claude에게 ASCII 다이어그램(문자로 그린 도식)을 그려 달라고 하세요.

d. 간격 반복 학습 Skill을 만들어 보세요. 내가 이해한 내용을 설명하면, Claude가 빈 곳을 채우는 추가 질문을 하고 그 결과를 저장해 둡니다.

<a href="https://x.com/bcherny/status/2017742759218794768"><img src="assets/boris-26-2-1/10.png" alt="Claude와 함께 배우기" width="50%" /></a>

---

## 출처

- [Boris Cherny (@bcherny) X 게시물 — 2026년 2월 1일](https://x.com/bcherny/status/2017742741636321619)
