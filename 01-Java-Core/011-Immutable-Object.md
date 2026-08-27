# Immutable Object

> 불변 객체는 생성이 끝난 뒤 외부에서 관찰 가능한 상태가 바뀌지 않는 객체다. Java에서 불변성은 단순히 필드에 `final`을 붙이는 문제가 아니라, 객체 생성 이후 상태 변경 경로를 모두 차단하는 설계 원칙이다. 실무에서는 값 객체, 컬렉션 Key, 캐시 값, 이벤트 메시지, 설정 스냅샷, 멀티스레드 공유 데이터에서 특히 중요하다.

---

## 1. 핵심 개념

불변 객체는 다음 조건을 만족해야 한다.

1. 생성 이후 객체의 논리적 상태가 바뀌지 않는다.
2. 외부에서 내부 상태를 직접 수정할 수 없다.
3. 내부에 가변 객체를 가진다면 생성자와 반환 메서드에서 방어적 복사를 한다.
4. 하위 클래스가 불변 조건을 깨지 못하도록 상속을 제한하거나 설계를 통제한다.
5. `equals()`와 `hashCode()` 기준으로 쓰는 값이 저장 후 바뀌지 않는다.

대표적인 예시는 `String`, `Integer`, `Long`, `LocalDate`, `BigDecimal` 같은 값 중심 타입이다. 반대로 `StringBuilder`, `ArrayList`, `HashMap`, `Date`는 가변 객체다.

---

## 2. 왜 불변 객체가 중요한가

### 2.1 상태 변경 버그를 줄인다

가변 객체는 어디선가 참조를 들고 있으면 값이 바뀔 수 있다. 객체를 받은 코드가 값을 읽는 순간과 실제 사용하는 순간 사이에 상태가 바뀌면 재현하기 어려운 버그가 생긴다.

불변 객체는 참조를 공유해도 값이 바뀌지 않으므로 코드 흐름을 추적하기 쉽다.

```java
public final class UserId {
    private final long value;

    public UserId(long value) {
        if (value <= 0) {
            throw new IllegalArgumentException("UserId must be positive");
        }
        this.value = value;
    }

    public long value() {
        return value;
    }
}
```

`UserId`는 생성 후 값이 바뀌지 않는다. 서비스, 컨트롤러, 캐시, 로그 코드가 같은 인스턴스를 참조해도 의미가 흔들리지 않는다.

### 2.2 해시 기반 컬렉션에서 안전하다

`HashMap`과 `HashSet`은 `hashCode()`로 저장 위치를 찾고 `equals()`로 최종 비교한다. Key 객체의 동등성 기준 값이 저장 후 바뀌면, 같은 인스턴스를 들고 있어도 다시 찾지 못할 수 있다.

```java
import java.util.HashMap;
import java.util.Map;

class MutableKey {
    private String code;

    MutableKey(String code) {
        this.code = code;
    }

    void changeCode(String code) {
        this.code = code;
    }

    @Override
    public boolean equals(Object o) {
        return o instanceof MutableKey other && code.equals(other.code);
    }

    @Override
    public int hashCode() {
        return code.hashCode();
    }
}

public class HashKeyProblem {
    public static void main(String[] args) {
        Map<MutableKey, String> map = new HashMap<>();
        MutableKey key = new MutableKey("A");

        map.put(key, "value");
        key.changeCode("B");

        System.out.println(map.get(key)); // null일 수 있다
    }
}
```

Key의 해시 값이 바뀌면 저장된 버킷과 조회하려는 버킷이 달라질 수 있다. 그래서 Map/Set Key는 불변 값 객체로 만드는 것이 가장 안전하다.

### 2.3 동시성에서 공유가 쉬워진다

불변 객체는 상태 변경이 없기 때문에 여러 스레드가 동시에 읽어도 객체 자체의 값이 깨지지 않는다. 그래서 락 없이 공유할 수 있는 데이터 구조를 만들 때 유리하다.

