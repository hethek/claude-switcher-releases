<p align="center">
  <img src="assets/icon.png" width="76" alt="ClaudeSwitcher 아이콘">
</p>

<h1 align="center">ClaudeSwitcher</h1>

<p align="center">한 계정이 한도에 걸려도 같은 Claude Code 대화를 이어가는 Windows 앱</p>

<p align="center">
  <a href="https://github.com/hethek/claude-switcher-releases/releases/latest"><img alt="최신 버전" src="https://img.shields.io/github/v/release/hethek/claude-switcher-releases?style=flat-square&amp;color=d97757&amp;label=release"></a>
  <img alt="Windows 10 / 11 · x64" src="https://img.shields.io/badge/Windows-10%20%2F%2011%20%C2%B7%20x64-555555?style=flat-square">
  <img alt="Electron · Claude Agent SDK" src="https://img.shields.io/badge/Electron-Claude%20Agent%20SDK-555555?style=flat-square">
</p>

<p align="center">
  <b><a href="https://github.com/hethek/claude-switcher-releases/releases/latest">Windows 최신 버전 다운로드 ↗</a></b>
  &nbsp; · &nbsp;
  <a href="https://github.com/hethek/claude-switcher-releases/releases">버전별 변경 내용</a>
  &nbsp; · &nbsp;
  <a href="#시작하기">설치 안내</a>
  &nbsp; · &nbsp;
  <a href="#리셋-예약">리셋 예약</a>
  &nbsp; · &nbsp;
  <a href="#휴대폰-원격-접속">휴대폰 접속</a>
</p>

## 여러 계정을 하나의 작업 흐름으로

자동 전환이 켜져 있으면 한도에 도달했을 때 세션에서 허용한 계정 중 사용할 수 있는 계정으로 전환합니다. 이어갈 수 있는 계정이 없으면 초기화를 기다린 뒤 작업을 재개할 수 있습니다.

![샘플 계정 A에서 한도에 도달한 뒤 B로 전환하여 같은 대화에서 결제 테스트를 마친 화면](assets/account-switch.png)

<sub>샘플 대화에서 계정 A의 한도에 도달한 뒤 계정 B로 전환해, 같은 세션에서 결제 테스트를 마쳤습니다.</sub>

| 계정과 사용량 | 대화와 작업 | 여러 세션 관리 |
| :--- | :--- | :--- |
| 계정별 로그인과 사용량 확인 | 파일·이미지 첨부와 Markdown 응답 | 폴더별 세션과 검색·고정·보관 |
| 세션별 자동 이어가기 계정 지정 | 모델·생각 수준·권한 선택 | 다른 세션에서도 계속되는 작업 |
| 한도 초기화 후 자동 이어가기 | 변경 파일·diff·터미널·파일 보기 | 승인·질문·진행 상태를 모은 현황판 |

## 자동 이어가기 계정을 세션마다 선택

입력창 오른쪽 아래의 현재 계정 이름을 누르고 **이 세션의 자동 이어가기 계정**을 확인하세요. 한도에 걸리기 전에도 지정할 수 있습니다.

| 선택 | 한도에 도달하면 |
| :--- | :--- |
| **자동 선택** · 새 세션 기본값 | 로그인된 계정 중 사용 가능한 다음 계정으로 이어갑니다. |
| **계정 하나 체크** | 지정한 계정으로 이어갑니다. 그 계정을 쓸 수 없으면 초기화를 기다리거나 멈춥니다. |
| **계정 여러 개 체크** | 체크한 계정에서만 이어갑니다. A와 B를 체크하면 C에 여유가 있어도 C로 전환하지 않습니다. |

<img src="assets/session-continue-accounts.png" width="416" alt="자동 이어가기 계정 메뉴에서 샘플 계정 A와 B를 선택하고 C를 제외한 화면">

이미 한도에 걸린 계정에서 직접 메시지를 보내도 지정한 범위 안에서만 자동으로 전환합니다. 이어갈 수 있는 계정이 없으면 **설정 → 자동 전환 → 한도 초기화 후 자동 이어가기**가 켜져 있을 때 대기합니다. 초기화 시각 이후 실제 사용량을 확인하고 같은 세션에서 이어갑니다. 대기하려면 앱과 PC가 켜져 있어야 합니다. 전체 계정을 다시 허용하려면 **자동 선택**을 누르세요.

