<div align="center">
  <img src="./assets/app-icon.svg" width="96" height="96" alt="AgentFlow Desk 앱 아이콘" />
  <h1>AgentFlow Desk</h1>
  <p>프로젝트 작업, 멀티 봇 협업, 코드 변경 검토, 모바일 연결을 한 창에서 다루는 macOS 네이티브 앱</p>
  <p>
    <a href="../../releases"><img src="https://img.shields.io/github/v/release/chonamdoo/agentflow-desk-releases?include_prereleases&label=Release&color=3B82F6" alt="Release" /></a>
    <img src="https://img.shields.io/badge/macOS-14%2B%20Apple%20Silicon-0B0D12?logo=apple&logoColor=white" alt="macOS 14+ Apple Silicon" />
    <img src="https://img.shields.io/badge/UI-GPUI%20(Metal%20%2B%20CoreText)-F5A93C" alt="GPUI Metal CoreText" />
    <img src="https://img.shields.io/badge/Backend-Standalone%20Rust-1F2937" alt="Standalone Rust Backend" />
    <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT%20%2F%20Apache--2.0-16A34A" alt="License" /></a>
  </p>
  <p>
    <a href="#한국어">한국어</a> ·
    <a href="#english">English</a> ·
    <a href="./docs/FEATURES.md">기능 가이드</a> ·
    <a href="../../releases">다운로드</a>
  </p>
</div>

---

## 한국어

**AgentFlow Desk**는 코딩 작업 세션, 1:1 봇과 그룹 대화방, 작업 흐름 그래프, 변경(diff) 검토, 승인 요청을 한 화면에서 관리하는 macOS 데스크톱 앱입니다.

CoreText와 Metal 기반 GPUI 화면에 단독 Rust 백엔드(`af-desk-server`)를 함께 묶어, Node.js나 별도 서버를 설치하지 않고도 앱을 열면 로컬 작업 기록과 실행 엔진이 바로 동작합니다.

### 화면 미리보기

#### macOS 데스크톱

<table>
  <tr>
    <td align="center">
      <img src="./assets/screenshots/01-desktop-home.jpg" alt="macOS 데스크톱 홈 화면" />
      <br /><sub><b>1. 홈과 프로젝트 작업 공간</b><br />왼쪽 탐색 막대에서 홈, 확인, 연결 · 채널, 작업 흐름, 스케줄, 프로젝트와 봇을 전환하고 가운데에서 작업을 지시합니다.</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./assets/screenshots/02-desktop-group-rooms.jpg" alt="그룹 대화 만들기 화면" />
      <br /><sub><b>2. 멀티 봇 그룹 대화 만들기</b><br />빠른 프리셋과 진행 방식(이어달리기 · 현황 모으기 · 조정)을 고르고 참여 봇 발언 순서를 지정합니다.</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./assets/screenshots/03-desktop-workflow-dag.jpg" alt="작업 흐름 편집 화면" />
      <br /><sub><b>3. 작업 흐름(DAG) 편집</b><br />내장 흐름을 확인하거나 복제하고, 단계 구성 그래프와 YAML 원문으로 각 단계와 분기를 검사·저장합니다.</sub>
    </td>
  </tr>
</table>

#### 모바일 동반 앱

<table align="center">
  <tr>
    <td align="center" width="320">
      <img src="./assets/screenshots/04-mobile-home.jpg" width="280" alt="모바일 앱 홈 화면" />
      <br /><sub><b>4. 모바일 홈</b><br />기기 연결, 작업 입력, 하단 탭(홈 · 확인 · 프로젝트 · 봇)으로 빠르게 이동합니다.</sub>
    </td>
    <td align="center" width="320">
      <img src="./assets/screenshots/05-mobile-quick-nav.jpg" width="280" alt="모바일 빠른 이동 메뉴" />
      <br /><sub><b>5. 모바일 빠른 이동 · QR 기기 연결</b><br />프로젝트, 모바일 QA, 알림, 전체 봇 멈춤, QR 스캔 기기 연결을 한 화면에서 엽니다.</sub>
    </td>
  </tr>
</table>

### 주요 기능

| 영역 | 설명 |
|---|---|
| **멀티 봇 대화방** | 봇마다 역할, 지시문, 승인 수준을 정해 1:1로 대화하거나 여러 봇을 그룹 대화방에 모아 **파이프라인**(순서대로 이어받기), **스탠드업**(차례대로 보고), **코디네이터**(조정자 분배) 방식으로 협업합니다. |
| **기본 팀 파이프라인 5종** | 등록된 봇이 하나도 없어도 프리셋을 고르면 필요한 봇을 자동으로 만들고 대화방을 엽니다. ① `신사업·기능 검증 파이프라인` ② `아이디어 → PRD → 구현 리뷰 파이프라인` ③ `UI/UX 시안 교차 고도화 루프` ④ `고객 피드백 → 우선순위 → 릴리스 기획 회의` ⑤ `런칭 전 최종 점검실 (Go / No-Go)`를 바로 쓸 수 있습니다. |
| **작업 흐름(DAG) 편집기** | 요구사항 정리, 작업 계획, 에이전트 실행, 자동 검증, 코드 리뷰, 완료로 이어지는 프로젝트 작업 흐름을 단계 그래프와 YAML 원문으로 편집합니다. 내장 흐름 확인과 단계별 AI 제공자·모델 지정도 한 창에서 처리합니다. |
| **변경(diff) 검토와 승인** | 대화 옆 보조 패널에서 작업 폴더 트리, 세션·커밋 전 변경(diff), 로컬 웹 미리보기, Git · 터미널을 바로 확인합니다. 파일 수정이나 외부 발송처럼 위험한 작업은 `확인` 화면에서 승인한 뒤에만 실행됩니다. |
| **Tailscale HTTPS 모바일 연결** | 별도 포트 포워딩 없이 Tailscale 보안 연결(`https://*.ts.net`)을 켜고 QR 코드를 발급합니다. 휴대폰 앱으로 스캔하면 Mac의 작업 진행 상황, 봇 대화, 승인 요청을 이동 중에도 확인하고 결정할 수 있습니다. |