단, "불변 객체는 무조건 동시성 문제가 없다"는 말은 위험하다. 객체 내부에 가변 참조가 숨어 있거나, 불완전하게 생성된 객체가 다른 스레드에 노출되면 문제가 생길 수 있다.

---

## 3. 불변 객체 설계 규칙

### 3.1 클래스를 상속 불가능하게 만든다

가장 단순한 방법은 클래스를 `final`로 선언하는 것이다.

```java
public final class Money {
    private final long amount;
    private final String currency;

    public Money(long amount, String currency) {
        if (currency == null || currency.isBlank()) {
            throw new IllegalArgumentException("currency is required");
        }
        this.amount = amount;
        this.currency = currency;
    }

    public long amount() {
        return amount;
    }

    public String currency() {
        return currency;
    }
}
```

상속을 허용하면 하위 클래스가 가변 필드를 추가하거나 메서드 결과를 바꾸어 불변 조건을 깨뜨릴 수 있다. 상속이 꼭 필요하다면 생성자, 필드 접근, 오버라이드 가능 메서드를 더 엄격하게 설계해야 한다.

### 3.2 필드는 `private final`로 둔다

`final` 필드는 생성자에서 한 번 초기화되면 다시 대입할 수 없다. 그리고 Java Memory Model에서 `final` 필드는 정상적으로 생성된 객체가 공유될 때 초기화 값의 가시성에 유리한 보장을 제공한다.

하지만 `final`은 참조 대입을 막을 뿐, 참조 대상 객체의 내부 변경까지 막지는 않는다.

```java
import java.util.ArrayList;
import java.util.List;

public final class BadOrder {
    private final List<String> itemNames;

    public BadOrder(List<String> itemNames) {
        this.itemNames = itemNames;
    }

    public List<String> itemNames() {
        return itemNames;
    }
}
```

위 코드는 `itemNames` 필드가 `final`이어도 안전하지 않다. 외부에서 넘긴 리스트를 계속 수정할 수 있고, getter로 받은 리스트도 수정할 수 있다.

### 3.3 가변 입력은 방어적 복사한다

```java
import java.util.List;

public final class OrderSnapshot {
    private final List<String> itemNames;

    public OrderSnapshot(List<String> itemNames) {
        if (itemNames == null || itemNames.isEmpty()) {
            throw new IllegalArgumentException("itemNames is required");
        }
        this.itemNames = List.copyOf(itemNames);
    }

    public List<String> itemNames() {
        return itemNames;
    }
}
```

`List.copyOf()`는 외부 리스트와 독립된 불변 리스트를 만든다. 반환할 때도 내부 리스트가 이미 불변이므로 그대로 반환해도 된다.

주의할 점은 얕은 복사다. 리스트 자체는 불변이어도 리스트 안의 요소가 가변 객체라면 요소 내부는 바뀔 수 있다.

```java
import java.util.List;

public final class TeamSnapshot {
    private final List<Member> members;

    public TeamSnapshot(List<Member> members) {
        this.members = List.copyOf(members);
    }

    public List<Member> members() {
        return members;
    }
}

class Member {
    private String name;

    void rename(String name) {
        this.name = name;
    }
}
```

`members` 리스트에 추가와 삭제는 불가능하지만, `Member` 객체 자체가 가변이면 팀 스냅샷의 의미는 바뀔 수 있다. 진짜 불변 스냅샷이 필요하면 요소도 불변으로 만들거나 깊은 복사를 해야 한다.

### 3.4 배열은 특히 조심한다

배열은 항상 가변이다. 배열 필드를 그대로 저장하거나 그대로 반환하면 불변 객체가 아니다.

```java
import java.util.Arrays;

public final class TokenDigest {
    private final byte[] digest;

    public TokenDigest(byte[] digest) {
        this.digest = Arrays.copyOf(digest, digest.length);
    }

    public byte[] digest() {
        return Arrays.copyOf(digest, digest.length);
    }
}
```

배열은 생성자와 getter 양쪽에서 복사해야 한다.

---

## 4. Record와 불변성

Java `record`는 값 중심 데이터를 간결하게 표현한다.

