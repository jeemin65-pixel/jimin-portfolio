# 전지민 (Jimin Jeon) — Backend Developer Portfolio
[🇺🇸English Version](README.en.md) 

**데이터 직무를 거쳐 백엔드로 전환한, 영어 협업이 가능한 개발자입니다.**

Spring Boot 기반 백엔드 개발과 데이터 정제 및 표준화를 함께 경험한 영어 협업이 가능한 개발자입니다. 미국 현지 기업 National Capital Flag을 포함해 약 1년 10개월간 데이터 정제, 표준화, 변환 자동화를 수행했고, 이후 백엔드 프로젝트에서 결제 정합성 확보와 부하 테스트를 통한 병목 원인 진단을 담당했습니다.

**Email** · jeemin065@gmail.com &nbsp;|&nbsp; 💻 **GitHub** · [@jeemin65-pixel](https://github.com/jeemin65-pixel)

> 이 저장소는 부트캠프 팀 프로젝트 2건을 정리한 포트폴리오입니다.
> 각 프로젝트의 상세 코드는 원본 팀 저장소 링크에서 확인하실 수 있습니다.

---

## 기술 스택

| 구분 | 내용 |
|------|------|
| **Language** | Java 21, SQL (MySQL, PostgreSQL) |
| **Framework** | Spring Boot 3.x / 4.x, Spring Data JPA (JPQL) |
| **인증 / 결제** | OAuth 2.0 (Kakao, Google), Toss Payments |
| **AI / LLM** | OpenAI API |
| **Cloud (사용 경험)** | GCP Cloud Functions (2023, 데이터 변환 자동화), AWS S3 (백엔드 이미지 업로드 연동) |
| **Test / 부하** | JUnit, k6 |
| **협업** | Git, Jira |

---

## Projects

### 1. ShoppingFourU — 전자상거래 플랫폼

> 장바구니·주문·결제 도메인을 갖춘 e-커머스 백엔드. 대용량 트래픽 상황을 가정한
> 부하 테스트로 결제 동시성 병목을 진단하고 구조 개선 방안을 도출했습니다.

- **기간 / 인원**  [2025.10 ~ 2026.01] / 5인 팀 프로젝트
- **원본 저장소**  [kt-cloud-basic-project/shopping](https://github.com/kt-cloud-basic-project/shopping)
- **기술 스택**  Java 21, Spring Boot 3.5.7, JPA, MySQL, JUnit, OpenAI API, k6

**담당 역할**
- 장바구니 / 주문 도메인 설계 및 REST API 구현
- OpenAI API 기반 FAQ 챗봇 기능 적용 (시스템 프롬프트 설계, 벡터 스토어 연동 설정)
- k6 부하 테스트 설계 및 수행
  
**트러블슈팅 — 결제 동시성 데드락 진단**
- 결제 동시 처리 구간의 k6 부하 테스트 중, 결제 동시 처리 시점에 응답이 멈추는 현상 확인

- **부하 테스트 결과 (Before)**
  - VU 30(낮은 동시성) 각 1건 → 결제 성공 0건, 전 요청 30초 타임아웃 (p95 = 30.02s)
  - 재고 변화 없음 (150 → 150, 차감 0건)
  - 서버 로그: `Connection is not available, timed out after 30s (total=10, active=10, idle=0, waiting=14)`

- **원인 — 커넥션 풀 데드락**
  - 커넥션 A 점유(`completePayment`) → 재고 차감 중 낙관적 락(`@Version`) 충돌 → 롤백이 `REQUIRES_NEW`로 커넥션 B 요구 → 풀 소진(10개) 상태에서 A 유지·B 대기 → 교착
  - 부하가 아니라 롤백의 `REQUIRES_NEW` 구조가 원인. 커넥션 풀을 늘려도 동시성이 오르면 재발.

- **개선 방향 (미적용)** — 롤백의 `REQUIRES_NEW` 구조 재설계 → 동시성 제어를 분산 락(Redis) 또는 비관적 락(DB)으로 전환 → 티켓팅 대기열 도입 순으로 로드맵 수립. 수료 후 팀 자율 리팩토링으로 계획했으나 진행되지 않아 설계 문서로 마무리

**성능 측정 — 검색 DB 전환 근거 확보**
* 검색 기능을 PostgreSQL 전문 검색으로 전환해 오타 보정 및 유사도 검색을 지원하자는 팀 논의가 있어, 전환 근거를 확보하기 위한 성능 측정을 담당
* 측정 결과 (Before) — 10만 건 데이터, VU 100→500→1000 점진 부하
   * 평균 3.85s / p95 8.24s / p99 8.76s / 최대 11.62s (목표 p95 500ms의 약 16배)
   * HTTP 실패율 0%, 처리량 100 RPS — 요청은 전부 성공하나 응답 시간이 무너지는 패턴
   * 결과 있음 45% — 오타 및 미등록 상품 검색 불가
* 원인 — LIKE 풀스캔
   * `LIKE '티셔츠%'`는 인덱스 탐색이 가능하나 중간 포함 검색(`%티셔츠%`)은 시작점을 특정할 수 없어 인덱스 미사용
   * "오버핏 티셔츠"처럼 중간 포함 검색이 필요해 `%키워드%`가 불가피 → 검색 1회당 10만 건 풀스캔, 동시 요청만큼 풀스캔 누적
* 전환 근거 (미적용) — pg_trgm은 문자열을 3글자 단위로 분해해 GIN 인덱스를 구성하므로 중간 포함 검색도 인덱스 사용 가능하며, 유사도 기반 오타 검색까지 지원. 수료 후 팀 자율 리팩토링으로 계획했으나 진행되지 않아 측정 결과와 전환 근거를 문서로 마무리


**AI 챗봇 통합 · 테스트 트러블슈팅**
- **테스트 격리로 `contextLoads` 에러 해결** — @SpringBootTest가 모든 Bean을 로딩할 때 외부 OpenAI API를 호출하는 DefaultVectorApi가 CI의 API Key 부재로 초기화 실패. Bean의 역할에 따라 격리 방식을 구분해 해결 ([PR #160](https://github.com/kt-cloud-basic-project/shopping/pull/160))
  - FAQService가 필수로 주입받는 VectorApi, ChatApi: 제거 시 컨텍스트 로딩이 깨지므로, 실제 구현체(DefaultVectorApi, DefaultChatApi)를 테스트에서 제외하고 외부 호출이 없는 FakeVectorApi, FakeChatApi로 대체
  - 필수 의존성이 아닌 설정 Bean(OpenAIConfiguration, OpenAICustomAdvisor): @ConditionalOnProperty로 테스트에서 비활성화
- **DI 초기화 순서 버그 해결** — `OpenAIProperties`에서 파생되는 `token`이 `@RequiredArgsConstructor` 사용 시 의존성 주입보다 먼저 초기화되며 발생한 에러를, 수동 생성자로 초기화 순서를 명시해 해결 ([PR #160](https://github.com/kt-cloud-basic-project/shopping/pull/160))
- JUnit 기반 장바구니 / 주문 단위 테스트 작성으로 서비스 레이어 안정성 확보

---

### 2. MindLog AI — 심리상담 챗봇 서비스

> 상담 기록·크레딧·결제를 관리하는 백엔드. 결제 정합성과 크레딧 소진 로직 등
> 돈이 걸린 흐름을 정확하게 처리하는 데 집중했습니다.

- **기간 / 인원**  [2026.01 ~ 2026.04] / 15인 팀 프로젝트
- **원본 저장소**  [8ocket/Backend](https://github.com/8ocket/Backend)
- **기술 스택**  Java 21, Spring Boot 4.0.1, JPA, PostgreSQL, OAuth 2.0, AWS S3, JUnit

**담당 역할**
- AI 상담 기록 도메인 설계 및 백엔드 개발 (사건 요약, 감정, 행동 제언 관리)
- 토스 페이먼츠 결제 연동
- 크레딧 시스템 구현 (유료 / 무료 크레딧 분리, 무료 크레딧 우선 소진)
- OAuth 2.0 기반 카카오 · 구글 소셜 로그인 구현
- AWS S3 연동 이미지 업로드 기능 구현

**핵심 포인트 — 결제 정합성 확보**
- 금액 위변조 방지: 요청 금액, DB 저장 금액, PG 승인 금액을 PG 호출 전/후 2단계로 체인 검증
- 중복 결제 방지 로직 구현으로 동일 결제 재요청 차단
- Fixture 기반 상담 요약 / 크레딧 도메인 테스트 코드 작성으로 핵심 로직 검증

**크레딧 정합성 트러블슈팅**
- **크레딧 잔액 중복 차감 버그 해결** —  잔액 합산 쿼리가 환불(REFUND) 거래까지 포함해 크레딧이 중복 차감되던 문제를 합산 대상에서 환불 거래를 제외(transactionType != 'REFUND')하도록 수정해 해결 ([PR #101](https://github.com/8ocket/Backend/pull/101))

**결제 검증 순서 리팩토링 — 검증 계층 분리 (PG 호출 전 / 후)**

- **문제 인식** — 기존 흐름은 토스 `confirm()`으로 결제를 **승인한 뒤** 금액·상태를 검증하는 구조인데, 위변조된 금액이나 중복 요청도 일단 PG 승인이 나간 뒤에야 걸러져서 잘못된 건은 별도의 결제 취소(보상 트랜잭션)가 필요해 흐름이 복잡해지고 정합성 리스크 존재
- **개선 — 검증을 두 계층으로 분리**
  - **PG 호출 전 검증**: 결제 상태(`READY`)·`paymentKey` 중복·**요청 금액 vs DB 저장 금액**을 `tossClient.confirm()` 호출 이전에 수행 → 위변조·중복 결제는 승인 요청 자체가 나가지 않도록 차단
  - **PG 호출 후 검증**: 토스 응답이 있어야만 가능한 검증(`status == DONE`, `orderId` 일치, **DB 금액 vs 토스 승인 금액**)은 승인 후 수행
- **효과** — `요청 금액 == DB 금액 == 토스 승인 금액`이 체인으로 연결되어 금액 정합성을 끝까지 보장, 잘못된 요청은 PG 호출 전에 걸러지므로 불필요한 "승인 → 취소" 왕복 제거 (수료 후 개인 리팩토링) ([PR #01](https://github.com/jeemin65-pixel/Backend/pull/1))

**추가 개선 예정**

**1. 크레딧 차감 정합성**
- 크레딧 잔액을 거래 내역의 합(SUM)으로 계산하는 구조라서, 같은 유저의 차감 요청이 동시에 들어오면 두 요청이 같은 잔액을 읽고 모두 통과해 잔액이 음수가 될 수 있음을 확인
- 버튼 더블클릭 및 네트워크 재시도로 같은 요청이 두 번 처리되는 문제도 함께 존재
- 동시 차감은 User 행 락(비관적/낙관적 락 비교), 중복 요청은 멱등성 키 + 유니크 제약으로 분리해 개선 예정

**2.결제 승인 흐름의 동시성, 트랜잭션 경계**
- PG 호출 전 검증도 "확인 후 처리" 구조라서 같은 결제 승인 요청이 동시에 들어오면 두 요청 모두 READY 상태 검증을 통과할 수 있음 (현재는 PG의 중복 승인 거절에 기대는 상태)
- 조건부 UPDATE(READY → IN_PROGRESS)로 상태를 선점해서 한 요청만 PG 승인을 진행하도록 개선 예정
- 현재 @Transactional 메서드 안에서 tossClient.confirm()을 호출하고 있어 PG 응답을 기다리는 동안 DB 커넥션을 점유함 → 상태 선점 후 PG 호출을 트랜잭션 밖으로 분리할 예정
PG 승인 후 검증이 실패하거나 이후 DB 처리(결제 완료·크레딧 충전)가 실패하면 DB는 롤백되지만 토스 승인은 이미 완료된 상태로 남음 → 승인 취소(보상 처리) 흐름 추가 예정
---

## Experience

- **National Capital Flag** (2024.10–2025.05): 깃발 및 배너 제조 전문 기업에서 팀과 함께 제품 데이터의 명명 규칙 및 번호 체계를 정립하고, 약 20,000건의 기존 제품 데이터를 표준화하여 NetSuite ERP에 반영
- **GMU Schar School** (2024.02–2024.10):
  - Shadow Influence Project 데이터셋 확장을 위한 공개 데이터 수집
  - 전직 고위 관료 및 군 인사의 경력과 네트워크 관련 데이터 정제
  - 중복 데이터 제거 및 누락 데이터 보완을 통한 데이터 품질 개선
  - 주간 미팅을 통한 데이터 수집 및 정제 현황 공유 및 피드백 반영 
- **XAI Land** (2023.02–2023.06): **GCP Cloud Function 기반 데이터 변환 자동화 (CSV → TXT)**
  - Python 기반 Cloud Function으로 Cloud Storage 업로드 이벤트를 처리하고, 파일 조회 오류의 실행 흐름을 분석하여 인코딩 변환 로직 구현
- **Teaching Assistant** (2024.01-2024.05): SQL 과목 조교, 과제 채점 및 멘토링

## Education

- George Mason University, Computational and Data Sciences 학사 (GPA 3.76 / 4.0)
- KT Cloud Tech Up 부트캠프 (Backend Development 과정) 수료

## Language

- English (Business Level)
