## Welcome to MediQ!!
---
## 핵심 기능
### 👨‍💻 User <위치 기반 주변 병원 검색, 대기 현황 조회, 비교 및 원격 예약 서비스>
1. 로그인
- 인증 및 인가 (Authentication & Security)

인증 및 인가 (Authentication & Security)
무상태(Stateless) JWT 및 안전한 쿠키(Secure Cookie) 설계

적용 기술: Spring Security, JWT, Cookie

성과: 세션을 배제하여 서버 확장성(Scale-out)을 확보하고, JWT를 HttpOnly, Secure, SameSite=None 속성의 쿠키로 발급해 클라이언트 자바스크립트를 통한 XSS 공격을 원천 차단했습니다.

- 세션리스(Session-less) OAuth 2.0 소셜 로그인

적용 기술: Spring Security OAuth2, AES256

성과: 소셜/일반 유저의 구조를 일원화하고, 기존 OAuth 인증 과정에서 발생하는 세션 의존성을 극복하기 위해 인증 상태를 AES256으로 암호화하여 쿠키에 임시 저장하는 커스텀 로직을 구현해 완전한 무상태 흐름을 유지했습니다.

매직 링크 기반 이메일 인증 (UUID)

적용 기술: JavaMailSender, UUID

성과: 가입 시 비활성 상태(enable=false)를 부여하고 UUID 링크 이메일을 전송하여 악성 봇(Bot)의 접근을 방어했습니다. 직접 입력 방식의 OTP보다 클릭 한 번으로 인증되는 매끄러운 UX를 제공합니다.

데이터 무결성 및 강력한 암호화

적용 기술: BCrypt, @Valid

성과: 입력값 정규식 검증으로 잘못된 데이터를 차단하고, 비밀번호에 BCrypt 해시(Salt)를 적용해 레인보우 테이블 공격을 방어합니다.



2. 병원 선택 후 원격 대기열 접수
 - 실시간 대기열 등록


3. 결제 후 예약

- 결제 비즈니스 로직 (Payment Architecture)
2-Step 교차 검증을 통한 결제 위변조 원천 차단

적용 기술: PortOne 단건 조회 API

성과: 프론트엔드의 결제 완료 신호와 금액 조작 위험(1원 결제 등)을 신뢰하지 않는 Server-to-Server 검증 아키텍처를 설계했습니다.

프로세스: 결제 전 DB에 대기 상태(paid=false) 주문서를 선(先) 생성 ➔ 결제 후 백엔드가 직접 PG사에 결제 내역을 조회 ➔ DB의 요구 금액과 100% 일치할 때만 최종 결제 승인(paid=true) 처리하여 재무적 리스크를 완벽하게 방어했습니다.


### 🏥 Hospital <병원 등록, 제휴 병원 검색>


## Web Push 구현 로직

1. VAPID 키 설정 및 보안 프로바이더 등록
    - NotificationService 생성자에서 BouncyCastle 보안 프로바이더를 등록하여 암호화 환경을 세팅했습니다.
    - Push서버 와의 안전한 통신을 위하여 공개키와 개인키를 PushService에 세팅하여 서버의 신원을 증명하도록 구현했습니다.
2. 푸시 구독 정보 저장
    - 클라이언트가 알림 수신을 허용하면 브라우저는 고유한 endpont와 암호화 키( p256dh, auth )를 생성합니다.
    - /push/sub API를 통해 이 정보를 전달받아 사용자 정보와 함께 데이터베이스에 매핑하여 저장합니다.
3. 이벤트 트리거 및 알림 전송 로직 분리
    - 환자의 순서는 앞사람이 진료를 마치거나 대기열을 취소할 때 변경됩니다.
    - WaitingService.updateWaitingNumber 메소드에서 앞사람이 빠질 때 마다 남은 사람들의 대기번호를 1씩 줄입니다.
    - 번호 감소 로직 처리 중 특정 조건(2번째 순서, 5번째 순서)에 도달한 환자를 찾아서 알림을 전송합니다.
4. 비동기 / 독립적 알림 발송
    - 조건에 맞는 환자가 발견되면 메소드를 호출하여 알림을 보냅니다.
    - DB에 저장된 해당 유저의 키를 가져와 pushService.send() 를 통해 푸시 서버로 전송합니다

## 왜 SSE, Polling 대신 Web Push를 선택했는가?
### Web Push를 선택한 이유

- 백그라운드 동작 (Service Worker) : Web Push는 사용자가 웹 브라우저 탭을 닫거나 스마트폰 화면을 꺼둔 상태에서도 OS(시스템) 레벨에서 알림을 수신할 수 있습니다. 다른 앱을 사용중이어도 일정 순서가 되면 알림을 받을 수 있어 도메인에 적합한 사용자 경험을 제공합니다.
- 서버 리소스 최적화 : 브라우저와 지속적인 연결을 유지할 필요 없이 이벤트가 발생한 순간에만 메세지를 전송하므로 서버의 부하를 줄일 수 있습니다.



