# Java 기본·동시성 꼬리 질문 면접

> 상태: 초안. Java 17 기준. B01~B08은 이 문제집 안의 식별자이며 기존 001~450번과 별개다. 실제 기업의 기출이나 출제 빈도 통계가 아니라, 개념을 설명하고 답변에 따라 더 물어볼 수 있도록 작성한 연습 질문이다.

## 연습 방법

먼저 Q1을 30~60초로 답한다. Q2~Q4는 면접관이 답변을 듣고 이어서 물어볼 수 있는 꼬리 질문이다. 한 번에 모든 질문을 길게 설명할 필요는 없다. 막힌 부분만 답변을 펼쳐 확인하고, 자신의 말로 다시 답한다.

기본 정의 → 동작 이유 → 한계와 선택 기준 순서로 연습한다. 실무 경험을 물으면 실제 사용한 예를 말하고, 경험이 없다면 알고 있는 원리와 실습 범위까지만 설명한다. 모든 답을 장애 지표나 벤치마크로 끝낼 필요는 없다.

## B01. equals와 hashCode는 왜 함께 재정의하나요?

1. **Q1 기본:** equals와 ==는 무엇을 다르게 비교하나요?
2. **Q2 꼬리:** equals만 재정의한 객체를 HashMap의 Key로 넣고, 같은 값을 가진 새 객체로 조회하면 어떤 문제가 생길 수 있나요?
3. **Q3 꼬리:** hashCode가 같은 두 객체는 반드시 같은 Key인가요? HashMap은 최종적으로 어떻게 구분하나요?
4. **Q4 꼬리:** Key의 필드를 Map에 넣은 뒤 변경하면 왜 위험한가요?

검색 키워드: 동일성·동등성, equals/hashCode 계약, hash collision, immutable key

<details>
<summary>답변·판단 기준 펼치기</summary>

**A1.** 참조 타입의 ==는 같은 객체를 가리키는지 비교한다. equals는 클래스가 정의한 논리적 동등성을 비교한다. Object의 기본 equals는 동일성 기준이므로 값 비교가 필요하면 재정의해야 한다.

**A2.** 논리적으로 같은 객체라도 서로 다른 hashCode를 반환할 수 있다. HashMap이 다른 버킷을 찾거나 저장된 해시와 다르다고 판단해 조회에 실패할 수 있다. equals가 true인 객체는 같은 hashCode를 반환하도록 함께 구현한다.

**A3.** 해시 충돌이 가능하므로 같은 해시가 곧 동등성은 아니다. HashMap은 해시와 참조 동일성 또는 equals 비교를 이용해 Key를 구분한다. 해시가 다르면 동등하지 않아야 한다는 계약과 반대 방향을 혼동하지 않는다.

**A4.** equals/hashCode에 사용하는 값이 바뀌면 등록 당시의 위치·해시와 조회 기준이 어긋날 수 있다. 불변 Key를 우선 사용한다. 동등성에 영향을 주지 않는 필드의 변경까지 모두 같은 문제인 것은 아니다.

**30초 답변:** equals는 논리적 동등성을, hashCode는 해시 컬렉션에서 후보를 찾을 해시 값을 제공합니다. 같은 값의 객체가 정상 조회되도록 둘의 계약을 맞추고 Key의 동등성 기준을 등록 후 바꾸지 않아야 합니다.

**주의할 오답:** hashCode가 같으면 equals도 반드시 true입니다.

</details>

관련: [[01-Java-Core/009-equals-and-hashCode|009 equals와 hashCode]], [[01-Java-Core/010-equals-vs-double-equals|010 ==와 equals]], [[01-Java-Core/031-HashMap|031 HashMap]]

## B02. HashMap 대신 ConcurrentHashMap은 언제 쓰나요?

1. **Q1 기본:** 여러 요청 스레드가 같은 Map을 수정해야 한다면 HashMap을 그대로 사용해도 되나요?
2. **Q2 꼬리:** ConcurrentHashMap에서 get으로 값을 읽고 1을 더한 뒤 put하면 증가 연산도 안전한가요?
3. **Q3 꼬리:** 없을 때 값을 만드는 computeIfAbsent는 어떤 경우에 유용한가요? 함수 안에서 느린 외부 API를 호출해도 괜찮을까요?
4. **Q4 꼬리:** Map의 Value가 ArrayList라면 여러 스레드가 그 리스트에 add하는 것까지 안전한가요?

