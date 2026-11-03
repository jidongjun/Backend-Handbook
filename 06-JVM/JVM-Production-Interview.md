# JVM·운영 꼬리 질문 면접

> 상태: 초안. Java 17과 HotSpot을 기본으로 한다. A01~A08은 이 문제집 안의 식별자다. 실제 기업의 기출이나 출제 빈도 통계가 아니라 기본 설명에서 더 깊게 이어갈 수 있도록 작성한 연습 질문이다.

## 연습 방법과 깊이

A01~A06에서는 GC·메모리·JIT의 기본 원리와 사용해본 진단 도구를 먼저 설명한다. Q1에 30~60초로 답하고 답변에서 이어질 수 있는 Q2~Q4를 연습한다. 도구를 써본 적이 없다면 사용 경험을 만들지 말고 알고 있는 역할과 확인 방법을 말한다.

A07의 TLAB·최적화와 A08의 클래스 로딩 상세는 선택 심화다. 모든 지원자에게 같은 깊이를 요구하는 기준으로 삼지 않는다. 지원 직무나 자신의 이력서에 해당 경험을 적었다면 더 깊게 준비한다.

## A01. GC가 있는 Java에서도 메모리 누수가 생길 수 있나요?

1. **Q1 기본:** GC는 어떤 객체를 회수하나요? 개발자가 필요 없다고 생각한 객체를 모두 지워주나요?
2. **Q2 꼬리:** 객체 두 개가 서로를 참조하고 있으면 GC가 회수하지 못하나요?
3. **Q3 꼬리:** static Map에 데이터를 계속 넣고 삭제하지 않으면 GC가 알아서 해결해주나요?
4. **Q4 꼬리:** 메모리 누수가 의심되면 어떤 자료를 보고 참조가 남은 위치를 찾겠습니까?

검색 키워드: GC roots, reachability, 순환 참조, Heap dump, retained size

<details>
<summary>답변·판단 기준 펼치기</summary>

**A1.** GC는 도달 가능성 등을 기준으로 회수 가능성을 판단한다. 업무상 필요가 끝났어도 살아 있는 경로에서 참조한다면 임의로 지울 수 없다. 명시적 free를 하지 않는 것과 객체 수명에 신경 쓰지 않아도 되는 것은 다르다.

**A2.** 서로 참조한다는 이유만으로 회수 불가능한 것은 아니다. 그 묶음이 GC root에서 도달 가능한지를 본다. 참조 횟수가 0인지만 세는 방식으로 Java GC를 설명하지 않는다.

**A3.** 강한 참조로 연결된 항목은 보관된다. Map의 용량·만료·삭제 정책을 설계해야 한다. 크기가 늘었다는 사실만으로 누수라고 단정하지 말고 정상 캐시의 상한과 장기 점유 추이를 구분한다.

**A4.** 부하와 GC 이후 점유 추이를 확인하고 필요하면 Heap dump에서 큰 보관 객체와 GC root까지의 참조 경로를 분석한다. 객체 생성 위치와 불필요한 보관을 지속한 위치가 다를 수 있다. 운영 수집 비용과 민감정보도 고려한다.

**30초 답변:** GC는 업무에서 필요 없어진 객체를 자동으로 판단하지 않고 도달 가능한 참조 관계를 기준으로 회수합니다. 사용이 끝나도 Map 등에 참조가 남으면 보관될 수 있어 객체 수명과 제거 정책을 관리해야 합니다.

**주의할 오답:** 순환 참조가 있으면 Java GC는 무조건 회수하지 못합니다.

</details>

관련: [[01-Java-Core/037-ConcurrentHashMap|037 Map과 메모리 보관]]. 확장할 번호: `211 GC`, `212 GC Roots`, `342 장애 사례`.

## A02. OutOfMemoryError가 나면 무엇부터 확인하나요?

