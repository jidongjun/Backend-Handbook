# == vs equals()

> [!summary]
> `==`는 원시 타입에서는 값을 비교하지만, 참조 타입에서는 두 참조가 같은 객체를 가리키는지 비교한다. `equals()`는 객체가 정의한 논리적 동등성을 비교하는 메서드다. Java 백엔드에서 이 차이를 혼동하면 문자열 비교 실패, Wrapper 비교 착시, DTO와 Entity 비교 오류, 캐시 키 조회 실패 같은 버그가 생긴다. 기본 원칙은 원시 타입은 `==`, 객체의 값 비교는 `equals()` 또는 `Objects.equals()`를 사용하는 것이다.

## 1. 개요

Java에서 `==`와 `equals()`는 모두 같음을 다루지만 비교하는 기준이 다르다.

```java
String a = new String("java");
String b = new String("java");

System.out.println(a == b);      // false
System.out.println(a.equals(b)); // true
```

`a`와 `b`는 같은 문자열 내용을 가지지만 서로 다른 객체다. `==`는 두 참조가 같은 객체를 가리키는지 비교하므로 false이고, `String.equals()`는 문자열 내용을 비교하도록 재정의되어 있으므로 true다.

이 주제는 [[01-Java-Core/006-String|String]], [[01-Java-Core/007-String-Pool|String Pool]], [[01-Java-Core/009-equals-and-hashCode|equals() & hashCode()]]와 이어진다.

## 2. 왜 필요한가

### 테스트에서는 통과하고 운영에서는 실패할 수 있다

문자열 리터럴은 String Pool 때문에 같은 인스턴스를 참조할 수 있다.

```java
String a = "ACTIVE";
String b = "ACTIVE";

System.out.println(a == b); // true일 수 있다
```

이 결과를 보고 문자열 비교에 `==`를 써도 된다고 착각하면 위험하다. DB, HTTP 요청, JSON 파싱, 파일 입력으로 들어온 문자열은 같은 내용이어도 다른 객체일 수 있다.

```java
String status = new String("ACTIVE");

if (status == "ACTIVE") {
    // 실행되지 않을 수 있다
}
```

운영 데이터는 대부분 런타임에 만들어진다. 따라서 값 비교에는 `equals()`가 필요하다.

### 객체 설계 의도를 드러낸다

`==`는 객체 정체성(identity)을 비교한다. `equals()`는 객체가 정의한 논리적 동등성(equality)을 비교한다.

예를 들어 같은 주문 번호를 가진 `OrderId` 두 개는 서로 다른 인스턴스라도 논리적으로 같은 값일 수 있다. 이런 타입은 `equals()`를 재정의해야 하고, 사용하는 쪽은 `==`가 아니라 `equals()`로 비교해야 한다.

## 3. 핵심 개념

### 원시 타입에서의 ==

원시 타입에서는 `==`가 값을 비교한다.

```java
int a = 10;
int b = 10;

System.out.println(a == b); // true
```

`int`, `long`, `boolean`, `char`, `double` 같은 원시 타입은 객체 참조가 아니므로 `==`가 값 비교다.

### 참조 타입에서의 ==

참조 타입에서는 `==`가 참조 동일성을 비교한다.

```java
Object a = new Object();
Object b = new Object();

System.out.println(a == b); // false
```

두 객체가 내용상 같아 보이더라도 같은 인스턴스가 아니면 `==`는 false다.

### equals()

`equals()`는 객체가 스스로 정의한 논리적 동등성 비교다. `Object`의 기본 구현은 참조 동일성과 같지만, `String`, `Integer`, `LocalDate`, Record, 많은 값 객체는 값을 기준으로 재정의한다.

```java
String a = "java";
String b = new String("java");

System.out.println(a.equals(b)); // true
```

### Objects.equals()

비교 대상이 null일 수 있으면 `Objects.equals()`가 안전하다.