검색 키워드: ConcurrentHashMap, merge, computeIfAbsent, 복합 연산, 가변 Value

<details>
<summary>답변·판단 기준 펼치기</summary>

**A1.** 공유 변경이 있는 HashMap은 별도 동기화 없이 안전하지 않다. ConcurrentHashMap은 동시 읽기·갱신을 지원한다. 요청별로 만든 Map이나 안전하게 공개한 읽기 전용 Map까지 모두 바꿀 필요는 없다.

**A2.** 각 메서드가 안전해도 읽기-수정-쓰기 전체는 원자적이지 않다. 같은 이전 값을 읽고 덮어쓰면 증가가 유실된다. 한 Key의 누적에는 merge나 compute처럼 해당 작업을 묶는 API를 검토한다.

**A3.** Key가 없을 때 짧은 계산으로 초기 값을 등록하는 데 유용하다. 긴 함수는 경쟁하는 갱신을 지연시킬 수 있다. null 반환·예외·매핑 제거 후에는 다시 계산될 수 있어 외부 부작용의 영구적인 1회 실행 보장으로 쓰지 않는다.

**A4.** 아니다. Map의 매핑 보호와 Value 내부 보호는 다르다. 불변 목록 교체, 필요한 동시성 자료구조 또는 전체 접근에 일관된 락 규약을 선택한다. compute 밖으로 노출된 가변 참조도 확인한다.

**30초 답변:** ConcurrentHashMap은 여러 스레드가 같은 Map을 변경해야 할 때 사용하는 동시성 컬렉션입니다. 한 Key의 복합 변경은 원자 API를 사용하고, Value 내부와 여러 Key에 걸친 업무는 별도로 보호해야 합니다.

**주의할 오답:** 동시성 Map을 사용하면 get과 put을 조합한 모든 업무도 원자적입니다.

</details>

관련: [[01-Java-Core/037-ConcurrentHashMap|037 ConcurrentHashMap]], [[01-Java-Core/061-Race-Condition|061 경쟁 조건]]

## B03. StringBuilder와 StringBuffer는 어떻게 선택하나요?

1. **Q1 기본:** String, StringBuilder, StringBuffer를 각각 어떤 상황에서 사용하나요?
2. **Q2 꼬리:** 반복문에서 String에 계속 += 하는 코드가 비효율적일 수 있는 이유는 무엇인가요?
3. **Q3 꼬리:** StringBuffer의 메서드가 동기화되어 있으면 여러 메서드를 묶은 작업도 한 번에 보호되나요?
4. **Q4 꼬리:** 메서드 안에서만 사용하는 문자열 버퍼라면 어떤 선택을 하겠습니까?

검색 키워드: String 불변성, 반복 연결, 지역 변수, 메서드 동기화와 복합 작업

<details>
<summary>답변·판단 기준 펼치기</summary>

**A1.** String은 불변 문자열이고 두 builder 타입은 내용을 변경하며 누적할 수 있다. StringBuilder는 자체 동기화를 제공하지 않고 StringBuffer는 필요한 메서드에 동기화를 제공한다. 공유 여부와 작업 단위를 기준으로 선택한다.

**A2.** 반복마다 커진 문자열을 새로 만드는 흐름이 되어 할당과 내용 복사가 누적될 수 있다. 반복 누적에는 builder를 검토한다. 한 표현식의 문자열 + 최적화와 반복 전체의 최적화는 다르며 최신 컴파일러가 항상 StringBuilder 코드로 바꾼다고 답하지 않는다.

**A3.** 아니다. 초기화·append·toString 사이에 다른 호출이 끼어들 수 있다. 요청 단위의 일관성이 필요하면 전체 작업을 보호하거나 버퍼를 공유하지 않도록 설계한다.

**A4.** 다른 스레드에 참조를 넘기지 않는 지역 누적이라면 보통 StringBuilder를 선택한다. 짧고 고정된 연결식까지 모두 바꿀 필요는 없다. 실제 동기화 비용은 경합과 JVM 최적화에 영향을 받으므로 항상 일정한 차이가 난다고 단정하지 않는다.

