# Race Condition

> 실행 순서에 따라 업무 결과가 달라지는 문제를 경쟁 조건이라고 한다. 재고 차감, 중복 생성, 캐시 초기화처럼 '확인한 뒤 변경하는' 코드가 대표적이다. 이 장은 경쟁 조건을 재현하고 보호해야 할 작업 범위를 찾는 데 집중한다.

## 1. 먼저 설명할 수 있어야 하는 것

- `count++`가 한 줄이어도 왜 원자적이지 않은가?
- `volatile`과 `AtomicInteger`는 무엇을 다르게 보장하는가?
- 동시성 컬렉션을 사용했는데도 왜 중복 처리가 발생하는가?
- 애플리케이션 인스턴스가 늘어나면 왜 JVM 락만으로 부족한가?

기준은 Java 17이다. 아래 장애 이야기는 원리 설명을 위한 가상 시나리오이며 실제 운영 성과를 의미하지 않는다.

## 2. 경쟁 조건과 Data Race의 차이

경쟁 조건은 실행 순서에 의존해 프로그램의 올바른 결과가 깨지는 논리적 문제다. Data Race는 Java Memory Model에서 서로 다른 스레드의 충돌하는 메모리 접근이 happens-before로 정렬되지 않은 경우를 뜻한다. 같은 변수에 접근하고 하나 이상이 쓰기인 상황이 해당한다.

일반 필드에 동기화 없이 수행하는 `count++`는 두 문제를 함께 만들 수 있다. 반면 `volatile` 변수의 읽기와 쓰기를 조합해도 전체 증가 연산은 원자적이지 않으므로, Data Race를 없애고도 경쟁 조건은 남을 수 있다.

데이터베이스에서 '중복 없음 확인'과 'INSERT'를 각각 안전하게 실행해도 둘 사이에 다른 요청이 끼어들면 중복이 생긴다. 경쟁 조건은 Java 공유 메모리에만 한정된 문제가 아니다.

## 3. Lost Update가 생기는 순서

`count++`는 논리적으로 읽기, 계산, 쓰기로 나뉜다.

| 순서 | 요청 A | 요청 B | 공유 값 |
|---|---|---|---:|
| 1 | 0을 읽음 | | 0 |
| 2 | | 0을 읽음 | 0 |
| 3 | 1을 기록 | | 1 |
| 4 | | 1을 기록 | 1 |

두 번 증가했지만 최종 값은 1이다. `volatile`은 개별 접근의 가시성과 순서를 제공하지만, 읽기부터 쓰기까지 다른 스레드를 배제하지 않는다.

## 4. Java 17에서 재현하고 수정하기

다음 예제는 `sleep()` 대신 배리어로 두 작업이 모두 이전 값을 읽도록 만든다. 임의의 부하 테스트에 운을 맡기지 않고 잘못된 실행 순서를 의도적으로 구성한다. 비교 대상인 `AtomicInteger`는 증가 전체를 하나의 원자적 연산으로 수행한다.

```java
import java.util.concurrent.*;
import java.util.concurrent.atomic.AtomicInteger;

public class RaceConditionDemo {
    static final class BrokenCounter {
        private volatile int value;

        void increment(CyclicBarrier bothHaveRead) {
            int before = value;
            try {
                bothHaveRead.await(5, TimeUnit.SECONDS);
            } catch (InterruptedException e) {
                Thread.currentThread().interrupt();
                throw new IllegalStateException(e);
            } catch (BrokenBarrierException | TimeoutException e) {
                throw new IllegalStateException(e);
            }
            value = before + 1;
        }
    }

    public static void main(String[] args) throws Exception {
        ExecutorService workers = Executors.newFixedThreadPool(2);
        try {
            BrokenCounter broken = new BrokenCounter();
            CyclicBarrier barrier = new CyclicBarrier(2);
            Future<?> first = workers.submit(() -> broken.increment(barrier));
            Future<?> second = workers.submit(() -> broken.increment(barrier));
            first.get(10, TimeUnit.SECONDS);
            second.get(10, TimeUnit.SECONDS);
            if (broken.value != 1) {
                throw new AssertionError("lost update was not reproduced");
            }

            AtomicInteger fixed = new AtomicInteger();
            Future<?> a = workers.submit(() -> { fixed.incrementAndGet(); });
            Future<?> b = workers.submit(() -> { fixed.incrementAndGet(); });
            a.get(10, TimeUnit.SECONDS);
            b.get(10, TimeUnit.SECONDS);
            if (fixed.get() != 2) {
                throw new AssertionError("atomic increment failed");
            }
            System.out.println("RaceConditionDemo OK: broken=1, fixed=2");
        } finally {
            workers.shutdownNow();
            if (!workers.awaitTermination(5, TimeUnit.SECONDS)) {
                throw new AssertionError("workers did not stop");
            }
        }
    }
}
```

