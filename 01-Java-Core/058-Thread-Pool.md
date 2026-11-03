# Thread Pool

> 스레드 풀은 작업 제출과 실행을 분리하고, 재사용할 작업 스레드와 대기 큐를 관리하는 실행 자원이다. 생성 비용 절감뿐 아니라 동시 실행량, 적체, 거절, 종료를 제어하는 것이 핵심이다. 스레드를 늘린다고 CPU나 DB 처리 용량이 함께 늘어나지는 않는다.

## 1. 이 장의 학습 목표

Java 17 플랫폼 스레드와 `ThreadPoolExecutor`를 기준으로 설명한다. Java 21 이상의 Virtual Thread는 별도 주제이며 여기의 예제에 사용하지 않는다.

- core와 max 중 무엇이 언제 적용되는지 설명한다.
- 큐가 무제한이면 왜 max가 실질적으로 사용되지 않을 수 있는지 설명한다.
- 과부하를 조기에 거절하는 것과 무한히 대기시키는 것의 차이를 판단한다.
- HTTP 요청 풀, 업무 풀과 DB connection pool의 병목을 함께 본다.
- 작업 실패, timeout, 취소와 종료를 구분한다.

Executor 인터페이스 계층 전체보다 풀의 자원 관리와 장애 진단에 집중한다. 인덱스의 `Executor Framework`, `ExecutorService`와 `ForkJoinPool`은 추가 확장 주제다.

## 2. 실행 흐름

```text
요청/스케줄러 -> 작업 제출 -> 실행 스레드
                         -> 대기 큐 -> 실행 스레드
                         -> 포화/종료 시 거절 정책
```

큐에 넣는 것은 처리 완료가 아니다. 작업이 큐에 쌓이는 동안 요청 데이터와 참조 객체가 메모리에 남고, 실행 전에도 사용자의 응답 기한은 흐른다.

풀이 제출 객체를 안전하게 실행 스레드에 전달해도 작업들 사이의 공유 객체가 자동으로 안전해지는 것은 아니다. 이 경계는 [[01-Java-Core/063-Thread-Safety|Thread Safety]]에서 설명한다.

## 3. ThreadPoolExecutor의 작업 수용 순서

실행 중인 풀에 제출하는 일반적인 경우를 다음 순서로 이해한다. 종료 상태 변화와 스레드 생성 실패 등은 구현에서 추가로 재검사한다.

1. 스레드 수가 `corePoolSize`보다 적으면 새 스레드 생성을 시도한다.
2. 그렇지 않으면 큐에 넣기를 시도한다.
3. 큐가 가득 차면 `maximumPoolSize`까지 추가 스레드 생성을 시도한다.
4. 큐에도 못 넣고 스레드도 못 늘리면 거절 정책을 실행한다.

가장 흔한 오해는 'core가 바쁘면 곧바로 max까지 늘어난다'는 것이다. 보통은 큐 수용이 먼저다. 따라서 큰 큐를 두면 max가 남아 있어도 작업들이 오래 기다릴 수 있다.

core 스레드도 기본적으로 미리 전부 생성되는 것은 아니다. 필요할 때 시작하며, 미리 시작하는 별도 API가 있다. keepAlive는 일반적으로 core를 초과한 유휴 스레드에 적용하고, core timeout을 별도 허용할 수도 있다.

## 4. 큐 선택과 기본 팩터리의 주의점

| 선택 | 동작 | 주요 위험/용도 |
|---|---|---|
| ArrayBlockingQueue(N) | 고정 용량 대기 | 큐 크기와 거절 정책을 함께 설계 |
| LinkedBlockingQueue() | 기본 용량이 매우 큼 | 과부하 시 적체와 메모리 증가 |
| SynchronousQueue | 저장 공간 없이 직접 인계 | 수신자가 없으면 추가 스레드/거절 경로 |
| newFixedThreadPool(n) | 고정 worker + 사실상 무제한 큐 | worker는 제한해도 작업 적체는 제한 못 함 |
| newCachedThreadPool() | 직접 인계 + 매우 큰 최대 worker 수 | 느린 I/O가 많으면 스레드 수 급증 가능 |

무제한 큐는 처리량이 부족해도 수용을 계속하므로 오류가 늦게 나타난다. 큐 대기 시간, Heap과 GC가 증가한 뒤 OOM이나 대량 timeout으로 이어질 수 있다.