1. **Q1 기본:** OutOfMemoryError와 StackOverflowError는 어떤 차이가 있나요?
2. **Q2 꼬리:** OutOfMemoryError가 나면 Xmx를 늘리는 것이 항상 해결책인가요?
3. **Q3 꼬리:** Heap 부족이 의심된다면 Heap dump로 무엇을 볼 수 있고, 미리 어떻게 준비할 수 있나요?
4. **Q4 꼬리:** 프로세스가 이미 종료된 뒤에도 jcmd로 Heap dump를 받을 수 있나요? 컨테이너의 메모리 강제 종료도 같은 방식으로 준비하면 되나요?

검색 키워드: OOME 원인 영역, StackOverflowError, Xmx, HeapDumpOnOutOfMemoryError, 외부 종료

<details>
<summary>답변·판단 기준 펼치기</summary>

**A1.** OutOfMemoryError는 필요한 메모리 자원을 확보하지 못한 경우에 나타날 수 있으며 Heap만의 문제는 아니다. StackOverflowError는 보통 너무 깊은 호출 등으로 스택이 부족할 때 발생한다. 스레드 생성용 native 자원 부족과 재귀 호출의 스택 초과를 구분한다.

**A2.** Heap이 원인이고 정상적인 데이터 수요가 예산을 넘었다면 증설이 도움이 될 수 있다. 무한 보관, direct/native 메모리, metaspace나 스레드 자원 문제라면 Xmx 증가가 해결하지 못하거나 전체 메모리 여유를 줄일 수 있다. 오류 메시지와 실제 영역을 먼저 본다.

**A3.** Java 객체의 구성과 보관 참조 경로를 분석할 수 있다. 지원되는 OOME 상황에 대비해 HeapDumpOnOutOfMemoryError와 저장 위치를 준비할 수 있으나 공간·권한 부족으로 실패할 수도 있다. 실행 중 수집은 대상 JVM의 도구 지원과 영향도를 확인한다.

**A4.** 종료된 프로세스에는 jcmd를 보낼 수 없어 사전 자료가 필요하다. 외부 메모리 강제 종료는 JVM이 dump를 남길 기회를 주지 않을 수 있다. JVM OOME와 OS/컨테이너 종료 이벤트를 구분하고 로그·메모리 지표를 함께 확보한다.

**30초 답변:** OutOfMemoryError에서는 메시지와 지표로 어느 자원이 부족했는지 먼저 확인합니다. Heap dump와 종료 이벤트를 준비하되 Xmx가 전체 프로세스 메모리는 아니며 모든 종료에서 dump가 남는 것도 아닙니다.

**주의할 오답:** OOM이면 Heap만 늘리고, 종료된 뒤 dump를 받으면 됩니다.

</details>

관련: [[01-Java-Core/051-Process-vs-Thread|051 Heap 외 메모리]]. 확장할 번호: `202 Runtime Data Area`, `203 Heap`, `205 Metaspace`.

## A03. GC를 선택하거나 튜닝할 때 무엇을 기준으로 보나요?

1. **Q1 기본:** GC는 개발자에게 어떤 이점을 주고, 실행 성능에는 어떤 비용을 만들 수 있나요?
2. **Q2 꼬리:** G1이 Heap을 region으로 나누면 어떤 회수 전략을 사용할 수 있나요?
3. **Q3 꼬리:** G1의 pause 목표를 설정하면 그 시간보다 긴 정지나 요청 지연은 없어지나요?
4. **Q4 꼬리:** GC 문제를 의심한다면 설정을 바꾸기 전에 어떤 증거를 확인하겠습니까?

검색 키워드: GC trade-off, G1 region, STW, soft pause target, GC log

<details>
<summary>답변·판단 기준 펼치기</summary>

**A1.** 직접 메모리 해제를 관리하는 부담을 줄이지만 회수 작업에 CPU와 메모리가 들며 일부 단계는 애플리케이션 스레드를 정지시킬 수 있다. 지연·처리량·메모리 사용 사이의 균형을 본다. GC가 있는 모든 지연이 GC 탓인 것은 아니다.

