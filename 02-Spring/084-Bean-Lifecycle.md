# Bean Lifecycle

> Spring 빈의 생명주기는 객체 생성만으로 끝나지 않는다. 컨테이너는 의존성 주입, 초기화와 후처리를 거쳐 사용할 참조를 제공하고, 관리 범위에 따라 종료 콜백도 수행한다. 생성자와 초기화 콜백, 프록시 적용 시점을 구분하는 것이 핵심이다.

## 1. 먼저 설명할 순서

Java 17과 Spring Framework 6.x의 일반적인 singleton 빈 생성 경로를 기준으로 한다. FactoryBean, 조기 참조와 일부 특수 후처리 경로까지 이 순서 하나로 일반화하지 않는다.

```text
빈 정의 준비
  -> 생성자·팩터리로 객체 생성
  -> 프로퍼티·필드·메서드 의존성 주입
  -> Aware 등 필요한 컨테이너 콜백
  -> 초기화 전 후처리
  -> afterPropertiesSet, 사용자 정의 init 등 초기화
  -> 초기화 후 후처리, 필요 시 프록시 참조 제공
  -> 사용
  -> 종료 시 스코프가 관리하는 정리 콜백
```

생성자 주입은 객체 생성 단계에 필요한 인자를 제공한다. 생성 후 수행되는 필드·setter 주입과 시점을 구분한다. IoC와 주입 방식은 [[02-Spring/082-IoC|082 IoC]], [[02-Spring/083-Dependency-Injection|083 DI]]를 참고한다.

## 2. 생성자와 초기화 콜백은 왜 나누는가

생성자는 객체의 필수 관계와 기본 불변 조건을 설정하는 데 적합하다. 필드나 setter 주입은 아직 끝나지 않았을 수 있으므로 생성자에서 그런 값에 의존하면 안 된다.

의존성이 설정된 뒤 검증·준비가 필요하면 초기화 콜백을 사용할 수 있다. 다만 애플리케이션 전체가 요청을 받을 준비까지 끝났다는 뜻은 아니다. 긴 원격 호출이나 대량 적재를 넣으면 시작이 지연되고 실패가 전체 기동에 영향을 준다.

생성자에서 곧바로 작업 스레드를 시작하거나 `this`를 외부에 공개하면 미완성 객체를 다른 코드가 사용할 수 있다. 객체를 구성하는 시점과 작업을 시작하는 시점을 구분한다.

## 3. 초기화와 종료 방식

| 방식 | 초기화 | 종료 | 특징 |
|---|---|---|---|
| Jakarta 어노테이션 | @PostConstruct | @PreDestroy | Boot 3.x/Spring 6에서는 jakarta.annotation 패키지 |
| Spring 인터페이스 | InitializingBean.afterPropertiesSet | DisposableBean.destroy | Spring API에 결합됨 |
| 빈 정의 메서드 지정 | @Bean(initMethod=...) | @Bean(destroyMethod=...) | 제삼자 객체에도 적용 가능 |

한 빈에 서로 다른 초기화 메서드를 함께 설정하면 일반적인 순서는 `@PostConstruct` → `afterPropertiesSet()` → 사용자 init 메서드다. 종료도 `@PreDestroy` → `DisposableBean.destroy()` → 사용자 destroy 메서드 순으로 조합할 수 있다. 같은 메서드를 중복 지정했을 때 단순히 횟수만 더해서 예측하지 않는다.

실무에서는 모든 방식을 한 객체에 겹쳐 쓸 필요가 없다. 예제는 차이를 관찰하기 위해 인터페이스와 사용자 메서드를 함께 사용한다.

`@PostConstruct` 자체도 관련 BeanPostProcessor에 의해 처리되는 콜백이다. 모든 초기화 전 후처리기가 끝난 뒤에 별도의 독립 단계로 항상 실행된다고 설명하지 않는다. 여러 후처리기 사이의 실제 순서는 등록·정렬 규약을 봐야 한다.

