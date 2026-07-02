# 🐾 MuYang — 고양이 장난감·용품 이커머스

> 반려묘 집사를 위한 모바일 커머스 앱. **모바일 앱 + REST API 서버 + 관리자 콘솔**을 1인 풀스택으로 설계·구현한 프로젝트입니다.

<p>
  <img src="https://img.shields.io/badge/Expo-56-000020?logo=expo&logoColor=white">
  <img src="https://img.shields.io/badge/React_Native-0.85-61DAFB?logo=react&logoColor=black">
  <img src="https://img.shields.io/badge/TypeScript-6.0-3178C6?logo=typescript&logoColor=white">
  <img src="https://img.shields.io/badge/NativeWind-4.2-38BDF8?logo=tailwindcss&logoColor=white">
  <br>
  <img src="https://img.shields.io/badge/Spring_Boot-4.1-6DB33F?logo=springboot&logoColor=white">
  <img src="https://img.shields.io/badge/Java-17-007396?logo=openjdk&logoColor=white">
  <img src="https://img.shields.io/badge/Spring_Security-7-6DB33F?logo=springsecurity&logoColor=white">
  <img src="https://img.shields.io/badge/JPA_·_Hibernate-7-59666C?logo=hibernate&logoColor=white">
  <img src="https://img.shields.io/badge/PostgreSQL-16-4169E1?logo=postgresql&logoColor=white">
  <img src="https://img.shields.io/badge/Thymeleaf-005F0F?logo=thymeleaf&logoColor=white">
  <img src="https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white">
</p>

---

## 📖 프로젝트 소개

디자인 핸드오프를 실제 서비스 수준의 앱으로 구현한 개인 프로젝트입니다.
상품 탐색 → 장바구니 → 주문 → 결제 → 마이페이지에 이르는 **커머스 전 흐름**과,
운영자가 상품·주문·회원을 관리하는 **관리자 콘솔**을 하나의 백엔드로 함께 제공합니다.

- **모바일 앱** — 소비자용 쇼핑 앱 (Expo / React Native)
- **API 서버** — 모바일 앱용 REST API (Spring Boot, JWT 인증)
- **관리자 콘솔** — 서버사이드 렌더링 웹 (Thymeleaf), 같은 서버에서 서빙
- **소셜 로그인** — 카카오 · 네이버 (네이티브 SDK → 서버 토큰 검증 → 자체 JWT)
- **결제** — 토스페이먼츠 실연동 (게이트웨이 전략 패턴, 카카오페이·네이버페이 확장 구조)

---

## 🧰 기술 스택

| 영역 | 스택 |
|---|---|
| **모바일 앱** | Expo SDK 56, React Native 0.85, React 19, TypeScript, NativeWind(Tailwind), React Navigation 7, expo-secure-store |
| **백엔드** | Java 17, Spring Boot 4.1, Spring Security 7, Spring Data JPA(Hibernate 7), Gradle |
| **인증** | JWT(jjwt), BCrypt, 소셜 로그인(Kakao·Naver) |
| **DB** | PostgreSQL(운영) · H2(개발) — `ddl-auto=validate` + 손수 관리하는 `schema.sql` |
| **관리자** | Thymeleaf + Layout Dialect, Tailwind CSS |
| **결제** | 토스페이먼츠 REST API |
| **인프라** | Docker Compose(PostgreSQL) |

---

## 🏗️ 시스템 아키텍처

```mermaid
flowchart LR
    subgraph client [Client]
      APP["Mobile App<br/>(Expo · React Native)"]
      ADMIN["Admin Console<br/>(Thymeleaf · Tailwind)"]
    end

    subgraph server [Spring Boot Server]
      API["REST API<br/>/api/** · JWT (stateless)"]
      MVC["Admin MVC<br/>/admin/** · Session Login"]
    end

    DB[("PostgreSQL / H2")]
    KAKAO(["Kakao Login"])
    NAVER(["Naver Login"])
    TOSS(["Toss Payments"])

    APP -->|Bearer JWT| API
    ADMIN -->|Form Login| MVC
    API --> DB
    MVC --> DB
    APP -.토큰 획득.-> KAKAO
    APP -.토큰 획득.-> NAVER
    API -.토큰 검증.-> KAKAO
    API -.토큰 검증.-> NAVER
    API -.결제 승인.-> TOSS
```

> **이중 SecurityFilterChain** — `/api/**`는 무상태 JWT(모바일), 그 외는 세션 기반 폼로그인(관리자)으로 분리해 한 서버에서 두 인증 방식을 충돌 없이 운영합니다.

---

## 🗂️ ERD

