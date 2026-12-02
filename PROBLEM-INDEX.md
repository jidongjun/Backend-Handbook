# 경력 이직 대비 학습 우선순위

대상: **36세 / Java 백엔드 9년차 / 중소기업 재직 / 코딩테스트와 CS 기본기가 약함 / 중견·규모 있는 회사 이직 목표**

기존 450개 항목의 **번호·주제·난이도·출제·예상 시간·상태와 순서를 그대로 보존**하고, 각 문제 표의 마지막에 **🎯 학습 우선순위**를 추가했습니다. 원본의 난이도와 출제 표시는 원래 자료의 평가이며, 새 우선순위는 요청하신 경력·약점·목표에 맞춘 학습 판단입니다. 실제 채용 빈도를 새로 조사한 통계는 아닙니다.

## 우선순위 기준

| 우선순위 | 의미 | 항목 수 | 선정 기준과 목표 깊이 |
|---|---|---:|---|
| **S** | **반드시 먼저** | 48 | Java/Spring/DB의 핵심 원리, 장애·성능·동시성 경험 설명, 코테 입문 기반. 자기 말로 설명하고 작은 코드나 쿼리로 확인할 수 있어야 합니다. |
| **A** | **이직 경쟁력 핵심** | 80 | S를 보완하는 실무 지식과 설계·운영·테스트 역량. 선택 이유, 대안, 한계까지 실제 경험에 연결합니다. |
| **B** | **기본기 이후 확장** | 220 | 세부 API, 추가 CS 지식, 기술별 활용·설계 확장. S/A의 약점을 보완하거나 지원 공고에 맞춰 선택합니다. |
| **C** | **현재 후순위** | 102 | 고급 내부 구현, 분산시스템·인프라 심화, 현재 목표에서 먼저 다룰 필요가 낮은 패턴과 알고리즘. 필요가 생기면 다시 올립니다. |
| **합계** | | **450** | 1차 집중 범위는 **S+A 128개**입니다. |

- 나이 자체로 기술 수준을 제한하지 않습니다. **기본기 보완과 9년의 실무 경험을 설명하는 능력**에 학습 시간을 먼저 배분합니다.
- Java Core, Spring Core/MVC, Transaction, DB, JPA 핵심, JVM/HTTP 기본과 342~345번 실무 사례를 S/A에 집중했습니다. 모든 세부 항목을 일괄 상향하지는 않았습니다.
- AQS, StampedLock, ZGC, epoll, Consistent Hashing, Kafka EOS, Outbox, CDC, Saga, CQRS, Event Sourcing, K8s 심화와 일부 디자인패턴은 C입니다.
- 비슷한 주제는 대표 항목을 S에 두고 세부·중복 항목은 A/B에 배치했습니다. B의 짧은 선수 개념은 S 학습 중 필요한 만큼 먼저 읽어도 됩니다. 등급은 독서 순서를 강제하는 규칙이 아닙니다.
- JPA 경험이 적더라도 핵심 원리는 학습하되, 실제 경험과 실습 경험은 구분해서 설명합니다. 지원 공고의 필수 기술이나 본인이 이력서에 강조한 기술은 B/C여도 면접 전 보완합니다.
- 원본의 예상 시간은 그대로 두었습니다. **현재 숙련도에서의 실제 학습·실습·복습 소요 시간과는 다를 수 있습니다.**

## 추천 학습 순서: S → A → B → C

### 1단계 — S 48개: 핵심 설명과 기초 문제 풀이

백엔드 학습과 코딩테스트를 함께 진행합니다. 아래는 S 항목 48개 전체이며, 번호 순서보다 연결되는 개념 묶음을 우선합니다.

| 흐름 | S 항목 번호 | 학습 초점 |
|---|---|---|
| Java 기본 | 006, 009, 019, 022, 026, 031 | 문자열·동등성·예외·컬렉션 선택과 HashMap 동작. 충돌/리사이즈의 개념부터 이해하고 트리 내부 구현은 뒤로 미룹니다. |
| 동시성 기본 | 051, 058, 061, 063, 065 | 프로세스/스레드, 풀 고갈, 공유 상태와 경쟁 조건. 작은 동시 요청 예제로 문제를 재현합니다. |
| Spring Core | 082, 083, 084, 091 | IoC/DI, 빈 생명주기, AOP. 프록시 기초 092는 필요할 때 함께 읽습니다. |
| HTTP → MVC | 224, 225, 226 → 102, 104, 123, 124, 127 | 메서드·상태 코드부터 요청 처리 흐름, 필터/인터셉터, 예외 응답과 API 설계까지 연결합니다. |
| Transaction → DB | 181, 182, 183, 184 → 192, 194, 197, 198 | 트랜잭션 경계·프록시 자기 호출·롤백·전파·격리, 인덱스·실행계획·데드락·커넥션 풀을 사례로 설명합니다. |
| JPA 핵심 | 154, 158, 174, 175 | 영속성 컨텍스트·변경 감지·N+1·Fetch Join. ORM/EntityManager와 지연 로딩은 A 항목을 곁들여 확인합니다. |
| JVM 기본 | 201, 211 | 메모리 구조와 GC 목적·영향을 설명합니다. Heap/Stack 203~204를 함께 보고 수집기 세부 튜닝은 확장 단계로 둡니다. |
| 실무 사례 — 첫날부터 기록 | 342, 343, 344, 345 | 장애, 성능, DB 최적화, 동시성 사례를 각각 문제→근거→원인→대안→조치→결과→재발 방지 순으로 정리합니다. |
| 코테 — 계속 병행 | 401, 405, 412, 416, 418, 426, 427 | 복잡도, 정렬 활용, 이분탐색, 해시, 스택, BFS/DFS. 배열·문자열 순회와 완전탐색부터 시작합니다. |

**S의 완료 기준:** 핵심 원리를 2~3분 설명하고, 작은 예제를 직접 작성하거나 관련 쿼리·로그를 해석할 수 있을 것. 실무 사례는 수치·근거가 있는 실제 경험을 우선하며, 경험이 없다면 재현 실습으로 명시하고 성과를 꾸며내지 않습니다.

**코테 범위 조절:** 405는 표준 정렬 사용·Comparator·복잡도 비교부터, 418은 일반 스택부터 시작합니다. Monotonic Stack 심화는 기본 스택 이후로 미뤄도 됩니다. BFS/DFS에 필요한 Queue/Deque와 재귀는 041~042, 403, 425를 필요한 만큼 먼저 참고합니다. 원본에 별도 항목이 없는 배열·문자열 기본과 완전탐색은 이 학습 과정의 기초 연습으로 포함합니다.

### 2단계 — A 80개: 실무 질문과 후속 질문 대응

Java 세부 기본기·ConcurrentHashMap → Spring 프록시/MVC 검증·예외 처리 → JPA 매핑/로딩·락/MVCC → JVM 메모리·TCP/TLS·세션 → 캐시·멱등성·재시도/타임아웃·관측 → 테스트·계층 구조·SOLID/Strategy → 프로젝트/STAR 설명 순으로 확장합니다.

S에서 설명이 막히면 관련 A 항목을 바로 보충합니다. 코테는 재귀·그리디와 경계값 테스트를 더하고, 쉬운 문제를 스스로 풀고 설명하는 연습을 유지합니다. 모든 A를 끝낼 때까지 지원을 미루기보다, S 설명과 대표 프로젝트 사례가 준비되면 지원과 보완을 병행합니다.

### 3단계 — B 220개: 지원 직무에 맞춘 확장

전체 완주보다 지원 공고와 면접에서 드러난 부족한 부분을 우선합니다. Spring/Boot 세부 기능, OS 기초, Redis/Kafka 기본, 배포·설계, 추가 알고리즘 등을 선택합니다. 합본 복습 항목의 등급이 B라는 이유로 S/A 복습까지 미루지 않습니다.

### 4단계 — C 102개: 필요가 생긴 심화 주제

