# @Transactional

> @Transactional은 메서드나 클래스에 트랜잭션 정책을 선언하는 어노테이션이다. 일반적인 Spring 프록시 모드에서는 외부 호출을 가로챈 트랜잭션 인프라가 그 정책을 읽고 실제 관리자를 통해 시작·참여·종료를 처리한다.

## 1. 먼저 답할 질문

어노테이션 자체가 DB connection을 만들거나 모든 호출을 감시하는 것은 아니다. 어떤 참조를 통해 호출했는지와 예외가 어디까지 전달되는지를 먼저 확인한다.

기준은 Java 17, Spring Framework 6.x와 Boot 3.x의 동기식 프록시 기반 트랜잭션이다. 기본 개념은 [[02-Spring/181-Spring-Transaction|181 Spring Transaction]], 호출 원리는 [[02-Spring/091-Spring-AOP|091 Spring AOP]]에서 이어진다.

## 2. 호출이 처리되는 흐름

```text
호출자 -> 트랜잭션 프록시
       -> 메서드·대상 타입의 트랜잭션 설정 확인
       -> 관리자에 시작/참여 요청
       -> 업무 메서드 실행
       -> 정상/예외/rollback-only를 고려해 커밋 또는 롤백
       -> 호출자에게 결과·예외 전달
```

어노테이션 처리 기능, 적절한 관리자와 관리 대상이 필요하다. 순수 Spring에서는 EnableTransactionManagement 등으로 인프라를 구성할 수 있고 Boot는 조건이 충족되면 자동 구성한다. 어떤 DataSource와 관리자가 선택되는지도 확인한다.

## 3. 주요 속성

| 속성 | 의미 | 주의 |
|---|---|---|
| propagation | 기존 트랜잭션에 참여할 방식 | 기본 REQUIRED, 자기 호출에서는 새 선언이 적용되지 않을 수 있음 |
| isolation | 새 트랜잭션의 격리 수준 | DEFAULT는 실제 자원 설정을 따름 |
| rollbackFor / noRollbackFor | 예외별 롤백 정책 | 가장 구체적으로 매칭되는 규칙과 실제 설정 확인 |
| readOnly | 읽기 의도와 최적화 힌트 등 | 모든 DB에서 쓰기 금지 보장은 아님 |
| timeout | 지원 자원의 트랜잭션 시간 제한 | 모든 Java·HTTP 작업을 강제 중단하는 기능은 아님 |
| transactionManager | 사용할 관리자 선택 | 여러 관리자를 하나의 원자적 커밋으로 합치지 않음 |

기존 트랜잭션에 참여하면 내부 메서드의 isolation·timeout 등을 독립된 새 트랜잭션 속성처럼 적용할 수 없다. 구체적인 참여 규칙은 [[02-Spring/183-Transaction-Propagation|183 Propagation]]에서 설명한다.

## 4. 기본 롤백 규칙

별도 변경이 없는 기본 설정에서는 RuntimeException과 Error에 롤백하고 checked exception은 자동 롤백 대상으로 삼지 않는다. checked exception이 호출자에게 전달되어도 트랜잭션은 커밋을 시도할 수 있다.

업무상 checked exception에도 롤백이 필요하면 구체적인 rollbackFor 등으로 의도를 선언한다. Spring 6.2에는 기본 롤백 정책을 바꾸는 옵션도 있으므로 팀의 실제 설정까지 확인한다. “어떤 예외든 무조건 롤백”으로 일반화하지 않는다.

예외를 메서드 안에서 잡아 정상 반환하면 프록시는 그 예외를 보지 못할 수 있다. 반대로 이미 참여한 내부 경계나 DB 실패로 rollback-only가 된 경우에는 잡았다고 커밋 가능한 상태로 돌아오지 않는다. 최종 결과는 예외 처리 위치와 트랜잭션 상태를 함께 봐야 한다.

## 5. Java 17 실행 예제: 네 가지 호출 비교

필요한 독립 실습 의존성은 spring-context·spring-jdbc 6.2.7과 H2 2.3.232다. 실제 메모리 DB의 남은 행 수로 기본 runtime 롤백, checked 기본 커밋, 명시한 checked 롤백과 자기 호출을 비교한다.

