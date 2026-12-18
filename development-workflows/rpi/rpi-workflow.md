# RPI 작업 흐름

**RPI** = **R**esearch(조사) → **P**lan(계획) → **I**mplement(구현)

단계마다 점검 관문을 두는 체계적인 개발 작업 흐름입니다. 실현 가능성이 없는 기능에 헛수고하는 것을 막고, 문서가 빠짐없이 남도록 해 줍니다.

<table width="100%">
<tr>
<td><a href="../../">← Claude Code Best Practice로 돌아가기</a></td>
<td align="right"><img src="../../!/claude-jumping.svg" alt="Claude" width="60" /></td>
</tr>
</table>

---

## 개요

![RPI 작업 흐름](rpi-workflow.svg)

---

## 설치

`.claude` 폴더(`agents/`와 `commands/rpi/`가 들어 있음)를 내 저장소의 최상위 폴더에 복사한 다음, `rpi/plans` 폴더를 만드세요.

---

## 작업 흐름 예시

### 기능: 사용자 로그인(인증)

**1단계: 설명하기**
```
User: "Add OAuth2 authentication with Google and GitHub providers"

1. Claude generates plan
   → Output: rpi/plans/oauth2-authentication.md
2. Create feature folder: rpi/oauth2-authentication/
3. Copy the plan into the feature folder
4. Rename the plan to REQUEST.md
   → Final: rpi/oauth2-authentication/REQUEST.md
```

**2단계: 조사**
```bash
/rpi:research rpi/oauth2-authentication/REQUEST.md
```
결과물:
- 분석 내용이 담긴 `research/RESEARCH.md`
- 판정: **GO** (실현 가능하고, 전략과 맞음)

**3단계: 계획**
```bash
/rpi:plan oauth2-authentication
```
결과물:
- `plan/pm.md` - 사용자 스토리와 완료 기준
- `plan/ux.md` - 로그인 화면 흐름
- `plan/eng.md` - 기술 구조
- `plan/PLAN.md` - 3개 단계, 15개 작업

**4단계: 구현**
```bash
/rpi:implement oauth2-authentication
```
진행 상황:
- 1단계: 백엔드 기초 → 통과(PASS)
- 2단계: 프런트엔드 연동 → 통과(PASS)
- 3단계: 테스트 및 마무리 → 통과(PASS)

결과: 기능 완성, PR(변경 요청) 올릴 준비 완료.

---

## 기능 폴더 구조

모든 기능 작업은 `rpi/{feature-slug}/` 안에 모입니다.

```
rpi/{feature-slug}/
├── REQUEST.md              # Step 1: Initial feature description
├── research/
│   └── RESEARCH.md         # Step 2: GO/NO-GO analysis
├── plan/
│   ├── PLAN.md             # Step 3: Implementation roadmap
│   ├── pm.md               # Product requirements
│   ├── ux.md               # UX design
│   └── eng.md              # Technical specification
└── implement/
    └── IMPLEMENT.md        # Step 4: Implementation record
```

---

## 에이전트와 명령어

| 명령어 | 사용하는 에이전트 |
|---------|-------------|
| `/rpi:research` | requirement-parser, product-manager, Explore, senior-software-engineer, technical-cto-advisor, documentation-analyst-writer |
| `/rpi:plan` | senior-software-engineer, product-manager, ux-designer, documentation-analyst-writer |
| `/rpi:implement` | Explore, senior-software-engineer, code-reviewer |