해당 기술을 사용하는 직무 지원, 실제 업무 문제, 이력서에 기재한 경험 설명에 필요할 때 선택합니다. 현재는 이름과 해결하려는 문제를 가볍게 파악하는 정도로 두고, 내부 구현과 상세 운영까지 한 번에 공부하지 않습니다.

**권장 학습 운영:** 공부하는 날마다 코테 1문제에 40~60분을 배정하고, 나머지 시간에는 S 주제 한 묶음과 실무 사례를 연결합니다. 풀이 후에는 선택한 자료구조, 시간복잡도, 실패한 접근, 경계값을 말로 설명합니다. 주 1회는 새 진도 대신 설명이 막힌 항목을 복습합니다.

---
## 실전 꼬리 질문 문제집

기존 번호별 장과 함께 사용하는 연습 자료입니다. 짧은 기본 질문에서 동작 이유·흔한 오해·선택 기준으로 이어지며, 답변은 접어서 먼저 말해볼 수 있습니다. JVM편의 추가 지식이 필요한 문항은 선택 심화로 표시했습니다. 문제집 안의 식별자는 기존 001~450번과 별개이며 아래 자료 수정으로 개별 번호의 작성 상태는 변경하지 않습니다.

| 문제집 | 범위 | 문항 수 | 작성 상태 |
|---|---|---:|---|
| [[01-Java-Core/Java-Deep-Dive-Interview|Java 기본·동시성 꼬리 질문 면접]] | B01~B08, 8세트 | 32 | 🟨 초안 |
| [[06-JVM/JVM-Production-Interview|JVM·운영 꼬리 질문 면접]] | A01~A08, 8세트 | 32 | 🟨 초안 |

---

# Backend Interview Bible

> Java Backend Interview Handbook
>
> Total: 450 Problems

---

## 상태

|기호|의미|
|---|---|
|⬜|미작성|
|🟨|초안|
|🟩|완료|
|🔁|수정 필요|
|⭐|즐겨찾기|
|❓|복습|

---

# 01. Java Core (001~050)

| 상태  | 번호  | 주제                            | 난이도 | 출제     | 예상  | 🎯 학습 우선순위 |
| --- | --- | ----------------------------- | --- | ------ | --- | --- |
| 🟨  | 001 | Java Architecture             | ⭐   | 🔥🔥   | 20m | B |
| 🟨  | 002 | JVM vs JRE vs JDK             | ⭐   | 🔥🔥🔥 | 20m | A |
| 🟨  | 003 | Java Compilation Process      | ⭐⭐  | 🔥🔥   | 30m | B |
| 🟨  | 004 | Class File & Bytecode         | ⭐⭐  | 🔥🔥   | 30m | C |
| 🟨  | 005 | Object Class                  | ⭐   | 🔥🔥🔥 | 20m | B |
| 🟨  | 006 | String                        | ⭐⭐  | 🔥🔥🔥 | 40m | S |
| 🟨   | 007 | String Pool                   | ⭐⭐⭐ | 🔥🔥🔥 | 40m | B |
| 🟨   | 008 | StringBuilder vs StringBuffer | ⭐⭐  | 🔥🔥   | 30m | B |
| 🟨   | 009 | equals() & hashCode()         | ⭐⭐⭐ | 🔥🔥🔥 | 60m | S |
| 🟨   | 010 | == vs equals()                | ⭐⭐  | 🔥🔥🔥 | 20m | A |

|상태|번호|주제|난이도|출제|예상| 🎯 학습 우선순위 |
|---|---|---|---|---|---| --- |
|🟨|011|Immutable Object|⭐⭐|🔥🔥🔥|40m| A |
|⬜|012|Wrapper Class|⭐⭐|🔥🔥|30m| B |
|⬜|013|Auto Boxing & Unboxing|⭐⭐|🔥🔥|20m| B |
|⬜|014|Enum|⭐⭐|🔥🔥|30m| B |
|⬜|015|Generic|⭐⭐⭐|🔥🔥🔥|60m| A |
|⬜|016|PECS (Producer Extends Consumer Super)|⭐⭐⭐⭐|🔥🔥|50m| B |
|⬜|017|Annotation|⭐⭐|🔥🔥|30m| B |
|⬜|018|Reflection|⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|019|Exception|⭐⭐|🔥🔥🔥|40m| S |
|⬜|020|Checked vs Unchecked Exception|⭐⭐|🔥🔥🔥|40m| A |

|상태|번호|주제|난이도|출제|예상| 🎯 학습 우선순위 |
|---|---|---|---|---|---| --- |
|⬜|021|try-with-resources|⭐⭐|🔥🔥|20m| B |
|⬜|022|Collection Framework|⭐⭐⭐|🔥🔥🔥|40m| S |
|⬜|023|List Interface|⭐|🔥🔥|20m| B |
|⬜|024|Set Interface|⭐|🔥🔥|20m| B |
|⬜|025|Map Interface|⭐⭐|🔥🔥🔥|30m| A |
|⬜|026|ArrayList|⭐⭐⭐|🔥🔥🔥|60m| S |
|⬜|027|LinkedList|⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|028|Vector|⭐⭐|🔥|20m| C |
|⬜|029|HashSet|⭐⭐⭐|🔥🔥|40m| B |
|⬜|030|TreeSet|⭐⭐⭐|🔥🔥|40m| B |

| 상태  | 번호  | 주제                              | 난이도   | 출제     | 예상  | 🎯 학습 우선순위 |
| --- | --- | ------------------------------- | ----- | ------ | --- | --- |
|⭐🟨| 031 | HashMap                         | ⭐⭐⭐⭐  | 🔥🔥🔥 | 90m | S |
| ⬜   | 032 | Hash Function                   | ⭐⭐⭐   | 🔥🔥   | 40m | B |
| ⬜   | 033 | Hash Collision                  | ⭐⭐⭐⭐  | 🔥🔥🔥 | 60m | A |
| ⬜   | 034 | HashMap Resize                  | ⭐⭐⭐⭐  | 🔥🔥🔥 | 60m | A |
| ⬜   | 035 | Treeification (Red-Black Tree)  | ⭐⭐⭐⭐  | 🔥🔥   | 50m | C |
| ⬜   | 036 | Hashtable vs HashMap            | ⭐⭐⭐   | 🔥🔥   | 40m | B |
|⭐🟨| 037 | ConcurrentHashMap               | ⭐⭐⭐⭐⭐ | 🔥🔥🔥 | 90m | A |
| ⬜   | 038 | Iterator                        | ⭐⭐    | 🔥🔥   | 30m | B |
| ⬜   | 039 | Fail-Fast vs Fail-Safe Iterator | ⭐⭐⭐⭐  | 🔥🔥🔥 | 50m | B |
| ⬜   | 040 | Comparable vs Comparator        | ⭐⭐⭐   | 🔥🔥🔥 | 40m | A |

|상태|번호|주제|난이도|출제|예상| 🎯 학습 우선순위 |
|---|---|---|---|---|---| --- |
|⬜|041|Queue Interface|⭐⭐|🔥🔥|20m| A |
|⬜|042|Deque|⭐⭐|🔥|20m| B |
|⬜|043|PriorityQueue|⭐⭐⭐|🔥🔥|40m| B |
|⬜|044|Stack vs Deque|⭐⭐|🔥|20m| B |
|⬜|045|Lambda Expression|⭐⭐⭐|🔥🔥🔥|50m| B |
|⬜|046|Functional Interface|⭐⭐⭐|🔥🔥🔥|40m| B |
|⬜|047|Method Reference|⭐⭐|🔥🔥|20m| B |
|🟨|048|Stream API|⭐⭐⭐⭐|🔥🔥🔥|90m| A |
|🟨|049|Optional|⭐⭐⭐|🔥🔥🔥|40m| A |
|⬜|050|Serialization & Serializable|⭐⭐⭐|🔥🔥|40m| C |
# 02. Concurrency & Spring Core (051~100)