**A2.** 일부 region을 회수 대상으로 선택해 작업량과 회수 효과를 조절할 수 있다. G1도 논리적인 young/old 구분과 STW 단계를 가진다. region을 사용한다고 모든 회수를 동시 수행하거나 자원 제약이 사라지는 것은 아니다.

**A3.** pause 목표는 hard deadline이 아니다. 요청 지연에는 큐, 락, CPU와 외부 I/O도 포함된다. 목표를 더 짧게 하면 다른 비용이나 회수 빈도에 영향을 줄 수 있어 숫자 하나만으로 성능 향상을 단정하지 않는다.

**A4.** GC 로그에서 정지 시간·빈도, 할당률과 회수 후 점유를 보고 요청 지연과 시간대를 맞춘다. CPU 제한과 live set을 함께 확인한다. 변경이 필요하면 같은 부하에서 지연·처리량과 메모리 여유를 비교하고 회귀 시 되돌릴 기준을 둔다.

**30초 답변:** GC 선택과 튜닝은 정지 시간만 줄이는 작업이 아니라 지연·처리량·메모리의 균형을 맞추는 일입니다. G1의 pause 목표도 상한 보장은 아니므로 실제 GC 로그와 서비스 지연을 연결해 판단하겠습니다.

**주의할 오답:** G1은 region을 사용하므로 STW나 튜닝 검토가 필요 없습니다.

</details>

관련: 확장할 번호: `211 GC 개요`, `215 G1 GC`, `220 JVM 튜닝`.

## A04. 바이트코드를 실행하는데 JIT 컴파일러가 왜 필요한가요?

1. **Q1 기본:** Java 소스를 컴파일했는데 JVM에서 다시 컴파일한다는 것은 어떤 의미인가요?
2. **Q2 꼬리:** HotSpot에서 인터프리터와 JIT는 어떻게 함께 사용되나요? C1과 C2도 아는 범위에서 설명해보세요.
3. **Q3 꼬리:** 반복 호출 후 빨라지면 그 이유를 무조건 JIT라고 말할 수 있나요?
4. **Q4 꼬리:** 짧은 코드를 한 번 실행해 측정한 시간으로 성능을 비교하면 어떤 점이 부정확할까요?

검색 키워드: javac와 JIT, interpreter, tiered compilation, warmup, JMH

<details>
<summary>답변·판단 기준 펼치기</summary>

**A1.** javac가 만드는 바이트코드와 JIT가 런타임에 만드는 네이티브 코드는 대상이 다르다. 실행 정보를 이용해 자주 쓰는 코드를 최적화할 수 있다. 소스 컴파일 완료가 실행 환경별 최적화 완료를 의미하지 않는다.

**A2.** HotSpot은 해석 실행과 프로파일 정보를 활용해 네이티브 컴파일을 진행할 수 있다. 대표적인 계층형 구성에서 C1과 C2는 컴파일 비용·프로파일링·최적화 수준의 균형에 역할이 있다. 모든 메서드가 반드시 같은 순서를 거쳐 같은 시점에 최적화된다고 단정하지 않는다.

**A3.** 클래스 초기화, 캐시, 연결 풀, DNS/TLS 등도 영향을 줄 수 있다. 워밍업이라는 현상과 그 원인을 구분하고 필요하면 컴파일·프로파일 자료를 함께 본다.

**A4.** 워밍업, 측정 오차, 상수 접기와 사용하지 않은 계산의 제거가 결과에 영향을 줄 수 있다. JMH 같은 도구로 입력과 결과 소비·독립 실행을 설계한다. 시작 성능과 정상 상태 성능은 별도 목표로 측정한다.

**30초 답변:** javac는 소스를 바이트코드로 만들고 JIT는 런타임 정보에 맞춰 일부 코드를 네이티브 코드로 최적화합니다. 성능 비교에서는 초기화와 워밍업, 계산 제거 효과를 구분하고 실제 조건에 맞춰 측정해야 합니다.

**주의할 오답:** 컴파일 언어이므로 실행 중에는 해석이나 추가 컴파일을 하지 않습니다.

</details>

