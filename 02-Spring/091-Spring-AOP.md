# Spring AOP

> Spring AOP는 프록시를 통해 메서드 실행의 앞뒤에 공통 동작을 적용하는 기능이다. 로깅·트랜잭션·권한 검사 등의 관심사를 업무 코드와 분리할 수 있지만, 실제 호출이 프록시를 통과해야 한다는 경계를 이해해야 한다.

## 1. 먼저 답할 질문

“어노테이션을 붙이면 동작한다”에 앞서 누가 어떤 객체를 호출하는지 설명한다. 핵심 흐름은 호출자 → 프록시 → Advice 체인 → 대상 객체다.

Java 17, Spring Framework 6.x와 Spring Boot 3.x를 기준으로 한다. IoC에서 관리되는 참조와 후처리 시점은 [[02-Spring/082-IoC|082 IoC]], [[02-Spring/084-Bean-Lifecycle|084 Bean Lifecycle]]을 참고한다.

## 2. 왜 공통 기능을 분리하는가

여러 서비스에 같은 처리 시간 기록이나 접근 검사 코드를 복사하면 정책 변경과 예외 처리 규칙이 흩어진다. AOP로 적용 대상을 정하고 공통 동작을 일관되게 배치할 수 있다.

그러나 주문 가능 여부나 가격 계산처럼 업무의 핵심 의미까지 모두 숨은 Advice에 넣으면 코드 흐름을 이해하기 어려워질 수 있다. 공통 정책과 명시적인 업무 흐름을 구분한다.

## 3. 용어를 호출 흐름에 연결하기

| 용어 | 의미 | 읽는 방법 |
|---|---|---|
| Aspect | 공통 관심사를 묶은 모듈 | 무엇을 여러 곳에 적용하는가 |
| Join Point | 적용 가능한 실행 지점 | Spring AOP에서는 메서드 실행 지점 |
| Pointcut | 적용할 지점을 고르는 조건 | 어떤 메서드에 적용하는가 |
| Advice | 선택한 지점에서 수행하는 동작 | 언제 무엇을 실행하는가 |
| Target | 원래 업무 객체 | 실제 업무 메서드의 주체 |
| Proxy | 호출을 받아 Advice와 Target으로 연결하는 객체 | 호출자가 통과해야 하는 경계 |
| Advisor | Pointcut과 Advice를 결합하는 Spring 구성 | 어떤 조건과 동작을 묶는가 |

Spring AOP가 생성자 실행, 필드 접근과 모든 내부 호출을 직접 가로챈다고 생각하지 않는다. AspectJ의 컴파일·로드 타임 위빙과 프록시 기반 AOP는 적용 모델이 다르다.

## 4. Advice 종류와 예외 경로

| 종류 | 실행 시점 | 주의할 의미 |
|---|---|---|
| Before | 대상 호출 전 | 예외를 던져 호출을 중단할 수 있지만 반환값을 직접 대체하는 구조는 아님 |
| After Returning | 정상 반환 후 | 실패한 호출에는 적용되지 않음 |
| After Throwing | 예외로 끝난 경우 | 지정한 예외 매칭을 고려 |
| After | 종료 시, finally 의미 | 정상·예외 경로의 정리 등에 사용 |
| Around | 호출 전체를 감쌈 | proceed 여부·횟수와 반환·예외 전파를 직접 제어 |

Around에서 proceed를 호출하지 않으면 원래 메서드를 실행하지 않을 수 있다. 재시도 때문에 여러 번 호출한다면 대상 업무의 멱등성도 판단해야 한다. 단순 로깅을 위해 업무 예외를 삼키면 호출자와 트랜잭션 동작이 달라질 수 있다.

AspectJ 스타일의 @Around에서는 ProceedingJoinPoint.proceed()를 사용한다. 아래 저수준 예제의 MethodInterceptor에서는 MethodInvocation.proceed()로 체인을 이어간다. 역할은 비슷하지만 API 타입은 다르다.

