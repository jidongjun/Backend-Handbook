# ConcurrentHashMap

> `ConcurrentHashMap`은 여러 스레드가 같은 Map을 읽고 갱신할 때 사용할 수 있는 동시성 컬렉션이다. 한 Key에 대한 원자적 연산을 제공하지만 여러 메서드를 묶은 업무, 여러 Key의 관계, Value 객체 내부까지 자동으로 안전하게 만들지는 않는다.

## 1. 학습 목표와 기준

Java 17 API 계약을 기준으로 사용법과 보장 범위를 설명한다. 내부 구조 설명은 OpenJDK 17 계열 구현을 참고한 것이며 모든 Java 구현의 영구 API 계약은 아니다.

기본 해시 구조와 Key 계약은 [[01-Java-Core/031-HashMap|HashMap]], 경쟁 순서 재현은 [[01-Java-Core/061-Race-Condition|Race Condition]]에서 이어진다.

이 장을 읽고 'HashMap 대신 사용하면 안전하다'에서 멈추지 않고, **내 업무의 원자성 범위가 이 Map의 보장 안에 들어오는가**를 판단해야 한다.

## 2. 무엇을 보장하는가

| 작업/상태 | 제공하는 성질 | 자동 보장하지 않는 것 |
|---|---|---|
| get/put/remove | 동시 접근 시 Map 구조의 안전성 | 여러 호출을 묶은 업무 원자성 |
| putIfAbsent | 특정 Key에 값이 없을 때 등록을 원자적으로 판단 | 외부에서 미리 수행한 생성 부작용 |
| compute/merge | 해당 Key의 읽기-수정-쓰기 원자성 | 다른 Key/DB와의 트랜잭션 |
| 순회 | 갱신과 공존 가능한 weakly consistent 조회 | Map 전체의 동일 시점 스냅샷 |
| 저장된 Value | 참조를 Map 안에 안전하게 저장/전달 | Value 내부의 이후 가변 상태 보호 |

`get()`은 일반적으로 블로킹하지 않는다. 해당 Key에 대한 업데이트와 그 결과를 반환하는 non-null 조회 사이에는 happens-before가 있다. 그러나 `clear()`나 `putAll()`을 여러 Key에 대한 단일 트랜잭션으로 관찰하는 것은 아니다.

## 3. OpenJDK 17의 내부 구조

버킷 배열과 연결 노드, 충돌이 많은 버킷의 트리 구조를 사용한다는 점은 HashMap과 연결된다. 동시 접근 처리는 다음처럼 나누어 이해한다.

1. 조회는 공개된 테이블과 노드를 적절한 메모리 접근 규약으로 읽는다.
2. 비어 있는 버킷에 대한 삽입에는 CAS가 사용될 수 있다.
3. 기존 버킷의 갱신은 버킷 단위 동기화와 상태 재검사를 이용한다.
4. 확장 중인 버킷은 전달 노드 등으로 새 테이블 접근을 안내하고 여러 스레드가 전송을 도울 수 있다.
5. 크기 카운팅도 하나의 전역 락에 모든 변경을 모으지 않도록 구성된다.

따라서 '모든 연산이 lock-free다' 또는 'Java 17도 고정 Segment 락을 쓴다'는 설명은 맞지 않는다. 과거 구현과 현재 구현을 구분한다. 같은 버킷에 대한 갱신이 몰리거나 매핑 함수가 오래 걸리면 경합이 생길 수 있다.

세부 필드와 임계값을 암기하기보다 API의 원자성, 조회의 특성, 락 경합 범위를 먼저 이해한다.

## 4. containsKey 후 put이 위험한 이유

아래 두 호출은 각각 안전해도 전체가 하나의 원자 연산은 아니다.

```text
요청 A: containsKey(K) -> false
요청 B: containsKey(K) -> false
요청 A: 생성 작업 -> put(K, A)
요청 B: 생성 작업 -> put(K, B)
```