```java
import java.io.IOException;
import javax.sql.DataSource;
import org.h2.jdbcx.JdbcDataSource;
import org.springframework.context.annotation.*;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.jdbc.support.JdbcTransactionManager;
import org.springframework.transaction.PlatformTransactionManager;
import org.springframework.transaction.annotation.*;

public class TransactionalDemo {
    public interface LogService {
        void runtimeFailure();
        void checkedFailure() throws IOException;
        void checkedRollback() throws IOException;
        void selfCall();
    }

    public static class LogServiceImpl implements LogService {
        private final JdbcTemplate db;

        LogServiceImpl(JdbcTemplate db) {
            this.db = db;
        }

        @Transactional
        public void runtimeFailure() {
            db.update("insert into tx_log(note) values ('runtime')");
            throw new IllegalStateException("runtime failure");
        }

        @Transactional
        public void checkedFailure() throws IOException {
            db.update("insert into tx_log(note) values ('checked')");
            throw new IOException("checked failure");
        }

        @Transactional(rollbackFor = IOException.class)
        public void checkedRollback() throws IOException {
            db.update("insert into tx_log(note) values ('checked-rollback')");
            throw new IOException("checked rollback");
        }

        public void selfCall() {
            runtimeFailure();
        }
    }

    @Configuration(proxyBeanMethods = false)
    @EnableTransactionManagement
    static class Config {
        @Bean
        DataSource dataSource() {
            JdbcDataSource source = new JdbcDataSource();
            source.setURL("jdbc:h2:mem:tx182;DB_CLOSE_DELAY=-1");
            return source;
        }

        @Bean
        JdbcTemplate jdbcTemplate(DataSource source) {
            return new JdbcTemplate(source);
        }

        @Bean
        PlatformTransactionManager transactionManager(DataSource source) {
            return new JdbcTransactionManager(source);
        }

        @Bean
        LogService logService(JdbcTemplate db) {
            return new LogServiceImpl(db);
        }
    }

    static void expectRows(JdbcTemplate db, int expected) {
        int actual = db.queryForObject("select count(*) from tx_log", Integer.class);
        if (actual != expected) {
            throw new AssertionError("expected rows=" + expected + ", actual=" + actual);
        }
        db.update("delete from tx_log");
    }

    public static void main(String[] args) {
        try (var context = new AnnotationConfigApplicationContext(Config.class)) {
            JdbcTemplate db = context.getBean(JdbcTemplate.class);
            db.execute("create table tx_log(note varchar(80))");
            LogService service = context.getBean(LogService.class);
            try { service.runtimeFailure(); } catch (IllegalStateException expected) { }
            expectRows(db, 0);
            try { service.checkedFailure(); } catch (IOException expected) { }
            expectRows(db, 1);
            try { service.checkedRollback(); } catch (IOException expected) { }
            expectRows(db, 0);
            try { service.selfCall(); } catch (IllegalStateException expected) { }
            expectRows(db, 1);
            System.out.println("TransactionalDemo OK: remaining rows=0/1/0/1");
        }
    }
}
```

메서드 내부에서 예외를 삼키는 예제가 아니다. main이 프록시 호출 후 예외를 받아 결과를 확인한다. 마지막 selfCall은 외부 트랜잭션이 없는 상태에서 자기 호출하여 insert가 auto-commit으로 남는다. 이미 외부 트랜잭션이 있었다면 그 트랜잭션 참여 여부와 결과는 달라진다.

## 6. 자기 호출·가시성과 직접 생성

같은 객체의 this를 통한 호출은 프록시로 다시 들어가지 않아 내부 메서드의 새 트랜잭션 선언이 적용되지 않을 수 있다. 일반적으로는 역할을 별도 빈으로 분리해 외부 참조를 통해 호출하거나 명시적 TransactionTemplate을 검토한다.

메서드 적용 범위는 프록시 방식과 설정을 본다. JDK 프록시는 인터페이스 호출을 기준으로 하며 Spring 6의 클래스 기반 프록시는 일부 protected·package-visible 메서드도 지원할 수 있다. 따라서 “public만 항상 가능”과 “private도 어노테이션만 붙이면 가능”이라는 두 단정을 피한다. 클래스 기반 프록시의 final·private 제약도 구분한다.

직접 new한 객체에 어노테이션이 있다고 자동으로 프록시가 생기지는 않는다. 초기화 콜백에서 자기 메서드를 호출할 때도 일반 외부 호출과 같은 효과를 기대하지 않는다.

## 7. readOnly·timeout을 과장하지 않기

readOnly는 자원과 구현에 따라 connection 힌트나 ORM 최적화 등에 영향을 줄 수 있다. 데이터 변경을 완전히 금지하는 정책이 필요하면 DB 권한·라우팅·검증 등 실제 보장도 설계한다.

