# OAuth2 인가 서버(IdP)와 게시판 SSO

Spring Authorization Server 로 만든 IdP 에 게시판(board)을 OAuth2 클라이언트로 붙였습니다.
게시판은 회원가입과 로그인을 직접 하지 않고 IdP 에 맡깁니다.
둘 다 운영 주소에서 돌고 있습니다.

## 데모

- IdP: https://idp.pigeonkim.dev
- board: https://board.pigeonkim.dev

해 볼 순서

1. IdP 에서 이메일로 가입합니다.
2. 메일로 온 인증 코드를 입력합니다.
3. board 에서 "로그인"을 누릅니다. IdP 로 리다이렉트됩니다.
4. 로그인하고 동의(consent) 화면에서 허용합니다.
5. board 로 돌아옵니다. 처음이면 닉네임을 정합니다.
6. 글을 씁니다.

데모 정책

- 가입한 계정은 1시간 뒤 배치가 삭제합니다. 세션, 토큰, 개인정보도 같이 지웁니다.
- 인증 코드는 실제 메일로 발송됩니다.
- 개인정보 처리방침: https://idp.pigeonkim.dev/privacy

## 구조

```mermaid
flowchart LR
    B["브라우저"]
    subgraph S["GCP VM 1대"]
        P["Caddy (리버스 프록시, HTTPS)"]
        BD["board<br/>OAuth2 클라이언트"]
        IDP["IdP<br/>인가 서버"]
        DB[("PostgreSQL")]
    end
    G["Google"]
    K["Kakao"]

    B --> P
    P --> BD
    P --> IDP
    BD -- "Authorization Code + PKCE" --> IDP
    IDP -- "ID 토큰 (sub 만)" --> BD
    IDP -- "소셜 로그인" --> G
    IDP -- "소셜 로그인" --> K
    BD --> DB
    IDP --> DB
```

- board 는 비밀번호를 받지 않습니다. 인증은 전부 IdP 에서 합니다.
- IdP 가 board 에 넘기는 것은 `sub`(계정 식별자, UUID) 하나입니다.
- board 와 IdP 는 데이터베이스를 따로 씁니다.

## 프레임워크가 해 주는 것, 직접 만든 것

OAuth2 와 OIDC 프로토콜은 Spring Authorization Server(SAS)에 맡겼습니다.
SAS 가 비워 둔 부분을 만들었습니다.

| SAS 가 해 주는 것 | 직접 만든 것 |
|---|---|
| 인가 코드 발급, 토큰 교환 | Account / Credential 도메인 |
| PKCE 검증 | 이메일 인증 (코드는 해시로 저장, 시도 횟수 제한, 커밋 후 발송) |
| JWT 서명, JWKS 게시, OIDC 디스커버리 | Google, Kakao 로그인과 소셜 가입 흐름 |
| refresh token rotation | refresh token 재사용 탐지 (토큰 패밀리 폐기) |
| RP-Initiated Logout 엔드포인트 | 로그아웃 시 해당 토큰 패밀리 폐기 |
| 동의 저장 | 동의 화면 |
| | 개인정보 암호화(AES-GCM)와 blind index(HMAC) 검색 |
| | 탈퇴, 만료 계정 삭제 배치 |

board 쪽에서는 ID 토큰의 `sub` 로 회원을 찾는 부분과, 처음 온 사용자의 닉네임 가입을 만들었습니다.

## 설계 결정 네 가지

### 1. Account 와 Credential 을 나눴다

Account 는 사람이고 Credential 은 인증 수단입니다. 관계는 1:N 입니다.
이메일과 비밀번호, Google, Kakao 가 각각 Credential 한 행입니다.

인증 수단마다 회원 테이블을 따로 두면 처음에는 간단합니다.
하지만 이메일로 가입한 사람이 나중에 Kakao 로 들어오면 두 회원을 합쳐야 하고, 그때 데이터 마이그레이션이 필요합니다.

처음 계획은 저장 구조를 먼저 만들고 계정 연동을 나중에 얹는 순서였습니다.
계정 연동 방식이 테이블 구조를 정한다고 보고 순서를 바꿨습니다. 그래서 `email` 에 단독 unique 를 걸지 않았습니다.

### 2. 소셜 로그인이 준 이메일로 계정을 자동 연동하지 않는다

Google 이나 Kakao 가 준 이메일이 기존 계정과 같아도 자동으로 합치지 않습니다.
처음 보는 소셜 계정은 `provider` 와 `provider_uid` 로만 찾고, 없으면 신규 가입으로 처리합니다.

이메일이 같으면 같은 사람으로 보는 쪽이 사용자에게는 편합니다.
그런데 공격자가 피해자의 이메일로 먼저 가입해 두면, 피해자가 소셜 로그인을 하는 순간 공격자 계정에 붙습니다(account pre-hijacking).