## 5. JDK 동적 프록시와 CGLIB

일반적인 Spring Framework의 기본 선택은 인터페이스가 있으면 JDK 프록시, 없으면 클래스 기반 프록시다. 설정으로 클래스 기반을 강제할 수 있다. Boot의 자동 설정과 이 기본 규칙을 구분한다.

| 관점 | JDK 동적 프록시 | CGLIB 클래스 기반 프록시 |
|---|---|---|
| 기반 | 인터페이스 구현 | 대상 클래스의 하위 클래스 |
| 호출 계약 | 프록시가 구현한 인터페이스 | 재정의 가능한 대상 메서드 |
| 대상 클래스가 final | 인터페이스 경유 프록시라면 가능 | 상속할 수 없어 제한 |
| final·private 메서드 | 인터페이스 호출 경로 여부를 따져야 함 | 재정의할 수 없어 Advice 적용 제한 |

static 호출은 일반적인 인스턴스 프록시로 가로채지 못한다. JDK 프록시를 구현 클래스 타입으로 캐스팅하려 하면 실패할 수 있으므로 주입·조회 타입도 확인한다.

Spring Boot 3.x의 AOP 자동 설정은 기본적으로 클래스 기반 프록시를 사용한다. `spring.aop.proxy-target-class=false` 등 설정과 실제 참조를 확인하고 “인터페이스가 있으니 Boot에서도 반드시 JDK 프록시”라고 단정하지 않는다.

## 6. 자기 호출이 프록시를 우회하는 이유

```text
외부 호출: caller -> proxy -> advice -> target.step()

자기 호출: caller -> proxy -> advice -> target.run()
                                           -> this.step()
```

run 안에서 실행한 step은 대상 객체 내부의 직접 호출이다. 프록시로 다시 들어가지 않으므로 step에 매칭되는 Advice가 별도로 실행되지 않는다. CGLIB로 바꾸어도 Spring의 프록시 기반 자기 호출 문제가 자동 해결되지 않는다.

대개는 별도의 관리 객체에 역할을 분리하고 그 참조를 통해 호출하도록 설계한다. 자기 자신 주입이나 AopContext 같은 우회 방법은 결합과 설정 비용을 동반하므로 기본 해법으로 남용하지 않는다.

## 7. Java 17 예제: 외부 호출과 자기 호출 비교

독립 실습에는 `org.springframework:spring-context:6.2.7`과 전이 의존성이 필요하다. 프로그램 방식의 ProxyFactory로 프록시 경계를 직접 관찰한다. 이 예제는 @Aspect 자동 검색이나 @Transactional의 DB 동작까지 검증하는 코드는 아니다.

```java
import java.util.ArrayList;
import java.util.List;
import org.aopalliance.intercept.MethodInterceptor;
import org.springframework.aop.framework.ProxyFactory;
import org.springframework.aop.support.AopUtils;

public class SpringAopDemo {
    public interface JobService {
        String step();
        String run();
    }

    static final class JobServiceImpl implements JobService {
        @Override
        public String step() {
            return "step";
        }

        @Override
        public String run() {
            return "run:" + step();
        }
    }

    public static void main(String[] args) {
        List<String> intercepted = new ArrayList<>();
        JobServiceImpl target = new JobServiceImpl();
        ProxyFactory factory = new ProxyFactory();
        factory.setTarget(target);
        factory.setInterfaces(JobService.class);
        factory.addAdvice((MethodInterceptor) invocation -> {
            intercepted.add(invocation.getMethod().getName());
            return invocation.proceed();
        });

        JobService proxy = (JobService) factory.getProxy(JobService.class.getClassLoader());
        if (!AopUtils.isJdkDynamicProxy(proxy)) {
            throw new AssertionError("expected a JDK proxy");
        }
        if (!proxy.step().equals("step") || !proxy.run().equals("run:step")) {
            throw new AssertionError("target return values changed");
        }
        target.step();
        if (!intercepted.equals(List.of("step", "run"))) {
            throw new AssertionError("unexpected advice calls: " + intercepted);
        }
        System.out.println("SpringAopDemo OK: " + intercepted);
    }
}
```