**30초 답변:** StringBuilder와 StringBuffer는 문자열을 가변 버퍼에 누적하지만 동기화 여부가 다릅니다. 공유하지 않는 지역 누적에는 StringBuilder를 우선 사용하고, 공유가 필요하면 개별 메서드보다 전체 작업의 보호 범위를 확인합니다.

**주의할 오답:** StringBuffer로 바꾸면 요청별 문자열 생성 전체가 자동으로 원자적입니다.

</details>

관련: [[01-Java-Core/006-String|006 String]], [[01-Java-Core/008-StringBuilder-vs-StringBuffer|008 문자열 버퍼]], [[01-Java-Core/065-synchronized|065 synchronized]]

## B04. 요청마다 스레드를 만드는 대신 풀을 쓰는 이유는 무엇인가요?

1. **Q1 기본:** 작업이 들어올 때마다 new Thread를 호출하는 방식과 스레드 풀의 차이는 무엇인가요?
2. **Q2 꼬리:** ThreadPoolExecutor의 corePoolSize와 maximumPoolSize는 각각 언제 적용되나요?
3. **Q3 꼬리:** 외부 API 호출이 느려졌을 때 스레드 수만 늘리면 해결되나요? 큐가 무제한이면 어떤 문제가 생길까요?
4. **Q4 꼬리:** submit으로 실행한 작업에서 예외가 발생하면 호출한 쪽은 어떻게 확인하나요?

검색 키워드: ThreadPoolExecutor, 작업 큐, 거절 정책, Future, 예외 관찰

<details>
<summary>답변·판단 기준 펼치기</summary>

**A1.** 풀은 worker를 재사용하고 실행 가능한 작업 수와 대기·거절을 관리한다. 매번 스레드를 만들면 생성 비용뿐 아니라 동시 실행량과 스택 메모리 제어가 어려워진다. 풀을 사용해도 공유 데이터 안전성은 별도다.

**A2.** 일반적으로 core보다 적으면 worker 생성을 시도하고, 그 이후에는 큐 수용을 시도한다. 큐가 가득 차면 max까지 늘릴 수 있고 더 수용할 수 없으면 거절한다. core가 바쁘다고 바로 max까지 늘어나는 것은 아니다.

**A3.** downstream 처리 한도와 timeout을 함께 봐야 한다. worker 증가는 외부 부하와 대기를 더 키울 수 있다. 무제한 큐는 작업 참조를 계속 보관해 지연·Heap 증가를 만들고 max 확장 경로도 사실상 사용하지 않게 할 수 있다.

**A4.** submit은 예외를 Future에 담으므로 get에서 ExecutionException 등으로 관찰한다. Future를 무시하면 실패가 드러나지 않을 수 있다. 결과 수집이나 명시적인 실패 관찰 경로를 두고, 종료 시 풀 정리도 관리한다.

**30초 답변:** 스레드 풀은 스레드 재사용과 함께 실행량·대기 작업을 제어하는 수단입니다. core·큐·max의 수용 순서와 외부 자원 한도를 보고 설정하며, 제출 성공과 작업 성공을 구분해 예외와 종료를 관리합니다.

**주의할 오답:** 풀만 쓰면 작업이 무한히 들어와도 메모리와 응답 시간이 안정적입니다.

</details>

관련: [[01-Java-Core/058-Thread-Pool|058 Thread Pool]], [[01-Java-Core/051-Process-vs-Thread|051 Process vs Thread]]

## B05. 운영 로그를 System.out.println으로만 남기면 어떤 점이 불편한가요?

1. **Q1 기본:** 로깅 프레임워크를 사용하면 단순 콘솔 출력에 비해 무엇을 관리하기 쉬운가요?
2. **Q2 꼬리:** println을 많이 호출하면 어떤 비용이 생길 수 있나요? 콘솔에 출력한다는 사실 자체가 항상 문제인가요?
3. **Q3 꼬리:** 공유 락을 잡은 상태에서 느린 출력 I/O를 수행하면 다른 요청에는 어떤 영향이 있나요?
4. **Q4 꼬리:** 비동기 로깅은 이 문제를 어떻게 줄이며, 로그 큐가 가득 차면 무엇을 결정해야 하나요?

검색 키워드: 로그 레벨, 구조화 로그, PrintStream, blocking I/O, async logging