병원 대기열 시스템의 가장 큰 특징은 대기시간이 길고 불규칙하며 환자가 계속 스마트폰 화면만 켜두지 않습니다. 이 도메인 특성이 기술 선택의 결정적인 이유가 됩니다.

### Polling (주기적 요청)의 한계

- 작동 방식 : 클라이언트가 일정 시간마다 내 순서가 변경되었는지 서버에 지속적으로 요청을 보냅니다 (새로고침 등)
- 문제점 : 병원 진료는 1명당 5분이 걸릴 수도, 20분이 걸릴 수도 있습니다. 변화가 없는 상황에서도 계속 API를 호출하므로 서버 트래픽 낭비와 스마트폰 배터리 소모가 극심하다.

### SSE (Server-Sent Events)의 한계

- 작동 방식 : 서버가 클라이언트와 연결된 HTTP 단일 연결을 통해 실시간으로 데이터를 밀어냅니다(Push). 주식 호가창이나 실시간 채팅에 유리합니다.
- 문제점 : 브라우저 탭이 열려있고 활성화된 상태에서만 연결이 유지됩니다. 환자가 대기 번호를 발급받고 웹 브라우저를 닫거나, 스마트폰 화면을 끄고 주머니에 넣으면 (백그라운드 상태) 연결이 끊어져 알림을 받을 수 없습니다.




## 프론트엔드 필터링 최적화를 위한 제휴 병원 API 설계
대기열 등록 및 지도 검색 시, 사용자가 제휴 병원(접수 가능 병원)을 빠르게 찾을 수 있도록 데이터를 제공하는 API를 구현했습니다.

### [구현 로직]
- **DTO 기반 경량화 응답**: `HospitalController.getHospitalList()`를 통해 전체 제휴 병원 목록을 반환할 때, 무거운 엔티티 대신 `HospitalDto.SearchRes` DTO를 활용하여 꼭 필요한 식별자(`idx`, `kakaoPlaceId`)와 이름(`name`)만 매핑해 전송하도록 구현했습니다.
- **외부 API와 내부 DB 정합성 유지**: 클라이언트가 카카오맵에서 선택한 병원을 DB에 검증 및 저장할 때, `kakaoPlaceId`를 Unique Key처럼 활용하여 내부 `Hospital` 엔티티와 안전하게 매핑(`checkAndSaveHospital`)했습니다.

### [왜 '검색어(LIKE) API' 대신 '전체 리스트 제공 API'를 선택했는가?]
- **LIKE 쿼리(Server-Side 검색)의 한계**: 사용자가 대기열 접수를 위해 검색창에 '세', '브', '란', '스'를 칠 때마다 서버로 검색 API 요청이 들어오면, 데이터베이스에 무수한 `LIKE %keyword%` 쿼리가 발생하여 DB 병목 현상과 트래픽 낭비를 초래합니다.
- **리스트 응답 방식을 선택한 이유 (서버 부하 감소 및 Client-Side 캐싱 유도)**: 현재 제휴 병원의 수가 메모리에 적재하기 충분한 규모이므로, 무거운 검색 쿼리를 DB에 위임하지 않고 앱 초기 로드 시 가벼운 DTO 리스트를 한 번만 내려주도록 설계했습니다. 이를 통해 프론트엔드가 메모리 캐싱을 활용한 자동완성 및 실시간 필터링을 수행할 수 있게 되어 서버 DB의 Read 연산 부하를 극적으로 낮췄습니다.



## 인가(Authorization) 기반 맞춤형 북마크(즐겨찾기) 시스템 구축
자주 가는 단골 병원을 저장하고 빠르게 대기열 현황을 확인할 수 있도록 북마크 RESTful API를 구축했습니다.

### [구현 로직]
- **보안 컨텍스트 활용**: 컨트롤러 단계에서 `@AuthenticationPrincipal AuthUserDetails userDetails`를 사용하여, HTTP Request Body가 아닌 서버의 시큐리티 컨텍스트에서 직접 유저 정보를 추출해 북마크와 매핑했습니다.
- **JPA 연관관계 및 지연 로딩**: `Bookmark` 엔티티와 `User` 엔티티를 `@ManyToOne(fetch = FetchType.LAZY)`로 매핑하여 영속성을 관리했습니다.

### [왜 이런 방식으로 구현했는가?]
- **토큰 기반 식별자 추출 (보안 강화)**: 북마크 등록 시 Request Body에 `userIdx`를 받아서 처리하면 악의적인 사용자가 파라미터를 변조해 타인의 북마크를 조작할 위험(IDOR 취약점)이 있습니다. 이를 원천 차단하기 위해 Spring Security 인증 객체에서 직접 유저 엔티티를 꺼내어 처리함으로써 보안성을 높였습니다.
- **FetchType.LAZY (성능 최적화)**: 북마크 목록을 조회할 때 EAGER(즉시 로딩)로 설정되어 있으면 북마크 개수만큼 불필요한 `User` 테이블 조인(Join) 쿼리가 발생하는 N+1 문제가 생길 수 있습니다. 이를 방지하기 위해 LAZY(지연 로딩) 전략을 명시적으로 적용하여 쿼리 성능을 최적화했습니다.



