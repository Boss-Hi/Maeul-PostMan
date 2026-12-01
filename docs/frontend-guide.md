# Maeul API 프론트엔드 연동 가이드

Postman 컬렉션(`postman/collections/`)의 요청별 설명과 예시를 읽기 전에 보는 공통 안내입니다. 요청마다 파라미터, 응답 필드, 오류 문구가 `description`과 예시에 적혀 있고, 폴더마다 호출 순서가 정리돼 있습니다.

## 1. 시작하기

1. Postman에서 이 저장소를 워크스페이스로 연결하고 환경(`allen` 또는 `Live`)을 고릅니다.
2. 환경 변수를 채웁니다.

| 변수 | 용도 |
|---|---|
| `server-url` | Maeul API 주소 (예: `http://localhost:8080`) |
| `bearer-token` | 일반 사용자 액세스 토큰. `Auth` 폴더의 로그인 응답에서 받는다 |
| `admin-token` | ADMIN 역할 사용자 토큰 (`Admin Gacha`) |
| `store-token` | STORE_OWNER 역할 사용자 토큰 (`Store Gacha`) |
| `open-api-url`, `open-api-korService2-path`, `open-api-service-key` | 한국관광공사 API. 백엔드 개발용이며 프론트는 쓰지 않는다 |

## 2. 인증

- 로그인 이후 모든 API는 `Authorization: Bearer <accessToken>` 헤더를 보냅니다.
- 액세스 토큰은 기본 1시간, 기기별 리프레시 토큰은 기본 60일입니다. 웹 카카오 로그인(브라우저)으로 받은 토큰은 10시간이며 리프레시 토큰이 없습니다.
- 로그인 방법
  - 앱(Flutter): 네이티브 SDK로 받은 ID 토큰으로 `POST /api/auth/{provider}/token`
  - 이메일 계정: `POST /api/auth/login`
  - 앱 WebView의 웹 카카오 로그인: `/oauth2/authorization/kakao` → 리다이렉트 URL의 `code` → `POST /api/auth/code/exchange`
- 401을 받으면 `POST /api/auth/token/refresh`로 새 토큰 한 쌍을 받고 원래 요청을 **한 번만** 재시도합니다. 갱신도 401이면 로그인 화면으로 보냅니다. 갱신 호출은 동시에 하나만 보내세요. 리프레시 토큰은 쓸 때마다 새로 바뀌고, 이미 쓴 토큰을 다시 보내면 그 기기의 로그인이 폐기됩니다.
- 로그아웃은 그 기기의 리프레시 토큰만 폐기합니다 (`POST /api/auth/logout`).
- 401 응답의 `message`는 사유와 상관없이 항상 같은 일반 문구입니다. 사유로 화면을 나누지 마세요.

## 3. 응답 형식

대부분의 API는 같은 래퍼를 씁니다.

```json
{ "success": true, "message": "success", "data": { } }
```

| 상황 | 상태 | 본문 |
|---|---|---|
| 성공 | 200 | `{ "success": true, "message": "...", "data": ... }` |
| 비즈니스 실패 (일부 API) | 400 | `{ "success": false, "message": "...", "data": null }` |
| 검증 실패, 잘못된 값, 읽을 수 없는 본문 | 400 | `{ "timestamp": "...", "status": 400, "error": "Bad Request", "message": "..." }` |
| 인증 실패, 권한 없음 | 401 | `{ "timestamp": "...", "status": 401, "error": "Unauthorized", "message": "..." }` (권한 부족도 403이 아니라 401) |
| 없는 경로 | 404 | 위와 같은 오류 형식 |
| 외부 서비스 일시 장애 (AI 키 없음 등) | 503 | 위와 같은 오류 형식 |
| 서버 오류 | 500 | 위와 같은 오류 형식 |