실무에서는 부하 특성과 거절 동작을 명확히 하기 위해 명시적으로 제한한 구성을 검토한다. 모든 서비스에 같은 풀 크기나 큐 크기를 일괄 적용하지 않는다.

## 5. Java 17에서 포화와 거절 재현하기

아래 설정의 숫자는 실습용이며 운영 권장값이 아니다. worker 두 개를 latch로 점유하고 큐 한 칸을 채우면 네 번째 작업이 거절되는지 확인한다. 임의의 sleep으로 포화를 추측하지 않는다.

```java
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;

public class ThreadPoolDemo {
    public static void main(String[] args) throws Exception {
        AtomicInteger threadIds = new AtomicInteger();
        AtomicInteger completed = new AtomicInteger();
        CountDownLatch twoRunning = new CountDownLatch(2);
        CountDownLatch release = new CountDownLatch(1);
        ThreadFactory names = task -> {
            Thread thread = new Thread(task, "demo-worker-" + threadIds.incrementAndGet());
            thread.setDaemon(false);
            return thread;
        };
        ThreadPoolExecutor pool = new ThreadPoolExecutor(
                1, 2, 30, TimeUnit.SECONDS,
                new ArrayBlockingQueue<>(1), names,
                new ThreadPoolExecutor.AbortPolicy());
        Runnable task = () -> {
            twoRunning.countDown();
            try {
                if (!release.await(10, TimeUnit.SECONDS)) {
                    throw new IllegalStateException("release timeout");
                }
                completed.incrementAndGet();
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
            }
        };
        try {
            pool.execute(task); // core worker 실행
            pool.execute(task); // 큐 한 칸 사용
            pool.execute(task); // 큐 포화 후 max까지 worker 추가
            if (!twoRunning.await(5, TimeUnit.SECONDS)) {
                throw new AssertionError("workers did not start");
            }
            boolean rejected = false;
            try {
                pool.execute(task);
            } catch (RejectedExecutionException expected) {
                rejected = true;
            }
            if (!rejected) {
                throw new AssertionError("saturation was not detected");
            }
            release.countDown();
            pool.shutdown();
            if (!pool.awaitTermination(10, TimeUnit.SECONDS)) {
                throw new AssertionError("graceful shutdown timeout");
            }
            if (completed.get() != 3) {
                throw new AssertionError("accepted tasks were lost");
            }
            System.out.println("ThreadPoolDemo OK: completed=3, rejected=1");
        } finally {
            release.countDown();
            pool.shutdownNow();
            if (!pool.awaitTermination(5, TimeUnit.SECONDS)) {
                throw new AssertionError("workers did not stop");
            }
        }
    }
}
```

성공 시 `ThreadPoolDemo OK: completed=3, rejected=1`이 출력된다. 수락된 작업의 완료와 새 작업의 거절을 함께 검증한다.

## 6. 거절 정책은 업무 정책이다

| 정책 | 동작 | 선택 시 고려 |
|---|---|---|
| AbortPolicy | RejectedExecutionException | 상위 계층이 명시적으로 실패/재시도 처리 |
| CallerRunsPolicy | 종료 전이면 제출한 스레드가 직접 실행 | 제출 속도를 늦출 수 있으나 요청 스레드 지연 |
| DiscardPolicy | 작업을 버림 | 유실 허용 업무가 아니면 위험 |
| DiscardOldestPolicy | 대기 중 가장 오래된 작업을 버리고 재시도 | 과거 작업의 유실과 의존 관계 문제 |

CallerRunsPolicy는 언제나 안전한 backpressure가 아니다. 이벤트 루프나 락을 보유한 스레드에서 호출하면 예상치 못한 블로킹과 경합을 만든다. 풀 종료 후에는 작업을 직접 실행하지 않는 점도 고려한다.

무음 discard 정책과 `submit()`을 조합하면 반환된 Future가 완료되지 않아 기다리는 코드가 멈출 수 있다. 거절 시 실패 신호나 취소를 어떻게 전달할지 명확히 한다.

HTTP 상태 코드, 큐 재전송, 실패 저장 등 상위 대응은 업무에 맞춘다. 무조건 즉시 재시도하면 이미 포화된 풀에 부하를 다시 보낼 수 있다.

## 7. 크기를 정하는 방법

