<div align="center">
  <img src="./assets/app-icon.svg" width="96" height="96" alt="AgentFlow Desk 앱 아이콘" />
  <h1>AgentFlow Desk</h1>
  <p>코딩 에이전트 세션, 1:1·멀티 봇 협업, 작업 흐름(DAG), 코드 변경(diff) 검토, 모바일 연결을 한 창에서 다루는 macOS 네이티브 앱</p>
  <p>
    <a href="https://github.com/chonamdoo/agentflow/releases/download/v0.7.12/AgentFlow-0.7.12-apple-silicon.dmg">
      <img src="./assets/download-macos-button.svg" width="264" height="52" alt="Download for macOS" />
    </a>
  </p>
  <p>
    <b><a href="https://github.com/chonamdoo/agentflow/releases/download/v0.7.12/AgentFlow-0.7.12-apple-silicon.dmg">AgentFlow 다운로드 (v0.7.12)</a></b> ·
    <b><a href="https://github.com/chonamdoo/agentflow/releases/tag/v0.7.12">릴리스 노트 →</a></b>
    <br />
    <sub>Apple Developer ID 공증 완료 · macOS 14+ Apple Silicon · 모바일 동반 앱: <a href="#모바일-동반-앱-다크-모드">iOS · Android</a></sub>
  </p>
  <p>
    <a href="https://github.com/chonamdoo/agentflow/releases/tag/v0.7.12"><img src="https://img.shields.io/github/v/release/chonamdoo/agentflow?include_prereleases&label=Release&color=3B82F6" alt="Release v0.7.12" /></a>
    <img src="https://img.shields.io/badge/macOS-14%2B%20Apple%20Silicon-0B0D12?logo=apple&logoColor=white" alt="macOS 14+ Apple Silicon" />
    <img src="https://img.shields.io/badge/UI-Rust%20GPUI%20(Metal%20%2B%20CoreText)-F5A93C" alt="Rust GPUI Metal CoreText" />
    <img src="https://img.shields.io/badge/Backend-Standalone%20Rust-1F2937" alt="Standalone Rust Backend" />
    <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT%20%2F%20Apache--2.0-16A34A" alt="License MIT or Apache-2.0" /></a>
  </p>
  <p>
    <a href="#화면-미리보기">화면 미리보기</a> |
    <a href="#v0712-주요-변경점">v0.7.12 변경점</a> |
    <a href="#주요-기능">주요 기능</a> |
    <a href="#3단계-빠른-시작">빠른 시작</a> |
    <a href="#설치와-무결성-확인">설치</a> |
    <a href="./docs/FEATURES.md">기능 가이드</a>
  </p>
</div>

---

**AgentFlow Desk**는 프로젝트 코딩 세션, 1:1 봇과 그룹 대화방, 작업 흐름(DAG) 편집기, 코드 변경(diff) 검토, 승인 대기열을 한 창에서 관리하는 macOS 데스크톱 앱입니다.

Metal과 CoreText 기반 Rust GPUI 화면에 단독 Rust 백엔드(`af-desk-server`)를 함께 묶었습니다. Node.js나 별도 서버를 설치하지 않아도 앱을 열면 로컬 SQLite 작업 기록과 실행 서버가 바로 동작합니다. 파일 수정이나 외부 발송처럼 되돌리기 어려운 작업은 `확인` 화면에서 사용자가 승인한 뒤에만 실행합니다.

## 화면 미리보기

### 데스크톱 (다크 모드)

