# Read Only Transaction

> 읽기 전용 트랜잭션은 변경하지 않을 의도를 선언해 프레임워크·드라이버·DB가 그 정보를 활용하도록 하는 설정이다. Spring의 readOnly 하나가 모든 환경에서 SQL 쓰기를 차단하거나 조회를 자동으로 replica에 보내는 것은 아니다.

## 1. 왜 읽기에도 트랜잭션을 사용하는가

조회 여러 개를 하나의 수명과 격리 규칙 안에 둘 필요가 있을 수 있다. ORM에서는 영속성 컨텍스트와 지연 로딩의 사용 범위도 고려한다. 단순 조회 하나와 여러 조회의 일관성 요구는 다르다.

기준은 Java 17, Spring Framework 6.x, Boot 3.x와 Hibernate 6.x다. 아래 실행 예제는 JDBC/H2만 검증한다. 실제 Hibernate 최적화와 운영 DB의 쓰기 차단은 별도 검증 대상이다.

## 2. 세 가지 층을 구분하기

| 층 | 가능한 역할 | 자동 보장하지 않는 것 |
|---|---|---|
| Spring 트랜잭션 정의 | 읽기 전용 의도와 문맥 전달 | 모든 구현의 쓰기 예외 |
| JDBC·DB | connection 힌트 또는 DB read-only 모드 | 드라이버·DB와 무관한 동일 동작 |
| JPA·Hibernate 연동 | flush 정책·읽기 전용 상태 등 최적화 | 모든 SQL이 없어짐, 모든 엔티티의 불변성 |

Spring의 TransactionDefinition은 readOnly를 힌트로 설명하며 이를 해석하지 않는 관리자가 예외 없이 무시할 수도 있다. 강한 쓰기 차단이 목적이면 DB 권한·DB 트랜잭션 모드와 실제 드라이버 동작을 확인한다.

DataSourceTransactionManager에는 별도로 DB read-only 명령 적용을 강제하는 설정도 있지만 해당 SQL과 DB 지원이 전제다. JDBC setReadOnly 힌트와 같은 기능이라고 보지 않는다.

## 3. Hibernate에서의 의미

Spring의 Hibernate 연동은 읽기 전용 의도에 따라 flush mode와 Session의 읽기 전용 상태 등을 조정할 수 있다. 적절한 조건에서는 변경 감지와 상태 유지의 부담을 줄일 여지가 있다.

하지만 “어노테이션 하나로 스냅샷이 언제나 0개” 또는 “명시적으로 수행한 쓰기 SQL도 모두 무시된다”는 식으로 설명하지 않는다. 이미 로딩한 엔티티, 관계 변경, native SQL과 provider·버전·트랜잭션 관리자에 따라 확인할 범위가 다르다.

성능 이점은 실제 로딩 객체 수와 변경 감지 비용이 있을 때 판단한다. 조회의 인덱스·네트워크·데이터 크기 문제가 readOnly로 자동 해결되지는 않는다.

## 4. 기존 트랜잭션에 참여할 때

REQUIRED로 읽기 전용 바깥 트랜잭션에 참여하는 안쪽의 readOnly=false는 일반적으로 새 쓰기 경계를 만들지 않는다. 반대로 쓰기 바깥 작업 안에 readOnly=true를 선언해도 그 부분만 별도 읽기 전용 물리적 트랜잭션이 되는 것은 아니다.

기본적인 참여 동작과 기존 트랜잭션의 설정 불일치를 거부하는 검증 옵션은 구분한다. 읽기·쓰기 경계를 바꾸려고 REQUIRES_NEW를 사용하면 독립 커밋과 추가 connection 비용도 함께 생긴다.

## 5. Java 17 실행 예제: 문맥과 참여 규칙 확인

의존성은 spring-jdbc 6.2.7, H2 2.3.232와 전이 의존성이다. DB 쓰기 차단 테스트가 아니라 실제 트랜잭션 문맥과 REQUIRED 참여 시 readOnly 플래그를 확인한다.

```java
import java.util.ArrayList;
import java.util.List;
import org.h2.jdbcx.JdbcDataSource;
import org.springframework.jdbc.core.JdbcTemplate;
import org.springframework.jdbc.support.JdbcTransactionManager;
import org.springframework.transaction.support.TransactionSynchronizationManager;
import org.springframework.transaction.support.TransactionTemplate;

public class ReadOnlyDemo {
    static boolean currentFlag() {
        if (!TransactionSynchronizationManager.isActualTransactionActive()) {
            throw new AssertionError("expected an active transaction");
        }
        return TransactionSynchronizationManager.isCurrentTransactionReadOnly();
    }

    public static void main(String[] args) {
        JdbcDataSource source = new JdbcDataSource();
        source.setURL("jdbc:h2:mem:tx185;DB_CLOSE_DELAY=-1");
        JdbcTemplate db = new JdbcTemplate(source);
        db.execute("create table sample(id int primary key)");
        db.update("insert into sample values (1)");
        JdbcTransactionManager manager = new JdbcTransactionManager(source);
        TransactionTemplate readOnly = new TransactionTemplate(manager);
        readOnly.setReadOnly(true);
        TransactionTemplate readWrite = new TransactionTemplate(manager);
        List<Boolean> flags = new ArrayList<>();

        readOnly.executeWithoutResult(status -> {
            flags.add(currentFlag());
            readWrite.executeWithoutResult(inner -> flags.add(currentFlag()));
            if (db.queryForObject("select count(*) from sample", Integer.class) != 1) {
                throw new AssertionError("query failed");
            }
        });
        readWrite.executeWithoutResult(status -> {
            flags.add(currentFlag());
            readOnly.executeWithoutResult(inner -> flags.add(currentFlag()));
        });
        if (!flags.equals(List.of(true, true, false, false))) {
            throw new AssertionError("unexpected participating flags: " + flags);
        }
        if (TransactionSynchronizationManager.isActualTransactionActive()
                || TransactionSynchronizationManager.isCurrentTransactionReadOnly()) {
            throw new AssertionError("transaction context was not cleaned up");
        }
        System.out.println("ReadOnlyDemo OK: flags=" + flags);
    }
}
```

