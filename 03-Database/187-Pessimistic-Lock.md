# Pessimistic Lock

> 비관적 락은 충돌 가능한 작업에 앞서 DB 락을 확보해 다른 트랜잭션의 경쟁 작업을 기다리게 하거나 실패시키는 동시성 제어 방식이다. 대표적으로 같은 트랜잭션 안에서 SELECT FOR UPDATE로 읽고 판단한 뒤 변경한다.

## 1. 무엇을 보호하는가

재고를 읽고 구매 가능 여부를 판단한 뒤 수량을 변경하는 동안 다른 요청도 같은 재고를 바꿀 수 있다. 비관적 락은 경쟁 변경과 충돌하는 락을 먼저 확보해 이 읽기·판단·변경 구간을 보호한다.

핵심은 조회 구문에 FOR UPDATE를 붙이는 것만이 아니다. 보호할 조회와 변경이 같은 실제 트랜잭션에 참여해야 한다. 자동 커밋으로 조회만 끝나면 다음 변경까지 보호가 이어지지 않는다.

기준은 Java 17, Spring 6.x/JPA 3.1의 일반 원리다. 실행 예제는 H2 2.3.232와 JDBC이며 PostgreSQL·MySQL의 모든 락 범위나 JPA 예외 변환을 검증하는 예제는 아니다.

## 2. 낙관적 락과의 차이

| 기준 | 낙관적 전략 | 비관적 전략 |
|---|---|---|
| 대표 동작 | 저장할 때 버전 조건 검사 | 판단·변경 전에 충돌하는 락 확보 |
| 경쟁 요청 | 오래된 버전이면 저장 실패 | 락 해제를 기다리거나 획득 실패 |
| 주된 비용 | 충돌 후 재조회·업무 재실행 | 대기·커넥션 점유·교착 상태 가능성 |
| 선택 관점 | 충돌 빈도와 재시도 의미 | 보호 구간 길이와 대기 허용 범위 |

낙관적 락도 실제 UPDATE에서는 DB 락을 사용할 수 있다. 반대로 비관적 락이라고 모든 일반 SELECT까지 막는 것은 아니다. MVCC 기반의 일반 조회와 락을 요구하는 조회·변경은 구분해야 한다.

## 3. Java 17 실행 예제

독립 실습 의존성은 H2 2.3.232다. 두 JDBC 연결을 열어 A가 락을 유지하는 동안 B의 변경이 타임아웃되고, A가 커밋한 뒤에는 B가 작업할 수 있는지 검증한다. 임의의 sleep 없이 DB의 짧은 대기 제한으로 순서를 구성한다.

```java
import java.sql.Connection;
import java.sql.PreparedStatement;
import java.sql.ResultSet;
import java.sql.SQLException;
import java.sql.Statement;
import org.h2.api.ErrorCode;
import org.h2.jdbcx.JdbcDataSource;

public class PessimisticLockDemo {
    static int lockAndRead(Connection connection) throws SQLException {
        try (Statement statement = connection.createStatement();
             ResultSet rows = statement.executeQuery(
                     "select qty from stock where id = 1 for update")) {
            if (!rows.next()) {
                throw new AssertionError("stock missing");
            }
            return rows.getInt(1);
        }
    }

    static void write(Connection connection, int quantity) throws SQLException {
        try (PreparedStatement statement = connection.prepareStatement(
                "update stock set qty = ? where id = 1")) {
            statement.setInt(1, quantity);
            if (statement.executeUpdate() != 1) {
                throw new AssertionError("stock update failed");
            }
        }
    }

    public static void main(String[] args) throws Exception {
        JdbcDataSource source = new JdbcDataSource();
        source.setURL("jdbc:h2:mem:tx187;DB_CLOSE_DELAY=-1;LOCK_TIMEOUT=200");
        try (Connection setup = source.getConnection();
             Statement statement = setup.createStatement()) {
            statement.execute("create table stock(id int primary key, qty int not null)");
            statement.executeUpdate("insert into stock values (1, 10)");
        }

        try (Connection a = source.getConnection();
             Connection b = source.getConnection()) {
            a.setAutoCommit(false);
            b.setAutoCommit(false);
            int quantityA = lockAndRead(a);
            boolean timedOut = false;
            try {
                write(b, 9);
            } catch (SQLException failure) {
                if (failure.getErrorCode() != ErrorCode.LOCK_TIMEOUT_1) {
                    throw failure;
                }
                timedOut = true;
            } finally {
                b.rollback();
            }
            if (!timedOut || quantityA != 10) {
                throw new AssertionError("expected competing write to time out");
            }

            write(a, quantityA - 1);
            a.commit();

            int quantityB = lockAndRead(b);
            if (quantityB != 9) {
                throw new AssertionError("committed quantity was not observed");
            }
            write(b, quantityB - 1);
            b.commit();

            try (Statement statement = a.createStatement();
                 ResultSet rows = statement.executeQuery("select qty from stock where id = 1")) {
                if (!rows.next() || rows.getInt(1) != 8) {
                    throw new AssertionError("final quantity mismatch");
                }
            }
            a.rollback();
        }
        System.out.println("PessimisticLockDemo OK: lock timeout detected, final qty=8");
    }
}
```

