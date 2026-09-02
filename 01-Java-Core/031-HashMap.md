# HashMap

> `HashMap`은 Java에서 가장 많이 사용하는 해시 기반 `Map` 구현체다. Key의 `hashCode()`로 저장 위치를 빠르게 찾고, 같은 위치에 여러 Key가 모이면 `equals()`로 최종 Key를 비교한다. 평균적으로 `put`, `get`, `remove`가 O(1)에 가깝지만, 해시 품질, 충돌, resize, Key 불변성, 동시성 사용 방식에 따라 운영 장애로 이어질 수 있는 핵심 컬렉션이다.

---

## 1. HashMap을 한 문장으로 설명하면

`HashMap`은 Key를 해시 값으로 배열의 버킷에 분산 저장하고, 조회 시 같은 해시 위치 안에서 `equals()`로 실제 Key를 찾는 자료구조다.

중요한 점은 `HashMap`이 단순 배열도 아니고 단순 리스트도 아니라는 것이다. 내부적으로는 배열을 기본 저장 공간으로 사용하고, 같은 버킷에 여러 Entry가 모이면 연결 리스트 또는 트리 구조로 관리한다.

---

## 2. HashMap이 해결하는 문제

배열은 인덱스를 알면 빠르게 접근할 수 있지만, Key가 `String`, `UserId`, `OrderNo` 같은 객체라면 직접 인덱스로 쓸 수 없다. 리스트는 순차 탐색이 필요해서 데이터가 많아질수록 느려진다.

`HashMap`은 Key 객체에서 정수 해시 값을 만들고, 그 값을 배열 인덱스로 바꾸어 빠르게 접근한다.

```java
import java.util.HashMap;
import java.util.Map;

public class HashMapBasic {
    public static void main(String[] args) {
        Map<String, Integer> scores = new HashMap<>();

        scores.put("kim", 90);
        scores.put("lee", 80);

        Integer score = scores.get("kim");
        System.out.println(score); // 90
    }
}
```

사용자는 `scores.get("kim")`처럼 Key로 값을 찾지만, 내부에서는 Key의 해시 값을 이용해 후보 위치를 좁힌다.

---

## 3. 내부 구조

`HashMap`은 개념적으로 다음 구조를 가진다.

```text
HashMap
└── table: Node<K, V>[]
    ├── bucket 0
    ├── bucket 1 -> Node -> Node
    ├── bucket 2
    └── bucket n -> TreeNode ...
```

각 Entry는 대략 다음 정보를 가진다.

```text
hash
key
value
next
```

- `hash`: Key의 해시 값을 보정한 값
- `key`: 저장된 Key
- `value`: 저장된 Value
- `next`: 같은 버킷의 다음 노드

Java 8 이후의 `HashMap`은 충돌이 너무 많아지면 같은 버킷의 연결 리스트를 Red-Black Tree 기반 구조로 바꿀 수 있다. 이 동작을 treeification이라고 한다.

---

## 4. put 동작 흐름

`put(key, value)`는 대략 다음 순서로 동작한다.

1. Key의 `hashCode()`를 호출한다.
2. 해시 값을 보정한다.
3. 현재 테이블 크기에 맞는 버킷 인덱스를 계산한다.
4. 해당 버킷이 비어 있으면 새 노드를 넣는다.
5. 이미 노드가 있으면 같은 Key인지 `equals()`로 비교한다.
6. 같은 Key가 있으면 Value를 교체한다.
7. 같은 Key가 없으면 버킷 체인 뒤에 새 노드를 추가한다.
8. 크기가 임계값을 넘으면 resize를 수행한다.

```java
import java.util.HashMap;
import java.util.Map;

Map<String, String> map = new HashMap<>();

map.put("A", "first");
map.put("A", "second");

System.out.println(map.size());   // 1
System.out.println(map.get("A")); // second
```

같은 Key를 다시 넣으면 Entry가 추가되는 것이 아니라 기존 Value가 교체된다. 여기서 같은 Key인지 판단하는 기준은 `hashCode()`와 `equals()`의 조합이다.

---

## 5. get 동작 흐름