<details>
<summary>답변·판단 기준 펼치기</summary>

**A1.** 레벨, 구조화된 필드, 예외 정보와 요청 문맥, 출력 대상과 필터링 정책을 관리하기 쉽다. 파일 회전이나 수집 책임은 배포 구성에 따라 다르다. 컨테이너에서 프레임워크 로그를 stdout으로 보내 수집하는 구성도 가능하다.

**A2.** 문자열 생성, 인코딩, 쓰기·flush와 스트림 동기화 비용이 생길 수 있다. 목적지와 버퍼링·수집기 상태에 따라 달라지므로 println이 무조건 금지된다고 암기하지 않는다. 출력 경로와 필요한 운영 기능을 기준으로 판단한다.

**A3.** 출력이 끝날 때까지 같은 업무 락을 쓰는 요청이 대기할 수 있다. CPU가 낮아도 응답은 느릴 수 있다. I/O 대기가 JVM thread 상태에서 언제나 BLOCKED라는 뜻은 아니며 소유 스레드의 스택을 함께 본다.

**A4.** 호출자와 실제 출력을 분리해 요청 경로의 대기를 줄일 수 있다. 하지만 소비자 처리 한도는 남으므로 포화 시 대기·유실·실패 정책을 정한다. 감사 로그와 디버그 로그에 동일한 손실 정책을 적용하지 않는다.

**30초 답변:** 운영 로깅에는 출력뿐 아니라 레벨·요청 문맥·예외와 수집 정책 관리가 필요합니다. 느린 출력이 락 안에서 다른 요청을 막는지 확인하고, 비동기 로깅도 큐 포화와 유실 정책을 포함해 판단합니다.

**주의할 오답:** stdout을 사용하면 운영에서 무조건 잘못된 로깅입니다.

</details>

관련: [[01-Java-Core/065-synchronized|065 락과 I/O]], [[01-Java-Core/058-Thread-Pool|058 큐와 과부하]]. 확장할 번호: `141 Logging`.

## B06. volatile과 synchronized는 무엇을 다르게 보장하나요?

1. **Q1 기본:** 한 스레드에서 바꾼 값을 다른 스레드가 읽게 할 때 volatile은 어떤 역할을 하나요?
2. **Q2 꼬리:** volatile int에 여러 스레드가 count++를 수행하면 증가 횟수가 보장되나요?
3. **Q3 꼬리:** 종료 여부를 나타내는 플래그와 재고 차감에는 각각 어떤 동기화 방법이 적절할까요?
4. **Q4 꼬리:** 같은 재고를 서버 두 대에서 변경할 때 synchronized만으로 충분한가요?

검색 키워드: volatile 가시성, 원자성, read-modify-write, AtomicInteger, JVM 락 범위

<details>
<summary>답변·판단 기준 펼치기</summary>

**A1.** volatile 읽기·쓰기는 스레드 사이의 가시성과 필요한 순서 관계를 제공한다. synchronized는 같은 모니터를 따르는 코드의 상호 배제와 가시성을 제공한다. volatile을 모든 연산을 잠그는 기능으로 설명하지 않는다.

**A2.** count++는 읽기·계산·쓰기의 복합 연산이므로 보장되지 않는다. 단일 변수 증가에는 AtomicInteger의 증가 연산이나 같은 락으로 묶는 방법이 있다. Atomic의 get과 set을 따로 조합해도 원래 문제가 남는다.

**A3.** 독립적인 종료 신호는 volatile 플래그로 표현할 수 있지만, 스레드가 blocking I/O 중이면 플래그만으로 즉시 깨어나지는 않는다. 재고 확인과 차감은 조건과 변경 전체를 원자적으로 보호해야 한다. 단순 메모리 상태인지 DB 상태인지도 구분한다.

**A4.** JVM별 모니터는 다른 서버의 변경을 막지 못한다. DB의 조건부 갱신, 락과 트랜잭션 또는 업무에 필요한 다른 동시성 제어를 검토한다. 같은 JVM에서도 서로 다른 인스턴스를 잠그면 공동 보호가 되지 않는다.