안쪽 템플릿의 선언보다 실제 참여한 바깥 경계를 따른다는 점을 확인한다. 이 코드가 통과했다고 운영 DB에서 UPDATE가 금지되거나 replica로 연결된다는 뜻은 아니다.

## 6. replica 라우팅과의 관계

읽기 전용 정보를 사용해 라우팅하는 DataSource 등을 구성할 수 있지만 readOnly 속성만으로 라우팅이 자동 구성되지는 않는다. connection을 언제 확보하는지와 라우팅 Key를 언제 읽는지가 맞아야 한다.

replica 지연 때문에 쓰기 직후 조회에서 최신 값이 보이지 않을 수 있다. readOnly는 최신성·read-your-writes·격리 수준과 같은 말이 아니다. 필요한 읽기 일관성에 따라 primary 조회나 별도 정책을 선택한다.

## 7. 사용 기준과 점검

변경하지 않는 조회 업무에 의도를 표현하고 실제 연동이 제공하는 최적화를 확인한다. 반대로 내부에서 수정·저장을 수행하는데도 상위 서비스 전체에 읽기 전용을 붙이면 변경 누락이나 DB 오류 등 혼란을 만들 수 있다.

SQL 실행 여부, 실제 관리자·provider, flush 설정과 최종 DB 상태를 나누어 확인한다. 실행된 insert 로그 하나로 커밋 여부를 판단하지 않는다. 쓰기 방지의 보안 경계를 프레임워크 힌트 하나에 맡기지도 않는다.

## 실전 꼬리 질문

1. **Q1:** @Transactional(readOnly=true)는 왜 사용하나요?
2. **Q2:** 붙이면 모든 DB에서 UPDATE가 금지되나요?
3. **Q3:** 읽기 전용 바깥 메서드에서 쓰기 메서드를 호출하면 어떻게 되나요?
4. **Q4:** readOnly면 replica로 자동 연결되나요?

검색 키워드: readOnly hint, Hibernate flush mode, participating transaction, routing DataSource

<details>
<summary>답변·판단 기준 펼치기</summary>

**A1.** 변경하지 않을 의도를 알리고 실제 연동이 제공하는 최적화·운영 정책을 활용하기 위해서다.

**A2.** 보장되지 않는다. 관리자·드라이버·DB의 힌트 해석과 별도 강제 설정을 확인한다.

**A3.** REQUIRED라면 보통 바깥 작업에 참여한다. 안쪽 선언이 물리적 트랜잭션을 교체하는 것은 아니다.

**A4.** 아니다. 별도의 라우팅 구성과 connection 확보 시점, replica 일관성 정책이 필요하다.

**흔한 오답:** readOnly는 어떤 환경에서도 쓰기를 금지하고 최신 replica 데이터만 조회합니다.

**30초 답변:** 읽기 전용 설정은 변경하지 않을 의도를 전달하고 구현별 최적화에 활용됩니다. 쓰기 차단·라우팅·최신성까지 같은 보장으로 묶지 말고 실제 자원과 참여 경계를 확인해야 합니다.

</details>

## 면접 답변 압축

읽기 전용 트랜잭션은 데이터를 변경하지 않을 의도를 선언해 자원과 ORM 연동이 활용하도록 하는 설정입니다. Hibernate 연동에서는 flush와 읽기 전용 상태 조정 등으로 변경 감지 비용을 줄일 수 있지만 실제 조건과 버전을 확인해야 합니다. 모든 DB에서 쓰기가 금지되는 보편적 보장은 아니므로 강한 차단에는 DB 권한과 모드까지 검토합니다. REQUIRED로 기존 트랜잭션에 참여할 때는 안쪽 속성만으로 바깥의 실제 경계를 바꾸지 못합니다. replica 라우팅과 최신성도 별도 구성·정책이 필요합니다. 저는 의도 선언, 최적화와 무결성 보장을 나누어 설명하겠습니다.

## 학습 확인

- 예제의 플래그 네 개를 실행 전에 예상한다.
- JDBC 문맥 검사와 Hibernate 변경 감지 검증이 다른 실험인 이유를 설명한다.
- 서비스가 쓰기 직후 replica를 조회할 때 생길 수 있는 차이를 말한다.

## 연결 문서

- [[02-Spring/181-Spring-Transaction|181 Spring Transaction]]
- [[02-Spring/182-Transactional|182 @Transactional]]
- [[02-Spring/183-Transaction-Propagation|183 Propagation]]
- [[03-Database/184-Isolation-Level|184 Isolation Level]]

## 참고 자료

- [TransactionDefinition.isReadOnly](https://docs.spring.io/spring-framework/docs/6.2.7/javadoc-api/org/springframework/transaction/TransactionDefinition.html#isReadOnly())
- [DataSourceTransactionManager](https://docs.spring.io/spring-framework/docs/6.2.7/javadoc-api/org/springframework/jdbc/datasource/DataSourceTransactionManager.html): enforceReadOnly 설정
- [HibernateJpaDialect](https://docs.spring.io/spring-framework/docs/6.2.7/javadoc-api/org/springframework/orm/jpa/vendor/HibernateJpaDialect.html): Hibernate 연동
- [Spring 전파 규칙](https://docs.spring.io/spring-framework/reference/6.2/data-access/transaction/declarative/tx-propagation.html)