<table>
  <tr>
    <td align="center">
      <img src="./assets/screenshots/01-desktop-home.jpg" alt="다크 모드 데스크톱 홈과 프로젝트 작업 공간" />
      <br /><sub><b>1. 홈과 작업 공간 (다크 모드)</b><br />왼쪽 탐색 막대에서 홈, 확인, 작업 흐름, 운영 점검, 프로젝트, 1:1 봇과 그룹 대화를 전환하고 가운데에서 작업을 지시합니다.</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./assets/screenshots/02-desktop-group-rooms.jpg" alt="다크 모드 멀티 봇 그룹 대화와 체인 보안 원장" />
      <br /><sub><b>2. 멀티 봇 그룹 대화와 보안 원장 (다크 모드)</b><br />여러 봇이 이어받아 협업하는 그룹 대화 상태, 6대 무한 반복 방지 조건, 체인 보안 원장을 한 화면에서 확인합니다.</sub>
    </td>
  </tr>
  <tr>
    <td align="center">
      <img src="./assets/screenshots/03-desktop-workflow-dag.jpg" alt="다크 모드 딥 드릴 1:1 봇과 승인 · 예약 제어" />
      <br /><sub><b>3. 딥 드릴 1:1 봇과 승인 · 예약 제어 (다크 모드)</b><br />Pass 1 질문 정제 후 Pass 2 검증으로 답하는 딥 드릴 대화, 확인 기준 전환, 예약 스케줄 확인을 바로 조작합니다.</sub>
    </td>
  </tr>
</table>

### 모바일 동반 앱 (다크 모드)

<table align="center">
  <tr>
    <td align="center" width="320">
      <img src="./assets/screenshots/04-mobile-home.jpg" width="280" alt="다크 모드 모바일 앱 홈 화면" />
      <br /><sub><b>4. 모바일 홈 (다크 모드)</b><br />연결된 Mac의 작업 입력, 확인, 프로젝트, 봇 탭을 Android·iOS 네이티브 앱에서 빠르게 오갑니다.</sub>
    </td>
    <td align="center" width="320">
      <img src="./assets/screenshots/05-mobile-quick-nav.jpg" width="280" alt="다크 모드 모바일 빠른 이동과 QR 기기 연결" />
      <br /><sub><b>5. 모바일 빠른 이동과 QR 기기 연결 (다크 모드)</b><br />프로젝트, 모바일 QA, 알림, 전체 봇 멈춤, 설정, QR 스캔 기기 연결을 한 화면에서 엽니다.</sub>
    </td>
  </tr>
</table>

## v0.7.12 주요 변경점

- **`운영 점검` 화면과 3개 탭 정비**: 기존 전문 용어 위주의 표현을 `운영 점검`과 3개 탭(`봇·스킬 상태`, `문제 재현`, `스킬 자동 개선`)으로 고쳐 macOS GPUI, Android, iOS에 일관되게 반영했습니다.
- **전 화면 GPUI 레이아웃 실측 검증**: 5개 창 크기(`900×640`~`1440×900`)와 다크·라이트 테마에서 `운영 점검`, `에이전트 구성`, `할 일` 체크리스트 바, 설정·연결·그룹 대화 화면을 실측해 세로 글자 깨짐과 헤더 겹침을 없앴습니다(실측 위반 0건).
- **오토 컴팩션 내성 `할 일` 원장과 3프로바이더 Todo MCP 자동 주입**: SQLite 기반 세션별 `할 일` 원장(`session_work_items`)과 GPUI 체크리스트 바를 추가했습니다. 수동 `/compact`나 CLI 오토 컴팩션 뒤에도 미완료 작업과 원문 제약을 복원하며, Claude·Codex·Antigravity 세션 턴에 세션 범위 MCP(`afdesk_work_items`)를 자동 연결합니다. 완료 확정(`verified_done`)은 검증 근거(`evidence_ref`)와 사용자 경로에서만 허용합니다.
- **`INSTRUCTIONS.md` 기본 스타터 단순화와 읽기 전용 코딩·리뷰 내장 스킬**: 기본 `INSTRUCTIONS.md`를 짧고 쉬운 시작용(ELI5·ASD-STE100 스타일)으로 바꾸고, 상세 코딩·리뷰 원칙은 읽기 전용 필수 번들 스킬로 분리했습니다.
- **4플랫폼 UI 디자인 번들 스킬 추가**: macOS GPUI, 웹, Android, iOS 화면 설계 기준을 담은 `multi-platform-ui-design` 번들 스킬을 추가하고 UI 디자인 봇 프리셋에 연결했습니다.
- **모노레포 하위 `cwd` 스킬 스캔 분리와 Claude 리뷰 전환 56% 경량화**: 프로젝트 지침 루트와 작업 경로(`cwd`) 스킬 스캔을 분리해 모노레포 하위 작업에 다른 플랫폼 스킬이 섞이는 문제를 없앴습니다. Claude 시스템 프롬프트의 중복 스킬 주입을 제거해 리뷰 전환 시 호스트 주입 크기를 `55,234 B`에서 약 `24 KiB`로 56% 줄였고, `에이전트 구성` 화면에 외부 MCP 격리 정책과 기본 프로필 CLI 동기화 중복 안내 배너를 추가했습니다.
- **Android 동반 앱 `v0.7.12 (25)` Firebase 배포**: Android 네이티브 앱도 `v0.7.12` (`versionCode 25`)로 버전을 맞춰 Firebase App Distribution에 배포했습니다.

