# synchronized

> `synchronized`는 같은 객체의 모니터를 사용하는 코드 사이에 상호 배제를 제공하고, 락 해제와 이후 획득 사이에 메모리 가시성을 보장하는 Java 동기화 문법이다. 핵심은 키워드 자체보다 '어떤 객체를 잠그고, 어떤 조건과 변경을 함께 보호하는가'다.

## 1. 이 장의 범위

Java 17의 언어 보장과 HotSpot 구현 최적화를 구분한다. 요청 하나의 임계 구역 보호부터 읽기 가시성, 락 객체 선택, 운영 경합 진단까지 다룬다. JVM 하나를 넘어서는 DB 무결성은 별도 경계다.

문제를 먼저 재현하려면 [[01-Java-Core/061-Race-Condition|Race Condition]], 공유 상태 설계는 [[01-Java-Core/063-Thread-Safety|Thread Safety]]를 참고한다.

## 2. 같은 모니터로 보호해야 한다

모든 Java 객체에는 동기화에 사용할 수 있는 모니터가 연결된다. 한 스레드가 모니터를 소유하면 같은 모니터를 획득하려는 다른 스레드는 기다린다.

| 문법 | 잠그는 대상 | 주의점 |
|---|---|---|
| 인스턴스 synchronized 메서드 | 수신 객체인 `this` | 다른 인스턴스는 다른 락 |
| static synchronized 메서드 | 선언 클래스의 `Class` 객체 | 인스턴스 락과 별개 |
| synchronized(lock) 블록 | 표현식으로 지정한 객체 | 접근 경로마다 같은 객체 필요 |

`new Object()`를 호출할 때마다 잠그거나 요청마다 다른 서비스 인스턴스를 잠그면 서로 배제하지 못한다. 같은 값의 문자열이라고 락 대상으로 사용하지도 않는다. intern된 문자열, 공개 객체, 박싱된 값은 의도하지 않은 코드와 락을 공유할 수 있다.

보통 `private final Object lock`을 두면 외부 코드가 임의로 같은 모니터를 잡는 일을 줄일 수 있다. `final`은 락 참조가 중간에 바뀌는 것도 막는다.

## 3. 원자성과 가시성

두 성질을 함께 이해한다.

- 상호 배제: 동일 모니터를 따르는 스레드끼리는 임계 구역을 겹쳐 실행하지 않는다.
- happens-before: 모니터 unlock 이전 작업은 이후 같은 모니터를 lock한 스레드의 작업에 선행한다.

writer만 락을 잡고 reader는 일반 필드를 그대로 읽으면 이 규약이 완성되지 않는다. 읽기에도 같은 락을 사용하거나 별도의 올바른 공개/가시성 설계를 해야 한다.

락을 잡았다는 이유로 그 객체의 모든 필드 접근이 JVM에서 자동 차단되는 것도 아니다. 락을 사용하지 않은 코드는 그대로 실행될 수 있다. 협력하는 모든 접근 경로가 같은 규칙을 따라야 한다.

## 4. 재고 확인과 차감을 함께 보호하기

다음은 단일 JVM 안에서 공유하는 메모리 재고 예제다. 같은 `Inventory` 인스턴스를 사용하고, 조건 확인과 변경을 하나의 임계 구역으로 묶는다.

```java
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;

public class SynchronizedDemo {
    static final class Inventory {
        private final Object lock = new Object();
        private int remaining;

        Inventory(int quantity) {
            if (quantity < 0) {
                throw new IllegalArgumentException("negative quantity");
            }
            remaining = quantity;
        }

        boolean reserve(int quantity) {
            if (quantity <= 0) {
                throw new IllegalArgumentException("quantity must be positive");
            }
            synchronized (lock) {
                if (remaining < quantity) {
                    return false;
                }
                remaining -= quantity;
                return true;
            }
        }

        int remaining() {
            synchronized (lock) {
                return remaining;
            }
        }
    }

    public static void main(String[] args) throws Exception {
        Inventory inventory = new Inventory(10);
        AtomicInteger successful = new AtomicInteger();
        ExecutorService workers = Executors.newFixedThreadPool(8);
        CountDownLatch start = new CountDownLatch(1);
        try {
            List<Future<?>> results = new ArrayList<>();
            for (int i = 0; i < 50; i++) {
                results.add(workers.submit(() -> {
                    if (!start.await(5, TimeUnit.SECONDS)) {
                        throw new IllegalStateException("start timeout");
                    }
                    if (inventory.reserve(1)) {
                        successful.incrementAndGet();
                    }
                    return null;
                }));
            }
            start.countDown();
            for (Future<?> result : results) {
                result.get(10, TimeUnit.SECONDS);
            }
            if (successful.get() != 10 || inventory.remaining() != 0) {
                throw new AssertionError("inventory invariant failed");
            }
            System.out.println("SynchronizedDemo OK: successes=10, remaining=0");
        } finally {
            start.countDown();
            workers.shutdownNow();
            if (!workers.awaitTermination(5, TimeUnit.SECONDS)) {
                throw new AssertionError("workers did not stop");
            }
        }
    }
}
```