자세한 화면별 사용법과 용어 설명은 [기능 가이드 (`docs/FEATURES.md`)](./docs/FEATURES.md)에서 확인할 수 있습니다.

### 설치

> **지원 환경**: 현재 **macOS 14.0 (Sonoma) 이상 · Apple Silicon Mac (M1 이상)**만 지원합니다. Intel Mac은 지원하지 않습니다.

1. [Releases](../../releases)에서 `AgentFlow-<버전>-apple-silicon.dmg` 파일을 내려받습니다.
2. DMG를 열고 `AgentFlow.app`을 `응용 프로그램(Applications)` 폴더로 옮깁니다.
3. 로컬 Ad-hoc 서명 프리뷰 빌드이므로 처음 실행할 때 macOS Gatekeeper 경고가 나올 수 있습니다. 아래 둘 중 한 가지 방법으로 실행을 허용하세요.
   - **시스템 설정 › 개인정보 보호 및 보안 › 확인 없이 열기** 클릭
   - 또는 터미널에서 아래 명령을 한 번 실행한 뒤 앱 열기:
     ```sh
     xattr -dr com.apple.quarantine /Applications/AgentFlow.app
     ```

### SHA-256 무결성 확인

릴리스에 함께 올라온 `.sha256` 파일 또는 릴리스 노트의 해시값으로 내려받은 파일이 손상되지 않았는지 확인합니다.

```sh
shasum -a 256 -c AgentFlow-<버전>-apple-silicon.dmg.sha256
```

`.sha256` 파일 없이 직접 값을 비교하려면 아래 명령을 실행합니다.

```sh
shasum -a 256 AgentFlow-<버전>-apple-silicon.dmg
```

### 업데이트

새 버전의 DMG를 내려받아 `응용 프로그램` 폴더의 `AgentFlow.app`을 덮어쓰면 됩니다. 로컬 작업 기록과 설정(`~/.agentflow`)은 그대로 유지됩니다.

---

## English

**AgentFlow Desk** is a native macOS desktop app for managing coding agent sessions, 1:1 and multi-bot rooms, project workflow DAGs, worktree diffs, approval queues, and mobile pairing in one window.

Built with a CoreText/Metal GPUI client and a bundled standalone Rust server (`af-desk-server`), it runs local SQLite state, HTTP/WS/SSE/MCP, and `af` orchestration directly on your Mac without requiring an external Node.js runtime.

### Highlights

- **Multi-bot rooms**: Run 1:1 bot chats with per-bot instructions and approval tiers, or collaborate in group rooms using **Pipeline** (sequential handoffs), **Standup** (turn-by-turn updates), and **Coordinator** modes.
- **5 built-in team pipelines**: Start right away even with zero existing bots. Selecting any of the 5 presets (`신사업·기능 검증 파이프라인`, `아이디어 → PRD → 구현 리뷰 파이프라인`, `UI/UX 시안 교차 고도화 루프`, `고객 피드백 → 우선순위 → 릴리스 기획 회의`, `런칭 전 최종 점검실 (Go / No-Go)`) automatically provisions missing bots and opens the room in one click.
- **Workflow DAG editor**: Inspect and customize `af` stage graphs in either a visual stage editor or raw YAML, validate transitions before running, and assign different AI providers and models per step.
- **Diffs and approval gates**: Browse workspace files, compare session or uncommitted diffs, preview local dev servers, and run Git/terminal commands beside your chat while keeping risky edits and outbound actions gated behind the approval queue (`확인`).
- **Tailscale HTTPS mobile pairing**: Enable Tailscale Serve (`https://*.ts.net`) from the mobile pairing view, scan the generated QR code from the mobile app, and manage paired devices from the host Mac.

### Installation

> **Requirements**: **Apple Silicon Mac (M1 or later)** running **macOS 14.0 (Sonoma) or later**. Intel Macs are not supported.

1. Download `AgentFlow-<version>-apple-silicon.dmg` from [Releases](../../releases).
2. Open the DMG and drag `AgentFlow.app` into **Applications**.
3. Because preview builds use a local ad-hoc signature (not Apple-notarized), macOS Gatekeeper may warn on first launch:
   - Open **System Settings › Privacy & Security** and click **Open Anyway**, or
   - Run once in Terminal:
     ```sh
     xattr -dr com.apple.quarantine /Applications/AgentFlow.app
     ```

Verify the download checksum before opening:

```sh
shasum -a 256 -c AgentFlow-<version>-apple-silicon.dmg.sha256
```

Or print the hash directly to compare with the release notes:

```sh
shasum -a 256 AgentFlow-<version>-apple-silicon.dmg
```

### License

Dual-licensed under [MIT or Apache-2.0](./LICENSE).