## 주요 기능

| 영역 | 설명 |
|---|---|
| **`운영 점검` (봇·스킬 관리)** | `봇·스킬 상태`, `문제 재현`, `스킬 자동 개선` 3개 탭에서 봇별 실행 건강 지표, 장애 재현 절차 실행, 스킬 자동 개선 시험 기록을 한 화면에서 점검합니다. |
| **오토 컴팩션 내성 `할 일` 원장과 `에이전트 구성`** | 세션별 `할 일` 체크리스트를 SQLite에 저장해 대화가 압축되어도 미완료 항목과 원문 제약을 유지합니다. `에이전트 구성` 화면에서 `메모리·파일`, `MCP 서버`, `적용된 설정`을 조회하고 외부 MCP 격리 정책과 기본 프로필 동기화 안내를 확인합니다. |
| **1:1 봇과 멀티 봇 그룹 대화방** | 봇마다 역할, 지시문, 기본 AI 모델, 4단계 승인 수준을 정해 1:1로 대화합니다. 여러 봇을 한 방에 모아 **파이프라인**(순서대로 이어받기), **스탠드업**(차례대로 보고), **코디네이터**(조정자 분배) 방식으로 협업할 수 있습니다. |
| **원클릭 기본 팀 파이프라인 5종** | 등록된 봇이 0개여도 프리셋을 고르면 필요한 봇을 자동으로 만들고 대화방을 엽니다. ① `신사업·기능 검증 파이프라인` ② `아이디어 → PRD → 구현 리뷰 파이프라인` ③ `UI/UX 시안 교차 고도화 루프` ④ `고객 피드백 → 우선순위 → 릴리스 기획 회의` ⑤ `런칭 전 최종 점검실 (Go / No-Go)`를 바로 쓸 수 있습니다. |
| **공통 `딥 드릴` 2단계 실행** | 복잡한 요청에서 `딥 드릴`을 켜면 Pass 1(`NoTools`)에서 빠진 전제와 검증 기준을 정리해 프롬프트를 다시 쓰고, Pass 2에서 그 프롬프트로 실행합니다. 그룹 대화에서는 체인당 1회만 정제해 불필요한 중복 호출을 막습니다. |
| **작업 흐름(DAG) 편집기** | 요구사항 정리, 작업 계획, 에이전트 실행, 자동 검증, 코드 리뷰, 완료로 이어지는 프로젝트 작업 흐름을 단계 그래프와 YAML 원문으로 편집합니다. 내장 흐름 확인과 단계별 AI 제공자·모델 지정도 한 창에서 처리합니다. |
| **변경(diff) 검토와 `확인` 승인** | 대화 오른쪽 보조 패널에서 작업 폴더 트리, 세션·커밋 전 코드 변경(diff), 로컬 웹 미리보기, Git·터미널을 바로 확인합니다. 파일 수정이나 메일·메신저 외부 발송처럼 위험한 작업은 `확인` 화면에서 승인한 뒤에만 실행합니다. |
| **로컬·모바일 QA 점검** | 로컬 브라우저와 Android 에뮬레이터·iOS 시뮬레이터에서 화면을 직접 띄워 점검하고 캡처 증거를 남깁니다. iOS 시뮬레이터는 부팅·앱 실행·화면 캡처까지 지원하며 터치 자동 입력은 지원하지 않습니다. QA 통과 결과가 사용자 승인을 대신하지 않습니다. |
| **Tailscale HTTPS 모바일 연결** | 별도 포트 포워딩 없이 Tailscale Serve(`https://*.ts.net`) 보안 연결을 켜고 1회용 QR 코드를 발급합니다. Android·iOS 동반 앱으로 스캔하면 이동 중에도 Mac의 작업 진행 상황, 봇 대화, 예약 스케줄, 승인 요청을 확인하고 결정할 수 있습니다. |