```java
import java.util.Objects;

String a = null;
String b = "java";

System.out.println(Objects.equals(a, b)); // false
```

`a.equals(b)`처럼 호출하면 `a`가 null일 때 `NullPointerException`이 발생한다.

## 4. 비교 판단 흐름

```mermaid
flowchart TD
    A[Need comparison] --> B{Primitive type?}
    B -->|Yes| C[Use ==]
    B -->|No| D{Need same object identity?}
    D -->|Yes| E[Use ==]
    D -->|No| F{Null possible?}
    F -->|Yes| G[Use Objects.equals]
    F -->|No| H[Use equals]
    H --> I{Hash collection key?}
    G --> I
    I -->|Yes| J[Check equals and hashCode contract]
    I -->|No| K[Done]
```

대부분의 비즈니스 값 비교는 참조 동일성이 아니라 논리적 동등성 비교다. 따라서 객체 값 비교에서는 `equals()`가 기본 선택이다.

## 5. 상세 설명

### String 비교

`String`은 가장 흔한 함정이다.

```java
String a = "java";
String b = "ja" + "va";

System.out.println(a == b); // true일 수 있다
```

컴파일 타임 상수 결합은 같은 리터럴로 처리될 수 있다. 하지만 런타임 값이 섞이면 달라진다.

```java
String prefix = "ja";
String a = prefix + "va";
String b = "java";

System.out.println(a == b);      // false
System.out.println(a.equals(b)); // true
```

String Pool 때문에 `==`가 true가 되는 사례는 값 비교 규칙이 아니라 JVM의 문자열 리터럴 관리 결과다.

### Wrapper 타입 비교

Wrapper 타입도 주의해야 한다.

```java
Integer a = 100;
Integer b = 100;
System.out.println(a == b); // true일 수 있다

Integer x = 1000;
Integer y = 1000;
System.out.println(x == y); // false일 수 있다
```

작은 정수 값은 캐시될 수 있어 `==`가 true처럼 보일 수 있다. 하지만 Wrapper 객체의 값 비교에는 `equals()`를 사용해야 한다.

```java
System.out.println(x.equals(y)); // true
```

단, 비교 중 unboxing이 일어나면 null에서 NPE가 발생할 수 있다.

```java
Integer count = null;

if (count == 0) { // NullPointerException
    System.out.println("zero");
}
```

### Enum 비교

Enum은 예외적으로 `==` 비교가 권장된다.

```java
OrderStatus status = OrderStatus.PAID;

if (status == OrderStatus.PAID) {
    // OK
}
```

Enum 상수는 JVM 안에서 고유한 인스턴스로 관리된다. `status == OrderStatus.PAID`는 status가 null이어도 false이므로 NPE가 나지 않는다.

### 도메인 값 객체 비교

값 객체는 `equals()`와 `hashCode()`를 함께 구현해야 한다.

```java
public record OrderId(String value) {
    public OrderId {
        if (value == null || value.isBlank()) {
            throw new IllegalArgumentException("value must not be blank");
        }
    }
}
```

Record는 컴포넌트 기반 `equals()`와 `hashCode()`를 자동 생성한다. 이런 값 객체는 `==`가 아니라 `equals()`로 비교해야 한다.

## 6. Java 17 예제

### 문자열 비교 실패

```java
public class StringComparisonExample {
    public static void main(String[] args) {
        String requestStatus = new String("ACTIVE");

        System.out.println(requestStatus == "ACTIVE");      // false
        System.out.println(requestStatus.equals("ACTIVE")); // true
    }
}
```

### null-safe 비교

```java
import java.util.Objects;

public class NullSafeEqualsExample {
    public static void main(String[] args) {
        String fromRequest = null;
        String expected = "ACTIVE";

        System.out.println(Objects.equals(fromRequest, expected)); // false
        System.out.println("ACTIVE".equals(fromRequest));          // false
    }
}
```

상수 문자열을 왼쪽에 두는 방식도 null-safe하다. 다만 두 값이 모두 변수이고 null 가능성이 있으면 `Objects.equals()`가 더 명확하다.