관련: [[01-Java-Core/003-Java-Compilation-Process|003 컴파일 과정]], [[01-Java-Core/004-Class-File-and-Bytecode|004 바이트코드]]. 확장할 번호: `210 JIT`.

## A05. APM은 코드를 직접 수정하지 않고 어떻게 실행 시간을 수집하나요?

1. **Q1 기본:** 사용해본 APM이나 모니터링 도구가 있나요? 없다면 Java에서 호출 시간을 수집할 방법을 설명해보세요.
2. **Q2 꼬리:** JVM 시작 옵션의 javaagent는 어떤 역할을 하나요?
3. **Q3 꼬리:** 바이트코드 계측과 Spring의 프록시 기반 AOP는 관측하는 범위가 항상 같나요?
4. **Q4 꼬리:** 비동기 작업의 추적이 끊기면 어떤 점을 확인하겠습니까?

검색 키워드: APM 사용 경험, javaagent, premain, instrumentation, trace context

<details>
<summary>답변·판단 기준 펼치기</summary>

**A1.** 사용 경험이 있으면 실제로 확인했던 요청·DB 호출·오류 정보를 먼저 말한다. 원리 예로는 Java agent를 통한 바이트코드 계측이 있다. 모든 APM 제품과 기능이 같은 방식으로 구현된다고 단정하지 않는다.

**A2.** Java 17에서 시작 agent는 premain 등을 통해 Instrumentation을 받아 transformer를 등록할 수 있다. 클래스 로딩 시점 등의 바이트코드를 바꿔 관측 지점을 추가할 수 있다. 이미 로드된 클래스의 재변환은 지원 여부와 제약이 있다.

**A3.** 프록시를 통과하는 호출을 다루는 방식과 클래스 바이트코드의 지점을 바꾸는 방식은 범위와 제약이 다르다. 프록시 자기 호출 문제를 모든 계측에 그대로 적용하지 않는다. agent에도 지원 대상·버전과 추가 비용이 있다.

**A4.** 실제 실행 executor, 지원 통합, sampling과 trace context 전파를 확인한다. 관측 코드를 삽입하는 일과 다른 스레드의 실행을 같은 요청으로 연결하는 일은 별개다. 수동 전파가 필요하면 작업 종료 후 문맥 정리도 포함한다.

**30초 답변:** APM은 agent 계측 등으로 호출 전후의 관측 지점을 만들 수 있습니다. 실제 지원 범위와 비용은 제품에 따라 다르며 비동기 추적에는 스레드 경계의 요청 문맥 전파도 필요합니다.

**주의할 오답:** agent만 붙이면 모든 메서드와 비동기 작업이 자동으로 완전하게 추적됩니다.

</details>

관련: [[01-Java-Core/004-Class-File-and-Bytecode|004 바이트코드]], [[01-Java-Core/058-Thread-Pool|058 실행 경계]]. 확장할 번호: `298 Observability`.

## A06. Java 서비스가 느릴 때 어떤 자료부터 확인하나요?

1. **Q1 기본:** 응답이 느리다는 연락을 받으면 원인을 좁히기 위해 무엇부터 보겠습니까?
2. **Q2 꼬리:** Thread dump와 Heap dump는 각각 어떤 문제를 확인하는 자료인가요?
3. **Q3 꼬리:** JMX 지표와 JFR은 각각 어떤 정보를 얻는 데 사용할 수 있나요?
4. **Q4 꼬리:** CPU가 낮게 나온다면 애플리케이션에는 문제가 없다고 말할 수 있나요?

검색 키워드: 응답 지연, thread dump, Heap dump, JMX, JFR, 대기

<details>
<summary>답변·판단 기준 펼치기</summary>

**A1.** 발생 시각, 영향 범위, 지연 분포·오류율과 최근 변경을 확인한다. CPU·GC·풀·DB·외부 호출 자료로 느려진 구간을 좁힌다. 근거 없이 JVM 튜닝이나 DB 문제로 먼저 확정하지 않는다.

