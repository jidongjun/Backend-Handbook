# Optional

> Optional<T>는 결과가 없을 수 있다는 사실을 반환 타입에 드러내는 컨테이너다. 값이 없을 때의 정책을 호출자가 정하도록 돕지만, 모든 null·예외·잘못된 입력을 자동으로 해결하는 기능은 아니다.

## 1. 학습 목표와 기준

Java 17의 java.util.Optional을 기준으로 한다. 단건 조회의 부재를 표현하고, 기본값·추가 조회·예외 중 업무에 맞는 처리를 선택하는 것이 목표다. [[01-Java-Core/048-Stream-API|048 Stream API]]의 findFirst·max 같은 결과 처리와 연결된다.

이 장의 고객 조회는 메모리 Map을 사용한 학습 예제다. Optional의 API 동작을 관찰하는 코드이며 실제 DB 연결이나 운영 성능을 재현한 사례는 아니다.

## 2. null과 무엇이 다른가

Customer를 반환하는 메서드의 null은 호출자가 반환 계약을 따로 알아야 해석할 수 있다. Optional<Customer>는 결과가 없을 가능성을 타입에 표현한다. 다만 Java 컴파일러가 모든 호출자에게 빈 값 처리를 강제하는 것은 아니며, get()을 무조건 부르면 여전히 실행 중 실패할 수 있다.

Optional을 반환한다고 선언한 메서드는 Optional 자체를 null로 반환하지 않는다. 부재는 Optional.empty()로 표현한다. null Optional과 빈 Optional이 섞이면 호출자가 둘을 모두 검사해야 하므로 계약이 오히려 복잡해진다.

값이 없는 것과 값이 비어 있는 것은 다르다. Optional.of("")는 문자열을 가진 상태이고, Optional.of(빈 목록)도 목록을 가진 상태다. 공백 문자열을 부재로 볼지는 filter 등으로 업무 규칙을 명시한다.

Optional은 주로 결과가 0개 또는 1개인 반환 경계에 적합하다. 빈 결과가 정상적인 조회인지, 필수 대상 누락이라 예외로 바꿀지는 호출자가 정한다. 기준: [Java 17 Optional](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Optional.html)

## 3. 생성과 기본 처리

| API | 의미 | 주의점 |
|---|---|---|
| Optional.empty() | 값이 없는 Optional | null Optional과 다름 |
| Optional.of(value) | non-null 값으로 생성 | null이면 NullPointerException |
| Optional.ofNullable(value) | null이면 empty, 아니면 값 보관 | 빈 문자열까지 empty로 바꾸지는 않음 |
| isPresent / isEmpty | 값의 존재·부재 확인 | 존재 여부와 값의 유효성은 별개 |
| get / 인자 없는 orElseThrow | 값 반환 | 비어 있으면 NoSuchElementException |
| orElseThrow(exceptionSupplier) | 부재를 명시한 예외로 처리 | 조회 오류까지 이 예외로 바꾸는 기능은 아님 |
| ifPresent / ifPresentOrElse | 상태에 맞는 작업 실행 | 실행한 작업의 실패·부수 효과는 별도 책임 |

값이 반드시 존재해야 하는 경계에서는 orElseThrow로 실패 의미를 드러내는 편이 읽기 쉽다. Java 17의 get()이 deprecated 메서드인 것은 아니다. 무조건 호출하면 부재 처리가 사라진다는 점이 주의사항이다.

isPresent 후 get을 사용하는 코드가 모두 잘못된 것은 아니지만 단순 변환에는 map, 부재 정책에는 orElseGet·orElseThrow가 더 직접적인 표현일 수 있다.

## 4. orElse와 orElseGet의 차이

`optional.orElse(loadDefault())`에서는 loadDefault()를 호출해 인자를 계산한 다음 orElse를 호출한다. 따라서 Optional에 값이 있어도 기본값 계산에서 DB 조회·객체 생성·외부 호출이 발생할 수 있다. 계산이 예외를 던지면 원래 값이 있어도 호출 전체가 실패할 수 있다.