검증할 것은 실행 순서가 아니라 '성공은 정확히 10번, 재고는 0'이라는 불변 조건이다. 테스트의 작업 수는 고정되어 있으며 여기의 `newFixedThreadPool()`은 작은 실습용이다. 운영에서의 큐 제한은 [[01-Java-Core/058-Thread-Pool|Thread Pool]]에서 다룬다.

재고가 DB에 있다면 이 메모리 객체와 DB 상태가 하나가 되는 것은 아니다. 여러 JVM의 DB 변경을 보호하려면 조건부 UPDATE, DB 락과 트랜잭션을 별도로 설계해야 한다.

## 5. 재진입과 예외

모니터 락은 재진입 가능하다. 한 스레드가 이미 소유한 락을 같은 스레드가 다시 획득할 수 있으므로, 동일 객체의 synchronized 메서드가 다른 synchronized 메서드를 호출해도 자기 자신 때문에 교착하지 않는다.

정상 반환, `return`, 예외 등으로 블록을 빠져나갈 때 모니터는 해제된다. 하지만 이미 바꾼 데이터가 자동으로 롤백되지는 않는다. 필드 A를 바꾼 뒤 예외가 나서 필드 B 갱신이 빠지면 불변 조건이 깨질 수 있다. 변경 전 검증과 예외 시 일관성까지 설계한다.

## 6. wait, notify와 sleep

| 연산 | 모니터 소유 필요 | 락 해제 | 실무 주의 |
|---|---|---|---|
| `Object.wait()` | 해당 객체의 모니터 필요 | 해당 모니터 해제 후 반환 전 재획득 | 조건을 while로 재검사 |
| `notify()` / `notifyAll()` | 해당 객체의 모니터 필요 | 호출 즉시 해제하지 않음 | 통지를 받아도 다시 락 획득 필요 |
| `Thread.sleep()` | 필요 없음 | 가진 모니터를 해제하지 않음 | 락 내부 sleep은 다른 요청을 지연시킴 |

`wait()`는 함께 잡고 있던 다른 객체의 모니터까지 모두 해제하지 않는다. spurious wakeup이나 다른 소비자의 선점이 가능하므로 `if` 한 번으로 조건을 확인해서는 안 된다.

실무의 생산자-소비자에는 직접 wait/notify 프로토콜을 만들기 전에 BlockingQueue 같은 검증된 추상화를 검토한다.

## 7. 다른 도구와의 비교

| 도구 | 주요 보장/기능 | 선택 시 경계 |
|---|---|---|
| synchronized | 모니터 상호 배제와 가시성, 자동 해제 | 획득 시간 제한과 공정성 보장 없음 |
| volatile | 읽기/쓰기 가시성과 순서 | 복합 연산 원자성 없음 |
| Atomic 계열 | 특정 변수의 원자 연산 | 여러 상태의 불변 조건은 별도 |
| ReentrantLock | tryLock, interruptible 획득, Condition 등 | 반드시 finally에서 unlock |

모니터 획득 대기 중 `interrupt()`를 호출해도 획득 시도가 `InterruptedException`으로 중단되는 것은 아니다. 반면 `wait()`는 인터럽트 가능한 대기다. 응답 기한이 중요한 경로라면 이 차이가 도구 선택에 영향을 준다.

기본 monitor는 먼저 기다린 스레드가 반드시 먼저 획득하는 공정성을 보장하지 않는다. 공정성이 필요하더라도 실제 처리량과 지연 비용을 함께 검토한다.

## 8. 바이트코드와 HotSpot 구현의 구분

일반적인 synchronized 블록은 `monitorenter`와 예외 경로까지 포함한 `monitorexit`로 표현된다. synchronized 메서드는 메서드 플래그 `ACC_SYNCHRONIZED`로 표시될 수 있어, 두 명령어가 메서드 본문에 반드시 보이는 것은 아니다.

락 제거, 락 병합 같은 최적화와 객체 헤더 표현은 JVM 구현 및 실행 조건에 따른다. 오래된 biased locking 설명을 Java 17의 모든 실행에 그대로 대입해서는 안 된다. '항상 OS mutex를 호출하므로 느리다'는 단정도 피한다.