ResultSet과 Statement를 닫아도 A의 트랜잭션이 끝난 것은 아니므로 락 보호가 계속된다. B의 실패는 예제에서 의도한 H2 락 타임아웃 코드인지 확인하며, 모든 SQLException을 경쟁 실패로 취급하지 않는다.

이 순서에는 교착 상태를 만드는 순환 대기가 없다. 다른 DB에서 같은 숫자 오류 코드나 실패 후 트랜잭션 상태를 가정하면 안 된다. 예제는 실패한 B를 명시적으로 롤백한 뒤 다음 작업을 시작한다.

## 4. Spring·JPA에서 연결하기

JPA는 LockModeType.PESSIMISTIC_WRITE 같은 락 모드를 제공한다. Spring Data JPA의 @Lock은 조회에 락 모드를 지정하는 수단이며, 해당 호출이 적절한 트랜잭션 안에서 실행되는지 별도로 확인해야 한다. 조회 메서드에 락 설정이 있다고 업무 전체의 경계가 자동으로 정해지는 것은 아니다.

락 획득 시점의 SQL, 조회 조건과 인덱스, 실제 DB 격리 수준을 함께 확인한다. 특정 엔티티를 잠갔다고 모든 연관 객체나 존재하지 않는 미래 행까지 보호한다고 단정하지 않는다. 범위 잠금·갭 잠금 등의 의미는 DB와 접근 경로에 따라 다르다.

락 타임아웃 hint도 provider·DB 지원에 따라 해석이 달라질 수 있다. JPA의 PessimisticLockException과 LockTimeoutException은 실패 범위 계약이 다르므로 Spring 예외 변환과 실제 트랜잭션 상태까지 확인한다. 실패한 업무를 그대로 이어서 커밋해도 된다고 일반화하지 않는다.

## 5. 비용과 장애를 보는 기준

락을 잡은 상태에서 외부 API를 기다리거나 긴 계산을 하면 경쟁 요청도 오래 기다릴 수 있다. 락 대기 중에는 커넥션과 요청 처리 자원이 점유되어 풀 부족으로 확산될 수 있다. 필요한 데이터와 판단만 짧게 묶고 외부 효과의 순서는 별도 설계한다.

여러 행을 잠글 때는 가능한 한 일관된 순서로 접근해 교착 위험을 줄인다. 교착 상태는 둘 이상의 트랜잭션이 서로의 락 해제를 기다리는 상황이고, 락 타임아웃은 대기 시간이 제한을 넘은 상황이다. 둘은 같은 개념이 아니며 교착 피해 트랜잭션은 짧은 대기 중에도 선택될 수 있다.

문제가 발생하면 오래 열린 트랜잭션, 대기 중인 SQL과 차단한 트랜잭션, 실행 계획, 타임아웃 설정을 확인한다. 타임아웃을 늘리는 것만으로 처리량이나 정확성이 개선된다고 볼 수 없다. 재시도는 새 트랜잭션·최신 상태와 제한된 횟수로 검토하며 외부 효과의 중복도 고려한다.

## 6. 무조건 FOR UPDATE가 필요한가

단일 재고 감소라면 qty가 충분할 때만 감소시키는 원자적 조건부 UPDATE로 요구사항을 만족할 수 있다. 유일성은 unique constraint처럼 DB 제약 조건으로 표현하는 것이 직접적인 경우도 있다. 먼저 읽어 판단해야 하는 업무인지와 보호할 불변 조건을 확인한다.

NOWAIT는 즉시 실패, SKIP LOCKED는 잠긴 대상을 건너뛰는 선택을 제공할 수 있지만 문법·지원·상세 의미는 DB마다 확인해야 한다. 특히 SKIP LOCKED는 결과에서 대상이 빠지는 정책이므로 작업 큐에는 유용해도 특정 상품의 구매 가능 여부를 일반적으로 해결해 주지는 않는다.