### Wrapper 비교

```java
public class WrapperComparisonExample {
    public static void main(String[] args) {
        Integer a = 1000;
        Integer b = 1000;

        System.out.println(a == b);      // false일 수 있다
        System.out.println(a.equals(b)); // true
    }
}
```

### Enum 비교

```java
public class EnumComparisonExample {
    enum OrderStatus {
        CREATED, PAID, CANCELED
    }

    public static void main(String[] args) {
        OrderStatus status = OrderStatus.PAID;

        if (status == OrderStatus.PAID) {
            System.out.println("paid");
        }
    }
}
```

## 7. 운영 환경 활용

### API 요청 값 비교

HTTP 요청 파라미터, Header, JSON Body 값은 런타임에 생성된 문자열이다. 리터럴과 같은 내용이라도 같은 객체라는 보장이 없다.

```java
if ("ACTIVE".equals(request.status())) {
    activate();
}
```

문자열 상태 값이 여러 곳에서 쓰이면 Enum이나 도메인 타입으로 변환하는 편이 더 안전하다.

### 캐시와 컬렉션

`equals()`가 올바르게 구현되어 있어도 사용하는 쪽에서 `==`로 비교하면 도메인 동등성이 무시된다. 반대로 `HashMap` key로 사용할 객체는 `equals()`뿐 아니라 `hashCode()`도 함께 맞아야 한다.

### 테스트 착시

테스트 데이터가 모두 리터럴이면 `==` 비교 버그가 드러나지 않을 수 있다. 운영에서는 DB, API, Kafka, Redis 등에서 역직렬화된 값이 들어오므로 테스트에도 런타임 생성 값을 넣어야 한다.

## 8. 성능 및 메모리 고려 사항

`==`는 참조 값만 비교하므로 매우 빠르다. `equals()`는 객체 구현에 따라 필드를 비교하므로 더 많은 비용이 들 수 있다. 하지만 비즈니스 정확성을 위해 값 비교가 필요하다면 비용 때문에 `==`를 선택하면 안 된다.

성능을 고려할 때는 다음처럼 접근한다.

- 비교 기준 필드를 작고 안정적으로 유지한다.
- 값 객체를 불변으로 만든다.
- 큰 객체 그래프 전체를 `equals()`에 넣지 않는다.
- 컬렉션 key라면 `hashCode()` 분포와 비용도 같이 본다.
- 문자열 대량 비교에서는 정규화와 캐시 전략을 별도로 검토한다.

## 9. 동시성과 스레드 안전성

`==` 자체는 참조 값을 읽는 비교라 동시성 문제가 거의 없다. 하지만 `equals()`는 객체 내부 상태를 읽는다. 동등성에 사용되는 필드가 변경 가능하고 여러 스레드가 동시에 바꾸면 비교 결과가 일관되지 않을 수 있다.

Map/Set key로 쓰는 객체는 불변으로 설계하는 것이 좋다. 특히 `ConcurrentHashMap`에서도 key의 `equals()`와 `hashCode()` 계약은 그대로 중요하다.

## 10. 실패 시나리오와 문제 해결

### 장애 시나리오 1: 상태 값 비교 실패

증상:

- 요청의 `status`가 `ACTIVE`인데 조건문이 실행되지 않는다.
- 테스트에서는 통과한다.
- 운영 입력은 JSON 또는 DB에서 온 값이다.

원인:

- 문자열 값을 `==`로 비교했다.

대응:

```java
if ("ACTIVE".equals(status)) {
    activate();
}
```

또는 요청 경계에서 Enum으로 변환한다.

### 장애 시나리오 2: Wrapper 비교가 값에 따라 다르다

증상:

- `Integer` 비교가 어떤 값에서는 true, 어떤 값에서는 false다.

원인:

- Wrapper 객체를 `==`로 비교했고, 일부 값은 캐시 때문에 같은 참조가 되었다.

