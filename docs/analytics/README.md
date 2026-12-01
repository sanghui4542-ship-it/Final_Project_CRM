# StoreCRM 분석 대시보드 · RFM · AI 재방문 문구

StoreCRM에서 매장별 매출과 방문 흐름을 확인하고, 고객 등급을 바탕으로 재방문 문구를 생성하는 기능입니다.

**담당 한상희 · D 파트**  
**문서 기준 2026-11-25 작업 폴더의 구현**

## 담당 범위

| 구분 | 구현 내용 |
| --- | --- |
| 매출·방문 분석 | 매장·월별 매출, 방문 건수, 방문 고객 수, 기간 내 재방문율 |
| 차트 | 최근 6개월 매출·고객 추이, 요일별·시간대별 방문, RFM 등급별 인원·비율 |
| RFM | 고객별 최근성·빈도·금액 점수와 VIP·단골·일반·이탈 위험 분류 |
| 고객 표 | 정렬, 페이지 이동, 터치 페이지 이동 |
| AI 문구 | 업종·고객 등급·인원에 맞춘 재방문 문구 3개 생성 |
| 사용 제한 | 서버 인스턴스에서 매장별 하루 5회 예약·차감, 실패 시 횟수 반환 |
| 문구 복사 | 문장별 클립보드 복사와 성공·실패 안내 |

매장·회원·방문 데이터와 공통 인증은 다른 파트의 기능을 연동해 사용합니다. RFM의 최근 6개월 집계와 60일 미방문 기준은 현재 통합 코드에 반영된 정책입니다.

## 화면

### 매출·방문 대시보드

매장과 조회 월을 선택하면 요약 지표와 차트를 확인할 수 있습니다. 거래가 없는 월·요일·시간대도 0으로 표시합니다.

![매출·방문 대시보드](images/dashboard.png)

요일별·시간대별 방문 차트로 방문이 집중되는 구간을 확인합니다.

![요일별·시간대별 방문 차트](images/visit-charts.png)

### RFM 고객 분석

등급별 인원과 고객별 최근 방문일, 방문 횟수, 결제 합계, R·F·M 점수를 확인합니다. 표는 선택한 기준으로 정렬한 뒤 페이지별로 표시합니다.

![RFM 고객 분석](images/rfm.png)

최근 방문순, 높은·낮은 등급순, 방문 횟수순, 높은 결제순, 가나다순 중 정렬 기준을 선택합니다.

![RFM 정렬 기준 선택](images/rfm-sort-options.png)

높은 등급순으로 정렬한 화면입니다. 표 아래의 페이지 번호로 다음 고객을 확인할 수 있습니다.

![RFM 높은 등급순 정렬](images/rfm-grade-sort.png)

### AI 재방문 문구와 복사

고객 등급을 선택해 문구를 생성하면 문장 3개와 오늘 남은 횟수가 표시됩니다. 각 문장 옆의 복사 버튼으로 해당 문장만 복사할 수 있습니다.

대상 고객이 있는 등급을 선택합니다. 선택 목록에 등급별 인원도 함께 표시합니다.

![AI 문구 생성 대상 등급 선택](images/ai-grade-selection.png)

생성 결과와 해당 매장의 오늘 남은 횟수를 확인합니다.

![AI 재방문 문구 생성 결과](images/ai-generated.png)

문장 옆의 복사 버튼을 누르면 ‘복사되었습니다.’라는 안내를 표시합니다.

![AI 재방문 문구 생성과 복사](images/ai-copy.png)

## 사용 기술

| 영역 | 기술과 용도 |
| --- | --- |
| 서버 | Java, Spring Boot, Spring MVC |
| 조회·집계 | Spring Data JPA, JPQL, MySQL SQL·CTE·NTILE(5) |
| 화면 | Thymeleaf, Bootstrap, JavaScript, Chart.js |
| AI 통신 | Spring RestClient, OpenRouter의 OpenAI 호환 API |
| 검증 | JUnit 5, MockRestServiceServer |

AI 문구 생성의 HTTP 호출은 `AiMarketingService`의 `RestClient`에서 수행합니다.

## 처리 흐름

### 대시보드 조회

```text
조회 매장·월 선택
  → DashboardViewController에서 로그인·매장 소유권 확인
  → AnalyticsService에서 집계 기간과 결과 구성
  → AnalyticsRepository에서 방문 데이터 조회·집계
  → Thymeleaf로 카드·표 렌더링
  → JavaScript로 차트·정렬·페이지 이동 처리
```