`get(key)`는 대략 다음 순서로 동작한다.

1. Key의 `hashCode()`를 호출한다.
2. 해시 값을 보정한다.
3. 버킷 인덱스를 계산한다.
4. 버킷 첫 노드의 hash와 Key를 비교한다.
5. 일치하지 않으면 같은 버킷의 다음 노드를 탐색한다.
6. 트리 구조라면 트리 탐색으로 후보를 찾는다.
7. 일치하는 Key가 없으면 `null`을 반환한다.

```java
String value = map.get("A");
```

이 한 줄은 단순해 보이지만, 내부적으로는 해시 계산, 인덱스 계산, Key 비교가 함께 일어난다.

---

## 6. 해시 값과 버킷 인덱스

`HashMap`의 테이블 크기는 일반적으로 2의 거듭제곱으로 관리된다. 그러면 나머지 연산 대신 비트 연산으로 인덱스를 빠르게 계산할 수 있다.

```text
index = (table.length - 1) & hash
```

테이블 길이가 16이라면 인덱스는 0부터 15까지다.

```text
hash:  10110110
n - 1: 00001111
index: 00000110
```

이 방식은 빠르지만, 하위 비트 품질이 나쁘면 특정 버킷에 데이터가 몰릴 수 있다. 그래서 `HashMap`은 Key의 `hashCode()`를 그대로 쓰지 않고 상위 비트와 하위 비트를 섞는 보정 과정을 거친다.

---

## 7. 해시 충돌

해시 충돌은 서로 다른 Key가 같은 버킷 인덱스로 배치되는 상황이다.

```java
import java.util.Objects;

final class UserKey {
    private final long id;
    private final String tenant;

    UserKey(long id, String tenant) {
        this.id = id;
        this.tenant = tenant;
    }

    @Override
    public boolean equals(Object o) {
        if (this == o) {
            return true;
        }
        if (!(o instanceof UserKey other)) {
            return false;
        }
        return id == other.id && Objects.equals(tenant, other.tenant);
    }

    @Override
    public int hashCode() {
        return Objects.hash(id, tenant);
    }
}
```

충돌 자체는 잘못이 아니다. 해시는 정수이고 Key 공간은 훨씬 넓기 때문에 충돌은 언제든 가능하다. 중요한 것은 충돌이 지나치게 한쪽으로 몰리지 않도록 `hashCode()`를 잘 구현하는 것이다.

충돌이 많으면 한 버킷 안에서 비교해야 할 후보가 많아진다. 평균 O(1)에 가까운 조회가 최악에는 느려질 수 있다.

---

## 8. Treeification

Java 8 이후 `HashMap`은 한 버킷에 노드가 너무 많이 쌓이면 연결 리스트를 트리로 바꿀 수 있다.

대표 조건은 다음과 같다.

| 기준 | 의미 |
|---|---|
| `TREEIFY_THRESHOLD` | 한 버킷의 노드 수가 8 이상이면 트리화를 검토 |
| `MIN_TREEIFY_CAPACITY` | 테이블 크기가 64 이상일 때 트리화를 허용 |
| `UNTREEIFY_THRESHOLD` | 노드 수가 줄어 6 이하가 되면 다시 리스트화 가능 |

테이블이 아직 작다면 바로 트리화하지 않고 resize를 우선한다. 버킷이 몰린 원인이 테이블이 작아서인지, 해시 품질이 나빠서인지 구분해야 하기 때문이다.

Treeification은 최악의 충돌 상황을 완화하지만, `HashMap`을 아무렇게나 써도 된다는 뜻은 아니다. Key의 해시 품질과 동등성 계약은 여전히 중요하다.

---

## 9. Resize

`HashMap`은 저장된 Entry 수가 임계값을 넘으면 내부 테이블을 키운다.

기본적으로 다음 값이 중요하다.

| 항목 | 기본 개념 |
|---|---|
| Capacity | 내부 버킷 배열 크기 |
| Load Factor | 얼마나 찼을 때 늘릴지 결정하는 비율 |
| Threshold | `capacity * loadFactor` |

