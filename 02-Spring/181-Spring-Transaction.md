# Spring Transaction

> Spring 트랜잭션은 여러 데이터 접근 작업을 하나의 성공·실패 경계로 묶도록 트랜잭션 관리자와 실행 경계를 제공하는 추상화다. 실제 커밋·롤백과 동시성 규칙은 DB 및 자원 관리자의 기능과 협력해서 구현된다.

## 1. 먼저 설명할 것

“중간에 실패하면 앞선 변경도 되돌린다”를 출발점으로 삼는다. 어떤 작업이 같은 트랜잭션에 참여하는지, 누가 시작과 종료를 담당하는지까지 구분한다.

Java 17, Spring Framework 6.x, Boot 3.x의 일반적인 동기식 JDBC 흐름을 기준으로 한다. ReactiveTransactionManager와 리액티브 컨텍스트 전파는 이 장의 실행 모델과 다르다.

## 2. 트랜잭션이 필요한 이유

하나의 업무가 여러 SQL로 이루어지면 각 SQL 성공만으로 업무 전체의 성공을 판단할 수 없다. 예를 들어 한 계좌 차감 후 상대 계좌 증가에 실패하면 두 변경의 성공·실패를 함께 관리해야 한다.

| ACID | 의미 | 혼동하지 않을 점 |
|---|---|---|
| Atomicity | 업무 변경을 함께 성공·취소 | 외부 HTTP 효과까지 자동 취소하지 않음 |
| Consistency | 제약과 올바른 업무 처리가 상태의 규칙을 유지 | 어노테이션이 모든 업무 규칙을 대신 작성하지 않음 |
| Isolation | 동시에 실행되는 작업의 관찰·간섭 규칙 | 트랜잭션을 붙였다고 모든 경쟁 조건이 사라지지 않음 |
| Durability | 성공한 커밋의 지속성 | 실제 DB·저장장치·복제 설정에 따른 보장 확인 |

트랜잭션과 JVM 락의 범위는 다르다. synchronized는 같은 모니터를 사용하는 실행을 보호하지만 DB의 원자적 커밋을 제공하지 않는다. 반대로 DB 트랜잭션이 서비스의 모든 Java 필드 변경까지 되돌리지는 않는다.

## 3. Spring의 주요 구성 요소

| 구성 요소 | 책임 |
|---|---|
| PlatformTransactionManager | 동기식 트랜잭션 시작·참여, 커밋·롤백 계약 |
| TransactionDefinition | 전파·격리·timeout·readOnly 등의 정의 |
| TransactionStatus | 현재 작업의 상태와 rollback-only 등 제어 |
| TransactionTemplate | 콜백 범위의 명시적인 트랜잭션 실행 |
| 선언적 트랜잭션 인프라 | 프록시 등으로 메서드 호출을 트랜잭션 경계와 연결 |

JDBC에는 DataSourceTransactionManager나 그 하위 구현인 JdbcTransactionManager를 사용할 수 있다. JPA에는 JpaTransactionManager 등 자원에 맞는 관리자를 선택한다. 여러 관리자가 있다고 모두 같은 DB 트랜잭션을 공유하는 것은 아니다.

## 4. 실행 흐름과 같은 자원 참여

```text
업무 경계 진입
  -> 관리자가 새 트랜잭션을 시작하거나 기존 트랜잭션 참여
  -> 같은 자원 규약을 따르는 데이터 접근
  -> 정상 종료 시 커밋 시도 / 실패·rollback-only에 따라 롤백
  -> 자원 정리와 원래 상태 복원
```

일반적인 JDBC 트랜잭션에서는 connection 등 자원이 현재 실행 스레드에 연결되어 사용된다. JdbcTemplate은 Spring의 자원 접근 규약을 통해 참여한다. 업무 코드가 무작정 별도 connection을 열면 같은 경계에 참여하지 않을 수 있다.

스레드가 바뀌는 @Async나 직접 만든 executor에 기존 트랜잭션이 자동 이동하지 않는다. 또 다른 DataSource, 원격 서비스와 파일 쓰기가 동일한 로컬 커밋에 자동 포함되는 것도 아니다.

## 5. 선언적 방식과 프로그램 방식

@Transactional은 메서드의 정책을 선언하고 인프라가 처리하도록 한다. 일반적인 프록시 방식에서는 관리 객체의 외부 호출 경계를 확인해야 한다.

TransactionTemplate은 코드에서 원하는 범위를 명시한다. 메서드 일부만 짧게 묶거나 반복 처리의 경계를 분명히 할 때 유용하지만 업무 코드가 Spring API에 결합된다.