```java
public record EmailAddress(String value) {
    public EmailAddress {
        if (value == null || !value.contains("@")) {
            throw new IllegalArgumentException("invalid email");
        }
    }
}
```

Record는 컴포넌트 필드가 `private final`이고 `equals()`, `hashCode()`, `toString()`을 자동 제공하므로 불변 값 객체에 잘 맞는다.

하지만 Record가 항상 깊은 불변을 보장하지는 않는다.

```java
import java.util.List;

public record BadCart(List<String> items) {
}
```

`BadCart`는 `items` 참조를 바꿀 수 없을 뿐, 외부에서 같은 리스트를 수정할 수 있다. Record에서도 가변 컴포넌트는 compact constructor에서 복사해야 한다.

```java
import java.util.List;

public record CartSnapshot(List<String> items) {
    public CartSnapshot {
        items = List.copyOf(items);
    }
}
```

---

## 5. 불변 객체와 값 객체

불변 객체는 값 객체 설계와 자주 함께 등장한다. 값 객체는 식별자보다 값 자체로 동등성을 판단하는 객체다.

```java
import java.math.BigDecimal;
import java.util.Objects;

public final class Price {
    private final BigDecimal amount;
    private final String currency;

    public Price(BigDecimal amount, String currency) {
        if (amount == null || currency == null || currency.isBlank()) {
            throw new IllegalArgumentException("price is invalid");
        }
        this.amount = amount;
        this.currency = currency;
    }

    public Price add(Price other) {
        if (!currency.equals(other.currency)) {
            throw new IllegalArgumentException("currency mismatch");
        }
        return new Price(amount.add(other.amount), currency);
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) {
            return true;
        }
        if (!(o instanceof Price price)) {
            return false;
        }
        return amount.compareTo(price.amount) == 0 && currency.equals(price.currency);
    }

    @Override
    public int hashCode() {
        return Objects.hash(amount.stripTrailingZeros(), currency);
    }
}
```

`add()`는 기존 객체를 수정하지 않고 새 `Price`를 반환한다. 이런 방식은 `String`, `BigDecimal`, `LocalDate` 같은 표준 타입에서도 흔히 볼 수 있다.

단, `BigDecimal`은 `equals()`와 `compareTo()`의 동등성 기준이 다르다. 금액 값 객체를 만들 때는 스케일 정책까지 명확히 정해야 한다.

---

## 6. Spring과 실무 사용

Spring Boot 애플리케이션에서도 불변 객체는 자주 쓰인다.

- Request DTO: 입력 값을 검증한 뒤 서비스로 전달할 때 상태 변경을 막는다.
- Response DTO: 컨트롤러 이후 값이 우연히 바뀌는 것을 막는다.
- 설정 객체: 시작 시점의 설정 스냅샷을 안전하게 공유한다.
- 이벤트 메시지: 비동기 처리 중 메시지 내용이 바뀌지 않게 한다.
- 캐시 값: 캐시에 넣은 데이터가 호출자에 의해 변경되는 일을 막는다.
- 도메인 값 객체: `Money`, `Email`, `UserId`, `OrderNo`처럼 의미 있는 타입을 만든다.

반대로 JPA Entity는 일반적으로 완전한 불변 객체로 만들기 어렵다. Entity는 영속성 컨텍스트, 프록시, 지연 로딩, Dirty Checking, 기본 생성자, 식별자 생성 시점 같은 생명주기를 가진다.

따라서 실무에서는 보통 다음처럼 나눈다.

| 대상 | 권장 설계 |
|---|---|
| 값 객체 | 불변 |
| DTO | 가능하면 불변 |
| 이벤트 메시지 | 불변 |
| 캐시 값 | 불변 또는 방어적 복사 |
| JPA Entity | 식별자와 생명주기를 고려한 제한적 변경 |
| Builder | 생성 과정에서만 가변, 결과 객체는 불변 |

---

## 7. 운영 환경에서의 장점과 비용

### 7.1 장점

불변 객체는 운영에서 다음 문제를 줄인다.

