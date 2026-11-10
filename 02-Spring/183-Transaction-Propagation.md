# Propagation

> 전파는 호출된 작업이 기존 트랜잭션에 참여할지, 독립된 새 트랜잭션을 시작할지, 트랜잭션 없이 실행할지를 결정하는 정책이다. 메서드 호출 수와 실제 DB 커밋 단위는 같지 않을 수 있다.

## 1. 학습 범위

Java 17, Spring Framework 6.x의 동기식 JDBC 트랜잭션을 기준으로 한다. 논리적 경계는 정책이 적용된 각 작업의 범위이고 물리적 경계는 실제 DB commit/rollback 단위다. REQUIRED에서는 여러 논리적 경계가 하나의 물리적 트랜잭션을 공유할 수 있다.

선언적 전파는 프록시를 통과해야 하므로 [[02-Spring/182-Transactional|182 @Transactional]]과 연결한다. 아래 실습은 TransactionTemplate으로 경계를 명시한다.

## 2. 옵션별 의미

| 전파 | 기존 트랜잭션이 있으면 | 없으면 |
|---|---|---|
| REQUIRED | 기존 작업에 참여 | 새로 시작 |
| REQUIRES_NEW | 기존 작업을 보류하고 독립 작업 시작 | 새로 시작 |
| NESTED | 지원되는 경우 savepoint 기반 범위 | 보통 새로 시작 |
| SUPPORTS | 기존 작업에 참여 | 비트랜잭션 실행 |
| NOT_SUPPORTED | 기존 작업을 보류하고 비트랜잭션 실행 | 비트랜잭션 실행 |
| MANDATORY | 기존 작업에 참여 | 예외 |
| NEVER | 예외 | 비트랜잭션 실행 |

관리자와 자원의 지원이 전제다. 비트랜잭션 실행이 connection이나 자원 동기화를 전혀 사용하지 않는다는 뜻은 아니다.

## 3. REQUIRED와 rollback-only

기본 REQUIRED는 하나의 업무가 같은 커밋 결과를 가져야 할 때 일반적인 선택이다. 안쪽 경계가 공유 트랜잭션에 rollback-only를 표시했다면 바깥에서 예외를 잡아도 정상 커밋 가능한 상태로 돌아오지 않는다.

바깥에서 커밋을 시도하면 UnexpectedRollbackException이 발생할 수 있다. 단순히 예외가 발생했다는 사실보다 인프라가 그 예외를 보고 공유 상태에 롤백을 표시했는지가 중요하다. DB 실패로 트랜잭션 자체가 실패 상태가 된 경우도 고려한다.

## 4. REQUIRES_NEW와 NESTED

REQUIRES_NEW는 바깥 자원을 보류하고 별도 물리적 트랜잭션을 사용한다. 안쪽 커밋이 완료되면 바깥이 나중에 롤백해도 그 커밋은 함께 취소되지 않는다.

JDBC에서는 바깥 connection을 유지한 채 추가 connection이 필요할 수 있다. 여러 worker가 모두 바깥 connection을 잡고 안쪽 자원만 기다리면 풀 고갈이 생길 수 있다. 안쪽이 바깥이 잡은 행의 락을 요구하면 락 대기도 가능하다. 독립 커밋과 자원 간 무간섭은 다른 이야기다.

NESTED는 지원되는 JDBC 환경에서 같은 물리적 트랜잭션 안의 savepoint로 일부 변경을 되돌린다. 안쪽 정상 종료는 독립 커밋이 아니며 바깥이 실패하면 전체가 롤백될 수 있다. JPA 영속성 컨텍스트와 Java 객체 상태까지 savepoint로 복원되는 것은 아니다.

## 5. Java 17 실행 예제

의존성은 spring-jdbc 6.2.7, H2 2.3.232와 전이 의존성이다. 세 가지 전파의 최종 DB 결과를 비교하며 운영 connection pool의 고갈을 재현하는 코드는 아니다.