|상태|번호|주제|난이도|출제|예상| 🎯 학습 우선순위 |
|---|---|---|---|---|---| --- |
|🟨|051|Process vs Thread|⭐⭐|🔥🔥🔥|40m| S |
|⬜|052|Thread Lifecycle|⭐⭐|🔥🔥|30m| B |
|⬜|053|Thread Creation (extends vs Runnable)|⭐⭐|🔥🔥|30m| B |
|⬜|054|Callable & Future|⭐⭐⭐|🔥🔥|40m| B |
|⭐⬜|055|Future vs CompletableFuture|⭐⭐⭐⭐|🔥🔥🔥|60m| A |
|⬜|056|Executor Framework|⭐⭐⭐|🔥🔥🔥|50m| A |
|⬜|057|ExecutorService|⭐⭐⭐|🔥🔥|40m| B |
|⭐🟨|058|Thread Pool|⭐⭐⭐⭐|🔥🔥🔥|70m| S |
|⬜|059|ForkJoinPool|⭐⭐⭐⭐|🔥🔥|50m| C |
|⬜|060|Virtual Thread (Java 21)|⭐⭐⭐⭐|🔥🔥🔥|70m| B |

|상태|번호|주제|난이도|출제|예상| 🎯 학습 우선순위 |
|---|---|---|---|---|---| --- |
|⭐🟨|061|Race Condition|⭐⭐⭐|🔥🔥🔥|40m| S |
|⬜|062|Critical Section|⭐⭐⭐|🔥🔥|30m| B |
|⭐🟨|063|Thread Safety|⭐⭐⭐⭐|🔥🔥🔥|60m| S |
|⭐⬜|064|volatile|⭐⭐⭐⭐|🔥🔥🔥|60m| A |
|⭐🟨|065|synchronized|⭐⭐⭐⭐|🔥🔥🔥|70m| S |
|⬜|066|Monitor Lock|⭐⭐⭐⭐|🔥🔥|50m| B |
|⬜|067|Intrinsic Lock|⭐⭐⭐|🔥🔥|40m| B |
|⬜|068|ReentrantLock|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|069|ReadWriteLock|⭐⭐⭐⭐|🔥🔥|50m| C |
|⬜|070|StampedLock|⭐⭐⭐⭐⭐|🔥|60m| C |

|상태|번호|주제|난이도|출제|예상| 🎯 학습 우선순위 |
|---|---|---|---|---|---| --- |
|⬜|071|CAS (Compare-And-Swap)|⭐⭐⭐⭐⭐|🔥🔥🔥|80m| B |
|⬜|072|Atomic Classes|⭐⭐⭐⭐|🔥🔥🔥|50m| B |
|⬜|073|Unsafe Class|⭐⭐⭐⭐⭐|🔥🔥|60m| C |
|⬜|074|AQS (AbstractQueuedSynchronizer)|⭐⭐⭐⭐⭐|🔥🔥🔥|90m| C |
|⬜|075|CountDownLatch|⭐⭐⭐|🔥🔥|40m| B |
|⬜|076|CyclicBarrier|⭐⭐⭐|🔥🔥|40m| C |
|⬜|077|Semaphore|⭐⭐⭐⭐|🔥🔥|50m| B |
|⬜|078|BlockingQueue|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|079|Producer Consumer Pattern|⭐⭐⭐|🔥🔥|40m| B |
|⭐⬜|080|Deadlock & Livelock|⭐⭐⭐⭐|🔥🔥🔥|60m| A |

|상태|번호|주제|난이도|출제|예상| 🎯 학습 우선순위 |
|---|---|---|---|---|---| --- |
|⬜|081|Spring Framework Architecture|⭐⭐|🔥🔥🔥|40m| B |
|⭐🟨|082|IoC (Inversion of Control)|⭐⭐⭐|🔥🔥🔥|40m| S |
|⭐🟨|083|DI (Dependency Injection)|⭐⭐⭐|🔥🔥🔥|50m| S |
|⭐🟨|084|Bean Lifecycle|⭐⭐⭐⭐|🔥🔥🔥|70m| S |
|⬜|085|ApplicationContext vs BeanFactory|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|086|Component Scan|⭐⭐⭐|🔥🔥|40m| B |
|⬜|087|Bean Scope|⭐⭐⭐|🔥🔥🔥|40m| A |
|⬜|088|Configuration Class|⭐⭐⭐|🔥🔥|40m| B |
|⬜|089|@Bean vs @Component|⭐⭐⭐|🔥🔥🔥|40m| A |
|⬜|090|Bean Post Processor|⭐⭐⭐⭐|🔥🔥|60m| B |

| 상태  | 번호  | 주제                            | 난이도  | 출제     | 예상  | 🎯 학습 우선순위 |
| --- | --- | ----------------------------- | ---- | ------ | --- | --- |
|⭐🟨| 091 | Spring AOP                    | ⭐⭐⭐⭐ | 🔥🔥🔥 | 70m | S |
| ⬜   | 092 | Proxy Pattern                 | ⭐⭐⭐⭐ | 🔥🔥🔥 | 60m | A |
| ⬜   | 093 | JDK Dynamic Proxy             | ⭐⭐⭐⭐ | 🔥🔥🔥 | 60m | A |
| ⬜   | 094 | CGLIB Proxy                   | ⭐⭐⭐⭐ | 🔥🔥🔥 | 60m | A |
| ⬜   | 095 | Advice / Pointcut / JoinPoint | ⭐⭐⭐⭐ | 🔥🔥   | 60m | B |
| ⬜   | 096 | Spring Event                  | ⭐⭐⭐  | 🔥🔥   | 40m | B |
| ⬜   | 097 | ApplicationEventPublisher     | ⭐⭐⭐  | 🔥🔥   | 40m | B |
| ⬜   | 098 | Resource Loading              | ⭐⭐   | 🔥     | 30m | C |
| ⬜   | 099 | Environment & PropertySource  | ⭐⭐⭐  | 🔥🔥   | 40m | B |
| ⬜   | 100 | Spring Core Summary Interview | ⭐⭐⭐⭐ | 🔥🔥🔥 | 60m | B |
# 03. Spring MVC & Spring Boot (101~150)

|상태|번호|주제|난이도|출제|예상| 🎯 학습 우선순위 |
|---|---|---|---|---|---| --- |
|⬜|101|Spring MVC Architecture|⭐⭐⭐|🔥🔥🔥|40m| A |
|⭐⬜|102|DispatcherServlet|⭐⭐⭐⭐|🔥🔥🔥|70m| S |
|⬜|103|Front Controller Pattern|⭐⭐⭐|🔥🔥🔥|40m| B |
|⭐⬜|104|HTTP Request Lifecycle|⭐⭐⭐⭐|🔥🔥🔥|60m| S |
|⬜|105|HandlerMapping|⭐⭐⭐⭐|🔥🔥🔥|50m| B |
|⬜|106|HandlerAdapter|⭐⭐⭐⭐|🔥🔥🔥|50m| B |
|⬜|107|Controller|⭐⭐|🔥🔥🔥|20m| B |
|⬜|108|RestController|⭐⭐|🔥🔥🔥|20m| B |
|⬜|109|RequestMapping|⭐⭐⭐|🔥🔥🔥|40m| B |
|⬜|110|RequestParam vs PathVariable|⭐⭐|🔥🔥🔥|20m| B |

|상태|번호|주제|난이도|출제|예상| 🎯 학습 우선순위 |
|---|---|---|---|---|---| --- |
|⬜|111|Model & ModelAndView|⭐⭐|🔥🔥|30m| C |
|⭐⬜|112|HttpMessageConverter|⭐⭐⭐⭐|🔥🔥🔥|60m| A |
|⬜|113|ViewResolver|⭐⭐⭐|🔥🔥|40m| C |
|⬜|114|Content Negotiation|⭐⭐⭐|🔥🔥|40m| B |
|⬜|115|Data Binding|⭐⭐⭐|🔥🔥🔥|40m| B |
|⬜|116|Formatter & Converter|⭐⭐⭐|🔥🔥|40m| B |
|⬜|117|Validation (Bean Validation)|⭐⭐⭐⭐|🔥🔥🔥|60m| A |
|⬜|118|BindingResult|⭐⭐⭐|🔥🔥|30m| B |
|⬜|119|@Valid vs @Validated|⭐⭐⭐|🔥🔥🔥|40m| B |
|⬜|120|Multipart File Upload|⭐⭐⭐|🔥🔥|40m| B |

