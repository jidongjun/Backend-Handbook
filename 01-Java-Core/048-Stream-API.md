# Stream API

> Stream API는 컬렉션 등의 데이터를 필터링·변환·집계하는 처리 흐름을 선언하는 Java API다. 데이터를 저장하는 컬렉션과 다르며, groupingBy() 같은 수집 규칙을 조합하면 그룹별 목록·개수·합계도 표현할 수 있다.

## 1. 학습 목표와 기준

Java 17 표준 API를 기준으로 한다. stream(), filter(), map()만 아는 단계에서 출발해 결과 타입과 실패 조건까지 설명하는 것이 목표다. Java 17에서 사용할 수 없는 후속 버전 기능은 이 장의 예제에 넣지 않는다.

읽는 순서는 파이프라인 → map/flatMap → collect와 Collectors → groupingBy와 downstream → 중복·변경 가능성 → 병렬 처리다. 람다와 메서드 참조가 낯설면 인덱스의 `045 Lambda Expression`, `046 Functional Interface`, `047 Method Reference`를 먼저 확인한다. 해당 장은 아직 생성하지 않았으므로 여기서는 존재하는 문서에만 Wiki Link를 건다.

아래 주문 데이터와 결과는 학습용으로 구성한 예시다. 실제 회사의 운영 사례나 성능 측정 결과가 아니다.

## 2. 컬렉션과 stream()의 차이

컬렉션은 원소를 보관하고 조회하는 자료구조이고 스트림은 소스에서 결과까지의 연산을 표현한다. Collection.stream()은 순차 스트림을, parallelStream()은 병렬 스트림을 만든다. stream()을 호출했다고 리스트가 복사되거나 정렬되거나 병렬 실행되는 것은 아니다.

```text
orders
  -> stream()                     소스에서 처리 흐름 생성
  -> filter(결제 완료인가)          원소 선별
  -> map(Order::id)                주문을 ID로 변환
  -> toList()                     최종 결과 수집
```

filter가 원본 리스트에서 원소를 삭제하지는 않지만 스트림이 객체를 깊은 복사하는 것도 아니다. 람다에서 가변 객체의 setter를 호출하면 그 객체는 실제로 변경될 수 있다.

한 스트림은 한 번의 처리 흐름에 사용한다. 같은 컬렉션을 다시 계산하려면 새로 stream()을 얻는다. I/O 자원에서 얻은 스트림은 별도로 닫아야 할 수 있으며, 예를 들어 Files.lines()는 try-with-resources로 관리한다.

기준: [Collection](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Collection.html), [Stream](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/stream/Stream.html)

## 3. 중간·최종 연산과 지연 실행

| 구분 | 대표 메서드 | 의미 |
|---|---|---|
| 중간 연산 | filter, map, flatMap | 다음 처리 흐름 구성 |
| 상태를 유지하는 중간 연산 | sorted, distinct | 정렬·중복 판별에 필요한 상태 사용 |
| 제한하는 중간 연산 | limit, takeWhile | 조건에 따라 뒤의 처리 범위 제한 |
| 결과를 만드는 최종 연산 | collect, toList, count, reduce, sum | 결과 수집·집계 |
| 탐색하는 최종 연산 | findFirst, findAny, anyMatch, allMatch | 조건에 따라 일부만 보고 종료 가능 |
| 부수 효과 목적의 최종 연산 | forEach, forEachOrdered | 원소를 소비하며 작업 수행 |

중간 연산만 연결하면 원소 처리는 아직 시작되지 않는다. 최종 연산에서 필요한 만큼 소스를 처리하며, anyMatch 등은 답이 결정되면 나머지를 보지 않을 수 있다. 그렇다고 어떤 파이프라인이든 항상 조기 종료된다는 뜻은 아니다. 예를 들어 일반적인 전체 정렬은 뒤에서 한 개만 요청해도 정렬할 정보를 확보해야 한다.

상태 없는 연산들이 연결될 때 중간 List를 매 단계 생성해야 하는 것은 아니다. 다만 sorted나 distinct의 상태 비용까지 없어지는 것은 아니다.

peek()는 디버깅 관찰용으로 생각한다. count()가 소스 크기만으로 답을 구하는 등 최적화로 일부 단계 호출이 생략될 수 있으므로, peek에서 필수 저장·결제·감사를 실행하도록 설계하지 않는다.