비관적 락은 DB 동시성 제어 전략이므로 이 장은 Database에 둔다. Spring의 전파 옵션이나 프록시 적용 여부와는 별개의 축이며 두 조건을 함께 만족시켜야 의도한 보호가 된다.

## 실전 꼬리 질문

1. **Q1:** 비관적 락은 낙관적 락과 무엇이 다른가요?
2. **Q2:** SELECT FOR UPDATE만 실행하면 이후 변경도 안전한가요?
3. **Q3:** 비관적 락을 잡으면 다른 일반 SELECT도 전부 대기하나요?
4. **Q4:** 비관적 락을 사용할 때 어떤 비용을 주의해야 하나요?

검색 키워드: SELECT FOR UPDATE, transaction boundary, lock wait, deadlock, PESSIMISTIC_WRITE

<details>
<summary>답변·판단 기준 펼치기</summary>

**A1.** 비관적 전략은 경쟁 작업 전에 락을 확보해 충돌 작업을 기다리게 하거나 실패시키고, 낙관적 전략은 저장 시점의 버전 검사 등으로 충돌을 감지한다. 실패 처리와 비용이 다르며 둘 다 실제 변경에는 DB 락이 사용될 수 있다.

**A2.** 보호할 조회와 변경이 같은 실제 트랜잭션에 참여해야 한다. 자동 커밋 조회가 끝난 뒤의 변경이나 별도 트랜잭션까지 보호가 이어지는 것은 아니다.

**A3.** 그렇지 않다. MVCC 일반 조회와 충돌하는 락을 요구하는 조회·변경을 구분하고 실제 DB 규칙을 확인해야 한다.

**A4.** 락 대기, 커넥션 점유, 긴 트랜잭션과 교착 위험을 고려한다. 보호 구간을 짧게 유지하고 일관된 락 순서, 제한된 대기·재시도 정책을 검토한다.

**흔한 오답:** FOR UPDATE를 붙이면 트랜잭션 경계나 인덱스와 관계없이 해당 객체만 정확히 잠기고 모든 읽기가 차단됩니다.

**30초 답변:** 비관적 락은 판단과 변경 전에 DB 락을 확보하는 전략입니다. 조회와 변경을 같은 트랜잭션으로 묶어야 하며, 대기와 교착 비용이 있으므로 범위와 시간을 짧게 설계합니다.

</details>

## 면접 답변 압축

비관적 락은 경쟁 변경 전에 DB 락을 확보해 다른 트랜잭션의 충돌 작업을 기다리게 하거나 실패시키는 방식입니다. 보통 SELECT FOR UPDATE로 읽고 판단한 뒤 같은 실제 트랜잭션에서 변경합니다. 조회가 자동 커밋으로 끝나거나 변경이 별도 트랜잭션이면 필요한 보호 구간이 유지되지 않습니다. 경쟁이 있을 때 재실행을 줄일 수 있지만 대기와 커넥션 점유, 교착 상태의 비용이 있습니다. 일반 SELECT까지 모두 막는 것은 아니며 락 범위와 타임아웃은 DB·인덱스·격리 수준에 따라 확인해야 합니다. 저는 원자적 조건부 UPDATE나 낙관적 전략으로 충분한지 먼저 보고, 필요하다면 짧은 트랜잭션과 일관된 잠금 순서로 적용하겠습니다.

## 학습 확인

- 예제의 A를 자동 커밋으로 바꾸면 보호 구간이 어떻게 달라지는지 설명한다.
- 락 타임아웃과 교착 상태의 차이를 한 문장씩 말한다.
- 현재 업무가 선조회 없이 조건부 UPDATE 하나로 해결되는지 비교한다.

## 연결 문서

- [[03-Database/186-Optimistic-Lock|186 Optimistic Lock]]
- [[03-Database/184-Isolation-Level|184 Isolation Level]]
- [[02-Spring/181-Spring-Transaction|181 Spring Transaction]]
- [[02-Spring/183-Transaction-Propagation|183 Propagation]]

## 참고 자료

- [PostgreSQL 17 Explicit Locking](https://www.postgresql.org/docs/17/explicit-locking.html): 락 충돌, 일반 조회와 교착 상태
- [Jakarta Persistence 3.1](https://jakarta.ee/specifications/persistence/3.1/jakarta-persistence-spec-3.1.html): 비관적 락 모드와 예외 계약
- [H2 Commands](https://h2database.com/html/commands.html#select): FOR UPDATE와 LOCK_TIMEOUT
- [H2 ErrorCode](https://h2database.com/javadoc/org/h2/api/ErrorCode.html#LOCK_TIMEOUT_1): 실습의 락 획득 실패 코드