### AI 문구 생성

```text
등급 선택 후 생성 버튼 클릭
  → fetch로 매장 ID·조회 월·등급 전송
  → AiApiController에서 회원·매장 소유권·영업 상태 확인
  → 서버에서 RFM 등급별 인원 재계산
  → AiUsageLimiter에서 생성 횟수 예약
  → AiMarketingService에서 OpenRouter 요청·응답 검사
  → JSON으로 문구·남은 횟수·예시 여부 반환
  → 화면 출력과 문장별 복사 버튼 생성
```

문구 생성 중 예외가 발생하면 예약한 횟수를 반환하고 오류를 전달합니다.

## 집계 기준

### 월간 지표

조회 범위는 선택 월 첫날 00시 이상, 다음 달 첫날 00시 미만입니다.

| 지표 | 계산 기준 |
| --- | --- |
| 기간 매출 | 해당 기간 방문 기록의 결제 금액 합계 |
| 방문 건수 | 해당 기간 방문 기록 수 |
| 방문 고객 | 해당 기간에 방문한 고유 고객 수 |
| 재방문 고객 | 해당 기간에 2회 이상 방문한 고객 수 |
| 기간 내 재방문율 | 재방문 고객 ÷ 방문 고객 × 100, 반올림 |

방문 고객이 0명이면 재방문율은 화면에 `—`로 표시합니다. 월간 지표는 삭제 고객의 보존된 방문·결제 이력도 집계합니다.

### RFM 점수와 등급

현재 삭제되지 않은 고객 중 선택 월 말까지 방문 이력이 있는 고객을 분석합니다.

| 점수 | 집계 기준 |
| --- | --- |
| R · Recency | 선택 월 말까지 전체 방문 이력의 최근 방문일 |
| F · Frequency | 선택 월을 포함한 최근 6개월 방문 횟수 |
| M · Monetary | 선택 월을 포함한 최근 6개월 결제 금액 합계 |

각 항목을 내림차순으로 정렬한 뒤 `6 - NTILE(5)`로 점수를 계산합니다. 같은 매장의 분석 대상 고객끼리 비교하며, 동점의 정렬 기준은 고객 ID입니다. 고객 수가 적으면 모든 점수 구간이 나타나지 않을 수 있습니다.

등급은 다음 순서로 결정합니다.

1. 선택 월 말 기준 60일 이상 미방문이면 **이탈 위험**.
2. 그 외 고객 중 `R ≤ 2`이고 `F ≤ 3`이면 **이탈 위험**.
3. 나머지 고객 중 합계 13점 이상이면 **VIP**.
4. 합계 10~12점이면 **단골**, 그 외는 **일반**.

## AI 입력·응답·제한

- AI 입력에는 매장 업종, 고객 등급, 등급별 인원, 요청 주제를 사용합니다.
- 고객 이름과 전화번호는 AI 요청 문맥에 포함하지 않습니다.
- 응답의 중복 문장을 제거하고, 서로 다른 문구 3개인지와 각 문구가 100자 이내인지 검사합니다.
- 응답 잘림과 일본어 문자·한자·지정된 내부 등급 표현을 검사합니다.
- 형식 검증 실패 시 지시를 보강해 한 번 더 요청합니다.
- 외부 인증·무료 모델 한도·연결·응답 처리 오류는 사용자 안내로 변환합니다.
- 연결 제한은 5초, 읽기 제한은 30초입니다.

사용 횟수는 서울 날짜 기준으로 매장마다 하루 5회입니다. `synchronized`로 예약과 반환을 처리하며, 같은 서버 인스턴스가 유지되는 동안 로그아웃·재로그인 후에도 매장별 사용량이 유지됩니다.

횟수는 메모리에 저장됩니다. 서버를 재시작하면 초기화되고, 여러 인스턴스의 사용량은 공유되지 않습니다. 요청 주제는 사용 순서에 따라 달라지며, 이전 요청과 동일 문구가 나오는지 비교하는 기능은 추가 개선 대상입니다.

## 주요 파일