## 4. 자주 쓰는 변환 메서드

| 메서드 | 답하는 질문 | 주문 예시 |
|---|---|---|
| filter | 남길 원소인가? | 결제 완료 주문만 선택 |
| map | 각 원소를 무엇으로 바꿀까? | Order → 주문 ID |
| flatMap | 원소마다 나온 여러 원소를 어떻게 펼칠까? | 주문별 상품 목록 → 상품 흐름 하나 |
| mapToLong | primitive long 집계로 바꿀까? | 주문 금액 → LongStream → sum |
| distinct | 같은 원소를 한 번만 남길까? | 상품명 중복 제거 |
| sorted | 어떤 기준으로 나열할까? | 상품명 정렬 |
| findFirst | 순서가 있는 소스에서 첫 대상은? | 첫 결제 완료 주문 |
| anyMatch | 하나라도 조건을 만족하나? | 결제 완료 주문의 존재 여부 |

map(Order::items)는 목록을 원소로 가진 흐름이고, flatMap(order -> order.items().stream())은 그 안의 상품을 펼친 흐름이다. 펼치면 주문별 경계 정보는 별도로 보존하지 않는 한 결과에서 사라진다.

distinct는 객체의 동등성 규칙과 연결된다. 어떤 필드 기준 중복인지 먼저 정하며, 객체의 equals/hashCode와 업무 Key가 다르면 그대로 같은 판단이 되지 않는다.

mapToLong과 LongStream.sum은 박싱된 Long의 흐름 대신 primitive 연산을 표현한다. 항상 더 빠르다는 보장은 없으며, 금액 표현에는 통화·정밀도·범위·오버플로 정책을 별도로 정해야 한다.

## 5. collect, Collector, Collectors를 구분하기

| 이름 | 역할 |
|---|---|
| Stream.collect(...) | 수집을 수행하는 최종 연산 |
| Collector<T, A, R> | 입력 T를 누적 상태 A로 모아 결과 R을 만드는 수집 규약 |
| Collectors | 자주 쓰는 Collector를 만드는 정적 팩터리 모음 |

groupingBy()는 Stream 자체의 메서드가 아니라 Collectors의 메서드다. `stream.collect(Collectors.groupingBy(...))`처럼 조합한다.

downstream collector는 특별한 별도 타입이 아니라, 그룹 안의 값을 어떻게 수집할지 지정하려고 안쪽에 전달한 Collector다. 그룹별 합계를 원하면 바깥에서 groupingBy로 Key를 정하고 안쪽에서 summingLong으로 값을 누적한다.

그룹 목록을 전부 만든 다음 다시 순회해야만 개수·합계를 구하는 것은 아니다. counting이나 summingLong을 downstream으로 주면 그 집계에 필요한 상태를 누적할 수 있다.

## 6. groupingBy(): 같은 기준끼리 묶기

`Order::customer`가 고객 코드를 반환한다면 다음처럼 결과를 설계한다.

| 수집 규칙 | 결과 타입 | 의미 |
|---|---|---|
| groupingBy(Order::customer) | Map<String, List<Order>> | 고객별 전체 주문 |
| groupingBy(Order::customer, counting()) | Map<String, Long> | 고객별 주문 수 |
| groupingBy(Order::customer, summingLong(Order::amount)) | Map<String, Long> | 고객별 금액 합계 |
| groupingBy(Order::customer, mapping(Order::id, toList())) | Map<String, List<Long>> | 고객별 주문 ID |
| groupingBy(Order::customer, groupingBy(Order::status, counting())) | Map<String, Map<Status, Long>> | 고객·상태별 주문 수 |

표에서는 Collectors 접두사를 생략했다. 반환 타입을 먼저 읽으면 중첩 수집도 해석하기 쉽다. `counting()`의 값은 Integer가 아니라 Long이다.

주요 오버로드는 분류 함수만 전달하는 형태, 분류 함수와 downstream을 전달하는 형태, 여기에 Map 생성 팩터리까지 지정하는 형태다. 예제에서는 LinkedHashMap::new를 지정해 순차 처리에서 처음 고객을 만난 Key 순서를 확인한다. Key 정렬이 필요하면 TreeMap 등 요구에 맞는 Map을 명시한다.