## 익숙한 채팅 화면, 필요한 작업 도구

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/chat-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="assets/chat-light.png">
  <img src="assets/chat-dark.png" alt="ClaudeSwitcher 대화 화면: 세션 사이드바, Markdown 응답, 명령 승인 카드, 입력창" width="1280">
</picture>

<sub>앱에서 캡처한 샘플 화면입니다. 개인정보와 실제 계정 사용량을 포함하지 않습니다. 밝은·어두운 화면 모드를 지원합니다.</sub>

### 전체 작업 현황

사이드바의 **전체 작업 현황**을 열면 승인이나 답변이 필요한 세션과 각 세션에서 진행 중인 작업을 한곳에서 확인할 수 있습니다. 앱이 받은 상태를 표시하므로 별도의 모델 호출이 필요 없습니다.

<details>
<summary><b>전체 작업 현황 화면 보기</b></summary>

![승인 대기·질문·오류·진행 중인 작업을 모아 보는 전체 작업 현황](assets/dashboard.png)

</details>

### superpowers 작업 보드

상단의 **보드** 버튼을 누르면 [superpowers](https://github.com/obra/superpowers) 작업의 진행 상황이 작업 패널에 열립니다. 현재 세션의 프로젝트가 자동으로 선택되며, 별도 서버나 모델 호출이 필요 없습니다.

- 브레인스토밍·계획·구현·검수·마무리 중 어느 단계인지 표시합니다.
- 작업을 대기·구현 중·검수 중·수정 중·완료 카드로 나눠 보여줍니다. 카드에는 구현·검수 모델과 수정 횟수, 걸린 시간이 표시됩니다. 창이 좁으면 칸을 세로로 쌓습니다.
- 카드를 누르면 장부 기록과 일한 에이전트, 관련 파일을 볼 수 있습니다.
- superpowers를 사용한 프로젝트나 세션에서만 버튼이 보입니다.
- 휴대폰에서도 대화 상단의 **보드** 버튼으로 같은 카드를 볼 수 있습니다. PC 파일 링크는 표시하지 않습니다.

보드 기록은 연결된 세션이 모두 지워질 때 함께 지워집니다. 앱이 꺼져 있는 동안 진행한 작업은 **기록 없음**으로 표시될 수 있습니다.

### 백그라운드 작업

Claude가 백그라운드로 실행한 명령은 작업 패널의 **백그라운드 작업** 탭에 모입니다. 명령을 누르면 출력이 실행되는 동안 이어서 보이고, ■로 그 작업만 멈출 수 있습니다. 작업이 실행 중이면 앱을 닫기 전에 확인합니다.

## 시작하기

1. **[최신 릴리스](https://github.com/hethek/claude-switcher-releases/releases/latest)**에서 `ClaudeSwitcher-Setup-버전.exe`를 내려받아 실행합니다.
2. 설치 위치를 고르고 설치합니다. 기본 위치는 `%LOCALAPPDATA%\Programs\ClaudeSwitcher`입니다.
3. **Claude Code**를 준비합니다. 이미 설치되어 있으면 사용하고, 없으면 앱 첫 실행 안내에서 설치할 수 있습니다.
4. 사용할 Claude 계정에 각각 로그인하고, 작업 폴더를 선택해 대화를 시작합니다.

> Windows 10/11 **x64**용입니다. Claude 계정과 Claude Code 사용 권한이 필요하며, 각 계정의 사용량 한도가 적용됩니다.

## 리셋 예약

**설정 → 리셋 예약 → 예약 추가**에서 원하는 목표 시각과 반복 요일을 고릅니다. 여러 개를 등록하고, 각각 수정·일시 중지·삭제할 수 있습니다. 준비는 목표 시각 5시간 전에 시작합니다. 서울 기준으로 평일 14:00 목표는 당일 09:00에, 토요일 02:00 목표는 금요일 21:00에 준비합니다.

준비 시각에는 사용량을 먼저 확인하고 새 5시간 구간을 시작할 수 있는 계정에 짧은 요청을 보냅니다. **예약 대상 계정**에서 포함할 계정과 다음 준비 시각을 확인할 수 있습니다. 앱과 PC가 켜져 있어야 실행되며, 놓친 예약은 보충 실행하지 않습니다. 기존 오후 7시 옵션은 **19:01 목표**로 옮겨 **14:01 준비**를 유지합니다.

![평일 14시와 토요일 02시 목표를 등록한 리셋 예약 목록. 샘플 계정 A의 다음 준비는 09시이며 B는 제외된 화면](assets/reset-schedule.png)

## 휴대폰 원격 접속

4.0.0부터 Tailscale에 연결된 휴대폰 브라우저에서 PC의 ClaudeSwitcher를 사용할 수 있습니다. 원격으로 작업하는 동안 PC와 앱이 켜져 있어야 합니다.

1. PC와 휴대폰을 Tailscale에 연결합니다.
2. PC 앱의 **설정 → 휴대폰 접속**에서 Tailscale 정보를 가져오고 원격 접속을 켭니다. 화면에 표시된 Tailscale Serve 명령을 PC에서 실행합니다.
3. **QR·링크 발급**을 누르고 휴대폰의 일반 브라우저에서 한 번 등록합니다. 이후 같은 브라우저에서 PC 앱의 **접속 주소 복사**로 얻은 주소를 열면 됩니다.

| 위치 | 할 수 있는 작업 |
| --- | --- |
| **세션 목록** | 프로젝트별 세션 검색·접기, 프로젝트 옆 **+**로 해당 폴더에서 새 세션 시작 |
| **대화 상단 ⋯** | 계정·모델·권한 변경, 고정·보관·삭제, **자동 이어가기**에서 이어갈 계정과 주간 한도 옵션 설정 |
| **대화 상단 보드** | superpowers 작업의 단계와 상태별 카드 확인 |
| **입력창과 대화** | 파일·이미지 첨부, 컨텍스트 확인, 진행 중·확인 대기 구분, 질문·계획·권한 요청 답변, 대화·파일 되감기 |
| **계정·사용량** | 전체 계정의 5시간·주간 사용량과 초기화 시각 확인, 계정 추가·로그인, 초기화권 확인·사용 |

4.0.1에서는 키보드가 열린 상태에 맞춰 입력줄 위치를 조정합니다. 새 세션을 시작할 때 이어갈 계정도 미리 지정할 수 있습니다.

## 사용량 초기화권과 모델 안내

- **초기화권**은 계정 사용량 화면에서 확인합니다. 사용할 수 있는 초기화권이 있으면 계정과 초기화 범위를 확인한 뒤 직접 사용을 확정합니다. 자동 이어가기는 초기화권을 소모하지 않습니다.
- **모델별 혜택**은 모델 메뉴와 입력창 위에 표시됩니다. 혜택과 안내 문구는 서버 응답에 따라 달라집니다.

두 기능은 비공개 계정 API를 사용하므로 서버가 변경되면 조회나 사용이 제한될 수 있습니다.

## 앱 업데이트와 기록 보관

새 버전이 있으면 상단 ⚙ 버튼에 표시됩니다. **설정 → 업데이트**에서 변경 내용을 확인하고 설치할 수 있습니다.

설정은 `%APPDATA%\claude-switcher`에, 계정별 로그인 정보와 기록은 사용자 폴더의 `.claude-A`, `.claude-B` 등에 보관합니다. 이 데이터는 앱을 제거하거나 다시 설치해도 남습니다. 새 PC에서는 계정마다 다시 로그인합니다.

## 자주 쓰는 조작

| 조작 | 동작 |
| :--- | :--- |
| `Enter` / `Shift+Enter` | 메시지 보내기 / 줄바꿈 |
| 응답 중 `Enter` / `Ctrl+Enter` | 다음 단계에서 읽도록 전달 / 턴 종료 후 보내기 |
| `Esc` | 진행 중인 응답 중지 또는 자동 이어가기 대기 취소 |
| `Ctrl+V` / 드래그 앤 드롭 | 이미지 붙여넣기 / 파일 첨부 |
| `Alt+←` / `Alt+→` | 열어 본 세션 뒤로 / 앞으로 |
| `Ctrl+Shift+S` | 세션 상세 패널 |
| 입력창의 `/` | 명령·스킬 목록 |

---

<p align="center">
  <sub>ClaudeSwitcher는 Anthropic의 공식 제품이 아닌 독립 프로젝트입니다.</sub><br>
  <a href="https://github.com/hethek/claude-switcher-releases/releases/latest">다운로드</a> ·
  <a href="https://github.com/hethek/claude-switcher-releases/releases">릴리스 기록</a>
</p>