대응:

- Wrapper 값 비교는 `equals()` 또는 원시 타입 변환 후 비교한다.
- null 가능성이 있으면 unboxing NPE를 주의한다.

### 장애 시나리오 3: Entity 비교 결과가 기대와 다르다

증상:

- 같은 DB row를 표현하는 객체인데 `==`는 false다.
- 다른 영속성 컨텍스트에서 가져온 Entity 비교가 실패한다.

원인:

- 참조 동일성과 도메인 식별자 동등성을 혼동했다.

대응:

- Entity의 동등성 전략을 프로젝트 기준으로 정한다.
- 식별자 기반 비교와 프록시 문제를 검토한다.
- 단순 객체 참조 비교를 비즈니스 동등성으로 사용하지 않는다.

## 11. 진단 방법

### 코드 검색

```text
rg "==\s*\"|\".*\"\s*==" src
```

문자열 리터럴과 `==` 비교하는 코드를 우선 찾는다. Wrapper, BigDecimal, LocalDate, UUID 같은 값 타입도 `==` 비교 여부를 확인한다.

### 테스트 보강

리터럴이 아닌 런타임 생성 값을 테스트에 넣는다.

```java
String status = new String("ACTIVE");
assertThat(service.isActive(status)).isTrue();
```

이런 테스트는 `==` 비교 버그를 드러내기 쉽다.

## 12. 흔한 실수

### String을 ==로 비교한다

문자열 리터럴에서는 우연히 동작할 수 있지만 운영 입력에서는 깨진다.

### Wrapper 타입을 ==로 비교한다

캐시 범위 때문에 값에 따라 결과가 달라질 수 있다.

### equals()를 호출하는 대상이 null일 수 있음을 잊는다

`value.equals(expected)`에서 `value`가 null이면 NPE가 발생한다.

### Enum도 equals()를 써야 한다고 생각한다

Enum은 `==` 비교가 명확하고 일반적으로 권장된다.

### 객체 비교에서 정체성과 동등성을 구분하지 않는다

같은 객체여야 하는지, 같은 값이면 되는지 요구사항을 먼저 정해야 한다.

## 13. 모범 사례

- 원시 타입 값 비교에는 `==`를 사용한다.
- 객체 값 비교에는 `equals()`를 사용한다.
- null 가능성이 있으면 `Objects.equals()`를 사용한다.
- 문자열 비교는 리터럴 Pool 결과에 의존하지 않는다.
- Enum 비교에는 `==`를 사용한다.
- Wrapper 타입은 `==` 착시와 unboxing NPE를 주의한다.
- 도메인 값 객체는 `equals()`와 `hashCode()`를 함께 설계한다.
- Entity는 참조 동일성, 식별자 동등성, 프록시 문제를 구분한다.
- 테스트에는 리터럴뿐 아니라 런타임 생성 값을 포함한다.

## 14. 면접 답변 압축

`==`는 원시 타입에서는 값을 비교하지만, 참조 타입에서는 두 변수가 같은 객체를 가리키는지 비교합니다. `equals()`는 객체가 정의한 논리적 동등성을 비교하는 메서드입니다. 그래서 `new String("java")` 두 개는 내용은 같아도 서로 다른 객체이므로 `==`는 false이고 `equals()`는 true가 됩니다. 문자열 리터럴이나 작은 Wrapper 값은 Pool이나 캐시 때문에 `==`가 true처럼 보일 수 있지만, 이것을 값 비교 규칙으로 보면 운영 입력에서 버그가 납니다. 실무에서는 원시 타입과 Enum은 주로 `==`, 객체 값 비교는 `equals()`나 `Objects.equals()`를 사용합니다. 특히 API 요청 값, DB 조회 값, JSON 파싱 값은 런타임에 생성되므로 문자열 비교는 `equals()`가 원칙입니다. 결론적으로 `==`는 정체성 비교, `equals()`는 동등성 비교이며, 어떤 같음을 원하는지 먼저 구분해야 합니다.

