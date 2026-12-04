<div align="center">
  <img src="./assets/app-icon.svg" width="96" height="96" alt="AgentFlow Desk 앱 아이콘" />
  <h1>AgentFlow Desk</h1>
  <p>코딩 에이전트 세션, 1:1·멀티 봇 협업, 작업 흐름(DAG), 코드 변경(diff) 검토, 모바일 연결을 한 창에서 다루는 macOS 네이티브 앱</p>
  <p>
    <a href="https://github.com/chonamdoo/agentflow/releases/tag/v0.7.11"><img src="https://img.shields.io/github/v/release/chonamdoo/agentflow?include_prereleases&label=Release&color=3B82F6" alt="Release v0.7.11" /></a>
    <img src="https://img.shields.io/badge/macOS-14%2B%20Apple%20Silicon-0B0D12?logo=apple&logoColor=white" alt="macOS 14+ Apple Silicon" />
    <img src="https://img.shields.io/badge/UI-Rust%20GPUI%20(Metal%20%2B%20CoreText)-F5A93C" alt="Rust GPUI Metal CoreText" />
    <img src="https://img.shields.io/badge/Backend-Standalone%20Rust-1F2937" alt="Standalone Rust Backend" />
    <a href="./LICENSE"><img src="https://img.shields.io/badge/License-MIT%20%2F%20Apache--2.0-16A34A" alt="License MIT or Apache-2.0" /></a>
  </p>
  <p>
    <a href="#화면-미리보기">화면 미리보기</a> |
    <a href="#v0711-주요-변경점">v0.7.11 변경점</a> |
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
      <br /><sub><b>1. 홈과 작업 공간 (다크 모드)</b><br />왼쪽 탐색 막대에서 홈, 확인, 작업 흐름, 건강 스튜디오, 프로젝트, 1:1 봇과 그룹 대화를 전환하고 가운데에서 작업을 지시합니다.</sub>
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

## v0.7.11 주요 변경점

- **모든 봇과 그룹 대화에 공통 `딥 드릴` 토글 적용**: 1:1 봇과 그룹 대화 입력창에서 턴 단위로 `딥 드릴`(Pass 1 질문 정제 후 Pass 2 실행)을 켜고 끌 수 있습니다. 일반 봇과 그룹 대화는 기본 OFF, 전용 `딥 드릴` 프리셋과 예약 스케줄은 기본 ON으로 시작합니다. 그룹 대화는 체인당 2-pass를 1회로 제한해 호출 폭증과 이중 재작성을 막고, 스케줄·감시 전용 봇은 그룹 대화 초대 대상에서 차단합니다.
- **빠른 봇 프리셋 18종 확장과 지시문 동기화**: `딥 드릴`, `코딩`, `UI 디자인`, `QA 검증`, `시장조사`, `회귀 테스트 수호`, `코드 단순화 감사`, `기획·의사결정 검증` 등 18종 프리셋을 정비하고, 이미 만들어 둔 봇의 지시문을 최신 템플릿과 동기화할 수 있게 했습니다.
- **전역 스케줄 허브와 자연어 일정 등록**: 데스크톱과 Android·iOS에서 예약 루틴을 한 화면에서 관리합니다. 자연어 일정 입력, 요일 선택기, 루틴별 `딥 드릴` ON/OFF를 지원합니다.
- **로컬·모바일 QA 기기 제어와 종료 보호**: PR 생성 전에도 로컬 웹 브라우저와 Android 에뮬레이터·iOS 시뮬레이터에서 기기 상태 확인, 부팅·종료 보호, 화면 캡처를 실행합니다. 웹 미리보기 모드 전환이 되돌아가는 문제와 원격 PR 접기 토글도 정리했습니다.
- **만료된 OAuth 계정 재로그인 안내**: AI 제공자 인증이 만료되면 설정 화면에서 격리 재로그인 명령을 확인·복사하거나 터미널로 바로 열어 재인증할 수 있습니다.

## 주요 기능

