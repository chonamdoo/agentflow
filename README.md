# AgentFlow Desk

[한국어](#한국어) · [English](#english)

---

## 한국어

**AgentFlow Desk**는 코딩 에이전트 세션, 워크트리 변경(diff), 승인(Needs-You) 큐, 봇 워크스페이스 및 `af` 오케스트레이션을 한 화면에서 관리하는 macOS 네이티브 데스크탑 앱입니다.

- **네이티브 GPUI 클라이언트**: CoreText·Metal 기반의 빠른 창 렌더링과 낮은 메모리 사용량
- **단독 Rust 백엔드 내장(`af-desk-server`)**: Node.js나 별도 서버 프로세스 없이 앱 실행만으로 로컬 SQLite 원장, HTTP/WS/SSE/MCP 및 `af` 브리지가 자동 실행됩니다.

### 설치

1. [Releases](../../releases)에서 `AgentFlow-<버전>-apple-silicon.dmg`를 내려받습니다.
2. DMG를 열고 `AgentFlow.app`을 `응용 프로그램(Applications)` 폴더로 끌어다 놓습니다.
3. 로컬 Ad-hoc 서명 프리뷰 빌드이므로 처음 실행 시 macOS Gatekeeper 경고가 표시될 수 있습니다:
   - **시스템 설정 › 개인정보 보호 및 보안 › 확인 없이 열기**를 누르거나,
   - 터미널에서 아래 명령을 1회 실행한 뒤 여세요:
     ```sh
     xattr -dr com.apple.quarantine /Applications/AgentFlow.app
     ```

받은 DMG의 무결성은 릴리스 노트에 기재된 SHA-256과 비교해 확인할 수 있습니다:

```sh
shasum -a 256 AgentFlow-<버전>-apple-silicon.dmg
```

### 요구 사항

- Apple Silicon Mac(M1 이상), **macOS 14.0 (Sonoma)** 이상
- Intel Mac은 지원하지 않습니다.

### 업데이트

새 버전의 DMG를 받아 `응용 프로그램` 폴더의 `AgentFlow.app`을 덮어쓰면 됩니다. 로컬 상태와 설정(`~/.agentflow`)은 그대로 유지됩니다.

---

## English

**AgentFlow Desk** is a native macOS desktop app for managing coding agent sessions, worktree diffs, approval queues, bot workspaces, and `af` orchestration.

- **Native GPUI client** rendered with CoreText and Metal
- **Bundled standalone Rust server (`af-desk-server`)** — no external Node.js runtime required; SQLite state, HTTP/WS/SSE/MCP, and the `af` bridge start automatically with the app.

### Installation

1. Download `AgentFlow-<version>-apple-silicon.dmg` from [Releases](../../releases).
2. Open the DMG and drag `AgentFlow.app` into **Applications**.
3. Because this preview build uses an ad-hoc local signature (not Apple-notarized), macOS Gatekeeper may ask on first launch:
   - Click **Open Anyway** in **System Settings › Privacy & Security**, or
   - Run once in Terminal:
     ```sh
     xattr -dr com.apple.quarantine /Applications/AgentFlow.app
     ```

Verify download integrity against the `.sha256` file attached to each release:

```sh
shasum -a 256 -c AgentFlow-<version>-apple-silicon.dmg.sha256
```

### Requirements

- Apple Silicon Mac (M1 or later), **macOS 14.0 (Sonoma)** or later (Intel Macs are not supported).
