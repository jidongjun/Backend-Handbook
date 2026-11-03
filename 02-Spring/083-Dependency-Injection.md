# DI (Dependency Injection)

> DI는 객체가 필요한 협력 객체를 내부에서 직접 선택·생성하거나 조회하는 대신 외부에서 전달받는 방식이다. 생성자에 의존성을 명시하면 업무 객체는 무엇을 사용하는지 드러내면서 조립 정책과 분리될 수 있다.

## 1. 이 장에서 설명할 것

“생성자 주입을 권장한다”는 결론에 앞서 어떤 결합을 줄이는지 설명한다. 구현 교체, 필수 의존성, 테스트와 후보 선택이 핵심이다. Java 17, Spring Framework 6.x와 Spring Boot 3.x를 기준으로 한다.

컨테이너가 조립을 맡는 원칙은 [[02-Spring/082-IoC|082 IoC]], 주입 후 초기화 순서는 [[02-Spring/084-Bean-Lifecycle|084 Bean Lifecycle]]에서 연결한다.

## 2. 무엇이 달라지는가

서비스가 생성자 안에서 `new EmailSender()`를 고정하면 업무 코드가 전송 방식과 생성 정책을 함께 결정한다. 테스트에서도 그 선택을 바꾸기 어렵다.

생성자로 `MessageSender`를 전달받으면 조립 지점이 EmailSender, 다른 구현 또는 테스트 대역을 선택할 수 있다. 업무 서비스에는 실제 알림을 보낸다는 동작만 남는다.

DI가 구현과의 결합을 완전히 없애는 것은 아니다. 서비스는 협력 객체의 계약에 의존한다. 추상화는 교체 가능성과 역할 경계를 명확히 할 때 사용하며 클래스마다 기계적으로 인터페이스를 만들 필요는 없다.

## 3. IoC, DI와 DIP 구분

| 개념 | 핵심 질문 |
|---|---|
| IoC | 생성·조립·호출 등의 제어를 누가 맡는가? |
| DI | 필요한 의존 객체를 어떻게 외부에서 전달하는가? |
| DIP | 상위 정책과 세부 구현의 의존 방향을 어떻게 설계하는가? |

DI는 구체 클래스도 주입할 수 있다. 따라서 DI를 사용했다는 사실만으로 좋은 추상화나 DIP 준수가 자동 완성되지는 않는다. 또한 Spring 없이 `new Service(fakeDependency)`로 조립하는 것도 DI다.

## 4. 주입 방식 선택

| 방식 | 특징 | 주로 판단할 점 |
|---|---|---|
| 생성자 주입 | 필수 관계가 생성 시 드러남, final 필드 가능 | 정상 생성 후 필요한 의존성이 갖춰지도록 설계 |
| setter·메서드 주입 | 생성 후 의존성 설정·변경 가능 | 선택적 관계와 미설정 상태의 동작을 명확히 정의 |
| 필드 주입 | 선언은 짧으나 외부 조립 경로가 드러나지 않음 | plain Java 테스트와 의존성 가시성에 불리할 수 있음 |

생성자가 하나인 Spring 빈은 일반적으로 `@Autowired` 없이 생성자 주입을 받을 수 있다. 여러 생성자가 있는 경우는 후보 선택 규칙을 별도로 확인한다.

생성자 주입이 요청마다 새 의존 객체를 만든다는 뜻은 아니다. 어떤 인스턴스를 전달하는지는 빈 정의와 스코프가 결정한다. final 필드도 참조 재대입을 막을 뿐 내부 객체의 불변성과 스레드 안전성을 보장하지 않는다.

## 5. 타입 후보가 여러 개일 때

Spring은 타입에 맞는 후보를 찾고 선택 규칙을 적용한다. 같은 타입이 여러 개라고 임의로 하나를 고른다고 생각하면 안 된다.

- `@Qualifier`는 후보를 한정하는 선택 기준을 표현한다.
- `@Primary`는 단일 의존성 선택 시 우선 후보를 정할 수 있다.
- 여러 구현 모두가 필요하면 `List<Handler>` 등으로 주입받는 설계도 가능하다.
- 이름 기반 선택에 기대는 경우 컴파일 메타데이터와 버전별 규칙의 영향을 확인한다. 중요한 선택은 명시적으로 표현하는 편이 읽기 쉽다.

`@Primary`는 여러 구현의 역할 구분 자체를 없애지 않으며 컬렉션 주입에서 나머지 후보를 모두 제거한다는 의미도 아니다. 선택적 의존성에는 ObjectProvider 등의 사용을 검토할 수 있지만 필수 의존성 누락을 숨기지 않는다.

## 6. Java 17 예제: 구성에서 구현을 고르고 단위 테스트에서는 대역 사용