|상태|번호|주제|난이도|출제|예상| 🎯 학습 우선순위 |
|---|---|---|---|---|---| --- |
|⭐⬜|121|Filter|⭐⭐⭐⭐|🔥🔥🔥|60m| A |
|⭐⬜|122|Interceptor|⭐⭐⭐⭐|🔥🔥🔥|60m| A |
|⭐⬜|123|Filter vs Interceptor|⭐⭐⭐⭐|🔥🔥🔥|70m| S |
|⭐⬜|124|Exception Handling|⭐⭐⭐⭐|🔥🔥🔥|60m| S |
|⬜|125|@ControllerAdvice|⭐⭐⭐⭐|🔥🔥🔥|50m| A |
|⬜|126|ResponseEntity|⭐⭐⭐|🔥🔥🔥|30m| B |
|⬜|127|REST API Design|⭐⭐⭐⭐|🔥🔥🔥|70m| S |
|⬜|128|API Versioning|⭐⭐⭐|🔥🔥|40m| B |
|⬜|129|CORS|⭐⭐⭐|🔥🔥🔥|40m| B |
|⬜|130|File Download|⭐⭐⭐|🔥🔥|30m| B |

|상태|번호|주제|난이도|출제|예상| 🎯 학습 우선순위 |
|---|---|---|---|---|---| --- |
|⬜|131|Spring Boot Architecture|⭐⭐⭐|🔥🔥🔥|40m| B |
|⬜|132|SpringApplication|⭐⭐⭐|🔥🔥|30m| B |
|⭐⬜|133|Auto Configuration|⭐⭐⭐⭐⭐|🔥🔥🔥|90m| A |
|⬜|134|Spring Boot Starter|⭐⭐⭐|🔥🔥🔥|40m| B |
|⬜|135|Conditional Annotation|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|136|ConfigurationProperties|⭐⭐⭐|🔥🔥🔥|40m| B |
|⬜|137|application.yml|⭐⭐|🔥🔥|20m| B |
|⬜|138|Profile|⭐⭐⭐|🔥🔥🔥|40m| B |
|⬜|139|External Configuration|⭐⭐⭐|🔥🔥|40m| B |
|⬜|140|Actuator|⭐⭐⭐⭐|🔥🔥🔥|60m| A |

| 상태  | 번호  | 주제                                  | 난이도  | 출제     | 예상  | 🎯 학습 우선순위 |
| --- | --- | ----------------------------------- | ---- | ------ | --- | --- |
| ⬜   | 141 | Logging (SLF4J & Logback)           | ⭐⭐⭐  | 🔥🔥🔥 | 40m | A |
| ⬜   | 142 | Lombok                              | ⭐⭐   | 🔥🔥   | 20m | B |
| ⬜   | 143 | Spring DevTools                     | ⭐    | 🔥     | 10m | C |
| ⬜   | 144 | Spring Boot Test                    | ⭐⭐⭐  | 🔥🔥🔥 | 50m | A |
| ⬜   | 145 | MockMvc                             | ⭐⭐⭐  | 🔥🔥   | 40m | B |
| ⬜   | 146 | TestRestTemplate                    | ⭐⭐   | 🔥     | 20m | C |
| ⬜   | 147 | Swagger / OpenAPI                   | ⭐⭐⭐  | 🔥🔥🔥 | 40m | B |
| ⬜   | 148 | SpringDoc OpenAPI                   | ⭐⭐   | 🔥🔥   | 20m | C |
| ⬜   | 149 | Spring Boot Best Practices          | ⭐⭐⭐⭐ | 🔥🔥🔥 | 60m | B |
| ⬜   | 150 | Spring MVC & Boot Interview Summary | ⭐⭐⭐⭐ | 🔥🔥🔥 | 60m | B |
# 04. JPA · Hibernate · Database (151~200)

|상태|번호|주제|난이도|출제|예상| 🎯 학습 우선순위 |
|---|---|---|---|---|---| --- |
|⭐⬜|151|JPA Architecture|⭐⭐⭐|🔥🔥🔥|40m| A |
|⬜|152|ORM (Object Relational Mapping)|⭐⭐⭐|🔥🔥🔥|40m| A |
|⬜|153|EntityManager|⭐⭐⭐|🔥🔥🔥|50m| A |
|⭐⬜|154|Persistence Context|⭐⭐⭐⭐⭐|🔥🔥🔥|90m| S |
|⬜|155|Entity Lifecycle|⭐⭐⭐⭐|🔥🔥🔥|60m| A |
|⬜|156|1st Level Cache|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|157|Write Behind|⭐⭐⭐⭐|🔥🔥|50m| B |
|⭐⬜|158|Dirty Checking|⭐⭐⭐⭐⭐|🔥🔥🔥|80m| S |
|⬜|159|Flush|⭐⭐⭐⭐⭐|🔥🔥🔥|70m| A |
|⬜|160|Detach · Clear · Close|⭐⭐⭐⭐|🔥🔥|50m| B |

|상태|번호|주제|난이도|출제|예상| 🎯 학습 우선순위 |
|---|---|---|---|---|---| --- |
|⬜|161|Entity Mapping|⭐⭐⭐|🔥🔥🔥|50m| A |
|⬜|162|Primary Key Strategy|⭐⭐⭐⭐|🔥🔥🔥|60m| A |
|⬜|163|Sequence vs Identity|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|164|Association Mapping|⭐⭐⭐⭐|🔥🔥🔥|70m| A |
|⬜|165|OneToOne Mapping|⭐⭐⭐|🔥🔥|40m| B |
|⬜|166|OneToMany Mapping|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|167|ManyToOne Mapping|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|168|ManyToMany Mapping|⭐⭐⭐|🔥🔥|40m| C |
|⬜|169|Bidirectional Mapping|⭐⭐⭐⭐|🔥🔥🔥|70m| A |
|⬜|170|Cascade & Orphan Removal|⭐⭐⭐⭐|🔥🔥🔥|60m| A |

|상태|번호|주제|난이도|출제|예상| 🎯 학습 우선순위 |
|---|---|---|---|---|---| --- |
|⬜|171|Fetch Strategy|⭐⭐⭐⭐|🔥🔥🔥|60m| A |
|⬜|172|Lazy Loading|⭐⭐⭐⭐⭐|🔥🔥🔥|80m| A |
|⬜|173|Eager Loading|⭐⭐⭐⭐|🔥🔥🔥|50m| A |
|⭐⬜|174|N+1 Problem|⭐⭐⭐⭐⭐|🔥🔥🔥|90m| S |
|⭐⬜|175|Fetch Join|⭐⭐⭐⭐⭐|🔥🔥🔥|80m| S |
|⬜|176|EntityGraph|⭐⭐⭐⭐|🔥🔥|50m| B |
|⬜|177|JPQL|⭐⭐⭐⭐|🔥🔥🔥|70m| A |
|⬜|178|Criteria API|⭐⭐⭐|🔥|40m| C |
|⬜|179|QueryDSL|⭐⭐⭐⭐⭐|🔥🔥🔥|90m| B |
|⬜|180|Native Query|⭐⭐⭐|🔥🔥|40m| B |

|상태|번호|주제|난이도|출제|예상| 🎯 학습 우선순위 |
|---|---|---|---|---|---| --- |
|⭐🟨|181|Spring Transaction|⭐⭐⭐⭐|🔥🔥🔥|70m| S |
|⭐🟨|182|@Transactional|⭐⭐⭐⭐⭐|🔥🔥🔥|90m| S |
|⭐🟨|183|Propagation|⭐⭐⭐⭐⭐|🔥🔥🔥|90m| S |
|⭐🟨|184|Isolation Level|⭐⭐⭐⭐⭐|🔥🔥🔥|90m| S |
|🟨|185|Read Only Transaction|⭐⭐⭐⭐|🔥🔥|50m| A |
|🟨|186|Optimistic Lock|⭐⭐⭐⭐|🔥🔥🔥|60m| A |
|🟨|187|Pessimistic Lock|⭐⭐⭐⭐|🔥🔥🔥|60m| A |
|⬜|188|Version Column|⭐⭐⭐|🔥🔥|40m| B |
|⭐⬜|189|OSIV(Open Session In View)|⭐⭐⭐⭐⭐|🔥🔥🔥|80m| B |
|⭐⬜|190|JPA Performance Tuning|⭐⭐⭐⭐⭐|🔥🔥🔥|90m| A |

