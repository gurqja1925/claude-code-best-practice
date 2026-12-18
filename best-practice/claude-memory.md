# Claude 메모리

CLAUDE.md 파일로 계속 유지되는 맥락 정보 — 어떻게 작성하고, 모노레포에서는 어떻게 불러와지는지 알아봅니다.

<table width="100%">
<tr>
<td><a href="../">← Claude Code 모범 사례로 돌아가기</a></td>
<td align="right"><img src="../!/claude-jumping.svg" alt="Claude" width="60" /></td>
</tr>
</table>

---

## 1. 좋은 CLAUDE.md 작성하기

잘 정리된 CLAUDE.md는 내 프로젝트에서 Claude Code의 결과물을 좋게 만드는 가장 효과적인 방법입니다. Humanlayer가 무엇을 넣어야 하는지, 어떻게 구성해야 하는지, 흔히 하는 실수는 무엇인지 잘 정리한 안내서를 공개했습니다.

- [Humanlayer - 좋은 Claude.md 작성법](https://www.humanlayer.dev/blog/writing-a-good-claude-md)

---

## 2. 대형 모노레포에서의 CLAUDE.md

모노레포(여러 프로젝트를 한 저장소에 모아 둔 구조)에서 Claude Code를 쓸 때는, CLAUDE.md 파일이 어떤 방식으로 맥락에 불러와지는지 알아야 프로젝트 지침을 효과적으로 정리할 수 있습니다.

<p align="center">
  <a href="https://x.com/bcherny/status/2016339448863355206"><img src="assets/claude-memory/claude-memory-monorepo.jpg" alt="모노레포에서 CLAUDE.md를 불러오는 방식" width="600"></a>
</p>

### 두 가지 불러오기 방식

Claude Code는 CLAUDE.md 파일을 서로 다른 두 가지 방식으로 불러옵니다:

#### 상위 폴더 불러오기 (폴더 구조를 위로)

Claude Code를 시작하면 현재 작업 폴더에서 파일 시스템 맨 꼭대기(루트)까지 **위쪽으로** 올라가면서 찾은 CLAUDE.md를 모두 불러옵니다. 이 파일들은 **시작하자마자 바로** 불러와집니다.

#### 하위 폴더 불러오기 (폴더 구조를 아래로)

현재 작업 폴더 아래에 있는 하위 폴더의 CLAUDE.md 파일은 **시작할 때 불러오지 않습니다**. 작업 도중 Claude가 그 하위 폴더의 파일을 읽을 때에만 포함됩니다. 이를 **지연 로딩(lazy loading)** 이라고 합니다.

### 모노레포 구조 예시

구성 요소마다 폴더가 나뉜 일반적인 모노레포를 예로 들어 보겠습니다:

```
/mymonorepo/
├── CLAUDE.md          # Root-level instructions (shared across all components)
├── frontend/
│   └── CLAUDE.md      # Frontend-specific instructions
├── backend/
│   └── CLAUDE.md      # Backend-specific instructions
└── api/
    └── CLAUDE.md      # API-specific instructions
```

### 상황 1: 최상위 폴더에서 Claude Code 실행하기

`/mymonorepo/`에서 Claude Code를 실행하는 경우:

```bash
cd /mymonorepo
claude
```

| 파일 | 시작할 때 불러오나요? | 이유 |
|------|-------------------|--------|
| `/mymonorepo/CLAUDE.md` | 예 | 현재 작업 폴더이기 때문입니다 |
| `/mymonorepo/frontend/CLAUDE.md` | 아니요 | `frontend/` 안의 파일을 읽거나 고칠 때만 불러옵니다 |
| `/mymonorepo/backend/CLAUDE.md` | 아니요 | `backend/` 안의 파일을 읽거나 고칠 때만 불러옵니다 |
| `/mymonorepo/api/CLAUDE.md` | 아니요 | `api/` 안의 파일을 읽거나 고칠 때만 불러옵니다 |

### 상황 2: 구성 요소 폴더에서 Claude Code 실행하기

`/mymonorepo/frontend/`에서 Claude Code를 실행하는 경우:

```bash
cd /mymonorepo/frontend
claude
```

| 파일 | 시작할 때 불러오나요? | 이유 |
|------|-------------------|--------|
| `/mymonorepo/CLAUDE.md` | 예 | 상위 폴더이기 때문입니다 |
| `/mymonorepo/frontend/CLAUDE.md` | 예 | 현재 작업 폴더이기 때문입니다 |
| `/mymonorepo/backend/CLAUDE.md` | 아니요 | 폴더 구조에서 다른 갈래에 있습니다 |
| `/mymonorepo/api/CLAUDE.md` | 아니요 | 폴더 구조에서 다른 갈래에 있습니다 |

### 핵심 정리

1. **상위 폴더는 항상 시작할 때 불러옵니다** — Claude는 폴더 구조를 위로 올라가며 찾은 CLAUDE.md를 모두 불러옵니다. 그래서 최상위에 둔 저장소 전체 지침은 언제나 적용됩니다.

2. **하위 폴더는 필요할 때 불러옵니다** — 하위 폴더의 CLAUDE.md는 그 폴더의 파일을 다룰 때만 불러옵니다. 덕분에 상관없는 내용이 세션을 무겁게 만들지 않습니다.

3. **옆 폴더는 절대 불러오지 않습니다** — `frontend/`에서 작업 중이라면 `backend/CLAUDE.md`나 `api/CLAUDE.md`는 맥락에 들어오지 않습니다.

4. **전역 CLAUDE.md** — 홈 폴더의 `~/.claude/CLAUDE.md`에 CLAUDE.md를 둘 수도 있습니다. 이 파일은 프로젝트와 상관없이 모든 Claude Code 세션에 적용됩니다.

### 이 방식이 모노레포에 잘 맞는 이유

- **공통 지침은 아래로 전달됩니다** — 최상위 CLAUDE.md에는 저장소 전체에 적용되는 규칙, 코딩 기준, 공통 패턴을 담습니다.

- **구성 요소별 지침은 따로 유지됩니다** — 프론트엔드 개발자는 백엔드 전용 지침이 맥락을 어지럽힐 일이 없고, 그 반대도 마찬가지입니다.

- **맥락이 효율적으로 관리됩니다** — 하위 폴더의 CLAUDE.md를 필요할 때만 불러오기 때문에, 시작할 때 상관없는 지침을 수백 킬로바이트씩 불러오는 일을 피할 수 있습니다.

### 모범 사례

1. **공통 규칙은 최상위 CLAUDE.md에 넣으세요** — 코딩 기준, 커밋 메시지 형식, PR 템플릿 등 저장소 전체에 적용되는 지침입니다.

2. **구성 요소별 지침은 해당 구성 요소의 CLAUDE.md에 넣으세요** — 그 구성 요소에만 해당하는 프레임워크 패턴, 구조, 테스트 규칙 등입니다.

3. **개인 취향은 CLAUDE.local.md에 넣으세요** — 팀과 공유하지 않을 지침이라면 이 파일을 `.gitignore`에 추가하세요.

---

## 출처

- [Claude Code 문서 - Claude가 메모리를 찾는 방식](https://code.claude.com/docs/en/memory#how-claude-looks-up-memories)
- [X의 Boris Cherny - CLAUDE.md 불러오기 방식에 대한 설명](https://x.com/bcherny/status/2016339448863355206)
- [Humanlayer - 좋은 Claude.md 작성법](https://www.humanlayer.dev/blog/writing-a-good-claude-md)