**30초 답변:** volatile은 읽기·쓰기의 가시성과 순서를 제공하지만 복합 연산을 원자적으로 만들지는 않습니다. 조건 확인과 변경은 Atomic 연산이나 같은 락으로 묶고, 여러 서버의 공유 데이터는 DB 등 실제 쓰기 경계에서 보호해야 합니다.

**주의할 오답:** volatile만 붙이면 증가나 재고 차감도 모두 안전해집니다.

</details>

관련: [[01-Java-Core/061-Race-Condition|061 경쟁 조건]], [[01-Java-Core/063-Thread-Safety|063 스레드 안전성]], [[01-Java-Core/065-synchronized|065 synchronized]]. 확장할 번호: `064 volatile`.

## B07. ArrayList와 LinkedList는 어떤 기준으로 선택하나요?

1. **Q1 기본:** ArrayList는 원소를 어떤 구조에 보관하고, 인덱스로 빠르게 접근할 수 있는 이유는 무엇인가요?
2. **Q2 꼬리:** 내부 배열이 가득 찬 뒤에도 add할 수 있는 이유는 무엇인가요? add는 언제나 O(1)인가요?
3. **Q3 꼬리:** 중간 삽입이 많으면 LinkedList가 무조건 빠르다고 말해도 되나요?
4. **Q4 꼬리:** 예상 원소 수를 알 때 초기 용량을 지정하면 무엇이 달라지나요? size도 함께 늘어나나요?

검색 키워드: 배열·연결 리스트, amortized O(1), capacity와 size, 위치 탐색

<details>
<summary>답변·판단 기준 펼치기</summary>

**A1.** ArrayList는 배열 기반으로 원소 참조를 보관한다. 인덱스 위치로 바로 접근할 수 있다. LinkedList는 노드 연결을 따라가며 위치를 찾으므로 인덱스 접근 특성이 다르다. 정확한 메모리 비용은 객체와 구현 조건을 함께 봐야 한다.

**A2.** 용량이 부족하면 더 큰 배열을 확보하고 참조를 옮기는 확장이 일어날 수 있다. 끝에 추가하는 작업은 상각 O(1)이지만 확장하는 개별 작업은 복사 비용을 가진다. 구체적인 증가 비율은 ArrayList API가 고정한 계약이 아니다.

**A3.** 삽입 위치를 이미 알고 있는 경우와 인덱스로 그 위치까지 탐색하는 경우를 구분해야 한다. 노드의 할당과 참조 추적 비용도 있다. 순회·랜덤 접근·삽입 비율에 맞게 선택한다.

**A4.** 용량을 미리 확보하면 반복 확장을 줄일 수 있지만 size는 실제 추가한 원소 수이므로 늘어나지 않는다. 과도한 용량은 공간 낭비다. OpenJDK 17에서 clear로 원소를 없애는 것과 backing array 용량을 줄이는 것도 별개다.

**30초 답변:** ArrayList는 배열 기반이라 인덱스 접근과 일반적인 순회에 적합하며, 추가 시 확장 비용이 생길 수 있습니다. LinkedList의 삽입도 위치 탐색 비용을 포함해 봐야 하므로 실제 접근 패턴을 기준으로 선택합니다.

**주의할 오답:** LinkedList는 어느 위치든 O(1)로 찾아서 삽입할 수 있습니다.

</details>

관련: 확장할 번호: `026 ArrayList`, `027 LinkedList`, `402 Amortized Analysis`.

## B08. Blocking I/O와 Non-Blocking I/O는 어떻게 다른가요?

1. **Q1 기본:** 소켓에서 읽을 데이터가 아직 없을 때 blocking 방식과 non-blocking 방식은 어떻게 다르게 동작하나요?
2. **Q2 꼬리:** 한 스레드가 I/O를 기다리면 프로세스 전체와 CPU도 모두 멈추나요?
3. **Q3 꼬리:** non-blocking 채널을 쓰는 코드도 대기할 수 있나요? Selector는 어떤 역할을 하나요?
4. **Q4 꼬리:** 이벤트 루프 안에서 일반적인 JDBC 호출을 수행하면 어떤 문제가 생길 수 있나요?

검색 키워드: blocking read, non-blocking channel, Selector, event loop, JDBC

<details>
<summary>답변·판단 기준 펼치기</summary>

