# Resilience4j를 이용한 메시지 유실 방지

## Before

Kafka 메시지를 수신한 후, 단순히 Slack Webhook으로 알람을 전송하는 구조로 구성됨.

- 메시지 전송 중 예외 발생 시, 실패 메시지를 저장하지 않아 유실 가능성이 존재함
- 예외에 대한 복구 및 재시도 처리 로직이 없음

```java
  public CompletableFuture<SlackMessage> createSlack(String receiverId, Integer mySequence) {
      return CompletableFuture.supplyAsync(() -> {
          try {
              String fullMessage = makeMessage(receiverId, mySequence);
              HttpEntity<Map<String, String>> request = makeRequest(fullMessage);

              String webhookUrl = slackSelect.getWebhookUrl();
              restTemplate.postForEntity(webhookUrl, request, String.class);

              return slackRepository.save(slackServiceMapper.toSlackMessage(new SlackSaveDto(receiverId, fullMessage)));
          } catch (Exception e) {
              throw new CompletionException(e);
          }
      }, executor);
  }
```

<br>

## After

Resilience4j와 실패 메시지 저장 구조를 도입하여 메시지 유실을 방지함.

### 적용한 Resilience4j 기능

- Retry: 실패 시 재시도
- RateLimiter: 요청 속도 제한
- CircuitBreaker: 반복적인 실패 차단
- Bulkhead: 병렬 처리 수 제한
- TimeLimiter: 제한 시간 초과 차단
- 모든 실패 상황은 fallback 메서드(`fallbackSendSlack`)로 위임하여 처리

```java

@Retry(name = "slackRetry", fallbackMethod = "fallbackSendSlack")
@RateLimiter(name = "slackRateLimiter", fallbackMethod = "fallbackSendSlack")
@CircuitBreaker(name = "slackCircuitBreaker", fallbackMethod = "fallbackSendSlack")
@Bulkhead(name = "slackBulkhead", fallbackMethod = "fallbackSendSlack")
@TimeLimiter(name = "slackTimeLimiter", fallbackMethod = "fallbackSendSlack")
public CompletableFuture<SlackMessage> createSlack(String receiverId, Integer mySequence) {
    return CompletableFuture.supplyAsync(() -> {
        try {
            String fullMessage = makeMessage(receiverId, mySequence);
            HttpEntity<Map<String, String>> request = makeRequest(fullMessage);

            String webhookUrl = slackSelect.getWebhookUrl();
            restTemplate.postForEntity(webhookUrl, request, String.class);

            return slackRepository.save(slackServiceMapper.toSlackMessage(new SlackSaveDto(receiverId, fullMessage)));
        } catch (Exception e) {
            throw new CompletionException(e);
        }
    }, executor);
}
```

<br>

## 실패 메시지 저장 전략

- 전송 실패 시 메시지를 `p_failed_slack` 테이블에 저장
- 저장되는 정보에는 수신자 ID, 메시지 내용, 재시도 횟수, 재시도 완료 여부, 생성일 등이 포함됨
- `retryCount` 필드를 통해 재시도 횟수를 추적하고, `retryCompleted`로 성공 여부를 기록함

```java
@Entity
@Getter
@Table(name = "p_failed_slack")
@NoArgsConstructor(access = AccessLevel.PROTECTED)
@EntityListeners(AuditingEntityListener.class)
public class FailedSlackMessage {
    @Id
    @GeneratedValue(strategy = GenerationType.UUID)
    private UUID id;

    @Column(nullable = false)
    private String receiverId;

    @Column(nullable = false)
    private String message;

    private int mySequence;

    private int retryCount = 0;

    private boolean retryCompleted = false;

    @CreatedDate
    @Column(updatable = false, nullable = false)
    private LocalDateTime createdAt;

    public FailedSlackMessage(String receiverId, String message, int mySequence, int retryCount, boolean retryCompleted) {
        this.receiverId = receiverId;
        this.message = message;
        this.mySequence = mySequence;
        this.retryCount = retryCount;
        this.retryCompleted = retryCompleted;
    }

    public void success() {
        this.retryCompleted = true;
    }

    public void increaseRetryCount() {
        this.retryCount += 1;
    }
}
```

<br>

## 실패 메시지 재전송 로직

- `@Scheduled`를 사용해 일정 시간마다 실패 메시지를 재시도함
- 재전송 성공 시 `retryCompleted = true`로 변경
- 실패 시 `retryCount`를 1 증가시켜 다음 재시도 대상에 포함

```java
@Component
@RequiredArgsConstructor
@Slf4j
public class SlackFailService {
    private final SlackFailRepository slackFailRepository;
    private final SlackService slackService;

    @Scheduled(fixedDelay = 3000)
    public void retryFailedMessages() {
        List<FailedSlackMessage> failedList = slackFailRepository.findAllByRetryCompletedFalseOrderByCreatedAtAsc();

        for (FailedSlackMessage failedMessage : failedList) {
            try {
                SlackMessage result =slackService.createSlack(failedMessage.getReceiverId(), failedMessage.getMySequence()).get();
                if (result != null) {
                    failedMessage.success();
                } else {
                    failedMessage.increaseRetryCount();
                }
                Thread.sleep(350);
            } catch (Exception e) {
                failedMessage.increaseRetryCount();
            }
        }

        slackFailRepository.saveAll(failedList);
    }
}
```

<br>

## 메시지 분산 처리 방식

- Slack Webhook URL을 3개 구성하고, 라운드 로빈 방식으로 분산 전송함
- 내부적으로 `AtomicInteger`를 사용해 순차적으로 URL을 선택
- 다량의 메시지 전송 시 특정 채널로의 부하 집중을 방지할 수 있음

```java
@Component
@Slf4j
public class SlackSelect {
    private final SlackWebhookProperties slackWebhookProperties;
    private final AtomicInteger count = new AtomicInteger(0);

    public SlackSelect(SlackWebhookProperties slackWebhookProperties) {
        this.slackWebhookProperties = slackWebhookProperties;
    }

    public String getWebhookUrl() {
        var urls = slackWebhookProperties.getUrls();
        int idx = count.getAndUpdate(i -> (i + 1) % urls.size());
        return urls.get(idx);
    }
}
```