기본 결과를 무조건 HashMap이라고 가정하거나 Key 순서·thread-safety·변경 가능성을 추측하지 않는다. 그룹 목록의 원소 순서와 바깥 Map의 Key 순서도 별개다. null 분류값은 허용된다고 기대하지 말고 입력 검증이나 명시적인 미분류 Key로 처리한다.

실무에서는 고객별 문서 목록, 상품별 판매 수량, 상태별 작업 개수처럼 같은 기준으로 여러 대상을 모을 때 사용한다. Key의 동등성 계약은 [[01-Java-Core/031-HashMap|031 HashMap]]과 연결된다.

## 7. downstream으로 조합하는 메서드

| 메서드 | 결과·용도 | 주의 |
|---|---|---|
| counting | 개수 Long | Stream.count()와 사용 위치가 다름 |
| summingInt / summingLong / summingDouble | 그룹별 합계 | 숫자 범위·부동소수점 오차 고려 |
| averagingInt / averagingLong / averagingDouble | 평균 Double | 업무상 반올림 정책은 별도 |
| summarizingLong 등 | 개수·합계·최소·최대·평균 통계 | 필요한 결과만 요구하는지 확인 |
| mapping(mapper, downstream) | 그룹 안에서 변환 후 수집 | Stream.map과 적용 위치가 다름 |
| flatMapping(mapper, downstream) | 그룹 안에서 여러 원소를 펼쳐 수집 | 그룹별 상품명 집합 등에 활용 |
| filtering(predicate, downstream) | 그룹 안에서 조건에 맞는 원소 수집 | 그룹화 전 filter와 Key 존재가 달라질 수 있음 |
| joining(delimiter) | 문자열 연결 | 문자열·CharSequence 대상 |
| maxBy / minBy | 비교 결과 Optional | 빈 입력을 처리해야 함 |
| collectingAndThen(downstream, finisher) | 수집 결과를 후처리 | 참조한 객체까지 자동 불변이 아님 |

예제의 고객 C에는 취소 주문만 있다. groupingBy 전에 결제 완료 주문만 filter하면 C가 결과에서 사라진다. 반대로 먼저 고객을 분류한 뒤 filtering(..., counting())하면 C의 값이 0으로 남는다. “결제한 고객만”과 “모든 고객의 결제 건수”는 요구가 다르다.

