# StoreCRM | 다중 매장 고객 관리 시스템

StoreCRM은 소규모 매장 사장님이 고객 정보, 방문·결제 이력, 포인트, 쿠폰을 한곳에서 관리할 수 있는 CRM 웹 애플리케이션입니다. 한 사장님이 여러 매장을 운영할 수 있으며, 선택한 매장의 고객과 거래 데이터를 조회하고 관리할 수 있습니다.

매장 분석 화면에서는 매출과 방문 패턴을 확인하고, RFM으로 분류한 고객 등급에 맞춰 AI 재방문 문구를 생성할 수 있습니다. 플랫폼 관리자는 별도의 관리자 화면에서 사장님 계정과 매장 연결 현황을 관리합니다.

## 배포 서비스

- 배포된 서비스 주소: [https://www.crm.n-e.kr/](https://www.crm.n-e.kr/)
- 로그인: [로그인 화면](https://www.crm.n-e.kr/login)
- 2026-11-27 main(`67f778b`)의 [CI](https://github.com/sm-k-dev/team1crm/actions/runs/45904615721)와 [CD](https://github.com/sm-k-dev/team1crm/actions/runs/45904615776)가 성공했습니다. 공개 HTTPS `/login`의 HTTP 200도 확인했습니다. CD의 서비스 실행 확인은 서버 내부 `/login` 응답을 검사하며, 로그인 이후 주요 업무 흐름은 별도로 확인합니다.


## 기술 스택

| 구분 | 사용 기술 |
| --- | --- |
| 언어·빌드 | Java 25, Gradle Wrapper 9.2.1, Lombok |
| 백엔드 | Spring Boot 4.0.0, Spring MVC, Bean Validation, 내장 Tomcat |
| 프론트엔드 | Thymeleaf, HTML·CSS·JavaScript, Bootstrap 5.3.3, Chart.js 4.4.1 |
| 데이터베이스 | MySQL 8, Spring Data JPA, Hibernate, JPQL·SQL |
| 인증·인가 | Spring Security, Google OAuth 2.0, JJWT 0.12.6, BCrypt |
| 외부 연동 | Spring RestClient, OpenRouter API, Spring Boot Mail, Gmail SMTP |
| 테스트 | JUnit 5, Mockito, Spring Boot Test, Spring Security Test, H2 |
| CI/CD·인프라 | GitHub Actions, AWS S3, AWS EC2, Ubuntu 24.04, systemd |

## 주요 기능

| 영역 | 구현 내용 |
| --- | --- |
| 인증·계정 | 회원가입, 세션 로그인·로그아웃, Google OAuth 2.0 로그인, JWT 로그인 API, 이메일 비밀번호 재설정, 본인 정보 수정 |
| 매장 관리 | 소유 매장 조회·선택·등록·수정, 다중 매장 관리, 매장 폐업 처리 |
| 홈 대시보드 | 선택 매장의 현재 고객 수, 오늘 방문 건수, 이번 달 매출 요약 |
| 고객 관리 | 매장별 고객 등록·조회·수정·삭제, 이름과 전화번호 뒤 4자리 검색, 페이지 조회, 전화번호 마스킹 |
| 방문·포인트·쿠폰 | 방문 및 결제 기록 등록, 거래에 따른 포인트 적립·사용, 쿠폰 발급·사용, 고객별 이력 조회 |
| 매장 분석 | 월간 매출·방문 건수·고유 방문 고객 수·재방문율, 최근 6개월 추이, 요일별·시간대별 방문 차트 |
| RFM 고객 분석 | 최근성·빈도·결제 금액 기반 고객 등급 산정, 등급 분포 차트, 고객 목록 정렬·페이지 이동 |
| AI 마케팅 | 매장 업종과 고객 등급에 맞춘 한국어 재방문 문구 3개 생성, 문구별 복사, 매장별 일일 생성 제한 |
| 플랫폼 관리자 | 사장님 계정과 매장 등록·수정, 매장 소유자 변경, 계정·매장 현황과 월별 신규 등록 집계 |

## 주요 화면

회원가입과 로그인부터 매장 운영, 고객 관리, 매장 분석까지 사장님이 사용하는 화면입니다. 화면에는 시연용 테스트 데이터가 표시됩니다.

### 회원가입

이메일과 닉네임의 중복 여부를 확인하고 계정을 만듭니다.

![회원가입 화면](docs/screenshots/signup.png)

### 로그인

이메일과 비밀번호 또는 Google 계정으로 로그인합니다. 비밀번호를 잊었다면 로그인 화면에서 재설정을 요청할 수 있습니다.

![로그인 화면](docs/screenshots/login.png)

### 매장 운영 현황

운영할 매장을 선택하고 등록 고객 수, 오늘 방문 건수, 이번 달 매출을 확인합니다.

![매장 운영 현황 화면](docs/screenshots/store-overview.png)

### 내 매장 정보

소유한 매장별로 업종, 영업 상태, 포인트 적립률을 확인하고 정보를 수정하거나 과거 통계를 조회합니다.

![내 매장 정보 화면](docs/screenshots/store-management.png)

### 고객 목록

선택한 매장의 고객을 이름이나 전화번호 뒤 4자리로 검색합니다. 목록에는 마스킹된 전화번호와 마케팅 수신 동의 여부가 표시됩니다.

![고객 관리 목록 화면](docs/screenshots/customer-list.png)

### 고객 상세와 방문 등록

고객의 방문 횟수와 보유 포인트를 확인합니다. 결제 금액을 입력하고 사용할 쿠폰과 포인트를 지정해 방문을 등록하거나 새 쿠폰을 발급합니다.

![고객 상세, 방문 등록 및 쿠폰 화면](docs/screenshots/customer-detail.png)

### 매장 분석과 RFM

매장과 조회 월을 선택해 매출·방문 지표를 확인합니다. 최근 6개월 추이와 RFM 고객 등급 분포는 차트로 볼 수 있습니다.

![매장 분석 및 RFM 고객 등급 화면](docs/screenshots/store-analytics.png)

## 주요 구현

### 다중 매장과 역할별 접근 제어

- 사장님이 여러 매장을 소유할 수 있도록 회원과 매장의 관계를 구성했습니다.
- 고객 관리와 매장 분석 등 매장 단위 기능은 로그인한 회원의 매장 소유권을 서버에서 확인합니다.
- 사장님과 플랫폼 관리자의 업무 화면과 접근 범위를 구분했습니다. 사장님 역할은 코드에서 `USER`, 플랫폼 관리자는 `ADMIN`으로 표현합니다.

### 방문·포인트·쿠폰 거래

- 고객 상세 화면에서 방문과 결제 이력을 기록하고 포인트 및 쿠폰 이력을 확인할 수 있습니다.
- 방문 등록과 연계된 거래 처리는 트랜잭션으로 묶어, 처리 도중 오류가 나면 함께 롤백되도록 구성했습니다.
- 포인트 변경 시 고객 행에 비관적 쓰기 잠금(`PESSIMISTIC_WRITE`)을 적용해 동시 요청에서 잔액이 어긋나는 문제를 방지합니다.

### 고객 개인정보 처리와 과거 거래 보존

- 고객 삭제 시 삭제 시각을 기록하고 업무 조회에서 제외하는 소프트 삭제를 적용했습니다.
- 고객 삭제 후 3개월이 지나면 이름, 전화번호, 생일, 메모 등 주요 개인정보를 정리하는 예약 작업을 구성했습니다. 운영 환경에서는 설정으로 활성화합니다.
- 매장 폐업 시 해당 매장의 고객 주요 정보와 방문 메모 등을 즉시 정리합니다. 고객·매장 ID와 거래 관계는 유지해 과거 방문·매출을 집계할 수 있도록 했습니다.

### 매장 분석과 RFM 고객 등급

- 조회 매장과 월을 기준으로 월간 지표를 집계하고 최근 6개월 매출·방문 고객 추이와 요일별·시간대별 방문을 Chart.js로 시각화했습니다.
- 기간 내 재방문율은 선택 월의 고유 방문 고객 중 같은 달에 두 번 이상 방문한 고객의 비율로 계산합니다.
- RFM은 선택 월 말까지의 마지막 방문일(R), 최근 6개월 방문 횟수(F), 최근 6개월 결제 합계(M)를 사용합니다. MySQL의 `NTILE(5)`로 항목별 상대 점수를 산정한 뒤 VIP·단골·일반·이탈 위험으로 분류합니다.
- 선택 월 말 기준 60일 이상 미방문한 고객은 이탈 위험으로 우선 분류하고, 소프트 삭제된 고객은 RFM 집계에서 제외합니다.

### AI 재방문 마케팅 문구

- 분석 화면에서 고객 등급을 선택하면 Spring `RestClient`로 OpenRouter를 호출해 한국어 재방문 문구 3개를 생성합니다.
- 외부 요청에는 매장 업종, 고객 등급, 등급별 인원수, 문구 주제를 사용합니다. 고객 이름과 연락처는 전송하지 않습니다.
- 문구 수, 길이, 중복 여부, 응답 잘림을 검증하고, 형식 검증에 실패하면 한 번 더 요청합니다.
- 한국 시간 기준 매장당 하루 5회로 제한하며, 생성에 실패하면 예약한 횟수를 복구합니다. 화면에서는 문구별 복사와 남은 횟수 확인을 지원합니다.


## 전체 시스템 흐름

```mermaid
flowchart TB
    ENTRY["StoreCRM 접속<br/>브라우저 · Thymeleaf · Bootstrap"]
    AUTH["인증 및 역할 확인<br/>Spring Security · 폼 로그인 · Google OAuth 2.0"]

    OWNER["사장님 · USER<br/>소유 매장 선택"]
    ADMIN["플랫폼 관리자 · ADMIN<br/>관리자 대시보드"]

    OWNER_WORK["매장 운영<br/>홈 요약 · 고객 관리<br/>방문·포인트·쿠폰 · 분석·RFM·AI"]
    ADMIN_WORK["플랫폼 운영<br/>사장님 계정 관리 · 매장 등록·수정<br/>매장 소유자 변경 · 등록 현황 집계"]

    SERVER["애플리케이션 서버<br/>Java 25 · Spring Boot · Spring MVC"]
    DB["고객·매장·거래 데이터<br/>Spring Data JPA · MySQL 8"]
    AI["AI 문구 생성<br/>RestClient · OpenRouter API"]
    MAIL["비밀번호 재설정 메일<br/>Spring Boot Mail · Gmail SMTP"]

    ENTRY --> AUTH
    AUTH --> OWNER --> OWNER_WORK --> SERVER
    AUTH --> ADMIN --> ADMIN_WORK --> SERVER
    SERVER --> DB
    SERVER --> AI
    SERVER --> MAIL

    classDef entry fill:#EFF6FF,stroke:#60A5FA,color:#1E3A8A
    classDef owner fill:#DBEAFE,stroke:#3B82F6,color:#1E3A8A
    classDef admin fill:#EDE9FE,stroke:#8B5CF6,color:#4C1D95
    classDef server fill:#1E3A8A,stroke:#60A5FA,color:#FFFFFF,stroke-width:2px
    classDef integration fill:#ECFDF5,stroke:#10B981,color:#064E3B

    class ENTRY,AUTH entry
    class OWNER,OWNER_WORK owner
    class ADMIN,ADMIN_WORK admin
    class SERVER server
    class DB,AI,MAIL integration
```

### 역할별 사용 흐름

| 역할 | 주요 흐름 |
| --- | --- |
| **사장님** | 로그인 → 소유 매장 선택 → 고객 등록·검색 → 방문·결제 기록 → 포인트·쿠폰 관리 → 매출·방문 분석과 RFM 고객 등급 확인 → 필요 시 AI 재방문 문구 생성 |
| **플랫폼 관리자** | 관리자 로그인 → 사장님 계정·매장 현황 확인 → 계정 또는 매장 등록·수정 → 필요 시 매장 소유자 변경 |
| **공통 계정 기능** | 비밀번호 재설정 요청 → Gmail SMTP로 재설정 링크 발송 → 새 비밀번호 설정 |

매장 단위 요청은 서버에서 소유권을 확인합니다. 고객 삭제와 매장 폐업 시에는 정책에 따라 주요 개인정보를 정리하고, 과거 매출·방문 집계에 필요한 거래 이력을 유지합니다.

### 빌드·배포 흐름

```text
GitHub PR·푸시
  → GitHub Actions에서 Gradle 빌드 및 테스트
  → main 브랜치 배포 시 실행 JAR를 AWS S3에 업로드
  → AWS EC2에서 JAR를 내려받고 systemd 서비스 재시작
```

## 팀 구성

| 역할 | 이름 | 담당 |
| --- | --- | --- |
| 팀장 · B 파트 | 김순민 | 고객 관리, 플랫폼 관리자, 공통 UI·홈, 기능 통합 및 문서 |
| 부팀장 | 배수환 | 인프라, 보안, CI/CD 및 배포 |
| A 파트 | 황현우 | 인증, 회원, 사장님 계정 및 매장 관리 |
| C 파트 | 이재준 | 방문, 포인트, 쿠폰 |
| D 파트 | 한상희 | 매장 분석 대시보드, RFM 고객 등급, AI 재방문 문구 |

## 로컬 실행

### 1. 저장소와 실행 환경 준비

이 저장소를 클론한 뒤 프로젝트 루트 폴더를 엽니다. JDK 25와 MySQL 8을 설치하고 MySQL을 실행합니다.

MySQL에서 [DB 생성 스크립트](docs/sql/create_database.sql)를 실행해 로컬 `crm` 데이터베이스를 만듭니다. 애플리케이션에는 이 데이터베이스에 접속하고 테이블을 만들 수 있는 MySQL 계정을 지정합니다. 새 데이터베이스는 개발 프로필에서 앱을 시작하면 JPA가 테이블을 생성합니다.

자세한 설정이나 기존 DB 변경이 필요하면 [환경 설정 가이드](docs/ENVIRONMENT_SETUP.md)와 [SQL 스크립트](docs/sql)를 참고하세요.

### 2. 환경변수 설정

[`.env.example`](.env.example)을 참고해 IDE 실행 설정이나 실행 프로세스에 환경변수를 지정합니다. Spring Boot는 이 프로젝트에서 `.env` 파일을 자동으로 읽지 않습니다.

| 환경변수 | 용도 |
| --- | --- |
| `SPRING_PROFILES_ACTIVE` | 로컬 실행은 `dev` |
| `SERVER_PORT` | 서버 포트. 로컬 예시 `8082` |
| `DB_URL` | MySQL JDBC 주소. 예시 `jdbc:mysql://localhost:3306/crm?serverTimezone=Asia/Seoul&characterEncoding=UTF-8` |
| `DB_USERNAME`, `DB_PASSWORD` | MySQL 접속 계정과 비밀번호 |
| `JWT_SECRET` | 로컬 실행용으로 생성한 32바이트 이상의 무작위 JWT 서명 키 |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Google OAuth 2.0 클라이언트 설정 |
| `MAIL_USERNAME`, `MAIL_APP_PASSWORD` | 비밀번호 재설정 메일을 보낼 Gmail 계정과 앱 비밀번호 |
| `APP_BASE_URL` | 비밀번호 재설정 링크에 사용할 서비스 주소 |
| `OPENROUTER_API_KEY`, `OPENROUTER_MODEL` | 실제 AI 문구 생성에 사용할 API 키와 모델 |
| `CUSTOMER_PRIVACY_ENABLED`, `CUSTOMER_PRIVACY_CRON` | 고객 개인정보 정리 배치의 활성화 여부와 실행 시각 |

실제 비밀번호와 API 키는 실행 환경에 설정하고 Git에 커밋하지 않습니다.

Google 로그인 로컬 콜백 URI는 `http://localhost:8082/login/oauth2/code/google`입니다. Google Cloud에 등록한 URI는 실제 포트와 일치해야 합니다.

### 3. 애플리케이션 실행

**Windows PowerShell**

```powershell
.\gradlew.bat bootRun
```

**macOS / Linux**

```bash
./gradlew bootRun
```

`SERVER_PORT=8082`로 실행했다면 브라우저에서 [로컬 로그인 화면](http://localhost:8082/login)을 엽니다.

### 4. 데모 계정과 샘플 데이터

첫 실행 전에 아래 환경변수를 설정하면 새 로컬 DB에 데모 계정 2개, 가상 고객 50명, 최근 6개월의 방문·적립 내역이 생성됩니다.

| 환경변수 | 설정값 |
| --- | --- |
| `CRM_DEMO_ENABLED` | `true` |
| `CRM_DEMO_PASSWORD` | 공백 없이 8~20자이며 영문·숫자·특수문자를 각각 하나 이상 포함하는 비밀번호 |

| 역할 | 로그인 이메일 | 확인할 수 있는 화면 |
| --- | --- | --- |
| 사장님 | `owner.demo@crm.local` | 고객 관리, 방문·포인트·쿠폰, 매장 분석과 RFM |
| 플랫폼 관리자 | `admin.demo@crm.local` | 관리자 대시보드, 사장님 계정·매장 관리 |

두 계정 모두 로그인 화면의 이메일 로그인에서 `CRM_DEMO_PASSWORD`로 설정한 비밀번호를 사용합니다. 데이터가 생성되면 다음 실행부터 `CRM_DEMO_ENABLED=false`로 바꿔도 기존 계정과 데이터를 사용할 수 있습니다.

## 테스트와 배포

**Windows PowerShell**

```powershell
.\gradlew.bat test
.\gradlew.bat bootJar
```

**macOS / Linux**

```bash
./gradlew test
./gradlew bootJar
```

- 테스트 보고서는 `build/reports/tests/test/index.html`에서 확인합니다.
- 실행 파일은 `build/libs/crm.jar`이며, 환경변수를 설정한 뒤 `java -jar build/libs/crm.jar`로 실행합니다.
- 팀 프로젝트에서 GitHub Actions로 Gradle 빌드와 테스트를 자동화하고, AWS S3·EC2와 systemd를 사용해 배포했습니다.
- 개발 프로필의 JPA 스키마 설정은 `update`, 운영 프로필은 `validate`입니다. 운영 DB에는 필요한 스키마 변경을 배포 전에 적용합니다.

### 운영 검증 범위

자동 테스트는 입력 검증, 매장 접근 제어, 고객 삭제 및 이력 보존, RFM 집계, AI 응답 검증과 사용량 제한 등을 다룹니다. 실제 MySQL에서의 동시 거래, 브라우저 화면, Gmail SMTP 수신, EC2 배포 후 동작은 별도 환경에서 확인합니다.

## 프로젝트 구조

```text
src/
├── main/
│   ├── java/com/team1/crm/
│   │   ├── auth/          인증, 회원, 매장, 본인 정보
│   │   ├── admin/         플랫폼 관리자 기능
│   │   ├── home/          매장 홈 요약
│   │   ├── customer/      고객 관리와 개인정보 처리
│   │   ├── loyalty/       방문, 포인트, 쿠폰
│   │   ├── analytics/     매장 분석, RFM, AI 마케팅
│   │   └── common/        공통 설정과 DTO
│   └── resources/
│       ├── templates/     Thymeleaf 업무 화면
│       └── static/        CSS, JavaScript, 정적 화면
└── test/                  자동 테스트

docs/                      설계, 정책, 테스트 기록, SQL
```