**A2.** Thread dump는 순간의 실행·대기 스택과 락 관계, Heap dump는 객체 구성과 보관 참조 경로를 보는 데 유용하다. 목적에 맞게 선택하고 운영 중 수집 비용도 확인한다.

**A3.** JMX는 관리용 MBean의 지표·연산을 노출하고 수집하는 데 활용할 수 있다. JFR은 설정된 실행 이벤트의 시간적 분석에 쓴다. 요청 전체의 완전한 trace가 자동 생긴다는 뜻은 아니며 설정·기간·임계값에 따른 관측 한계가 있다.

**A4.** 락, 큐, DB connection이나 외부 I/O를 기다리면 CPU가 낮아도 응답은 느릴 수 있다. 전체 평균과 특정 인스턴스·코어의 상태도 구분한다. 여러 시점의 스택과 같은 시간대 지표를 함께 보며 단일 자료만으로 결론 내리지 않는다.

**30초 답변:** 먼저 발생 범위와 시각을 맞추고 CPU·GC·풀·DB·외부 호출 중 느려진 구간을 좁히겠습니다. 실행과 대기는 thread dump와 JFR, 객체 보관은 Heap dump처럼 가설에 맞는 자료를 선택하겠습니다.

**주의할 오답:** CPU가 낮으면 스레드나 애플리케이션 문제일 수 없습니다.

</details>

관련: [[01-Java-Core/051-Process-vs-Thread|051 thread dump]], [[01-Java-Core/065-synchronized|065 락 경합]]. 확장할 번호: `140 Actuator`, `298 Observability`, `342 장애 사례`.

## A07. 선택 심화: new로 객체를 만들 때 TLAB은 어떤 역할을 하나요?

1. **Q1 기본:** 객체를 만들 때 메모리는 어디에 할당되나요? 소스의 new가 항상 실제 객체 할당으로 남나요?
2. **Q2 꼬리:** TLAB은 스레드의 stack인가요, Heap의 일부인가요? 왜 스레드별 영역을 두나요?
3. **Q3 꼬리:** TLAB을 쓰면 객체 할당의 동기화·초기화·회수 비용이 모두 없어지나요?
4. **Q4 꼬리:** Escape Analysis와 Scalar Replacement를 모든 지역 객체의 stack 할당이라고 설명해도 되나요?

검색 키워드: TLAB, Heap allocation, escape analysis, scalar replacement

<details>
<summary>답변·판단 기준 펼치기</summary>

**A1.** 일반적으로 객체와 배열은 Heap 할당 대상으로 설명하지만 HotSpot 최적화로 일부 할당이 제거될 수 있다. 소스 수준 객체 생성과 최적화 후 실제 동작을 구분한다. 모든 JVM의 실제 배치를 하나로 단정하지 않는다.

**A2.** TLAB은 스레드별로 사용하는 Heap 할당 영역이다. 일반적인 작은 객체의 할당에서 공유 할당 지점의 경합을 줄이는 데 도움을 준다. stack과 같은 의미가 아니고 모든 객체가 그 안에서만 할당되는 것도 아니다.

**A3.** 빠른 경로가 있어도 버퍼 보충·영역 밖 할당, 객체 초기화와 이후 회수 비용은 남는다. collector와 실행 조건도 영향을 준다. new의 개수만으로 병목을 단정하지 않는다.

**A4.** 일부 객체를 scalar 값으로 대체하거나 동기화를 제거할 수 있는 최적화와 일반적인 stack 객체 할당은 다르다. 지역 변수라는 사실만으로 최적화를 보장하지 않으며 인라이닝과 탈출 여부 등 실행 조건을 봐야 한다.

**30초 답변:** TLAB은 작은 객체 할당의 경합을 줄이기 위해 스레드별로 사용하는 Heap 영역입니다. 할당의 모든 비용을 없애는 것은 아니며, JIT가 일부 객체 할당을 제거하는 최적화와도 구분해야 합니다.

**주의할 오답:** 지역 객체는 모두 stack에 생기므로 Heap과 GC에 영향을 주지 않습니다.

</details>