예상 출력은 `RaceConditionDemo OK: broken=1, fixed=2`다. 두 `Future.get()`은 작업 완료와 결과 관찰을 위한 동기화도 제공한다.

실험의 범위는 '증가 결과 유실'이다. 이 예제가 CPU 캐시의 실제 배치나 모든 가능한 메모리 재정렬을 관측하는 것은 아니다.

## 5. Check-Then-Act와 원자성 경계

다음은 자주 등장하는 업무 패턴이다.

| 업무 | 잘못 보호한 범위 | 보호해야 하는 전체 작업 |
|---|---|---|
| 재고 차감 | 재고 조회만 락 | 재고 확인과 차감 |
| 최초 생성 | 존재 여부 조회만 안전 | 존재 확인과 생성 |
| 카운터 | 읽기와 쓰기를 각각 Atomic API로 호출 | 읽기-수정-쓰기 전체 |
| 이체 | 계좌별 값을 따로 갱신 | 잔액 조건과 두 계좌 갱신 |

`AtomicInteger.get()` 다음 `set(old + 1)`을 호출하면 원래 문제를 다시 만든다. `incrementAndGet()` 또는 조건을 포함한 CAS 루프처럼 필요한 작업을 묶어야 한다. 여러 필드의 관계는 개별 Atomic 변수만으로 보호되지 않는다.

`ConcurrentHashMap.containsKey()` 후 `put()`도 마찬가지다. 한 Key의 최초 등록에는 `putIfAbsent()`를 쓸 수 있지만, DB INSERT까지 자동으로 원자화되지는 않는다. 자세한 API 선택은 [[01-Java-Core/037-ConcurrentHashMap|ConcurrentHashMap]]을 참고한다.

## 6. 해결 방법을 선택하는 순서

1. 공유 가변 상태를 없앨 수 있는지 확인한다. 요청 지역 변수와 불변 입력을 우선 검토한다.
2. 하나의 JVM에서 함께 바뀌어야 하는 상태라면 동일한 락으로 전체 조건과 변경을 보호한다.
3. 단일 수치 갱신에는 Atomic 연산, 한 Map Key에는 해당 컬렉션의 원자 API를 검토한다.
4. 여러 인스턴스가 DB 데이터를 변경하면 DB 제약, 조건부 UPDATE, 낙관적/비관적 락을 검토한다.
5. 외부 결제와 메시지 재전송에는 멱등성 Key와 상태 전이까지 설계한다.

DB 재고는 예를 들어 `UPDATE stock SET quantity = quantity - :n WHERE id = :id AND quantity >= :n`처럼 조건을 변경문에 포함하고 영향받은 행 수를 확인할 수 있다. `:n > 0` 검증과 재시도 정책은 별도 필요하다. 여러 테이블의 업무 불변 조건은 해당 트랜잭션과 격리 수준에서 다시 판단한다.

중복 등록에는 UNIQUE 제약과 충돌 처리도 필요하다. 트랜잭션을 붙이는 것만으로 모든 check-then-act가 직렬화되지는 않는다.

## 7. JVM 락과 분산 환경의 경계

Spring Singleton은 일반적으로 해당 컨테이너 안에서 공유되는 객체다. 서버 A의 `synchronized`는 서버 B의 요청을 막지 못한다. 같은 JVM에서도 서로 다른 인스턴스의 락을 쓰면 보호되지 않는다.

분산 락은 추가 선택지지만, lease 만료와 장시간 정지 후의 오래된 작업 실행까지 고려해야 한다. DB의 조건부 변경이나 고유 제약으로 해결되는 문제인지 먼저 확인한다. 락의 이름보다 실제 데이터의 최종 쓰기를 누가 통제하는지가 중요하다.

## 8. 운영 진단: 중복 쿠폰 발급 시나리오

가정: 같은 사용자가 동시에 요청했을 때 쿠폰이 두 개 생성된다.

1. 요청 ID, 사용자 ID, 쿠폰 ID, 처리 인스턴스를 묶어 타임라인을 만든다.
2. 두 요청이 모두 '없음'을 조회한 뒤 각각 생성했는지 확인한다.
3. DB 고유 제약, 트랜잭션 범위와 격리 수준을 확인한다.
4. UNIQUE 제약과 충돌 시 기존 결과 반환 등 업무 정책을 적용한다.
5. 동시 요청, 재시도, 다중 인스턴스 조건으로 회귀 검증한다.