- 캐시에 저장한 값이 호출자 코드에서 바뀌는 문제
- Map Key 변경으로 조회가 실패하는 문제
- 비동기 이벤트 처리 중 메시지 값이 바뀌는 문제
- Spring Singleton Bean에서 공유 상태가 오염되는 문제
- 로그에 남은 값과 실제 처리 값이 달라지는 문제
- 멀티스레드 읽기 공유에서 락이 과도하게 필요한 문제

장애 분석에서도 불변 객체는 유리하다. 특정 시점의 값이 바뀌지 않기 때문에 로그, 이벤트, 스냅샷을 믿고 추적할 수 있다.

### 7.2 비용

불변 객체는 변경마다 새 객체를 만들 수 있다. 객체가 매우 크거나 변경이 매우 빈번하면 allocation과 GC 비용이 커질 수 있다.

그래서 다음 판단이 필요하다.

- 작고 의미 있는 값 객체는 불변으로 만든다.
- 대량 누적 작업은 `StringBuilder` 같은 가변 버퍼를 사용한다.
- 큰 컬렉션은 매번 전체 복사하지 말고 변경 빈도와 공유 범위를 본다.
- 성능 병목이 확인되면 구조적 공유, 배치 처리, 캐시, 전용 자료구조를 검토한다.

불변성은 성능을 항상 좋게 만드는 마법이 아니다. 대신 상태 변경 비용과 동시성 제어 비용을 줄이는 설계 도구다.

---

## 8. 자주 하는 실수

### 8.1 `final`이면 무조건 불변이라고 생각한다

`final List<String>`은 리스트 참조를 바꿀 수 없다는 뜻이지 리스트 내용을 바꿀 수 없다는 뜻이 아니다.

### 8.2 getter에서 내부 가변 객체를 그대로 반환한다

생성자에서 복사했더라도 getter에서 내부 배열이나 리스트를 그대로 반환하면 외부 코드가 수정할 수 있다.

### 8.3 `Collections.unmodifiableList()`를 복사로 착각한다

`Collections.unmodifiableList(original)`은 수정 불가능한 뷰를 만든다. 원본 리스트가 바뀌면 뷰에서도 바뀐 값이 보일 수 있다.

```java
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;

List<String> original = new ArrayList<>();
List<String> view = Collections.unmodifiableList(original);

original.add("changed");
System.out.println(view); // [changed]
```

독립된 불변 리스트가 필요하면 `List.copyOf(original)`을 우선 검토한다.

### 8.4 Builder를 불변 객체로 착각한다

Builder는 보통 생성 과정의 편의를 위한 가변 객체다. 외부에 공유하면 안 된다. 불변이어야 하는 대상은 Builder가 아니라 Builder가 최종 생성하는 객체다.

### 8.5 얕은 불변과 깊은 불변을 구분하지 않는다

객체의 필드 참조만 바뀌지 않는 것은 얕은 불변이다. 내부 요소까지 바뀌지 않아야 의미 있는 깊은 불변이 된다.

---

## 9. 불변 객체 설계 체크리스트

- 클래스가 `final`이거나 상속으로 불변 조건이 깨지지 않게 설계되었는가?
- 모든 필드가 `private final`인가?
- 생성자에서 유효성 검증을 완료하는가?
- 가변 입력을 방어적 복사하는가?
- 내부 가변 상태를 getter로 그대로 노출하지 않는가?
- 컬렉션은 `List.copyOf()`, `Set.copyOf()`, `Map.copyOf()` 등을 적절히 사용하는가?
- 배열은 생성자와 getter에서 모두 복사하는가?
- 내부 요소도 불변이어야 하는 요구인지 확인했는가?
- `equals()`와 `hashCode()` 기준 값이 생성 후 바뀌지 않는가?
- 성능상 대량 복사가 문제가 되는 지점은 측정했는가?

---

## 10. 면접에서 자주 나오는 질문

### 질문 1. 불변 객체란 무엇인가요?