기본 load factor는 보통 `0.75`다. 예를 들어 capacity가 16이면 threshold는 12다. 13번째 Entry가 들어가는 시점에 resize가 일어날 수 있다.

Resize는 단순히 배열 크기만 키우는 작업이 아니다. 기존 Entry들을 새 테이블 위치로 재배치해야 한다. 그래서 대량 데이터를 넣을 때 초기 용량을 너무 작게 잡으면 여러 번 resize가 발생해 비용이 커질 수 있다.

```java
int expectedSize = 10_000;
Map<Long, String> cache = new HashMap<>(expectedSize * 4 / 3 + 1);
```

예상 크기를 알고 있다면 초기 용량을 적절히 지정해 불필요한 resize를 줄일 수 있다. 다만 무조건 크게 잡으면 메모리를 낭비한다.

---

## 10. null Key와 null Value

`HashMap`은 `null` Key를 하나 허용하고, `null` Value도 허용한다.

```java
Map<String, String> map = new HashMap<>();

map.put(null, "NULL_KEY");
map.put("A", null);

System.out.println(map.get(null)); // NULL_KEY
System.out.println(map.get("A"));  // null
```

하지만 `get()` 결과가 `null`이면 두 가지 가능성이 있다.

1. Key가 없다.
2. Key는 있는데 Value가 `null`이다.

그래서 구분이 필요하면 `containsKey()`를 함께 사용해야 한다.

```java
if (map.containsKey("A")) {
    String value = map.get("A");
}
```

실무에서는 `null` Value를 허용하면 의미가 흐려지는 경우가 많다. 캐시나 설정 Map에서는 `null` 대신 명시적인 상태 타입이나 Optional 처리 정책을 두는 편이 더 안전하다.

---

## 11. 순서 보장 없음

`HashMap`은 순서를 보장하지 않는다. 입력한 순서대로 순회된다고 기대하면 안 된다.

```java
Map<Integer, String> map = new HashMap<>();
map.put(3, "C");
map.put(1, "A");
map.put(2, "B");

for (Integer key : map.keySet()) {
    System.out.println(key);
}
```

출력 순서가 우연히 정렬된 것처럼 보일 수 있어도, 그것은 계약이 아니다. 순서가 필요하면 `LinkedHashMap`이나 `TreeMap`을 사용해야 한다.

| 구현체 | 순서 특징 |
|---|---|
| `HashMap` | 순서 보장 없음 |
| `LinkedHashMap` | 삽입 순서 또는 접근 순서 유지 가능 |
| `TreeMap` | Key 정렬 순서 유지 |

---

## 12. equals()와 hashCode() 계약

`HashMap`의 정확성은 Key의 `equals()`와 `hashCode()` 계약에 크게 의존한다.

핵심 계약은 다음과 같다.

- `equals()`가 true인 두 객체는 반드시 같은 `hashCode()`를 가져야 한다.
- `hashCode()`가 같다고 반드시 `equals()`가 true일 필요는 없다.
- Key의 동등성 기준 값은 Map에 넣은 뒤 바뀌면 안 된다.

```java
import java.util.HashMap;
import java.util.Map;

final class BadKey {
    private final String value;

    BadKey(String value) {
        this.value = value;
    }

    @Override
    public boolean equals(Object o) {
        return o instanceof BadKey other && value.equals(other.value);
    }
}

Map<BadKey, String> map = new HashMap<>();
map.put(new BadKey("A"), "value");

System.out.println(map.get(new BadKey("A"))); // null일 수 있다
```

`equals()`만 재정의하고 `hashCode()`를 재정의하지 않으면 논리적으로 같은 Key라도 다른 버킷을 찾을 수 있다.

---

## 13. Mutable Key 문제

`HashMap` Key는 불변 객체로 만드는 것이 안전하다.

```java
import java.util.HashMap;
import java.util.Map;
import java.util.Objects;

class MutableUserKey {
    private String email;

    MutableUserKey(String email) {
        this.email = email;
    }

    void changeEmail(String email) {
        this.email = email;
    }

    @Override
    public boolean equals(Object o) {
        return o instanceof MutableUserKey other && Objects.equals(email, other.email);
    }

    @Override
    public int hashCode() {
        return Objects.hash(email);
    }
}

Map<MutableUserKey, String> map = new HashMap<>();
MutableUserKey key = new MutableUserKey("a@example.com");

map.put(key, "user");
key.changeEmail("b@example.com");

System.out.println(map.get(key)); // null일 수 있다
```