언어 계약은 상호 배제와 메모리 순서이며, 실제 비용은 경합과 임계 구역 길이, JIT 최적화 여부에 따라 측정해야 한다.

## 9. 운영 장애: 느린 외부 호출을 락 안에서 실행

가상 시나리오: 재고 서비스가 전역 락을 잡은 채 외부 API를 호출하고, 외부 응답이 늦어져 요청들이 `BLOCKED`에 쌓인다.

1. `jcmd <pid> Thread.print -l`을 시간 간격을 두고 수집한다.
2. 같은 모니터를 기다리는 스레드와 소유 스레드를 연결한다.
3. 소유자가 외부 I/O, DB connection 대기 또는 긴 계산에 머무는지 확인한다.
4. 대기 시간, HTTP 지연과 풀 사용량을 함께 비교한다.
5. 느린 작업을 분리할 경우 결과 적용 시 버전과 상태를 재확인하도록 설계한다.

단순히 락 밖으로 코드를 옮기면 다시 경쟁 조건을 만들 수 있다. '락 안에서 상태를 읽고 밖에서 I/O 후 돌아와 반영'하는 흐름에는 그 사이 상태 변경을 검증하는 정책이 필요하다.

두 개 이상의 락을 중첩 획득한다면 획득 순서를 일관되게 하거나 구조를 단순화한다. 락 순서를 반대로 잡는 코드가 있으면 교착할 수 있다.

## 10. 면접 질문과 후속 질문

### synchronized는 원자성만 보장하나요?

같은 모니터를 따르는 임계 구역의 상호 배제뿐 아니라 unlock 이후 같은 모니터를 획득한 스레드에 대한 가시성도 제공한다.

### static 메서드와 인스턴스 메서드가 서로 막나요?

일반적으로 락 대상이 다르므로 그렇지 않다. 전자는 해당 `Class` 객체, 후자는 해당 인스턴스의 모니터를 사용한다. 명시적으로 동일 객체를 잠근 경우인지는 실제 코드를 봐야 한다.

### 락 범위는 작을수록 좋은가요?

보호해야 할 불변 조건을 끊지 않는 범위에서 줄인다. 확인과 변경을 분리하면 대기는 줄어도 정확성이 깨질 수 있다.

## 면접 답변 압축

`synchronized`는 객체 모니터를 통해 같은 락을 사용하는 코드의 상호 배제와 메모리 가시성을 보장합니다. 인스턴스 메서드는 `this`, static 메서드는 선언 클래스의 `Class` 객체를 잠그므로 두 락은 구분해야 합니다. 같은 모니터의 해제와 이후 획득 사이에는 happens-before가 생겨 앞선 변경을 올바르게 관찰할 수 있습니다. 재고처럼 확인과 변경이 함께 안전해야 하는 업무는 전체 연산을 하나의 임계 구역으로 묶고 읽는 경로도 같은 규약을 따라야 합니다. 다만 JVM 내부 락이므로 여러 서버의 DB 갱신까지 보호하지 않으며, 예외 발생 시 락은 해제해도 데이터는 자동 롤백하지 않습니다. 운영에서는 락 안의 외부 I/O와 긴 작업을 점검하고 thread dump로 소유자와 대기자를 찾아 경합 원인을 확인하겠습니다.

## 직접 해볼 학습 과제

- 예제에서 요청마다 새 `Inventory`를 만들면 공동 재고 보호가 왜 사라지는지 설명한다.
- `remaining()`의 락을 제거할 경우 어떤 계약을 잃는지 적는다.
- static 락과 인스턴스 락을 각각 사용한 두 메서드의 상호 배제 여부를 예상한다.

## 연결 문서

- [[01-Java-Core/061-Race-Condition|Race Condition]]
- [[01-Java-Core/063-Thread-Safety|Thread Safety]]
- [[01-Java-Core/037-ConcurrentHashMap|ConcurrentHashMap]]
- [[01-Java-Core/058-Thread-Pool|Thread Pool]]
- [[01-Java-Core/005-Object-Class|Object Class]]

## 참고 자료

- [JLS 17.1: Synchronization](https://docs.oracle.com/javase/specs/jls/se17/html/jls-17.html#jls-17.1): 모니터 소유, 재진입과 해제 규칙
- [Object, Java 17](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html): wait/notify API 계약
- [JVMS monitorenter](https://docs.oracle.com/javase/specs/jvms/se17/html/jvms-6.html#jvms-6.5.monitorenter): 모니터 명령어