두 방식 중 하나가 항상 우월한 것은 아니다. 트랜잭션 경계가 읽기 쉬운지와 일관성·자원 수명을 기준으로 판단한다. 어노테이션의 상세한 적용 조건과 예외 규칙은 [[02-Spring/182-Transactional|182 @Transactional]]에서 다룬다.

## 6. Java 17 실행 예제: 실패 후 롤백과 정상 커밋

독립 실습 의존성은 다음과 같다. Boot 프로젝트에서는 사용 중인 Boot 의존성 관리를 따르고 아래 버전을 무조건 덮어쓰지 않는다.

```kotlin
dependencies {
    implementation("org.springframework:spring-jdbc:6.2.7")
    implementation("com.h2database:h2:2.3.232")
}
```

```java
import org.h2.jdbcx.JdbcDataSource;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.jdbc.support.JdbcTransactionManager;
import org.springframework.transaction.support.TransactionTemplate;

public class SpringTransactionDemo {
    static int balance(JdbcTemplate db, int id) {
        return db.queryForObject("select balance from account where id = ?",
                Integer.class, id);
    }

    public static void main(String[] args) {
        JdbcDataSource source = new JdbcDataSource();
        source.setURL("jdbc:h2:mem:tx181;DB_CLOSE_DELAY=-1");
        JdbcTemplate db = new JdbcTemplate(source);
        db.execute("create table account(id int primary key, balance int not null)");
        db.update("insert into account values (1, 100), (2, 0)");
        TransactionTemplate tx = new TransactionTemplate(new JdbcTransactionManager(source));

        boolean failed = false;
        try {
            tx.executeWithoutResult(status -> {
                db.update("update account set balance = balance - 25 where id = 1");
                throw new IllegalStateException("failure before the second update");
            });
        } catch (IllegalStateException expected) {
            failed = true;
        }
        if (!failed || balance(db, 1) != 100 || balance(db, 2) != 0) {
            throw new AssertionError("rollback did not restore database changes");
        }

        tx.executeWithoutResult(status -> {
            db.update("update account set balance = balance - 25 where id = 1");
            db.update("update account set balance = balance + 25 where id = 2");
        });
        if (balance(db, 1) != 75 || balance(db, 2) != 25) {
            throw new AssertionError("commit failed");
        }
        System.out.println("SpringTransactionDemo OK: rollback=100/0, commit=75/25");
    }
}
```

JDBC 변경의 롤백과 커밋을 확인하는 최소 실험이다. 실제 송금 API의 잔액 조건, 중복 요청, 동시 갱신과 감사 정책까지 구현한 예제는 아니다. DDL은 트랜잭션 실험 전에 실행하며 DDL의 커밋 규칙도 DB마다 다를 수 있다.

## 7. 업무 경계를 어디에 둘 것인가

서비스의 한 업무가 일관되게 끝나야 하는 범위를 정한다. 저장소 메서드마다 독립적으로 트랜잭션을 열면 그 호출들을 묶은 업무가 부분 성공할 수 있다. 반대로 큰 배치 전체나 오래 걸리는 외부 I/O까지 한 경계에 넣으면 connection·락을 오래 보유할 수 있다.

관계가 있는 DB 변경은 함께 묶되, 외부 호출을 옮길 때는 그 사이 데이터 변경과 실패 후 보상 문제를 다시 판단한다. 트랜잭션 밖으로 옮기기만 하면 정확성까지 유지되는 것은 아니다.

DB 저장 후 이벤트 발행이 꼭 필요한 업무라면 after-commit 콜백의 실패·프로세스 종료 가능성도 고려한다. 신뢰성 요구에 따라 outbox 등 별도 설계를 검토하며 로컬 커밋과 메시지 전송을 같은 원자 동작이라고 설명하지 않는다.

## 8. 자주 하는 오해

- 커밋 이후 응답 전송이 실패할 수도 있다. 클라이언트의 재시도와 멱등성은 별도로 설계한다.
- 예외를 잡아 정상 반환하면 인프라가 실패를 모를 수 있다. 이미 rollback-only가 된 경우와도 구분한다.
- DB 트랜잭션 timeout이 모든 원격 호출을 강제로 중단하는 것은 아니다.
- readOnly는 모든 DB에서 쓰기를 완전히 금지하는 보편적 보장이 아니다. 관리자와 드라이버·ORM에 따른 의미를 확인한다.
- JPA의 flush와 DB commit은 같은 사건이 아니다. SQL이 실행되어도 이후 롤백될 수 있다.