## 대기열(Queue) 시스템과의 결합을 위한 식별자(ID) 분리 전략
다른 팀원이 개발한 '대기열 구현 로직'이 안정적으로 돌아갈 수 있도록 병원 도메인과 대기열 도메인 사이의 징검다리 역할을 수행했습니다.

### [구현 로직]
- 프론트엔드에서는 카카오맵의 식별자(`kakaoPlaceId`)를 주로 사용하지만, 대기열(Queue) 시스템에 등록할 때는 반드시 우리 서버 내부의 고유 식별자(`Hospital.idx`)를 거쳐가도록 아키텍처를 분리했습니다.

### [왜 식별자를 그대로 쓰지 않고 분리했는가?]
- **의존성 분리 및 무결성 보장**: 외부 API(카카오맵)의 ID 체계가 문자열에서 숫자로 바뀌거나 길이가 변동되는 등 외부 요인에 의해 우리 DB의 핵심 로직(대기열 번호 발급 등)이 망가지는 것을 방지해야 했습니다. 따라서 북마크나 병원 목록 로직에서 외부 ID(`kakaoPlaceId`)와 내부 ID(`idx`)를 철저히 1:1로 매핑해주는 허브 역할을 수행하여, 대기열 시스템은 철저히 내부 ID(`hospitalIdx`)에만 의존해 안전하게 트랜잭션을 처리할 수 있도록 설계했습니다.

# 🚀 Backend 통신 API 명세

<details>
<summary><b>1. 회원 관리 (회원가입 & 로그인)</b></summary>
<br>

### 👤 User 회원가입
사용자의 기본 정보(ID, PW, 이름 등)를 등록하여 계정을 생성합니다.

<img width="550" alt="user 회원가입" src="https://github.com/user-attachments/assets/a40f1b28-9f2a-4fb1-9ef3-38259d399e0d" />

---

### 🔑 User 로그인
등록된 계정 정보를 검증하고 세션/토큰을 발급받아 시스템에 접속합니다.

<img width="550" alt="user 로그인" src="https://github.com/user-attachments/assets/90f3533b-a0f2-42ef-8e10-343b3ed81c13" />

</details>

<details>
<summary><b>2. 서비스 이용 (병원 리뷰)</b></summary>
<br>

### 🏥 병원 리뷰 작성
이용한 병원에 대한 평점과 후기를 작성하여 DB에 저장합니다.

<img width="550" alt="리뷰작성" src="https://github.com/user-attachments/assets/bd7a5b83-bad4-412e-8a0c-93f34a76bc40" />

</details>

<details>
<summary><b>3. 마이페이지 (가족 관리)</b></summary>
<br>

### 👨‍👩‍👧‍👦 가족 구성원 추가
사용자 계정에 종속된 가족 구성원 정보를 추가하여 함께 관리할 수 있도록 합니다.

<img width="550" alt="마이페이지 가족 구성원 추가" src="https://github.com/user-attachments/assets/f3e45791-2b20-4790-adb3-e44edbf52dc2" />

</details>

<br>

# 🌟 Service 기능 API 명세
> 사용자의 편의를 위한 즐겨찾기 관리 및 병원 검색 API 통신 내역입니다.

<details>
<summary><b>1. 즐겨찾기 관리 (Bookmark)</b></summary>
<br>

### ✨ 즐겨찾기 등록
자주 방문하는 병원을 사용자 즐겨찾기 목록에 추가합니다.

<img width="550" alt="즐겨찾기 등록" src="https://github.com/user-attachments/assets/4cbbb3f4-b158-4205-9e47-57433c3cbf35" />

---

### 📋 즐겨찾기 목록 조회
사용자가 등록한 모든 즐겨찾기 병원 리스트를 불러옵니다.

<img width="550" alt="즐겨찾기 목록조회" src="https://github.com/user-attachments/assets/b02405ef-03b6-4551-bb26-7633750ae1ba" />

---

### 🔍 즐겨찾기 상세 조회
특정 즐겨찾기 항목에 대한 세부 정보를 확인합니다.

<img width="550" alt="즐겨찾기 상세조회" src="https://github.com/user-attachments/assets/9e797a1e-1c46-4f84-b994-81ffb7b5ced2" />

---

### 🗑️ 즐겨찾기 삭제
등록된 즐겨찾기 항목을 목록에서 제거합니다.

<img width="550" alt="즐겨찾기 삭제" src="https://github.com/user-attachments/assets/0316e788-aa50-4392-b7ae-639fa768479f" />

</details>

<details>
<summary><b>2. 병원 검색 서비스 (Search)</b></summary>
<br>

### 🔍 대기 가능 제휴병원 검색
실시간 예약 및 대기가 가능한 제휴 병원을 조건에 맞춰 검색합니다.

<img width="550" alt="대기 가능 제휴병원 검색" src="https://github.com/user-attachments/assets/f7c4dc19-38b0-4b50-84ce-6716a62cc8d3" />

</details>



성능 개선 문서
https://www.notion.so/334e3abacce380df9446ce8a70dc2b83?source=copy_link