화면별 상세 사용법과 용어 안내는 [기능 가이드 (`docs/FEATURES.md`)](./docs/FEATURES.md)에서 확인할 수 있습니다.

## 3단계 빠른 시작

1. **앱 설치 및 첫 실행**: 아래 [설치와 무결성 확인](#설치와-무결성-확인) 절차에 따라 `AgentFlow-0.7.12-apple-silicon.dmg`를 설치하고 앱을 엽니다.
2. **AI 제공자 연결**: 왼쪽 아래 설정에서 사용하는 AI 제공자 계정을 연결하고, 필요하면 할당량 한도 도달 시 자동 전환(failover) 순서를 지정합니다.
3. **프로젝트 또는 팀 파이프라인 시작**: 기존 로컬 저장소를 프로젝트로 등록해 코딩 세션을 열거나, `그룹 대화 +`에서 기본 팀 파이프라인 5종 중 하나를 선택해 첫 작업을 실행합니다.

## 설치와 무결성 확인

> **지원 환경**: 현재 **macOS 14.0 (Sonoma) 이상, Apple Silicon Mac (M1 이상)**만 지원합니다. Intel Mac은 지원하지 않습니다.

### 1. 다운로드 및 설치

1. [Releases (`v0.7.12`)](https://github.com/chonamdoo/agentflow/releases/tag/v0.7.12)에서 `AgentFlow-0.7.12-apple-silicon.dmg`를 내려받습니다.
2. DMG를 열고 `AgentFlow.app`을 `응용 프로그램(Applications)` 폴더로 옮깁니다.
3. Apple Developer ID 서명과 공증(Notarization)을 완료한 빌드이므로 별도 터미널 우회 명령 없이 `AgentFlow.app`을 바로 실행할 수 있습니다.

### 2. SHA-256 무결성 확인

릴리스에 함께 올라온 `.sha256` 파일로 내려받은 DMG가 손상되지 않았는지 확인합니다.

```sh
shasum -a 256 -c AgentFlow-0.7.12-apple-silicon.dmg.sha256
```

`.sha256` 파일 없이 해시값을 직접 비교하려면 아래 명령을 실행합니다.

```sh
shasum -a 256 AgentFlow-0.7.12-apple-silicon.dmg
# 8addcbd90979d1db8e4b6b2aadcf023f2e0e91b9b6ccf115f302bf7d63821a92  AgentFlow-0.7.12-apple-silicon.dmg
```

### 3. 업데이트

새 버전의 DMG를 내려받아 `응용 프로그램` 폴더의 `AgentFlow.app`을 덮어쓰면 됩니다. 로컬 작업 기록과 설정(`~/.agentflow-desk`)은 그대로 유지됩니다.

## 라이선스

[MIT 또는 Apache-2.0](./LICENSE) 듀얼 라이선스로 배포합니다.