```java
import org.h2.jdbcx.JdbcDataSource;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.jdbc.support.JdbcTransactionManager;
import org.springframework.transaction.TransactionDefinition;
import org.springframework.transaction.UnexpectedRollbackException;
import org.springframework.transaction.support.TransactionTemplate;

public class PropagationDemo {
    static TransactionTemplate template(JdbcTransactionManager manager, int propagation) {
        TransactionTemplate tx = new TransactionTemplate(manager);
        tx.setPropagationBehavior(propagation);
        return tx;
    }

    static int rows(JdbcTemplate db) {
        return db.queryForObject("select count(*) from tx_log", Integer.class);
    }

    public static void main(String[] args) {
        JdbcDataSource source = new JdbcDataSource();
        source.setURL("jdbc:h2:mem:tx183;DB_CLOSE_DELAY=-1;LOCK_TIMEOUT=2000");
        JdbcTemplate db = new JdbcTemplate(source);
        db.execute("create table tx_log(id varchar(40) primary key)");
        JdbcTransactionManager manager = new JdbcTransactionManager(source);
        manager.setNestedTransactionAllowed(true);
        TransactionTemplate outer = new TransactionTemplate(manager);
        TransactionTemplate required = template(manager, TransactionDefinition.PROPAGATION_REQUIRED);
        TransactionTemplate requiresNew = template(manager, TransactionDefinition.PROPAGATION_REQUIRES_NEW);
        TransactionTemplate nested = template(manager, TransactionDefinition.PROPAGATION_NESTED);

        boolean unexpectedRollback = false;
        try {
            outer.executeWithoutResult(status -> {
                db.update("insert into tx_log values ('outer-required')");
                try {
                    required.executeWithoutResult(inner -> {
                        db.update("insert into tx_log values ('inner-required')");
                        throw new IllegalStateException("inner failure");
                    });
                } catch (IllegalStateException expected) { }
            });
        } catch (UnexpectedRollbackException expected) {
            unexpectedRollback = true;
        }
        if (!unexpectedRollback || rows(db) != 0) {
            throw new AssertionError("REQUIRED should roll back the shared transaction");
        }

        try {
            outer.executeWithoutResult(status -> {
                db.update("insert into tx_log values ('outer-new')");
                requiresNew.executeWithoutResult(inner ->
                        db.update("insert into tx_log values ('inner-new')"));
                throw new IllegalStateException("outer failure");
            });
        } catch (IllegalStateException expected) { }
        if (rows(db) != 1 || !db.queryForObject("select id from tx_log", String.class)
                .equals("inner-new")) {
            throw new AssertionError("independent commit should survive outer rollback");
        }
        db.update("delete from tx_log");

        outer.executeWithoutResult(status -> {
            db.update("insert into tx_log values ('outer-nested')");
            try {
                nested.executeWithoutResult(inner -> {
                    db.update("insert into tx_log values ('inner-nested')");
                    throw new IllegalStateException("nested failure");
                });
            } catch (IllegalStateException expected) { }
        });
        if (rows(db) != 1 || !db.queryForObject("select id from tx_log", String.class)
                .equals("outer-nested")) {
            throw new AssertionError("NESTED should roll back only to the savepoint");
        }
        System.out.println("PropagationDemo OK: REQUIRED=0, REQUIRES_NEW=inner, NESTED=outer");
    }
}
```

## 6. 정책과 호출 경로를 함께 보기

REQUIRED로 기존 작업에 참여하면 일반적으로 바깥의 격리·timeout·readOnly 특성을 따른다. 안쪽에 isolation을 다르게 선언했다고 새 경계가 생기지 않는다. 관리자의 기존 트랜잭션 검증 옵션을 사용하면 일부 불일치를 거부하도록 할 수 있다.

자기 호출이면 안쪽 어노테이션의 REQUIRES_NEW도 새로 적용되지 않을 수 있다. 위 예제는 직접 템플릿을 실행하므로 그 제약을 피해서 전파 자체를 관찰한다. 선언적 서비스에서는 별도 관리 객체를 통한 호출 등을 확인해야 한다.

## 7. 실무 선택과 비용

함께 성공해야 하는 변경에는 REQUIRED를 출발점으로 본다. 부분 실패를 되돌리고 계속해야 하면 NESTED의 지원과 데이터 일관성을 확인한다. 안쪽 결과를 독립 확정해야 하면 REQUIRES_NEW의 커밋 순서·추가 connection·락 비용을 검토한다.

