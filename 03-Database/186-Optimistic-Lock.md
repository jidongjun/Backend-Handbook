# Optimistic Lock

> 낙관적 락은 데이터를 읽은 뒤 다른 변경이 없었는지 저장 시점에 검증하고, 충돌하면 실패로 처리하는 동시성 제어 방식이다. 대표적으로 버전 값을 변경 조건에 포함한다. 충돌을 미리 기다리게 하기보다 감지하고 처리하는 것이 핵심이다.

## 1. 왜 버전 검사가 필요한가

두 요청이 같은 값을 읽고 각각 계산한 결과로 덮어쓰면 한 요청의 변경이 사라질 수 있다. 업무 메서드에 트랜잭션이 있다는 사실만으로 모든 DB·격리 수준·SQL 조합에서 이를 방지한다고 볼 수 없다.

버전을 함께 읽고 `WHERE id=? AND version=?`로 저장하면 그 사이 다른 변경이 버전을 올린 경우 영향받은 행 수가 0이 된다. 애플리케이션은 이를 성공으로 넘기지 않고 최신 상태를 다시 보거나 충돌을 사용자에게 알린다.

기준은 Java 17, Spring 6.x/JDBC와 JPA 3.1·Hibernate 6.x의 일반 원리다. 실행 예제는 H2 2.3.232의 SQL 버전 검사이며 JPA provider 예외 시점을 실행 검증한 것은 아니다.

## 2. 동작 순서

```text
A가 버전 0 읽음
B도 버전 0 읽음
A가 버전 0 조건으로 변경 -> 성공, 버전 1
B가 버전 0 조건으로 변경 -> 0행, 오래된 상태 감지
```

조건 검사와 변경을 DB가 하나의 원자적 변경으로 처리해야 한다. 변경 전에 SELECT로 버전을 확인한 뒤 버전 조건 없이 UPDATE하면 그 사이 경쟁이 다시 생긴다.

“락이 전혀 없다”는 표현은 부정확하다. 읽기부터 변경까지 긴 선점 락을 요구하지 않는 패턴이지만 실제 UPDATE에는 DB의 락과 동시성 규칙이 사용될 수 있다.

## 3. Java 17 실행 예제

독립 실습 의존성은 spring-jdbc 6.2.7, H2 2.3.232와 전이 의존성이다. 두 요청이 같은 버전을 읽은 순서를 직접 구성해 결과를 검증한다.

```java
import org.h2.jdbcx.JdbcDataSource;
import org.springframework.jdbc.core.JdbcTemplate;

public class OptimisticLockDemo {
    record Snapshot(int quantity, long version) { }

    static Snapshot read(JdbcTemplate db) {
        return db.queryForObject("select qty, version from stock where id = 1",
                (row, index) -> new Snapshot(row.getInt(1), row.getLong(2)));
    }

    static int reserve(JdbcTemplate db, Snapshot seen, int units) {
        if (units <= 0 || seen.quantity() < units) {
            throw new IllegalArgumentException("invalid reservation");
        }
        return db.update("update stock set qty = ?, version = version + 1 "
                        + "where id = 1 and version = ? and qty >= ?",
                seen.quantity() - units, seen.version(), units);
    }

    public static void main(String[] args) {
        JdbcDataSource source = new JdbcDataSource();
        source.setURL("jdbc:h2:mem:tx186;DB_CLOSE_DELAY=-1");
        JdbcTemplate db = new JdbcTemplate(source);
        db.execute("create table stock(id int primary key, qty int not null, version bigint not null)");
        db.update("insert into stock values (1, 10, 0)");
        Snapshot requestA = read(db);
        Snapshot requestB = read(db);
        int first = reserve(db, requestA, 1);
        int stale = reserve(db, requestB, 1);
        if (first != 1 || stale != 0 || !read(db).equals(new Snapshot(9, 1))) {
            throw new AssertionError("stale version was not detected");
        }

        Snapshot refreshed = read(db);
        if (reserve(db, refreshed, 1) != 1 || !read(db).equals(new Snapshot(8, 2))) {
            throw new AssertionError("fresh-state retry failed");
        }
        System.out.println("OptimisticLockDemo OK: first=1, stale=0, refreshed=1, qty=8");
    }
}
```

각 UPDATE는 원자적인 단일 SQL이다. 여러 테이블 변경이나 외부 부작용을 묶은 업무는 별도 트랜잭션 경계가 필요하다. 예제의 0행은 구성한 순서상 버전 충돌이지만 일반 SQL에서는 삭제·조건 불충족 등도 0행 원인이 될 수 있다.

## 4. JPA @Version과 연결

JPA는 엔티티의 @Version 값으로 버전 기반 낙관적 검사를 지원한다. 보통 앱이 버전을 직접 증가시키기보다 provider가 관리하도록 한다. 충돌은 flush나 commit 등에서 드러날 수 있으므로 save 메서드가 반환되었다는 사실만으로 최종 성공이라고 판단하지 않는다.

OptimisticLockException과 Spring의 예외 변환 경로를 확인한다. 실패한 트랜잭션을 계속 사용하지 말고 필요하면 새 트랜잭션·최신 상태에서 업무를 다시 수행한다. JPQL bulk update나 외부 SQL 등 모든 쓰기 경로가 같은 버전 정책을 지키는지도 확인해야 한다.

