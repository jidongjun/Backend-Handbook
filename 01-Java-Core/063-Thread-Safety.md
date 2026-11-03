# Thread Safety

> 스레드 안전성이란 여러 스레드가 동시에 사용해도 객체가 약속한 동작과 불변 조건을 유지하는 성질이다. 어떤 도구를 썼는지보다 공유되는 상태, 작업의 원자성 범위, 결과를 관찰하는 방식이 중요하다.

## 1. 이 장의 학습 목표

Java 17 기준으로 다음 네 가지를 설명한다.

1. 객체의 어떤 상태가 누구에게 공유되는가?
2. 동시에 실행해도 반드시 유지되어야 할 조건은 무엇인가?
3. 그 조건을 지키는 원자성과 가시성은 어디에서 제공되는가?
4. 보장 범위는 객체 하나, JVM 하나, DB 트랜잭션 중 어디까지인가?

문제 순서 재현은 [[01-Java-Core/061-Race-Condition|Race Condition]], 모니터 상세는 [[01-Java-Core/065-synchronized|synchronized]]에서 다룬다. 여기서는 설계와 조합의 안전성에 집중한다.

## 2. 원자성, 가시성, 순서

| 기준 | 물어볼 질문 | 대표 실패 |
|---|---|---|
| 원자성 | 다른 작업이 중간 상태를 관찰하거나 끼어들 수 있는가? | 재고 확인과 차감 사이의 경쟁 |
| 가시성 | 한 스레드가 쓴 상태를 다른 스레드가 올바르게 보는가? | 종료 플래그 변경을 관찰하지 못함 |
| 순서 | 필요한 선행 작업과 후행 작업 관계가 보장되는가? | 초기화 완료 전에 객체 사용 |

세 가지는 서로 연결되지만 같은 의미가 아니다. `volatile` 참조에 새 객체를 대입하면 공개와 읽기에 필요한 순서를 제공할 수 있지만, 객체 내부 리스트의 이후 변경까지 보호하지는 않는다.

또한 정확성이 유지되어도 작업이 영원히 끝나지 않으면 서비스는 쓸 수 없다. 안전성(safety)과 별도로 교착, 기아, 진행 보장(liveness)을 점검한다.

## 3. 불변 조건을 먼저 적는다

예약 시스템의 조건을 예로 들면 다음과 같다.

- 남은 수량은 음수가 될 수 없다.
- 같은 예약 ID는 한 번만 등록된다.
- 예약 성공 수와 차감 수량은 일치한다.

`AtomicInteger` 하나로 남은 수량을 관리하더라도 예약 Map과의 일관성이 자동 보장되지는 않는다. 각 자료구조가 안전하다는 사실만으로 두 구조를 조합한 업무 메서드가 안전해지지 않는다.

객체의 공개 API 단위로 계약을 적으면 락으로 묶을 범위나 DB 트랜잭션이 필요한 이유를 설명하기 쉬워진다.

## 4. 공유를 줄이는 설계

### 스레드 한정과 요청 지역 변수

메서드 안에서 만든 객체를 다른 곳에 공개하지 않으면 동시 접근 자체가 사라진다. 요청별 계산 결과를 Singleton 필드에 임시 저장하지 않고 메서드 지역 변수로 전달하는 방법이 대표적이다.

그러나 지역 변수에 공유 객체의 참조를 넣는다고 그 객체가 독립되지는 않는다. `List<String> local = sharedList`는 여전히 같은 리스트를 가리킨다.

### 불변 객체

완성된 값을 교체하고 기존 값을 변경하지 않으면 읽는 쪽의 판단이 단순해진다. `final` 필드, 생성 중 `this` 노출 금지, 가변 입력의 방어적 복사가 필요하다. 자세한 내용은 [[01-Java-Core/011-Immutable-Object|Immutable Object]]를 참고한다.

### ThreadLocal

스레드별 문맥 보관에는 사용할 수 있지만, 풀 스레드는 여러 요청에서 재사용된다. 요청 종료 시 `remove()` 등 정리가 빠지면 이전 요청의 문맥이 남을 수 있다. 다른 실행 스레드로 넘어가는 비동기 작업의 문맥 전파도 자동으로 해결되지 않는다.

## 5. 안전한 공개와 스냅샷 교체

객체를 안전하게 구성하는 것과 다른 스레드가 사용할 수 있게 공개하는 것을 함께 설계한다. 예를 들어 클래스 초기화, 같은 락, `volatile` 참조, 동시성 컬렉션, Executor 제출 등의 동기화 경계를 이용할 수 있다.

정상 생성된 `final` 필드에는 특별한 초기화 안전성 보장이 있지만, 이것이 모든 가변 필드와 생성 후 변경을 보호한다는 뜻은 아니다. 코드 리뷰에서는 공개 경로를 명시하는 편이 명확하다.

