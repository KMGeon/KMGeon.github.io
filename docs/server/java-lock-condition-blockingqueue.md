---
layout: post
title: "자바 멀티스레드 7편 - Lock Condition과 BlockingQueue"
date: 2026-12-18 09:07:00 +0900
category: Server
tags: ["Java", "멀티스레드", "Condition", "BlockingQueue"]
excerpt: "Condition으로 생산자와 소비자의 대기 공간을 나누고, BlockingQueue의 4가지 처리 방식을 비교"
permalink: /java-lock-condition-blockingqueue/
---

> **자바 멀티스레드 시리즈** · 7 / 11  
> 김영한 님의 인프런 강의 [김영한의 실전 자바 - 고급 1편, 멀티스레드와 동시성](https://www.inflearn.com/course/김영한의-실전-자바-고급-1)를 듣고 공부한 내용을 정리했습니다.
>
> 예제의 `log()`, `logger()`, `timeSleep()`은 출력과 대기를 짧게 쓰려고 만든 도우미 메서드입니다. ([전체 코드](https://github.com/KMGeon/thread))

wait/notify는 대기 집합이 하나라서, 생산자와 소비자를 구분해서 깨울 수 없습니다. 이 글에서는 ReentrantLock의 Condition으로 대기 공간을 나누는 방법과, 이 구조를 완성한 표준 도구인 BlockingQueue를 정리합니다.

---

## 개요

- 대기 집합이 하나뿐인 wait-notify의 한계를 ReentrantLock + Condition으로 해결
- 생산자와 소비자의 대기 공간을 분리하여 정확한 스레드만 깨우기
- BlockingQueue를 통한 실용적인 생산자-소비자 패턴 구현

## synchronized + wait/notify 문제점 재정리

### 핵심 문제: 하나의 대기 집합 (Wait Set)

```text
📝 문제 상황 시각화

          하나의 대기 집합 (Wait Set)
    ┌─────────────────────────────────────────┐
    │  😴 Producer1  😴 Consumer1  😴 Producer2  │
    │  😴 Consumer2  😴 Consumer3  😴 Producer3  │
    └─────────────────────────────────────────┘
                         ↓
                  notify() 호출
                         ↓
            🎲 무작위로 하나만 선택!
                         ↓
        ❌ Consumer가 Consumer를 깨우는 비효율!
```

### 구체적인 문제 시나리오

```text
큐: [] (비어 있음), 대기 집합: [Consumer2, Consumer3, Producer1]

1. Consumer1이 마지막 데이터를 꺼내고 notify() 호출
2. 하필 Consumer2가 깨어남
3. 큐가 비어 있으니 Consumer2는 다시 wait()
4. 깨어나야 할 Producer1은 여전히 대기 중
```

## ReentrantLock + Condition 해결책

### 핵심 아이디어: 대기 공간 분리

```text
🎯 해결책 시각화: 분리된 대기 공간

     Producer 전용 대기 공간        Consumer 전용 대기 공간
   ┌─────────────────────────┐    ┌─────────────────────────┐
   │  😴 Producer1          │    │  😴 Consumer1          │
   │  😴 Producer2          │    │  😴 Consumer2          │
   │  😴 Producer3          │    │  😴 Consumer3          │
   └─────────────────────────┘    └─────────────────────────┘
            ↑                              ↑
    producerCond.await()           consumerCond.await()
            ↑                              ↑
   producerCond.signal()           consumerCond.signal()
            ↑                              ↑
      소비자가 호출                   생산자가 호출
```

### BoundedQueue ReentrantLock 구현

```java
public class BoundedQueueV5<T> {
    private final Queue<T> queue = new ArrayDeque<>();
    private final int max;

    public BoundedQueueV5(int max) {
        this.max = max;
    }

    // 🔧 핵심: ReentrantLock과 분리된 Condition
    private final Lock lock = new ReentrantLock();
    private final Condition producerCond = lock.newCondition();  // 생산자 전용
    private final Condition consumerCond = lock.newCondition();  // 소비자 전용

    // 생산자 메서드
    public void put(T data) throws InterruptedException {
        lock.lock();
        try {
            while (queue.size() == max) {
                log("큐가 가득참, 생산자 대기");
                producerCond.await(); // 🎯 생산자 전용 대기 공간
            }
            queue.offer(data);
            log("생산완료: " + data);
            consumerCond.signal(); // 🎯 소비자만 깨우기!
        } finally {
            lock.unlock();
        }
    }

    // 소비자 메서드
    public T take() throws InterruptedException {
        lock.lock();
        try {
            while (queue.isEmpty()) {
                log("큐가 비어있음, 소비자 대기");
                consumerCond.await(); // 🎯 소비자 전용 대기 공간
            }
            T data = queue.poll();
            log("소비완료: " + data);
            producerCond.signal(); // 🎯 생산자만 깨우기!
            return data;
        } finally {
            lock.unlock();
        }
    }
}
```

### 개선된 동작 과정

```mermaid
sequenceDiagram
    participant C as Consumer1
    participant Q as BoundedQueue
    participant P as Producer1
    C->>Q: take() - 큐가 비어 있음
    Note over C: consumerCond에서 대기
    P->>Q: put(data)
    Q->>C: consumerCond.signal()
    Note over P: 다른 생산자는 깨우지 않음
    C->>Q: 락을 다시 얻고 data를 꺼냄
    Q-->>P: producerCond.signal() - 기다리는 생산자가 있으면 깨움
```

생산자는 소비자 쪽만, 소비자는 생산자 쪽만 깨웁니다.

## 락 대기집합 용어 정리

### synchronized 환경

```text
🏢 synchronized 빌딩 구조

          synchronized 메서드/블록
         ┌──────────────────────────────┐
         │                           │
    ┌────▼────┐                ┌─────▼─────┐
    │ Entry   │                │ Wait Set  │
    │ Set     │   wait()       │           │
    │         │ ─────────────→ │           │
    │ BLOCKED │                │ WAITING   │
    └─────────┘ ←───────────── └───────────┘
                   notify()
```

**Entry Set (엔트리 셋)**

- synchronized 블록 진입을 기다리는 스레드들
- 스레드 상태: `BLOCKED`
- 락이 해제되면 자동으로 경쟁하여 하나가 락 획득

**Wait Set (대기 셋)**

- `wait()` 메서드로 조건을 기다리는 스레드들
- 스레드 상태: `WAITING` 또는 `TIMED_WAITING`
- `notify()`·`notifyAll()`·인터럽트·시간 초과로 깨어남

### ReentrantLock 환경

```text
🏢 ReentrantLock 빌딩 구조

    ReentrantLock 대기 큐        Condition 대기 공간들
   ┌─────────────────────┐    ┌─────────────────────┐
   │      WAITING        │    │ producerCond:       │
   │   (락 대기 중)       │    │   WAITING           │
   └─────────────────────┘    │                     │
            ↕                │ consumerCond:       │
      lock()/unlock()         │   WAITING           │
                              └─────────────────────┘
                                      ↕
                               await()/signal()
```

**ReentrantLock 대기 큐**

- `lock()` 호출 시 락이 사용 중이면 대기
- 스레드 상태: `WAITING`
- 락 해제 시 먼저 기다린 스레드부터 깨어남 (비공정 모드에서는 새로 온 스레드가 먼저 가져갈 수 있음)

**Condition 대기 공간**

- `await()` 호출한 스레드들이 대기
- 스레드 상태: `WAITING` 또는 `TIMED_WAITING`
- `signal()` 또는 `signalAll()`로 깨어남

## Condition의 장점

```java
// ✅ ReentrantLock + Condition
consumerCond.signal(); // 항상 Consumer만 깨움
producerCond.signal(); // 항상 Producer만 깨움

// ❌ synchronized + notify
notify(); // 🎲 누가 깨어날지 고를 수 없음
```

엉뚱한 스레드를 깨웠다가 다시 재우는 일이 사라집니다.

## BlockingQueue: 표준 라이브러리에 있는 해결책

### BlockingQueue 소개

```text
🎁 BlockingQueue = ReentrantLock + Condition + Queue의 완전체

   사용자 코드                    BlockingQueue 내부
┌─────────────────┐           ┌──────────────────────────────┐
│ queue.put(data) │ ────────→ │ lock.lock()                 │
│                 │           │ while(queue.isFull())       │
│                 │           │   notFull.await()           │
│                 │           │ queue.add(data)             │
│                 │           │ notEmpty.signal()           │
│                 │           │ lock.unlock()               │
└─────────────────┘           └──────────────────────────────┘
```

### 특징

- 스레드를 **차단(blocking)** 할 수 있는 큐
- **데이터 추가 차단**: 큐가 가득 차면 공간이 생길 때까지 대기
- **데이터 획득 차단**: 큐가 비어있으면 데이터가 들어올 때까지 대기
- `ArrayBlockingQueue`, `LinkedBlockingQueue`는 내부적으로 ReentrantLock + Condition으로 구현

### 주요 구현체

```java
// 🏗️ 배열 기반 - 크기 고정
ArrayBlockingQueue<String> arrayQueue = new ArrayBlockingQueue<>(10);

// 🔗 링크 기반 - 크기 선택 가능
LinkedBlockingQueue<String> linkedQueue = new LinkedBlockingQueue<>(); // 사실상 무한 (Integer.MAX_VALUE)
LinkedBlockingQueue<String> boundedLinked = new LinkedBlockingQueue<>(100); // 제한
```

## BlockingQueue 메서드 전략

### 4가지 처리 전략

| 동작 | 예외 발생 | 특별한 값 반환 | 계속 대기 | 시간 제한 대기 |
| --- | --- | --- | --- | --- |
| 추가 | `add(e)` | `offer(e)` → false | `put(e)` | `offer(e, time, unit)` |
| 제거 | `remove()` | `poll()` → null | `take()` | `poll(time, unit)` |
| 확인 | `element()` | `peek()` → null | 해당 없음 | 해당 없음 |

### 전략별 상세 설명

### 1. Throws Exception 전략

```java
// 🔥 예외 발생 방식 - 즉시 실패
try {
    queue.add("data");        // 큐 가득참 → IllegalStateException
    String data = queue.remove(); // 큐 비어있음 → NoSuchElementException
} catch (Exception e) {
    log("큐 상태 문제: " + e.getMessage());
}
```

### 2. Special Value 전략

```java
// 🔄 특별값 반환 방식 - 상태 확인 가능
boolean success = queue.offer("data"); // 가득참 → false
String data = queue.poll();            // 비어있음 → null

if (success) {
    log("데이터 추가 성공");
} else {
    log("큐가 가득참");
}
```

### 3. Blocks 전략

```java
// ⏳ 대기 방식 - 조건 만족까지 무한 대기
try {
    queue.put("data");    // 공간 생길 때까지 대기
    String data = queue.take(); // 데이터 들어올 때까지 대기
} catch (InterruptedException e) {
    log("대기 중 인터럽트 발생");
}
```

### 4. Times Out 전략

```java
// ⏰ 시간제한 대기 방식
try {
    boolean success = queue.offer("data", 1, TimeUnit.SECONDS);
    String data = queue.poll(2, TimeUnit.SECONDS);

    if (success) {
        log("1초 내 추가 성공");
    } else {
        log("1초 대기 후 포기");
    }
} catch (InterruptedException e) {
    log("대기 중 인터럽트");
}
```

## BlockingQueue 구현 예제 비교

### BoundedQueueV6\_1: 완전 대기 방식

```java
public class BoundedQueueV6_1<T> implements BoundedQueue<T> {
    private final BlockingQueue<T> queue;

    public BoundedQueueV6_1(int max) {
        this.queue = new ArrayBlockingQueue<>(max);
    }

    @Override
    public void put(T data) {
        try {
            queue.put(data); // ⏳ 무한 대기
            log("[" + Thread.currentThread().getName() + "] 저장: " + data);
        } catch (InterruptedException e) {
            throw new RuntimeException(e);
        }
    }

    @Override
    public T take() {
        try {
            T data = queue.take(); // ⏳ 무한 대기
            log("[" + Thread.currentThread().getName() + "] 획득: " + data);
            return data;
        } catch (InterruptedException e) {
            throw new RuntimeException(e);
        }
    }
}
```

### BoundedQueueV6\_2: 즉시 반환 방식

```java
public class BoundedQueueV6_2<T> implements BoundedQueue<T> {
    private final BlockingQueue<T> queue;

    public BoundedQueueV6_2(int max) {
        this.queue = new ArrayBlockingQueue<>(max);
    }

    @Override
    public void put(T data) {
        boolean result = queue.offer(data); // 🔄 즉시 반환
        if (result) {
            log("[" + Thread.currentThread().getName() + "] 저장 성공: " + data);
        } else {
            log("[" + Thread.currentThread().getName() + "] 저장 실패: 큐 가득참");
        }
    }

    @Override
    public T take() {
        T data = queue.poll(); // 🔄 즉시 반환
        if (data != null) {
            log("[" + Thread.currentThread().getName() + "] 획득 성공: " + data);
        } else {
            log("[" + Thread.currentThread().getName() + "] 획득 실패: 큐 비어있음");
        }
        return data;
    }
}
```

### BoundedQueueV6\_3: 시간 제한 방식

```java
public class BoundedQueueV6_3<T> implements BoundedQueue<T> {
    private final BlockingQueue<T> queue;

    public BoundedQueueV6_3(int max) {
        this.queue = new ArrayBlockingQueue<>(max);
    }

    @Override
    public void put(T data) {
        try {
            // ⏰ 1나노초만 대기 (거의 즉시 포기)
            boolean result = queue.offer(data, 1, TimeUnit.NANOSECONDS);
            if (result) {
                log("저장 성공: " + data);
            } else {
                log("저장 실패: 시간 초과");
            }
        } catch (InterruptedException e) {
            throw new RuntimeException(e);
        }
    }

    @Override
    public T take() {
        try {
            // ⏰ 2초 대기
            T data = queue.poll(2, TimeUnit.SECONDS);
            if (data != null) {
                log("획득 성공: " + data);
            } else {
                log("획득 실패: 2초 시간 초과");
            }
            return data;
        } catch (InterruptedException e) {
            throw new RuntimeException(e);
        }
    }
}
```

## 실행 결과 비교 (예시)

### 완전 대기 방식 (V6\_1)

```text
🕐 실행 로그
[producer1] 저장: data1
[producer1] 저장: data2
                        (producer1은 put()에서 대기, 출력 없음)
[consumer1] 획득: data1
[producer1] 저장: data3  (대기 해제)
[consumer1] 획득: data2
```

### 즉시 반환 방식 (V6\_2)

```text
🕐 실행 로그
[producer1] 저장 성공: data1
[producer1] 저장 성공: data2
[producer1] 저장 실패: 큐 가득참
[consumer1] 획득 성공: data1
[consumer1] 획득 성공: data2
[consumer1] 획득 실패: 큐 비어있음
```

### 시간 제한 방식 (V6\_3)

```text
🕐 실행 로그
[producer1] 저장 성공: data1
[producer1] 저장 성공: data2
[producer1] 저장 실패: 시간 초과
[consumer1] 획득 성공: data1
[consumer1] 획득 성공: data2
[consumer1] 획득 실패: 2초 시간 초과
```

## 누가 만들었을까

`ReentrantLock`, `Condition`, `BlockingQueue`, `ThreadPoolExecutor`가 들어 있는 `java.util.concurrent` 패키지는 Doug Lea가 이끈 JSR-166에서 나왔고 Java 5에 들어왔습니다. 생산자-소비자 큐를 직접 만들어 보는 것은 원리를 이해하는 데 좋지만, 실무에서는 이 패키지를 씁니다.

## 스레드 상태 비교 정리

| 구분 | synchronized | ReentrantLock |
| --- | --- | --- |
| 락 획득 대기 | Entry Set, `BLOCKED` | 락 대기 큐, `WAITING` |
| 조건 대기 | Wait Set, `WAITING`/`TIMED_WAITING` | Condition 큐, `WAITING`/`TIMED_WAITING` |
| 조건 대기 공간 | 1개 | 여러 개 |
| 깨우기 | `notify()` - 대상을 고를 수 없음 | `signal()` - 조건별로 깨움 |
| 공정성 | 비공정만 | 공정/비공정 선택 |

## 무엇을 쓸까

| 상황 | 권장 |
| --- | --- |
| 간단한 동기화 | `synchronized` |
| 조건이 여러 개인 대기 | `ReentrantLock` + `Condition` |
| 생산자-소비자 패턴 | `BlockingQueue` |

---

## 정리

> **핵심 세 줄**
>
> - lock.newCondition()으로 notFull, notEmpty처럼 대기 공간을 나누고 signal()로 필요한 쪽만 깨운다.
> - BlockingQueue는 이 구조를 미리 만들어 둔 표준 도구다 (ArrayBlockingQueue, LinkedBlockingQueue 등).
> - 큐가 꽉 찼을 때의 처리는 4가지다: 예외(add), 즉시 반환(offer), 계속 대기(put), 시간 제한 대기(offer + 시간).

### 소스 코드

- [bounded 패키지 (BoundedQueueV4~V6)](https://github.com/KMGeon/thread/tree/master/src/main/java/me/geon/thread/bounded)
- 처음 공부할 때 쓴 노트: [docs/LockCondition.md](https://github.com/KMGeon/thread/blob/master/docs/LockCondition.md)

## 시리즈 목록

[시작 글: 전체 흐름 한눈에 보기](/java-thread-overview/)

1. [스레드 생명주기와 6가지 상태](/java-thread-lifecycle/)
2. [메모리 가시성과 volatile](/java-volatile-memory-visibility/)
3. [join으로 스레드 끝날 때까지 기다리기](/java-thread-join/)
4. [인터럽트로 스레드 안전하게 멈추기](/java-thread-interrupt/)
5. [wait/notify와 생산자-소비자 문제](/java-wait-notify-producer-consumer/)
6. [synchronized의 한계와 ReentrantLock](/java-reentrantlock/)
7. **Lock Condition과 BlockingQueue** (지금 읽는 글)
8. [스레드 안전한 컬렉션](/java-concurrent-collections/)
9. [Executor와 스레드 풀](/java-executor-thread-pool/)
10. [Future와 CompletableFuture](/java-future-completablefuture/)
11. [동기·비동기와 블로킹·논블로킹](/java-sync-async-blocking-nonblocking/)

이전: [synchronized의 한계와 ReentrantLock](/java-reentrantlock/) · 다음: [스레드 안전한 컬렉션](/java-concurrent-collections/)