연관 객체와 여러 행의 불변 조건까지 버전 필드 하나가 모두 보호하지는 않는다. 어떤 변경이 어떤 버전을 올리는지와 엔티티·aggregate 경계를 별도로 설계한다. @Version 세부 매핑은 인덱스의 `188 Version Column`에서 이어서 학습할 수 있다.

## 5. 충돌 이후 처리

사용자가 편집한 문서는 최신 내용과 병합하거나 재입력을 요청하는 편이 맞을 수 있다. 수치 증가나 단순 재고 작업은 최신 상태를 다시 읽고 조건을 재평가하는 재시도를 검토할 수 있다.

오래된 버전으로 같은 UPDATE만 반복하면 계속 실패할 수 있다. 재시도 횟수·기한과 폭주 방지, 외부 결제·메시지 중복을 고려한다. 사용자 의도를 덮어써도 되는지 판단하지 않은 무조건 재시도는 올바른 정책이 아니다.

## 6. 선택 기준과 비용

읽기부터 저장까지 오래 점유하지 않고 충돌을 드물게 처리하고 싶을 때 유용하다. 충돌이 매우 잦으면 재조회·업무 재실행 비용이 커질 수 있어 비관적 락이나 원자적 조건부 UPDATE와 비교한다.

버전 검사 없이 `qty = qty - ? WHERE qty >= ?` 같은 단일 조건부 SQL로 충분한 업무도 있다. 버전 컬럼을 추가하는 것 자체가 항상 더 나은 답은 아니다. 지켜야 할 업무 조건과 실패 의미를 먼저 정한다.

낙관적·비관적 전략 모두 실제 DB 락 대기나 실패가 있을 수 있다. 실제 변경 경쟁 비율, 재시도 수와 성공까지 걸린 시간을 측정해 판단한다.

## 실전 꼬리 질문

1. **Q1:** 낙관적 락은 충돌을 어떻게 알아내나요?
2. **Q2:** 버전을 먼저 조회해 확인한 뒤 그냥 UPDATE하면 되나요?
3. **Q3:** 충돌하면 같은 UPDATE를 반복하면 되나요?
4. **Q4:** 낙관적 락이면 DB 락은 전혀 사용하지 않나요?

검색 키워드: version check, affected rows, lost update, OptimisticLockException, retry boundary

<details>
<summary>답변·판단 기준 펼치기</summary>

**A1.** 읽은 버전을 변경 조건에 포함해 그 사이 다른 쓰기가 있었는지 확인한다. 실패를 성공으로 무시하면 보호 의미가 사라진다.

**A2.** 분리된 확인과 변경 사이에 경쟁이 생긴다. 조건을 실제 UPDATE에 원자적으로 포함해야 한다.

**A3.** 최신 상태와 업무 조건을 다시 확인해야 하며 ORM에서는 새 트랜잭션과 문맥이 필요할 수 있다. 재시도 가능성과 중복 효과도 판단한다.

**A4.** 아니다. 실제 변경문에는 DB 락이 사용될 수 있다. 선점 방식의 긴 읽기 락과 구분하는 전략 이름이다.

**흔한 오답:** @Version만 붙이면 모든 충돌이 자동 재시도되고 모든 연관 데이터도 안전합니다.

**30초 답변:** 낙관적 락은 저장 시 읽었던 버전이 유지되는지 검사해 오래된 변경을 거부합니다. 충돌 후에는 최신 상태로 업무를 재평가하고 재시도·사용자 응답을 설계해야 합니다.

</details>

## 면접 답변 압축

낙관적 락은 데이터를 읽은 뒤 다른 변경이 없었는지 저장 시점에 검사하는 동시성 제어입니다. 보통 버전을 UPDATE 조건에 포함하고 성공 시 증가시켜 오래된 상태로 덮어쓰는 것을 막습니다. JPA의 Version도 이 원리를 지원하지만 충돌은 flush나 commit에서 드러날 수 있습니다. 실패 후에는 최신 상태를 다시 읽고 필요하면 새 트랜잭션으로 업무를 재시도하며 사용자 의도와 외부 효과의 중복도 고려합니다. 충돌이 많으면 재실행 비용이 커지고 실제 UPDATE의 DB 락까지 없어지는 것은 아닙니다. 저는 보호할 데이터 범위와 충돌 빈도, 실패 처리 정책을 기준으로 선택하겠습니다.

## 학습 확인

- 예제에서 WHERE의 version 조건을 제거하면 어떤 유실이 가능한지 적는다.
- UPDATE가 0행일 때 버전 충돌 외의 원인도 설명한다.
- 모든 쓰기 경로가 버전을 변경하지 않으면 생기는 문제를 확인한다.

## 연결 문서

- [[03-Database/184-Isolation-Level|184 Isolation Level]]
- [[03-Database/187-Pessimistic-Lock|187 Pessimistic Lock]]
- [[02-Spring/182-Transactional|182 @Transactional]]
- [[01-Java-Core/061-Race-Condition|061 Race Condition]]

## 참고 자료

- [Jakarta Persistence 3.1](https://jakarta.ee/specifications/persistence/3.1/jakarta-persistence-spec-3.1.html): Version과 optimistic locking 계약
- [PostgreSQL 17 Isolation](https://www.postgresql.org/docs/17/transaction-iso.html): 쓰기 충돌과 동시성 규칙
- [H2 트랜잭션](https://h2database.com/html/advanced.html#transaction_isolation): 실습 DB의 의미
