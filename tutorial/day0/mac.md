# macOS 설치 안내

[Day 0으로 돌아가기](README.md)

---

**터미널**
- 터미널을 여세요 (`Cmd + Space`를 누르고 "Terminal"을 입력한 뒤 Enter)

**Homebrew**
- Homebrew가 이미 설치되어 있는지 확인하세요.
  ```bash
  brew --version
  ```
- "command not found"(명령어를 찾을 수 없음)가 나오면 먼저 Homebrew를 설치하세요.
  ```bash
  /bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
  ```

**Claude Code**
- ```bash
  brew install --cask claude-code
  ```

**확인**
- ```bash
  claude --version
  ```

---

이제 로그인 설정을 위해 [README.md](README.md)로 돌아가세요.