## 15. 면접 질문

### Q1. `==`와 `equals()`의 차이는 무엇인가요?

`==`는 원시 타입에서는 값을 비교하고, 참조 타입에서는 같은 객체를 가리키는지 비교합니다. `equals()`는 객체가 정의한 논리적 동등성을 비교합니다. `String`처럼 값을 기준으로 `equals()`를 재정의한 타입은 내용이 같으면 true가 됩니다.

### Q2. String 비교에서 왜 `==`를 쓰면 안 되나요?

문자열 리터럴은 String Pool 때문에 `==`가 true가 될 수 있지만, 런타임에 생성된 문자열은 같은 내용이어도 다른 객체일 수 있습니다. 운영 입력은 대부분 런타임에 생성되므로 문자열 값 비교에는 `equals()`를 써야 합니다.

### Q3. Enum은 왜 `==`로 비교해도 되나요?

Enum 상수는 JVM 안에서 고유한 인스턴스로 관리됩니다. 따라서 같은 Enum 상수인지 비교할 때 `==`가 명확하고, null 값과 비교해도 NPE가 나지 않아 일반적으로 권장됩니다.

### Q4. Wrapper 타입 비교에서 `==`가 위험한 이유는 무엇인가요?

Wrapper 타입은 객체다. 일부 작은 값은 캐시되어 `==`가 true일 수 있지만, 캐시 범위를 벗어나면 같은 값이어도 false일 수 있습니다. 값 비교는 `equals()`를 사용하고, unboxing 중 null NPE도 조심해야 합니다.

### Q5. `Objects.equals()`는 언제 쓰나요?

비교 대상 중 하나가 null일 수 있을 때 사용합니다. 내부적으로 두 값이 모두 null이면 true, 하나만 null이면 false, 둘 다 null이 아니면 `equals()`를 호출하므로 null-safe 비교를 명확하게 표현할 수 있습니다.

## 16. 후속 질문

- `String Pool` 때문에 `==`가 true가 되는 경우는 언제인가요?
- `new String("java")`는 왜 다른 참조가 되나요?
- `Integer` 캐시는 어떤 비교 착시를 만들 수 있나요?
- `BigDecimal` 비교에서 `equals()`와 `compareTo()`는 어떻게 다른가요?
- Entity 비교에서 `==`와 `equals()`를 어떻게 구분해야 하나요?
- `equals()`를 재정의하면 왜 `hashCode()`도 재정의해야 하나요?

## 17. 면접관의 관점

면접관은 단순히 "==는 주소, equals는 값"이라는 말만 듣고 싶은 것이 아니다. 다음을 확인한다.

- 원시 타입과 참조 타입에서 `==`의 의미를 구분하는가
- String Pool으로 인한 착시를 설명할 수 있는가
- Wrapper 캐시와 unboxing NPE를 아는가
- Enum 비교 예외를 알고 있는가
- 비즈니스 값 비교와 객체 정체성 비교를 구분하는가
- `equals()`와 `hashCode()` 계약까지 연결할 수 있는가

## 18. 시니어 수준의 답변

`==`와 `equals()`의 차이는 정체성과 동등성의 차이입니다. 원시 타입에서 `==`는 값을 비교하지만, 객체 참조에서는 두 변수가 같은 인스턴스를 가리키는지 비교합니다. 반면 `equals()`는 클래스가 정의한 논리적 동등성을 비교하므로 `String`, 값 객체, Record처럼 값 의미를 가진 타입에서 중요합니다.

실무에서는 문자열 리터럴이나 Wrapper 캐시 때문에 `==`가 우연히 true가 되는 사례를 조심해야 합니다. 테스트 데이터가 리터럴이면 통과하지만, 운영에서 JSON이나 DB로부터 생성된 문자열은 같은 내용이어도 다른 객체라서 조건문이 실패할 수 있습니다.