## 4. BeanPostProcessor는 무엇을 하는가

BeanPostProcessor는 일반적으로 빈 인스턴스의 초기화 전후에 작업하거나 반환 참조를 바꿀 수 있는 확장 지점이다. AOP 자동 프록시 생성도 이 확장 구조와 연결된다.

반면 BeanFactoryPostProcessor는 빈 인스턴스를 후처리하는 것이 아니라 빈 정의 메타데이터 등을 조정하는 단계다. 두 이름을 같은 기능으로 외우지 않는다.

후처리기 자신과 그 초기 생성에 끌려 들어가는 빈은 보통의 후처리·프록시 흐름과 다를 수 있다. 예제에서는 후처리기를 static @Bean으로 두고 업무 빈을 의존성으로 요구하지 않아 불필요한 조기 생성을 줄인다.

## 5. Java 17 실행 예제: 순서를 기록해 확인하기

독립 실습에는 `org.springframework:spring-context:6.2.7`과 전이 의존성이 필요하다. 별도 Jakarta 어노테이션 의존성 없이 순서를 관찰하도록 구성했다.

```java
import java.time.Clock;
import java.util.ArrayList;
import java.util.List;
import org.springframework.beans.factory.DisposableBean;
import org.springframework.beans.factory.InitializingBean;
import org.springframework.beans.factory.annotation.Autowired;
import org.springframework.beans.factory.config.BeanPostProcessor;
import org.springframework.context.annotation.AnnotationConfigApplicationContext;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;

public class BeanLifecycleDemo {
    private static final List<String> events = new ArrayList<>();

    static class ManagedResource implements InitializingBean, DisposableBean {
        private Clock clock;

        ManagedResource() {
            events.add("construct");
        }

        @Autowired
        public void setClock(Clock clock) {
            this.clock = clock;
            events.add("inject");
        }

        @Override
        public void afterPropertiesSet() {
            if (clock == null) {
                throw new IllegalStateException("Clock must be injected first");
            }
            events.add("afterPropertiesSet");
        }

        public void open() {
            events.add("init");
        }

        void use() {
            events.add("use");
        }

        @Override
        public void destroy() {
            events.add("destroy");
        }

        public void close() {
            events.add("close");
        }
    }

    @Configuration(proxyBeanMethods = false)
    static class Config {
        @Bean
        Clock clock() {
            return Clock.systemUTC();
        }

        @Bean(initMethod = "open", destroyMethod = "close")
        ManagedResource resource() {
            return new ManagedResource();
        }

        @Bean
        static BeanPostProcessor trace() {
            return new BeanPostProcessor() {
                @Override
                public Object postProcessBeforeInitialization(Object bean, String name) {
                    if (bean instanceof ManagedResource) {
                        events.add("before");
                    }
                    return bean;
                }

                @Override
                public Object postProcessAfterInitialization(Object bean, String name) {
                    if (bean instanceof ManagedResource) {
                        events.add("after");
                    }
                    return bean;
                }
            };
        }
    }

    public static void main(String[] args) {
        events.clear();
        try (var context = new AnnotationConfigApplicationContext(Config.class)) {
            context.getBean(ManagedResource.class).use();
        }
        List<String> expected = List.of("construct", "inject", "before",
                "afterPropertiesSet", "init", "after", "use", "destroy", "close");
        if (!events.equals(expected)) {
            throw new AssertionError("unexpected lifecycle: " + events);
        }
        System.out.println("BeanLifecycleDemo OK: " + events);
    }
}
```

검증은 주입 후 초기화가 실행되고 컨테이너를 닫은 뒤 종료 콜백이 호출되는지를 확인한다. 단일 스레드의 생명주기 기록 실험이므로 events를 동시성 자료구조로 구성한 예제는 아니다.

이 코드에는 @PostConstruct와 AOP가 없으므로 그 순서까지 실행 검증했다고 해석하지 않는다. 위 단계 설명은 관련 공식 문서와 함께 읽는다.

## 6. 초기화 콜백과 프록시의 경계