예상 기록은 `[step, run]`이다. proxy.run 안의 step과 직접 target.step 호출은 추가 기록이 없다. final 대상 클래스라도 인터페이스를 통한 JDK 프록시 예제가 동작한다는 점도 확인할 수 있다.

## 8. Boot 프로젝트에서 @Aspect를 사용할 때

Boot의 의존성 관리가 적용된 프로젝트라면 보통 다음 starter를 사용한다.

```kotlin
dependencies {
    implementation("org.springframework.boot:spring-boot-starter-aop")
}
```

Aspect 클래스도 빈으로 등록되고 관련 AOP 구성이 활성화되어야 한다. @Aspect 자체가 컴포넌트 스캔 등록을 모두 대신하는 것은 아니다. Boot 자동 설정이 충족되면 별도 EnableAspectJAutoProxy가 필요하지 않을 수 있고, 순수 Spring 구성과는 다르게 본다.

pointcut은 필요한 패키지·타입·어노테이션 범위에 맞춘다. 프로젝트 전체를 무분별하게 가로채면 의도하지 않은 인프라 호출, 로그량과 추적 복잡성이 늘 수 있다. Aspect에 요청별 가변 데이터를 필드로 저장하지 말고 호출 지역 변수나 목적에 맞는 문맥을 사용한다.

## 9. 트랜잭션·캐시 기능과 연결하기

프록시 기반 트랜잭션이나 캐시 어노테이션도 호출 경계를 확인해야 한다. 같은 객체 내부의 자기 호출, 직접 new한 객체, 프록시가 아닌 참조 사용은 기대한 기능이 빠지는 원인이 될 수 있다.

예외를 변환하거나 재시도하는 Advice가 트랜잭션 Advice 바깥인지 안쪽인지에 따라 동작 의미도 달라질 수 있다. 서로 다른 Aspect의 순서는 명시적으로 관리하고 같은 Aspect 안의 동종 Advice 등 세부 순서가 선언 위치만으로 정해진다고 가정하지 않는다.

새 실행 스레드의 호출까지 기존 트랜잭션·문맥이 자동 이동한다고 생각하지 않는다. 비동기 경계와 프록시 경계는 각각 확인한다. 트랜잭션의 세부 정책은 인덱스의 `181 Spring Transaction`, `182 @Transactional`에서 별도 학습한다.

## 10. 동작하지 않을 때 확인할 순서

1. Aspect와 대상이 실제로 관리되는 빈인지 확인한다.
2. 자동 프록시 기능과 의존성·설정 조건을 확인한다.
3. pointcut이 그 메서드에 매칭되는지 확인한다.
4. 호출자가 갖고 있는 참조가 프록시인지 확인한다.
5. 자기 호출인지, final·private 등 프록시 방식의 제한인지 확인한다.
6. 예외·반환 처리와 Advice 순서가 의도와 같은지 확인한다.

이 과정은 실제 장애 경력이 아니라 코드 점검 기준이다. 문제를 재현할 때 외부 프록시 호출과 자기 호출을 나누면 경계를 설명하기 쉽다.

## 11. 비용과 사용 범위

프록시는 호출 간접 계층과 체인 처리 비용을 추가한다. 실제 병목은 Advice 안의 로그, 원격 호출이나 상태 저장일 수도 있다. 프록시 종류만 보고 항상 어느 방식이 더 빠르다고 단정하지 않는다.

작업 시간을 기록하는 Around라면 지역 변수에 시작 시각을 저장하고 예외 시에도 기록할지 결정한다. 출력에 민감정보를 넣거나 높은 카디널리티의 값을 무제한 지표 태그로 쓰지 않는다. 공통화 이점과 숨은 제어 흐름의 복잡성을 함께 본다.

## 실전 꼬리 질문