CPU-bound 작업은 유효 CPU 용량과 비슷한 수준을 출발점으로 삼고 실제 처리량과 지연으로 조정한다. 컨테이너의 CPU quota와 경쟁 프로세스도 함께 고려한다.

I/O-bound 작업은 CPU 작업보다 더 많은 스레드로 대기를 겹칠 여지가 있지만, DB/외부 API의 동시 처리 한도를 먼저 확인한다. DB connection이 20개인데 worker만 수백 개로 늘리면 connection 대기만 증가할 수 있다. 반대로 worker가 항상 connection을 쓰는 것도 아니므로 두 풀 크기를 반드시 같게 할 필요는 없다.

Little's Law의 `평균 동시 작업 수 = 평균 도착률 × 평균 체류 시간`은 안정 상태에서 대략적인 자원 수요를 보는 데 사용할 수 있다. 평균값 공식에 p99 시간을 섞거나 유입이 무한히 적체되는 상태에서 그대로 적용하지 않는다.

실제로는 다음을 같이 측정한다.

- 처리량과 p95/p99 응답 시간
- 큐 대기 시간과 실제 작업 실행 시간
- active worker 수, 큐 길이와 거절 수
- CPU 사용, 스레드 수, native stack 메모리와 GC
- DB connection 획득 대기와 외부 호출 지연

큐 길이는 버틸 수 있는 대기 시간과 작업이 붙잡는 메모리를 기준으로 정한다. 요청 크기가 다르면 동일한 작업 개수도 전혀 다른 메모리를 차지할 수 있다.

## 8. timeout, 취소, 예외와 종료

`Future.get(timeout)`은 호출자가 결과를 기다리는 시간만 제한한다. timeout이 발생해도 작업은 계속 실행될 수 있다. 취소가 필요하면 `cancel(true)` 등을 고려하지만 interrupt는 협력적 신호이므로 강제 종료를 보장하지 않는다. DB/HTTP 클라이언트의 실제 I/O timeout도 필요하다.

`execute()` 작업의 처리되지 않은 예외는 worker의 uncaught exception 경로로 드러날 수 있다. `submit()`은 예외를 Future에 보관하므로 `get()`이나 별도 관찰 경로가 없으면 실패가 숨어버릴 수 있다. 두 API의 실패 관찰 방식을 구분한다.

`shutdown()`은 새 제출을 막고 기존 수락 작업을 처리한다. `shutdownNow()`는 대기 작업을 꺼내 반환하고 실행 작업에는 중단을 시도한다. 반환된 미시작 작업의 재처리/취소, 제한된 종료 대기, interrupt 복원 정책을 설계한다.

Java 17의 ExecutorService를 최신 버전 예제처럼 try-with-resources에 넣지 않는다. 애플리케이션이 소유한 풀은 생명주기에서 종료하고, 프레임워크가 소유한 공유 풀은 해당 관리 규약을 따른다.

## 9. Thread Starvation Deadlock

고정 worker 두 개가 각각 부모 작업을 실행하고, 부모들이 같은 풀에 자식 작업을 제출한 뒤 `get()`으로 기다린다고 가정한다. 자식은 큐에서 대기하지만 부모가 worker를 놓지 않으므로 진행할 worker가 없다.

스레드가 `WAITING`이고 CPU가 낮아도 풀 고갈이나 의존 대기일 수 있다. 단순히 풀을 조금 늘리는 것보다 동일 풀 내 중첩 제출과 동기 대기를 제거하거나 실행 구조를 바꾸는 것이 우선이다.

## 10. Spring Boot 3.x에서 연결되는 지점

웹 요청 처리 풀, `@Async`용 업무 풀과 스케줄러 풀을 구분한다. `ThreadPoolTaskExecutor`를 사용하면 core/max/queueCapacity와 거절, 종료 정책을 명시적으로 관리할 수 있다. Spring/Boot의 자동 설정 기본값은 버전과 설정에 따라 달라지므로 현재 애플리케이션의 실제 executor를 확인한다.

프록시 기반 `@Async`는 자기 호출 시 기대한 비동기 실행이 적용되지 않을 수 있다. 비동기 스레드에 원래 트랜잭션과 MDC가 자동 전파된다고 가정하지 않는다. 문맥 전달을 추가한다면 작업 종료 후 정리도 포함한다.

