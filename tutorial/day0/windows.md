# Windows 설치 안내

[Day 0으로 돌아가기](README.md)

---

**Node.js**
- [nodejs.org](https://nodejs.org)로 이동하세요
- **"Download Node.js (LTS)"** 버튼을 누르세요 — `.msi` 설치 파일이 내려받아집니다
- `.msi` 파일을 실행하고 설치 마법사에서 **Next**를 계속 누르세요
- 기본 설정을 그대로 두고 **Install**을 누른 뒤 끝날 때까지 기다리세요

**Node.js 확인**
- **새** 터미널(PowerShell 또는 Windows Terminal)을 열고 아래를 실행하세요.
  ```powershell
  node --version
  npm --version
  ```

**Claude Code**
- ```powershell
  npm install -g @anthropic-ai/claude-code
  ```
- 권한 오류가 나면 터미널을 **관리자 권한**으로 실행하세요 (마우스 오른쪽 클릭 > 관리자 권한으로 실행)

**확인**
- ```powershell
  claude --version
  ```

---

이제 로그인 설정을 위해 [README.md](README.md)로 돌아가세요.