참고: [Collectors API](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/stream/Collectors.html), [Dev.java 수집 예제](https://dev.java/learn/using-a-collector-as-a-terminal-operation/)

## 8. partitioningBy와 toMap은 언제 쓰는가

partitioningBy는 조건의 true/false 두 그룹을 만든다. 기본 오버로드는 Map<Boolean, List<Order>>이며 빈 입력이어도 두 Key에 빈 목록을 가진다. downstream 오버로드를 사용하면 조건별 개수나 합계도 수집할 수 있다.

groupingBy는 실제 등장한 분류값별로 묶는다. partitioningBy와 groupingBy(predicate 결과)는 빈 입력이나 한쪽만 존재하는 입력에서 Key 존재가 다를 수 있다.

toMap은 각 원소에서 Key와 Value를 뽑아 Map을 만든다. 주문 ID → Order 조회용 인덱스라면 toMap(Order::id, Function.identity())가 자연스럽다. Function.identity()는 입력 원소 자체를 Value로 사용한다.

두 인자 toMap에 같은 고객을 Key로 주면 동일 고객의 여러 주문이 충돌해 IllegalStateException이 발생한다. 하나의 Key에 목록이 필요하면 groupingBy, 합계 등으로 합칠 수 있다면 merge 함수를 가진 toMap을 검토한다.

충돌을 없애려고 무조건 첫 값이나 마지막 값을 선택하지 않는다. 누락이 허용되는 업무인지 먼저 정한다. 예제의 Long::sum은 합계라는 명시적 의미가 있으며 null 값과 숫자 범위 정책은 별도로 필요하다.

## 9. Java 17 실행 예제

외부 라이브러리 없이 실행한다. 아래를 StreamApiDemo.java로 실행하거나 전체 import·클래스를 JShell에 넣고 `StreamApiDemo.main(new String[0]);`을 호출한다. main은 각 결과와 의도한 예외를 검사한다.

주문은 고객 A의 결제 2건·취소 1건, B의 결제 1건, C의 취소 1건이다. 코드는 정상 동작 확인을 위해 같은 작은 목록을 여러 번 순회하며, 운영에서 동일한 집계들을 무조건 각각 전체 순회하라는 의미는 아니다.

```java
import java.util.ArrayList;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.concurrent.atomic.AtomicInteger;
import java.util.function.Function;
import java.util.stream.Collectors;
import java.util.stream.Stream;

public class StreamApiDemo {
    enum Status { PAID, CANCELLED }
    record Order(long id, String customer, Status status, long amount, List<String> items) { }

    static boolean paid(Order order) {
        return order.status() == Status.PAID;
    }

    static void check(boolean condition, String message) {
        if (!condition) {
            throw new AssertionError(message);
        }
    }

    public static void main(String[] args) {
        List<Order> orders = List.of(
                new Order(1, "A", Status.PAID, 12000, List.of("book", "pen")),
                new Order(2, "A", Status.CANCELLED, 3000, List.of("pen")),
                new Order(3, "B", Status.PAID, 8000, List.of("cup")),
                new Order(4, "A", Status.PAID, 5000, List.of("book")),
                new Order(5, "C", Status.CANCELLED, 2000, List.of("cup")));

        AtomicInteger visited = new AtomicInteger();
        Stream<Order> lazy = orders.stream().filter(order -> {
            visited.incrementAndGet();
            return paid(order);
        });
        check(visited.get() == 0, "intermediate operation ran eagerly");
        long total = lazy.mapToLong(Order::amount).sum();
        check(total == 25000 && visited.get() == 5, "lazy sum mismatch");

        Map<String, List<Order>> grouped = orders.stream()
                .collect(Collectors.groupingBy(Order::customer));
        Map<String, Long> counts = orders.stream()
                .collect(Collectors.groupingBy(Order::customer, Collectors.counting()));
        check(grouped.get("A").size() == 3 && grouped.size() == 3, "grouping mismatch");
        check(counts.equals(Map.of("A", 3L, "B", 1L, "C", 1L)), "counts mismatch");

        Map<String, Long> paidTotals = orders.stream()
                .filter(StreamApiDemo::paid)
                .collect(Collectors.groupingBy(Order::customer, LinkedHashMap::new,
                        Collectors.summingLong(Order::amount)));
        check(paidTotals.equals(Map.of("A", 17000L, "B", 8000L)), "totals mismatch");
        check(new ArrayList<>(paidTotals.keySet()).equals(List.of("A", "B")), "key order");

        Map<String, List<Long>> idsByCustomer = orders.stream()
                .collect(Collectors.groupingBy(Order::customer,
                        Collectors.mapping(Order::id, Collectors.toList())));
        check(idsByCustomer.get("A").equals(List.of(1L, 2L, 4L)), "mapping mismatch");

        Map<String, Map<Status, Long>> nested = orders.stream()
                .collect(Collectors.groupingBy(Order::customer,
                        Collectors.groupingBy(Order::status, Collectors.counting())));
        check(nested.get("A").equals(Map.of(Status.PAID, 2L, Status.CANCELLED, 1L)),
                "nested grouping mismatch");

        Map<Boolean, List<Order>> partitions = orders.stream()
                .collect(Collectors.partitioningBy(StreamApiDemo::paid));
        check(partitions.get(true).size() == 3 && partitions.get(false).size() == 2,
                "partition mismatch");
        Map<Boolean, List<Order>> emptyPartitions = Stream.<Order>empty()
                .collect(Collectors.partitioningBy(StreamApiDemo::paid));
        check(emptyPartitions.keySet().equals(Set.of(true, false))
                && emptyPartitions.values().stream().allMatch(List::isEmpty), "empty partition");

        Map<String, Long> afterFiltering = orders.stream()
                .filter(StreamApiDemo::paid)
                .collect(Collectors.groupingBy(Order::customer, Collectors.counting()));
        Map<String, Long> withinGroups = orders.stream()
                .collect(Collectors.groupingBy(Order::customer,
                        Collectors.filtering(StreamApiDemo::paid, Collectors.counting())));
        check(!afterFiltering.containsKey("C") && withinGroups.get("C") == 0L,
                "filter placement mismatch");

        Map<Long, Order> byId = orders.stream()
                .collect(Collectors.toMap(Order::id, Function.identity()));
        check(byId.get(3L).customer().equals("B"), "toMap mismatch");
        boolean duplicateRejected = false;
        try {
            orders.stream().collect(Collectors.toMap(Order::customer, Function.identity()));
        } catch (IllegalStateException expected) {
            duplicateRejected = true;
        }
        check(duplicateRejected, "duplicate keys should be rejected");
        Map<String, Long> mergedTotals = orders.stream()
                .collect(Collectors.toMap(Order::customer, Order::amount, Long::sum));
        check(mergedTotals.equals(Map.of("A", 20000L, "B", 8000L, "C", 2000L)),
                "merge mismatch");

        List<String> itemNames = orders.stream()
                .flatMap(order -> order.items().stream()).distinct().sorted().toList();
        check(itemNames.equals(List.of("book", "cup", "pen")), "flatMap mismatch");
        String joinedIds = orders.stream().filter(StreamApiDemo::paid)
                .map(order -> Long.toString(order.id())).collect(Collectors.joining(","));
        check(joinedIds.equals("1,3,4"), "joining mismatch");
        check(orders.stream().filter(StreamApiDemo::paid)
                .map(Order::amount).reduce(0L, Long::sum) == total, "reduce mismatch");
        check(orders.stream().anyMatch(StreamApiDemo::paid), "anyMatch mismatch");
        check(orders.stream().filter(StreamApiDemo::paid).findFirst()
                .orElseThrow().id() == 1L, "findFirst mismatch");

        List<Long> paidIds = orders.stream().filter(StreamApiDemo::paid)
                .map(Order::id).toList();
        boolean modificationRejected = false;
        try {
            paidIds.add(99L);
        } catch (UnsupportedOperationException expected) {
            modificationRejected = true;
        }
        check(modificationRejected, "Stream.toList should be unmodifiable");
        List<Long> mutableIds = orders.stream().filter(StreamApiDemo::paid)
                .map(Order::id).collect(Collectors.toCollection(ArrayList::new));
        mutableIds.add(99L);
        check(mutableIds.size() == 4, "mutable collection mismatch");

        boolean reuseRejected = false;
        try {
            lazy.count();
        } catch (IllegalStateException expected) {
            reuseRejected = true;
        }
        check(reuseRejected, "consumed stream should not be reused");
        Map<String, Long> parallelCounts = orders.parallelStream()
                .collect(Collectors.groupingBy(Order::customer, Collectors.counting()));
        check(parallelCounts.equals(counts), "parallel collection mismatch");

        System.out.println("StreamApiDemo OK: total=25000, counts=" + counts);
        System.out.println("paidTotals=" + paidTotals + ", withinGroups=" + withinGroups);
        System.out.println("flatMap=" + itemNames + ", joinedIds=" + joinedIds);
        System.out.println("duplicate/reuse/modification rejected; parallel counts matched");
    }
}
```

대표 결과는 다음과 같다. 일반 Map 출력의 Key 순서는 검증 대상으로 삼지 않으며, 순서를 요구한 paidTotals만 별도 확인한다.

```text
total = 25000
counts = A:3, B:1, C:1
paidTotals = A:17000, B:8000
withinGroups = A:2, B:1, C:0
flatMap = [book, cup, pen]
joinedIds = 1,3,4
```

예제의 Order는 고정 학습 데이터다. record도 참조한 List까지 자동으로 깊은 불변으로 만들지는 않으며, 외부 입력을 받는 실제 모델에서는 필요에 따라 검증과 방어적 복사를 추가한다.

## 10. reduce와 collect의 차이

reduce는 원소를 합쳐 하나의 값으로 줄이는 연산으로 이해한다. 예제의 reduce(0L, Long::sum)는 총액이고 mapToLong(...).sum()으로도 표현할 수 있다. 병렬로도 같은 의미를 가지려면 항등값과 결합법칙 등 연산 규약을 지켜야 한다. 뺄셈처럼 순서대로 괄호를 바꾸면 값이 달라지는 연산을 그대로 병렬 reduce에 넣지 않는다.

collect는 변경 가능한 누적 컨테이너를 만들어 결과를 모으는 데 적합하다. 공유 ArrayList를 reduce의 항등값으로 주고 add하면서 합치는 식으로 만들지 않는다. 목록에는 toList/toCollection, 그룹에는 groupingBy처럼 목적이 드러나는 수집기를 먼저 선택한다.

Collector의 supplier는 누적 상태 생성, accumulator는 원소 반영, combiner는 부분 결과 결합, finisher는 최종 결과 변환을 담당한다. 커스텀 Collector에서는 빈 부분 결과와 결합법칙, 순서·동시성 특성이 실제 구현과 맞아야 한다. API를 사용하기 위해 처음부터 직접 구현할 필요는 없다.

기준: [Collector 계약](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/stream/Collector.html)

## 11. 결과 컬렉션을 수정해도 되는가

| 방식 | Java 17에서 기대할 계약 |
|---|---|
| Stream.toList() | 변경 불가능한 List, Java 16부터 제공 |
| collect(Collectors.toList()) | List 구현 타입·변경 가능성 등을 보장하지 않음 |
| collect(Collectors.toCollection(ArrayList::new)) | 지정한 ArrayList로 수집 |
| collect(Collectors.toUnmodifiableList()) | 변경 불가능한 List, null 원소는 거부 |
| groupingBy 기본 결과 | Map·List 구현과 변경 가능성 등을 임의로 가정하지 않음 |

Stream.toList()가 원소를 깊은 복사하거나 원소 객체를 불변으로 만들지는 않는다. 또한 toList()와 toUnmodifiableList()의 null 정책도 같다고 단정하지 않는다. 수정이 필요한 코드에서는 의도한 생성 방식과 반환 계약을 분명히 한다.

그룹별 List만 변경 불가능하게 감싸도 바깥 Map과 그 안의 객체 상태까지 모두 보호되는 것은 아니다. 결과 공유 범위와 [[01-Java-Core/011-Immutable-Object|011 Immutable Object]]의 구분을 함께 본다.

## 12. 성능·메모리와 parallelStream 주의점

단순 filter/map/count도 스트림이 반복문보다 무조건 빠른 것은 아니다. 계산 비용과 데이터 크기, 소스의 분할 가능성, 할당·박싱을 보고 판단한다. 작은 작업에 병렬 분할·결합 비용을 추가하면 더 느릴 수 있다.

기본 groupingBy로 목록을 모으면 그룹 Map과 원소 참조들을 유지한다. n개 입력과 k개 Key에 대해 대략 O(n+k) 참조·관리 공간이 필요할 수 있다. 개수만 필요하면 counting으로 목록 보관을 피하지만 결과 Key가 매우 많으면 그 Map도 커진다. 정렬·중복 제거·긴 결과 문자열도 추가 메모리와 GC 비용을 고려한다.

일반 groupingBy Collector 자체는 concurrent collector가 아니어도 병렬 collect에서 부분 결과를 분리해 누적·결합할 수 있다. 따라서 단순히 HashMap을 쓰니까 항상 잘못됐다는 설명은 틀리다. 반대로 외부 공유 Map이나 ArrayList를 forEach에서 직접 갱신하면 이 보호 규약 밖이며, 람다의 공유 상태도 자동으로 안전해지지 않는다.

groupingByConcurrent는 별도의 동시 수집 전략이며 unordered 성질과 실제 경합·Key 분포를 고려한다. concurrent Map을 받았다고 반환 후 그룹 List에 임의로 동시 add해도 안전하다는 뜻은 아니다.

일반적인 JDK 병렬 스트림 실행은 ForkJoinPool common pool과 자원을 공유할 수 있으므로 다른 작업과의 경쟁을 본다. 이는 API 전체에 고정된 풀 크기·실행 스레드 계약을 가정하라는 뜻이 아니다. 외부 HTTP나 DB 작업을 병렬 람다에 넣으면 CPU보다 외부 자원 한도와 대기가 문제가 될 수 있다.

특히 worker 스레드에서 실행되는 작업에는 호출 스레드의 Spring JDBC 트랜잭션 문맥이 자동으로 전달되지 않는다. JPA 엔티티의 지연 로딩이나 요청 문맥에도 같은 전파를 기대하지 않는다. 요청 처리 서버에서는 bounded executor 등 명시적인 동시성 제어가 필요한지 [[01-Java-Core/058-Thread-Pool|058 Thread Pool]]과 연결해 판단한다.

예제의 parallelCounts 검사는 같은 집계 결과만 확인한다. 실제 병렬 속도 향상, 서버 처리량이나 GC 부담을 측정한 결과는 아니다.

## 13. 실무 적용 기준

이미 적절한 크기로 읽은 데이터를 DTO로 변환하거나 상태별로 묶는 데 스트림은 유용하다. 반대로 DB에서 필요한 집계만 구하면 되는 업무를 위해 전체 데이터를 JVM에 가져와 groupingBy하는 것이 항상 좋은 선택은 아니다. SQL GROUP BY, 조회 범위, 페이지·배치 집계와 비교한다.

여러 배치의 평균을 다시 단순 평균하면 전체 평균이 달라질 수 있고, distinct 건수도 부분 건수를 더하는 것만으로 구할 수 없다. 메모리를 줄이려고 나누는 경우에도 집계의 결합 규칙을 먼저 정한다.

복잡한 분기·중간 실패 처리·외부 부작용이 핵심이면 반복문이 더 읽기 쉬울 수 있다. 긴 중첩 collector는 명명된 메서드나 작은 단계로 나누되, 원소를 처리할 때마다 repository를 호출하는 문제를 스트림 문법이 해결한다고 보지 않는다.

학습할 때는 예제의 같은 요구를 for문과 Map.computeIfAbsent 또는 merge로도 구현해 본다. 코드 줄 수보다 결과·실패 정책을 동료가 쉽게 읽을 수 있는지를 기준으로 선택한다.

## 실전 꼬리 질문

1. **Q1:** 스트림은 컬렉션과 무엇이 다른가요?
2. **Q2:** filter와 map만 연결하면 바로 처리되나요?
3. **Q3:** map과 flatMap은 어떻게 다른가요?
4. **Q4:** groupingBy의 기본 결과와 counting을 넣은 결과는 어떻게 다른가요?
5. **Q5:** filter와 Collectors.filtering은 항상 같은 결과인가요?
6. **Q6:** toMap에서 Key가 중복되면 어떻게 하나요?
7. **Q7:** Stream.toList() 결과는 수정할 수 있나요?
8. **Q8:** parallelStream으로 바꾸면 더 빠르고 안전해지나요?

검색 키워드: lazy pipeline, short-circuit, downstream collector, groupingBy, partitioningBy, toMap merge, mutable reduction

<details>
<summary>답변·판단 기준 펼치기</summary>

**A1.** 컬렉션은 데이터 보관과 접근을 담당하고 스트림은 소스에 적용할 처리 흐름을 표현한다. 별도 저장소나 깊은 복사본은 아니다.

**A2.** 중간 연산은 지연되고 최종 연산에서 필요한 계산을 시작한다. 조기 종료나 최적화로 모든 원소·람다가 호출되지 않을 수도 있다.

**A3.** map은 원소마다 결과 하나로 변환하고 flatMap은 원소마다 얻은 스트림을 하나의 흐름으로 펼친다. 주문별 목록을 유지할지 상품들을 펼칠지 구분한다.

**A4.** 기본은 Key별 원소 List이고 counting을 넣으면 Key별 Long이다. downstream이 Map Value를 어떻게 모을지 결정한다.

**A5.** 아니다. 그룹화 전에 걸러지면 Key 자체가 사라질 수 있지만 그룹 내부 filtering은 해당 Key에 빈 집계 결과를 남길 수 있다.

**A6.** 두 인자 toMap은 충돌 시 예외다. 중복을 오류로 볼지, 목록으로 묶을지, 명시한 규칙으로 병합할지 요구에 따라 정한다.

**A7.** Java 17의 Stream.toList는 변경 불가능한 List를 반환한다. 원소의 깊은 불변성은 별개이며 수정이 필요하면 ArrayList 생성 등 계약을 명시한다.

**A8.** 아니다. 분할·결합 비용, 공유 자원과 외부 I/O 한도를 봐야 하며 공유 가변 상태나 트랜잭션 문맥도 자동으로 보호·전파되지 않는다.

**흔한 오답:** groupingBy는 항상 HashMap을 반환하고, parallelStream이면 그 안의 업무도 자동으로 스레드 안전해집니다.

**30초 답변:** Stream은 데이터 처리 파이프라인이고 collect에 수집 규칙을 전달해 결과를 만듭니다. groupingBy는 Key별로 묶고 downstream으로 개수·합계·목록을 정하며, 중복·순서·변경 가능성과 병렬 처리 비용은 따로 확인해야 합니다.

</details>

## 면접 답변 압축

Stream API는 컬렉션 등의 데이터를 필터링·변환·집계하는 흐름을 선언하는 API입니다. 중간 연산은 지연되고 최종 연산에서 필요한 계산을 수행하며, 스트림 자체가 데이터를 보관하거나 객체를 깊은 복사하는 것은 아닙니다. groupingBy는 분류 Key별로 묶는 Collector를 만들고 downstream으로 그룹별 목록·개수·합계를 정합니다. toMap은 조회용 Key와 Value를 만들 때 사용하며 중복 Key의 오류·병합 정책을 명확히 해야 합니다. 반환 컬렉션의 순서와 변경 가능성, null 처리도 실제 API 계약에 맞춰 판단합니다. 병렬 스트림은 분할·결합과 공유 자원 비용이 있고 외부 가변 상태나 Spring 트랜잭션 문맥을 자동으로 보호하지 않습니다. 저는 결과 타입과 실패 의미를 먼저 정한 뒤 반복문·SQL 집계와 비교해 읽기 쉽고 자원 사용이 적절한 방법을 선택하겠습니다.

## 학습 확인

- 예제의 고객 A·B·C별 목록·개수·합계를 실행 전에 예상한다.
- groupingBy에 counting 대신 mapping을 넣으면 Value 타입이 어떻게 바뀌는지 말한다.
- 고객 C가 결과에 없는 경우와 값이 0인 경우의 요구사항 차이를 설명한다.
- toMap 중복을 무시하는 merge 함수가 어떤 데이터를 누락시킬 수 있는지 설명한다.
- 결제 완료 주문의 고객별 개수를 for문과 Map.merge로도 구현해 결과를 비교한다.
- Stream.toList와 ArrayList 수집의 수정 가능성을 확인한다.

## 연결 문서

- [[01-Java-Core/031-HashMap|031 HashMap]]
- [[01-Java-Core/009-equals-and-hashCode|009 equals() & hashCode()]]
- [[01-Java-Core/011-Immutable-Object|011 Immutable Object]]
- [[01-Java-Core/063-Thread-Safety|063 Thread Safety]]
- [[01-Java-Core/058-Thread-Pool|058 Thread Pool]]
- [[02-Spring/181-Spring-Transaction|181 Spring Transaction]]

## 더 공부할 자료

- [모던 자바 인 액션: 출판사 목차](https://www.hanbit.co.kr/books/B4926602499?code=B4926602499): 3장의 람다, 4~5장의 스트림 기초·활용, 6장의 그룹화·분할·Collector 순서로 실습한다. 병렬 처리는 7장에서 이어간다.
- [이펙티브 자바 3판: 원서 출판사 목차](https://www.informit.com/store/effective-java-9780134686059): 아이템 45~48로 스트림 사용 판단, 부수 효과, 반환 타입, 병렬화 주의점을 보완한다. 메서드별 입문 설명과는 목적이 다르다.
- [Dev.java: Using a Collector as a Terminal Operation](https://dev.java/learn/using-a-collector-as-a-terminal-operation/): 무료 영어 자료로 groupingBy와 downstream 조합 예제를 확인한다.
- 책의 예제를 그대로 옮긴 장이 아니다. 본문의 데이터와 코드는 이 핸드북을 위한 별도 학습 예제이며, Java 17의 정확한 계약은 아래 공식 API와 함께 확인한다.

## 참고 자료

- [Java 17 Stream](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/stream/Stream.html): 지연 실행·일회 사용·toList 등
- [java.util.stream 패키지](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/stream/package-summary.html): 비간섭, 상태 없는 함수와 병렬 reduction
- [Java 17 Collectors](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/stream/Collectors.html): 그룹화·분할·병합과 결과 계약
- [Java 17 Collector](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/stream/Collector.html): 누적·결합 규약
- [Java 17 LongStream](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/stream/LongStream.html): primitive long 집계
- [Java 17 ForkJoinPool](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/ForkJoinPool.html): common pool과 공유 자원