UnexpectedRollbackException을 없애려고 무조건 REQUIRES_NEW로 바꾸면 업무의 원자성 의미가 달라진다. 오류 메시지 제거보다 최종적으로 어떤 변경이 남아야 하는지를 먼저 정한다. 독립 감사 기록도 안쪽 커밋 실패와 프로세스 종료까지 요구에 맞게 판단한다.

## 실전 꼬리 질문

1. **Q1:** REQUIRED와 REQUIRES_NEW는 무엇이 다른가요?
2. **Q2:** 안쪽 예외를 잡았는데도 커밋이 실패할 수 있나요?
3. **Q3:** NESTED와 REQUIRES_NEW는 같은 기능인가요?
4. **Q4:** REQUIRES_NEW가 늘면 connection pool에는 어떤 영향이 있나요?

검색 키워드: logical/physical transaction, rollback-only, savepoint, resource suspension

<details>
<summary>답변·판단 기준 펼치기</summary>

**A1.** REQUIRED는 기존 물리적 트랜잭션을 공유하고 REQUIRES_NEW는 보류 후 독립 작업을 한다. 바깥 롤백이 안쪽 결과를 취소하는지도 다르다.

**A2.** 이미 공유 작업이 rollback-only가 되었다면 예외를 잡아도 정상 커밋을 기대할 수 없다.

**A3.** NESTED는 보통 같은 물리적 작업 안의 savepoint다. 독립 커밋이 아니고 자원 지원을 확인한다.

**A4.** 바깥 connection을 유지하며 추가 connection을 요구할 수 있어 고갈과 대기를 고려한다.

**흔한 오답:** 안쪽 예외를 catch하면 바깥은 언제나 정상 커밋됩니다.

**30초 답변:** 전파는 기존 트랜잭션을 공유할지 독립시킬지 정합니다. REQUIRED의 rollback-only, REQUIRES_NEW의 독립 커밋과 추가 자원, NESTED의 savepoint를 나눠 설명해야 최종 결과를 예측할 수 있습니다.

</details>

## 면접 답변 압축

전파는 호출된 작업이 기존 트랜잭션에 어떻게 참여할지 정하는 정책입니다. REQUIRED는 물리적 트랜잭션을 공유하므로 안쪽에서 rollback-only가 설정되면 예외를 잡아도 바깥 커밋이 실패할 수 있습니다. REQUIRES_NEW는 바깥을 보류하고 독립 작업을 수행해 안쪽 커밋이 바깥 롤백과 분리됩니다. NESTED는 지원되는 JDBC 환경에서 savepoint로 일부 변경을 되돌리며 독립 커밋은 아닙니다. REQUIRES_NEW는 추가 connection과 락 대기를 만들 수 있어 자원 예산도 확인해야 합니다. 저는 남아야 할 업무 결과와 실제 경계가 적용되는 호출 경로를 먼저 보겠습니다.

## 학습 확인

- 예제의 세 경우에 남는 행을 실행 전에 예상한다.
- NESTED 바깥에서도 예외가 발생하면 결과가 어떻게 달라지는지 설명한다.
- 같은 클래스 내부 호출과 별도 빈 호출에서 전파 선언의 적용 여부를 구분한다.

## 연결 문서

- [[02-Spring/181-Spring-Transaction|181 Spring Transaction]]
- [[02-Spring/182-Transactional|182 @Transactional]]
- [[03-Database/184-Isolation-Level|184 Isolation Level]]
- [[02-Spring/185-Read-Only-Transaction|185 Read Only Transaction]]

## 참고 자료

- [Spring 6.2 Transaction Propagation](https://docs.spring.io/spring-framework/reference/6.2/data-access/transaction/declarative/tx-propagation.html)
- [DataSourceTransactionManager](https://docs.spring.io/spring-framework/docs/6.2.7/javadoc-api/org/springframework/jdbc/datasource/DataSourceTransactionManager.html)
- [TransactionDefinition](https://docs.spring.io/spring-framework/docs/6.2.7/javadoc-api/org/springframework/transaction/TransactionDefinition.html)