관련: 확장할 번호: `203 Heap`, `210 JIT`, `219 Escape Analysis`. 기본 GC·메모리 설명이 안정된 뒤 보는 선택 심화다.

## A08. 선택 심화: ClassLoader는 어떤 역할을 하나요?

1. **Q1 기본:** JVM에서 ClassLoader는 무엇을 하며 클래스 초기화와는 어떤 차이가 있나요?
2. **Q2 꼬리:** 클래스 이름이 같으면 언제나 같은 타입인가요?
3. **Q3 꼬리:** 일반적인 부모 위임 방식은 왜 사용하나요? 모든 환경에서 동일한 순서로만 로딩되나요?
4. **Q4 꼬리:** 클래스는 언제 언로드될 수 있나요? Metaspace가 증가하면 어떤 참조도 확인해야 하나요?

검색 키워드: class loading·linking·initialization, defining ClassLoader, parent delegation, class unloading

<details>
<summary>답변·판단 기준 펼치기</summary>

**A1.** ClassLoader는 클래스의 바이너리 표현을 찾아 읽고 정의하는 로딩 과정에 관여한다. static 초기화 실행까지 로딩과 같은 한 단계라고 뭉뚱그리지 않는다. 링크와 초기화의 역할도 구분한다.

**A2.** 이름만으로 충분하지 않으며 defining ClassLoader도 타입 식별에 관여한다. 같은 이름을 서로 다른 loader가 정의하면 다른 타입으로 다뤄질 수 있다. 실제 클래스 로딩 구조가 있는 경우에 적용해 설명한다.

**A3.** 일반적인 ClassLoader 구현은 먼저 부모에 위임하는 방식으로 공유되는 타입의 일관성 등에 도움을 준다. 사용자 정의 loader나 컨테이너의 정책은 달라질 수 있으므로 모든 시스템에 절대적인 순서라고 답하지 않는다.

**A4.** defining loader의 회수 가능성과 관련 객체의 도달 가능성을 봐야 하며 즉시 언로드를 보장하지 않는다. 오래 사는 스레드의 context ClassLoader, 레지스트리나 ThreadLocal 값 등이 이전 loader의 객체를 붙잡는지 확인한다. Heap 참조와 Metaspace 문제는 연결될 수 있다.

**30초 답변:** ClassLoader는 클래스 정의를 가져오는 역할을 하며 로딩·링크·초기화를 구분해서 설명해야 합니다. 클래스의 타입 식별과 언로딩에는 loader도 관여하므로 메타데이터 증가가 지속되면 참조 보관 경로까지 확인합니다.

**주의할 오답:** 클래스 이름만 같으면 언제나 같은 타입이고 변수 하나를 null로 만들면 즉시 언로드됩니다.

</details>

관련: [[01-Java-Core/001-Java-Architecture|001 Java 아키텍처]], [[01-Java-Core/003-Java-Compilation-Process|003 실행 과정]]. 확장할 번호: `205 Metaspace`, `207 ClassLoader`.

## 면접 답변 압축

JVM 질문에는 먼저 객체 회수, 실행과 메모리 영역의 기본 원리를 설명하겠습니다. GC가 있어도 불필요한 참조를 보관하면 메모리 문제가 남으며 Xmx만으로 전체 프로세스 예산을 판단할 수는 없습니다. JIT는 런타임 정보를 이용한 최적화이므로 시작 성능과 정상 상태의 성능도 구분합니다. 진단 도구는 이름을 나열하기보다 어떤 문제를 확인하려고 사용했는지 설명하겠습니다. 실제 경험을 묻는다면 상황과 확인한 근거를 답하고, 사용하지 않은 도구의 결과나 개선율은 만들지 않겠습니다. 선택 심화는 기본 답변을 충분히 설명한 뒤 필요한 범위에서 이어가겠습니다.

## 진단 명령을 답할 때 확인할 것

아래는 Java 17 도구와 옵션의 용도를 확인하는 예시다. 이 문서 작성 중 실제 서비스에 실행한 명령은 아니다. PID·권한·출력 경로·가용 공간을 확인하고 대상 JVM의 `jcmd <pid> help`로 지원 여부와 영향도를 먼저 확인한다.

