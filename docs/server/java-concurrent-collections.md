---
layout: post
title: "자바 멀티스레드 8편 - 스레드 안전한 컬렉션"
date: 2026-12-18 09:08:00 +0900
category: Server
tags: ["Java", "멀티스레드", "ConcurrentHashMap", "컬렉션"]
excerpt: "synchronized 래퍼부터 ConcurrentHashMap, CopyOnWriteArrayList, BlockingQueue까지 상황별 선택 기준"
permalink: /java-concurrent-collections/
---

> **자바 멀티스레드 시리즈** · 8 / 11  
> 김영한 님의 인프런 강의 [김영한의 실전 자바 - 고급 1편, 멀티스레드와 동시성](https://www.inflearn.com/course/김영한의-실전-자바-고급-1)를 듣고 공부한 내용을 정리했습니다.

ArrayList나 HashMap을 여러 스레드가 함께 쓰면 데이터가 사라지거나 ConcurrentModificationException이 터집니다. 이 글에서는 synchronized 래퍼부터 java.util.concurrent 패키지의 컬렉션까지, 상황별로 무엇을 고르면 되는지 정리합니다.

---

## 1. 컬렉션의 동시성 문제

### 일반 컬렉션의 Thread Safety 문제

일반적인 Java 컬렉션(ArrayList, HashMap, HashSet 등)은 **thread-safe하지 않습니다**. 멀티스레드 환경에서 동시에 수정하면 다음과 같은 문제가 발생할 수 있습니다:

### 1.1 데이터 손실 (Data Loss)

```java
// ArrayList에 대한 동시 접근
List<Integer> list = new ArrayList<>();

// Thread 1
for (int i = 0; i < 1000; i++) {
    list.add(i);  // 데이터 손실 가능
}

// Thread 2
for (int i = 1000; i < 2000; i++) {
    list.add(i);  // 데이터 손실 가능
}
```

**내부 동작:**

```text
ArrayList 내부 배열 크기 조정 과정에서 데이터 손실

Thread 1                    Thread 2
┌─────────────────────┐    ┌─────────────────────┐
│ size = 5, add(100)  │    │ size = 5, add(200)  │
│ elementData[5]=100  │    │ elementData[5]=200  │  ← 덮어씀
│ size = 6            │    │ size = 6            │
└─────────────────────┘    └─────────────────────┘

최종 결과: size=6이지만 실제로는 하나의 값만 저장됨
```

### 1.2 무한 루프 (Java 7 이하)

Java 7 이하의 HashMap은 동시에 크기를 늘리다가 연결 리스트가 순환 구조가 될 수 있었습니다. Java 8에서 재배치 방식이 바뀌어 이 시나리오는 사라졌지만, 데이터가 사라지는 문제는 그대로라서 여전히 여러 스레드가 함께 쓰면 안 됩니다.

```java
Map<String, String> map = new HashMap<>();

// 동시에 많은 요소를 추가하면서 해시 충돌 발생
// rehashing 과정에서 링크드 리스트의 순환 참조 생성
```

**문제 발생 시나리오:**

```text
HashMap rehashing 과정에서 순환 참조

정상 상태:           문제 상태:
A → B → null        A ←→ B (순환)

Thread 1: rehashing 중 A의 next를 B로 설정
Thread 2: 동시에 B의 next를 A로 설정
결과: get() 호출 시 무한 루프 발생
```

### 1.3 ConcurrentModificationException

Iterator 사용 중 컬렉션이 수정되면 예외가 발생합니다:

```java
List<Integer> list = new ArrayList<>();
list.addAll(Arrays.asList(1, 2, 3, 4, 5));

// Thread 1: 반복
for (Integer item : list) {
    System.out.println(item);
    // Thread 2가 이 시점에 list 수정하면 예외 발생
}

// Thread 2: 수정
list.add(6);  // 반복 중인 Thread 1에서 ConcurrentModificationException 발생 가능
```

---

## 2. synchronized 래퍼를 이용한 해결

### 2.1 Collections.synchronizedXXX() 사용

Java는 기존 컬렉션을 thread-safe하게 만드는 synchronized 래퍼를 제공합니다:

```java
// synchronized 래퍼 생성
List<Integer> syncList = Collections.synchronizedList(new ArrayList<>());
Set<String> syncSet = Collections.synchronizedSet(new HashSet<>());
Map<String, Integer> syncMap = Collections.synchronizedMap(new HashMap<>());
```

### 2.2 내부 동작 원리

```java
// Collections.synchronizedList 내부 구현 (단순화)
static class SynchronizedList<E> implements List<E> {
    final List<E> list;
    final Object mutex;

    SynchronizedList(List<E> list) {
        this.list = list;
        this.mutex = this;
    }

    public boolean add(E e) {
        synchronized (mutex) {
            return list.add(e);
        }
    }

    public E get(int index) {
        synchronized (mutex) {
            return list.get(index);
        }
    }

    // 모든 메서드가 synchronized
}
```

### 2.3 Iterator 사용 시 주의사항

synchronized 래퍼도 Iterator 사용 시 외부 동기화가 필요합니다:

```java
List<Integer> syncList = Collections.synchronizedList(new ArrayList<>());

// 잘못된 예 - 여전히 ConcurrentModificationException 가능
for (Integer item : syncList) {
    System.out.println(item);
}

// 올바른 예 - 명시적 동기화
synchronized (syncList) {
    for (Integer item : syncList) {
        System.out.println(item);
    }
}
```

### 2.4 synchronized 래퍼의 한계

```text
성능 한계:
┌──────────────────────────────────────┐
│ Thread 1  │ Thread 2  │ Thread 3   │
├─────────────────────────────────────┤
│ add() 대기 │ get() 대기 │ size() 대기 │
│           │           │            │
│     모든 작업이 순차적으로 실행      │
│        → 동시성 활용 불가          │
└──────────────────────────────────────┘
```

**문제점:**

- **성능 저하**: 모든 작업이 단일 락으로 직렬화
- **읽기 작업도 블로킹**: get(), size() 등도 동기화됨
- **복합 연산 문제**: 여러 메서드 호출이 원자적이지 않음

---

## 3. java.util.concurrent 패키지

Java 5부터 도입된 `java.util.concurrent` 패키지는 고성능 thread-safe 컬렉션을 제공합니다.

### 3.1 주요 설계 원칙

### Lock-Free 알고리즘

```java
// CAS (Compare-And-Swap)의 개념 (의사 코드)
public boolean compareAndSet(int expect, int update) {
    // 하드웨어 수준의 원자적 연산
    // expect 값과 현재 값이 같으면 update로 변경
}
```

### 세밀한 락킹 (Fine-grained Locking)

```text
synchronizedMap:                 ConcurrentHashMap (Java 8+):
┌─────────────────────┐          ┌────────┬────────┬────────┬────────┐
│     전체 테이블     │          │ 버킷 0 │ 버킷 1 │ 버킷 2 │ 버킷 3 │
│      하나의 락      │          │  락    │  락    │  락    │  락    │
└─────────────────────┘          └────────┴────────┴────────┴────────┘
     모든 작업이 줄 섬             같은 버킷에 쓸 때만 줄 섬
```

Java 7까지는 세그먼트(segment) 단위로 락을 나눴고, Java 8부터는 버킷의 첫 노드를 락으로 씁니다.

### 읽기 최적화

```java
// 읽기 작업은 락 없이 수행 (의사 코드)
public V get(Object key) {
    // volatile 읽기로 최신 값 보장
    // 락 없이 빠른 접근
}
```

### 3.2 Memory Consistency 보장

```java
// happens-before 관계 보장
ConcurrentHashMap<String, Integer> map = new ConcurrentHashMap<>();

// Thread 1
map.put("key", 42);        // 쓰기 작업

// Thread 2
Integer value = map.get("key");  // 42를 정확히 읽음 (memory visibility 보장)
```

---

## 4. 주요 Thread-Safe 컬렉션들

### 4.1 ConcurrentHashMap

가장 널리 사용되는 thread-safe Map 구현체입니다.

### 내부 구조 (Java 8+)

```text
ConcurrentHashMap 내부 구조:

Bucket Array:
┌─────┬─────┬─────┬─────┐
│ [0] │ [1] │ [2] │ [3] │
└──┬──┴──┬──┴──┬──┴──┬──┘
   │     │     │     │
   ▼     ▼     ▼     ▼
  Node  Node  TreeNode  null
   │     │      │
   ▼     ▼      ▼
  Node  null   TreeNode (Red-Black Tree)
   │            │
   ▼            ▼
  null       TreeNode
```

### 주요 메서드와 특징

```java
ConcurrentHashMap<String, Integer> map = new ConcurrentHashMap<>();

// 기본 연산 - 모두 thread-safe
map.put("key1", 100);
Integer value = map.get("key1");
map.remove("key1");

// 원자적 연산들
map.putIfAbsent("key2", 200);           // 키가 없을 때만 추가
map.replace("key2", 200, 300);          // 기존 값이 200이면 300으로 변경
map.compute("key3", (k, v) -> v == null ? 1 : v + 1);  // 원자적 계산

// 벌크 연산 (첫 번째 인자는 병렬 처리를 시작할 크기)
map.forEach(1, (k, v) -> System.out.println(k + ":" + v));
map.search(1, (k, v) -> v > 100 ? k : null);
```

### 4.2 CopyOnWriteArrayList

읽기가 많고 쓰기가 적은 경우에 최적화된 List입니다.

### 동작 원리

```java
// Java 8 구현을 단순화한 코드
public class CopyOnWriteArrayList<E> implements List<E> {
    private volatile Object[] array;

    public boolean add(E e) {
        final ReentrantLock lock = this.lock;
        lock.lock();
        try {
            Object[] elements = getArray();
            int len = elements.length;
            // 배열 전체를 복사하여 새로운 배열 생성
            Object[] newElements = Arrays.copyOf(elements, len + 1);
            newElements[len] = e;
            setArray(newElements);  // volatile 쓰기
            return true;
        } finally {
            lock.unlock();
        }
    }

    public E get(int index) {
        return (E) getArray()[index];  // 락 없이 읽기
    }
}
```

### 메모리 사용 패턴

```text
CopyOnWriteArrayList 쓰기 과정:

초기 상태:          add("D") 후:
┌─────────────┐    ┌─────────────┐    ┌───────────────────┐
│ [A] [B] [C] │ →  │ [A] [B] [C] │    │ [A] [B] [C] [D] │
└─────────────┘    └─────────────┘    └───────────────────┘
  기존 배열           기존 배열            새 배열
  (읽기 중)          (참조 유지)         (새 참조 설정)

Iterator는 스냅샷을 보므로 ConcurrentModificationException 없음
```

### 사용 시나리오

```java
// 적합한 경우: 읽기가 대부분이고 쓰기는 드묾
CopyOnWriteArrayList<EventListener> listeners = new CopyOnWriteArrayList<>();

// 리스너 등록 (드물게 발생)
listeners.add(new MyEventListener());

// 이벤트 발생 시 (자주 발생)
for (EventListener listener : listeners) {  // 락 없이 안전한 반복
    listener.onEvent(event);
}
```

### 4.3 ConcurrentLinkedQueue

Lock-free 알고리즘을 사용하는 무한 큐입니다.

### 내부 구조

```text
ConcurrentLinkedQueue 구조:

head                    tail
 │                       │
 ▼                       ▼
┌────┐    ┌────┐    ┌────┐    ┌────┐
│ A  │───▶│ B  │───▶│ C  │───▶│null│
└────┘    └────┘    └────┘    └────┘

offer() 과정 (CAS 사용):
1. tail의 next가 null인지 확인
2. CAS로 원자적으로 새 노드 추가
3. tail 포인터 업데이트 시도
```

### CAS 기반 구현

```java
// Java 8 구현
public boolean offer(E e) {
    checkNotNull(e);
    final Node<E> newNode = new Node<E>(e);

    for (Node<E> t = tail, p = t;;) {
        Node<E> q = p.next;
        if (q == null) {
            // CAS로 새 노드 추가 시도
            if (p.casNext(null, newNode)) {
                // 성공 시 tail 업데이트
                if (p != t) {
                    casTail(t, newNode);
                }
                return true;
            }
        } else if (p == q) {
            // 재시작
            p = (t != (t = tail)) ? t : head;
        } else {
            // tail 따라잡기
            p = (p != t && t != (t = tail)) ? t : q;
        }
    }
}
```

### 4.4 BlockingQueue 계열

Producer-Consumer 패턴에 최적화된 큐들입니다.

### ArrayBlockingQueue

```java
// 고정 크기 큐
BlockingQueue<Task> queue = new ArrayBlockingQueue<>(100);

// Producer
queue.put(task);  // 큐가 가득 차면 대기

// Consumer
Task task = queue.take();  // 큐가 비어있으면 대기
```

### LinkedBlockingQueue

```java
// 가변 크기 큐 (옵션으로 최대 크기 제한 가능)
BlockingQueue<String> queue = new LinkedBlockingQueue<>();

// Non-blocking 연산
boolean success = queue.offer("item");  // 즉시 반환
String item = queue.poll();             // 즉시 반환 (null 가능)

// Timeout 지원
boolean added = queue.offer("item", 1, TimeUnit.SECONDS);
String retrieved = queue.poll(1, TimeUnit.SECONDS);
```

### PriorityBlockingQueue

```java
// 우선순위 큐
PriorityBlockingQueue<Task> pQueue = new PriorityBlockingQueue<>();

// Task는 Comparable 구현하거나 Comparator 제공
class Task implements Comparable<Task> {
    int priority;

    public int compareTo(Task other) {
        return Integer.compare(this.priority, other.priority);
    }
}
```

---

## 5. 선택 가이드

### 5.1 선택 기준표

| 컬렉션 타입 | 어떤 상황 | 주의할 점 |
| --- | --- | --- |
| **ConcurrentHashMap** | 일반적인 캐시, 설정 저장소 | 여러 메서드를 이어 부르면 원자적이지 않음 |
| **CopyOnWriteArrayList** | 이벤트 리스너처럼 읽기가 대부분 | 쓸 때마다 배열 전체를 복사 |
| **ConcurrentLinkedQueue** | 기다릴 필요 없는 작업 전달 | 크기 제한이 없고 `size()`가 느림 |
| **ArrayBlockingQueue** | 크기가 정해진 생산자-소비자 | 가득 차면 생산자가 대기 |
| **synchronized Collection** | 접근이 드문 기존 코드 | 모든 작업이 락 하나를 공유 |

### 5.2 실제 사용 사례별 추천

### 웹 애플리케이션 캐시

```java
// 세션 캐시 - 읽기/쓰기 균형
ConcurrentHashMap<String, UserSession> sessionCache = new ConcurrentHashMap<>();

// 설정 캐시 - 읽기 중심
CopyOnWriteArrayList<ConfigItem> configCache = new CopyOnWriteArrayList<>();
```

### 작업 처리 시스템

```java
// 작업 큐 - Producer-Consumer 패턴
BlockingQueue<WorkItem> workQueue = new LinkedBlockingQueue<>(1000);

// 결과 수집 - 높은 동시성
ConcurrentLinkedQueue<Result> results = new ConcurrentLinkedQueue<>();
```

### 이벤트 처리 시스템

```java
// 이벤트 리스너 - 읽기 중심
CopyOnWriteArrayList<EventListener> listeners = new CopyOnWriteArrayList<>();

// 이벤트 큐 - 빠른 추가/제거
ConcurrentLinkedQueue<Event> eventQueue = new ConcurrentLinkedQueue<>();
```

---

## 6. 베스트 프랙티스

### 6.1 올바른 컬렉션 선택

### 읽기/쓰기 패턴 분석

```java
// ❌ 잘못된 선택
// 쓰기가 빈번한데 CopyOnWriteArrayList 사용
CopyOnWriteArrayList<LogEntry> logs = new CopyOnWriteArrayList<>();
for (int i = 0; i < 10000; i++) {
    logs.add(new LogEntry());  // 매번 전체 배열 복사!
}

// ✅ 올바른 선택
// 쓰기가 빈번하면 ConcurrentLinkedQueue
ConcurrentLinkedQueue<LogEntry> logs = new ConcurrentLinkedQueue<>();
for (int i = 0; i < 10000; i++) {
    logs.offer(new LogEntry());  // Lock-free로 빠른 추가
}
```

### 6.2 초기 용량 설정

```java
// 들어갈 개수를 알면 그대로 넘긴다. Java 8+는 내부에서 여유를 더해 크기를 잡는다
ConcurrentHashMap<String, Data> map = new ConcurrentHashMap<>(1000);
```

### 6.3 Iterator vs Stream vs forEach

```java
ConcurrentHashMap<String, Integer> map = new ConcurrentHashMap<>();

// ✅ forEach 사용 - weakly consistent, 예외 안전
map.forEach((key, value) -> {
    System.out.println(key + ": " + value);
});

// ✅ Stream 사용 - 병렬 처리 가능
map.entrySet().parallelStream()
   .filter(entry -> entry.getValue() > 100)
   .forEach(entry -> process(entry));

// ✅ Iterator 사용 - weakly consistent
Iterator<Map.Entry<String, Integer>> it = map.entrySet().iterator();
while (it.hasNext()) {
    Map.Entry<String, Integer> entry = it.next();
    // 다른 스레드가 map을 수정해도 예외 없음
    // 반복 중에 바뀐 내용은 보일 수도, 안 보일 수도 있음
}
```

### 6.4 복합 연산 처리

```java
ConcurrentHashMap<String, AtomicInteger> counters = new ConcurrentHashMap<>();

// ❌ Race condition 가능
AtomicInteger counter = counters.get("key");
if (counter == null) {
    counter = new AtomicInteger(0);
    counters.put("key", counter);  // 다른 스레드가 이미 put했을 수 있음
}
counter.incrementAndGet();

// ✅ 원자적 연산 사용
counters.computeIfAbsent("key", k -> new AtomicInteger(0))
        .incrementAndGet();

// ✅ 값을 Integer로 두고 merge 사용
ConcurrentHashMap<String, Integer> counts = new ConcurrentHashMap<>();
counts.merge("key", 1, Integer::sum);
```

### 6.5 메모리 누수 방지

```java
// ❌ 지우는 코드가 없으면 계속 쌓인다
ConcurrentHashMap<String, Object> cache = new ConcurrentHashMap<>();
cache.put("key", heavyObject);

// ✅ 크기와 만료 시간을 정할 수 있는 캐시 라이브러리 사용 (Caffeine)
Cache<String, Object> cache = Caffeine.newBuilder()
    .maximumSize(1000)
    .expireAfterWrite(10, TimeUnit.MINUTES)
    .build();
```

### 6.6 예외 처리

```java
BlockingQueue<Task> queue = new LinkedBlockingQueue<>();

// Producer
try {
    queue.put(task);  // InterruptedException 가능
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();  // 인터럽트 상태 복원
    return;
}

// Consumer with timeout
try {
    Task task = queue.poll(1, TimeUnit.SECONDS);
    if (task != null) {
        process(task);
    } else {
        // 타임아웃 처리
        handleTimeout();
    }
} catch (InterruptedException e) {
    Thread.currentThread().interrupt();
    return;
}
```

---

## 정리

> **핵심 세 줄**
>
> - Collections.synchronizedXXX()는 쉽지만 메서드 전체를 락으로 감싸 느리고, 반복할 때는 따로 동기화해야 한다.
> - java.util.concurrent의 ConcurrentHashMap, CopyOnWriteArrayList, ConcurrentLinkedQueue, BlockingQueue를 먼저 고려한다.
> - 읽기가 대부분이면 CopyOnWriteArrayList, 맵은 ConcurrentHashMap, 생산자-소비자는 BlockingQueue가 맞다.

### 소스 코드

- 처음 공부할 때 쓴 노트: [docs/threadSafeCollections.md](https://github.com/KMGeon/thread/blob/master/docs/threadSafeCollections.md)

## 시리즈 목록

[시작 글: 전체 흐름 한눈에 보기](/java-thread-overview/)

1. [스레드 생명주기와 6가지 상태](/java-thread-lifecycle/)
2. [메모리 가시성과 volatile](/java-volatile-memory-visibility/)
3. [join으로 스레드 끝날 때까지 기다리기](/java-thread-join/)
4. [인터럽트로 스레드 안전하게 멈추기](/java-thread-interrupt/)
5. [wait/notify와 생산자-소비자 문제](/java-wait-notify-producer-consumer/)
6. [synchronized의 한계와 ReentrantLock](/java-reentrantlock/)
7. [Lock Condition과 BlockingQueue](/java-lock-condition-blockingqueue/)
8. **스레드 안전한 컬렉션** (지금 읽는 글)
9. [Executor와 스레드 풀](/java-executor-thread-pool/)
10. [Future와 CompletableFuture](/java-future-completablefuture/)
11. [동기·비동기와 블로킹·논블로킹](/java-sync-async-blocking-nonblocking/)

이전: [Lock Condition과 BlockingQueue](/java-lock-condition-blockingqueue/) · 다음: [Executor와 스레드 풀](/java-executor-thread-pool/)