timeout은 관리자와 데이터 접근 경로가 지원하는 방식으로 작동한다. Future 대기 timeout, JDBC 쿼리 timeout과 HTTP timeout을 같은 것으로 보지 않는다. 타임아웃 이후 작업과 응답·재시도 정책도 확인한다.

## 8. 실무에서 확인할 순서

관리 객체와 프록시 참조 → 호출 경로 → 선택된 관리자와 DataSource → 실제 전파·롤백 규칙 → 예외 처리 위치 → DB의 최종 결과 순으로 본다.

테스트 자체가 트랜잭션으로 감싸져 자동 롤백되면 실제 서비스의 커밋 경계 문제를 가릴 수 있다. 적용 여부를 확인할 테스트와 실제 커밋 후 상태를 보는 테스트의 목적을 구분한다. SQL 로그에 insert가 보인다고 커밋되었다고 단정하지 않는다.

## 실전 꼬리 질문

1. **Q1:** @Transactional은 어떻게 트랜잭션을 적용하나요?
2. **Q2:** checked exception이 발생해도 자동 롤백되나요?
3. **Q3:** 예외를 catch하면 무조건 커밋할 수 있나요?
4. **Q4:** 같은 클래스 내부에서 호출하면 왜 적용되지 않을 수 있나요?

검색 키워드: TransactionInterceptor, rollback rules, rollback-only, self invocation

<details>
<summary>답변·판단 기준 펼치기</summary>

**A1.** 일반적인 프록시 모드에서 호출 경계를 가로채 정책을 읽고 트랜잭션 관리자를 사용한다. 등록과 인프라·실제 참조가 필요하다.

**A2.** 별도 변경이 없는 기본 규칙에서는 아니다. 업무 정책에 맞는 rollbackFor와 팀의 기본 롤백 설정을 확인한다.

**A3.** 프록시가 실패를 못 볼 수 있지만 이미 rollback-only가 된 경우에는 정상 커밋을 기대하면 안 된다.

**A4.** target의 this 호출이 프록시를 다시 통과하지 않아 내부 선언을 새 경계로 처리하지 않기 때문이다. 외부 트랜잭션이 있는 경우와 없는 경우도 구분한다.

**흔한 오답:** 어노테이션만 붙이면 모든 예외·자기 호출·새 스레드에 동일한 롤백이 적용됩니다.

**30초 답변:** @Transactional은 선언한 정책을 프록시와 관리자가 실제 경계로 적용하는 기능입니다. 호출 경로, 기본 예외 규칙과 rollback-only 상태를 나눠 봐야 기대한 커밋·롤백 결과를 설명할 수 있습니다.

</details>

## 면접 답변 압축

@Transactional은 트랜잭션의 전파·격리·롤백 같은 정책을 메서드나 클래스에 선언하는 어노테이션입니다. 일반적인 Spring 프록시 모드에서는 외부 호출을 가로채 관리자를 통해 실제 트랜잭션을 시작하거나 기존 작업에 참여합니다. 기본 규칙은 RuntimeException과 Error를 롤백 대상으로 보고 checked exception은 별도 설정을 확인해야 합니다. 예외를 잡았더라도 이미 rollback-only 상태라면 커밋할 수 없고, 자기 호출에서는 내부 메서드의 선언이 새로 적용되지 않을 수 있습니다. readOnly와 timeout도 모든 자원에 대한 강제 보장으로 과장하지 않습니다. 저는 프록시·호출 경로·관리자와 최종 DB 결과를 연결해 적용 여부를 확인하겠습니다.

## 연결 문서

- [[02-Spring/181-Spring-Transaction|181 Spring Transaction]]
- [[02-Spring/183-Transaction-Propagation|183 Propagation]]
- [[03-Database/184-Isolation-Level|184 Isolation Level]]
- [[02-Spring/091-Spring-AOP|091 Spring AOP]]

## 학습 확인

- 예제에서 checkedRollback의 rollbackFor를 제거했을 때 남을 행 수를 예상한다.
- catch가 main에 있는 경우와 서비스 내부에 있는 경우를 구분한다.
- 자기 호출 바깥에 이미 트랜잭션이 있으면 마지막 결과가 왜 달라지는지 설명한다.

## 참고 자료

- [Spring 6.2 Using @Transactional](https://docs.spring.io/spring-framework/reference/6.2/data-access/transaction/declarative/annotations.html)
- [롤백 규칙](https://docs.spring.io/spring-framework/reference/6.2/data-access/transaction/declarative/rolling-back.html)
- [프록시 동작](https://docs.spring.io/spring-framework/reference/6.2/core/aop/proxying.html)