```mermaid
erDiagram
    USERS ||--o{ CARTS : has
    USERS ||--o{ WISHLISTS : has
    USERS ||--o{ ORDERS : places
    USERS ||--o{ PAYMENTS : makes
    USERS ||--o{ ADDRESSES : has
    USERS ||--o{ REVIEWS : writes
    USERS ||--o{ POINT_TRANSACTIONS : earns
    USERS ||--o{ USER_COUPONS : holds
    USERS ||--o{ PETS : owns
    CARTS ||--o{ CART_ITEMS : contains
    WISHLISTS ||--o{ WISHLIST_ITEMS : contains
    ORDERS ||--o{ ORDER_ITEMS : contains
    ORDERS ||--o{ PAYMENTS : paid_by
    SKUS ||--o| SKU_DETAILS : detail
    SKUS ||--o{ SKU_IMAGES : has
    SKUS ||--o{ SKU_ATTRIBUTES : has
    SKUS ||--o{ CART_ITEMS : listed
    SKUS ||--o{ WISHLIST_ITEMS : listed
    SKUS ||--o{ ORDER_ITEMS : ordered
    SKUS ||--o{ REVIEWS : reviewed
    COUPONS ||--o{ USER_COUPONS : issued

    USERS {
        bigint id PK
        string email UK
        string password
        string name
        string role "USER / ADMIN"
        string grade "BRONZE~VIP"
        string provider "LOCAL / KAKAO / NAVER"
        string provider_id
        boolean onboarded
    }
    SKUS {
        string id PK
        string name
        string cat
        int price
        int was "정가(할인 전)"
        string tag
        double rating
        int reviews
        bigint detail_id FK
    }
    SKU_DETAILS {
        bigint id PK
        string description
        string extra_description
        string video_url
    }
    SKU_IMAGES {
        bigint id PK
        string sku_id FK
        string url
        string type "MAIN/GALLERY/DETAIL"
        int sort_order
    }
    SKU_ATTRIBUTES {
        bigint id PK
        string sku_id FK
        string name
        string attr_value
    }
    CARTS {
        bigint id PK
        bigint user_id FK
    }
    CART_ITEMS {
        bigint id PK
        bigint cart_id FK
        string product_id FK
        int qty
    }
    WISHLISTS {
        bigint id PK
        bigint user_id FK
    }
    WISHLIST_ITEMS {
        bigint id PK
        bigint wishlist_id FK
        string product_id FK
    }
    ORDERS {
        bigint id PK
        bigint user_id FK
        int subtotal
        int shipping
        int total
        string status "PENDING~DELIVERED"
    }
    ORDER_ITEMS {
        bigint id PK
        bigint order_id FK
        string product_id FK
        int qty
    }
    PAYMENTS {
        bigint id PK
        bigint order_id FK
        bigint user_id FK
        string provider "TOSS/KAKAO/NAVER"
        string status "READY/PAID/FAILED/CANCELED"
        int amount
        string pg_key
    }
    ADDRESSES {
        bigint id PK
        bigint user_id FK
        string recipient
        string phone
        string zipcode
        boolean is_default
    }
    REVIEWS {
        bigint id PK
        string sku_id FK
        bigint user_id FK
        int rating
        string content
    }
    POINT_TRANSACTIONS {
        bigint id PK
        bigint user_id FK
        int amount "+적립 / -사용"
        string reason
    }
    COUPONS {
        bigint id PK
        string code UK
        string discount_type "RATE/AMOUNT"
        int discount_value
        int min_order
    }
    USER_COUPONS {
        bigint id PK
        bigint user_id FK
        bigint coupon_id FK
        boolean used
    }
    PETS {
        bigint id PK
        bigint user_id FK
        string name
        string species
        int age
    }
```

---

## ✨ 주요 기능

### 📱 사용자 앱
- 홈 / 검색 / 상품 상세(이미지·속성·리뷰) — 카탈로그 탐색
- 장바구니(무료배송 자동 계산) · 찜 토글
- 주문 · 주문 상세 · 취소 · 결제
- 회원가입/로그인(이메일 + **카카오·네이버 소셜 로그인**), 온보딩, 약관 동의
- 마이페이지 — 회원등급 · 포인트 · 쿠폰 · **반려동물 관리**
- 배송지 CRUD, 리뷰 작성, 쿠폰 발급, 적립금
- 비로그인 시 보호 화면 → 로그인 유도(가드)

### 🖥️ 관리자 콘솔
- 대시보드 — 상품·주문·회원 통계 + 최근 주문
- 상품 CRUD, 주문 **상태 관리**(결제대기 → 결제완료 → 배송중 → 배송완료)
- 회원 목록, 세션 기반 폼로그인(ROLE=ADMIN)

### ⚙️ 백엔드
- 도메인 패키지 구조(catalog/cart/order/payment/auth/...)
- JWT 인증 + 소셜 로그인 토큰 검증
- 결제 게이트웨이 전략 패턴(토스 실연동)
- 법적 필수 정보(사업자 정보·약관) 노출

---

## 🖼️ 화면 미리보기

홈 · 상품 상세 · 장바구니 · 마이페이지 4개 화면의 디자인 목업을 제공합니다 (네이비 + 옐로우 크림, Jua·Baloo·Gowun Dodum 서체).

> 👉 [`muyang-mockups.html`](muyang-mockups.html) 을 브라우저에서 열면 폰 프레임 목업을 볼 수 있습니다. (실기기 스크린샷은 추후 추가 예정)

