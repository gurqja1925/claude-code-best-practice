# claude-code-best-practice
바이브 코딩에서 에이전틱 엔지니어링까지 - 연습하면 Claude도 완벽해집니다

![updated with Claude Code](https://img.shields.io/badge/updated_with_Claude_Code-Dec%2018%2C%202026%209%3A39%20AM%20PKT-white?style=flat&labelColor=555) <a href="https://github.com/shanraisshan/claude-code-best-practice/stargazers"><img src="https://img.shields.io/github/stars/shanraisshan/claude-code-best-practice?style=flat&label=%E2%98%85&labelColor=555&color=white" alt="GitHub Stars"></a><br>

> 🇰🇷 이 저장소는 [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice)의 한국어 번역본입니다. 핵심 문서(README, best-practice, tips, tutorial, development-workflows)만 번역했고, changelog·videos·reports 등은 원문 그대로입니다.

[![Best Practice](!/tags/best-practice.svg)](best-practice/) [![Implemented](!/tags/implemented.svg)](implementation/) [![Orchestration Workflow](!/tags/orchestration-workflow.svg)](orchestration-workflow/orchestration-workflow.md) [![Claude](!/tags/claude.svg)](https://code.claude.com/docs) [![Boris](!/tags/boris-cherny.svg)](#-tips-and-tricks) [![Community](!/tags/community.svg)](#-subscribe) ![아래 배지를 클릭하면 실제 출처를 볼 수 있습니다](!/tags/click-badges.svg)<br>
<img src="!/tags/a.svg" height="14"> = 에이전트(Agents) · <img src="!/tags/c.svg" height="14"> = 명령어(Commands) · <img src="!/tags/s.svg" height="14"> = 스킬(Skills)

<p align="center">
  <img src="!/claude-jumping.svg" alt="점프하는 Claude Code 마스코트" width="120" height="100"><br>
  <a href="https://github.com/trending"><img src="!/root/github-trending-day.svg" alt="오늘의 GitHub 트렌딩 1위 저장소"></a>
</p>

<p align="center">
  <img src="!/root/supported-label.svg" alt="후원:" height="34">&nbsp;&nbsp;<a href="https://disrupt.com/?utm_source=github&utm_campaign=shayan_claude_code_best_practice"><img src="!/root/supported-disrupt.svg" alt="Disrupt.com — 벤처를 새롭게 상상하다" height="34"></a>&nbsp;&nbsp;<a href="https://www.articos.com/?utm_source=github&utm_medium=sponsorship&utm_campaign=shayan_claude_code_best_practice"><img src="!/root/supported-articos.svg" alt="Articos — 가상 사용자 리서치" height="34"></a>
</p>

<p align="center">
  <img src="!/root/boris-slider.gif" alt="Claude Code에 대해 이야기하는 Boris Cherny" width="600"><br>
  X에 올라온 Boris Cherny의 글 (<a href="https://x.com/bcherny/status/2007179832300581177">트윗 1</a> · <a href="https://x.com/bcherny/status/2017742741636321619">트윗 2</a> · <a href="https://x.com/bcherny/status/2021699851499798911">트윗 3</a>)
</p>

> [!TIP]
> 이 저장소를 제대로 활용하려면 [**사용 방법**](#how-to-use) 섹션을 먼저 확인하세요.

## 🧠 핵심 개념

| 기능 | 위치 | 설명 |
|---------|----------|-------------|
| <img src="!/tags/a.svg" height="14"> [**서브에이전트(Subagents)**](https://code.claude.com/docs/en/sub-agents) | `.claude/agents/<name>.md` | [![Best Practice](!/tags/best-practice.svg)](best-practice/claude-subagents.md) [![Implemented](!/tags/implemented.svg)](implementation/claude-subagents-implementation.md) |
| <img src="!/tags/c.svg" height="14"> [**명령어(Commands)**](https://code.claude.com/docs/en/commands) | `.claude/commands/<name>.md` | [![Best Practice](!/tags/best-practice.svg)](best-practice/claude-commands.md) [![Implemented](!/tags/implemented.svg)](implementation/claude-commands-implementation.md) |
| <img src="!/tags/s.svg" height="14"> [**스킬(Skills)**](https://code.claude.com/docs/en/skills) | `.claude/skills/<name>/SKILL.md` | [![Best Practice](!/tags/best-practice.svg)](best-practice/claude-skills.md) [![Implemented](!/tags/implemented.svg)](implementation/claude-skills-implementation.md) [공식 스킬](https://github.com/anthropics/skills/tree/main/skills) · [모노레포용 스킬](reports/claude-skills-for-larger-mono-repos.md) |
| [**워크플로(Workflows)**](https://code.claude.com/docs/en/common-workflows) | [`.claude/commands/weather-orchestrator.md`](.claude/commands/weather-orchestrator.md) | [![Orchestration Workflow](!/tags/orchestration-workflow.svg)](orchestration-workflow/orchestration-workflow.md) |
| [**훅(Hooks)**](https://code.claude.com/docs/en/hooks) | `.claude/hooks/` | [![Best Practice](!/tags/best-practice.svg)](https://github.com/shanraisshan/claude-code-hooks) [![Implemented](!/tags/implemented.svg)](https://github.com/shanraisshan/claude-code-hooks) [가이드](https://code.claude.com/docs/en/hooks-guide) |
| [**MCP 서버**](https://code.claude.com/docs/en/mcp) | `.claude/settings.json`, `.mcp.json` | [![Best Practice](!/tags/best-practice.svg)](best-practice/claude-mcp.md) [![Implemented](!/tags/implemented.svg)](.mcp.json) |
| [**플러그인(Plugins)**](https://code.claude.com/docs/en/plugins/overview) | 배포 가능한 패키지 | [마켓플레이스](https://code.claude.com/docs/en/plugins/anthropic-marketplaces) · [마켓플레이스 만들기](https://code.claude.com/docs/en/plugins/create-marketplace) · [모드(Mods)](https://code.claude.com/docs/en/plugins/mods/overview) |
| [**설정(Settings)**](https://code.claude.com/docs/en/settings) | `.claude/settings.json` | [![Best Practice](!/tags/best-practice.svg)](best-practice/claude-settings.md) [![Implemented](!/tags/implemented.svg)](.claude/settings.json) [권한](https://code.claude.com/docs/en/permissions) · [모델 설정](https://code.claude.com/docs/en/model-config) · [출력 스타일](https://code.claude.com/docs/en/output-styles) · [샌드박스](https://code.claude.com/docs/en/sandboxing) · [단축키](https://code.claude.com/docs/en/keybindings) · [자동 모드 설정](https://code.claude.com/docs/en/auto-mode-config) |
| [**상태 표시줄(Status Line)**](https://code.claude.com/docs/en/statusline) | `.claude/settings.json` | [![Best Practice](!/tags/best-practice.svg)](https://github.com/shanraisshan/claude-code-status-line) [![Implemented](!/tags/implemented.svg)](.claude/settings.json) |
| [**메모리(Memory)**](https://code.claude.com/docs/en/memory) | `CLAUDE.md`, `AGENTS.md`, `.claude/rules/`, `~/.claude/rules/`, `~/.claude/projects/<project>/memory/` | [![Best Practice](!/tags/best-practice.svg)](best-practice/claude-memory.md) [![Implemented](!/tags/implemented.svg)](CLAUDE.md) [자동 메모리](https://code.claude.com/docs/en/memory) · [자동 메모리 심층 분석](reports/claude-agent-memory.md) · [규칙(Rules)](https://code.claude.com/docs/en/memory#organize-rules-with-claude/rules/) |
| [**체크포인트(Checkpointing)**](https://code.claude.com/docs/en/checkpointing) | 자동 (파일 수정 내역 추적) |  |
| [**세션(Sessions)**](https://code.claude.com/docs/en/sessions) | `--resume`, `--continue`, `/resume`, `/branch` |  |
| [**컨텍스트 창(Context Window)**](https://code.claude.com/docs/en/context-window) | `/compact`, `/clear`, `/context` |  |
| [**CLI 시작 옵션(Startup Flags)**](https://code.claude.com/docs/en/cli-reference) | `claude [flags]` | [![Best Practice](!/tags/best-practice.svg)](best-practice/claude-cli-startup-flags.md) [대화형 모드](https://code.claude.com/docs/en/interactive-mode) · [환경 변수](https://code.claude.com/docs/en/env-vars) |
| **AI 용어** | | [![Best Practice](!/tags/best-practice.svg)](https://github.com/shanraisshan/claude-code-codex-cursor-gemini/blob/main/reports/ai-terms.md) |
| [**모범 사례(Best Practices)**](https://code.claude.com/docs/en/best-practices) | | [프롬프트 엔지니어링](https://github.com/anthropics/prompt-eng-interactive-tutorial) · [Claude Code 확장하기](https://code.claude.com/docs/en/features-overview) |
| [**프롬프트 라이브러리**](https://code.claude.com/docs/en/prompt-library) | |  |

<a id="-hot"></a>

### 🔥 최신 인기 기능

| 기능 | 위치 | 설명 |
|---------|----------|-------------|
| [**Ultrareview**](https://code.claude.com/docs/en/ultrareview) ![beta](!/tags/beta.svg) | `/code-review ultra`, `claude ultrareview [target]` | [작업 진행 상황 추적](https://code.claude.com/docs/en/ultrareview#track-a-running-review) |
| [**Eval Builder**](https://code.claude.com/docs/en/eval-builder) ![beta](!/tags/beta.svg) | `/eval-builder` |  |
| [**Devcontainers**](https://code.claude.com/docs/en/devcontainer) | `.devcontainer/` |  |
| [**Channels**](https://code.claude.com/docs/en/channels) ![beta](!/tags/beta.svg) | `--channels`, 플러그인 기반 | [레퍼런스](https://code.claude.com/docs/en/channels-reference) |
| [**깜빡임 없는 모드(No Flicker Mode)**](https://code.claude.com/docs/en/fullscreen) ![beta](!/tags/beta.svg) | `/tui fullscreen`, `CLAUDE_CODE_NO_FLICKER=1` | [![Best Practice](!/tags/best-practice.svg)](https://x.com/bcherny/status/2039421575422980329) |
| [**자동 모드(Auto Mode)**](https://code.claude.com/docs/en/permission-modes#eliminate-permission-prompts-with-auto-mode) | `--permission-mode auto`, `Shift+Tab` | [![Best Practice](!/tags/best-practice.svg)](https://x.com/claudeai/status/2036503582166393240) [블로그](https://claude.com/blog/auto-mode) |
| [**Power-ups**](best-practice/claude-power-ups.md) | `/powerup` | [![Best Practice](!/tags/best-practice.svg)](best-practice/claude-power-ups.md) |
| [**빠른 모드(Fast Mode)**](https://code.claude.com/docs/en/fast-mode) ![beta](!/tags/beta.svg) | `/fast`, `"fastMode": true` |  |
| [**Advisor**](https://code.claude.com/docs/en/advisor) ![beta](!/tags/beta.svg) | `/advisor`, `advisorModel`, `--advisor` | [블로그](https://claude.com/blog/the-advisor-strategy) |
| [**Code Mode**](https://code.claude.com/docs/en/code-mode) ![beta](!/tags/beta.svg) | `CLAUDE_CODE_EXPERIMENTAL_CODE_MODE=1` |  |
| [**Computer Use**](https://code.claude.com/docs/en/computer-use) ![beta](!/tags/beta.svg) | `computer-use` MCP 서버 | [데스크톱](https://code.claude.com/docs/en/desktop#let-claude-use-your-computer) |
| [**Agent SDK**](https://code.claude.com/docs/en/agent-sdk/overview) | `npm` / `pip` 패키지 | [빠른 시작](https://code.claude.com/docs/en/agent-sdk/quickstart) · [예제](https://github.com/anthropics/claude-agent-sdk-demos) |
| [**Ralph Wiggum Loop**](https://github.com/anthropics/claude-code/tree/main/plugins/ralph-wiggum) | 플러그인 | [![Best Practice](!/tags/best-practice.svg)](https://github.com/ghuntley/how-to-ralph-wiggum) [![Implemented](!/tags/implemented.svg)](https://github.com/shanraisshan/ralph-wiggum-self-evolving-loop) |
| [**Chrome**](https://code.claude.com/docs/en/chrome) | `--chrome`, 확장 프로그램 | [![Best Practice](!/tags/best-practice.svg)](reports/claude-in-chrome-v-chrome-devtools-mcp.md) |
| [**Claude Code Web**](https://code.claude.com/docs/en/claude-code-on-the-web) ![beta](!/tags/beta.svg) | `claude.ai/code` | [루틴(Routines)](https://code.claude.com/docs/en/routines) |
| [**프로젝트(Projects)**](https://code.claude.com/docs/en/claude-projects) ![beta](!/tags/beta.svg) | `claude.ai/code`, 데스크톱 앱 |  |
| [**세션 공유(Share Sessions)**](https://code.claude.com/docs/en/share-sessions) | 클라우드/Remote Control 세션 |  |
| [**아티팩트(Artifacts)**](https://code.claude.com/docs/en/artifacts) | `/share`, `Artifact` 도구 |  |
| [**Slack**](https://code.claude.com/docs/en/slack) | Slack에서 `@Claude` 호출 | [Claude Tag](https://code.claude.com/docs/en/claude-tag) |
| [**코드 리뷰(Code Review)**](https://code.claude.com/docs/en/code-review) | GitHub 앱 (관리형) | [![Best Practice](!/tags/best-practice.svg)](https://x.com/claudeai/status/2031088171262554195) [블로그](https://claude.com/blog/code-review) [로컬 /code-review](https://code.claude.com/docs/en/code-review-local) · [Claude Ship](https://code.claude.com/docs/en/claude-ship) · [PR Steward](https://code.claude.com/docs/en/pr-steward) · [승인(Approvals)](https://code.claude.com/docs/en/approvals) · [/ship](https://code.claude.com/docs/en/ship-command) |
| [**GitHub Actions**](https://code.claude.com/docs/en/github-actions) | `.github/workflows/` | [GitLab CI/CD](https://code.claude.com/docs/en/gitlab-ci-cd) |
| [**원격 제어(Remote Control)**](https://code.claude.com/docs/en/remote-control) | `/remote-control`, `/rc` | [![Best Practice](!/tags/best-practice.svg)](https://x.com/noahzweben/status/2032533699116355819) [헤드리스 모드](https://code.claude.com/docs/en/headless) |
| [**딥 링크(Deep Links)**](https://code.claude.com/docs/en/deep-links) | `claude-cli://open?repo=…&q=…` |  |
| [**동적 워크플로(Dynamic Workflows)**](https://code.claude.com/docs/en/workflows) | `/workflows`, `ultracode` 키워드, `/effort ultracode`, `.claude/workflows/` | [심층 리서치(Deep Research)](https://code.claude.com/docs/en/workflows#run-a-bundled-workflow) |
| [**에이전트 팀(Agent Teams)**](https://code.claude.com/docs/en/agent-teams) ![beta](!/tags/beta.svg) | 기본 내장 (환경 변수로 켜기) | [![Best Practice](!/tags/best-practice.svg)](https://x.com/bcherny/status/2019472394696683904) [![Implemented](!/tags/implemented.svg)](implementation/claude-agent-teams-implementation.md) |
| [**에이전트 뷰(Agent View)**](https://code.claude.com/docs/en/agent-view) ![beta](!/tags/beta.svg) | `claude agents`, `--bg`, `/bg` |  |
| [**세션 간 메시지(Cross-Session Messaging)**](https://code.claude.com/docs/en/cross-session-messaging) | `SendMessage`, `ListAgents`, `/list-agents` |  |
| [**예약 작업(Scheduled Tasks)**](https://code.claude.com/docs/en/scheduled-tasks) | `/loop`, `/schedule`, cron 도구 | [![Best Practice](!/tags/best-practice.svg)](https://x.com/bcherny/status/2030193932404150413) [![Implemented](!/tags/implemented.svg)](implementation/claude-scheduled-tasks-implementation.md) [데스크톱 예약 작업](https://code.claude.com/docs/en/desktop-scheduled-tasks) · [발표](https://x.com/noahzweben/status/2036129220959805859) |
| [**루틴(Routines)**](https://code.claude.com/docs/en/routines) ![beta](!/tags/beta.svg) | `claude.ai/code/routines`, `/schedule` | [데스크톱 작업](https://code.claude.com/docs/en/desktop-scheduled-tasks) |
| [**작업(Tasks)**](reports/claude-global-vs-project-settings.md#tasks-system) | `/tasks`, `~/.claude/tasks/` | [![Best Practice](!/tags/best-practice.svg)](reports/claude-global-vs-project-settings.md) [Ultrareview 진행 추적](https://code.claude.com/docs/en/ultrareview#track-a-running-review) |
| [**목표(Goal)**](https://code.claude.com/docs/en/goal) | `/goal <condition>`, `/goal clear` | [![Implemented](!/tags/implemented.svg)](implementation/claude-goal-implementation.md) |
| [**음성 받아쓰기(Voice Dictation)**](https://code.claude.com/docs/en/voice-dictation) | `/voice` | [![Best Practice](!/tags/best-practice.svg)](https://x.com/trq212/status/2028628570692890800) |
| [**기본 제공 스킬(Bundled Skills)**](https://code.claude.com/docs/en/skills#bundled-skills) | `/code-review`, `/batch` | [![Best Practice](!/tags/best-practice.svg)](https://x.com/bcherny/status/2027534984534544489) |
| [**Git 워크트리(Worktrees)**](https://code.claude.com/docs/en/worktrees) | `--worktree`/`-w`, `.worktreeinclude`, `EnterWorktree`/`ExitWorktree`, `isolation: "worktree"`, `WorktreeCreate`/`WorktreeRemove` 훅 | [![Best Practice](!/tags/best-practice.svg)](https://x.com/bcherny/status/2025007393290272904) |

<p align="center">
  <img src="!/claude-jumping.svg" alt="섹션 구분선" width="60" height="50">
</p>

<a id="orchestration-workflow"></a>

## <a href="orchestration-workflow/orchestration-workflow.md"><img src="!/tags/orchestration-workflow-hd.svg" alt="오케스트레이션 워크플로"></a>

<img src="!/tags/c.svg" height="14"> **명령어(Command)** → <img src="!/tags/a.svg" height="14"> **에이전트(Agent)** → <img src="!/tags/s.svg" height="14"> **스킬(Skill)** 패턴을 실제로 어떻게 구현했는지는 [orchestration-workflow](orchestration-workflow/orchestration-workflow.md)를 참고하세요.


<p align="center">
  <img src="orchestration-workflow/orchestration-workflow.svg" alt="명령어-스킬-에이전트 구조 흐름도" width="100%">
</p>

<p align="center">
  <img src="orchestration-workflow/orchestration-workflow.gif" alt="오케스트레이션 워크플로 시연" width="600">
</p>

![사용 방법](!/tags/how-to-use.svg)

```bash
claude
/weather-orchestrator
```

<p align="center">
  <img src="!/claude-jumping.svg" alt="섹션 구분선" width="60" height="50">
</p>

## ⚙️ 개발 워크플로

주요 워크플로들은 결국 모두 같은 구조로 모입니다: **조사 → 계획 → 실행 → 검토 → 출시**

| 이름 | ★ | 워크플로 | <img src="!/tags/a.svg" height="14"> | <img src="!/tags/c.svg" height="14"> | <img src="!/tags/s.svg" height="14"> |
|------|---|----------|---|---|---|
| [Matt Pocock Skills](https://github.com/mattpocock/skills) | 351k | <img src="https://img.shields.io/badge/grill--me-ddf4ff" alt="grill-me" align="middle"> → <img src="https://img.shields.io/badge/grill--with--docs-ddf4ff" alt="grill-with-docs" align="middle"> → <img src="https://img.shields.io/badge/to--spec-ddf4ff" alt="to-spec" align="middle"> → <img src="https://img.shields.io/badge/to--tickets-ddf4ff" alt="to-tickets" align="middle"> → <img src="https://img.shields.io/badge/tdd-fff3b0" alt="tdd" align="middle"> → <img src="https://img.shields.io/badge/implement-fff3b0" alt="implement" align="middle"> → <img src="https://img.shields.io/badge/code--review-fff3b0" alt="code-review" align="middle"> → <img src="https://img.shields.io/badge/pr-ddf4ff" alt="pr" align="middle"> → <img src="https://img.shields.io/badge/improve--codebase--architecture-ddf4ff" alt="improve-codebase-architecture" align="middle"> | 0 | 0 | 40 |
| [Superpowers](https://github.com/obra/superpowers) | 340k | <img src="https://img.shields.io/badge/brainstorming-ddf4ff" alt="brainstorming" align="middle"> → <img src="https://img.shields.io/badge/writing--plans-ddf4ff" alt="writing-plans" align="middle"> → <img src="https://img.shields.io/badge/using--git--worktrees-ddf4ff" alt="using-git-worktrees" align="middle"> → <img src="https://img.shields.io/badge/subagent--driven--development-ddf4ff" alt="subagent-driven-development" align="middle"> → <img src="https://img.shields.io/badge/test--driven--development-fff3b0" alt="test-driven-development" align="middle"> → <img src="https://img.shields.io/badge/requesting--code--review-fff3b0" alt="requesting-code-review" align="middle"> → <img src="https://img.shields.io/badge/receiving--code--review-fff3b0" alt="receiving-code-review" align="middle"> → <img src="https://img.shields.io/badge/finishing--a--development--branch-ddf4ff" alt="finishing-a-development-branch" align="middle"> | 0 | 0 | 15 |
| [Everything Claude Code](https://github.com/affaan-m/everything-claude-code) | 324k | <img src="https://img.shields.io/badge/plan-ddf4ff" alt="plan" align="middle"> → <img src="https://img.shields.io/badge/test-fff3b0" alt="test" align="middle"> → <img src="https://img.shields.io/badge/implement-fff3b0" alt="implement" align="middle"> → <img src="https://img.shields.io/badge/review-fff3b0" alt="review" align="middle"> → <img src="https://img.shields.io/badge/verify-fff3b0" alt="verify" align="middle"> → <img src="https://img.shields.io/badge/remember-fff3b0" alt="remember" align="middle"> → <img src="https://img.shields.io/badge/improve-ddf4ff" alt="improve" align="middle"> | 75 | 99 | 328 |
| [Spec Kit](https://github.com/github/spec-kit) | 156k | <img src="https://img.shields.io/badge/%2Fspeckit.constitution-ddf4ff" alt="/speckit.constitution" align="middle"> → <img src="https://img.shields.io/badge/%2Fspeckit.specify-ddf4ff" alt="/speckit.specify" align="middle"> → <img src="https://img.shields.io/badge/%2Fspeckit.plan-ddf4ff" alt="/speckit.plan" align="middle"> → <img src="https://img.shields.io/badge/%2Fspeckit.tasks-ddf4ff" alt="/speckit.tasks" align="middle"> → <img src="https://img.shields.io/badge/%2Fspeckit.implement-fff3b0" alt="/speckit.implement" align="middle"> → <img src="https://img.shields.io/badge/%2Fspeckit.converge-fff3b0" alt="/speckit.converge" align="middle"> | 0 | 9 | 0 |
| [gstack](https://github.com/garrytan/gstack) | 145k | <img src="https://img.shields.io/badge/%2Foffice--hours-ddf4ff" alt="/office-hours" align="middle"> → <img src="https://img.shields.io/badge/%2Fautoplan-ddf4ff" alt="/autoplan" align="middle"> → <img src="https://img.shields.io/badge/%2Freview-ddf4ff" alt="/review" align="middle"> → <img src="https://img.shields.io/badge/%2Fqa-ddf4ff" alt="/qa" align="middle"> → <img src="https://img.shields.io/badge/%2Fgstack--ship-ddf4ff" alt="/gstack-ship" align="middle"> → <img src="https://img.shields.io/badge/%2Fland--and--deploy-ddf4ff" alt="/land-and-deploy" align="middle"> → <img src="https://img.shields.io/badge/%2Fretro-ddf4ff" alt="/retro" align="middle"> | 0 | 0 | 67 |
| [agent-skills](https://github.com/addyosmani/agent-skills) | 99.7k | <img src="https://img.shields.io/badge/%2Fspec-ddf4ff" alt="/spec" align="middle"> → <img src="https://img.shields.io/badge/%2Fplan-ddf4ff" alt="/plan" align="middle"> → <img src="https://img.shields.io/badge/%2Fbuild-ddf4ff" alt="/build" align="middle"> → <img src="https://img.shields.io/badge/%2Ftest-ddf4ff" alt="/test" align="middle"> → <img src="https://img.shields.io/badge/%2Freview-ddf4ff" alt="/review" align="middle"> → <img src="https://img.shields.io/badge/%2Fship-ddf4ff" alt="/ship" align="middle"> | 3 | 7 | 21 |
| [OpenSpec](https://github.com/Fission-AI/OpenSpec) | 77k | <img src="https://img.shields.io/badge/openspec--explore-ddf4ff" alt="openspec-explore" align="middle"> → <img src="https://img.shields.io/badge/openspec--propose-ddf4ff" alt="openspec-propose" align="middle"> → <img src="https://img.shields.io/badge/openspec--apply--change-ddf4ff" alt="openspec-apply-change" align="middle"> → <img src="https://img.shields.io/badge/openspec--verify--change-fff3b0" alt="openspec-verify-change" align="middle"> → <img src="https://img.shields.io/badge/openspec--archive--change-ddf4ff" alt="openspec-archive-change" align="middle"> | 0 | 0 | 17 |
| [Get Shit Done](https://github.com/gsd-build/get-shit-done) | 64.1k | <img src="https://img.shields.io/badge/%2Fgsd--new--project-ddf4ff" alt="/gsd-new-project" align="middle"> → <img src="https://img.shields.io/badge/%2Fgsd--new--milestone-ddf4ff" alt="/gsd-new-milestone" align="middle"> → <img src="https://img.shields.io/badge/%2Fgsd--spec--phase-ddf4ff" alt="/gsd-spec-phase" align="middle"> → <img src="https://img.shields.io/badge/%2Fgsd--plan--phase-ddf4ff" alt="/gsd-plan-phase" align="middle"> → <img src="https://img.shields.io/badge/%2Fgsd--execute--phase-fff3b0" alt="/gsd-execute-phase" align="middle"> → <img src="https://img.shields.io/badge/%2Fgsd--verify--work-fff3b0" alt="/gsd-verify-work" align="middle"> → <img src="https://img.shields.io/badge/%2Fgsd--complete--milestone-ddf4ff" alt="/gsd-complete-milestone" align="middle"> → <img src="https://img.shields.io/badge/%2Fgsd--ship-ddf4ff" alt="/gsd-ship" align="middle"> | 33 | 85 | 0 |
| [BMAD-METHOD](https://github.com/bmad-code-org/BMAD-METHOD) | 57.0k | <img src="https://img.shields.io/badge/bmad--brainstorming-ddf4ff" alt="bmad-brainstorming" align="middle"> → <img src="https://img.shields.io/badge/bmad--facilitate-ddf4ff" alt="bmad-facilitate" align="middle"> → <img src="https://img.shields.io/badge/bmad--build-ddf4ff" alt="bmad-build" align="middle"> → <img src="https://img.shields.io/badge/bmad--code--review-fff3b0" alt="bmad-code-review" align="middle"> → <img src="https://img.shields.io/badge/bmad--qa--generate--e2e--tests-fff3b0" alt="bmad-qa-generate-e2e-tests" align="middle"> → <img src="https://img.shields.io/badge/bmad--retrospective-ddf4ff" alt="bmad-retrospective" align="middle"> | 11 | 0 | 32 |
| [oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode) | 41.4k | <img src="https://img.shields.io/badge/omc--setup-ddf4ff" alt="omc-setup" align="middle"> → <img src="https://img.shields.io/badge/ralplan-ddf4ff" alt="ralplan" align="middle"> → <img src="https://img.shields.io/badge/team--exec-ddf4ff" alt="team-exec" align="middle"> → <img src="https://img.shields.io/badge/executor-fff3b0" alt="executor" align="middle"> → <img src="https://img.shields.io/badge/critic-fff3b0" alt="critic" align="middle"> → <img src="https://img.shields.io/badge/code--reviewer-fff3b0" alt="code-reviewer" align="middle"> → <img src="https://img.shields.io/badge/team--verify-ddf4ff" alt="team-verify" align="middle"> → <img src="https://img.shields.io/badge/team--fix-fff3b0" alt="team-fix" align="middle"> → <img src="https://img.shields.io/badge/autopilot-ddf4ff" alt="autopilot" align="middle"> | 19 | 21 | 85 |
| [Compound Engineering](https://github.com/EveryInc/compound-engineering-plugin) | 26.5k | <img src="https://img.shields.io/badge/%2Fce--brainstorm-ddf4ff" alt="/ce-brainstorm" align="middle"> → <img src="https://img.shields.io/badge/%2Fce--plan-ddf4ff" alt="/ce-plan" align="middle"> → <img src="https://img.shields.io/badge/%2Fce--work-ddf4ff" alt="/ce-work" align="middle"> → <img src="https://img.shields.io/badge/%2Fce--simplify--code-fff3b0" alt="/ce-simplify-code" align="middle"> → <img src="https://img.shields.io/badge/%2Fce--code--review-fff3b0" alt="/ce-code-review" align="middle"> → <img src="https://img.shields.io/badge/%2Fce--commit-fff3b0" alt="/ce-commit" align="middle"> → <img src="https://img.shields.io/badge/%2Fce--compound-ddf4ff" alt="/ce-compound" align="middle"> | 0 | 1 | 40 |
| [HumanLayer](https://github.com/humanlayer/humanlayer) | 13.1k | <img src="https://img.shields.io/badge/grind--research-ddf4ff" alt="grind-research" align="middle"> → <img src="https://img.shields.io/badge/grind--design--discussion-ddf4ff" alt="grind-design-discussion" align="middle"> → <img src="https://img.shields.io/badge/codebase--design-ddf4ff" alt="codebase-design" align="middle"> → <img src="https://img.shields.io/badge/subagent--orchestrator-fff3b0" alt="subagent-orchestrator" align="middle"> → <img src="https://img.shields.io/badge/test--it--locally-fff3b0" alt="test-it-locally" align="middle"> → <img src="https://img.shields.io/badge/bump--version-ddf4ff" alt="bump-version" align="middle"> | 0 | 0 | 29 |

> *참고: 노란색 태그는 하위 반복 단계입니다. 상위 단계 안에서 여러 번 반복되는 단계를 뜻합니다(예: 작업마다, 스토리마다, 또는 검증 조건을 통과할 때까지).*

### 그 밖의 워크플로
- [RPI](development-workflows/rpi/rpi-workflow.md) [![Implemented](!/tags/implemented.svg)](development-workflows/rpi/rpi-workflow.md)
- [Ralph Wiggum Loop](https://www.youtube.com/watch?v=eAtvoGlpeRU) [![Implemented](!/tags/implemented.svg)](https://github.com/shanraisshan/ralph-wiggum-self-evolving-loop)
- [Andrej Karpathy (OpenAI 창립 멤버)의 워크플로](https://x.com/karpathy/status/2015883857489522876)
- [Peter Steinberger (OpenClaw 개발자)의 워크플로](https://youtu.be/8lF7HmQ_RgY?t=2582)
- Boris Cherny (Claude Code 개발자)의 워크플로 — [팁 13가지](tips/claude-boris-13-tips-03-jan-26.md) · [팁 10가지](tips/claude-boris-10-tips-01-feb-26.md) · [팁 12가지](tips/claude-boris-12-tips-12-feb-26.md) · [팁 2가지](tips/claude-boris-2-tips-25-mar-26.md) · [팁 15가지](tips/claude-boris-15-tips-30-mar-26.md) · [팁 6가지](tips/claude-boris-6-tips-16-apr-26.md) [![Boris](!/tags/boris-cherny.svg)](https://x.com/bcherny)
- Thariq (Anthropic)의 워크플로 — [스킬](tips/claude-thariq-tips-17-mar-26.md) · [세션 관리](tips/claude-thariq-tips-16-apr-26.md) [![Thariq](!/tags/thariq.svg)](https://x.com/trq212)

<p align="center">
  <img src="!/claude-jumping.svg" alt="섹션 구분선" width="60" height="50">
</p>

## 🔀 여러 AI 모델을 함께 쓰는 워크플로

Claude Code를 다른 모델(Codex, Gemini, GPT, Kimi, DeepSeek, 내 컴퓨터에서 돌리는 로컬 모델 등)과 함께 쓰는 방법은 세 가지입니다.

- **플러그인(Plugin)** — 다른 모델의 CLI가 Claude Code 안에서 실행됩니다 (`/codex:review` 같은 슬래시 명령어)
- **MCP** — Claude Code가 Model Context Protocol을 통해 다른 모델을 하나의 도구처럼 불러 씁니다
- **라우터(Router)** — Claude Code가 연결하는 API 주소를 다른 업체로 바꿔 끼웁니다

방법론: [여러 모델(Claude Code + Codex) 워크플로](development-workflows/cross-model-workflow/cross-model-workflow.md) [![Implemented](!/tags/implemented.svg)](development-workflows/cross-model-workflow/cross-model-workflow.md) — 터미널 두 개를 직접 띄워, 계획은 Claude에서 세우고 품질 검토(QA)는 Codex에서 하는 방식입니다.

| 이름 | ★ | 방식 | 연결 대상 | 하는 일 |
|------|---|------|------------|--------------|
| [musistudio/claude-code-router](https://github.com/musistudio/claude-code-router) | 34k | 라우터 | OpenRouter, DeepSeek, Ollama, Gemini, Kimi, Qwen, Groq 외 다수 | Claude Code의 API 요청을 호환되는 어떤 업체로든 보내 주며, 작업마다 모델을 다르게 고를 수 있습니다 |
| [router-for-me/CLIProxyAPI](https://github.com/router-for-me/CLIProxyAPI) | 32k | 라우터 | Gemini CLI, Codex, Claude Code, Antigravity | 각 CLI를 OpenAI/Gemini/Claude/Codex와 호환되는 API 서비스로 감싸 줍니다 |
| [openai/codex-plugin-cc](https://github.com/openai/codex-plugin-cc) | 18k | 플러그인 | Codex / GPT-5 | OpenAI 공식 플러그인: Claude Code 안에서 `/codex:review`, `/codex:adversarial-review`, `/codex:rescue` 사용 |
| [BeehiveInnovations/pal-mcp-server](https://github.com/BeehiveInnovations/pal-mcp-server) | 12k | MCP | Gemini, OpenAI, Azure, Grok, Ollama, OpenRouter (50개 이상 모델) | 여러 모델을 지원하는 MCP 서버(예전 이름 `zen-mcp-server`) — 다른 모델을 Claude의 도구처럼 불러 씁니다 |

<p align="center">
  <img src="!/claude-jumping.svg" alt="섹션 구분선" width="60" height="50">
</p>

## 🧰 스킬 모음집

잘 골라 모은 `SKILL.md` 파일 라이브러리로 주로 알려진 저장소들입니다(위의 완전한 워크플로 방법론과는 다릅니다). 스타 수가 많은 순서로 정렬했습니다.

| 이름 | ★ | <img src="!/tags/s.svg" height="14"> |
|------|---|---|
| [mattpocock/skills](https://github.com/mattpocock/skills) | 351k | 27 |
| [anthropics/skills](https://github.com/anthropics/skills) | 209k | 19 |
| [Egonex-AI/Understand-Anything](https://github.com/Egonex-AI/Understand-Anything) | 67k | 8 |
| [scientific-agent-skills](https://github.com/K-Dense-AI/scientific-agent-skills) | 61k | 177 |
| [wshobson/agents](https://github.com/wshobson/agents) | 44k | 186 |
| [awesome-agent-skills](https://github.com/VoltAgent/awesome-agent-skills) | 38k | 1,497+ (선별 목록) |
| [impeccable](https://github.com/pbakaus/impeccable) | 27k | 1 (디자인 분야 참고 자료 7개 포함) |
| [agent-skills](https://github.com/addyosmani/agent-skills) | 27k | 21 |
| [claude-skills](https://github.com/alirezarezvani/claude-skills) | 15k | 246 (9개 분야) |
| [shanraisshan/draw-json-architecture-skill](https://github.com/shanraisshan/draw-json-architecture-skill) | 3 | 1 |

<p align="center">
  <img src="!/claude-jumping.svg" alt="섹션 구분선" width="60" height="50">
</p>

## 🤖 에이전트 모음집

잘 골라 모은 서브에이전트 정의(`.claude/agents/*.md`) 라이브러리로 주로 알려진 저장소들입니다. 스타 수가 많은 순서로 정렬했습니다.

| 이름 | ★ | <img src="!/tags/a.svg" height="14"> |
|------|---|---|
| [msitarzewski/agency-agents](https://github.com/msitarzewski/agency-agents) | 174k | 283 |
| [VoltAgent/awesome-claude-code-subagents](https://github.com/VoltAgent/awesome-claude-code-subagents) | 27k | 170 (선별 목록) |

<p align="center">
  <img src="!/claude-jumping.svg" alt="섹션 구분선" width="60" height="50">
</p>

<a id="-tips-and-tricks"></a><a id="-tips-and-tricks-83"></a>

## 💡 팁과 요령 (84)

🚫👶 = 일일이 지켜보며 챙기지 마세요 (알아서 하게 두기)

[프롬프트 작성](#tips-prompting) · [계획](#tips-planning) · [컨텍스트](#tips-context) · [세션](#tips-session) · [CLAUDE.md + .claude/rules](#tips-claudemd) · [에이전트](#tips-agents) · [명령어](#tips-commands) · [스킬](#tips-skills) · [훅](#tips-hooks) · [워크플로](#tips-workflows) · [고급](#tips-workflows-advanced) · [Git / PR](#tips-git-pr) · [디버깅](#tips-debugging) · [유틸리티](#tips-utilities) · [매일 할 일](#tips-daily) · [사용량 / 한도](#tips-usage)

![Community](!/tags/community.svg)

<a id="tips-prompting"></a>■ **프롬프트 작성 (3)**

| 팁 | 출처 |
|-----|--------|
| Claude에게 도전하세요 — "이 변경 사항에 대해 나를 꼼꼼히 캐물어 보고, 내가 네 테스트를 통과하기 전에는 PR을 만들지 마" 또는 "이게 제대로 동작한다는 걸 증명해 봐"라고 말하고, main 브랜치와 내 브랜치의 차이를 Claude가 비교하게 하세요 🚫👶 | [![Boris](!/tags/boris-cherny.svg)](https://x.com/bcherny/status/2017742752566632544) |
| 수정 결과가 그저 그렇다면 — "지금까지 알게 된 걸 모두 바탕으로, 이건 버리고 깔끔한 해법으로 다시 구현해 줘"라고 하세요 🚫👶 | [![Boris](!/tags/boris-cherny.svg)](https://x.com/bcherny/status/2017742752566632544) |
| Claude는 대부분의 버그를 스스로 고칩니다 — 버그 내용을 붙여넣고 "고쳐 줘"라고만 하세요. 어떻게 고칠지 하나하나 지시하지 마세요 🚫👶 | [![Boris](!/tags/boris-cherny.svg)](https://x.com/bcherny/status/2017742750473720121) |

<a id="tips-planning"></a>■ **계획/명세 (7)**

| 팁 | 출처 |
|-----|--------|
| 항상 [계획 모드(plan mode)](https://code.claude.com/docs/en/common-workflows)로 시작하세요 | [![Boris](!/tags/boris-cherny.svg)](https://x.com/bcherny/status/2007179845336527000) |
| 아주 간단한 명세나 프롬프트로 시작한 뒤, [AskUserQuestion](https://code.claude.com/docs/en/cli-reference) 도구로 Claude가 나를 인터뷰하게 하세요. 그다음 새 세션을 열어 그 명세를 실행하세요 | [![Thariq](!/tags/thariq.svg)](https://x.com/trq212/status/2005315275026260309) |
| 항상 단계별로 관문이 있는 계획을 세우고, 각 단계마다 여러 종류의 테스트(단위, 자동화, 통합)를 두세요 | [![Dex](!/tags/community-dex.svg)](videos/claude-dex-mlops-community-24-mar-26.md) [![Video](!/tags/video.svg)](https://youtu.be/YwZR6tc7qYg?t=1032) |
| 요구사항 문서(PRD)를 모든 층(DB + 서비스 + 화면)을 관통하는 세로 조각(트레이서 불릿)으로 나누세요 — AI는 기본적으로 가로로 나누는 경향(DB 단계, 그다음 API 단계, 그다음 화면 단계)이 있어서, 처음부터 끝까지 이어지는 결과를 마지막 단계에서야 확인하게 됩니다. 『실용주의 프로그래머(Pragmatic Programmer)』에서 나온 개념입니다 🚫👶 | [![Matt](!/tags/community-matt.svg)](videos/claude-matt-pocock-24-apr-26.md) [![Video](!/tags/video.svg)](https://youtu.be/-QFHIoCo-Ko) |
| 두 번째 Claude를 띄워 시니어 엔지니어 입장에서 내 계획을 검토하게 하거나, [다른 모델](development-workflows/cross-model-workflow/cross-model-workflow.md)로 검토를 맡기세요 | [![Boris](!/tags/boris-cherny.svg)](https://x.com/bcherny/status/2017742745365057733) |
| 일을 넘기기 전에 명세를 자세히 쓰고 애매한 부분을 줄이세요 — 구체적일수록 결과가 좋아집니다 | [![Boris](!/tags/boris-cherny.svg)](https://x.com/bcherny/status/2017742752566632544) |
| 시제품 > 요구사항 문서 — 명세를 쓰는 대신 20~30개 버전을 만들어 보세요. 만드는 비용이 낮으니 여러 번 시도하세요 | [![Boris](!/tags/boris-cherny.svg)](https://youtu.be/julbw1JuAz0?t=3630) [![Video](!/tags/video.svg)](https://youtu.be/julbw1JuAz0?t=3630) |

<a id="tips-context"></a>■ **컨텍스트 (5)**

| 팁 | 출처 |
|-----|--------|
| 100만 토큰 컨텍스트 모델에서는 약 30만~40만 토큰쯤부터 '컨텍스트 부패(context rot)'가 시작됩니다 — 똑똑함이 중요한 작업이라면 세션이 그 이상 길어지지 않게 하세요 | [![Thariq](!/tags/thariq.svg)](tips/claude-thariq-tips-16-apr-26.md) |
| 컨텍스트가 약 40% 찼을 때부터 '멍청해지는 구간'이 시작됩니다 — "결과가 점점 나빠지는 지점에 도달하게 됩니다". 초보자라면: "40% 아래로 유지하는 걸 목표로 하고, 60%까지 차면 마무리할 생각을 하세요". 숙련자라면: "30% 아래로 적극적으로 유지하세요" — 단순한 작업일 때만 60%까지 쓰세요. 작업을 바꿀 때는 직접 [/compact](https://code.claude.com/docs/en/interactive-mode)나 [/clear](https://code.claude.com/docs/en/cli-reference)로 초기화하세요 | [![Dex](!/tags/community-dex.svg)](videos/claude-dex-mlops-community-24-mar-26.md) [![Video](!/tags/video.svg)](https://youtu.be/YwZR6tc7qYg?t=1541) |
| 되감기 > 바로잡기 — 실패한 시도와 수정 지시가 컨텍스트를 어지럽히게 두지 말고, Esc를 두 번 누르거나 [/rewind](https://code.claude.com/docs/en/checkpointing)로 실패 전 시점으로 돌아가서 배운 점을 담아 다시 요청하세요 🚫👶 | [![Thariq](!/tags/thariq.svg)](tips/claude-thariq-tips-16-apr-26.md) |
| 자동 압축(autocompact)이 저절로 실행되게 두는 것보다, 힌트를 넣어 [/compact](https://code.claude.com/docs/en/interactive-mode)를 직접 실행하는 편이 낫습니다(예: /compact focus on the auth refactor, drop the test debugging) — 컨텍스트 부패 때문에 자동 압축이 일어나는 시점이 모델이 가장 덜 똑똑한 때이기 때문입니다 | [![Thariq](!/tags/thariq.svg)](tips/claude-thariq-tips-16-apr-26.md) |
| 컨텍스트 관리를 위해 서브에이전트를 쓰세요 — "이 도구 결과가 나중에 또 필요할까, 아니면 결론만 있으면 될까?"라고 스스로 물어보세요. 파일 20개 읽기 + 검색 12번 + 막다른 길 3번은 하위 에이전트의 컨텍스트에만 남고, 최종 보고서만 돌아옵니다 🚫👶 | [![Thariq](!/tags/thariq.svg)](tips/claude-thariq-tips-16-apr-26.md) |

<a id="tips-session"></a>■ **세션 관리 (6)**

| 팁 | 출처 |
|-----|--------|
| 매 턴이 갈림길입니다 — Claude가 한 턴을 마치면, 기존 컨텍스트를 얼마나 이어 가야 하는지에 따라 계속하기, /rewind, /clear, /compact, 서브에이전트 중에서 고르세요 | [![Thariq](!/tags/thariq.svg)](tips/claude-thariq-tips-16-apr-26.md) |
| 새 작업 = 새 세션 — 관련된 작업(예: 방금 만든 기능의 문서 작성)은 효율을 위해 컨텍스트를 재사용해도 되지만, 정말 새로운 작업이라면 새 세션에서 시작하세요 | [![Thariq](!/tags/thariq.svg)](tips/claude-thariq-tips-16-apr-26.md) |
| 되감기 전에 "summarize from here(여기서부터 요약해 줘)"를 써서 Claude가 인수인계 메시지를 쓰게 하세요 — 미래의 Claude가 과거의 자신에게 남기는 메모 같은 것입니다 | [![Thariq](!/tags/thariq.svg)](tips/claude-thariq-tips-16-apr-26.md) |
| /compact vs /clear — compact는 정보가 일부 손실되지만 흐름을 유지하기 좋습니다(작업 도중, 세부 내용이 흐릿해도 괜찮을 때). /clear + 짧은 요약은 손이 더 가지만 무엇을 이어 갈지 정확히 통제할 수 있습니다(다음 단계가 중요할 때) | [![Thariq](!/tags/thariq.svg)](tips/claude-thariq-tips-16-apr-26.md) |
| 오래 걸리는 세션에서는 요약(recap)을 활용하세요 — Claude가 한 일과 다음에 할 일을 짧게 정리해 주어서, 몇 분이나 몇 시간 뒤 돌아왔을 때 유용합니다. /config에서 recaps로 끌 수 있습니다 | [![Boris](!/tags/boris-cherny.svg)](tips/claude-boris-6-tips-16-apr-26.md) |
| 중요한 세션은 [/rename](https://code.claude.com/docs/en/cli-reference)으로 이름을 붙이고(예: [TODO - refactor task]) 나중에 [/resume](https://code.claude.com/docs/en/cli-reference)으로 다시 여세요 — 여러 Claude를 동시에 돌릴 때는 각각에 이름표를 붙이세요 | [![Cat](!/tags/cat-wu.svg)](https://every.to/podcast/how-to-use-claude-code-like-the-people-who-built-it) |

<a id="tips-claudemd"></a>■ **CLAUDE.md + .claude/rules (8)**

| 팁 | 출처 |
|-----|--------|
| [CLAUDE.md](https://code.claude.com/docs/en/memory)는 파일당 [200줄](https://code.claude.com/docs/en/memory#write-effective-instructions) 이하를 목표로 하세요. [humanlayer는 60줄](https://www.humanlayer.dev/blog/writing-a-good-claude-md)입니다 ([그래도 100% 지켜진다는 보장은 없습니다](https://www.reddit.com/r/ClaudeCode/comments/1qn9pb9/claudemd_says_must_use_agent_claude_ignores_it_80/)) | [![Boris](!/tags/boris-cherny.svg)](https://x.com/bcherny/status/2007179840848597422) [![Dex](!/tags/community-dex.svg)](https://www.humanlayer.dev/blog/writing-a-good-claude-md) |
| .claude/rules/*.md 파일은 CLAUDE.md처럼 모든 세션에 자동으로 불러와집니다 — YAML 머리말(frontmatter)에 paths:를 추가하면, Claude가 해당 패턴에 맞는 파일을 건드릴 때만 불러오게 할 수 있습니다 | [![Claude](!/tags/claude.svg)](https://code.claude.com/docs/en/memory#organize-rules-with-claude/rules/) |
| 특정 분야용 CLAUDE.md 규칙은 [\<important if="..."\> 태그](https://www.hlyr.dev/blog/stop-claude-from-ignoring-your-claude-md)로 감싸세요. 파일이 길어질수록 Claude가 규칙을 무시하는 일을 막아 줍니다 | [![Dex](!/tags/community-dex.svg)](https://www.hlyr.dev/blog/stop-claude-from-ignoring-your-claude-md) |
| 모노레포(여러 프로젝트를 한 저장소에 모아 둔 구조)에서는 [CLAUDE.md를 여러 개](best-practice/claude-memory.md) 쓰세요 — 상위 폴더와 하위 폴더의 파일이 함께 불러와집니다 | [![Boris](!/tags/boris-cherny.svg)](https://x.com/bcherny/status/2016339448863355206) |
| 지시 사항이 많아지면 [.claude/rules/](https://code.claude.com/docs/en/memory#organize-rules-with-claude/rules/)로 나눠 정리하세요 | [![Claude](!/tags/claude.svg)](https://code.claude.com/docs/en/memory#organize-rules-with-claude/rules/) |
| 어떤 개발자든 Claude를 켜고 "테스트 돌려 줘"라고 했을 때 한 번에 동작해야 합니다 — 그렇지 않다면 CLAUDE.md에 꼭 필요한 설치/빌드/테스트 명령어가 빠져 있는 것입니다 | [![Dex](!/tags/community-dex.svg)](https://x.com/dexhorthy/status/2034713765401551053) |
| 코드베이스를 깔끔하게 유지하고 이전(마이그레이션) 작업은 끝까지 마무리하세요 — 프레임워크가 반쯤만 옮겨져 있으면 모델이 헷갈려서 잘못된 방식을 고를 수 있습니다 | [![Boris](!/tags/boris-cherny.svg)](https://youtu.be/julbw1JuAz0?t=1112) [![Video](!/tags/video.svg)](https://youtu.be/julbw1JuAz0?t=1112) |
| 도구 차원에서 강제해야 하는 동작(작성자 표기, 권한, 모델)은 [settings.json](best-practice/claude-settings.md)을 쓰세요 — attribution.commit: ""로 확실하게 지정할 수 있는데 CLAUDE.md에 "Co-Authored-By를 절대 추가하지 마"라고 쓰지 마세요 | [![davila7](!/tags/community-davila7.svg)](https://x.com/dani_avila7/status/2036182734310195550) |

<a id="tips-agents"></a><img src="!/tags/a.svg" height="14"> **에이전트 (4)**

| 팁 | 출처 |
|-----|--------|
| 범용 QA나 백엔드 엔지니어 에이전트 대신, 기능별 [서브에이전트](https://code.claude.com/docs/en/sub-agents)(추가 컨텍스트)와 [스킬](https://code.claude.com/docs/en/skills)(필요할 때 단계적으로 정보 공개)을 두세요 | [![Boris](!/tags/boris-cherny.svg)](https://x.com/bcherny/status/2007179850139000872) |
| "use subagents(서브에이전트를 써)"라고 말해서 문제에 더 많은 컴퓨팅 자원을 투입하세요 — 작업을 떠넘겨서 메인 컨텍스트를 깔끔하고 집중된 상태로 유지하세요 🚫👶 | [![Boris](!/tags/boris-cherny.svg)](https://x.com/bcherny/status/2017742755737555434) |
| 병렬 개발에는 [tmux 기반 에이전트 팀](https://code.claude.com/docs/en/agent-teams)과 [git 워크트리](https://x.com/bcherny/status/2025007393290272904)를 쓰세요 | [![Boris](!/tags/boris-cherny.svg)](https://x.com/bcherny/status/2025007393290272904) |
| [테스트 시점 컴퓨팅(test time compute)](https://code.claude.com/docs/en/sub-agents)을 활용하세요 — 컨텍스트 창을 분리하면 결과가 좋아집니다. 한 에이전트가 만든 버그를 다른 에이전트(같은 모델)가 찾아낼 수 있습니다 | [![Boris](!/tags/boris-cherny.svg)](https://x.com/bcherny/status/2031151689219321886) |

<a id="tips-commands"></a><img src="!/tags/c.svg" height="14"> **명령어 (3)**

| 팁 | 출처 |
|-----|--------|
| 워크플로에는 [서브에이전트](https://code.claude.com/docs/en/sub-agents) 대신 [명령어](https://code.claude.com/docs/en/skills)를 쓰세요 | [![Boris](!/tags/boris-cherny.svg)](https://x.com/bcherny/status/2007179847949500714) |
| 하루에도 여러 번 반복하는 모든 '일상 작업'에는 [슬래시 명령어](https://code.claude.com/docs/en/skills)를 쓰세요 — 같은 프롬프트를 반복해서 입력하지 않아도 되고, 명령어는 .claude/commands/에 저장되어 git에 함께 올라갑니다 | [![Boris](!/tags/boris-cherny.svg)](https://x.com/bcherny/status/2007179847949500714) |
| 하루에 한 번 넘게 하는 일이라면 [스킬](https://code.claude.com/docs/en/skills)이나 [명령어](https://code.claude.com/docs/en/skills)로 만드세요 — /techdebt, 컨텍스트 덤프, 분석용 명령어 같은 것을 만들어 보세요 | [![Boris](!/tags/boris-cherny.svg)](https://x.com/bcherny/status/2017742748984742078) |

<a id="tips-skills"></a><img src="!/tags/s.svg" height="14"> **스킬 (9)**

| 팁 | 출처 |
|-----|--------|
| [context: fork](https://code.claude.com/docs/en/skills)를 쓰면 스킬을 분리된 서브에이전트에서 실행할 수 있습니다 — 메인 컨텍스트에는 중간 도구 호출 없이 최종 결과만 보입니다. agent 항목으로 서브에이전트 종류를 지정할 수 있습니다 | [![Lydia](!/tags/lydia.svg)](https://x.com/lydiahallie/status/2033603164398883042) |
| 모노레포에서는 [하위 폴더에 스킬](reports/claude-skills-for-larger-mono-repos.md)을 두세요 | [![Claude](!/tags/claude.svg)](https://code.claude.com/docs/en/skills) |
| 스킬은 파일이 아니라 폴더입니다 — [단계적 정보 공개(progressive disclosure)](https://code.claude.com/docs/en/skills)를 위해 references/, scripts/, examples/ 하위 폴더를 활용하세요 | [![Thariq](!/tags/thariq.svg)](https://x.com/trq212/status/2033949937936085378) |
| 모든 스킬에 '주의할 점(Gotchas)' 섹션을 만드세요 — 가장 가치 있는 내용입니다. Claude가 실수하는 지점을 시간이 지나며 계속 추가하세요 | [![Thariq](!/tags/thariq.svg)](https://x.com/trq212/status/2033949937936085378) |
| 스킬의 description 항목은 요약이 아니라 '발동 조건'입니다 — 모델 입장에서("언제 이 스킬을 실행해야 하지?") 쓰세요 | [![Thariq](!/tags/thariq.svg)](https://x.com/trq212/status/2033949937936085378) |
| 스킬에 뻔한 내용은 쓰지 마세요 — Claude가 평소와 다르게 행동하도록 만드는 내용에 집중하세요 🚫👶 | [![Thariq](!/tags/thariq.svg)](https://x.com/trq212/status/2033949937936085378) |
| 스킬에서 Claude를 한 길로만 몰아가지 마세요 — 단계별 세세한 지시 대신 목표와 제약 조건을 주세요 🚫👶 | [![Thariq](!/tags/thariq.svg)](https://x.com/trq212/status/2033949937936085378) |
| 스킬에 스크립트와 라이브러리를 포함하세요. 그러면 Claude가 반복되는 기본 코드를 매번 새로 만들지 않고 조합해서 씁니다 | [![Thariq](!/tags/thariq.svg)](https://x.com/trq212/status/2033949937936085378) |
| SKILL.md에 !command를 넣으면 셸 명령 결과를 프롬프트에 동적으로 넣을 수 있습니다 — 스킬을 부를 때 Claude가 명령을 실행하고, 모델은 그 결과만 보게 됩니다 | [![Lydia](!/tags/lydia.svg)](https://x.com/lydiahallie/status/2034337963820327017) |

<a id="tips-hooks"></a>■ **훅 (5)**

| 팁 | 출처 |
|-----|--------|
| 스킬 안에 [필요할 때만 켜지는 훅](https://code.claude.com/docs/en/skills)을 쓰세요 — /careful은 파괴적인 명령을 막고, /freeze는 특정 폴더 밖의 수정을 막습니다 | [![Thariq](!/tags/thariq.svg)](https://x.com/trq212/status/2033949937936085378) |
| PreToolUse 훅으로 [스킬 사용량을 측정](https://code.claude.com/docs/en/skills)해서, 인기 있는 스킬이나 잘 발동되지 않는 스킬을 찾아내세요 | [![Thariq](!/tags/thariq.svg)](https://x.com/trq212/status/2033949937936085378) |
| [PostToolUse 훅](https://code.claude.com/docs/en/hooks)으로 코드를 자동 정리(포맷)하세요 — Claude가 대부분 깔끔한 코드를 만들고, 나머지 10%는 훅이 처리해서 CI 실패를 막아 줍니다 | [![Boris](!/tags/boris-cherny.svg)](https://x.com/bcherny/status/2007179852047335529) |
| 훅을 이용해 [권한 요청](https://code.claude.com/docs/en/hooks)을 Opus에게 넘기세요 — 공격 시도가 있는지 살펴보고 안전한 요청은 자동으로 승인하게 하세요 🚫👶 | [![Boris](!/tags/boris-cherny.svg)](https://x.com/bcherny/status/2017742755737555434) |
| [Stop 훅](https://code.claude.com/docs/en/hooks)을 써서 턴이 끝날 때 Claude가 작업을 계속하거나 결과를 검증하도록 유도하세요 | [![Boris](!/tags/boris-cherny.svg)](https://x.com/bcherny/status/2021701059253874861) |

<a id="tips-workflows"></a>■ **워크플로 (5)**

| 팁 | 출처 |
|-----|--------|
| [/model](https://code.claude.com/docs/en/model-config)로 모델과 추론 수준을 고르고, [/context](https://code.claude.com/docs/en/interactive-mode)로 컨텍스트 사용량을 보고, [/usage](https://code.claude.com/docs/en/costs)로 요금제 한도를 확인하고, [/extra-usage](https://code.claude.com/docs/en/interactive-mode)로 초과 사용 요금을 설정하고, [/config](https://code.claude.com/docs/en/settings)로 설정을 바꾸세요 — 계획 모드에는 Opus를, 코드 작성에는 Sonnet을 쓰면 두 모델의 장점을 모두 누릴 수 있습니다 | [![Cat](!/tags/cat-wu.svg)](https://x.com/_catwu/status/1955694117264261609) |
| Claude의 판단을 더 잘 이해하려면 [/config](https://code.claude.com/docs/en/settings)에서 항상 [생각 모드(thinking mode)](https://code.claude.com/docs/en/model-config)를 true로(추론 과정 보기), [출력 스타일(Output Style)](https://code.claude.com/docs/en/output-styles)을 Explanatory로(★ Insight 상자와 함께 자세한 설명 보기) 설정하세요 | [![Boris](!/tags/boris-cherny.svg)](https://x.com/bcherny/status/2007179838864666847) |
| [깊은 추론이 필요할 때](https://docs.anthropic.com/en/docs/build-with-claude/extended-thinking#tips-and-best-practices)는 프롬프트에 ultrathink 키워드를 넣으세요 | [![Claude](!/tags/claude.svg)](https://docs.anthropic.com/en/docs/build-with-claude/extended-thinking#tips-and-best-practices) |
| /focus 모드는 중간 작업을 모두 숨기고 최종 결과만 보여 줍니다 — 모델이 알맞은 명령을 실행할 거라 믿고 결과만 확인하세요 (/focus로 켜고 끄기) | [![Boris](!/tags/boris-cherny.svg)](tips/claude-boris-6-tips-16-apr-26.md) |
| Opus 4.7의 적응형 생각 기능으로 노력 수준(effort)을 조절하세요 — 속도와 토큰 절약이 중요하면 low, 최고의 지능이 필요하면 max (슬라이더: low · medium · high · xhigh · max) | [![Boris](!/tags/boris-cherny.svg)](tips/claude-boris-6-tips-16-apr-26.md) |

<a id="tips-workflows-advanced"></a>■ **고급 워크플로 (9)**

| 팁 | 출처 |
|-----|--------|
| 시스템 구조를 이해하기 위해 ASCII 도표(글자로 그린 그림)를 많이 활용하세요 | [![Boris](!/tags/boris-cherny.svg)](https://x.com/bcherny/status/2017742759218794768) |
| 내 컴퓨터에서 반복 모니터링을 하려면 [/loop](https://code.claude.com/docs/en/scheduled-tasks)를 쓰세요(최대 30일) · 컴퓨터가 꺼져 있어도 돌아가는 클라우드 반복 작업에는 [/schedule](https://code.claude.com/docs/en/routines)을 쓰세요 | [![Boris](!/tags/boris-cherny.svg)](https://x.com/bcherny/status/2038454341884154269) |
| 오래 걸리는 자율 작업에는 [Ralph Wiggum 플러그인](https://github.com/shanraisshan/ralph-wiggum-self-evolving-loop)을 쓰세요 | [![Boris](!/tags/boris-cherny.svg)](https://x.com/bcherny/status/2007179858435281082) |
| dangerously-skip-permissions 대신 와일드카드 문법(Bash(npm run *), Edit(/docs/**))으로 [/permissions](https://code.claude.com/docs/en/permissions)를 설정하세요 | [![Boris](!/tags/boris-cherny.svg)](https://x.com/bcherny/status/2007179854077407667) |
| [/sandbox](https://code.claude.com/docs/en/sandboxing)로 파일과 네트워크를 격리해서 권한 확인 요청을 줄이세요 — 내부적으로 84% 줄었습니다 | [![Boris](!/tags/boris-cherny.svg)](https://x.com/bcherny/status/2021700506465579443) [![Cat](!/tags/cat-wu.svg)](https://creatoreconomy.so/p/inside-claude-code-how-an-ai-native-actually-works-cat-wu) |
| [제품 검증](https://code.claude.com/docs/en/skills)용 스킬(signup-flow-driver, checkout-verifier)에 투자하세요 — 일주일을 들여 완벽하게 다듬을 가치가 있습니다 | [![Thariq](!/tags/thariq.svg)](https://x.com/trq212/status/2033949937936085378) |
| dangerously-skip-permissions 대신 [자동 모드(auto mode)](https://code.claude.com/docs/en/permission-modes#eliminate-permission-prompts-with-auto-mode)를 쓰세요 — 모델 기반 판별기가 각 명령이 안전한지 판단해서 안전하면 자동 승인하고, 위험하면 멈추고 물어봅니다. Shift+Tab으로 Ask → Plan → Auto 모드를 차례로 바꿀 수 있습니다 🚫👶 | [![Boris](!/tags/boris-cherny.svg)](tips/claude-boris-6-tips-16-apr-26.md) |
| /less-permission-prompts 스킬로 세션 기록을 훑어서, 반복해서 확인을 요청하는 안전한 bash/MCP 명령을 찾은 뒤 [설정](best-practice/claude-settings.md)에 붙여넣을 허용 목록을 추천받으세요 | [![Boris](!/tags/boris-cherny.svg)](tips/claude-boris-6-tips-16-apr-26.md) |
| /go 스킬을 만들어서 (1) bash/브라우저/컴퓨터 사용으로 처음부터 끝까지 테스트하고 (2) /simplify를 실행하고 (3) PR을 올리게 하세요 — 그러면 자리에 돌아왔을 때 코드가 제대로 동작한다는 걸 알 수 있습니다 🚫👶 | [![Boris](!/tags/boris-cherny.svg)](tips/claude-boris-6-tips-16-apr-26.md) |

<a id="tips-git-pr"></a>■ **Git / PR (5)**

| 팁 | 출처 |
|-----|--------|
| PR은 작고 한 가지에 집중되게 유지하세요 — [중앙값 118줄](tips/claude-boris-2-tips-25-mar-26.md)(하루에 PR 141개, 4만 5천 줄 변경), PR 하나에 기능 하나. 검토하기도 되돌리기도 쉽습니다 | [![Boris](!/tags/boris-cherny.svg)](https://x.com/bcherny/status/2038552880018538749) |
| PR은 항상 [스쿼시 병합(squash merge)](tips/claude-boris-2-tips-25-mar-26.md)하세요 — 기록이 한 줄로 깔끔해지고, 기능 하나당 커밋 하나라서 git revert와 git bisect가 쉬워집니다 | [![Boris](!/tags/boris-cherny.svg)](https://x.com/bcherny/status/2038552880018538749) |
| 자주 커밋하세요 — 최소 한 시간에 한 번은 커밋하고, 작업이 끝나는 즉시 커밋하세요 | ![Shayan](!/tags/community-shayan.svg) |
| 동료의 PR에 [@claude](https://github.com/apps/claude)를 태그하면, 반복되는 리뷰 지적 사항을 바탕으로 린트 규칙을 자동으로 만들어 줍니다 — 코드 리뷰에서 내가 할 일을 자동화하세요 🚫👶 | [![Boris](!/tags/boris-cherny.svg)](https://youtu.be/julbw1JuAz0?t=2715) [![Video](!/tags/video.svg)](https://youtu.be/julbw1JuAz0?t=2715) |
| 여러 에이전트로 PR을 분석하려면 [/code-review](https://code.claude.com/docs/en/code-review)를 쓰세요 — 병합 전에 버그, 보안 취약점, 기존 기능 손상을 잡아 줍니다 | [![Boris](!/tags/boris-cherny.svg)](https://x.com/bcherny/status/2031089411820228645) |

<a id="tips-debugging"></a>■ **디버깅 (6)**

| 팁 | 출처 |
|-----|--------|
| 문제가 생겨 막힐 때마다 스크린샷을 찍어 Claude와 공유하는 습관을 들이세요 | ![Shayan](!/tags/community-shayan.svg) |
| MCP([Claude in Chrome](https://code.claude.com/docs/en/chrome), [Playwright](https://github.com/microsoft/playwright-mcp), [Chrome DevTools](https://developer.chrome.com/blog/chrome-devtools-mcp))를 써서 Claude가 크롬 콘솔 로그를 직접 볼 수 있게 하세요 | [![Claude](!/tags/claude.svg)](https://code.claude.com/docs/en/chrome) |
| 로그를 봐야 하는 터미널은 항상 Claude에게 백그라운드 작업으로 실행해 달라고 하세요. 디버깅이 훨씬 쉬워집니다 | ![Shayan](!/tags/community-shayan.svg) |
| 설치, 로그인(인증), 설정 문제를 진단하려면 [/doctor](https://code.claude.com/docs/en/cli-reference)를 쓰세요 | ![Shayan](!/tags/community-shayan.svg) |
| 품질 검토(QA)에는 [다른 모델](development-workflows/cross-model-workflow/cross-model-workflow.md)을 쓰세요 — 예: 계획과 구현 검토에 [Codex](https://github.com/shanraisshan/codex-cli-best-practice) 사용 | ![Shayan](!/tags/community-shayan.svg) |
| 에이전트 방식 검색(glob + grep)이 RAG보다 낫습니다 — Claude Code 팀은 벡터 데이터베이스를 시도했다가 버렸습니다. 코드가 바뀌면 내용이 어긋나고 권한 관리가 복잡했기 때문입니다 | [![Boris](!/tags/boris-cherny.svg)](https://youtu.be/julbw1JuAz0?t=3095) [![Video](!/tags/video.svg)](https://youtu.be/julbw1JuAz0?t=3095) |

<a id="tips-utilities"></a>■ **유틸리티 (5)**

| 팁 | 출처 |
|-----|--------|
| 개발 도구(IDE: [VS Code](https://code.visualstudio.com/)/[Cursor](https://www.cursor.com/)) 대신 [iTerm](https://iterm2.com/)/[Ghostty](https://ghostty.org/)/[tmux](https://github.com/tmux/tmux) 터미널을 쓰세요 | [![Boris](!/tags/boris-cherny.svg)](https://x.com/bcherny/status/2017742753971769626) |
| 음성으로 프롬프트를 입력하려면 [/voice](https://code.claude.com/docs/en/voice-dictation)나 [Wispr Flow](https://wisprflow.ai)를 쓰세요 (생산성 10배) | [![Boris](!/tags/boris-cherny.svg)](https://x.com/bcherny/status/2038454362226467112) |
| Claude의 진행 상황을 알림으로 받으려면 [claude-code-hooks](https://github.com/shanraisshan/claude-code-hooks)를 쓰세요 | ![Shayan](!/tags/community-shayan.svg) |
| 컨텍스트 사용량을 늘 확인하고 빠르게 압축하려면 [상태 표시줄](https://github.com/shanraisshan/claude-code-status-line)을 쓰세요 | [![Boris](!/tags/boris-cherny.svg)](https://x.com/bcherny/status/2021700784019452195) ![Shayan](!/tags/community-shayan.svg) |
| 나만의 환경을 위해 [Plans Directory](best-practice/claude-settings.md#plans-directory), [Spinner Verbs](best-practice/claude-settings.md#display--ux) 같은 [settings.json](best-practice/claude-settings.md) 기능을 살펴보세요 | [![Boris](!/tags/boris-cherny.svg)](https://x.com/bcherny/status/2021701145023197516) |

<a id="tips-daily"></a>■ **매일 할 일 (2)**

| 팁 | 출처 |
|-----|--------|
| Claude Code를 매일 [업데이트](https://code.claude.com/docs/en/setup)하세요 | ![Shayan](!/tags/community-shayan.svg) |
| 하루를 [변경 기록(changelog)](https://github.com/anthropics/claude-code/blob/main/CHANGELOG.md)을 읽는 것으로 시작하세요 | ![Shayan](!/tags/community-shayan.svg) |

<a id="tips-usage"></a>■ **사용량 / 한도 (2)**

| 팁 | 출처 |
|-----|--------|
| 사용 한도에 걸렸나요? 돈을 내기 전에 Settings → Usage → "Reset for free"를 확인하세요 — Anthropic은 가끔 무료 [한도 초기화](reports/claude-usage-and-rate-limits.md#limit-resets--free-refills)를 제공하며(출시 기념, 장애 보상 등), 웹에서 초기화하면 Claude Code도 다시 쓸 수 있게 됩니다 | ![Shayan](!/tags/community-shayan.svg) [![Video](!/tags/video.svg)](video-studio/2026-11-11-weekly-limit-reset-tip/weekly-limit-reset-tip.mp4) |
| Max나 Ultra 요금제라면 Settings → Billing에서 Console 조직을 연결해 [월간 API 크레딧](reports/claude-usage-and-rate-limits.md#monthly-api-credits-max-ultra-team)($100 / $200)을 받으세요 — 이 크레딧은 API와 Agent SDK에 쓸 수 있고 Claude Code 사용에는 쓸 수 없으며, 다음 달로 이월되지 않습니다 | ![Shayan](!/tags/community-shayan.svg) [![Video](!/tags/video.svg)](video-studio/2026-11-11-weekly-limit-reset-tip/weekly-limit-reset-tip.mp4) |

![Boris Cherny + 팀](!/tags/claude.svg)

| 글 / 트윗 | 출처 |
|-----------------|--------|
| [Opus 4.7을 더 잘 활용하는 팁 6가지 (Boris) \| 16/Apr/26](tips/claude-boris-6-tips-16-apr-26.md) | [트윗](https://x.com/bcherny) |
| [세션 관리와 100만 토큰 컨텍스트 (Thariq) \| 16/Apr/26](tips/claude-thariq-tips-16-apr-26.md) | [트윗](https://x.com/trq212) |
| [Claude Code의 숨겨진/잘 안 쓰이는 기능 15가지 (Boris) \| 30/Mar/26](tips/claude-boris-15-tips-30-mar-26.md) | [트윗](https://x.com/bcherny/status/2038454336355999749) |
| [스쿼시 병합과 PR 크기 분포 (Boris) \| 25/Mar/26](tips/claude-boris-2-tips-25-mar-26.md) | [트윗](https://x.com/bcherny/status/2038552880018538749) |
| [Claude Code를 만들며 배운 것: 우리가 스킬을 쓰는 방법 (Thariq) \| 17/Mar/26](tips/claude-thariq-tips-17-mar-26.md) | [글](https://x.com/trq212/status/2033949937936085378) |
| [코드 리뷰와 테스트 시점 컴퓨팅 (Boris) \| 10/Mar/26](tips/claude-boris-2-tips-10-mar-26.md) | [트윗](https://x.com/bcherny/status/2031089411820228645) |
| /loop — 최대 3일 동안 반복 작업 예약하기 (Boris) \| 2026년 3월 7일 | [트윗](https://x.com/bcherny/status/2030193932404150413) |
| AskUserQuestion + ASCII 마크다운 (Thariq) \| 2026년 2월 28일 | [트윗](https://x.com/trq212/status/2027543858289250472) |
| 에이전트처럼 보기 - Claude Code를 만들며 배운 것 (Thariq) \| 2026년 2월 28일 | [글](https://x.com/trq212/status/2027463795355095314) |
| Git 워크트리 - Boris가 활용하는 5가지 방법 \| 2026년 2월 21일 | [트윗](https://x.com/bcherny/status/2025007393290272904) |
| Claude Code를 만들며 배운 것: 프롬프트 캐싱이 전부다 (Thariq) \| 2026년 2월 20일 | [글](https://x.com/trq212/status/2024574133011673516) |
| [사람들이 Claude를 자기 방식대로 맞춤 설정하는 12가지 방법 (Boris) \| 12/Feb/26](tips/claude-boris-12-tips-12-feb-26.md) | [트윗](https://x.com/bcherny/status/2021699851499798911) |
| [Claude Code 팀이 전하는 사용 팁 10가지 (Boris) \| 01/Feb/26](tips/claude-boris-10-tips-01-feb-26.md) | [트윗](https://x.com/bcherny/status/2017742741636321619) |
| [내가 Claude Code를 쓰는 법 — 의외로 평범한 설정에서 나온 팁 13가지 (Boris) \| 03/Jan/26](tips/claude-boris-13-tips-03-jan-26.md) | [트윗](https://x.com/bcherny/status/2007179832300581177) |
| AskUserQuestion 도구로 Claude가 나를 인터뷰하게 하기 (Thariq) \| 28/Dec/25 | [트윗](https://x.com/trq212/status/2005315275026260309) |
| 항상 계획 모드를 쓰고, Claude에게 검증 수단을 주고, /code-review를 쓰세요 (Boris) \| 27/Dec/25 | [트윗](https://x.com/bcherny/status/2004711722926616680) |

#### Claude Code CLI 프로그램에서 찾은 팁

[스피너 문구와 팁 (CLI 프로그램 v2.1.121에서 추출)](reports/claude-spinner-verbs-and-tips.md)

<p align="center">
  <img src="!/claude-jumping.svg" alt="섹션 구분선" width="60" height="50">
</p>

## 🎬 영상 / 팟캐스트

| 영상 / 팟캐스트 | 출처 | YouTube |
|-----------------|--------|--------|
| 바이브 코딩에서 에이전틱 엔지니어링으로 (Andrej) \| 2026년 5월 2일 \| AI Engineer | [![Karpathy](!/tags/community-karpathy.svg)](https://x.com/karpathy) | [YouTube](https://www.youtube.com/watch?v=96jN2OCOfLs) |
| 전체 과정 따라하기: AI 코딩 워크플로 (Matt) \| 2026년 4월 24일 \| Matt Pocock | [![Matt](!/tags/community-matt.svg)](https://x.com/mattpocockuk) | [YouTube](https://youtu.be/-QFHIoCo-Ko) |
| 조사-계획-구현(Research-Plan-Implement)에 대해 우리가 잘못 알았던 모든 것 (Dex) \| 2026년 3월 24일 \| MLOps Community | [![Dex](!/tags/community-dex.svg)](https://x.com/daborhyde) | [YouTube](https://youtu.be/YwZR6tc7qYg) |
| Boris Cherny와 함께 Claude Code 만들기 (Boris) \| 2026년 3월 4일 \| The Pragmatic Engineer | [![Boris](!/tags/boris-cherny.svg)](https://x.com/bcherny) | [YouTube](https://youtu.be/julbw1JuAz0) |
| Claude Code 총괄: 코딩이 해결된 다음에는 무슨 일이 일어날까 (Boris) \| 2026년 2월 19일 \| Lenny's Podcast | [![Boris](!/tags/boris-cherny.svg)](https://x.com/bcherny) | [YouTube](https://youtu.be/We7BZVKbCVw) |
| 개발자 Boris Cherny와 함께 들여다보는 Claude Code (Boris) \| 2026년 2월 17일 \| Y Combinator | [![Boris](!/tags/boris-cherny.svg)](https://x.com/bcherny) | [YouTube](https://youtu.be/PQU9o_5rHC4) |
| Boris Cherny(Claude Code 개발자)가 말하는 커리어 성장의 비결 (Boris) \| 2025년 12월 15일 \| Ryan Peterman | [![Boris](!/tags/boris-cherny.svg)](https://x.com/bcherny) | [YouTube](https://youtu.be/AmdLVWMdjOk) |
| Claude Code를 만든 엔지니어들이 알려 주는 비밀 (Cat) \| 2025년 10월 29일 \| Every | [![Boris](!/tags/boris-cherny.svg)](https://x.com/bcherny) | [YouTube](https://youtu.be/IDSAMqip6ms) |

<p align="center">
  <img src="!/claude-jumping.svg" alt="섹션 구분선" width="60" height="50">
</p>

<a id="-subscribe"></a>

## 🔔 구독하기

| 출처 | 이름 | 배지 |
|--------|------|-------|
| ![Reddit](https://img.shields.io/badge/-FF4500?style=flat&logo=reddit&logoColor=white) | [r/ClaudeAI](https://www.reddit.com/r/ClaudeAI/), [r/ClaudeCode](https://www.reddit.com/r/ClaudeCode/), [r/Anthropic](https://www.reddit.com/r/Anthropic/) | ![Boris + Team](!/tags/claude.svg) |
| ![X](https://img.shields.io/badge/-000?style=flat&logo=x&logoColor=white) | [Claude](https://x.com/claudeai), [Claude Devs](https://x.com/ClaudeDevs), [Anthropic](https://x.com/AnthropicAI), [Boris](https://x.com/bcherny), [Thariq](https://x.com/trq212), [Cat](https://x.com/_catwu), [Lydia](https://x.com/lydiahallie), [Noah](https://x.com/noahzweben), [Anthony](https://x.com/amorriscode), [Alex](https://x.com/alexalbert__), [Kenneth](https://x.com/neilhtennek) | ![Boris + Team](!/tags/claude.svg) |
| ![X](https://img.shields.io/badge/-000?style=flat&logo=x&logoColor=white) | [Jesse Kriss](https://x.com/obra) ([Superpowers](https://github.com/obra/superpowers)), [Affaan Mustafa](https://x.com/affaanmustafa) ([ECC](https://github.com/affaan-m/everything-claude-code)), [Garry Tan](https://x.com/garrytan) ([gstack](https://github.com/garrytan/gstack)), [Dex Horthy](https://x.com/dexhorthy) ([HumanLayer](https://github.com/humanlayer/humanlayer)), [Kieran Klaassen](https://x.com/kieranklaassen) ([Compound Eng](https://github.com/EveryInc/compound-engineering-plugin)), [Tabish Gilani](https://x.com/0xTab) ([OpenSpec](https://github.com/Fission-AI/OpenSpec)), [Brian McAdams](https://x.com/BMadCode) ([BMAD](https://github.com/bmad-code-org/BMAD-METHOD)), [Lex Christopherson](https://x.com/official_taches) ([GSD](https://github.com/gsd-build/get-shit-done)), [Matt Pocock](https://x.com/mattpocockuk) ([Skills](https://github.com/mattpocock/skills)), [Dani Avila](https://x.com/dani_avila7) ([CC Templates](https://github.com/davila7/claude-code-templates)), [Dan Shipper](https://x.com/danshipper) ([Every](https://every.to/)), [Andrej Karpathy](https://x.com/karpathy) ([AutoResearch](https://x.com/karpathy/status/2015883857489522876)), [Peter Steinberger](https://x.com/steipete) ([OpenClaw](https://x.com/openclaw)), [Sigrid Jin](https://x.com/realsigridjin) ([claw-code](https://github.com/ultraworkers/claw-code)), [Yeachan Heo](https://x.com/bellman_ych) ([oh-my-claudecode](https://github.com/Yeachan-Heo/oh-my-claudecode)) | ![Community](!/tags/community.svg) |
| ![YouTube](https://img.shields.io/badge/-F00?style=flat&logo=youtube&logoColor=white) | [Anthropic](https://www.youtube.com/@anthropic-ai) | ![Boris + Team](!/tags/claude.svg) |
| ![YouTube](https://img.shields.io/badge/-F00?style=flat&logo=youtube&logoColor=white) | [Lenny's Podcast](https://www.youtube.com/@LennysPodcast), [Y Combinator](https://www.youtube.com/@ycombinator), [The Pragmatic Engineer](https://www.youtube.com/@pragmaticengineer), [Ryan Peterman](https://www.youtube.com/@ryanlpeterman), [Every](https://www.youtube.com/@every_media), [MLOps Community](https://www.youtube.com/@MLOps) | ![Community](!/tags/community.svg) |

<p align="center">
  <img src="!/claude-jumping.svg" alt="섹션 구분선" width="60" height="50">
</p>

## ☠️ 스타트업 / 비즈니스

| Claude 기능 | 대체된 서비스 |
|-|-|
|[**코드 리뷰(Code Review)**](https://code.claude.com/docs/en/code-review)|[Greptile](https://greptile.com), [CodeRabbit](https://coderabbit.ai), [Devin Review](https://devin.ai), [OpenDiff](https://opendiff.com), [Cursor BugBot](https://bugbot.dev)|
|[**음성 받아쓰기(Voice Dictation)**](https://code.claude.com/docs/en/voice-dictation)|[Wispr Flow](https://wisprflow.ai), [SuperWhisper](https://superwhisper.com/)|
|[**원격 제어(Remote Control)**](https://code.claude.com/docs/en/remote-control)|[OpenClaw](https://openclaw.ai/)
|[**Claude in Chrome**](https://code.claude.com/docs/en/chrome)|[Playwright MCP](https://github.com/microsoft/playwright-mcp), [Chrome DevTools MCP](https://developer.chrome.com/blog/chrome-devtools-mcp)|
|[**Computer Use**](https://docs.anthropic.com/en/docs/agents-and-tools/computer-use)|[OpenAI CUA](https://openai.com/index/computer-using-agent/)|
|[**Cowork**](https://claude.com/blog/cowork-research-preview)|[ChatGPT Agent](https://openai.com/chatgpt/agent/), [Perplexity Computer](https://www.perplexity.ai/computer/), [Manus](https://manus.im)|
|[**작업(Tasks)**](https://x.com/trq212/status/2014480496013803643)|[Beads](https://github.com/steveyegge/beads)
|[**계획 모드(Plan Mode)**](https://code.claude.com/docs/en/common-workflows)|[Agent OS](https://github.com/buildermethods/agent-os)|
|[**Design**](https://claude.com/design)|[Figma](https://figma.com), [Framer](https://framer.com), [Sketch](https://sketch.com), [v0](https://v0.dev)|
|[**Agent SDK**](https://code.claude.com/docs/en/agent-sdk/overview)|[LangChain](https://langchain.com), [LangGraph](https://www.langchain.com/langgraph), [CrewAI](https://www.crewai.com), [AutoGen](https://github.com/microsoft/autogen), [OpenAI Assistants API](https://platform.openai.com/docs/assistants/overview)|
|[**스킬 / 플러그인**](https://code.claude.com/docs/en/plugins)|YC 출신 AI 래퍼(wrapper) 스타트업들 ([reddit](https://reddit.com/r/ClaudeAI/comments/1r6bh4d/claude_code_skills_are_basically_yc_ai_startup/))|

<p align="center">
  <img src="!/claude-jumping.svg" alt="섹션 구분선" width="60" height="50">
</p>

<a id="billion-dollar-questions"></a>
![10억 달러짜리 질문들](!/tags/billion-dollar-questions.svg)

*답을 알고 계신다면 shanraisshan@gmail.com 으로 꼭 알려 주세요*

**메모리와 지시 사항 (4)**

1. CLAUDE.md에는 정확히 무엇을 넣어야 하고, 무엇을 빼야 할까요?
2. 이미 CLAUDE.md가 있다면, constitution.md나 rules.md를 따로 둘 필요가 정말 있을까요?
3. CLAUDE.md는 얼마나 자주 업데이트해야 하고, 내용이 낡았다는 건 어떻게 알 수 있을까요?
4. 왜 Claude는 CLAUDE.md의 지시를 여전히 무시할까요 — 대문자로 MUST라고 써 놔도 말이죠? ([reddit](https://reddit.com/r/ClaudeCode/comments/1qn9pb9/claudemd_says_must_use_agent_claude_ignores_it_80/))

**에이전트, 스킬, 워크플로 (6)**

1. 언제 명령어를 쓰고, 언제 에이전트나 스킬을 써야 할까요 — 그리고 언제는 아무것도 안 붙인 기본 Claude Code가 더 나을까요?
2. 모델이 발전함에 따라 에이전트, 명령어, 워크플로를 얼마나 자주 업데이트해야 할까요?
3. 만능형 서브에이전트를 둘까요, 아니면 기능별/역할별 에이전트를 둘까요? 서브에이전트에게 자세한 페르소나(역할 설정)를 주면 품질이 좋아질까요? 리서치/비전 작업을 위한 "완벽한 페르소나 프롬프트"는 어떤 모습일까요?
4. Claude Code에 기본으로 들어 있는 계획 모드에 기대야 할까요 — 아니면 우리 팀의 워크플로를 강제하는 계획용 명령어/에이전트를 직접 만들어야 할까요?
5. 개인 스킬(예: 내 코딩 스타일이 담긴 /implement)이 있다면, 커뮤니티 스킬(예: /simplify)을 충돌 없이 어떻게 함께 쓸 수 있을까요 — 둘의 의견이 다를 때는 누가 이길까요?
6. 이제 가능한 시대가 왔을까요? 기존 코드베이스를 명세로 바꾸고, 코드를 지운 뒤, 그 명세만으로 AI가 똑같은 코드를 다시 만들어 낼 수 있을까요?

**명세와 문서 (3)**

1. 저장소의 모든 기능마다 마크다운 파일로 된 명세가 있어야 할까요?
2. 새 기능이 구현될 때 명세가 쓸모없어지지 않으려면 얼마나 자주 업데이트해야 할까요?
3. 새 기능을 구현할 때, 다른 기능의 명세에 미치는 연쇄 효과는 어떻게 처리해야 할까요?

### 🤔 [코드가 중요할까요?](https://github.com/shanraisshan/agentic-engineering)

<p align="center">
  <img src="!/claude-jumping.svg" alt="섹션 구분선" width="60" height="50">
</p>

## 보고서

<p align="center">
  <a href="reports/claude-agent-sdk-vs-cli-system-prompts.md"><img src="https://img.shields.io/badge/Agent_SDK_vs_CLI-555?style=for-the-badge" alt="Agent SDK와 CLI 비교"></a>
  <a href="reports/claude-in-chrome-v-chrome-devtools-mcp.md"><img src="https://img.shields.io/badge/Browser_Automation_MCP-555?style=for-the-badge" alt="브라우저 자동화 MCP"></a>
  <a href="reports/claude-global-vs-project-settings.md"><img src="https://img.shields.io/badge/Global_vs_Project_Settings-555?style=for-the-badge" alt="전역 설정과 프로젝트 설정 비교"></a>
  <a href="reports/claude-skills-for-larger-mono-repos.md"><img src="https://img.shields.io/badge/Skills_in_Monorepos-555?style=for-the-badge" alt="모노레포에서의 스킬"></a>
  <br>
  <a href="reports/claude-agent-memory.md"><img src="https://img.shields.io/badge/Agent_Memory-555?style=for-the-badge" alt="에이전트 메모리"></a>
  <a href="reports/claude-advanced-tool-use.md"><img src="https://img.shields.io/badge/Advanced_Tool_Use-555?style=for-the-badge" alt="고급 도구 사용"></a>
  <a href="reports/claude-usage-and-rate-limits.md"><img src="https://img.shields.io/badge/Usage_&_Rate_Limits-555?style=for-the-badge" alt="사용량과 사용 한도"></a>
  <a href="reports/claude-agent-command-skill.md"><img src="https://img.shields.io/badge/Agents_vs_Commands_vs_Skills-555?style=for-the-badge" alt="에이전트 vs 명령어 vs 스킬"></a>
  <br>
  <a href="reports/llm-day-to-day-degradation.md"><img src="https://img.shields.io/badge/LLM_Degradation-555?style=for-the-badge" alt="LLM 성능 저하"></a>
  <a href="reports/why-harness-is-important.md"><img src="https://img.shields.io/badge/Why_Harness_is_Important-555?style=for-the-badge" alt="하네스가 중요한 이유"></a>
  <a href="reports/claude-spinner-verbs-and-tips.md"><img src="https://img.shields.io/badge/Spinner_Verbs_&_Tips-555?style=for-the-badge" alt="스피너 문구와 팁"></a>
</p>

<p align="center">
  <img src="!/claude-jumping.svg" alt="섹션 구분선" width="60" height="50">
</p>

<a id="how-to-use"></a>

## <img src="!/tags/how-to-use-hd.svg" alt="사용 방법">

다음 단계를 따라 하면 이 저장소를 최대한 활용할 수 있습니다.

1. **이 저장소를 워크플로나 스킬이 아니라 '강의'처럼 읽으세요.** 먼저 참고 자료로 읽고, 실제로 실행해 보는 건 나중에 해도 됩니다.
2. **Claude를 그냥 채팅봇처럼 쓰지 마세요.** 기본 구성 요소인 에이전트, 명령어, 스킬, 훅을 배우고, 이것들을 조립해 나만의 워크플로를 만드세요.
3. **[`/weather-orchestrator`](orchestration-workflow/orchestration-workflow.md)를 실행해서** 명령어 → 에이전트 → 스킬로 이어지는 전체 흐름을 직접 보세요. 계획부터 출시까지 어떤 개발 워크플로든 이것을 템플릿으로 쓸 수 있습니다.
4. **작업하는 동안 맞춤 훅 효과음에 귀 기울여 보세요.** 구현은 별도의 [Claude Code Hooks 저장소](https://github.com/shanraisshan/claude-code-hooks)에 있고, [에이전트 팀](implementation/claude-agent-teams-implementation.md) 같은 다른 패턴은 이 저장소의 `implementation/` 폴더에 들어 있습니다.
5. **[🔥 최신 인기 기능](#-hot) 표에서 고급 주제와 그 구현을 배우세요** — 예를 들어 [Ralph Wiggum 스스로 진화하는 루프](https://github.com/shanraisshan/ralph-wiggum-self-evolving-loop)는 그대로 복제(clone)해서 이런 패턴 하나를 처음부터 끝까지 볼 수 있는 완전한 저장소입니다.
6. **내 프로젝트에서 Claude에게 [팁과 요령](#-tips-and-tricks-83) 섹션을 보여 주고** 고칠 점을 제안해 달라고 하세요 — 특히 `CLAUDE.md`를 어떻게 다시 구성할지 물어보세요. 모든 팁은 Claude 팀이나 커뮤니티에서 나온 것입니다.
7. **[구독하기 섹션](#-subscribe)의 Reddit과 YouTube 채널을 구독해서** 커뮤니티 소식을 놓치지 마세요.

**🎬 영상**

<a href="https://www.youtube.com/watch?v=AkAhkalkRY4"><img src="!/thumbnail/video-1.png" alt="YouTube에서 보기" width="240"></a>
<a href="https://youtu.be/lPjhM6BBK0Q"><img src="!/thumbnail/video-2.png" alt="YouTube에서 보기" width="240"></a>

**📊 발표 자료**

<a href="https://github.com/shanraisshan/claude-code-best-practice/tree/main/presentation/2026-04-25-gdg-kolachi-cli-claude-code-gemini"><img src="!/thumbnail/presentation-1.png" alt="Claude Code & Gemini CLI — GDG Kolachi" width="240"></a>

<p align="center">
  <img src="!/claude-jumping.svg" alt="섹션 구분선" width="60" height="50">
</p>

<p align="center">
  <a href="https://github.com/trending?since=monthly"><img src="!/root/github-trending.png" alt="GitHub 트렌딩" width="1200"></a><br>
  ✨2026년 3월 GitHub 트렌딩 선정✨
</p>

## 스타 기록

[![스타 기록 차트](https://api.star-history.com/svg?repos=shanraisshan/claude-code-best-practice&type=Date&v=2)](https://star-history.com/#shanraisshan/claude-code-best-practice&Date)

<a href="https://github.com/shanraisshan/claude-code-best-practice/stargazers"><img src="https://img.shields.io/github/stars/shanraisshan/claude-code-best-practice?style=flat&label=%E2%98%85&labelColor=555&color=white" alt="GitHub Stars" align="center"></a> 개의 스타, 계속 늘어나는 중

## 다른 저장소

<table>
<tr>
<td align="center" width="140">
  <a href="https://github.com/shanraisshan/claude-code-hooks"><img src="!/claude-speaking.svg" alt="Claude Code Hooks" width="64" height="64"></a><br>
  <a href="https://github.com/shanraisshan/claude-code-hooks"><strong>Claude Code<br>Hooks</strong></a>
</td>
<td align="center" width="140">
  <a href="https://github.com/shanraisshan/codex-cli-best-practice"><img src="!/codex-jumping.svg" alt="Codex CLI Best Practice" width="64" height="64"></a><br>
  <a href="https://github.com/shanraisshan/codex-cli-best-practice"><strong>Codex CLI<br>Best Practice</strong></a>
</td>
<td align="center" width="140">
  <a href="https://github.com/shanraisshan/codex-cli-hooks"><img src="!/codex-speaking.svg" alt="Codex CLI Hooks" width="64" height="64"></a><br>
  <a href="https://github.com/shanraisshan/codex-cli-hooks"><strong>Codex CLI<br>Hooks</strong></a>
</td>
<td align="center" width="140">
  <a href="https://github.com/shanraisshan/gemini-cli-best-practice"><img src="!/gemini-jumping.svg" alt="Gemini CLI Best Practice" width="64" height="64"></a><br>
  <a href="https://github.com/shanraisshan/gemini-cli-best-practice"><strong>Gemini CLI<br>Best Practice</strong></a>
</td>
<td align="center" width="140">
  <a href="https://github.com/shanraisshan/gemini-cli-hooks"><img src="!/gemini-speaking.svg" alt="Gemini CLI Hooks" width="64" height="64"></a><br>
  <a href="https://github.com/shanraisshan/gemini-cli-hooks"><strong>Gemini CLI<br>Hooks</strong></a>
</td>
</tr>
</table>

## 만든 사람

![Developed by](!/tags/developed-by.svg)

> | # | 워크플로 | 설명 |
> |---|----------|-------------|
> | 1 | /workflows:development-workflows | 워크플로 저장소 10개를 동시에 조사해서 개발 워크플로 표와 워크플로 비교 분석 보고서를 업데이트합니다 |
> | 2 | /workflows:skill-collections | 스킬 모음집 저장소 5개를 동시에 조사해서 스킬 모음집 표를 업데이트합니다 |
> | 3 | /workflows:agent-collections | 에이전트 모음집 저장소를 모두 동시에 조사해서 에이전트 모음집 표를 업데이트합니다 |
> | 4 | /workflows:best-practice:workflow-concepts | README의 핵심 개념 섹션을 최신 Claude Code 기능과 개념으로 업데이트합니다 |
> | 5 | /workflows:best-practice:workflow-claude-settings | Claude Code 설정 보고서의 변경 사항을 추적하고 업데이트가 필요한 부분을 찾습니다 |
> | 6 | /workflows:best-practice:workflow-claude-subagents | Claude Code 서브에이전트 보고서의 변경 사항을 추적하고 업데이트가 필요한 부분을 찾습니다 |
> | 7 | /workflows:best-practice:workflow-claude-commands | Claude Code 명령어 보고서의 변경 사항을 추적하고 업데이트가 필요한 부분을 찾습니다 |
> | 8 | /workflows:best-practice:workflow-claude-skills | Claude Code 스킬 보고서의 변경 사항을 추적하고 업데이트가 필요한 부분을 찾습니다 |

## 그 밖의 자료

[![Claude for OSS](!/tags/claude-for-oss.svg)](https://claude.com/contact-sales/claude-for-oss)
[![Claude Community Ambassador](!/tags/claude-community-ambassador.svg)](https://claude.com/community/ambassadors)
[![Claude Certified Architect](!/tags/claude-certified-architect.svg)](https://anthropic.skilljar.com/claude-certified-architect-foundations-access-request)
[![Anthropic Academy](!/tags/anthropic-academy.svg)](https://anthropic.skilljar.com/)
[![WhatsApp에서 Claude Pakistan 커뮤니티 참여하기](!/tags/whatsapp-claude-pakistan.svg)](https://chat.whatsapp.com/BDUV2stIS0c7X5uY7RY6nS)

<p align="center">
  <img src="!/claude-jumping.svg" alt="섹션 구분선" width="60" height="50">
</p>

## <img src="!/tags/sponsor-heart.svg" width="22" height="22" align="center"> 후원하기

제 작업이 마음에 드셨다면, 아래에서 두드 파티(doodh patti, 파키스탄식 밀크티) 한 잔 🍵 사 주세요.

<a href="https://buy.polar.sh/polar_cl_R6wjUESl8RiJD0iVaTyStBUV6WNuYvDmLJ0si1XXj4C"><img src="!/tags/polar.svg" alt="Polar" width="40" height="40" align="center"></a> <a href="https://buy.polar.sh/polar_cl_R6wjUESl8RiJD0iVaTyStBUV6WNuYvDmLJ0si1XXj4C"><strong>Polar</strong></a>

**헤더에 브랜드를 노출하고 싶으신가요?** 헤더 광고 자리가 있습니다 — [shanraisshan@gmail.com](mailto:shanraisshan@gmail.com)으로 이메일 주세요.
