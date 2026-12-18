# MCP 서버 모범 사례

![Last Updated](https://img.shields.io/badge/Last_Updated-Mar%2002%2C%202026%2012%3A30%20PM%20PKT-white?style=flat&labelColor=555)<br>
[![Implemented](https://img.shields.io/badge/Implemented-2ea44f?style=flat)](../.mcp.json)

MCP(Model Context Protocol) 서버는 Claude Code를 외부 도구, 데이터베이스, API와 연결해 할 수 있는 일을 넓혀 줍니다. 이 안내서에서는 매일 쓰기 좋은 추천 서버와 설정 모범 사례를 다룹니다.

<table width="100%">
<tr>
<td><a href="../">← Claude Code 모범 사례로 돌아가기</a></td>
<td align="right"><img src="../!/claude-jumping.svg" alt="Claude" width="60" /></td>
</tr>
</table>

---

## 매일 쓰는 MCP 서버

> *"많을수록 좋다고 생각해서 MCP 서버를 15개나 깔았어요. 결국 매일 쓰는 건 4개뿐이더라고요."* — [r/mcp](https://reddit.com/r/mcp/comments/1mj0fxs/) (추천 682개)

| MCP 서버 | 하는 일 | 참고 자료 |
|------------|-------------|-----------|
| [**Context7**](https://github.com/upstash/context7) | 라이브러리의 최신 문서를 가져와 대화 맥락에 넣어 줍니다. 오래된 학습 데이터 때문에 없는 API를 지어내는 일을 막아 줍니다 | [Reddit: "코딩용 MCP 중 단연 최고"](https://reddit.com/r/mcp/comments/1qarjqm/) · [npm](https://www.npmjs.com/package/@upstash/context7-mcp) |
| [**Playwright**](https://github.com/microsoft/playwright-mcp) | 브라우저 자동화 — 화면 기능을 스스로 만들고, 테스트하고, 확인합니다. 스크린샷, 페이지 이동, 입력 양식 테스트 | [Reddit: 프론트엔드 작업에 필수](https://reddit.com/r/mcp/comments/1m59pk0/) · [Docs](https://playwright.dev/) |
| [**Claude in Chrome**](https://github.com/nicobailon/claude-code-in-chrome-mcp) | Claude를 실제로 쓰는 Chrome 브라우저에 연결합니다 — 콘솔, 네트워크, DOM을 살펴볼 수 있습니다. 사용자가 실제로 보는 화면 그대로 문제를 찾습니다 | [Reddit: 디버깅의 "게임 체인저"](https://reddit.com/r/mcp/comments/1qarjqm/5_mcps_that_have_genuinely_made_me_10x_faster/nza0i7t/) · [비교 보고서](../reports/claude-in-chrome-v-chrome-devtools-mcp.md) |
| [**DeepWiki**](https://github.com/devanshusemwal/deepwiki-mcp) | 어떤 GitHub 저장소든 위키 형태로 정리된 문서를 가져옵니다 — 구조, API 범위, 구성 요소 간 관계 | [Reddit: "Context7과 함께 게이트웨이 뒤에 두세요"](https://reddit.com/r/mcp/comments/1qarjqm/) |
| [**Excalidraw**](https://github.com/antonpk1/excalidraw-mcp-app) | 프롬프트만으로 구조도, 순서도, 시스템 설계도를 손그림 느낌의 Excalidraw 스케치로 만들어 줍니다 | [GitHub](https://github.com/antonpk1/excalidraw-mcp-app) |

조사 (Context7/DeepWiki) -> 문제 해결 (Playwright/Chrome) -> 문서화 (Excalidraw)

---

## 설정

MCP 서버는 프로젝트 최상위 폴더의 `.mcp.json`(프로젝트 범위) 또는 `~/.claude.json`(사용자 범위)에서 설정합니다.

### 서버 종류

| 종류 | 연결 방식 | 예시 |
|------|-----------|---------|
| **stdio** | 내 컴퓨터에서 프로그램을 직접 실행합니다 | `npx`, `python`, 실행 파일 |
| **http** | 원격 URL에 접속합니다 | HTTP/SSE 엔드포인트 |

### `.mcp.json` 예시

```json
{
  "mcpServers": {
    "context7": {
      "command": "npx",
      "args": ["-y", "@upstash/context7-mcp"]
    },
    "playwright": {
      "command": "npx",
      "args": ["-y", "@playwright/mcp"]
    },
    "deepwiki": {
      "command": "npx",
      "args": ["-y", "deepwiki-mcp"]
    },
    "remote-api": {
      "type": "http",
      "url": "https://mcp.example.com/mcp"
    }
  }
}
```

API 키 같은 비밀 정보는 `.mcp.json`에 그대로 적어 커밋하지 말고, 환경 변수로 불러오세요:

```json
{
  "mcpServers": {
    "remote-api": {
      "type": "http",
      "url": "https://mcp.example.com/mcp?token=${MCP_API_TOKEN}"
    }
  }
}
```

### MCP 서버 관련 설정

`.claude/settings.json`의 다음 설정으로 MCP 서버 승인 방식을 정합니다:

| 키 | 타입 | 설명 |
|-----|------|-------------|
| `enableAllProjectMcpServers` | boolean | `.mcp.json`에 있는 모든 서버를 묻지 않고 자동 승인합니다 |
| `enabledMcpjsonServers` | array | 자동 승인할 서버 이름 목록(허용 목록)입니다 |
| `disabledMcpjsonServers` | array | 거부할 서버 이름 목록(차단 목록)입니다 |

### MCP 도구 권한 규칙

권한 규칙에서 MCP 도구는 `mcp__<server>__<tool>` 형식의 이름을 따릅니다:

```json
{
  "permissions": {
    "allow": [
      "mcp__*",
      "mcp__context7__*",
      "mcp__playwright__browser_snapshot"
    ],
    "deny": [
      "mcp__dangerous-server__*"
    ]
  }
}
```

---

## MCP 적용 범위

MCP 서버는 세 가지 수준에서 정의할 수 있습니다:

| 범위 | 위치 | 용도 |
|-------|----------|---------|
| **Project** | `.mcp.json` (저장소 최상위 폴더) | 팀이 함께 쓰는 서버로, git에 커밋합니다 |
| **User** | `~/.claude.json` (`mcpServers` 키) | 모든 프로젝트에서 쓰는 개인용 서버 |
| **Subagent** | 에이전트 frontmatter (`mcpServers` 필드) | 특정 서브에이전트에서만 쓰는 서버 |

우선순위: Subagent > Project > User

---

## 출처

- [MCP 서버 — Claude Code 문서](https://code.claude.com/docs/en/mcp)
- [Model Context Protocol 명세](https://modelcontextprotocol.io/)
- [정말로 10배 빨라지게 해 준 MCP 5가지 — r/mcp](https://reddit.com/r/mcp/comments/1qarjqm/)
- [MCP 서버 과부하 토론 — r/mcp](https://reddit.com/r/mcp/comments/1mj0fxs/)
