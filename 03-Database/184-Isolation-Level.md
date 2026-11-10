# Isolation Level

> 격리 수준은 동시에 실행되는 트랜잭션이 서로의 변경을 어떻게 관찰하고 간섭할 수 있는지 정하는 규칙이다. 전파가 같은 작업에 참여하는 방법이라면 격리는 동시에 진행되는 작업 사이의 데이터 관찰 규칙이다.

## 1. 학습 기준

Java 17/JDBC와 관계형 DB를 기준으로 설명한다. 같은 격리 수준 이름이라도 DB의 MVCC·락 구현과 읽기 종류에 따라 보장이 더 강하거나 동작이 다를 수 있다. 아래 실험은 H2 2.3.232이며 PostgreSQL·MySQL의 실제 동작을 검증한 결과는 아니다.

Spring API 사용법보다 DB 규칙이 주제의 중심이므로 Database 볼륨에 둔다. [[02-Spring/183-Transaction-Propagation|183 Propagation]]과는 구분해서 읽는다.

## 2. 어떤 현상을 구분하는가

| 현상 | 의미 |
|---|---|
| Dirty Read | 다른 작업이 아직 커밋하지 않은 변경을 읽음 |
| Non-repeatable Read | 같은 행을 다시 읽었는데 다른 작업의 커밋으로 값이 바뀜 |
| Phantom Read | 같은 조건을 다시 조회했는데 다른 작업의 커밋으로 결과 행 집합이 달라짐 |
| Serialization Anomaly | 커밋된 전체 결과가 어떤 직렬 실행 순서로도 설명되지 않음 |

값을 두 번 읽는 것과 조건에 맞는 행 집합을 두 번 읽는 것을 구분한다. “중간에 다른 트랜잭션이 있었다”는 사실만으로 모든 현상을 같은 이름으로 부르지 않는다.

## 3. 표준 수준을 읽는 방법

| 수준 | Dirty Read | Non-repeatable Read | Phantom Read | 직렬 실행과 같은 결과 |
|---|---|---|---|---|
| READ UNCOMMITTED | 허용 가능 | 허용 가능 | 허용 가능 | 보장 안 함 |
| READ COMMITTED | 방지 | 허용 가능 | 허용 가능 | 보장 안 함 |
| REPEATABLE READ | 방지 | 방지 | 표준상 허용 가능 | 보장 안 함 |
| SERIALIZABLE | 방지 | 방지 | 방지 | 성공적으로 커밋한 결과에 보장 |

허용 가능은 반드시 발생한다는 뜻이 아니다. DB가 표준에서 요구하는 것보다 더 강한 동작을 제공할 수 있다. 예를 들어 PostgreSQL 17의 READ UNCOMMITTED는 READ COMMITTED처럼 동작하고 REPEATABLE READ도 phantom을 방지하지만 직렬화 이상까지 모두 막지는 않는다.

## 4. READ COMMITTED와 REPEATABLE READ

대표적인 MVCC 구현에서 READ COMMITTED의 일반 조회는 문장마다 새로운 커밋 상태를 볼 수 있다. 한 트랜잭션 안에서도 두 SELECT 사이에 다른 커밋이 있으면 값이 달라질 수 있다.

REPEATABLE READ는 더 안정적인 관찰을 제공하지만 정확한 snapshot 생성 시점과 locking read·자신의 쓰기 처리까지 DB별로 확인한다. “트랜잭션이 시작될 때 무조건 모든 테이블을 복사한다”는 설명은 적절하지 않다.

MySQL 8.4 InnoDB의 기본 수준은 REPEATABLE READ, PostgreSQL 17의 기본 수준은 READ COMMITTED다. 실제 애플리케이션은 DB·세션·connection pool의 설정을 확인한다. MVCC를 사용한다고 쓰기 락이 사라지는 것도 아니다.

## 5. Java 17 실행 예제: 두 connection의 조회 비교

의존성은 H2 2.3.232다. 두 connection에서 트랜잭션 수명을 겹치게 두고 A의 두 조회 사이에 B가 변경을 커밋한다. 순서를 직접 제어하므로 sleep이나 스케줄링 운에 의존하지 않는다.