저장된 위치는 예전 해시 기준인데, 조회할 때는 바뀐 해시 기준으로 찾기 때문이다. 이 문제는 테스트에서는 잘 안 보이다가 운영에서 캐시 미스, 중복 데이터, 권한 조회 실패 같은 형태로 나타날 수 있다.

---

## 14. HashMap과 동시성

`HashMap`은 스레드 안전하지 않다. 여러 스레드가 동시에 읽기만 하는 경우에는 상태 변화가 없으므로 큰 문제가 없을 수 있지만, 하나라도 구조 변경을 하면 안전하지 않다.

```java
import java.util.HashMap;
import java.util.Map;

class SharedCache {
    private final Map<String, String> cache = new HashMap<>();

    void put(String key, String value) {
        cache.put(key, value);
    }

    String get(String key) {
        return cache.get(key);
    }
}
```

위 객체가 Spring Singleton Bean으로 등록되고 여러 요청 스레드가 동시에 접근하면 문제가 생길 수 있다.

동시 접근이 필요하면 다음 선택지를 검토한다.

| 상황 | 선택지 |
|---|---|
| 읽기 전용 Map | 생성 후 불변 Map으로 공유 |
| 단순 동시 읽기/쓰기 | `ConcurrentHashMap` |
| 순서와 동시성 모두 필요 | 별도 락 또는 설계 재검토 |
| 작은 임계 구역 | `Collections.synchronizedMap()` 가능 |
| 캐시 정책 필요 | Caffeine 같은 전문 캐시 검토 |

`ConcurrentHashMap`도 Key의 `equals()`와 `hashCode()` 계약은 그대로 요구한다. 동시성 컬렉션을 쓴다고 잘못된 Key 설계가 해결되지는 않는다.

---

## 15. Fail-Fast Iterator

`HashMap`을 순회하는 중 구조가 바뀌면 `ConcurrentModificationException`이 발생할 수 있다.

```java
Map<String, Integer> map = new HashMap<>();
map.put("A", 1);
map.put("B", 2);

for (String key : map.keySet()) {
    if (key.equals("A")) {
        map.remove(key); // ConcurrentModificationException 가능
    }
}
```

순회 중 삭제가 필요하면 Iterator의 `remove()`를 사용하거나, 삭제할 Key를 따로 모은 뒤 순회가 끝난 후 제거한다.

```java
var iterator = map.keySet().iterator();
while (iterator.hasNext()) {
    String key = iterator.next();
    if (key.equals("A")) {
        iterator.remove();
    }
}
```

Fail-Fast는 버그를 빨리 드러내기 위한 장치이지 동시성 제어 장치가 아니다. 멀티스레드 환경의 안정성을 보장하지 않는다.

---

## 16. 성능을 볼 때 중요한 지점

`HashMap` 성능은 평균 O(1)이라는 문장만으로 끝나지 않는다.

| 지점 | 성능 영향 |
|---|---|
| Key의 `hashCode()` 품질 | 특정 버킷 쏠림 여부 |
| `equals()` 비용 | 충돌 시 비교 비용 |
| 초기 용량 | resize 횟수 |
| load factor | 시간과 메모리의 균형 |
| Entry 수 | 메모리 사용량과 GC 영향 |
| Key/Value 객체 크기 | 힙 점유량 |
| 순회 빈도 | 전체 capacity와 Entry 수의 영향 |

특히 Key의 `equals()`가 무겁다면 충돌이 적어도 비용이 커질 수 있다. 예를 들어 복잡한 리스트, 큰 문자열, 여러 필드를 깊게 비교하는 객체를 Key로 쓰면 조회 비용이 예상보다 커질 수 있다.

---

## 17. 운영 장애 시나리오

### 17.1 캐시 조회가 가끔 실패한다

