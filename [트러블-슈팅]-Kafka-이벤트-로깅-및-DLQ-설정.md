# Kafka 이벤트 로깅 및 DLQ 설정

## Kafka 기반 리뷰-포인트 연동 이벤트 처리 트러블슈팅 및 검증 기록

### 1. 문제 정의

- 목표: `review-service`에서 리뷰가 생성되면 Kafka를 통해 `benefit-service`로 포인트 적립 이벤트를 전파하고, 적립 실패 시 리뷰 롤백 보상 트랜잭션을 수행함
- 검증 항목:
  - Kafka 이벤트가 정상적으로 발행되고 소비되는지 확인
  - DLQ(Dead Letter Queue) 설정이 정상적으로 동작하는지 확인
  - `review-service`에서 실패 이벤트를 수신하고, 리뷰 롤백 로직이 잘 작동하는지 검증
  - Zipkin, Prometheus, Grafana를 통해 로깅·트레이싱·모니터링 시각화 여부 확인

<br>

### 2. 진행 과정

#### Kafka 이벤트 발행 및 수신 로깅/트레이싱 확인

- Kafka 헤더에 traceId를 수동 주입하여 Zipkin에서 전체 이벤트 흐름을 추적할 수 있도록 설정함
- Kafka 이벤트 수신 시, 로그 MDC에 traceId를 주입하여 연관 로그 검색 가능하게 구성
- 검증 결과:
  - Zipkin UI를 통해 서비스 간 traceId가 정상적으로 전파됨을 확인
  - 로그에서도 traceId 기반으로 이벤트 흐름을 추적할 수 있었음

#### DLQ(DLT) 설정 및 실패 시나리오 테스트

- `benefit-service`에서 Kafka Consumer의 `DefaultErrorHandler`를 설정함
  - `IllegalArgumentException`, `BusinessException`, `NullPointerException`은 DLQ로 즉시 전송
  - 그 외 예외는 3회 재시도 후 DLQ로 전송
- 테스트를 위해 고의적으로 특정 조건에서 RuntimeException을 발생시킴
- Kafka UI에서 DLQ 토픽 생성 및 메시지 적재 확인
- Grafana를 통해 `WARN`, `ERROR` 로그 급증 현상을 시각화로 검증

#### 보상 트랜잭션 검증

- `benefit-service`에서 포인트 적립 실패 시, 실패 이벤트를 Kafka로 발행
- `review-service`에서 해당 이벤트 수신 후, 리뷰 롤백 로직 실행
- 검증 결과:
  - 리뷰 롤백 요청 및 완료 로그가 출력됨
  - Hibernate 로그를 통해 `is_deleted=true`로 soft delete가 실행된 것을 확인
  - Zipkin UI에서 review-service 내부의 트랜잭션 흐름이 traceId를 기준으로 정상 추적됨

<br>

### 3. 요약

이번 테스트는 Kafka 기반 이벤트 시스템의 다음 요소들을 집중적으로 검증한 과정이다:

1. 이벤트 발행/소비 및 traceId 기반 로깅/트레이싱 흐름 검증
2. DLQ/DLT 설정이 의도한 대로 동작하는지 확인
3. 포인트 적립 실패 시 리뷰 롤백 트랜잭션이 정확히 실행되는지 검증

이번 검증은 실제 장애 상황이 아닌, **의도된 실패 시나리오 기반 테스트**로 진행되었으며  
DLQ 설정의 유효성과 보상 트랜잭션 처리 방식이 **정상적으로 작동함을 입증**하였다.
