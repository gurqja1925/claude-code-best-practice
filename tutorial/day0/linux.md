# Linux 설치 안내

[Day 0으로 돌아가기](README.md)

## 준비물

**Node.js v18 이상**과 **npm**이 필요합니다.

## 1단계: Node.js 설치

### 방법 A: nodejs.org 다운로드 페이지에서 fnm으로 설치 (추천)

**fnm**(Fast Node Manager)은 Node.js가 공식적으로 추천하는 도구입니다. 빠르고 가벼우며, 나중에 필요하면 Node 버전을 쉽게 바꿀 수 있습니다.

1. 브라우저를 열고 [nodejs.org/en/download](https://nodejs.org/en/download)로 이동하세요.

2. **"Get Node.js® vXX.XX.X (LTS) for __ using __ with __"**라고 적힌 선택 상자(드롭다운)들이 한 줄로 보입니다. 아래처럼 선택하세요.

   | 선택 상자 | 고를 항목 |
   |----------|--------|
   | 버전 (Version) | **vXX.XX.X (LTS)** — 기본으로 선택된 LTS 버전을 그대로 두고 바꾸지 마세요 |
   | 운영체제 (OS) | **Linux** |
   | 패키지 관리자 (Package Manager) | **fnm** ("Recommended (Official)" 항목 아래에 있음) |
   | 패키지 형식 (Package Format) | **npm** — 기본값 그대로 두세요 |

3. 페이지에 실행해야 할 명령어가 정확히 나옵니다. 터미널을 열고 그대로 복사해서 붙여넣으세요. 대략 아래와 같은 모양입니다.

   ```bash
   # Step 1 — Install fnm
   curl -fsSL https://fnm.vercel.app/install | bash

   # Step 2 — Restart your terminal or reload your shell profile
   source ~/.bashrc   # or: source ~/.zshrc (if you use zsh)

   # Step 3 — Install Node.js
   fnm install 24   # The page will show the exact version number
   ```

   > 버전 숫자는 위와 다를 수 있습니다. 항상 웹사이트에 나온 숫자를 그대로 사용하세요.

4. `fnm`, `node`, `npm`을 쓸 수 있도록 **터미널을 닫았다가 다시 여세요** (또는 위의 `source` 명령어를 실행하세요).

> **왜 fnm인가요?** Node.js 다운로드 페이지의 "Recommended (Official)"(공식 추천) 항목에 들어 있기 때문입니다. nvm처럼 Node를 내 홈 폴더에 설치하므로, npm으로 프로그램을 전체 설치할 때 `sudo`(관리자 권한)가 필요 없습니다. 게다가 fnm은 훨씬 빠르고(Rust로 만들어짐) Windows, macOS, Linux 어디서나 똑같이 작동합니다.

### 방법 B: 내 리눅스 배포판의 패키지 관리자 사용

더 빠르지만 오래된 버전의 Node.js가 설치될 수 있습니다. **설치 후 꼭 버전을 확인하세요.** v18보다 낮다면 방법 A를 사용하세요.

**Ubuntu / Debian:**

```bash
sudo apt update
sudo apt install -y nodejs npm

# Check the version
node --version   # Must be v18 or higher
```

**Fedora:**

```bash
sudo dnf install -y nodejs npm
```

**Arch Linux:**

```bash
sudo pacman -S nodejs npm
```

### 방법 C: NodeSource (nvm 없이 apt로 최신 LTS 설치)

nvm을 쓰지 않고 최신 LTS 버전을 설치하고 싶은 Ubuntu/Debian 사용자용입니다.

```bash
curl -fsSL https://deb.nodesource.com/setup_lts.x | sudo -E bash -
sudo apt install -y nodejs
```

## 2단계: Node.js 확인

```bash
node --version
npm --version
```

두 명령어 모두 버전 번호가 나와야 합니다. `node --version`은 v18.x 이상이어야 합니다.

## 3단계: Claude Code 설치

```bash
npm install -g @anthropic-ai/claude-code
```

> **권한 오류가 나나요?**
> - **fnm**이나 **nvm**을 사용했다면 이 오류는 나지 않아야 합니다. 제대로 켜져 있는지 확인하세요 (`which node`의 결과가 `/usr/...`가 아니라 내 홈 폴더 안의 경로여야 합니다).
> - 시스템에 직접 설치했다면 `sudo npm install -g @anthropic-ai/claude-code`를 사용하거나, npm 전체 설치 폴더의 권한을 아래처럼 고치세요.
>   ```bash
>   mkdir -p ~/.npm-global
>   npm config set prefix '~/.npm-global'
>   echo 'export PATH=~/.npm-global/bin:$PATH' >> ~/.bashrc
>   source ~/.bashrc
>   ```

## 4단계: Claude Code 확인

```bash
claude --version
```

Claude Code 버전이 화면에 나오면 성공입니다. 이제 로그인 설정을 위해 [README.md](README.md)로 돌아가세요.

---

## 참고 사항

- **WSL (Windows Subsystem for Linux):** 이 안내서는 WSL 안에서도 그대로 쓸 수 있습니다. WSL 터미널에서 위 단계를 똑같이 따라 하세요.
- **PATH 문제:** 설치 후 `claude`를 찾을 수 없다고 나오면, npm의 전체 설치 bin 폴더가 PATH(명령어를 찾는 경로)에 들어 있는지 확인하세요. `npm config get prefix`를 실행했을 때 나오는 경로의 `bin/` 하위 폴더가 PATH에 들어 있어야 합니다.