| 상태  | 번호  | 주제                                  | 난이도   | 출제     | 예상  | 🎯 학습 우선순위 |
| --- | --- | ----------------------------------- | ----- | ------ | --- | --- |
| ⬜   | 191 | Database Normalization              | ⭐⭐⭐   | 🔥🔥   | 40m | A |
|⭐⬜| 192 | Index                               | ⭐⭐⭐⭐⭐ | 🔥🔥🔥 | 80m | S |
| ⬜   | 193 | Clustered vs Non-Clustered Index    | ⭐⭐⭐⭐  | 🔥🔥🔥 | 60m | A |
|⭐⬜| 194 | Execution Plan (EXPLAIN)            | ⭐⭐⭐⭐⭐ | 🔥🔥🔥 | 90m | S |
| ⬜   | 195 | Query Optimizer                     | ⭐⭐⭐⭐  | 🔥🔥🔥 | 70m | B |
| ⬜   | 196 | MVCC                                | ⭐⭐⭐⭐⭐ | 🔥🔥🔥 | 90m | A |
| ⬜   | 197 | Deadlock                            | ⭐⭐⭐⭐  | 🔥🔥🔥 | 70m | S |
|⭐⬜| 198 | Database Connection Pool (HikariCP) | ⭐⭐⭐⭐  | 🔥🔥🔥 | 70m | S |
| ⬜   | 199 | JDBC vs JPA                         | ⭐⭐⭐⭐  | 🔥🔥🔥 | 60m | A |
| ⬜   | 200 | JPA & Database Interview Summary    | ⭐⭐⭐⭐⭐ | 🔥🔥🔥 | 90m | B |
# 05. JVM · Network · Operating System (201~250)

|상태|번호|주제|난이도|출제|예상| 🎯 학습 우선순위 |
|---|---|---|---|---|---| --- |
|⬜|201|JVM Architecture|⭐⭐⭐⭐|🔥🔥🔥|60m| S |
|⬜|202|Runtime Data Area|⭐⭐⭐⭐⭐|🔥🔥🔥|90m| B |
|⬜|203|Heap Memory|⭐⭐⭐⭐|🔥🔥🔥|60m| A |
|⬜|204|Stack Memory|⭐⭐⭐⭐|🔥🔥🔥|60m| A |
|⬜|205|Method Area & Metaspace|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|206|PC Register & Native Method Stack|⭐⭐⭐|🔥🔥|40m| C |
|⬜|207|ClassLoader|⭐⭐⭐⭐⭐|🔥🔥🔥|90m| B |
|⬜|208|Class Loading Process|⭐⭐⭐⭐⭐|🔥🔥🔥|80m| C |
|⬜|209|Bytecode Execution Engine|⭐⭐⭐⭐|🔥🔥🔥|70m| C |
|⬜|210|JIT Compiler|⭐⭐⭐⭐⭐|🔥🔥🔥|90m| B |

|상태|번호|주제|난이도|출제|예상| 🎯 학습 우선순위 |
|---|---|---|---|---|---| --- |
|⬜|211|Garbage Collection Overview|⭐⭐⭐⭐|🔥🔥🔥|60m| S |
|⬜|212|GC Roots|⭐⭐⭐⭐|🔥🔥|50m| B |
|⬜|213|Young / Old Generation|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|214|Minor GC vs Major GC vs Full GC|⭐⭐⭐⭐⭐|🔥🔥🔥|80m| A |
|⬜|215|G1 GC|⭐⭐⭐⭐⭐|🔥🔥🔥|90m| B |
|⬜|216|ZGC|⭐⭐⭐⭐⭐|🔥🔥|80m| C |
|⭐⬜|217|Java Memory Model (JMM)|⭐⭐⭐⭐⭐|🔥🔥🔥|90m| A |
|⭐⬜|218|Happens-Before|⭐⭐⭐⭐⭐|🔥🔥🔥|70m| B |
|⬜|219|Escape Analysis|⭐⭐⭐⭐|🔥🔥|50m| C |
|⭐⬜|220|JVM Performance Tuning|⭐⭐⭐⭐⭐|🔥🔥🔥|90m| B |

|상태|번호|주제|난이도|출제|예상| 🎯 학습 우선순위 |
|---|---|---|---|---|---| --- |
|⬜|221|OSI 7 Layer|⭐⭐⭐|🔥🔥🔥|40m| B |
|⭐⬜|222|TCP vs UDP|⭐⭐⭐⭐|🔥🔥🔥|60m| A |
|⬜|223|TCP 3-Way / 4-Way Handshake|⭐⭐⭐⭐|🔥🔥🔥|60m| A |
|⬜|224|HTTP Basics|⭐⭐⭐|🔥🔥🔥|40m| S |
|⬜|225|HTTP Method|⭐⭐⭐|🔥🔥🔥|30m| S |
|⬜|226|HTTP Status Code|⭐⭐⭐|🔥🔥🔥|30m| S |
|⭐⬜|227|HTTPS & TLS|⭐⭐⭐⭐|🔥🔥🔥|60m| A |
|⬜|228|HTTP/2 vs HTTP/3|⭐⭐⭐⭐|🔥🔥🔥|60m| C |
|⬜|229|REST API Principles|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|230|GraphQL vs REST|⭐⭐⭐⭐|🔥🔥|50m| C |

|상태|번호|주제|난이도|출제|예상| 🎯 학습 우선순위 |
|---|---|---|---|---|---| --- |
|⬜|231|Cookie vs Session|⭐⭐⭐|🔥🔥🔥|40m| A |
|⭐⬜|232|JWT Authentication|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|233|OAuth 2.0|⭐⭐⭐⭐|🔥🔥🔥|70m| B |
|⬜|234|WebSocket|⭐⭐⭐⭐|🔥🔥|50m| C |
|⬜|235|Server-Sent Events (SSE)|⭐⭐⭐|🔥🔥|40m| C |
|⬜|236|DNS Resolution Process|⭐⭐⭐⭐|🔥🔥🔥|60m| A |
|⭐⬜|237|Load Balancer (L4 vs L7)|⭐⭐⭐⭐|🔥🔥🔥|70m| A |
|⬜|238|Reverse Proxy (Nginx)|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|239|CDN|⭐⭐⭐|🔥🔥|40m| B |
|⬜|240|Network Performance Tuning|⭐⭐⭐⭐|🔥🔥|60m| B |

| 상태  | 번호  | 주제                                   | 난이도   | 출제     | 예상  | 🎯 학습 우선순위 |
| --- | --- | ------------------------------------ | ----- | ------ | --- | --- |
| ⬜   | 241 | Process vs Thread (OS)               | ⭐⭐⭐   | 🔥🔥🔥 | 40m | B |
| ⬜   | 242 | Context Switching                    | ⭐⭐⭐⭐  | 🔥🔥🔥 | 60m | B |
| ⬜   | 243 | Virtual Memory                       | ⭐⭐⭐⭐  | 🔥🔥🔥 | 60m | B |
| ⬜   | 244 | Paging & Segmentation                | ⭐⭐⭐⭐  | 🔥🔥   | 60m | C |
| ⬜   | 245 | CPU Scheduling                       | ⭐⭐⭐⭐  | 🔥🔥   | 50m | C |
| ⬜   | 246 | System Call                          | ⭐⭐⭐⭐  | 🔥🔥🔥 | 60m | B |
| ⬜   | 247 | File I/O vs NIO                      | ⭐⭐⭐⭐  | 🔥🔥🔥 | 70m | B |
| ⬜   | 248 | select / poll / epoll                | ⭐⭐⭐⭐⭐ | 🔥🔥🔥 | 90m | C |
| ⬜   | 249 | Linux Memory Management              | ⭐⭐⭐⭐⭐ | 🔥🔥   | 80m | C |
| ⬜   | 250 | JVM · Network · OS Interview Summary | ⭐⭐⭐⭐⭐ | 🔥🔥🔥 | 90m | B |
# 06. System Design · Redis · Kafka (251~300)