일반적인 자동 프록시 생성에서 초기화 콜백은 원본 객체에 수행되고, 초기화 후 처리에서 프록시가 반환될 수 있다. 따라서 `@PostConstruct` 안에서 자신의 `@Transactional` 메서드를 호출하면 평소 외부 호출과 똑같이 Advice가 적용될 것이라고 기대하면 안 된다.

자기 호출 문제와 초기화 시점 문제를 함께 구분한다. 초기화 중 트랜잭션이 실제로 필요하다면 별도의 관리 객체를 통해 적절한 시점에 호출하거나 명시적 트랜잭션 경계 등 목적에 맞는 방법을 검토한다. 모든 초기화 작업을 프록시 노출로 우회하지 않는다.

자세한 호출 흐름은 [[02-Spring/091-Spring-AOP|091 Spring AOP]]에서 다룬다.

## 7. 스코프별 종료 책임

singleton은 컨테이너가 수명과 종료를 관리하는 일반적인 대상이다. prototype은 생성·주입·초기화 이후 컨테이너가 전체 수명을 계속 추적해 종료 콜백까지 자동 실행하는 모델이 아니다. 외부에 넘겨준 자원 정리는 소유자가 설계해야 한다.

request나 session 스코프는 해당 웹 스코프와 수명에 따른다. 일반 ApplicationContext에 모든 웹 스코프가 자동으로 등록되어 있다고 가정하지 않는다.

또한 정상적인 컨텍스트 종료와 OS 강제 종료는 다르다. @PreDestroy나 shutdown hook이 어떤 종료에서도 반드시 실행되는 보장은 없다. 반드시 보존해야 할 업무 상태를 마지막 메모리 콜백에만 의존시키지 않는다.

## 8. 시작·종료와 readiness

필수 설정이나 연결 정보가 잘못되었는데 예외를 삼키고 정상 준비 상태로 만드는 것은 이후 요청 실패를 늦추는 일이 될 수 있다. 반대로 외부 장애 때문에 프로세스를 무한히 시작 대기시키는 정책도 적절한지 판단해야 한다.

초기화 콜백, 컨텍스트 refresh 완료, Boot의 시작 이벤트와 readiness, 실제 비동기 작업 시작은 서로 다른 경계다. 시작/정지 참여가 필요한 컴포넌트에는 Lifecycle·SmartLifecycle 같은 별도 추상화도 있다. 단순 init/destroy 메서드와 같은 기능으로 보지 않는다.

종료할 때는 신규 작업 수용 중지, 진행 작업 처리, 풀과 연결 종료의 책임을 구분한다. 자신의 컴포넌트가 소유한 자원인지 확인하고 프레임워크가 관리하는 공유 자원을 임의로 닫지 않는다.

## 9. 흔히 확인하는 문제

| 증상 | 확인할 경계 |
|---|---|
| 생성자에서 주입 필드가 null | 생성자 실행과 필드 주입 시점 |
| 일부 빈의 초기화가 빠짐 | 직접 new한 객체인지, 후처리기 등록·실행 여부 |
| 종료 후 스레드가 남음 | 풀 소유권과 정상 종료 경로, 미완료 작업 |
| prototype 자원이 정리되지 않음 | 종료 책임을 컨테이너에 잘못 기대했는지 |
| 초기화 메서드의 AOP가 동작하지 않음 | 프록시 생성 시점과 호출 경로 |

실제 분석에서는 예외 원인과 초기화 로그를 해당 빈 이름에 연결한다. 순서를 외우는 것만으로 비동기 시작, 초기화 실패나 강제 종료 문제까지 해결되지는 않는다.

## 실전 꼬리 질문

1. **Q1:** Bean이 만들어진 뒤 초기화되기까지 어떤 순서인가요?
2. **Q2:** 생성자와 @PostConstruct는 어떤 점이 다른가요?
3. **Q3:** BeanPostProcessor는 어디에서 사용되나요?
4. **Q4:** prototype에도 종료 콜백이 자동 호출되나요?

