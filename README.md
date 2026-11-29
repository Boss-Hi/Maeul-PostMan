# Maeul-PostMan

Maeul API와 한국관광공사 **국문 관광정보 서비스_GW**를 Postman으로 관리하는 저장소입니다. 프론트엔드가 API를 연동할 때 참고하는 문서 역할도 합니다.

**처음이라면 [docs/frontend-guide.md](docs/frontend-guide.md)를 먼저 읽으세요.** 인증, 응답·오류 형식, 소켓 알림, 화면별 호출 순서가 정리돼 있습니다.

## 구성

```
postman/
  collections/        폴더별 요청 컬렉션 (요청 96개)
  environments/       allen, Live 환경 변수
  globals/            워크스페이스 전역 변수
docs/
  frontend-guide.md   프론트엔드 연동 가이드
.postman/resources.yaml   Local View 등록 설정
```

## 컬렉션

폴더마다 설명(목적과 호출 순서)이 있고, 요청마다 설명, 파라미터 설명, 요청·응답 예시(성공과 주요 오류)가 있습니다.

| 폴더 | 요청 수 | 내용 |
|---|---|---|
| `Auth (인증)` | 8 | 로그인, 토큰 갱신, 로그아웃, 웹 OAuth |
| `User (회원)` | 2 | 내 프로필 |
| `Survey (설문)` | 5 | 취향 설문 |
| `Region (주소)` | 1 | 시도·시군구 코드 목록 |
| `Location (위치)` | 1 | 좌표를 지역 이름으로 |
| `Tour (관광)` | 2 | 관광 카테고리와 타입 |
| `Festival (축제)` | 4 | 축제 조회 |
| `Itinerary (일정)` | 13 | 일정 생성·조회·편집 |
| `Mission (미션)` | 1 | 일정 미션 |
| `PhotoMission (사진 미션)` | 3 | 사진 미션 |
| `Timeline (타임라인)` | 2 | 위치 기록 |
| `Territory (점령)` | 3 | 점령 시간과 월간 순위 |
| `Point (포인트)` | 1 | 포인트 |
| `Fats (펫)` | 6 | 펫 분양·졸업·순위 |
| `Master (주인)` | 2 | 주인 레벨과 순위 |
| `Gacha (가챠)` | 8 | 가챠 결과·아이템·교환권·가챠권 |
| `Post (게시글)` | 5 | 게시판 |
| `App Install (앱 설치)` | 1 | 앱 설치 QR 페이지 |
| `Store Gacha (매장 사장님)` | 3 | 사장님 앱 (가챠권·상품 QR 스캔) |
| `Admin Gacha (관리자 가챠)` | 13 | 운영자 도구 |
| `한국관광공사` | 12 | 외부 API (백엔드 개발용) |

## 환경 변수

`allen`, `Live` 환경에 같은 변수가 있습니다. 실행 전에 실제 값으로 채웁니다.

- `server-url`: Maeul API 주소
- `bearer-token`: 일반 사용자 토큰
- `admin-token`: ADMIN 역할 사용자 토큰 (`Admin Gacha`)
- `store-token`: STORE_OWNER 역할 사용자 토큰 (`Store Gacha`)
- `open-api-url`, `open-api-korService2-path`, `open-api-service-key`: 한국관광공사 API (백엔드 개발용)

## 사용 방법

1. Postman에서 이 저장소를 워크스페이스로 연결합니다.
2. 환경을 고르고 `server-url`과 토큰을 채웁니다.
3. `Auth` 폴더에서 로그인해 토큰을 받아 `bearer-token`에 넣습니다.
4. 필요한 요청을 선택해 실행합니다. 예시는 요청 아래의 Examples에서 볼 수 있습니다.

## 참고

- 예시 응답은 컨트롤러·DTO·서비스 코드를 읽고 만든 것이며, 응답에 쓰인 ID와 이름은 예시 값입니다. 서버를 실행해 대조한 것은 아닙니다.
- `한국관광공사` 폴더는 외부 API 호출 모음이라 프론트엔드가 직접 호출하지 않습니다.