|상태|번호|주제|난이도|출제|예상| 🎯 학습 우선순위 |
|---|---|---|---|---|---| --- |
|⭐⬜|251|System Design Fundamentals|⭐⭐⭐|🔥🔥🔥|40m| A |
|⭐⬜|252|Scalability|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|253|Availability vs Reliability|⭐⭐⭐⭐|🔥🔥|40m| B |
|⭐⬜|254|CAP Theorem|⭐⭐⭐⭐⭐|🔥🔥🔥|70m| B |
|⬜|255|Consistency Models|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|256|Replication|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⭐⬜|257|Sharding|⭐⭐⭐⭐⭐|🔥🔥🔥|80m| B |
|⬜|258|Partitioning Strategy|⭐⭐⭐⭐|🔥🔥|50m| B |
|⬜|259|Consistent Hashing|⭐⭐⭐⭐⭐|🔥🔥🔥|80m| C |
|⬜|260|Distributed Lock|⭐⭐⭐⭐⭐|🔥🔥🔥|80m| B |

|상태|번호|주제|난이도|출제|예상| 🎯 학습 우선순위 |
|---|---|---|---|---|---| --- |
|⭐⬜|261|Caching Strategy|⭐⭐⭐⭐⭐|🔥🔥🔥|80m| A |
|⬜|262|Cache Aside Pattern|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|263|Write Through / Write Back|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|264|Cache Eviction|⭐⭐⭐⭐|🔥🔥|50m| B |
|⭐⬜|265|Cache Stampede|⭐⭐⭐⭐⭐|🔥🔥🔥|80m| B |
|⬜|266|Redis Architecture|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|267|Redis Data Structure|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|268|Redis Persistence (RDB/AOF)|⭐⭐⭐⭐⭐|🔥🔥🔥|80m| B |
|⬜|269|Redis Pub/Sub|⭐⭐⭐⭐|🔥🔥|50m| B |
|⬜|270|Redis Cluster|⭐⭐⭐⭐⭐|🔥🔥🔥|90m| C |

|상태|번호|주제|난이도|출제|예상| 🎯 학습 우선순위 |
|---|---|---|---|---|---| --- |
|⬜|271|Redis Sentinel|⭐⭐⭐⭐|🔥🔥|50m| C |
|⬜|272|Distributed Session|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|273|Rate Limiter|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|274|Bloom Filter|⭐⭐⭐⭐⭐|🔥🔥|70m| C |
|⬜|275|Message Queue Basics|⭐⭐⭐|🔥🔥🔥|40m| B |
|⭐⬜|276|Kafka Architecture|⭐⭐⭐⭐⭐|🔥🔥🔥|90m| B |
|⬜|277|Topic / Partition|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|278|Producer|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⭐⬜|279|Consumer Group|⭐⭐⭐⭐⭐|🔥🔥🔥|80m| B |
|⬜|280|Offset Management|⭐⭐⭐⭐|🔥🔥🔥|60m| B |

|상태|번호|주제|난이도|출제|예상| 🎯 학습 우선순위 |
|---|---|---|---|---|---| --- |
|⬜|281|Kafka Rebalancing|⭐⭐⭐⭐|🔥🔥|60m| C |
|⭐⬜|282|Exactly Once Semantics|⭐⭐⭐⭐⭐|🔥🔥🔥|90m| C |
|⭐⬜|283|Idempotency|⭐⭐⭐⭐⭐|🔥🔥🔥|80m| A |
|⭐⬜|284|Outbox Pattern|⭐⭐⭐⭐⭐|🔥🔥🔥|90m| C |
|⬜|285|CDC (Change Data Capture)|⭐⭐⭐⭐⭐|🔥🔥🔥|90m| C |
|⬜|286|Debezium|⭐⭐⭐⭐|🔥🔥|60m| C |
|⬜|287|Saga Pattern|⭐⭐⭐⭐⭐|🔥🔥🔥|90m| C |
|⬜|288|CQRS|⭐⭐⭐⭐⭐|🔥🔥🔥|90m| C |
|⬜|289|Event Sourcing|⭐⭐⭐⭐⭐|🔥🔥|90m| C |
|⬜|290|Distributed Transaction|⭐⭐⭐⭐⭐|🔥🔥🔥|90m| C |

| 상태  | 번호  | 주제                              | 난이도   | 출제     | 예상  | 🎯 학습 우선순위 |
| --- | --- | ------------------------------- | ----- | ------ | --- | --- |
| ⬜   | 291 | API Gateway                     | ⭐⭐⭐⭐  | 🔥🔥🔥 | 60m | B |
| ⬜   | 292 | Service Discovery               | ⭐⭐⭐⭐  | 🔥🔥🔥 | 60m | C |
|⭐⬜| 293 | Circuit Breaker                 | ⭐⭐⭐⭐⭐ | 🔥🔥🔥 | 80m | B |
| ⬜   | 294 | Bulkhead Pattern                | ⭐⭐⭐⭐  | 🔥🔥   | 60m | C |
| ⬜   | 295 | Retry Pattern                   | ⭐⭐⭐⭐  | 🔥🔥🔥 | 50m | A |
| ⬜   | 296 | Timeout Strategy                | ⭐⭐⭐⭐  | 🔥🔥🔥 | 50m | A |
| ⬜   | 297 | Backpressure                    | ⭐⭐⭐⭐⭐ | 🔥🔥   | 70m | C |
|⭐⬜| 298 | Observability                   | ⭐⭐⭐⭐⭐ | 🔥🔥🔥 | 70m | A |
| ⬜   | 299 | OpenTelemetry                   | ⭐⭐⭐⭐⭐ | 🔥🔥🔥 | 80m | C |
| ⬜   | 300 | System Design Interview Summary | ⭐⭐⭐⭐⭐ | 🔥🔥🔥 | 90m | B |
# 07. DevOps · Architecture · Testing · Career (301~350)

|상태|번호|주제|난이도|출제|예상| 🎯 학습 우선순위 |
|---|---|---|---|---|---| --- |
|⬜|301|Docker Architecture|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|302|Docker Image vs Container|⭐⭐⭐|🔥🔥🔥|40m| B |
|⬜|303|Docker Volume|⭐⭐⭐|🔥🔥|30m| B |
|⬜|304|Docker Network|⭐⭐⭐⭐|🔥🔥🔥|50m| B |
|⬜|305|Docker Compose|⭐⭐⭐|🔥🔥🔥|40m| B |
|⬜|306|Multi-stage Build|⭐⭐⭐⭐|🔥🔥|50m| B |
|⬜|307|Container Optimization|⭐⭐⭐⭐|🔥🔥|50m| B |
|⬜|308|Kubernetes Architecture|⭐⭐⭐⭐⭐|🔥🔥🔥|90m| C |
|⬜|309|Pod|⭐⭐⭐⭐|🔥🔥🔥|50m| B |
|⬜|310|Deployment vs StatefulSet|⭐⭐⭐⭐|🔥🔥🔥|60m| C |

|상태|번호|주제|난이도|출제|예상| 🎯 학습 우선순위 |
|---|---|---|---|---|---| --- |
|⬜|311|Service|⭐⭐⭐|🔥🔥🔥|40m| B |
|⬜|312|Ingress|⭐⭐⭐⭐|🔥🔥🔥|50m| C |
|⬜|313|ConfigMap & Secret|⭐⭐⭐⭐|🔥🔥🔥|50m| C |
|⬜|314|Helm|⭐⭐⭐⭐|🔥🔥|50m| C |
|⬜|315|GitHub Actions|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|316|Jenkins Pipeline|⭐⭐⭐⭐|🔥🔥|50m| B |
|⬜|317|CI/CD Pipeline|⭐⭐⭐⭐⭐|🔥🔥🔥|80m| B |
|⬜|318|Blue-Green Deployment|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|319|Canary Deployment|⭐⭐⭐⭐|🔥🔥🔥|60m| C |
|⬜|320|Rolling Update|⭐⭐⭐⭐|🔥🔥|50m| B |

