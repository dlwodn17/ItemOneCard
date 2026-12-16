# LAST ONE (아이템 원카드)

> 오픈소스소프트웨어실습 9조 팀 프로젝트 · [라이브 서비스 바로가기 (Render)](https://itemonecardpractice.onrender.com/)

별도의 프로그램 설치 없이 웹 브라우저에서 여러 사용자가 함께 플레이할 수 있는 실시간 멀티플레이어 온라인 카드 게임입니다. 기본 원카드 규칙에 8종의 아이템 카드와 8종의 히든 승리 조건을 결합해 매 판마다 새로운 변수와 전략적 선택을 즐길 수 있도록 구성했습니다.

---

## 1. 주요 기능

* **공개 방 및 커스텀 방 운영** — 로비에서 공개 방 목록을 8개씩 나누어 조회하고 입장하거나, 빠른 입장으로 빈 방에 바로 참여할 수 있습니다. 커스텀 방 생성 시 6자리 초대 코드가 발급되며, 코드 복사 및 입력 입장을 지원합니다.
* **커스텀 규칙 설정** — 커스텀 방 방장은 대기실에서 턴 제한 시간(5~60초, 기본 15초), 시작 손패 수(5~10장, 기본 7장), 파산 기준(10~30장, 기본 15장), 히든 룰 사용 여부를 설정할 수 있습니다.
* **최대 6인 참가 및 관전 모드** — 방당 최대 4명의 플레이어와 최대 2명의 관전자가 함께할 수 있습니다. 게임 중 퇴장 시 해당 인원은 탈락 처리되고 다음 생존자에게 턴이 넘어가며, 방장 퇴장 시 남은 인원에게 방장 권한이 위임됩니다. 게임이 끝나면 관전자가 빈 플레이어 자리로 자동 승격됩니다.
* **비공개 정보 보호** — 공용 테이블 상태(`gameStateUpdate`)와 개인 손패(`myHandUpdate`), 개인 히든 룰(`myHiddenRule`)을 분리 전송하여 다른 플레이어나 관전자에게 손패와 비밀 조건이 노출되지 않도록 합니다.
* **실시간 채팅** — 로비 채팅과 방 채팅을 분리 제공하며, 로비 접속자가 입장하지 않은 방 채팅에 접근할 수 없습니다. 방 채팅은 대기실에서 인게임으로 전환될 때 내용이 유지됩니다. 
* **이모티콘·닉네임·BGM** — 인게임에서는 6종 이모티콘 말풍선 제공, 연필 아이콘을 눌러 바로 닉네임 변경, Web Audio API 기반 로비·대기실·인게임마다 각각의 전용 BGM 및 음소거 토글을 지원합니다.

---

## 2. 게임 규칙

### 기본 진행 및 특수 카드

* 일반 카드 52장, 조커 2장(흑백/컬러), 아이템 카드 16장(8종 × 2장)으로 구성된 70장 덱으로 진행되며, 각 플레이어는 지정된 장수(기본 7장)의 카드를 나눠 갖고 바닥 카드와 같은 문양 또는 같은 숫자의 카드를 내거나 덱에서 1장을 뽑습니다.
* 덱이 떨어지면 바닥 맨 위 카드를 남긴 채 버린 카드를 섞어 덱으로 다시 만듭니다. 제한 시간 내에 행동하지 않으면 공격 스택(있을 경우) 또는 1장 강제 드로우 후 턴이 넘어갑니다.

| 카드 | 효과 및 대응 규칙 |
| :--- | :--- |
| 2 | 공격 스택 +2 누적 (2, 3·A, 조커로 대응 가능) |
| A (1) | 공격 스택 +3 누적 (A, 조커로 대응 가능) |
| 흑조커 / 컬조커 | 각각 +5 / +7 공격 누적 (흑조커는 컬조커로만 대응 가능) |
| 3 | 누적된 공격 스택을 0으로 방어(초기화) |
| 7 | 다음 플레이어가 이어 낼 문양(♠, ♥, ♦, ♣) 지정 |
| J (11) | 다음 차례 건너뛰기 |
| Q (12) | 게임 진행 방향 반전(시계 ↔ 반시계) |
| K (13) | 자신의 차례 유지(한 번 더 진행) |

### 아이템 카드 (각 2장, 총 16장)

| 카드명 (코드) | 효과 설명 |
| :--- | :--- |
| 빨리감기 (`fast_forward`) | 현재 턴 제한 시간을 5초로 줄입니다. |
| 반사 (`reflect`) | 누적 공격 방어/대응 시 역방향으로 턴을 넘기며 반격을 되돌립니다. |
| 긴급탈출 (`emergency_escape`) | 내 손패 절반(내림)을 무작위로 골라 덱 맨 아래에 넣습니다. |
| 스왑 (`swap`) | 생존한 다른 플레이어 1명을 골라 손패 전체를 맞바꿉니다. |
| 자리바꾸기 (`shuffle_seats`) | 플레이어 좌석 순서를 무작위로 섞고 현재 턴 위치를 갱신합니다. |
| 시한폭탄 (`time_bomb`) | 3~7턴 카운트다운 폭탄을 설치하며, 0이 되는 턴의 플레이어가 카드 7장을 뽑습니다. |
| 천사카드 (`angel`) | 누적 공격 스택을 0으로 초기화하며, 반사를 포함한 모든 공격을 방어할 수 있습니다. |
| 전체셔플 (`global_shuffle`) | 덱과 모든 플레이어 손패를 합쳐 섞은 뒤 각자의 기존 손패 장수만큼 다시 분배합니다. |

### 원카드 승패 조건, 커스텀 룰 및 파산

* 손패가 1장이 될 때 `원카드!`를 외쳐 방어할 수 있으며, 외치기 전에 다른 플레이어가 먼저 누르면 미선언자가 벌칙으로 1장을 뽑습니다.
* 손패를 모두 비우거나 최후 생존자가 되면 승리하며, 손패가 파산 기준(기본 15장) 이상이 되면 탈락합니다.
* 커스텀 방을 생성 시 규칙변경으로 히든 룰 설정, 파산 기준 설정, 타이머 기준 설정, 시작 손패 설정을 기호에 맞게 활용할 수 있습니다
* 히든 룰 활성화 시 게임 시작 전 각 플레이어에게 중복 없이 비밀 승리 조건이 1개씩 배정되며, 기본 승리 조건보다 우선 판정됩니다.

| 히든 룰 | 즉시 승리 조건 |
| :--- | :--- |
| 엑조디아 | 흑백 조커, 컬러 조커, 스페이드 A·K·Q 5장을 동시에 보유 |
| 포카드 수집가 | 4가지 문양(♠, ◆, ♥, ♣)이 모두 모인 동일한 숫자 카드 4장 보유 |
| 침묵의 턴 | 카드를 내지 않고 덱에서 1장을 뽑아 턴을 넘기는 행동을 연속 4턴 성공 |
| 대반격의 서막 | 누적 공격 페널티가 8장 이상 쌓인 상황에서 막거나 넘김 |
| 완벽한 저격 | 내가 낸 공격이나 드로우 유도로 상대 손패가 정확히 13장이 됨 |
| 평화주의자 | 연속 7턴 동안 공격 카드(A, 2, 조커)를 내지 않음 |
| 예언가 | 게임 시작 시 지목한 플레이어가 가장 먼저 원카드를 외침 |
| 스트레이트 | 문양 무관하게 연속된 숫자 5장 이상 보유 (`A-2-3-4-5`, `10-J-Q-K-A` 인정) |

---

## 3. 모듈별 구조 및 역할

저희 ItemOneCard는 게임 엔진, 소켓 서버, 클라이언트로 3가지의 계층으로 구성됩니다.
게임 규칙과 승패·히든 룰 판정은 엔진이 전담하고, 방·초대 코드·턴 타이머와 실시간 이벤트 중계는 서버가 맡으며, 사용자 입력과 테이블·손패·채팅·BGM 표현은 클라이언트가 담당하도록 분리해 각 모듈의 역할을 명확히 하고 유지보수하기 쉽게 설계했습니다.

| 모듈 | 역할 |
| :--- | :--- |
| `back.js` | `OneCardGame`과 `HIDDEN_RULES_POOL`을 통해 일반·조커·아이템 카드 덱을 생성 및 셔플하고, 카드 제출·방어 조건 검증, 공격 스택(A·2·조커), 3·7·J·Q·K 특수 효과, 8종 아이템(`fast_forward`, `reflect`, `emergency_escape`, `swap`, `shuffle_seats`, `time_bomb`, `angel`, `global_shuffle`) 효과를 처리합니다. 원카드 선언·저지, 시간 초과 드로우, 8종 히든 룰(즉시·트리거·종료 시점 판정), 파산·승패 판정과 함께 `getPublicState()`, `getPlayerHand()`, `getPlayerHiddenRule()`로 공용 및 개인 데이터를 구성합니다. |
| `server.js` | Express 정적·페이지 라우팅과 Socket.IO 연결을 처리하고, `rooms`·`lobbyUsers` 메모리 데이터로 로비 접속자, 공개/커스텀 방, 6자리 초대 코드, 커스텀 규칙(`turnTimeLimit`, `startingHandCount`, `bankruptcyLimit`, `enableHiddenRules`)을 관리합니다. 게임 시작·카드 제출·드로우·원카드·히든 룰 타겟·채팅·이모티콘·닉네임·퇴장 이벤트를 받아 `OneCardGame` 메서드와 연결하며, 턴별 `turnTimer` 만료 시 `handleTimeOut()`을 호출합니다. 상태 갱신 시 `broadcastGameState()`로 공용 상태는 `gameStateUpdate`, 개인 손패와 히든 룰은 각 소켓의 `myHandUpdate`·`myHiddenRule`로 분리 송신하고, 종료 시 `handleGameEnd()`로 퇴장 슬롯 정리, 관전자 승격, P1~P4 재부여 및 결과/채팅 로그를 브로드캐스트합니다. |
| `practice.html` | 로비, 대기실, 4인 테이블 인게임 화면과 방 생성·커스텀 입장·규칙 변경·문양 선택·스왑 대상 선택·히든 룰·결과·원카드 알림 다이얼로그를 단일 화면 구조로 제공합니다. 수신한 `gameStateUpdate`·`myHandUpdate`·`myHiddenRule`을 바탕으로 내 `socketId` 기준 상대 좌석(south·east·north·west) 오프셋 매핑, 제출 가능 카드 판정(`canPlay`), 카드 이동 애니메이션, 턴 카운트다운, 로비/방 채팅 유지, 이모티콘 말풍선, 닉네임 변경 및 `BgmPlayer`를 제어합니다. |

### 데이터 처리 흐름

데이터는 `practice.html` (사용자 입력 및 소켓 이벤트 송신) → `server.js` (방·규칙·타이머 검증 및 엔진 호출) → `back.js` (게임 상태 갱신 및 승패/히든 룰 판정) → `server.js` (공용·개인 데이터 분리 브로드캐스트) → `practice.html` (테이블·손패·UI 상태 반영) 순서로 전달됩니다.

---

## 4. 클래스 및 내부 구현 상세

* **메모리 상태 모델 (`server.js`)** — 외부 DB 대신 `rooms` 객체(방 ID별 `hostId`, `players`, `spectators`, `isPlaying`, `isPrivate`, `inviteCode`, `customRules`, `game`, `turnTimer` 보관)와 `lobbyUsers` 배열로 접속자·방 상태를 보관합니다. 게임 중 퇴장한 플레이어 슬롯은 `null`로 남겨 인덱스 꼬임을 피한 뒤, 게임 종료(`handleGameEnd`) 시 필터링과 관전자 승격(`players.push(spectators.shift())`) 및 P1~P4 재부여를 수행합니다.
* **엔진 상태와 판정 흐름 (`OneCardGame`, `back.js`)** — `deck`과 `submitzoneCards` 배열로 덱/버린 패를 관리하며, 덱이 비면 `submitzoneCards`에서 맨 위 카드만 남기고 나머지를 `deck`으로 옮겨 셔플합니다. `playerzone` 각 원소에는 `hand`, `onecard`/`onecardCalled`, `isEliminated`, `hiddenRule`, `ruleTargetId`, 연속 행동 카운터(`zeroPlayStreak`, `pacifistStreak`, `everReachedTen`, `highRiskFailed`)가 저장됩니다. `playCard`·`drawCard`·`handleTimeOut`·`callOneCard` 호출 시 규칙 검증과 상태 갱신 뒤 `checkTriggerRules` 및 `gameOver`를 거쳐 `{ success, overResult }`를 반환합니다.
* **상태 직렬화와 소켓 송수신 (`server.js`)** — 클라이언트 요청(`createRoom`, `joinRoom`, `joinByInviteCode`, `updateRoomRules`, `startGame`, `playCard`, `drawCard`, `callOneCard`, `setHiddenRuleTarget`, `chatMessage`, `sendEmoticon`, `updateName`)을 받아 방/엔진 메서드를 호출합니다. 상태 반영 시 `broadcastGameState()`가 `getPublicState()`(상대 손패는 `cardCount` 장수만 포함)를 방 전체에 `gameStateUpdate`로 보내고, `p.hand`와 `p.hiddenRule`은 각 `p.socketId` 대상 `myHandUpdate`·`myHiddenRule` 이벤트로만 송신합니다. 턴 전환마다 기존 `room.turnTimer`를 해제하고 `turnTimeLimit` 기준으로 새 타이머를 걸어 만료 시 `handleTimeOut()`을 실행합니다.
* **클라이언트 상태 투영과 렌더링 (`practice.html`)** — 소켓 수신 데이터(`roomListUpdated`, `lobbyUsersUpdated`, `joinRoomSuccess`, `roomStateUpdated`, `gameStateUpdate`, `myHandUpdate`, `myHiddenRule`, `oneCardResult`, `gameOver`)를 클라이언트 `state` 및 내부 `ui.game`(`hand`, `publicState`, `busy`, `pendingSevenIndex`, `pendingSwapIndex`)에 반영합니다. 좌석 렌더링 시 `players` 배열에서 내 `socketId` 위치를 기준으로 `(absoluteIndex - myIndex + totalPlayers) % totalPlayers` 오프셋을 계산해 south·east·north·west 좌석 및 `data-socket-id`에 매핑하며, 내 손패 카드는 `canPlay(card)` 판정에 따라 활성/비활성(`is-blocked`) 스타일로 표시합니다.

---

## 5. 기술 스택 및 로컬 실행 환경

### 기술 스택

* **Backend** — Node.js (CommonJS), Express (`^5.3.0`), Socket.IO (`^4.8.4`)
* **Frontend** — HTML5, CSS3, Vanilla JavaScript, Web Audio API
* **Storage** — 별도 데이터베이스 없이 서버 인메모리 상태로 세션 및 게임 진행 데이터 관리

### 로컬 실행 방법

Node.js (권장 18 이상) 환경에서 의존성을 설치한 뒤 서버를 실행합니다.

```bash
npm install
node server.js