계정 연동은 기존 계정과 새 인증 수단을 양쪽 다 증명한 뒤에만 연결하는 방식으로 설계했습니다. 구현은 아직 안 했습니다.

### 3. refresh token 이 재사용되면 토큰 패밀리 전체를 폐기한다

한 번 쓴 refresh token 이 다시 들어오면, 같은 로그인에서 이어진 토큰 패밀리를 전부 REVOKED 로 바꿉니다.
재사용한 쪽이 탈취자인지 정상 사용자인지 서버는 구별할 수 없기 때문입니다.

SAS 는 rotation 할 때 이전 토큰 값을 덮어씁니다. 재사용을 판단할 근거가 남지 않습니다.
그래서 `refresh_token`, `refresh_token_family` 테이블을 따로 두고 상태(ACTIVE, CONSUMED, REVOKED)를 기록합니다.

처음 안은 첫 rotation 때 기록을 시작하는 것이었습니다. 구현은 쉽지만 첫 rotation 전의 재사용을 놓칩니다.
인가 코드로 토큰을 발급하는 시점부터 기록하도록 바꿨습니다.
refresh 요청은 상태가 ACTIVE 일 때만 통과하고, 그 외에는 `invalid_grant` 로 거절합니다.

### 4. 클라이언트에는 sub 하나만 넘긴다

board 가 받는 scope 는 `openid` 하나입니다. ID 토큰에는 이름도 이메일도 없습니다.

`profile`, `email` 을 넘기면 클라이언트가 가입 화면을 만들지 않아도 됩니다.
대신 클라이언트가 늘어날수록 개인정보가 여러 DB 로 퍼집니다. 개인정보는 IdP 한 곳에만 두기로 했습니다.
board 에서 쓰는 닉네임은 board 가 직접 받습니다.

처음에는 `name` 클레임을 넣었습니다. 운영에 올린 뒤 제거했고, 등록된 클라이언트의 scope 와 개인정보 처리방침도 같은 목적을 가지도록 변경하였습니다.

## 시퀀스 다이어그램

### Authorization Code + PKCE (board 로그인)

```mermaid
sequenceDiagram
    autonumber
    participant U as 브라우저
    participant BD as board (클라이언트)
    participant IDP as IdP

    U->>BD: 로그인 클릭
    BD-->>U: 302 /oauth2/authorize (state, code_challenge)
    U->>IDP: 인가 요청
    IDP-->>U: 로그인 화면
    U->>IDP: 이메일과 비밀번호 (또는 Google, Kakao)
    IDP-->>U: 동의 화면
    U->>IDP: 허용
    IDP-->>U: 302 board 콜백 (code, state)
    U->>BD: code 전달
    BD->>IDP: POST /oauth2/token (code, code_verifier)
    IDP->>IDP: code 와 PKCE 검증, 첫 refresh token 을 ACTIVE 로 기록
    IDP-->>BD: ID 토큰, access token, refresh token
    BD->>BD: ID 토큰 검증, sub 로 회원 조회
    BD-->>U: 회원이면 로그인 완료, 없으면 닉네임 가입
```

### refresh token rotation 과 재사용 탐지

```mermaid
sequenceDiagram
    autonumber
    participant C as 클라이언트
    participant X as 탈취자
    participant IDP as IdP
    participant T as refresh_token 테이블

    Note over IDP,T: 로그인 시 RT1 = ACTIVE
    C->>IDP: RT1 로 토큰 갱신
    IDP->>T: RT1 상태 조회
    T-->>IDP: ACTIVE
    IDP->>T: RT1 = CONSUMED, RT2 = ACTIVE
    IDP-->>C: 새 access token, RT2

    X->>IDP: RT1 재사용
    IDP->>T: RT1 상태 조회
    T-->>IDP: CONSUMED
    IDP->>T: 패밀리 전체 REVOKED
    IDP-->>X: invalid_grant

    C->>IDP: RT2 로 토큰 갱신
    IDP->>T: RT2 상태 조회
    T-->>IDP: REVOKED
    IDP-->>C: invalid_grant (재로그인 필요)
```

## 기술 스택

- Java 17, Spring Boot 4.1, Spring Security 7.1 (Authorization Server 포함)
- PostgreSQL, Flyway, Thymeleaf, Gradle
- GCP VM 1대, Caddy, systemd

## 아직 없는 것

- 계정 연동: 가입 인증된 계정에 추가 로그인 수단을 추가할 수 있는 기능
- 비밀번호 재설정, 변경
- 관리자 화면

## 소스

- board: https://github.com/pigeonkim-dev/board
- IdP: 데모이지만 운영 중인 인증 서버이고 개인정보를 보관하고 있어, 보안상 소스 코드를 공개하지 않습니다. 면접에서 화면으로 보여 드립니다.