|상태|번호|주제|난이도|출제|예상| 🎯 학습 우선순위 |
|---|---|---|---|---|---| --- |
|⭐⬜|321|Domain Driven Design (DDD)|⭐⭐⭐⭐⭐|🔥🔥🔥|90m| B |
|⬜|322|Bounded Context|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⭐⬜|323|Aggregate|⭐⭐⭐⭐⭐|🔥🔥🔥|80m| B |
|⭐⬜|324|Hexagonal Architecture|⭐⭐⭐⭐⭐|🔥🔥🔥|90m| B |
|⬜|325|Clean Architecture|⭐⭐⭐⭐⭐|🔥🔥🔥|90m| B |
|⬜|326|Layered Architecture|⭐⭐⭐⭐|🔥🔥|50m| A |
|⬜|327|Modular Monolith|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|328|Microservice Architecture|⭐⭐⭐⭐⭐|🔥🔥🔥|90m| B |
|⬜|329|Spring Modulith|⭐⭐⭐⭐|🔥🔥|60m| C |
|⬜|330|Design Patterns in Spring|⭐⭐⭐⭐⭐|🔥🔥🔥|90m| B |

|상태|번호|주제|난이도|출제|예상| 🎯 학습 우선순위 |
|---|---|---|---|---|---| --- |
|⬜|331|JUnit 5|⭐⭐⭐|🔥🔥🔥|40m| A |
|⬜|332|Mockito|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|333|Testcontainers|⭐⭐⭐⭐|🔥🔥🔥|70m| B |
|⬜|334|Integration Test|⭐⭐⭐⭐|🔥🔥🔥|60m| A |
|⬜|335|Contract Test|⭐⭐⭐⭐|🔥🔥|50m| C |
|⬜|336|Performance Test (JMeter/k6)|⭐⭐⭐⭐|🔥🔥|60m| B |
|⭐⬜|337|TDD|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|338|BDD|⭐⭐⭐|🔥🔥|40m| C |
|⭐⬜|339|Code Review Best Practices|⭐⭐⭐|🔥🔥🔥|40m| B |
|⬜|340|Technical Debt|⭐⭐⭐⭐|🔥🔥🔥|60m| B |

| 상태  | 번호  | 주제                               | 난이도   | 출제     | 예상   | 🎯 학습 우선순위 |
| --- | --- | -------------------------------- | ----- | ------ | ---- | --- |
| ⬜   | 341 | Project Architecture Review      | ⭐⭐⭐⭐⭐ | 🔥🔥🔥 | 90m  | A |
|⭐⬜| 342 | Troubleshooting Case Study       | ⭐⭐⭐⭐⭐ | 🔥🔥🔥 | 90m  | S |
|⭐⬜| 343 | Performance Tuning Case Study    | ⭐⭐⭐⭐⭐ | 🔥🔥🔥 | 90m  | S |
|⭐⬜| 344 | Database Optimization Case Study | ⭐⭐⭐⭐⭐ | 🔥🔥🔥 | 90m  | S |
|⭐⬜| 345 | Concurrency Issue Case Study     | ⭐⭐⭐⭐⭐ | 🔥🔥🔥 | 90m  | S |
| ⬜   | 346 | System Design Interview Practice | ⭐⭐⭐⭐⭐ | 🔥🔥🔥 | 90m  | B |
| ⬜   | 347 | Behavioral Interview (STAR)      | ⭐⭐⭐⭐  | 🔥🔥🔥 | 60m  | A |
| ⬜   | 348 | Technical Leadership             | ⭐⭐⭐⭐  | 🔥🔥   | 60m  | B |
| ⬜   | 349 | Backend Career Roadmap           | ⭐⭐⭐   | 🔥🔥   | 40m  | C |
| ⬜   | 350 | Final Backend Interview Review   | ⭐⭐⭐⭐⭐ | 🔥🔥🔥 | 120m | B |
# 08. Design Patterns (351~400)

|상태|번호|주제|난이도|출제|예상| 🎯 학습 우선순위 |
|---|---|---|---|---|---| --- |
|🟨|351|Pattern vs Principle vs Architecture|⭐⭐⭐|🔥🔥🔥|40m| B |
|⬜|352|SOLID Principles|⭐⭐⭐⭐|🔥🔥🔥|60m| A |
|⬜|353|Creational Patterns Overview|⭐⭐⭐|🔥🔥|40m| C |
|⬜|354|Factory Method Pattern|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|355|Abstract Factory Pattern|⭐⭐⭐⭐|🔥🔥|60m| C |
|⬜|356|Builder Pattern|⭐⭐⭐|🔥🔥🔥|50m| B |
|⬜|357|Prototype Pattern|⭐⭐⭐|🔥🔥|40m| C |
|⬜|358|Singleton Pattern|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|359|Object Pool Pattern|⭐⭐⭐⭐|🔥🔥|60m| C |
|⬜|360|Dependency Injection Pattern|⭐⭐⭐⭐|🔥🔥🔥|70m| B |

|상태|번호|주제|난이도|출제|예상| 🎯 학습 우선순위 |
|---|---|---|---|---|---| --- |
|⬜|361|Structural Patterns Overview|⭐⭐⭐|🔥🔥|40m| C |
|⬜|362|Adapter Pattern|⭐⭐⭐|🔥🔥🔥|50m| B |
|⬜|363|Bridge Pattern|⭐⭐⭐⭐|🔥🔥|60m| C |
|⬜|364|Composite Pattern|⭐⭐⭐|🔥🔥|50m| C |
|⬜|365|Decorator Pattern|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|366|Facade Pattern|⭐⭐⭐|🔥🔥🔥|50m| B |
|⬜|367|Flyweight Pattern|⭐⭐⭐⭐|🔥🔥|60m| C |
|⬜|368|Behavioral Patterns Overview|⭐⭐⭐|🔥🔥|40m| C |
|⬜|369|Strategy Pattern|⭐⭐⭐⭐|🔥🔥🔥|60m| A |
|⬜|370|Template Method Pattern|⭐⭐⭐⭐|🔥🔥🔥|60m| B |

|상태|번호|주제|난이도|출제|예상| 🎯 학습 우선순위 |
|---|---|---|---|---|---| --- |
|⬜|371|Observer Pattern|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|372|Command Pattern|⭐⭐⭐⭐|🔥🔥|60m| C |
|⬜|373|Chain of Responsibility Pattern|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|374|State Pattern|⭐⭐⭐⭐|🔥🔥|60m| C |
|⬜|375|Mediator Pattern|⭐⭐⭐|🔥🔥|50m| C |
|⬜|376|Memento Pattern|⭐⭐⭐|🔥|40m| C |
|⬜|377|Visitor Pattern|⭐⭐⭐⭐|🔥🔥|60m| C |
|⬜|378|Interpreter Pattern|⭐⭐⭐⭐|🔥|50m| C |
|⬜|379|Null Object Pattern|⭐⭐⭐|🔥🔥|40m| C |
|⬜|380|Specification Pattern|⭐⭐⭐⭐|🔥🔥🔥|60m| C |