- 오류 본문은 두 가지(`success` 래퍼, `timestamp/status/error/message`)입니다. 화면에 보일 문구는 어느 쪽이든 `message`입니다.
- **래퍼가 없는 API**가 있습니다: `Post`, `Region`, `Tour Category Type` (객체나 배열이 바로 옵니다), 이미지(`image/png`), 앱 설치 HTML. 요청별 설명에 적혀 있습니다.
- 페이지 응답은 `{ "content": [...], "page": { "size", "number", "totalElements", "totalPages" } }` 모양입니다. 페이지 번호가 0부터인지 1부터인지는 API마다 다르니 요청 설명을 확인하세요 (축제 목록은 0부터).
- 날짜와 시각은 문자열입니다. `LocalDateTime`은 `2026-11-28T14:05:12`처럼 시간대가 없고, 초 이하 자리가 붙을 수 있습니다.

## 4. 실시간 알림 (STOMP 소켓)

서버가 먼저 알려 주는 결과는 소켓으로 옵니다. 연결은 한 번만 만들고 구독만 나눠 쓰세요.

- 접속: SockJS `{server-url}/ws-stomp`, CONNECT 헤더 `Authorization: Bearer <accessToken>` (없거나 유효하지 않으면 연결이 거부됩니다)
- 사용자별 알림은 `/private/queue/...` 경로입니다 (기본값 `/user`가 아닙니다)
- 메시지는 재전송하지 않습니다. 연결이 끊긴 사이의 메시지는 사라지므로 연결·재연결 때 해당 목록을 다시 조회해 맞춥니다.

| 구독 경로 | 언제 오나 | 페이로드 | 놓쳤을 때 |
|---|---|---|---|
| `/private/queue/itinerary-generate` | `POST /api/itinerary/kafka/generate`로 요청한 일정 생성이 끝났을 때 | `{ "status": "SUCCESS", "itineraryId": 12 }` 또는 `{ "status": "FAILED", "message": "..." }` | `GET /api/itinerary/current`로 확인 (이전 일정이 올 수 있으니 요청 전 ID와 비교) |
| `/private/queue/gacha-ticket-issued` | 가챠권이 새로 발급됐을 때 (일정 완료, 사진 미션 성공) | `{ "ticketId": 57, "eventType": "PHOTO_MISSION", "sourceLabel": "정조효공원·융건릉", "expiresAt": "2026-12-28T12:00:00" }` (QR `code`는 없음) | `GET /api/gacha/tickets` |

- 일정 생성은 **구독을 먼저 하고** POST를 보냅니다. 결과에 요청 식별자가 없으므로 대기 중에는 생성 버튼을 막으세요.

```ts
import { Client } from '@stomp/stompjs';
import SockJS from 'sockjs-client';

const client = new Client({
  webSocketFactory: () => new SockJS(`${API_URL}/ws-stomp`),
  reconnectDelay: 5000,
  beforeConnect: async () => {
    client.connectHeaders = { Authorization: `Bearer ${await getAccessToken()}` };
  },
  onConnect: () => {
    refetchTickets(); // 재연결 후 놓친 알림 보충
    client.subscribe('/private/queue/itinerary-generate', (m) => onItinerary(JSON.parse(m.body)));
    client.subscribe('/private/queue/gacha-ticket-issued', (m) => onTicketIssued(JSON.parse(m.body)));
  },
});
client.activate();
```

## 5. 화면별로 어디를 보나