원인 후보는 mutable key다. Key를 넣은 후 `hashCode()`에 쓰이는 필드가 바뀌면 다시 찾지 못할 수 있다.

대응은 Key를 불변 값 객체로 만들고, `equals()`와 `hashCode()` 기준 필드를 명확히 하는 것이다.

### 17.2 특정 요청에서 CPU가 튄다

원인 후보는 해시 충돌 집중 또는 비싼 `equals()`다. 외부 입력을 Key로 대량 저장하거나 특정 패턴의 Key가 몰리면 한 버킷 탐색 비용이 커질 수 있다.

대응은 Key 분포, Entry 수, 충돌 가능성, `equals()` 비용을 함께 확인하는 것이다.

### 17.3 메모리가 예상보다 많이 든다

`HashMap`은 Entry 객체, 배열, Key, Value를 모두 가진다. 큰 Map을 여러 개 만들거나 초기 용량을 과하게 잡으면 힙을 많이 쓴다.

대응은 Map 개수, Entry 수, 초기 capacity, 캐시 만료 정책, Value 크기를 점검하는 것이다.

### 17.4 운영 로그에서 순서가 달라진다

`HashMap` 순회 순서를 출력 순서로 기대했을 가능성이 있다. 순서가 의미라면 `LinkedHashMap` 또는 정렬된 구조를 써야 한다.

---

## 18. 실무 설계 기준

### 18.1 Key는 작고 불변인 값으로 만든다

좋은 Key는 다음 특징을 가진다.

- 불변이다.
- `equals()`와 `hashCode()`가 일관된다.
- 비교 비용이 과도하게 크지 않다.
- 도메인 의미가 분명하다.

```java
public record UserCacheKey(long tenantId, long userId) {
}
```

Record는 이런 단순 값 Key에 잘 맞는다. 다만 컴포넌트에 가변 객체가 들어가면 별도 방어가 필요하다.

### 18.2 대량 입력은 초기 용량을 고려한다

대량 데이터를 넣을 것이 분명하다면 초기 용량을 지정해 resize 비용을 줄인다.

```java
Map<Long, String> usersById = new HashMap<>(16_384);
```

하지만 실제 데이터가 적은데 지나치게 큰 capacity를 잡으면 메모리를 낭비하고 순회 비용도 늘 수 있다.

### 18.3 동시성 요구가 있으면 처음부터 다른 선택지를 검토한다

동시 읽기/쓰기가 필요하면 `HashMap`에 직접 락을 붙이기보다 `ConcurrentHashMap`, 불변 스냅샷, 캐시 라이브러리, 메시지 기반 설계를 먼저 검토한다.

---

## 19. HashMap vs Hashtable vs ConcurrentHashMap

| 항목 | HashMap | Hashtable | ConcurrentHashMap |
|---|---|---|---|
| 동시성 | 스레드 안전하지 않음 | 메서드 단위 동기화 | 동시 접근에 특화 |
| null 허용 | null Key 1개, null Value 허용 | null 불가 | null 불가 |
| 성능 | 단일 스레드에서 일반적으로 유리 | 오래된 동기화 비용 | 동시성 환경에서 유리 |
| 사용 권장 | 일반 Map 기본 선택 | 신규 코드에서 거의 비권장 | 공유 mutable Map 필요 시 |

현대 Java 코드에서 일반적인 기본 선택은 `HashMap`이고, 동시성이 필요하면 `ConcurrentHashMap`을 검토한다. `Hashtable`은 오래된 API와의 호환이 아니라면 새 코드에서 거의 선택하지 않는다.

---

## 20. 면접에서 자주 나오는 질문

### 질문 1. HashMap은 내부적으로 어떻게 동작하나요?

Key의 `hashCode()`로 해시 값을 만들고, 내부 배열의 버킷 인덱스를 계산한 뒤, 해당 버킷에서 `equals()`로 실제 Key를 찾는다. 같은 버킷에 여러 Entry가 들어가면 리스트 또는 트리 구조로 관리한다.

### 질문 2. HashMap의 평균 시간복잡도는 왜 O(1)인가요?