## 9. 실무 점검

트랜잭션을 이해하기 위해 먼저 사용한 관리자와 DataSource, 실제 프록시 참조와 실행 스레드를 확인한다. connection 대기·락 대기·업무 실행 시간을 나누어 보고 긴 경계가 있는지 살핀다.

트랜잭션 안에서 재시도할지 밖에서 새 트랜잭션으로 재시도할지도 오류 성격에 따라 다르다. 실패로 더 이상 사용할 수 없는 트랜잭션 안에서 반복해도 해결되지 않을 수 있다. 실행한 SQL만 보지 말고 최종 커밋·롤백 결과를 확인한다.

## 실전 꼬리 질문

1. **Q1:** 여러 SQL을 하나의 트랜잭션으로 묶는 이유는 무엇인가요?
2. **Q2:** Spring과 DB는 각각 어떤 역할을 하나요?
3. **Q3:** 외부 API 호출도 DB와 함께 자동 롤백되나요?
4. **Q4:** 트랜잭션이 길어지면 어떤 비용이 생기나요?

검색 키워드: PlatformTransactionManager, TransactionTemplate, 자원 참여, transaction boundary

<details>
<summary>답변·판단 기준 펼치기</summary>

**A1.** 하나의 업무로 성공해야 하는 DB 변경의 부분 성공을 막기 위해 묶는다. 동시에 실행될 때의 관찰 규칙과 업무 제약은 별도로 맞춘다.

**A2.** Spring은 경계와 정책·자원 관리를 추상화하고 DB는 실제 커밋·롤백과 동시성 보장을 수행한다.

**A3.** 아니다. 로컬 DB 트랜잭션의 범위를 넘는 효과에는 멱등성·보상·메시지 신뢰성 등 추가 설계가 필요하다.

**A4.** connection·락 보유와 대기, MVCC 버전 유지 등의 비용이 증가할 수 있다. 실제 자원 사용과 DB 동작을 확인한다.

**흔한 오답:** 트랜잭션으로 감싸면 Java 객체 변경과 원격 호출까지 모두 원상복구됩니다.

**30초 답변:** 트랜잭션은 함께 성공해야 하는 DB 변경을 하나의 경계로 묶습니다. Spring은 그 경계와 자원 관리를 제공하지만 원격 호출까지 포함하는 만능 롤백 기능은 아니므로 실제 참여 자원과 수명을 확인해야 합니다.

</details>

## 면접 답변 압축

Spring 트랜잭션은 여러 데이터 접근 작업의 시작·참여와 커밋·롤백을 일관되게 관리하는 추상화입니다. PlatformTransactionManager가 자원별 처리를 담당하고 선언적 어노테이션이나 TransactionTemplate으로 업무 경계를 표현합니다. 실제 데이터의 원자성·격리·지속성은 DB와 자원 관리자의 보장에 의존합니다. 같은 경계에 참여하는 DataSource와 실행 스레드를 확인해야 하며 별도 스레드나 외부 API 효과가 자동 포함되지는 않습니다. 경계가 너무 짧으면 업무가 부분 성공할 수 있고 너무 길면 connection·락 대기를 키울 수 있습니다. 저는 함께 성공해야 하는 변경을 먼저 정하고 실패·재시도와 외부 효과까지 구분해 설계하겠습니다.

## 연결 문서

- [[02-Spring/091-Spring-AOP|091 Spring AOP]]
- [[02-Spring/182-Transactional|182 @Transactional]]
- [[02-Spring/183-Transaction-Propagation|183 Propagation]]
- [[03-Database/184-Isolation-Level|184 Isolation Level]]

## 학습 확인

- 예제의 첫 작업과 둘째 작업이 남기는 잔액을 실행 전에 예상한다.
- 메모리 리스트에 추가한 원소가 같은 롤백으로 사라질지도 설명한다.
- 현재 업무의 DataSource·트랜잭션 관리자와 실제 업무 경계를 찾아본다.

## 참고 자료

- [Spring 6.2 트랜잭션 추상화](https://docs.spring.io/spring-framework/reference/6.2/data-access/transaction/strategies.html)
- [프로그램 방식의 트랜잭션](https://docs.spring.io/spring-framework/reference/6.2/data-access/transaction/programmatic.html)
- [트랜잭션과 데이터 접근 자원](https://docs.spring.io/spring-framework/reference/6.2/data-access/transaction/tx-resource-synchronization.html)