| 명령/옵션 | 목적 | 주의 |
|---|---|---|
| `jcmd <pid> Thread.print -l` | 스레드와 락 정보 | 순간 스냅샷이며 반복 비교 필요 |
| `jcmd <pid> GC.heap_dump <path>` | 객체/참조 분석용 dump | 높은 영향도·큰 파일·민감정보 가능 |
| `jcmd <pid> VM.native_memory summary` | NMT 범주 조회 | 시작 시 NMT 활성화 필요, RSS 전체와 동일하지 않음 |
| `-XX:NativeMemoryTracking=summary` | HotSpot native 메모리 추적 | 추가 비용을 확인하고 활성화 |
| `-XX:+HeapDumpOnOutOfMemoryError` | 지원되는 OOME 상황의 dump 준비 | OS 강제 종료를 포함한 모든 실패에서 보장되지 않음 |
| `-Xlog:gc*` | GC 진단 로그 | 저장 위치·회전·보존 정책 필요 |

## 복습 연결

선수 문제집: [[01-Java-Core/Java-Deep-Dive-Interview|Java 기본·동시성 꼬리 질문 면접]]. 아직 본문이 없는 번호는 확장 학습 연결용이며 작성 상태를 변경하지 않는다.

## 자료와 검증 범위

질문의 단계적 전개 형식은 [F-Lab 1편](https://f-lab.kr/blog/java-backend-interview-1)과 [2편](https://f-lab.kr/blog/java-backend-interview-2)을 참고했다. 상황·질문·답변은 새로 구성했으며 아래 공식 자료로 Java 17 기준의 기술적 경계를 확인했다.

- A01/A08: [ClassLoader](https://docs.oracle.com/en/java/javase/17/docs/api/java.base/java/lang/ClassLoader.html), [JVMS 타입 식별](https://docs.oracle.com/javase/specs/jvms/se17/html/jvms-5.html#jvms-5.3), [MemoryMXBean](https://docs.oracle.com/en/java/javase/17/docs/api/java.management/java/lang/management/MemoryMXBean.html), [JLS 클래스 언로딩](https://docs.oracle.com/javase/specs/jls/se17/html/jls-12.html#jls-12.7)
- A02/진단 명령: [java 실행 옵션](https://docs.oracle.com/en/java/javase/17/docs/specs/man/java.html), [jcmd](https://docs.oracle.com/en/java/javase/17/docs/specs/man/jcmd.html), [NMT](https://docs.oracle.com/en/java/javase/17/vm/native-memory-tracking.html)
- A03: [G1 GC 공식 가이드](https://docs.oracle.com/en/java/javase/17/gctuning/garbage-first-g1-garbage-collector1.html)
- A04/A07: [HotSpot 성능 최적화](https://docs.oracle.com/en/java/javase/17/vm/java-hotspot-virtual-machine-performance-enhancements.html), [OpenJDK JMH](https://github.com/openjdk/jmh), [Java 17 Troubleshooting Guide: TLAB 할당](https://docs.oracle.com/en/java/javase/17/troubleshoot/troubleshooting-guide.pdf)
- A05: [java.lang.instrument](https://docs.oracle.com/en/java/javase/17/docs/api/java.instrument/java/lang/instrument/package-summary.html), [Instrumentation](https://docs.oracle.com/en/java/javase/17/docs/api/java.instrument/java/lang/instrument/Instrumentation.html)
- A06: [JFR API 가이드](https://docs.oracle.com/en/java/javase/17/jfapi/flight-recorder-api-programmers-guide.pdf), [java.lang.management](https://docs.oracle.com/en/java/javase/17/docs/api/java.management/java/lang/management/package-summary.html)

실제 운영 dump, JFR 또는 벤치마크를 수집한 결과는 아니다. 명령의 지원 여부와 비용은 실제 대상 JVM과 환경에서 다시 확인한다.