해시가 잘 분산되면 Key가 특정 버킷에 몰리지 않고, 버킷 인덱스로 후보를 바로 찾을 수 있기 때문이다. 하지만 충돌이 많거나 `equals()`가 비싸면 성능은 나빠질 수 있다.

### 질문 3. HashMap에서 hashCode와 equals는 어떤 관계인가요?

`hashCode()`는 후보 버킷을 찾는 데 쓰이고, `equals()`는 같은 버킷 안에서 실제 Key가 같은지 판단하는 데 쓰인다. `equals()`가 true인 두 객체는 반드시 같은 `hashCode()`를 반환해야 한다.

### 질문 4. HashMap은 왜 thread-safe하지 않나요?

내부 배열, 노드 연결, size, resize 같은 구조 변경 작업이 동기화 없이 수행되기 때문이다. 여러 스레드가 동시에 변경하면 데이터 유실, 조회 불일치, 예외 같은 문제가 생길 수 있다.

### 질문 5. HashMap resize는 왜 비용이 큰가요?

테이블 크기를 늘린 뒤 기존 Entry들을 새 버킷 위치로 재배치해야 하기 때문이다. 대량 삽입에서 resize가 반복되면 CPU와 메모리 할당 비용이 커진다.

### 질문 6. HashMap의 treeification은 무엇인가요?

한 버킷에 충돌 Entry가 많이 쌓이면 연결 리스트 대신 트리 구조로 바꾸어 최악의 탐색 비용을 줄이는 최적화다. 단, 테이블이 충분히 작을 때는 트리화보다 resize를 우선한다.

---

## 21. 면접 답변 압축

> `HashMap`은 Key의 `hashCode()`로 내부 배열의 버킷 위치를 찾고, 같은 버킷 안에서는 `equals()`로 실제 Key를 비교해 Value를 저장하거나 조회하는 해시 기반 Map입니다. 해시가 잘 분산되면 `put`과 `get`은 평균적으로 O(1)에 가깝지만, 충돌이 많거나 `equals()` 비용이 크면 성능이 떨어질 수 있습니다. Java 8 이후에는 한 버킷에 충돌이 많이 쌓이면 리스트를 트리 구조로 바꾸어 최악의 탐색 비용을 줄입니다. `HashMap`에서 가장 중요한 계약은 `equals()`가 true인 객체는 같은 `hashCode()`를 가져야 하고, Key로 사용하는 값은 Map에 넣은 뒤 바뀌면 안 된다는 점입니다. 실무에서는 mutable key 때문에 캐시 조회가 실패하거나, 초기 용량을 작게 잡아 resize 비용이 커지거나, `HashMap`을 여러 스레드가 동시에 수정해 문제가 생기는 경우를 조심해야 합니다. 순서가 필요하면 `LinkedHashMap`이나 `TreeMap`, 동시성이 필요하면 `ConcurrentHashMap`이나 불변 스냅샷을 검토해야 합니다.

---

## 22. 연결 문서

- [[01-Java-Core/005-Object-Class|Object Class]]
- [[01-Java-Core/009-equals-and-hashCode|equals() & hashCode()]]
- [[01-Java-Core/010-equals-vs-double-equals|== vs equals()]]
- [[01-Java-Core/011-Immutable-Object|Immutable Object]]

---

## 23. 다음 학습 주제

- `Hash Function`
- `Hash Collision`
- `HashMap Resize`
- `Treeification (Red-Black Tree)`
- `Hashtable vs HashMap`
- `ConcurrentHashMap`
- `Fail-Fast vs Fail-Safe Iterator`

---

## 24. 핵심 요약

`HashMap`은 Java 백엔드 개발자가 반드시 깊게 이해해야 하는 핵심 자료구조다. 단순히 Key-Value를 저장하는 컬렉션이 아니라, 해시 분산, 동등성 계약, 충돌 처리, resize, treeification, 순서 비보장, 동시성 한계가 모두 연결되어 있다. 9년차 개발자 면접에서는 사용법보다 운영에서 왜 조회 실패, 성능 저하, 메모리 증가, 동시성 문제가 발생하는지까지 설명할 수 있어야 한다.