독립 실행에는 `org.springframework:spring-context:6.2.7`과 전이 의존성이 필요하다. Boot 프로젝트에서는 사용 중인 의존성 관리를 따른다. 예제 구현은 문자열을 반환하는 학습용이며 실제 이메일·문자 전송을 수행하지 않는다.

```java
import java.util.Objects;
import org.springframework.beans.factory.annotation.Qualifier;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

public class DependencyInjectionDemo {
    interface MessageSender {
        String send(String message);
    }

    static final class EmailSender implements MessageSender {
        public String send(String message) {
            return "email:" + message;
        }
    }

    static final class SmsSender implements MessageSender {
        public String send(String message) {
            return "sms:" + message;
        }
    }

    static final class NotificationService {
        private final MessageSender sender;

        NotificationService(MessageSender sender) {
            this.sender = Objects.requireNonNull(sender);
        }

        String notifyUser(String message) {
            return sender.send(message);
        }
    }

    @Configuration(proxyBeanMethods = false)
    static class Config {
        @Bean
        MessageSender emailSender() {
            return new EmailSender();
        }

        @Bean
        MessageSender smsSender() {
            return new SmsSender();
        }

        @Bean
        NotificationService notificationService(
                @Qualifier("emailSender") MessageSender sender) {
            return new NotificationService(sender);
        }
    }

    public static void main(String[] args) {
        NotificationService unit = new NotificationService(message -> "fake:" + message);
        if (!unit.notifyUser("hello").equals("fake:hello")) {
            throw new AssertionError("plain Java dependency replacement failed");
        }
        try (var context = new AnnotationConfigApplicationContext(Config.class)) {
            NotificationService managed = context.getBean(NotificationService.class);
            if (!managed.notifyUser("hello").equals("email:hello")) {
                throw new AssertionError("qualified dependency was not selected");
            }
            System.out.println("DependencyInjectionDemo OK: fake and qualified sender");
        }
    }
}
```

서비스의 생성자는 그대로인데 조립 지점에 따라 결과가 달라진다. main의 첫 검증에는 Spring 컨테이너가 필요 없다. 두 번째 검증은 실제 컨테이너의 후보 선택을 확인한다. 단위 테스트와 구성 검증은 역할이 다르다.

## 7. 순환 의존성을 어떻게 볼 것인가

생성자에서 A가 B를 요구하고 B가 다시 A를 요구하면 정상적인 생성 순서를 정하기 어렵다. 문제를 setter 주입으로 바꾸기만 하면 설계까지 해결된다고 답하지 않는다.

Spring이 처리할 수 있는 일부 순환 참조가 있더라도 설정과 빈 종류에 따라 제약이 있다. Spring Boot 3.x는 기본적으로 순환 참조를 허용하지 않는다. 생성자 순환을 단순 설정 하나로 모두 해결할 수도 없다.

역할이 섞였는지 먼저 보고 공통 책임 분리, 한 방향 의존, 더 상위의 조정 서비스 등을 검토한다. ObjectProvider나 lazy 참조는 실제 지연 조회 요구가 있을 때 사용할 수 있지만 의존 관계를 숨기는 수단으로 남용하지 않는다.

## 8. 실무에서 흔히 확인하는 문제

### 후보 누락과 중복

필요한 빈이 없으면 스캔 범위·조건·프로필·등록 타입을, 후보가 많으면 Qualifier와 Primary를 확인한다. UnsatisfiedDependencyException 같은 바깥 예외에서 멈추지 않고 실제 원인을 읽는다.

### 지나치게 많은 생성자 인자

필드 주입으로 숨기기 전에 객체의 책임이 너무 큰지 살핀다. 개수가 많다는 사실만으로 무조건 잘못된 설계는 아니며 관련 역할을 나눌 근거를 먼저 찾는다.

### 테스트에서 컨테이너를 항상 시작함

업무 계산을 검증하는 테스트는 대역을 직접 주입해 빠르게 실행할 수 있다. 실제 빈 선택·프록시·설정 검증은 별도 컨테이너 테스트에서 다룬다. 모든 테스트를 mock으로만 바꾸면 실제 구성 오류를 놓칠 수 있다.

### 주입 시점과 실행 시점 혼동

싱글턴 생성자에 의존성을 한 번 주입한 뒤에는 요청 때마다 컨테이너가 다시 선택하지 않는다. prototype을 싱글턴에 직접 주입하는 경우에도 최초 주입 참조를 계속 사용하는 점을 구분한다. 매번 새 객체가 필요하면 별도 조회·스코프 전략을 설계한다.

## 9. 비용과 선택 기준