1. **Q1:** Spring AOP는 공통 기능을 어떻게 적용하나요?
2. **Q2:** JDK 프록시와 CGLIB는 어떤 차이가 있나요?
3. **Q3:** 같은 클래스 안에서 메서드를 호출하면 왜 적용되지 않을 수 있나요?
4. **Q4:** Around에서 proceed를 호출하지 않으면 어떻게 되나요?

검색 키워드: proxy, pointcut, advice, JDK dynamic proxy, CGLIB, self invocation

<details>
<summary>답변·판단 기준 펼치기</summary>

**A1.** 프록시를 통과한 메서드 실행에 선택한 Advice 체인을 연결한다. 대상 등록과 기능 활성화, 매칭 조건을 함께 봐야 한다.

**A2.** JDK 프록시는 인터페이스, CGLIB는 하위 클래스 기반이다. final·private 제약과 호출 타입을 구분하고 Framework 기본 선택과 Boot 자동 설정도 나누어 설명한다.

**A3.** target의 this를 통한 내부 호출이 프록시를 다시 통과하지 않기 때문이다. 역할 분리와 외부 관리 객체를 통한 호출을 우선 검토한다.

**A4.** 다음 체인과 대상 실행을 생략할 수 있다. 반환과 예외를 어떻게 전달할지 직접 책임지므로 의도하지 않은 생략과 중복 실행에 주의한다.

**흔한 오답:** AOP 어노테이션이 붙은 모든 호출은 객체 생성 방식과 상관없이 가로채집니다.

**30초 답변:** Spring AOP는 프록시를 통해 메서드 실행에 공통 처리를 연결합니다. 적용 대상을 정하는 Pointcut과 동작인 Advice를 구분하고, 프록시 방식의 제약과 자기 호출 우회를 확인해야 합니다.

</details>

## 면접 답변 압축

Spring AOP는 프록시를 통해 메서드 실행 앞뒤에 공통 관심사를 적용하는 방식입니다. Pointcut으로 적용할 메서드를 고르고 Advice로 수행할 동작을 정의합니다. 프록시는 JDK 인터페이스 기반 또는 CGLIB 클래스 기반으로 만들 수 있으며 Boot의 자동 설정까지 포함해 실제 방식을 확인해야 합니다. 대상 객체의 this로 실행하는 자기 호출은 프록시를 다시 통과하지 않아 추가 Advice가 적용되지 않을 수 있습니다. Around는 proceed와 예외·반환 처리를 직접 제어하므로 업무 호출의 생략이나 중복, 예외 변경에 주의합니다. 저는 어노테이션 유무보다 등록·매칭·호출 참조와 체인 순서를 확인해 실제 적용 범위를 설명하겠습니다.

## 학습 확인

- 예제의 proxy.step과 target.step이 다른 경로인 이유를 설명한다.
- run 안에서 호출한 step이 기록에 추가되지 않는 이유를 말한다.
- 예제가 JDK 프록시를 사용하므로 final 대상 클래스가 허용되는 이유를 설명한다.

## 연결 문서

- [[02-Spring/082-IoC|082 IoC]]
- [[02-Spring/083-Dependency-Injection|083 DI]]
- [[02-Spring/084-Bean-Lifecycle|084 Bean Lifecycle]]
- [[01-Java-Core/058-Thread-Pool|058 Thread Pool]]

## 참고 자료

- [Spring 6.2 Proxying Mechanisms](https://docs.spring.io/spring-framework/reference/6.2/core/aop/proxying.html): 프록시 방식과 자기 호출
- [AOP Concepts](https://docs.spring.io/spring-framework/reference/6.2/core/aop/introduction-defn.html): Aspect·Advice·Pointcut 용어
- [Declaring Advice](https://docs.spring.io/spring-framework/reference/6.2/core/aop/ataspectj/advice.html): Advice 종류와 순서
- [Spring Boot 3.5 AOP](https://docs.spring.io/spring-boot/3.5/reference/features/aop.html): 자동 설정과 기본 프록시 방식