| 하려는 일 | 폴더 | 읽을 곳 |
|---|---|---|
| 로그인, 토큰 갱신, 로그아웃 | `Auth (인증)` | 폴더 설명의 호출 순서 |
| 프로필, 설문 | `User (회원)`, `Survey (설문)` | 설문 답변은 선택한 옵션 1개 단위이고 수정은 전체 교체 |
| 지역·카테고리 선택지 | `Region (주소)`, `Tour (관광)`, `Location (위치)` | 앱 시작 때 받아 캐시. 시도 코드와 시군구 코드는 이어 붙이지 않고 따로 쓴다 |
| 축제 둘러보기 | `Festival (축제)` | 로그인 없이 호출 가능 |
| 일정 만들기·보기·편집 | `Itinerary (일정)` | 비동기 생성은 `kafka/generate` + 소켓 |
| 내 일정 목록 | `Itinerary (일정)` | `GET /api/itinerary` 에 `state`(READY, IN_PROGRESS, ENDED)로 탭을 나눈다. `status` 는 조회한 날 기준이고, ENDED 는 일정 완료(가챠 보상)와 다르다 |
| 출발 미션 (일정 시작) | `Itinerary (일정)` | `POST /api/itinerary/{id}/start` 에 현재 위치를 보낸다. 성공하면 위치 트래킹 시작. 출발 여부는 `current` 응답의 `startedAt` |
| 일정에 연결된 미션 | `Itinerary (일정)` | 일정 상세·`current` 의 `schedules[].missions` 에 이름만 온다(`type`, `id`, `name`). 자세한 내용은 `GET /api/itinerary/{id}/missions` (출발·사진·기타 미션) |
| 미션, 사진 미션 | `Mission (미션)`, `PhotoMission (사진 미션)` | 사진은 form-data, 반경 150m, 하루 5회 |
| 위치 기록, 점령, 포인트 | `Timeline (타임라인)`, `Territory (점령)`, `Point (포인트)` | 위치 기록 업로드가 점령과 펫 경험치의 원천 |
| 펫, 주인 | `Fats (펫)`, `Master (주인)` | 분양 → 성장 → 졸업 |
| 가챠 결과, 아이템, 가챠권 | `Gacha (가챠)` | 가챠를 뽑는 API는 따로 없고 졸업 응답 등에 결과가 온다 |
| 게시판 | `Post (게시글)` | 인증이 없고 응답에 래퍼가 없다 |
| 매장 사장님 앱 | `Store Gacha (매장 사장님)` | 토큰 `store-token` |
| 운영자 도구 | `Admin Gacha (관리자 가챠)` | 토큰 `admin-token` |
| 앱 설치 QR | `App Install (앱 설치)` | 브라우저가 여는 HTML 페이지 |

## 6. 알려진 서버 동작 (프론트가 알아 둘 것)

아래는 백엔드 코드를 읽고 정리한 것이며, 실제 서버에 호출해 확인한 것은 아닙니다. 서버에서 고쳐지면 이 목록도 고쳐야 합니다.

- `GET /api/fats/ranking`, `GET /api/missions/current`는 인증 검사가 없어서 토큰 없이 부르면 401이 아니라 500이 날 수 있습니다. 로그인 후에만 호출하세요.
- 현재 일정(`GET /api/itinerary/current`)은 "시작일이 가장 늦은, 끝나지 않은 일정"이라 예정된 일정이 진행 중인 일정보다 먼저 올 수 있습니다.
- `GET /api/missions/current`의 `neighborhoodCount`는 임시 값(0~2 무작위)이고, `id`는 미션이 아니라 일정 ID입니다.
- 축제 목록은 `tourCategoryCode=EV`를 보내지 않으면 축제가 아닌 장소도 섞여 옵니다. `tourCategoryCode`는 EV, EX, HS, VE만 받습니다. 인기 축제는 인기순이 아니라 무작위 10개입니다.
- 이메일 회원가입과 프로필 수정, 게시글 작성은 입력 검증이 부족해서 필드가 빠지면 400이 아니라 500이 날 수 있습니다. 보내기 전에 화면에서 검사하세요.
- 사진 제출에서 `photo` 파트가 없거나 업로드 용량 한도(파일 5MB)를 넘으면 500이 올 수 있습니다 (미확인). 화면에서 먼저 막으세요.
- 검증 오류 `message`가 `must not be blank`처럼 영어로 올 수 있습니다 (서버 locale에 따름). 화면에는 직접 만든 문구를 쓰는 편이 안전합니다.
- 세종처럼 시도와 시군구 코드가 같은 값으로 들어 있는 지역에서 점령 지역 ID가 비정상일 수 있다는 의심이 있습니다 (DB로 확인 안 함).