느린 외부 API 업무가 공용 풀을 점유해 중요한 작업을 막는다면 자원 격리를 검토한다. 풀을 분리해도 전체 스레드/connection 예산은 합산해서 관리해야 한다.

## 11. 운영 진단 시나리오

가상 시나리오: CPU는 낮지만 비동기 처리 시간이 길어지고 Heap이 증가한다.

1. 큐 대기와 실행 지연을 나눠 관측한다.
2. thread dump에서 worker가 DB connection, 외부 I/O, 락 중 어디에서 대기하는지 본다.
3. 큐 길이와 증가율, 거절 수, connection 사용률을 함께 본다.
4. 병목 자원의 timeout과 동시 처리 제한을 먼저 조정한다.
5. 제한된 큐와 명시적 거절 응답을 적용하고 과부하/회복 부하로 재검증한다.

큐가 커지는 원인이 느린 downstream이라면 worker 증가가 장애를 키울 수 있다. 처리량뿐 아니라 큐가 정상 수준으로 돌아오는 회복 시간도 본다.

## 12. 면접 질문과 답변

### max를 100으로 두었는데 왜 worker가 늘지 않나요?

core 이후 큐에 계속 들어가고 있을 수 있다. 특히 무제한 큐에서는 큐 포화에 따른 max 확장 경로가 거의 사용되지 않는다.

### 풀 크기를 CPU 코어 수로 고정하면 되나요?

작업의 계산/대기 비율, 컨테이너 CPU, downstream 한도와 응답 기한을 함께 봐야 한다. 코어 수는 출발점이지 보편적인 정답이 아니다.

### 비동기 작업 실패를 어떻게 확인하나요?

Future, 예외 처리기, 실패 지표와 요청 상관 ID를 이용해 완료와 실패를 관찰한다. 제출 성공과 업무 성공을 구분한다.

## 면접 답변 압축

스레드 풀은 작업 제출과 실행을 분리하고 worker 재사용, 동시 실행량과 대기 작업을 관리하는 자원 제어 도구입니다. `ThreadPoolExecutor`는 일반적으로 core까지 스레드를 만들고 이후 큐에 넣으며, 큐가 가득 찼을 때 max까지 확장한 뒤 거절 정책을 적용합니다. 그래서 무제한 큐는 스레드 수를 제한해도 적체와 메모리 사용을 제한하지 못하고 max 설정도 실질적으로 쓰이지 않을 수 있습니다. 저는 작업의 CPU/I/O 특성과 DB connection 및 외부 API 한도를 함께 보고 큐 용량, timeout과 거절 정책을 정합니다. 결과 대기 timeout은 작업 종료를 보장하지 않으므로 실제 I/O 제한, 협력적 취소와 실패 관찰도 필요합니다. 운영에서는 active 수만 보지 않고 큐 대기 시간, 거절 수와 downstream 지연을 함께 측정해 병목과 회복 가능성을 판단하겠습니다.

## 직접 해볼 학습 과제

- 예제 큐를 무제한 큐로 바꾸면 세 번째 작업이 어떤 경로로 들어가는지 예상한다. 기존 latch 실험은 그대로 성공하지 않는 이유도 설명한다.
- 같은 풀의 부모 작업이 자식 Future를 기다리는 고갈 상황을 실행 순서로 적는다.
- 실제 서비스의 DB connection 한도, 업무 풀 수, 큐 용량과 거절 동작을 찾아 기록한다.

## 연결 문서

- [[01-Java-Core/051-Process-vs-Thread|Process vs Thread]]
- [[01-Java-Core/061-Race-Condition|Race Condition]]
- [[01-Java-Core/063-Thread-Safety|Thread Safety]]
- [[01-Java-Core/065-synchronized|synchronized]]
- [[01-Java-Core/037-ConcurrentHashMap|ConcurrentHashMap]]

## 참고 자료

- [ThreadPoolExecutor, Java 17](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html): 큐 수용 순서, 풀 크기와 거절 정책
- [ExecutorService, Java 17](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/ExecutorService.html): 완료, 취소와 종료 계약
- [Executors, Java 17](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/Executors.html): 기본 팩터리의 큐/스레드 특성
- [Spring Framework 6.2 Task Execution](https://docs.spring.io/spring-framework/reference/6.2/integration/scheduling.html): TaskExecutor와 비동기 실행