기본 규칙은 원시 타입은 `==`, Enum도 `==`, 객체 값 비교는 `equals()` 또는 null-safe한 `Objects.equals()`를 쓰는 것입니다. 도메인 객체라면 어떤 필드가 논리적 동등성을 정의하는지 먼저 정하고, 해시 컬렉션에 쓰이면 `hashCode()` 계약까지 함께 맞춰야 합니다.

## 19. 흔한 오답

### "==는 주소 비교이고 equals는 값 비교입니다."

대체로 방향은 맞지만 불완전하다. Java에서 참조는 실제 메모리 주소 자체라고 단정하기보다 같은 객체를 가리키는 참조 동일성 비교라고 말하는 편이 정확하다. 또한 `equals()`가 항상 값 비교인 것도 아니며, 재정의하지 않으면 `Object.equals()`는 참조 동일성 기준이다.

### "String 리터럴은 ==로 비교해도 됩니다."

위험하다. 리터럴끼리는 true일 수 있지만 운영 입력은 리터럴이 아닐 수 있다. 문자열 값 비교는 `equals()`가 원칙이다.

### "Enum도 equals()가 더 객체지향적입니다."

Enum은 `==`가 명확하고 일반적으로 권장된다. null 비교에서도 안전하다.

### "equals()만 맞으면 컬렉션에서도 문제 없습니다."

해시 기반 컬렉션에서는 `hashCode()` 계약도 함께 맞아야 한다.

## 20. 운영 경험 체크리스트

- 문자열 리터럴과 `==` 비교하는 코드가 있는가?
- 테스트 데이터가 리터럴에만 의존하지 않는가?
- API, DB, 메시지에서 온 값은 `equals()`로 비교하는가?
- Wrapper 객체를 `==`로 비교하지 않는가?
- unboxing NPE 가능성을 검토했는가?
- Enum 비교는 `==`로 명확하게 처리하는가?
- 값 객체의 `equals()`와 `hashCode()` 기준이 일치하는가?
- Entity 비교에서 프록시와 식별자 전략을 고려했는가?

## 21. 면접 직전 10분 요약

- 원시 타입에서 `==`는 값 비교다.
- 참조 타입에서 `==`는 같은 객체를 가리키는지 비교한다.
- `equals()`는 논리적 동등성 비교 메서드다.
- `Object.equals()` 기본 구현은 참조 동일성 기준이다.
- `String.equals()`는 문자열 내용을 비교한다.
- String Pool 때문에 `==`가 true가 되는 사례를 일반화하면 안 된다.
- Wrapper 타입은 캐시 때문에 `==` 결과가 값에 따라 달라질 수 있다.
- Enum은 `==` 비교가 일반적으로 권장된다.
- null 가능성이 있으면 `Objects.equals()`를 사용한다.
- 해시 컬렉션 key라면 `equals()`와 `hashCode()` 계약을 함께 봐야 한다.

## 22. 관련 주제

- [[01-Java-Core/005-Object-Class|Object Class]]
- [[01-Java-Core/006-String|String]]
- [[01-Java-Core/007-String-Pool|String Pool]]
- [[01-Java-Core/009-equals-and-hashCode|equals() & hashCode()]]
- `Wrapper Class`
- `Auto Boxing & Unboxing`
- `Enum`
- `Immutable Object`

## 23. 요약

`==`와 `equals()`는 같은 것을 비교하는 도구가 아니다. `==`는 원시 타입에서는 값, 참조 타입에서는 같은 객체인지 확인한다. `equals()`는 객체가 정의한 논리적 동등성을 비교한다.

실무에서는 이 차이가 문자열 상태 비교, Wrapper 비교, 도메인 값 객체, Entity 비교, 캐시와 컬렉션 key에서 버그로 이어진다. 문자열과 도메인 값은 `equals()` 또는 `Objects.equals()`로 비교하고, Enum과 원시 타입은 `==`를 사용하는 기준을 명확히 잡아야 한다.