값이 덮어써질 수 있고, 생성 작업이 외부 결제나 DB INSERT라면 이미 두 번 수행되었을 수 있다. `putIfAbsent()`는 Map 등록 경쟁을 해결하지만 호출 전에 수행한 외부 부작용을 되돌리지는 않는다.

업무 중복 방지에는 DB 고유 제약, 멱등성 Key와 상태 전이도 검토한다. Map 하나는 해당 JVM 안의 상태이며 재시작하면 사라진다.

## 5. 원자 API 선택

| API | 사용 상황 | 주의점 |
|---|---|---|
| putIfAbsent(k, v) | 값이 없을 때만 등록 | v 생성은 호출 전에 이미 실행됨 |
| computeIfAbsent(k, f) | 없을 때 짧은 계산으로 값 생성 | null 반환/예외/제거 후에는 다시 계산 가능 |
| compute(k, f) | 존재 여부를 포함한 한 Key 갱신 | 함수가 null을 반환하면 매핑 제거 |
| merge(k, v, f) | 누적 값 합치기 | 기존 값이 없으면 v 사용, null 결과는 제거 |
| replace(k, old, next) | 기대한 값일 때만 변경 | 실패 후 재시도 정책 필요 |
| remove(k, expected) | 기대한 매핑일 때만 제거 | 오래된 요청이 새 값을 지우는 것 방지 |

`computeIfAbsent()`의 전체 호출은 원자적으로 처리되지만 '애플리케이션 생애 동안 Key당 딱 한 번'이라는 보장은 아니다. 함수가 실패하거나 null을 반환하거나 매핑이 제거되면 이후 호출에서 다시 실행할 수 있다.

매핑 함수는 짧고 단순하게 두며 같은 Map의 다른 매핑을 변경하는 로직도 피한다. 재귀 업데이트는 예외나 진행 문제로 이어질 수 있다. 느린 네트워크 호출을 넣으면 해당 갱신과 경쟁하는 작업이 오래 대기할 수 있다.

## 6. Java 17 원자 누적 실습

다음은 정확한 횟수 합계에는 `merge()`를 사용하고, 모니터링용 빈도 집계에는 `LongAdder`를 사용하는 예제다. 작업 완료 후 결과를 검증하므로 `LongAdder.sum()`을 갱신과 동시인 순간의 정확한 스냅샷으로 해석하지 않는다.

```java
import java.util.ArrayList;
import java.util.List;
import java.util.concurrent.*;
import java.util.concurrent.atomic.LongAdder;

public class ConcurrentHashMapDemo {
    public static void main(String[] args) throws Exception {
        ConcurrentHashMap<String, Integer> counts = new ConcurrentHashMap<>();
        ConcurrentHashMap<String, LongAdder> metrics = new ConcurrentHashMap<>();
        ExecutorService workers = Executors.newFixedThreadPool(4);
        try {
            List<Future<?>> results = new ArrayList<>();
            for (int i = 0; i < 200; i++) {
                results.add(workers.submit(() -> {
                    counts.merge("orders", 1, Integer::sum);
                    metrics.computeIfAbsent("orders", key -> new LongAdder())
                            .increment();
                }));
            }
            for (Future<?> result : results) {
                result.get(10, TimeUnit.SECONDS);
            }
            if (counts.get("orders") != 200
                    || metrics.get("orders").sum() != 200) {
                throw new AssertionError("count mismatch");
            }

            String previous = new ConcurrentHashMap<String, String>()
                    .putIfAbsent("key", "value");
            if (previous != null) {
                throw new AssertionError("unexpected previous value");
            }
            System.out.println("ConcurrentHashMapDemo OK: counts=200, metrics=200");
        } finally {
            workers.shutdownNow();
            if (!workers.awaitTermination(5, TimeUnit.SECONDS)) {
                throw new AssertionError("workers did not stop");
            }
        }
    }
}
```