`optional.orElseGet(() -> loadDefault())`는 Supplier를 전달하며, 값이 없을 때만 그 본문을 호출한다. 이 차이는 orElse가 이상하게 구현되어서가 아니라 Java 메서드 호출의 인자 평가 규칙과 Supplier 호출 시점의 차이다.

| 표현 | 값이 있을 때 기본값 계산 | 값이 없을 때 |
|---|---|---|
| orElse("guest") | 이미 주어진 값 사용 | "guest" 반환 |
| orElse(loadDefault()) | loadDefault 호출됨 | 계산한 값 반환 |
| orElseGet(() -> loadDefault()) | Supplier 본문 호출 안 됨 | Supplier 본문 호출 |
| or(() -> findBackup()) | 대체 조회 본문 호출 안 됨 | 다른 Optional로 이어짐 |

상수나 이미 계산한 값에는 orElse가 자연스럽다. 비용·부수 효과가 있는 대체 계산에는 orElseGet을 고려한다. 단순히 메서드 이름만 바꾸기보다 지연하려는 작업을 Supplier 본문 안에 두었는지 확인한다.

참고: [JLS 17 인자 평가](https://docs.oracle.com/javase/specs/jls/se17/html/jls-15.html#jls-15.7.4)

## 5. map과 flatMap으로 변환하기

| 변환 함수 | map 결과 | flatMap 선택 |
|---|---|---|
| Customer → String | Optional<String> | 보통 map 사용 |
| Customer → Optional<String> | Optional<Optional<String>> | flatMap으로 Optional<String> 유지 |
| 함수가 null 반환 | map은 empty로 변환 | flatMap은 NullPointerException |
| 함수가 예외를 던짐 | 예외가 전달됨 | 예외가 전달됨 |

map은 값이 있을 때 변환하고, 그 변환 결과를 Optional로 감싼다. flatMap은 이미 Optional을 반환하는 함수를 연결할 때 사용한다. 값이 없으면 해당 변환 함수 본문을 실행하지 않는다.

map이 null 반환을 empty로 바꾸는 것은 편리하지만, 원래 반드시 값이 있어야 하는 변환의 버그를 조용한 부재로 바꿀 수도 있다. 필수 조건은 검증이나 예외로 명시한다. Optional은 예외를 잡아 empty로 바꾸는 Try/Result 타입이 아니다.

filter는 값이 조건을 통과할 때만 유지한다. 조회 자체의 부재와 조건 탈락이 모두 empty로 표현될 수 있으므로, 둘을 구분해야 하는 업무에서는 하나의 Optional 체인으로 원인을 없애지 않는다.

## 6. Stream과 연결하기

Optional.stream()은 값이 있으면 그 원소 하나, 없으면 원소가 없는 순차 Stream을 만든다. Stream<Optional<Customer>>에 flatMap(Optional::stream)을 적용하면 값이 있는 Customer만 다음 단계로 넘길 수 있다.

반대로 findFirst, 객체 스트림의 max/min처럼 결과가 없을 수 있는 최종 연산은 Optional을 반환한다. findFirst 결과가 비었다고 곧바로 저장소 장애라고 판단하지 말고 원래 조회·필터 조건을 확인한다.

OptionalInt·OptionalLong·OptionalDouble은 primitive 결과용 별도 타입이며 Optional<Integer> 등의 하위 타입이 아니다. 예를 들어 빈 IntStream의 max는 OptionalInt.empty()다. 값이 없다는 상태를 표현하려고 무조건 0을 반환하면 실제 최댓값 0과 구분하지 못한다.

기준: [Java 17 OptionalInt](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/OptionalInt.html), [[01-Java-Core/048-Stream-API|048 Stream API]]

## 7. Java 17 실행 예제

외부 의존성 없이 실행한다. 아래 import와 클래스를 JShell에 넣고 `OptionalDemo.main(new String[0]);`을 호출하거나, OptionalDemo.java의 main을 실행한다.

고객 1은 활성 상태이며 이메일이 있고, 고객 2는 비활성이며 이메일이 없다. 고객 99는 존재하지 않는다. contactEmail은 공백 정리와 빈 문자열 제거만 수행하며 이메일 주소의 실재성이나 전송 가능성을 검증하지 않는다.

```java
import java.io.Serializable;
import java.util.ArrayList;
import java.util.List;
import java.util.Map;
import java.util.NoSuchElementException;
import java.util.Optional;
import java.util.OptionalInt;
import java.util.concurrent.atomic.AtomicInteger;

public class OptionalDemo {
    record Customer(String name, String email, boolean active) { }

    static final Map<Long, Customer> CUSTOMERS = Map.of(
            1L, new Customer("Kim", " kim@example.com ", true),
            2L, new Customer("Lee", null, false));

    static Optional<Customer> findCustomer(long id) {
        return Optional.ofNullable(CUSTOMERS.get(id));
    }

    static Optional<String> contactEmail(Customer customer) {
        return Optional.ofNullable(customer.email())
                .map(String::trim)
                .filter(email -> !email.isBlank());
    }

    static String fallback(AtomicInteger calls) {
        calls.incrementAndGet();
        return "fallback";
    }

    static void check(boolean condition, String message) {
        if (!condition) {
            throw new AssertionError(message);
        }
    }

    static void expectFailure(Class<? extends RuntimeException> type, Runnable action) {
        try {
            action.run();
        } catch (RuntimeException failure) {
            if (!type.isInstance(failure)) {
                throw failure;
            }
            return;
        }
        throw new AssertionError("expected " + type.getSimpleName());
    }

    public static void main(String[] args) throws Exception {
        Optional<Customer> found = findCustomer(1);
        Optional<Customer> missing = findCustomer(99);
        check(found.isPresent() && missing.isEmpty(), "lookup mismatch");
        check(Optional.ofNullable(null).isEmpty(), "nullable creation");
        check(Optional.of("").isPresent(), "empty string is still a value");
        expectFailure(NullPointerException.class, () -> Optional.of(null));
        expectFailure(NoSuchElementException.class, () -> missing.get());
        expectFailure(NoSuchElementException.class, () -> missing.orElseThrow());
        expectFailure(IllegalArgumentException.class,
                () -> missing.orElseThrow(() -> new IllegalArgumentException("customer missing")));

        AtomicInteger eager = new AtomicInteger();
        AtomicInteger lazy = new AtomicInteger();
        AtomicInteger absent = new AtomicInteger();
        check(Optional.of("primary").orElse(fallback(eager)).equals("primary"), "eager value");
        check(Optional.of("primary").orElseGet(() -> fallback(lazy))
                .equals("primary"), "lazy value");
        check(Optional.<String>empty().orElseGet(() -> fallback(absent))
                .equals("fallback"), "empty fallback");
        check(eager.get() == 1 && lazy.get() == 0 && absent.get() == 1, "fallback calls");

        Optional<Optional<String>> nested = found.map(OptionalDemo::contactEmail);
        Optional<String> email = found.flatMap(OptionalDemo::contactEmail);
        check(nested.orElseThrow().orElseThrow().equals("kim@example.com"), "nested map");
        check(email.orElseThrow().equals("kim@example.com"), "flatMap");
        check(findCustomer(2).flatMap(OptionalDemo::contactEmail).isEmpty(), "null email");
        check(findCustomer(2).filter(Customer::active).isEmpty(), "filter");
        check(found.<String>map(customer -> null).isEmpty(), "map null becomes empty");
        expectFailure(NullPointerException.class, () -> found.flatMap(customer -> null));
        expectFailure(IllegalStateException.class, () -> found.map(customer -> {
            throw new IllegalStateException("mapping failed");
        }));

        AtomicInteger secondaryCalls = new AtomicInteger();
        found.or(() -> {
            secondaryCalls.incrementAndGet();
            return findCustomer(2);
        });
        Optional<Customer> recovered = missing.or(() -> {
            secondaryCalls.incrementAndGet();
            return findCustomer(1);
        });
        check(secondaryCalls.get() == 1 && recovered.equals(found), "or fallback");

        List<String> branches = new ArrayList<>();
        found.ifPresentOrElse(customer -> branches.add(customer.name()),
                () -> branches.add("missing"));
        missing.ifPresentOrElse(customer -> branches.add(customer.name()),
                () -> branches.add("missing"));
        check(branches.equals(List.of("Kim", "missing")), "branch selection");

        List<String> names = List.of(1L, 99L, 2L).stream()
                .map(OptionalDemo::findCustomer)
                .flatMap(Optional::stream)
                .filter(Customer::active)
                .map(Customer::name)
                .toList();
        check(names.equals(List.of("Kim")), "stream flattening");
        Optional<List<String>> presentEmptyList = Optional.of(List.of());
        check(presentEmptyList.isPresent() && presentEmptyList.orElseThrow().isEmpty(),
                "empty collection differs from absence");
        OptionalInt max = List.<Integer>of().stream().mapToInt(Integer::intValue).max();
        check(max.isEmpty(), "primitive optional");
        check(!Serializable.class.isAssignableFrom(Optional.class), "serialization contract");
        check(!Optional.class.getMethod("get").isAnnotationPresent(Deprecated.class),
                "get is not deprecated in Java 17");

        System.out.println("OptionalDemo OK: found=true, missing=true, names=" + names);
        System.out.println("fallback calls: eager=" + eager + ", lazy=" + lazy + ", empty=" + absent);
        System.out.println("email=" + email.orElseThrow() + ", branches=" + branches);
        System.out.println("creation/get/map/flatMap exception checks passed; secondary calls="
                + secondaryCalls);
    }
}
```

확인할 핵심 결과는 다음과 같다.

```text
fallback calls: eager=1, lazy=0, empty=1
email=kim@example.com
names=[Kim]
branches=[Kim, missing]
secondary calls=1
```

카운터는 함수 본문의 호출 횟수만 확인한다. 성능 차이를 측정한 벤치마크는 아니다. 예제의 map/flatMap null 검사와 get의 deprecated 여부는 Java 17에서 확인할 수 있다.

## 8. 부재와 오류를 같은 상태로 만들지 않기

정상 조회에서 대상이 없으면 empty를 반환할 수 있다. DB 연결 실패나 timeout까지 catch해서 empty로 바꾸면 호출자는 “고객이 없음”과 “확인할 수 없음”을 구분하지 못한다. 관측 지표·재시도·사용자 응답도 잘못될 수 있다.

캐시 miss 뒤 저장소 조회를 연결하는 데 or가 유용하지만, 캐시에 “없는 대상”을 저장한 상태와 아직 조회하지 않은 상태를 구분해야 하면 캐시 모델을 별도로 설계한다. Optional 하나가 모든 캐시 상태를 표현하지는 않는다.

권한 검사에서 값을 못 찾았다고 느슨한 기본 권한을 주는 식으로 fallback을 정하지 않는다. 필수 데이터는 실패로 드러내고, 정말 대체 가능한 값에만 기본값을 사용한다. 입력 누락·형식 오류·업무상 거절을 각각 표시해야 한다면 검증 결과나 별도 상태 타입을 검토한다.

## 9. 반환 타입과 필드 사용 기준

| 위치·상황 | 기본 선택 | 판단 이유 |
|---|---|---|
| 단건 조회의 결과 없음 | Optional<T> 검토 | 호출자에게 부재 가능성을 표현 |
| 결과가 반드시 필요한 업무 | 경계에서 orElseThrow 등 | 필수 조건의 실패 의미 명시 |
| 여러 결과 조회 | 빈 List/Set 등 | 결과 0개를 컬렉션 자체로 표현 가능 |
| 일반 DTO·엔티티 필드 | 모델·매핑 계약에 맞는 필드 | Optional 필드로 일괄 변경하지 않음 |
| 메서드 매개변수 | 필수 인자·오버로드·명시한 선택값 계약 | 호출자가 불필요하게 감싸지 않도록 검토 |
| 실패 이유를 여러 종류로 구분 | 검증 결과·예외·상태 모델 | empty 하나로 모든 원인을 합치지 않음 |

Optional<List<T>>가 문법적으로 틀린 것은 아니다. “조회하지 않음”과 “조회했지만 0개”를 구분하는 등 실제 의미가 있을 때 사용한다. 일반적인 다건 조회라면 부재와 빈 컬렉션 두 상태를 불필요하게 만들지 않는다.

Optional을 엔티티나 전송 DTO의 모든 필드로 사용하는 것은 주된 반환 타입 용도와 다르다. ORM 매핑·JSON 직렬화·Bean 규약의 지원을 각각 확인한다. Java 17의 Optional은 java.io.Serializable을 구현하지 않지만, 그것만으로 모든 JSON 라이브러리가 지원하지 않는다고 결론내리면 안 된다.

Spring Data Commons 3.5에서는 단건 결과의 부재를 Optional로 표현할 수 있고 컬렉션 등의 조회 결과는 null 대신 해당 빈 표현을 사용한다. 이것은 Spring Data 저장소 계약이며 직접 작성한 모든 Java 메서드가 자동으로 이 규칙을 따른다는 뜻은 아니다. 참고: [Spring Data 3.5 null 처리](https://docs.spring.io/spring-data/commons/reference/3.5/repositories/null-handling.html)

## 10. 값 기반 객체와 비용

Optional은 값 기반 클래스다. 동일성을 전제로 == 비교하거나 synchronized 락 객체로 사용하지 않는다. empty가 매번 같은 인스턴스인지에 의존하지 않으며, 비교가 필요하면 값의 의미를 본다.

Optional이 참조한 Customer나 List까지 깊은 불변으로 만드는 것은 아니다. 가변 원소의 동시 접근과 공개는 [[01-Java-Core/011-Immutable-Object|011 Immutable Object]], [[01-Java-Core/063-Thread-Safety|063 Thread Safety]]의 문제로 따로 판단한다.

포장 객체·박싱과 람다 등이 비용을 만들 수 있지만 JIT 최적화와 호출 경로에 따라 실제 할당은 달라질 수 있다. Optional 하나의 고정 메모리 크기나 일정한 속도 차이를 단정하지 않는다. 조회·응답 지연을 볼 때는 필요 없는 eager fallback과 외부 호출부터 확인한다.

기준: [Java 17 값 기반 클래스](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/doc-files/ValueBased.html)

## 실전 꼬리 질문

1. **Q1:** Optional은 왜 사용하나요?
2. **Q2:** of와 ofNullable은 무엇이 다른가요?
3. **Q3:** 값이 있는데도 orElse에 넣은 함수가 실행되는 이유는 무엇인가요?
4. **Q4:** map과 flatMap은 언제 구분해서 사용하나요?
5. **Q5:** Optional이 있으면 get을 바로 호출해도 안전한가요?
6. **Q6:** Optional로 감싸면 예외도 empty로 바뀌나요?
7. **Q7:** Stream<Optional<T>>에서 값이 있는 대상만 꺼내려면 어떻게 하나요?
8. **Q8:** DTO 필드나 List 반환값도 전부 Optional로 바꾸는 게 좋나요?

검색 키워드: absence contract, eager argument, Supplier, map vs flatMap, orElseThrow, Optional.stream, value-based class

<details>
<summary>답변·판단 기준 펼치기</summary>

**A1.** 결과가 없을 수 있다는 계약을 반환 타입에 표현한다. 부재 처리 정책은 필요하며 모든 null·입력 오류를 자동으로 제거하지는 않는다.

**A2.** of는 null을 거부하고 ofNullable은 null을 empty로 만든다. Optional 자체를 null로 반환하지 않는다.

**A3.** orElse를 호출하기 전에 인자 표현식을 평가하기 때문이다. 값이 없을 때만 계산하려면 그 작업을 orElseGet의 Supplier 본문에 둔다.

**A4.** 보통 값으로 변환하면 map, 이미 Optional을 반환하는 함수를 연결하면 flatMap을 쓴다. 중첩 Optional과 mapper의 null 처리 차이도 구분한다.

**A5.** 아니다. 비어 있으면 예외이며 필수 데이터라면 의미 있는 orElseThrow, 대체 가능한 데이터라면 기본값 정책 등을 선택한다.

**A6.** 아니다. 실행된 변환·조회 함수의 예외는 전파된다. 오류를 무조건 empty로 바꾸면 정상 부재와 장애를 구분할 수 없다.

**A7.** flatMap(Optional::stream)으로 present 원소만 펼칠 수 있다. 이후의 filter·변환과 결과 누락 의미는 따로 확인한다.

**A8.** 아니다. 주된 용도는 단건 결과의 부재이며 일반 다건 조회는 빈 컬렉션으로 충분할 수 있다. 필드·인자 사용은 모델과 실제 매핑 계약을 보고 정한다.

**흔한 오답:** Optional은 모든 null과 예외를 없애 주고, orElse의 기본값 함수는 비어 있을 때만 실행됩니다.

**30초 답변:** Optional은 결과가 없을 수 있다는 계약을 드러내는 타입입니다. map·flatMap으로 변환을 이어가고 부재를 기본값·추가 조회·예외 중 무엇으로 처리할지 정하며, 정상 부재와 장애를 같은 empty로 합치지 않아야 합니다.

</details>

## 면접 답변 압축

Optional은 메서드 결과가 없을 수 있다는 사실을 반환 타입에 표현하는 컨테이너입니다. 부재는 empty로 나타내고 Optional 자체를 null로 반환하지 않는 계약을 지켜야 합니다. map은 값을 변환하고 flatMap은 이미 Optional을 반환하는 함수를 연결해 중첩을 피합니다. orElse의 인자는 먼저 계산되므로 비용이나 부수 효과가 있는 기본값은 필요할 때 실행하는 orElseGet과 구분합니다. 값이 반드시 필요하면 orElseThrow로 실패를 명시하고, 저장소 장애까지 empty로 바꿔 정상 부재처럼 숨기지 않습니다. 필드와 컬렉션을 무조건 감싸거나 내부 객체의 불변성까지 기대하지도 않습니다. 저는 결과 없음의 의미와 대체·실패 정책이 명확해지는 반환 경계에 Optional을 사용하겠습니다.

## 학습 확인

- 예제를 실행하기 전에 eager·lazy·empty 카운터가 각각 몇 번 증가하는지 예상한다.
- map(contactEmail)과 flatMap(contactEmail)의 반환 타입을 적는다.
- Optional.of("")와 Optional.empty()가 다른 상태인 이유를 설명한다.
- 고객이 없음·고객 이메일이 없음·고객 조회 실패를 업무 응답에서 구분해 본다.
- get을 무조건 호출한 코드를 기본값 또는 명시적인 예외 처리로 바꿔 본다.

## 연결 문서

- [[01-Java-Core/048-Stream-API|048 Stream API]]
- [[01-Java-Core/011-Immutable-Object|011 Immutable Object]]
- [[01-Java-Core/009-equals-and-hashCode|009 equals() & hashCode()]]
- [[01-Java-Core/063-Thread-Safety|063 Thread Safety]]

## 참고 자료

- [Java 17 Optional](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/Optional.html): 생성·변환·기본값·stream 계약
- [JLS 17 인자 평가](https://docs.oracle.com/javase/specs/jls/se17/html/jls-15.html#jls-15.7.4): orElse 인자 계산의 언어 규칙
- [Java 17 값 기반 클래스](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/doc-files/ValueBased.html): 동일성과 동기화 주의점
- [Java 17 OptionalInt](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/OptionalInt.html): primitive 결과의 부재
- [Spring Data Commons 3.5](https://docs.spring.io/spring-data/commons/reference/3.5/repositories/null-handling.html): 저장소 반환값의 부재 계약