---

## 📁 프로젝트 구조

```
muyang/
├─ muyang-app/          모바일 앱 (Expo · React Native · TypeScript)
├─ muyang-server/       API 서버 + 관리자 콘솔 (Spring Boot · Java)
├─ muyang-web/          웹 프로토타입 (디자인 레퍼런스, 미사용)
└─ muyang-server-nest/  이전 NestJS 백엔드 (보존용)
```

<details>
<summary><b>muyang-app/src</b> — 기능(feature) 폴더 구조</summary>

```
src/
├─ api/          API 클라이언트 (fetch 래퍼 + 엔드포인트)
├─ components/   공용 컴포넌트 (Header, TabBar, icons, EmptyState ...)
├─ context/      AuthContext · StoreContext
├─ features/
│  ├─ catalog/   홈 · 검색 · 상품 상세 · 상품 카드
│  ├─ cart/  wishlist/  order/  address/
│  ├─ auth/      로그인 · 온보딩 · 약관
│  ├─ account/   마이페이지 · 반려동물
│  └─ coupon/  point/
├─ lib/          theme · format · socialAuth · company ...
├─ navigation/   RootNavigator · TabNavigator (@/ 경로 별칭)
└─ types.ts
```
</details>

<details>
<summary><b>muyang-server</b> — 도메인 패키지 구조</summary>

```
com.muyang.server/
├─ catalog/    상품(SKU) · 카테고리 · 프로모 · 상세
├─ cart/       장바구니 (Cart + CartItem 집계 루트)
├─ wishlist/   찜 (Wishlist + WishlistItem)
├─ order/      주문 (Order + OrderItem)
├─ payment/    결제 (PaymentGateway + Toss/Kakao/Naver)
├─ auth/       회원 · JWT · 소셜 로그인(Kakao·Naver)
├─ address/    배송지     review/  리뷰
├─ point/      적립금     coupon/  쿠폰     pet/  반려동물
├─ admin/      관리자 콘솔 (Thymeleaf MVC + service)
├─ security/   Spring Security (JWT + 폼로그인 이중 체인)
└─ common/     DataSeeder · 예외 처리 · Health
```
</details>

---

## 🚀 실행 방법

### 백엔드 (Java 17)
```bash
cd muyang-server

# 개발 — 인메모리 H2 (재시작 시 초기화, 데모 데이터 자동 적재)
./gradlew bootRun                # Windows: gradlew.bat bootRun

# 운영 — PostgreSQL
docker compose up -d             # DB 기동 (db/schema.sql 자동 실행)
./gradlew bootRun --args="--spring.profiles.active=postgres"
```
- API: `http://localhost:3000/api`
- 관리자: `http://localhost:3000/admin` (데모 `admin@muyang.com` / `admin1234`)

### 모바일 앱
```bash
cd muyang-app
npm install
npx expo start        # Expo Go (소셜 로그인 등 네이티브 기능은 dev build 필요)
```

---

## 💡 구현 하이라이트

- **이중 인증 아키텍처** — 하나의 Spring Security 설정에서 `@Order`로 필터체인을 분리해, 모바일(무상태 JWT)과 관리자(세션 폼로그인)를 동시 지원.
- **소셜 로그인** — 앱이 네이티브 SDK로 받은 액세스 토큰을 서버가 카카오/네이버 API로 재검증 후 자체 JWT 발급 (`provider` + `providerId`로 계정 식별).
- **결제 게이트웨이 전략 패턴** — `PaymentGateway` 인터페이스 + provider별 구현체를 `Map<PaymentProvider, Gateway>`로 주입, 토스 실승인/취소 연동.
- **집계 루트 모델링** — 장바구니·찜·주문을 `루트 + 아이템`으로 정규화(Shopify식 SKU 모델 참고).
- **DB 운영 전략** — 개발은 H2, 운영은 PostgreSQL + 손수 관리하는 `schema.sql` + `ddl-auto=validate`로 스키마 드리프트 방지, Docker Compose로 재현.
- **관리자 콘솔** — Thymeleaf Layout Dialect로 공통 레이아웃/사이드바 구성, Tailwind로 스타일링.

---

## 🗺️ 진행 상황

| 영역 | 상태 |
|---|---|
| 카탈로그 · 장바구니 · 찜 · 주문 | ✅ 완료 |
| 인증(JWT) · 회원등급 · 반려동물 | ✅ 완료 |
| 배송지 · 리뷰 · 쿠폰 · 적립금 | ✅ 완료 |
| 관리자 콘솔(상품 CRUD · 주문 상태 관리) | ✅ 완료 |
| 소셜 로그인(카카오·네이버) | ✅ 코드 완료 / dev build 실테스트 예정 |
| 결제(토스) | ✅ 백엔드 실연동 / 앱 결제창 연동 예정 |
| 배포(호스팅 · 스토어) | ⏳ 예정 |

---

<sub>© 2026 MuYang — 포트폴리오 프로젝트</sub>