| 파일 | 역할 |
| --- | --- |
| [DashboardViewController.java](../../src/main/java/com/team1/crm/analytics/DashboardViewController.java) | 화면 요청과 로그인·매장 선택 처리 |
| [AnalyticsRepository.java](../../src/main/java/com/team1/crm/analytics/AnalyticsRepository.java) | 매출·방문·RFM 쿼리 |
| [AnalyticsService.java](../../src/main/java/com/team1/crm/analytics/AnalyticsService.java) | 집계 결과 구성, 재방문율·RFM 등급 계산 |
| [AiApiController.java](../../src/main/java/com/team1/crm/analytics/ai/AiApiController.java) | 요청 검사, 횟수 예약·반환, JSON 응답 |
| [AiMarketingService.java](../../src/main/java/com/team1/crm/analytics/ai/AiMarketingService.java) | 프롬프트, OpenRouter 호출, 문구 검사 |
| [AiUsageLimiter.java](../../src/main/java/com/team1/crm/analytics/ai/AiUsageLimiter.java) | 매장별 일일 사용량 관리 |
| [AiUnavailableException.java](../../src/main/java/com/team1/crm/analytics/ai/AiUnavailableException.java) | AI 서비스 오류 안내 |
| [dashboard.html](../../src/main/resources/templates/analytics/dashboard.html) | 지표·차트·RFM 표·AI 요청·복사 UI |

## 실행과 확인

전체 실행 환경은 [프로젝트 README](../../README.md)를 참고합니다. 로그인한 회원의 소유 매장과 방문 데이터가 필요합니다.

```text
GET /analytics/dashboard?storeId=매장ID&month=2026-11
POST /api/ai/marketing-suggestions
```

AI 요청의 폼 값은 `storeId`, `month`, `grade`입니다. 웹 세션 요청은 프로젝트 공통 CSRF 설정을 따릅니다. 분석 화면 Controller는 `dev`, `prod` 프로필에서 등록됩니다.

| 환경변수 | 설명 |
| --- | --- |
| `OPENROUTER_API_KEY` | 실제 문구 생성에 사용할 OpenRouter API 키 |
| `OPENROUTER_MODEL` | 코드가 허용하는 `:free` 접미사의 모델 ID |

키가 있고 모델을 생략하면 코드의 기본 무료 모델을 사용합니다. 키와 모델이 모두 비어 있으면 고정 예시 문구를 반환하고 화면에 예시 여부를 표시합니다. 실제 외부 생성 여부는 `example` 값과 화면 안내로 확인합니다. 모델 가용 여부는 실행 환경에서 확인해야 합니다.

클립보드 복사는 HTTPS 또는 localhost에서 확인합니다. 권한 거절 등으로 복사가 실패하면 직접 선택해 복사하도록 안내합니다.

## 테스트

| 테스트 파일 | 검사 내용 |
| --- | --- |
| [AiUsageLimiterTest.java](../../src/test/java/com/team1/crm/analytics/ai/AiUsageLimiterTest.java) | 실패 시 횟수 복구, 같은 매장 6번째 예약 거절, 다른 매장 한도 분리 |
| [AiMarketingServiceTest.java](../../src/test/java/com/team1/crm/analytics/ai/AiMarketingServiceTest.java) | AI 요청 문맥·응답 처리, 부족한 문구 재시도, 외부 429 처리, 유료 모델 호출 거절 |

Git Bash에서 프로젝트 루트를 기준으로 실행합니다.

```bash
./gradlew test --tests 'com.team1.crm.analytics.ai.*'
```

AI 통신 테스트는 모의 서버를 사용합니다. 실제 외부 모델의 결과와 MySQL 집계·브라우저 화면은 별도로 확인합니다. 이 문서는 테스트 코드의 검사 범위를 정리했으며, 작성 시 테스트를 재실행한 결과는 포함하지 않았습니다.

## 개선 과제

- 사용량을 DB 또는 공유 저장소에 보관해 재시작·다중 인스턴스에서도 한도 유지.
- 업종 입력 검증과 생성 결과의 혜택 표현 검증을 강화하고 프롬프트 인젝션 점검 수행.
- 요청 집중 상황의 응답시간과 실패 처리를 측정.

## 화면 자료

첨부된 실행 화면은 `images/`에 보관합니다. 요약 카드는 선택 월 기준, RFM 인원은 위의 RFM 집계 기준을 사용하므로 두 화면의 고객 수는 다를 수 있습니다. 사진의 수치는 해당 캡처의 조회 결과입니다.