위의 작은 고정 작업 실습은 합계 유실 여부를 확인한다. 운영에서 `Integer` 카운트의 범위와 overflow, 키 개수 증가와 제거 정책은 별도로 설계한다.

`LongAdder`를 Map에서 제거/교체하는 동작과 증가를 경쟁시키면 제거된 adder에 증가할 수 있다. 자주 바뀌는 등록 상태나 정확한 정산/재고에는 예제의 메트릭 패턴을 그대로 적용하지 않는다.

## 7. Value가 ArrayList라면 안전한가

`map.computeIfAbsent(key, k -> new ArrayList<>()).add(value)`에서 리스트의 최초 등록은 안전하다. 하지만 반환된 같은 ArrayList를 여러 스레드가 동시에 변경하는 `.add()`는 Map 밖에서 수행된다.

대안은 요구사항에 따라 선택한다.

- Value를 불변 목록으로 두고 `compute()` 안에서 새 목록으로 교체한다. 목록이 크면 복사 비용을 본다.
- Value를 동시성 큐처럼 필요한 연산을 보장하는 타입으로 둔다.
- 같은 락으로 해당 Value의 읽기/변경 전체를 보호하고 외부 노출을 제한한다.

`compute()` 안에서 리스트를 변경해도 외부 코드가 그 리스트를 직접 읽거나 수정하면 전체 안전성은 깨질 수 있다. 내부 참조가 어디로 나가는지까지 확인해야 한다.

## 8. null, 순회, size의 의미

Key와 Value 모두 null을 허용하지 않는다. 따라서 `get()`의 null은 해당 조회에서 매핑을 찾지 못했다는 의미로 사용할 수 있다. 다만 직후 다른 요청이 값을 넣을 수 있으므로 check-then-act의 근거가 되지는 않는다.

순회자는 weakly consistent다. 동시 갱신 때문에 `ConcurrentModificationException`을 던지지 않지만 모든 항목을 하나의 동일 시점으로 읽는 스냅샷은 아니다.

`size()`를 조회한 뒤 임계값 미만이면 등록하는 방식은 원자적인 용량 제한이 아니다. 정확한 예약 수 제한에는 별도의 원자적 허가/상태 관리가 필요하다. 두 Key 합계처럼 Map 전체에 대한 불변 조건도 자체적으로 보호되지 않는다.

## 9. synchronizedMap과 비교

`Collections.synchronizedMap()`은 래퍼의 모니터를 통해 기본 접근을 직렬화한다. 전체 순회나 복합 연산에는 래퍼 객체에 대한 추가 동기화 규약이 필요하다.

ConcurrentHashMap은 단일 전역 모니터로 모든 접근을 보호하는 구조가 아니다. 따라서 `synchronized(map)`을 잡는다고 다른 스레드의 `map.put()`까지 차단되지는 않는다. Map 전체에 걸친 일관된 업무를 위해 외부 락을 둔다면 관련된 모든 접근이 같은 규약을 따라야 한다.

일반적인 요청 지역 Map에는 HashMap이 충분하다. 공유 변경이 필요할 때 ConcurrentHashMap을 선택하고, 순서, 전체 스냅샷, 만료/퇴출이 요구되면 그 요구까지 충족하는 별도 설계를 검토한다.

## 10. 운영 장애 시나리오와 진단

아래는 실제 사건이 아닌 진단 연습용 예시다.

| 증상 | 원인 후보 | 확인/대응 |
|---|---|---|
| 일부 Key 요청만 지연 | 비싼 compute 함수, 버킷 경합 | thread dump/JFR로 함수와 대기 확인 |
| Heap이 계속 증가 | 사용자 입력을 무제한 Key로 저장 | Key 수, retained size, TTL/용량 정책 확인 |
| 등록 중복/횟수 유실 | 여러 API 조합 또는 가변 Value | 원자성 범위와 접근 경로 추적 |
| 재시작 후 중복 실행 | 메모리 Map을 영구 멱등성 저장소로 사용 | DB 제약과 영구 상태 설계 |