아래는 읽기 빈도가 높은 설정을 불변 스냅샷으로 교체하는 예제다. 관련된 필드를 각각 읽지 않고 동일한 스냅샷 하나에서 읽는다.

```java
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.*;

public class ThreadSafetyDemo {
    record RoutingSnapshot(int version, List<String> endpoints) {
        RoutingSnapshot {
            if (version < 1 || endpoints.isEmpty()) {
                throw new IllegalArgumentException("invalid routing snapshot");
            }
            endpoints = List.copyOf(endpoints);
        }
    }

    static final class RoutingConfig {
        private volatile RoutingSnapshot current =
                new RoutingSnapshot(1, List.of("node-a"));

        RoutingSnapshot snapshot() {
            return current;
        }

        void replace(RoutingSnapshot next) {
            current = java.util.Objects.requireNonNull(next);
        }
    }

    public static void main(String[] args) throws Exception {
        RoutingConfig config = new RoutingConfig();
        RoutingSnapshot old = config.snapshot();
        List<String> source = new ArrayList<>(List.of("node-b"));
        RoutingSnapshot next = new RoutingSnapshot(2, source);
        source.clear();

        ExecutorService workers = Executors.newFixedThreadPool(2);
        CountDownLatch published = new CountDownLatch(1);
        try {
            Future<?> writer = workers.submit(() -> {
                config.replace(next);
                published.countDown();
            });
            Future<RoutingSnapshot> reader = workers.submit(() -> {
                if (!published.await(5, TimeUnit.SECONDS)) {
                    throw new IllegalStateException("publish timeout");
                }
                return config.snapshot();
            });
            writer.get(10, TimeUnit.SECONDS);
            RoutingSnapshot seen = reader.get(10, TimeUnit.SECONDS);
            if (old.version() != 1 || seen.version() != 2
                    || !seen.endpoints().equals(List.of("node-b"))) {
                throw new AssertionError("snapshot invariant failed");
            }
            try {
                seen.endpoints().add("unexpected");
                throw new AssertionError("mutable snapshot");
            } catch (UnsupportedOperationException expected) {
                // List.copyOf()로 반환 컬렉션의 변경도 차단한다.
            }
            System.out.println("ThreadSafetyDemo OK: immutable snapshots");
        } finally {
            workers.shutdownNow();
            if (!workers.awaitTermination(5, TimeUnit.SECONDS)) {
                throw new AssertionError("workers did not stop");
            }
        }
    }
}
```

실습은 방어적 복사, 이전 스냅샷 유지와 새 스냅샷 관찰을 확인한다. latch도 happens-before를 제공하므로 이 실행 결과만으로 `volatile`의 필요성을 실험적으로 증명한 것은 아니다. 실서비스에서는 독자가 latch 없이 읽더라도 `volatile` 참조 읽기/쓰기의 공개 규약을 사용한다.

`replace()`는 전체 교체가 계약이다. 여러 writer가 '현재 버전 + 1'을 계산해서 바꾼다면 갱신 유실이 생길 수 있으므로 락, CAS 또는 버전 비교를 추가해야 한다. 같은 메서드에서 `snapshot()`을 여러 번 호출해 필드를 조합하면 서로 다른 버전을 섞을 수도 있다.

## 6. 도구 선택 기준

| 요구 | 후보 | 추가로 검토할 것 |
|---|---|---|
| 요청 내부 계산 | 지역 변수, 스레드 한정 | 참조가 외부로 유출되지 않는가 |
| 읽기 많은 설정 | 불변 스냅샷 + 안전한 공개 | 교체 비용과 다중 writer 정책 |
| 단일 변수의 원자 변경 | Atomic 계열 | 여러 변수 조건은 별도 |
| 여러 필드의 관계 보호 | 동일 락으로 묶은 임계 구역 | 읽기 경로도 규약을 따르는가 |
| 공유 Map의 한 Key 변경 | ConcurrentHashMap의 원자 API | Value 자체의 가변성 |
| 다중 서버 데이터 무결성 | DB 조건부 갱신, 제약과 트랜잭션 | 재시도, 충돌과 외부 효과 |

안전한 도구를 쓰는 것보다 전체 접근 경로가 하나의 규약을 따르는 것이 중요하다. writer만 락을 잡고 reader가 일반 필드를 무동기화로 읽으면 가시성과 일관성 문제는 남는다.

## 7. Spring Singleton에서 흔히 생기는 문제

서비스 필드에 `lastUserId`, 요청별 검색 조건, 재사용 `StringBuilder`를 보관하면 여러 요청이 같은 상태를 바꿀 수 있다. 사용자 A 응답에 사용자 B 값이 섞이면 단순 성능 문제가 아니라 데이터 격리 문제다.