**A1.** blocking read는 데이터·종료·오류 등의 조건이 생길 때까지 호출 스레드를 기다리게 할 수 있다. non-blocking 채널은 당장 읽을 수 없으면 대기하지 않고 0 등을 반환한다. 한 번 읽기로 메시지 전체를 얻는 것도 보장되지 않는다.

**A2.** 다른 실행 가능한 스레드나 프로세스는 CPU를 사용할 수 있다. I/O 대기 스레드가 CPU를 계속 계산에 쓰는 것은 아니지만 전체 시스템이 쉰다고 단정할 수 없다. 스레드를 늘려 대기를 겹치면 스택과 스케줄링 비용도 생긴다.

**A3.** Selector는 여러 채널의 준비 상태를 모아 다루는 수단이며 select 자체는 이벤트를 기다릴 수 있다. non-blocking과 비동기는 같은 말이 아니다. 불필요한 busy polling을 피하고 준비된 채널의 처리를 구성한다.

**A4.** 이벤트 루프가 DB 응답을 기다리면 그 루프가 담당한 다른 연결의 처리도 늦어질 수 있다. 필요한 경우 별도 실행 자원으로 분리하되 큐 제한·거절·timeout과 문맥 전달을 함께 설계한다.

**30초 답변:** Blocking I/O는 준비를 기다리는 동안 호출 스레드를 대기시킬 수 있고, Non-Blocking I/O는 당장 처리 가능한 만큼만 수행하고 반환합니다. 여러 연결의 준비 상태를 다루더라도 핸들러 안의 blocking 호출이 자동으로 없어지는 것은 아닙니다.

**주의할 오답:** Non-Blocking I/O를 쓰면 CPU와 모든 핸들러가 항상 쉬지 않고 실행됩니다.

</details>

관련: [[01-Java-Core/051-Process-vs-Thread|051 스레드와 CPU]], [[01-Java-Core/058-Thread-Pool|058 실행 자원 분리]]. 확장할 번호: `247 File I/O vs NIO`.

## 면접 답변 압축

답변은 먼저 질문받은 개념을 한두 문장으로 설명하고 필요할 때 원리와 한계를 덧붙이겠습니다. 객체 동등성과 해시 계약, 메서드의 안전성과 복합 작업의 원자성을 구분합니다. 공유가 필요하지 않으면 지역 객체를 쓰고, 공유 변경에는 보장 범위에 맞는 도구를 선택합니다. 컬렉션과 스레드 풀은 데이터 접근 방식과 수용량을 기준으로 판단합니다. 성능은 무조건 빠르거나 느리다고 단정하지 않고 어떤 비용이 생기는지 설명합니다. 실제 경험을 묻는 질문에는 사용한 이유와 겪은 문제를 말하되 경험하지 않은 운영 상황을 만들어 답하지 않겠습니다.

## 복습 연결

다음 문제집: [[06-JVM/JVM-Production-Interview|JVM·운영 꼬리 질문 면접]]. 아직 본문이 없는 번호는 학습 연결용이며 이 문제집 수정으로 작성 상태를 변경하지 않는다.

## 자료와 검증 범위

질문의 단계적 전개 형식은 [F-Lab 1편](https://f-lab.kr/blog/java-backend-interview-1)과 [2편](https://f-lab.kr/blog/java-backend-interview-2)을 참고했다. 상황과 질문, 답변은 이 핸드북의 학습 목적에 맞게 새로 작성했다. 참고 글은 질문 형식의 출처이며 아래 기술 답변의 유일한 근거로 사용하지 않는다.

- B01~B02: [Object 계약](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/Object.html), [ConcurrentHashMap](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html)
- B03/B06: [StringBuffer](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/StringBuffer.html), [JLS 17](https://docs.oracle.com/javase/specs/jls/se17/html/jls-17.html)
- B04: [ThreadPoolExecutor](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html)
- B05: [PrintStream](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/io/PrintStream.html)
- B07: [ArrayList API](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/util/ArrayList.html), [OpenJDK 17 GA ArrayList 구현](https://github.com/openjdk/jdk/blob/jdk-17-ga/src/java.base/share/classes/java/util/ArrayList.java)
- B08: [Selector](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/nio/channels/Selector.html)

실제 서비스 벤치마크나 로그를 수집한 결과가 아니다. 구현별 수치나 측정하지 않은 성능 개선율은 답으로 정하지 않았다.