```java
import java.sql.Connection;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import org.h2.jdbcx.JdbcDataSource;

public class IsolationDemo {
    static int readBalance(Connection connection) throws SQLException {
        try (Statement sql = connection.createStatement();
             ResultSet row = sql.executeQuery("select balance from account where id = 1")) {
            if (!row.next()) {
                throw new AssertionError("account is missing");
            }
            return row.getInt(1);
        }
    }

    static int observe(int isolation, String database) throws SQLException {
        JdbcDataSource source = new JdbcDataSource();
        source.setURL("jdbc:h2:mem:" + database + ";DB_CLOSE_DELAY=-1;LOCK_TIMEOUT=2000");
        try (Connection setup = source.getConnection(); Statement sql = setup.createStatement()) {
            sql.execute("create table account(id int primary key, balance int)");
            sql.executeUpdate("insert into account values (1, 100)");
        }
        try (Connection a = source.getConnection(); Connection b = source.getConnection()) {
            a.setTransactionIsolation(isolation);
            a.setAutoCommit(false);
            b.setAutoCommit(false);
            if (readBalance(a) != 100) {
                throw new AssertionError("unexpected initial balance");
            }
            try (Statement sql = b.createStatement()) {
                sql.executeUpdate("update account set balance = 200 where id = 1");
            }
            b.commit();
            int afterOtherCommit = readBalance(a);
            a.rollback();
            return afterOtherCommit;
        }
    }

    public static void main(String[] args) throws Exception {
        int readCommitted = observe(Connection.TRANSACTION_READ_COMMITTED, "iso184rc");
        int repeatableRead = observe(Connection.TRANSACTION_REPEATABLE_READ, "iso184rr");
        if (readCommitted != 200 || repeatableRead != 100) {
            throw new AssertionError("unexpected H2 observations: "
                    + readCommitted + "/" + repeatableRead);
        }
        System.out.println("IsolationDemo OK: READ_COMMITTED=200, REPEATABLE_READ=100");
    }
}
```

이 실습은 plain SELECT의 재조회만 확인한다. Phantom, 쓰기 충돌, SERIALIZABLE, 다른 제품의 잠금 규칙을 이 결과로 일반화하지 않는다. JPA 엔티티 재조회는 1차 캐시가 관찰을 가릴 수 있어 DB 격리와 영속성 컨텍스트 효과도 분리해야 한다.

## 6. SERIALIZABLE은 한 스레드 실행인가

성공적으로 커밋한 결과가 어떤 직렬 순서와 같도록 보장하는 수준이지 서버 전체를 물리적으로 한 스레드로 실행한다는 뜻은 아니다. 구현에 따라 락 대기나 충돌 탐지 후 트랜잭션 실패가 발생할 수 있다.

직렬화 실패 시 같은 실패 상태에서 SQL 하나만 반복하는 것이 아니라 새 트랜잭션에서 업무 전체를 재시도해야 할 수 있다. 횟수·기한·외부 효과의 멱등성을 고려한다. 더 높은 격리가 언제나 가장 빠르거나 업무에 필요한 유일한 답은 아니다.

## 7. Spring의 isolation 설정

`@Transactional(isolation = Isolation.REPEATABLE_READ)` 같은 선언은 새 트랜잭션을 시작할 때 지원하는 관리자가 실제 자원에 적용한다. REQUIRED로 기존 작업에 참여하면 그 선언만으로 바깥 격리 수준을 교체하지 않는다.

Isolation.DEFAULT는 Spring이 모든 DB에 하나의 고정 수준을 지정한다는 뜻이 아니다. 실제 connection과 저장소 기본값을 따른다. 테스트용 H2와 운영 DB의 기본값이 다르면 결과도 달라질 수 있다.

## 8. 격리 수준만으로 모든 업무를 보호할 수 있는가

재고를 읽고 계산한 절대값으로 덮어쓰거나, 여러 행의 합계 조건을 읽은 뒤 서로 다른 행을 갱신하면 예상과 다른 결과가 생길 수 있다. 어떤 수준에서 충돌이 허용·탐지되는지는 DB와 SQL 패턴을 확인해야 한다.