보통의 주입은 생성·구성 단계에 수행된다. DI를 쓴다는 이유로 모든 메서드 호출마다 다시 의존성을 검색한다고 생각하지 않는다. 지연 프록시나 Provider 같은 기능은 별도의 실행 경계를 갖는다.

핵심 이점은 생성 속도 자체보다 역할을 드러내고 구성 변경과 테스트를 쉽게 하는 데 있다. 필요 이상의 간접 계층이나 인터페이스를 추가하면 코드 탐색 비용도 늘 수 있다. 실제로 교체하거나 분리해야 하는 책임을 기준으로 추상화한다.

## 실전 꼬리 질문

1. **Q1:** 생성자 주입을 사용하는 이유는 무엇인가요?
2. **Q2:** 필드 주입과 비교해 테스트할 때 무엇이 다른가요?
3. **Q3:** 같은 인터페이스의 구현이 두 개면 어떻게 고르나요?
4. **Q4:** 생성자 순환 의존성은 어떻게 해결하겠습니까?

검색 키워드: constructor injection, 필수 의존성, Qualifier, Primary, circular dependency

<details>
<summary>답변·판단 기준 펼치기</summary>

**A1.** 필수 의존성을 생성 시점에 명시하고 조립 책임을 밖으로 분리한다. final 필드와 완성된 상태를 만들기 쉬워진다.

**A2.** 생성자로 대역을 직접 전달해 컨테이너 없이 업무를 테스트할 수 있다. 필드 주입은 의존성이 숨고 외부 조립 경로를 추가로 마련해야 할 수 있다.

**A3.** 역할에 맞게 Qualifier로 후보를 한정하거나 단일 기본 선택에는 Primary를 검토한다. 모든 후보가 필요한 경우에는 컬렉션 주입도 다르다.

**A4.** 책임과 의존 방향을 먼저 확인해 분리한다. 지연 조회나 설정 변경으로 순환을 가리는 것과 설계 개선은 구분한다.

**흔한 오답:** 생성자 주입은 의존 객체를 불변으로 만들고 순환 의존성도 자동 해결합니다.

**30초 답변:** 생성자 주입은 객체에 필요한 협력 관계를 드러내고 조립을 외부에 맡깁니다. 대역 교체와 필수 의존성 검증이 쉬워지지만 인터페이스 설계와 순환 관계까지 자동으로 해결되는 것은 아닙니다.

</details>

## 면접 답변 압축

DI는 객체가 필요한 협력 객체를 내부에서 직접 만들거나 찾는 대신 외부에서 제공받는 방식입니다. 생성자 주입은 필수 의존성을 생성 시점에 드러내고 final 필드를 사용할 수 있어 정상 생성 후의 관계를 명확하게 만듭니다. 업무 코드와 조립 정책을 분리하면 테스트에서 대역을 직접 전달하고 실제 구성에서는 다른 구현을 선택할 수 있습니다. 같은 타입의 후보가 여러 개라면 Qualifier나 Primary 등으로 선택 의도를 표현합니다. 다만 DI 사용만으로 좋은 추상화나 스레드 안전성이 완성되는 것은 아니며 순환 의존성도 책임과 방향부터 재검토해야 합니다. 저는 주입 문법보다 필요한 관계가 명확하고 실제 구성과 테스트에서 검증되는지를 보겠습니다.

## 학습 확인

- 예제의 Qualifier를 제거하면 왜 후보 선택이 모호해지는지 설명한다.
- 같은 서비스를 컨테이너 없이 테스트한 부분과 컨테이너로 검증한 부분의 역할을 구분한다.
- final MessageSender 필드가 전송 구현 내부의 동시성까지 보호하지 않는 이유를 말한다.

## 연결 문서

- [[02-Spring/082-IoC|082 IoC]]
- [[02-Spring/084-Bean-Lifecycle|084 Bean Lifecycle]]
- [[02-Spring/091-Spring-AOP|091 Spring AOP]]
- [[01-Java-Core/011-Immutable-Object|011 Immutable Object]]

## 참고 자료

- [Spring 6.2 Dependency Injection](https://docs.spring.io/spring-framework/reference/6.2/core/beans/dependencies/factory-collaborators.html): 생성자·setter 주입과 순환 관계
- [Qualifier](https://docs.spring.io/spring-framework/reference/6.2/core/beans/annotation-config/autowired-qualifiers.html): 후보 한정의 의미
- [Primary](https://docs.spring.io/spring-framework/reference/6.2/core/beans/annotation-config/autowired-primary.html): 단일 의존성의 기본 후보
- [Boot 3.5 애플리케이션 속성](https://docs.spring.io/spring-boot/3.5/appendix/application-properties/index.html): spring.main.allow-circular-references
