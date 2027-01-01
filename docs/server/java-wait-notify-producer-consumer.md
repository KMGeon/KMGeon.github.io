---
layout: post
title: "자바 멀티스레드 5편 - wait/notify와 생산자-소비자 문제"
date: 2026-12-18 09:05:00 +0900
category: Server
tags: ["Java", "멀티스레드", "wait-notify", "생산자-소비자"]
excerpt: "크기가 정해진 큐 예제로 보는 생산자-소비자 문제와 wait()·notify()의 동작, 남는 한계"
permalink: /java-wait-notify-producer-consumer/
---

> **자바 멀티스레드 시리즈** · 5 / 11  
> 김영한 님의 인프런 강의 [김영한의 실전 자바 - 고급 1편, 멀티스레드와 동시성](https://www.inflearn.com/course/김영한의-실전-자바-고급-1)를 듣고 공부한 내용을 정리했습니다.

synchronized 안에서 "큐에 자리가 날 때까지" 기다리면, 락을 쥔 채로 기다리기 때문에 다른 스레드가 영영 들어오지 못합니다. 이 글에서는 크기가 정해진 큐(BoundedQueue)를 생산자와 소비자가 함께 쓰는 예제로 이 문제를 보고, wait()와 notify()로 해결하는 과정을 정리합니다.

---

## 개요

- synchronized 의 임계영역 안에서 발생하는 무한 대기 문제를 wait()와 notify() 메서드를 통해 해결하는 자바의 핵심 동기화 메커니즘

> Wait-notify 메커니즘은 synchronized의 락 경합 문제를 해결하는 핵심 도구입니다. 락을 해제하고 조건부 대기함으로써 스레드들이 협력적으로 작업할 수 있게 해줍니다.

## synchronized의 무한 대기 문제

### 문제 상황

```mermaid
sequenceDiagram
    participant P as 생산자 p3
    participant L as 락
    participant C as 소비자 c1
    Note over L: 큐가 가득 참 (2/2)
    P->>L: 락 획득
    loop 자리가 날 때까지
        P->>P: 큐 확인 (락을 쥔 채)
    end
    C->>L: 락 요청
    Note over C: BLOCKED, 큐를 비울 수 없음
```

```java
// 생산자-소비자 패턴에서의 문제
public class ProducerConsumer {
    private Queue<Integer> queue = new LinkedList<>();
    private final int MAX_SIZE = 2;

    // 잘못된 구현 - 무한 대기 발생 가능
    public synchronized void put(int value) {
        while (queue.size() == MAX_SIZE) {
            // 여기서 무한 대기 발생!
            // 락을 놓지 않은 채 대기하므로 소비자가 락을 얻을 수 없음
        }
        queue.offer(value);
        System.out.println("생산: " + value);
    }

    public synchronized int take() {
        while (queue.isEmpty()) {
            // 여기서도 무한 대기 발생!
            // 락을 놓지 않은 채 대기하므로 생산자가 락을 얻을 수 없음
        }
        int value = queue.poll();
        System.out.println("소비: " + value);
        return value;
    }
}
```

### 왜 무한 대기에 빠지는가?

1. **락 보유 상태로 대기**: synchronized 블록 내에서 while 루프로 조건을 확인하며 대기
2. **락 해제 없음**: 조건이 만족되지 않아도 락을 해제하지 않음
3. **진행 불가**: 다른 스레드가 조건을 만족시킬 수 없어 영원히 대기

### 시나리오 예시

```text
1. 큐가 가득참 (크기: 2/2)
2. Producer 스레드가 put() 호출 → 락 획득
3. while(queue.size() == MAX_SIZE) 조건 확인 → true
4. 무한 루프 시작 (락을 유지한 채)
5. Consumer 스레드가 take() 호출 → 락 대기
6. Producer는 락을 놓지 않아 Consumer가 큐를 비울 수 없음
7. ❌ 둘 다 영원히 진행하지 못함
```

## Wait-Notify 메커니즘 해결책

### 1. Object.wait() - 락 해제와 대기

```java
public synchronized void put(int value) throws InterruptedException {
    while (queue.size() == MAX_SIZE) {
        wait(); // ✅ 락을 해제하고 대기
    }
    queue.offer(value);
    notifyAll(); // 대기 중인 소비자들 깨우기
}
```

### wait() 메서드의 동작 과정

1. **전제조건**: 현재 스레드가 해당 객체의 락(모니터락)을 보유해야 함
2. **락 해제**: 현재 스레드가 가진 락을 즉시 반납
3. **대기 상태 전환**: 스레드를 WAITING 상태로 전환
4. **대기 집합 진입**: 해당 객체의 대기 집합(wait set)에 스레드 추가
5. **알림 대기**: notify() 또는 notifyAll() 호출까지 대기
6. **락 재획득**: 깨어나면 락을 다시 획득한 후 wait() 이후 코드 실행

### wait() 사용 시 주의사항

- **반드시 synchronized 블록 내에서 호출**
- **while 루프와 함께 사용** (spurious wakeup 방지)
- **InterruptedException 처리 필요**

### 2. notify() vs notifyAll() - 대기 스레드 깨우기

### notify() - 단일 스레드 깨우기

```java
public synchronized int take() throws InterruptedException {
    while (queue.isEmpty()) {
        wait();
    }
    int value = queue.poll();
    notify(); // 대기 중인 스레드 하나만 깨움
    return value;
}
```

### notifyAll() - 모든 대기 스레드 깨우기

```java
public synchronized int take() throws InterruptedException {
    while (queue.isEmpty()) {
        wait();
    }
    int value = queue.poll();
    notifyAll(); // 대기 중인 모든 스레드 깨움 (권장)
    return value;
}
```

## notify() 실행 시 WAITING -> BLOCKED 상태 변경하는 이유

### 왜 WAITING에서 바로 RUNNABLE로 가지 않을까?

notify() 호출 시 대기 중인 스레드가 **WAITING → RUNNABLE**로 바로 가지 않고 **WAITING → BLOCKED**를 거치는 이유:

### 스레드 상태 전환 시각화

```text
📊 WAITING → BLOCKED → RUNNABLE 과정

┌─────────────────────────────────────────────────────────────┐
│                  스레드 상태 변화 다이어그램                    │
└─────────────────────────────────────────────────────────────┘

  ThreadA (락 보유)    ThreadB (wait 상태)
  ┌────────────┐      ┌────────────┐
  │ RUNNABLE   │      │  WAITING   │
  │    🔒      │      │     💤     │
  └────────────┘      └────────────┘
        │                    │
        │                    │
   notify() 호출               │
        │                    │
        ▼                    ▼
  ┌────────────┐      ┌────────────┐
  │ RUNNABLE   │      │  BLOCKED   │  ← 여기가 핵심!
  │    🔒      │      │   🚫🔒     │  (락 대기 중)
  └────────────┘      └────────────┘
        │                    │
        │                    │
  synchronized 블록 종료       │
        │                    │
        ▼                    ▼
  ┌────────────┐      ┌────────────┐
  │ RUNNABLE   │      │ RUNNABLE   │
  │ (락 반납)  │      │    🔒      │
  └────────────┘      └────────────┘
```

### 시간순 상태 변화 ASCII 플로우

```text
🕐 T=0: 초기 상태
┌──────────────┬─────────────────────┬─────────────────────┐
│    시간      │      ThreadA        │      ThreadB        │
├──────────────┼─────────────────────┼─────────────────────┤
│ T=0          │ 🔒 RUNNABLE        │ 💤 WAITING          │
│              │ (락 보유 중)        │ (wait() 상태)       │
└──────────────┴─────────────────────┴─────────────────────┘

🕑 T=1: notify() 호출
┌──────────────┬─────────────────────┬─────────────────────┐
│ T=1          │ 🔒 RUNNABLE        │ 🚫 BLOCKED          │
│              │ notify() 호출!      │ 락 대기 중!         │
│              │ 하지만 여전히 락 보유 │                     │
└──────────────┴─────────────────────┴─────────────────────┘

🕒 T=2: 추가 작업 수행
┌──────────────┬─────────────────────┬─────────────────────┐
│ T=2          │ 🔒 RUNNABLE        │ 🚫 BLOCKED          │
│              │ doMoreWork() 실행   │ 여전히 락 대기...    │
└──────────────┴─────────────────────┴─────────────────────┘

🕓 T=3: 락 해제
┌──────────────┬─────────────────────┬─────────────────────┐
│ T=3          │    RUNNABLE         │ 🔒 RUNNABLE        │
│              │ 락 해제!            │ 락 획득 성공!       │
│              │                     │ wait() 이후 실행    │
└──────────────┴─────────────────────┴─────────────────────┘
```

### 락 소유권 문제 시각화

```java
public synchronized void methodA() {
    // ┌─ 이 지점에서 ThreadA가 락 보유 🔒
    // │
    someCondition = true;      // ← ThreadA 계속 실행
    notify();                  // ← ThreadB를 깨우지만...
    //                         //   ThreadA가 여전히 락 보유!
    doSomeMoreWork();          // ← 추가 작업 (시간 소요)
    expensiveOperation();      // ← 오래 걸리는 작업
    // │
    // └─ 여기서야 락 해제 🔓
}

/*
   ThreadB 상태:
   notify() → BLOCKED (락을 기다림)
            ⏳⏳⏳ 대기...
   락 해제 → RUNNABLE (드디어 실행!)
*/
```

notify()로 깨어난 스레드는 **락을 다시 얻은 뒤에야** `wait()` 다음 줄을 실행합니다.

## notify 한계 및 notifyAll() 사용

### notify() 한계

`notify()`는 대기 집합에서 스레드 하나만 깨우고, 누구를 깨울지 고를 수 없습니다. 대기 집합에는 생산자와 소비자가 섞여 있어서 엉뚱한 스레드가 깨어날 수 있습니다.

```text
큐: [] (비어 있음), 대기 집합: [c1, c2, c3, c4, c5, p1]

1. c0이 마지막 데이터를 꺼내고 notify() 호출
2. 하필 소비자 c2가 깨어남
3. c2는 큐가 빈 것을 보고 다시 wait()
4. 아무도 notify()를 더 부르지 않음 → p1은 계속 잠든 채로 남음
```

큐에 데이터를 넣을 수 있는 `p1`이 깨어나야 하는데 소비자끼리 깨우고 끝납니다. 새 생산자가 오지 않으면 모두 멈춥니다. 특정 스레드가 계속 선택되지 못하는 기아(Starvation) 문제도 생깁니다.

### notifyAll()로 해결

```java
public synchronized T take() throws InterruptedException {
    while (queue.isEmpty()) {
        wait();
    }
    T item = queue.poll();
    notifyAll(); // 모든 대기 스레드를 깨워서 조건 재확인하게 함
    return item;
}

public synchronized void put(T item) throws InterruptedException {
    while (queue.size() == capacity) {
        wait();
    }
    queue.offer(item);
    notifyAll(); // 모든 대기 스레드를 깨움
}
```

### notifyAll() 동작 과정

```text
// 큐: [] (비어있음), 대기집합: [c1, c2, c3, p1]

p1 -> 데이터 생산 -> notifyAll() 호출
-> 모든 대기 스레드 깨어남: c1, c2, c3 모두 BLOCKED 상태로 전환
-> p1이 락 반납
-> c1이 락 획득 -> 조건 확인 -> 데이터 있음 -> 소비 후 계속 실행
-> c2가 락 획득 -> 조건 확인 -> 데이터 없음 -> wait() 복귀
-> c3가 락 획득 -> 조건 확인 -> 데이터 없음 -> wait() 복귀
```

### notifyAll()의 장점과 단점

**장점:**

- **안전성**: 모든 대기 스레드가 조건을 다시 확인할 기회를 얻음
- **정확성**: 조건을 만족하는 스레드가 확실히 깨어남
- **기아 방지**: 특정 스레드가 영원히 대기하는 상황 방지
- **단순성**: 복잡한 스레드 선택 로직 불필요

**단점:**

- **성능 오버헤드**: 필요 없는 스레드도 함께 깨어남
- **컨텍스트 스위칭 비용**: 더 많은 스레드 전환 발생

### 권장사항

성능보다 정확성이 먼저이므로 기본은 **notifyAll()** 로 잡습니다.

- notify()는 매우 제한적인 상황에서만 안전
- 복잡한 조건이나 여러 타입의 스레드가 있을 때는 반드시 notifyAll() 사용

## 완전한 구현 예제

### 생산자-소비자 패턴 완성본

```java
public class BoundedQueue<T> {
    private final Queue<T> queue = new LinkedList<>();
    private final int capacity;

    public BoundedQueue(int capacity) {
        this.capacity = capacity;
    }

    // 생산자 메서드
    public synchronized void put(T item) throws InterruptedException {
        while (queue.size() == capacity) {
            System.out.println(Thread.currentThread().getName() + " 대기중 (큐 가득참)");
            wait(); // 락 해제하고 대기
        }
        queue.offer(item);
        System.out.println(Thread.currentThread().getName() + " 생산: " + item);
        notifyAll(); // 대기중인 소비자들 깨우기
    }

    // 소비자 메서드
    public synchronized T take() throws InterruptedException {
        while (queue.isEmpty()) {
            System.out.println(Thread.currentThread().getName() + " 대기중 (큐 비어있음)");
            wait(); // 락 해제하고 대기
        }
        T item = queue.poll();
        System.out.println(Thread.currentThread().getName() + " 소비: " + item);
        notifyAll(); // 대기중인 생산자들 깨우기
        return item;
    }

    public synchronized int size() {
        return queue.size();
    }
}
```

### 실행 흐름 시각화

### 해결 상황 (wait-notify 사용)

```text
1. ✅ 해결 상황
   Queue: [A, B] (가득참)
   Producer 스레드 → put() 호출 → 락 획득 → while(full) → wait()
   → 락 해제 → 대기집합(wait set) 진입

   Consumer 스레드 → take() 호출 → 락 획득 → 아이템 소비 → notifyAll()
   → Producer 깨우기 → 락 해제

   Producer 스레드 → 깨어남 → 락 재획득 → while 조건 재확인 → 아이템 생산
```

## 핵심 개념 정리

### 1. 모니터락(Monitor Lock)과 대기 집합(Wait Set)

- **모든 자바 객체는 내장 락(intrinsic lock)과 대기 집합을 가짐**
- **모니터락**: synchronized 블록/메서드 진입 시 획득하는 락
- **대기 집합**: wait() 호출 시 스레드가 대기하는 집합
- 임계영역 안에서 wait()을 호출하면 대기 상태의 스레드는 대기집합(wait set)에 들어간다.
- 모든 객체는 락(모니터락) + 대기 집합을 가지고 있다. 둘은 한쌍으로 사용된다.

### 2. Wait-Notify 생명주기

```text
1. synchronized 진입 → 락 획득
2. 조건 불만족 → wait() 호출
3. 락 해제 → WAITING 상태 → 대기집합 진입
4. 다른 스레드가 notify/notifyAll 호출
5. 대기집합에서 깨어남 → BLOCKED 상태
6. 락 재획득 성공 → RUNNABLE 상태
7. wait() 이후 코드 계속 실행
```

---

## 정리

> **핵심 세 줄**
>
> - wait()는 들고 있던 락을 내려놓고 대기 집합(Wait Set)에서 WAITING 상태로 기다린다.
> - notify()로 깨어난 스레드는 바로 실행되지 않고, 락을 다시 얻기 위해 BLOCKED 상태를 거친다.
> - 대기 집합이 하나뿐이라 생산자가 생산자를 깨우는 비효율이 생긴다. 이 한계는 다음 글들의 ReentrantLock과 Condition으로 이어진다.

### 소스 코드

- [bounded 패키지](https://github.com/KMGeon/thread/tree/master/src/main/java/me/geon/thread/bounded)
- 처음 공부할 때 쓴 노트: [docs/wait-notify.md](https://github.com/KMGeon/thread/blob/master/docs/wait-notify.md)

## 시리즈 목록

[시작 글: 전체 흐름 한눈에 보기](/java-thread-overview/)

1. [스레드 생명주기와 6가지 상태](/java-thread-lifecycle/)
2. [메모리 가시성과 volatile](/java-volatile-memory-visibility/)
3. [join으로 스레드 끝날 때까지 기다리기](/java-thread-join/)
4. [인터럽트로 스레드 안전하게 멈추기](/java-thread-interrupt/)
5. **wait/notify와 생산자-소비자 문제** (지금 읽는 글)
6. [synchronized의 한계와 ReentrantLock](/java-reentrantlock/)
7. [Lock Condition과 BlockingQueue](/java-lock-condition-blockingqueue/)
8. [스레드 안전한 컬렉션](/java-concurrent-collections/)
9. [Executor와 스레드 풀](/java-executor-thread-pool/)
10. [Future와 CompletableFuture](/java-future-completablefuture/)
11. [동기·비동기와 블로킹·논블로킹](/java-sync-async-blocking-nonblocking/)

이전: [인터럽트로 스레드 안전하게 멈추기](/java-thread-interrupt/) · 다음: [synchronized의 한계와 ReentrantLock](/java-reentrantlock/)