목적에 따라 조건부 UPDATE, 버전 기반 낙관적 락, SELECT FOR UPDATE, 고유 제약 등을 검토한다. 조건을 DB 변경문에 포함하고 영향받은 행 수를 확인하는 것도 중요하다. 분리된 조회와 변경에 어노테이션만 추가해서 업무 조건이 모두 지켜진다고 보지 않는다.

긴 트랜잭션은 connection·락과 오래된 버전을 보관하는 비용을 늘릴 수 있다. 장시간의 snapshot이 필요한지, 짧은 트랜잭션과 충돌 검출로 충분한지 판단한다.

## 실전 꼬리 질문

1. **Q1:** 격리 수준은 무엇을 정하나요?
2. **Q2:** READ COMMITTED에서 같은 행을 두 번 읽으면 값이 같나요?
3. **Q3:** REPEATABLE READ의 phantom 동작은 모든 DB에서 같나요?
4. **Q4:** SERIALIZABLE이면 재시도나 대기는 필요 없나요?

검색 키워드: dirty read, non-repeatable read, phantom, MVCC, serialization failure

<details>
<summary>답변·판단 기준 펼치기</summary>

**A1.** 동시에 진행되는 트랜잭션이 서로의 변경을 언제 관찰하고 어떤 이상을 허용할지 정한다.

**A2.** 다른 커밋이 사이에 들어오면 달라질 수 있다. 문장별 관찰 규칙과 실제 DB 구현을 확인한다.

**A3.** 아니다. 표준의 최소 보장보다 강한 구현이 있고 일반 조회와 locking read도 구분해야 한다.

**A4.** 구현에 따라 대기나 충돌 실패가 필요할 수 있다. 새 트랜잭션 재시도와 외부 효과의 중복을 설계한다.

**흔한 오답:** DB 종류와 SQL에 상관없이 격리 수준 이름만 같으면 모든 동작이 같습니다.

**30초 답변:** 격리 수준은 동시 트랜잭션의 관찰과 간섭 규칙입니다. 표준의 현상 분류를 이해하되 DB별 MVCC·락과 실제 SQL을 확인해야 하며, 업무 무결성에는 조건부 변경과 충돌 처리도 필요합니다.

</details>

## 면접 답변 압축

격리 수준은 동시에 실행되는 트랜잭션 사이에서 어떤 변경을 읽고 어떤 간섭을 허용할지 정하는 규칙입니다. Dirty Read, 반복 조회의 값 변화와 결과 행 집합 변화를 구분해 설명할 수 있어야 합니다. 다만 같은 이름의 수준이라도 DB가 표준보다 강한 보장을 하거나 조회 종류에 따라 동작이 달라질 수 있습니다. SERIALIZABLE은 성공한 결과의 직렬 실행 의미를 보장하지만 대기와 충돌 실패까지 없애지는 않습니다. Spring 선언도 기존 트랜잭션 참여만으로 바깥의 격리를 바꾸지는 않습니다. 저는 실제 DB·connection 설정과 SQL을 확인하고 업무 조건에 필요한 락·버전 검사·재시도를 함께 판단하겠습니다.

## 학습 확인

- 두 connection의 작업 순서를 그림으로 쓰고 두 번째 조회값을 예상한다.
- 운영 DB의 기본 격리와 서비스별 별도 설정을 찾아본다.
- JPA 캐시로 같은 객체를 받은 것과 DB snapshot이 같은 것을 구분한다.

## 연결 문서

- [[02-Spring/181-Spring-Transaction|181 Spring Transaction]]
- [[02-Spring/183-Transaction-Propagation|183 Propagation]]
- [[03-Database/186-Optimistic-Lock|186 Optimistic Lock]]
- [[03-Database/187-Pessimistic-Lock|187 Pessimistic Lock]]

## 참고 자료

- [PostgreSQL 17 Transaction Isolation](https://www.postgresql.org/docs/17/transaction-iso.html): 표준 분류와 PostgreSQL 보장
- [MySQL 8.4 InnoDB Isolation](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html): InnoDB 조회·격리 규칙
- [H2 Isolation](https://h2database.com/html/advanced.html#transaction_isolation): 실습 DB의 구현
- [Spring TransactionDefinition](https://docs.spring.io/spring-framework/docs/6.2.7/javadoc-api/org/springframework/transaction/TransactionDefinition.html)