검색 키워드: lifecycle callback, PostConstruct, BeanPostProcessor, init-method, prototype destruction

<details>
<summary>답변·판단 기준 펼치기</summary>

**A1.** 일반적인 경로에서 객체 생성, 생성 후 의존성 설정, 초기화 전 후처리와 초기화 콜백, 초기화 후 후처리를 구분한다. 생성자 주입은 생성 단계에 들어간다.

**A2.** 생성자는 필수 상태를 만드는 시점이고 필드·setter 주입이 끝나지 않았을 수 있다. @PostConstruct는 의존성이 설정된 뒤 수행되는 초기화 콜백이며 서비스 전체 readiness와 같지는 않다.

**A3.** 빈 인스턴스의 초기화 전후를 확장하고 반환 참조를 바꿀 수 있다. 자동 프록시와 어노테이션 처리에도 관련되며 빈 정의를 조정하는 BeanFactoryPostProcessor와 구분한다.

**A4.** 일반적인 prototype은 컨테이너가 이후 수명을 추적해 정리까지 맡지 않는다. 사용 측에서 자원 정리 책임을 설계해야 한다.

**흔한 오답:** 생성자에서 모든 주입과 프록시가 끝나고 종료 콜백은 어떤 종료에서도 반드시 실행됩니다.

**30초 답변:** Bean은 객체 생성 이후 주입·초기화·후처리를 거쳐 사용되고, 관리 스코프의 책임에 따라 정리됩니다. 생성자, 초기화 콜백과 프록시 시점을 나누어 보고 정상 컨테이너 종료와 강제 종료도 구분해야 합니다.

</details>

## 면접 답변 압축

Spring 빈의 생명주기는 생성, 의존성 설정, 초기화와 후처리, 사용과 종료로 이해할 수 있습니다. 생성자 주입은 생성 단계에 필요하며 필드와 setter 주입은 이후 수행되므로 생성자에서 모든 값이 준비되었다고 가정하면 안 됩니다. 초기화에는 PostConstruct, InitializingBean과 사용자 init 메서드를 사용할 수 있고 BeanPostProcessor가 이 흐름을 확장하거나 프록시 참조를 제공할 수 있습니다. 따라서 초기화 콜백에서 자기 메서드를 호출할 때 외부 프록시 호출과 같은 효과를 기대하지 않습니다. 종료는 singleton과 prototype 등 스코프별 책임이 다르며 강제 종료까지 콜백이 보장되지는 않습니다. 저는 자원의 소유자와 실제로 준비·정리가 끝나는 시점을 코드로 확인하겠습니다.

## 학습 확인

- 예제에서 setter와 afterPropertiesSet의 실행 순서를 바꿀 수 없는 이유를 설명한다.
- 기록된 before/after가 어느 단계를 감싸는지 말한다.
- prototype으로 바꾸면 종료 기록에 무엇을 기대하면 안 되는지 먼저 예상한다.

## 연결 문서

- [[02-Spring/082-IoC|082 IoC]]
- [[02-Spring/083-Dependency-Injection|083 DI]]
- [[02-Spring/091-Spring-AOP|091 Spring AOP]]
- [[01-Java-Core/058-Thread-Pool|058 Thread Pool]]

## 참고 자료

- [Spring 6.2 Bean Lifecycle](https://docs.spring.io/spring-framework/reference/6.2/core/beans/factory-nature.html): 초기화·종료·Lifecycle 계약
- [Container Extension Points](https://docs.spring.io/spring-framework/reference/6.2/core/beans/factory-extension.html): BeanPostProcessor와 조기 생성
- [PostConstruct와 PreDestroy](https://docs.spring.io/spring-framework/reference/6.2/core/beans/annotation-config/postconstruct-and-predestroy-annotations.html): Jakarta 콜백
- [Bean Scopes](https://docs.spring.io/spring-framework/reference/6.2/core/beans/factory-scopes.html): prototype의 종료 책임