컨테이너가 빈을 관리한다는 사실이 빈 메서드를 자동 직렬화한다는 뜻은 아니다. 불변 의존성 필드를 주입하고 요청별 상태는 인자와 지역 변수로 전달한다. 꼭 공유해야 하는 상태만 동시성 정책을 별도로 둔다.

Spring 트랜잭션 문맥도 임의의 작업 스레드로 자동 이동한다고 가정하면 안 된다. 비동기 경계에서는 실행 스레드, 예외 처리와 트랜잭션 시작 지점을 확인한다.

## 8. 운영 진단과 비용

가상 시나리오: 설정 리로드 중 일부 요청이 새로운 버전 번호와 이전 서버 목록을 함께 사용한다.

필드를 따로 갱신하는 구조인지 확인하고, 버전과 목록을 한 불변 객체로 묶어 교체한다. 로그에는 요청이 읽은 스냅샷 버전을 한 번 저장해 남긴다. 변경 전후 처리량뿐 아니라 오류율과 값의 일관성을 확인한다.

락을 쓰면 대기와 직렬화 비용이 생기고, 스냅샷 교체는 복사와 GC 비용이 생긴다. ThreadLocal은 풀 스레드의 수명 동안 데이터를 붙잡을 수 있다. CAS도 경합이 심하면 재시도로 CPU를 쓸 수 있다. 어떤 선택도 비용이 0인 것은 아니다.

문제 진단에는 thread dump, JFR, 요청별 로그와 지표를 함께 사용한다. 단일 실행에서 성공했다는 사실과, 설계상 모든 접근이 규약을 따른다는 근거를 구분한다.

## 9. 면접 질문과 답변

### 스레드 안전한 클래스 두 개를 조합하면 전체도 안전한가요?

보장되지 않는다. Map 갱신과 카운터 증가 사이의 관계처럼 두 객체를 묶은 업무 불변 조건은 별도 원자성 경계를 필요로 한다.

### 모든 메서드에 synchronized를 붙이면 충분한가요?

동일 모니터로 필요한 상태를 전부 보호하고 외부에 가변 참조를 노출하지 않는지 봐야 한다. 여러 메서드를 호출하는 업무 흐름, 교착과 다중 인스턴스 문제도 별도다.

### 시니어 관점에서 무엇을 먼저 보나요?

상태의 소유자, 공유 수명, 보호할 불변 조건, 접근 경로, 공개 방식 순서로 살핀다. 정확성을 확보한 다음 실제 병목이 있는 경로만 측정해서 최적화한다.

## 면접 답변 압축

스레드 안전성은 여러 스레드가 동시에 사용해도 객체가 약속한 동작과 불변 조건을 유지하는 성질입니다. 이를 위해 공유 상태의 원자성, 가시성과 필요한 실행 순서를 함께 확인해야 합니다. 저는 먼저 요청별 상태를 지역 변수로 옮기거나 불변 스냅샷으로 만들어 공유 변경을 줄입니다. 변경이 필요하면 단일 변수는 Atomic 연산, 여러 필드의 관계는 같은 락, 한 Map Key는 동시성 컬렉션의 원자 API로 보호합니다. 다만 안전한 객체들을 조합했다고 업무 전체가 원자적이 되지는 않고, JVM 안의 안전성이 다중 서버 데이터 무결성까지 보장하지도 않습니다. 운영에서는 정확성 검증과 함께 락 대기, 복사 비용, 큐 적체를 측정해 처리량과 지연 사이의 균형을 판단하겠습니다.

## 직접 해볼 학습 과제

- 현재 서비스의 공유 필드 하나를 골라 소유자와 변경 경로를 표로 적는다.
- 위 예제에서 두 writer가 버전을 각각 증가시키면 왜 별도 보호가 필요한지 설명한다.
- 불변 설정, 수치 카운터, 두 계좌 이체에 서로 다른 도구를 선택하고 이유를 말한다.

## 연결 문서

- [[01-Java-Core/011-Immutable-Object|Immutable Object]]
- [[01-Java-Core/061-Race-Condition|Race Condition]]
- [[01-Java-Core/065-synchronized|synchronized]]
- [[01-Java-Core/037-ConcurrentHashMap|ConcurrentHashMap]]
- [[01-Java-Core/058-Thread-Pool|Thread Pool]]

## 참고 자료

- [JLS Chapter 17](https://docs.oracle.com/javase/specs/jls/se17/html/jls-17.html): 동기화, happens-before와 final 필드 규칙
- [java.util.concurrent, Java 17](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/package-summary.html): 공개 경계의 메모리 일관성 보장