불변 객체는 생성 이후 외부에서 관찰 가능한 상태가 바뀌지 않는 객체다. 필드 재대입을 막는 것뿐 아니라 내부 가변 객체 노출, 방어적 복사, 상속에 의한 상태 변경 가능성까지 통제해야 한다.

### 질문 2. `final` 필드만 사용하면 불변 객체인가요?

아니다. `final`은 참조 재대입을 막을 뿐 참조 대상의 내부 변경을 막지는 않는다. `final List`나 `final byte[]`는 내부 요소를 바꿀 수 있으므로 복사와 불변 컬렉션 처리가 필요하다.

### 질문 3. 불변 객체는 왜 스레드 안전한가요?

객체 생성 후 상태 변경이 없기 때문에 여러 스레드가 동시에 읽어도 값이 경쟁적으로 바뀌지 않는다. 다만 생성 중 `this`가 외부로 노출되거나 내부에 가변 객체가 있으면 안전성이 깨질 수 있다.

### 질문 4. 불변 객체의 단점은 무엇인가요?

변경이 필요할 때 새 객체를 만들어야 하므로 객체 생성과 복사 비용이 생길 수 있다. 큰 컬렉션이나 매우 빈번한 변경 작업에서는 성능 문제가 될 수 있으므로 변경 범위, 공유 범위, 측정 결과를 보고 판단해야 한다.

### 질문 5. Record는 불변 객체인가요?

Record는 컴포넌트 필드가 `final`이고 값 기반 메서드를 자동 제공하므로 불변 값 객체에 적합하다. 하지만 컴포넌트가 `List`, 배열, 사용자 정의 가변 객체라면 깊은 불변이 자동 보장되지 않는다.

---

## 11. 면접 답변 압축

> 불변 객체는 생성 이후 외부에서 관찰 가능한 상태가 변하지 않는 객체입니다. 단순히 필드에 `final`을 붙이는 것만으로는 부족하고, 클래스 상속 제한, `private final` 필드, 생성자 검증, 가변 인자와 반환값에 대한 방어적 복사까지 필요합니다. 불변 객체는 참조를 공유해도 값이 바뀌지 않기 때문에 동시성 읽기 공유에 유리하고, `HashMap`이나 `HashSet`의 Key로 사용할 때 `equals()`와 `hashCode()` 기준 값이 흔들리지 않아 안전합니다. 실무에서는 값 객체, DTO, 이벤트 메시지, 캐시 값, 설정 스냅샷에 자주 사용합니다. 다만 변경마다 새 객체가 만들어질 수 있어 큰 컬렉션이나 반복 변경 작업에서는 복사 비용과 GC 비용을 측정하고, 필요하면 가변 버퍼나 구조적 공유를 검토해야 합니다.

---

## 12. 연결 문서

- [[01-Java-Core/005-Object-Class|Object Class]]
- [[01-Java-Core/006-String|String]]
- [[01-Java-Core/008-StringBuilder-vs-StringBuffer|StringBuilder vs StringBuffer]]
- [[01-Java-Core/009-equals-and-hashCode|equals() & hashCode()]]
- [[01-Java-Core/010-equals-vs-double-equals|== vs equals()]]
- [[01-Java-Core/051-Process-vs-Thread|Process vs Thread]]

---

## 13. 다음 학습 주제

- `Wrapper Class`
- `Auto Boxing & Unboxing`
- `Enum`
- `Collection Framework`
- `HashMap`
- `Thread Safety`
- `JPA Entity Lifecycle`

---

## 14. 핵심 요약

불변 객체는 상태 변경 가능성을 설계 단계에서 제거해 코드 추론, 컬렉션 안정성, 동시성 공유, 운영 진단을 쉽게 만드는 객체 설계 방식이다. Java에서는 `final`, 접근 제한, 방어적 복사, 상속 제한, 값 기반 동등성 계약을 함께 고려해야 한다. 특히 Map/Set Key, 캐시 값, 이벤트 메시지, DTO, 도메인 값 객체는 불변으로 만들수록 실무 안정성이 높아진다.