|상태|번호|주제|난이도|출제|예상| 🎯 학습 우선순위 |
|---|---|---|---|---|---| --- |
|⬜|381|Repository Pattern|⭐⭐⭐⭐|🔥🔥🔥|70m| B |
|⬜|382|Unit of Work Pattern|⭐⭐⭐⭐|🔥🔥🔥|70m| B |
|⬜|383|Data Mapper Pattern|⭐⭐⭐⭐|🔥🔥|60m| C |
|⬜|384|Active Record Pattern|⭐⭐⭐|🔥🔥|50m| C |
|⬜|385|Identity Map Pattern|⭐⭐⭐⭐|🔥🔥|60m| C |
|⬜|386|Service Layer Pattern|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|387|Domain Model vs Transaction Script|⭐⭐⭐⭐|🔥🔥🔥|70m| B |
|⬜|388|DTO Pattern|⭐⭐⭐|🔥🔥🔥|50m| B |
|⬜|389|Gateway Pattern|⭐⭐⭐⭐|🔥🔥|60m| C |
|⬜|390|Mapper and Assembler Patterns|⭐⭐⭐|🔥🔥|50m| C |

|상태|번호|주제|난이도|출제|예상| 🎯 학습 우선순위 |
|---|---|---|---|---|---| --- |
|⬜|391|Value Object Pattern|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|392|Domain Event Pattern|⭐⭐⭐⭐|🔥🔥🔥|70m| B |
|⬜|393|Event Notification vs Event-Carried State Transfer|⭐⭐⭐⭐⭐|🔥🔥|80m| C |
|⬜|394|Anti-Corruption Layer Pattern|⭐⭐⭐⭐⭐|🔥🔥🔥|80m| C |
|⬜|395|Strangler Fig Pattern|⭐⭐⭐⭐|🔥🔥🔥|70m| C |
|⬜|396|Sidecar Pattern|⭐⭐⭐⭐|🔥🔥|60m| C |
|⬜|397|Ambassador Pattern|⭐⭐⭐⭐|🔥🔥|60m| C |
|⬜|398|Leader Election Pattern|⭐⭐⭐⭐⭐|🔥🔥🔥|80m| C |
|⬜|399|Pattern Selection and Composition|⭐⭐⭐⭐⭐|🔥🔥🔥|90m| C |
|⬜|400|Anti-Patterns and Refactoring Strategies|⭐⭐⭐⭐⭐|🔥🔥🔥|90m| B |

# 09. Algorithm & Coding Interview (401~450)

|상태|번호|주제|난이도|출제|예상| 🎯 학습 우선순위 |
|---|---|---|---|---|---| --- |
|⬜|401|Time and Space Complexity Analysis|⭐⭐⭐⭐|🔥🔥🔥|60m| S |
|⬜|402|Amortized Analysis|⭐⭐⭐⭐|🔥🔥|60m| B |
|⬜|403|Recursion and Call Stack|⭐⭐⭐|🔥🔥🔥|50m| A |
|⬜|404|Divide and Conquer|⭐⭐⭐|🔥🔥🔥|50m| B |
|⬜|405|Sorting Algorithm Trade-offs|⭐⭐⭐⭐|🔥🔥🔥|70m| S |
|⬜|406|Insertion and Selection Sort|⭐⭐|🔥🔥|40m| B |
|⬜|407|Merge Sort|⭐⭐⭐|🔥🔥🔥|50m| B |
|⬜|408|Quick Sort|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|409|Heap Sort|⭐⭐⭐⭐|🔥🔥|60m| B |
|⬜|410|Counting Sort and Radix Sort|⭐⭐⭐⭐|🔥🔥|60m| C |

|상태|번호|주제|난이도|출제|예상| 🎯 학습 우선순위 |
|---|---|---|---|---|---| --- |
|⬜|411|Stable Sort and In-Place Sort|⭐⭐⭐|🔥🔥|50m| B |
|⬜|412|Binary Search and Boundary Conditions|⭐⭐⭐⭐|🔥🔥🔥|60m| S |
|⬜|413|Two Pointers|⭐⭐⭐|🔥🔥🔥|50m| B |
|⬜|414|Sliding Window|⭐⭐⭐|🔥🔥🔥|50m| B |
|⬜|415|Prefix Sum and Difference Array|⭐⭐⭐|🔥🔥|50m| B |
|⬜|416|Hash-Based Problem Solving|⭐⭐⭐|🔥🔥🔥|50m| S |
|⬜|417|Fast and Slow Pointer Technique|⭐⭐⭐|🔥🔥🔥|50m| B |
|⬜|418|Stack and Monotonic Stack|⭐⭐⭐⭐|🔥🔥🔥|60m| S |
|⬜|419|Monotonic Queue|⭐⭐⭐⭐|🔥🔥|60m| C |
|⬜|420|Heap and Top-K Problems|⭐⭐⭐⭐|🔥🔥🔥|60m| B |

|상태|번호|주제|난이도|출제|예상| 🎯 학습 우선순위 |
|---|---|---|---|---|---| --- |
|⬜|421|Tree Traversal|⭐⭐⭐|🔥🔥🔥|50m| B |
|⬜|422|Binary Search Tree Algorithms|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|423|Balanced Tree Operations|⭐⭐⭐⭐|🔥🔥|70m| C |
|⬜|424|Trie Algorithms|⭐⭐⭐⭐|🔥🔥|60m| C |
|⬜|425|Graph Representation and Traversal Design|⭐⭐⭐|🔥🔥🔥|50m| B |
|⬜|426|Breadth-First Search (BFS)|⭐⭐⭐|🔥🔥🔥|50m| S |
|⬜|427|Depth-First Search (DFS)|⭐⭐⭐|🔥🔥🔥|50m| S |
|⬜|428|Topological Sort|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|429|Union-Find|⭐⭐⭐⭐|🔥🔥|60m| B |
|⬜|430|Dijkstra Algorithm|⭐⭐⭐⭐|🔥🔥🔥|70m| B |

|상태|번호|주제|난이도|출제|예상| 🎯 학습 우선순위 |
|---|---|---|---|---|---| --- |
|⬜|431|Bellman-Ford Algorithm|⭐⭐⭐⭐|🔥🔥|60m| C |
|⬜|432|Floyd-Warshall Algorithm|⭐⭐⭐⭐|🔥🔥|60m| C |
|⬜|433|Minimum Spanning Tree|⭐⭐⭐⭐|🔥🔥|70m| C |
|⬜|434|Backtracking|⭐⭐⭐⭐|🔥🔥🔥|60m| B |
|⬜|435|Greedy Algorithms|⭐⭐⭐⭐|🔥🔥🔥|60m| A |
|⬜|436|Dynamic Programming Fundamentals|⭐⭐⭐⭐|🔥🔥🔥|70m| B |
|⬜|437|Knapsack Problems|⭐⭐⭐⭐|🔥🔥|70m| C |
|⬜|438|Longest Increasing Subsequence|⭐⭐⭐⭐|🔥🔥|60m| C |
|⬜|439|Longest Common Subsequence|⭐⭐⭐⭐|🔥🔥|60m| C |
|⬜|440|Interval Algorithms|⭐⭐⭐⭐|🔥🔥🔥|60m| B |

|상태|번호|주제|난이도|출제|예상| 🎯 학습 우선순위 |
|---|---|---|---|---|---| --- |
|⬜|441|Bit Manipulation|⭐⭐⭐|🔥🔥🔥|50m| B |
|⬜|442|KMP String Matching|⭐⭐⭐⭐|🔥🔥|60m| C |
|⬜|443|Rabin-Karp and Rolling Hash|⭐⭐⭐⭐|🔥🔥|60m| C |
|⬜|444|Palindrome Algorithms|⭐⭐⭐|🔥🔥🔥|50m| B |
|⬜|445|Matrix and Grid Traversal|⭐⭐⭐|🔥🔥🔥|50m| B |
|⬜|446|External Sorting for Large Data|⭐⭐⭐⭐⭐|🔥🔥🔥|80m| C |
|⬜|447|Streaming Top-K and Heavy Hitters|⭐⭐⭐⭐⭐|🔥🔥🔥|80m| C |
|⬜|448|Parallel Algorithm Trade-offs|⭐⭐⭐⭐⭐|🔥🔥|80m| C |
|⬜|449|Coding Interview Testing Strategy|⭐⭐⭐⭐|🔥🔥🔥|60m| A |
|⬜|450|Backend Coding Interview Comprehensive Review|⭐⭐⭐⭐⭐|🔥🔥🔥|120m| B |







