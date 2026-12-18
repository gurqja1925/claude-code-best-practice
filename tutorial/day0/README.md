# Day 0 — Claude Code 설치하기

이 안내서는 내 컴퓨터에 Claude Code를 설치하고, 로그인(인증)까지 마쳐서 바로 사용할 수 있도록 차근차근 도와드립니다.

## 1단계: Claude Code 설치

사용하는 운영체제를 고르세요.

| 운영체제 | 안내서 |
|----|-------|
| Windows | [windows.md](windows.md) |
| Linux | [linux.md](linux.md) |
| macOS | [mac.md](mac.md) |

내 운영체제에 맞는 안내서를 따라 설치한 뒤, 로그인 설정을 위해 이 페이지로 다시 돌아오세요.

---

## 2단계: 설치 확인

운영체제별 안내서를 마쳤다면, 모든 것이 잘 작동하는지 확인해 보세요.

```bash
node --version    # Should show v18.x or higher
claude --version  # Should show the installed Claude Code version
```

---

## 3단계: 로그인

<img src="assets/login.png" alt="Claude Code 로그인 화면" width="50%">

터미널에서 `claude`를 실행하세요. 처음 실행하면 로그인 방법을 고르라는 화면이 나옵니다.

### 방법 1: 구독 (Claude Pro / Max)

- **Claude.ai account**를 선택하세요
- 브라우저가 열리면 로그인하고 접근을 허용하세요
- 터미널로 돌아오면 로그인이 끝나 있습니다

### 방법 2a: API 키 (팀 초대를 받은 경우)

팀 관리자가 Anthropic 대시보드에서 여러분을 초대합니다.

- **초대 이메일**이 도착하면 수락하고 Anthropic 계정을 만드세요
- 터미널에서 `claude`를 실행하세요
- **Anthropic API Key**를 선택하세요
- 키는 대시보드에서 **자동으로 만들어지므로** 따로 설정할 필요가 없습니다
- Claude Code를 바로 사용할 수 있습니다

### 방법 2b: API 키 (이미 키를 갖고 있는 경우)

누군가 키를 공유해 주었거나(Slack, 이메일 등으로) 직접 키를 만든 경우:

- 터미널에서 `claude`를 실행하세요
- **Anthropic API Key**를 선택하세요
- 키를 붙여넣으세요 (`sk-ant-`로 시작합니다)
- 키는 **계속 저장되므로** 다시 물어보지 않습니다

---