ConcurrentHashMap 자체에는 TTL이나 자동 용량 퇴출 정책이 없다. 단순히 동시성 Map으로 바꾸는 것으로 메모리 문제가 해결되지는 않는다. Key의 불변성과 equals/hashCode 계약도 여전히 필요하다.

측정할 지표는 Key 수, 증가 속도, 갱신/조회 비율, 함수 실행 시간, 지연 분포와 GC다. 특정 경쟁 Key가 있는 부하와 균등한 Key 부하를 구분해서 확인한다.

## 11. 면접 질문과 답변

### get은 락을 잡나요?

일반적인 조회는 블로킹 없이 수행되도록 설계되어 있다. 그렇다고 모든 갱신과 확장까지 lock-free라는 의미는 아니다.

### computeIfAbsent로 외부 API 중복 호출을 영구 방지할 수 있나요?

그렇게 보장하지 않는다. 실패, 제거, 재시작, 다른 JVM을 고려해야 하고, 느린 함수는 경쟁 갱신을 막을 수 있다. 외부 효과의 멱등성은 별도 설계한다.

### 시니어 답변에서 어떤 한계를 언급하면 좋나요?

한 Key의 원자성과 전체 업무 원자성을 구분하고, 가변 Value, 전체 스냅샷, 다중 인스턴스와 메모리 제한까지 설명한다. 내부 필드 암기보다 실제 오류 코드를 어떻게 바꾸는지가 중요하다.

## 면접 답변 압축

`ConcurrentHashMap`은 여러 스레드가 같은 Map을 안전하게 읽고 갱신할 수 있도록 만든 해시 기반 컬렉션입니다. 조회는 일반적으로 블로킹하지 않고, 갱신은 OpenJDK 17 기준으로 CAS와 버킷 단위 동기화 등을 사용해 전역 락 경합을 줄입니다. 다만 `containsKey()` 뒤 `put()`처럼 여러 호출을 묶은 업무는 자동으로 원자적이지 않으므로 한 Key의 조건부 변경에는 `putIfAbsent()`, `compute()`나 `merge()`를 사용해야 합니다. Map에 저장된 가변 Value 내부, 여러 Key의 관계와 DB 변경은 별도로 보호해야 합니다. 실무에서는 긴 매핑 함수로 인한 지연과 무제한 Key 증가에 따른 메모리 문제를 함께 살핍니다. 저는 공유 상태의 단위와 원자성 경계를 먼저 정하고 이 컬렉션이 보장하는 범위에 맞게 사용하겠습니다.

## 직접 해볼 학습 과제

- `get()` 후 `put(old + 1)`로 바꾼 코드의 잘못된 실행 순서를 적는다.
- ArrayList Value를 여러 스레드가 수정하는 코드를 불변 목록 교체로 고쳐본다.
- 한 JVM의 메트릭 카운터와 여러 서버의 쿠폰 발급에 다른 저장 전략이 필요한 이유를 말한다.

## 연결 문서

- [[01-Java-Core/031-HashMap|HashMap]]
- [[01-Java-Core/009-equals-and-hashCode|equals() & hashCode()]]
- [[01-Java-Core/061-Race-Condition|Race Condition]]
- [[01-Java-Core/063-Thread-Safety|Thread Safety]]
- [[01-Java-Core/065-synchronized|synchronized]]
- [[01-Java-Core/058-Thread-Pool|Thread Pool]]

## 참고 자료

- [ConcurrentHashMap, Java 17](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html): 원자 API, null과 순회 계약
- [OpenJDK 17u 구현 소스](https://github.com/openjdk/jdk17u/blob/master/src/java.base/share/classes/java/util/concurrent/ConcurrentHashMap.java): Java 17 계열 내부 구현, 브랜치 내 업데이트에 따라 세부 변경 가능
- [LongAdder, Java 17](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/atomic/LongAdder.html): 경쟁하는 통계 집계와 sum의 한계