| 영역 | 설명 |
|---|---|
| **1:1 봇과 멀티 봇 그룹 대화방** | 봇마다 역할, 지시문, 기본 AI 모델, 4단계 승인 수준을 정해 1:1로 대화합니다. 여러 봇을 한 방에 모아 **파이프라인**(순서대로 이어받기), **스탠드업**(차례대로 보고), **코디네이터**(조정자 분배) 방식으로 협업할 수 있습니다. |
| **원클릭 기본 팀 파이프라인 5종** | 등록된 봇이 0개여도 프리셋을 고르면 필요한 봇을 자동으로 만들고 대화방을 엽니다. ① `신사업·기능 검증 파이프라인` ② `아이디어 → PRD → 구현 리뷰 파이프라인` ③ `UI/UX 시안 교차 고도화 루프` ④ `고객 피드백 → 우선순위 → 릴리스 기획 회의` ⑤ `런칭 전 최종 점검실 (Go / No-Go)`를 바로 쓸 수 있습니다. |
| **공통 `딥 드릴` 2단계 실행** | 복잡한 요청에서 `딥 드릴`을 켜면 Pass 1(`NoTools`)에서 빠진 전제와 검증 기준을 정리해 프롬프트를 다시 쓰고, Pass 2에서 그 프롬프트로 실행합니다. 그룹 대화에서는 체인당 1회만 정제해 불필요한 중복 호출을 막습니다. |
| **작업 흐름(DAG) 편집기** | 요구사항 정리, 작업 계획, 에이전트 실행, 자동 검증, 코드 리뷰, 완료로 이어지는 프로젝트 작업 흐름을 단계 그래프와 YAML 원문으로 편집합니다. 내장 흐름 확인과 단계별 AI 제공자·모델 지정도 한 창에서 처리합니다. |
| **변경(diff) 검토와 `확인` 승인** | 대화 오른쪽 보조 패널에서 작업 폴더 트리, 세션·커밋 전 코드 변경(diff), 로컬 웹 미리보기, Git·터미널을 바로 확인합니다. 파일 수정이나 메일·메신저 외부 발송처럼 위험한 작업은 `확인` 화면에서 승인한 뒤에만 실행합니다. |
| **로컬·모바일 QA 점검** | 로컬 브라우저와 Android 에뮬레이터·iOS 시뮬레이터에서 화면을 직접 띄워 점검하고 캡처 증거를 남깁니다. iOS 시뮬레이터는 부팅·앱 실행·화면 캡처까지 지원하며 터치 자동 입력은 지원하지 않습니다. QA 통과 결과가 사용자 승인을 대신하지 않습니다. |
| **Tailscale HTTPS 모바일 연결** | 별도 포트 포워딩 없이 Tailscale Serve(`https://*.ts.net`) 보안 연결을 켜고 1회용 QR 코드를 발급합니다. Android·iOS 동반 앱으로 스캔하면 이동 중에도 Mac의 작업 진행 상황, 봇 대화, 예약 스케줄, 승인 요청을 확인하고 결정할 수 있습니다. |

화면별 상세 사용법과 용어 안내는 [기능 가이드 (`docs/FEATURES.md`)](./docs/FEATURES.md)에서 확인할 수 있습니다.

## 3단계 빠른 시작

1. **앱 설치 및 첫 실행**: 아래 [설치와 무결성 확인](#설치와-무결성-확인) 절차에 따라 `AgentFlow-0.7.11-apple-silicon.dmg`를 설치하고 앱을 엽니다.
2. **AI 제공자 연결**: 왼쪽 아래 설정에서 사용하는 AI 제공자 계정을 연결하고, 필요하면 할당량 한도 도달 시 자동 전환(failover) 순서를 지정합니다.
3. **프로젝트 또는 팀 파이프라인 시작**: 기존 로컬 저장소를 프로젝트로 등록해 코딩 세션을 열거나, `그룹 대화 +`에서 기본 팀 파이프라인 5종 중 하나를 선택해 첫 작업을 실행합니다.

## 설치와 무결성 확인

> **지원 환경**: 현재 **macOS 14.0 (Sonoma) 이상, Apple Silicon Mac (M1 이상)**만 지원합니다. Intel Mac은 지원하지 않습니다.

### 1. 다운로드 및 설치

1. [Releases (`v0.7.11`)](https://github.com/chonamdoo/agentflow/releases/tag/v0.7.11)에서 `AgentFlow-0.7.11-apple-silicon.dmg`를 내려받습니다.
2. DMG를 열고 `AgentFlow.app`을 `응용 프로그램(Applications)` 폴더로 옮깁니다.
3. 로컬 Ad-hoc 서명 프리뷰 빌드이므로 처음 실행할 때 macOS Gatekeeper 경고가 나올 수 있습니다. 아래 두 방법 중 하나로 실행을 허용합니다.
   - **시스템 설정 › 개인정보 보호 및 보안 › 확인 없이 열기** 클릭
   - 또는 터미널에서 아래 명령을 한 번 실행한 뒤 앱 열기:
     ```sh
     xattr -dr com.apple.quarantine /Applications/AgentFlow.app
     ```

### 2. SHA-256 무결성 확인

릴리스에 함께 올라온 `.sha256` 파일로 내려받은 DMG가 손상되지 않았는지 확인합니다.

```sh
shasum -a 256 -c AgentFlow-0.7.11-apple-silicon.dmg.sha256
```

`.sha256` 파일 없이 해시값을 직접 비교하려면 아래 명령을 실행합니다.

```sh
shasum -a 256 AgentFlow-0.7.11-apple-silicon.dmg
# 88b9148c7accb7953c7d6ab150b24520a2aa1754622d02aca79efc17007d6b53  AgentFlow-0.7.11-apple-silicon.dmg
```

### 3. 업데이트

새 버전의 DMG를 내려받아 `응용 프로그램` 폴더의 `AgentFlow.app`을 덮어쓰면 됩니다. 로컬 작업 기록과 설정(`~/.agentflow-desk`)은 그대로 유지됩니다.

## 라이선스

[MIT 또는 Apache-2.0](./LICENSE) 듀얼 라이선스로 배포합니다.