가끔 발생한다는 이유로 네트워크 재시도만 원인으로 단정하지 않는다. 재시도는 경쟁을 늘릴 수 있지만, 실제 중복을 허용한 원자성 경계를 찾아야 한다.

## 9. 검증과 성능의 주의점

일반적인 멀티스레드 테스트가 수천 번 성공해도 경쟁 조건이 없다는 증명은 아니다. 배리어와 latch로 문제 순서를 구성하고, 수정 코드가 지켜야 할 불변 조건을 검증한다. 스트레스 검증이 필요하면 OpenJDK jcstress 같은 도구를 추가로 검토한다.

락을 넓히면 정확성을 얻기 쉽지만 직렬화와 대기가 증가한다. 먼저 정확한 보호 범위를 정한 뒤 락 경합, 처리량과 p95/p99 지연을 측정한다. DB/외부 I/O를 무심코 임계 구역 안에 넣으면 장애가 길게 전파될 수 있다.

## 10. 면접 질문과 후속 질문

### volatile이면 증가도 안전한가요?

개별 읽기와 쓰기의 가시성은 제공하지만 증가 전체의 원자성은 보장하지 않는다. 배리어로 같은 이전 값을 읽게 하면 위 예제처럼 유실을 재현할 수 있다.

### ConcurrentHashMap을 쓰면 경쟁 조건이 사라지나요?

해당 컬렉션이 제공하는 원자 연산 범위 안에서만 그렇다. 여러 메서드의 조합, 가변 Value 내부, 여러 Key에 걸친 불변 조건은 별도다.

### 실무에서 어떻게 해결했는지 물으면요?

본인 경험이 있다면 문제 증상, 동시에 실행된 순서, 보호가 빠진 범위, 대안, 검증 근거 순서로 설명한다. 경험이 없다면 위 실습을 재현 실험이라고 구분해서 말한다.

## 면접 답변 압축

경쟁 조건은 여러 작업의 실행 순서에 따라 업무 결과가 달라져 정확성이 깨지는 문제입니다. 대표적으로 재고 확인 후 차감이나 카운터의 읽기-수정-쓰기 사이에 다른 요청이 끼어들면 갱신 유실이나 중복 처리가 발생합니다. `volatile`은 개별 접근의 가시성을 제공해도 복합 연산을 원자화하지 않으므로 Atomic 연산이나 같은 락으로 전체 조건과 변경을 보호해야 합니다. 동시성 컬렉션도 여러 API 호출을 자동으로 하나의 업무 연산으로 묶지는 않습니다. 여러 서버가 공유하는 DB라면 JVM 락을 넘어 조건부 UPDATE, 고유 제약과 트랜잭션 경계를 검토합니다. 저는 먼저 지켜야 할 불변 조건과 경쟁 순서를 재현하고, 수정 후 정확성과 경합 비용을 함께 확인하겠습니다.

## 직접 해볼 학습 과제

- 배리어가 없는 일반 `count++` 실험과 위 재현 예제의 차이를 설명한다.
- Atomic 변수 두 개로 만든 이체에서 전체 잔액 조건이 왜 자동 보호되지 않는지 적는다.
- 쿠폰 발급을 서버 두 대에서 처리한다고 가정하고 UNIQUE 제약 충돌 응답을 설계한다.

## 연결 문서

- [[01-Java-Core/063-Thread-Safety|Thread Safety]]: 공유 범위와 불변 조건을 기준으로 안전성 설계
- [[01-Java-Core/065-synchronized|synchronized]]: 같은 모니터로 임계 구역 보호
- [[01-Java-Core/037-ConcurrentHashMap|ConcurrentHashMap]]: 컬렉션의 원자 API와 보장 경계
- [[01-Java-Core/058-Thread-Pool|Thread Pool]]: 동시 실행량과 과부하 제어

## 참고 자료

- [JLS 17.4: Memory Model](https://docs.oracle.com/javase/specs/jls/se17/html/jls-17.html#jls-17.4): Data Race와 happens-before의 명세 정의
- [AtomicInteger, Java 17](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/atomic/AtomicInteger.html): 단일 변수의 원자적 갱신
- [OpenJDK jcstress](https://github.com/openjdk/jcstress): 동시성 스트레스 검증 도구
