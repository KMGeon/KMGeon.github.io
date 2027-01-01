---
layout: post
title: "자바 멀티스레드 2편 - 메모리 가시성과 volatile"
date: 2025-08-16 09:02:00 +0900
category: Server
tags: ["Java", "멀티스레드", "volatile", "JMM"]
excerpt: "다른 스레드가 바꾼 값이 보이지 않는 이유와 volatile이 보장하는 것, 보장하지 않는 것"
permalink: /java-volatile-memory-visibility/
---

> **자바 멀티스레드 시리즈** · 2 / 11  
> 김영한 님의 인프런 강의 [김영한의 실전 자바 - 고급 1편, 멀티스레드와 동시성](https://www.inflearn.com/course/김영한의-실전-자바-고급-1)를 듣고 공부한 내용을 정리했습니다.

분명히 값을 바꿨는데 다른 스레드는 바뀐 값을 못 보는 일이 생깁니다. 원인은 CPU 캐시와 컴파일러 최적화입니다. 이 글에서는 이 "메모리 가시성" 문제가 왜 생기는지, volatile이 어떻게 해결하는지, 그리고 volatile로는 해결되지 않는 것이 무엇인지 정리합니다.

---

## 1. 메모리 가시성(Memory Visibility) 개념

### 메모리 가시성이란?

**메모리 가시성(Memory Visibility)**은 멀티스레드 환경에서 **한 스레드가 변경한 값이 다른 스레드에서 언제 보이는지**에 대한 문제입니다.

```mermaid
graph TD
    A[Thread A: 변수 X = 10] --> B[메인 메모리 X = 10]
    B --> C[Thread B: X 값을 읽음]

    D[Thread A: X = 20으로 변경] --> E{메모리 가시성 문제}
    E -->|즉시 반영| F[Thread B: X = 20 즉시 확인]
    E -->|지연 반영| G[Thread B: X = 10으로 계속 인식]

    style E fill:#ff9999
    style G fill:#ffcccc
```

### 가시성 문제 발생 조건

| 조건 | 설명 | 결과 |
| --- | --- | --- |
| **멀티스레드 환경** | 2개 이상의 스레드가 동시 실행 | 필수 조건 |
| **공유 변수 접근** | 같은 변수를 여러 스레드가 접근 | 데이터 경합 가능성 |
| **CPU 캐시 사용** | 각 스레드가 독립적인 캐시 사용 | 불일치 발생 |
| **동기화 부재** | volatile, synchronized 등 미사용 | 가시성 문제 발생 |

---

## 2. CPU 캐시와 메모리 구조

### 메모리 계층 구조

```mermaid
graph TB
    subgraph "CPU Core 1"
        L1_1[L1 Cache]
        L2_1[L2 Cache]
    end

    subgraph "CPU Core 2"
        L1_2[L1 Cache]
        L2_2[L2 Cache]
    end

    L3[L3 Cache<br/>공유 캐시]
    RAM[Main Memory<br/>RAM]

    L1_1 --> L2_1
    L1_2 --> L2_2
    L2_1 --> L3
    L2_2 --> L3
    L3 --> RAM

    style L1_1 fill:#ff9999
    style L1_2 fill:#99ccff
    style RAM fill:#90EE90
```

### 메모리 접근 속도 비교

| 메모리 종류 | 접근 시간 | 크기 | 스레드 공유 |
| --- | --- | --- | --- |
| **L1 Cache** | 약 4 cycles | 32-64KB | ❌ (코어별 독립) |
| **L2 Cache** | 약 12~15 cycles | 256KB-1MB | ❌ (코어별 독립) |
| **L3 Cache** | 약 40 cycles | 8-32MB | ✅ (코어간 공유) |
| **Main Memory** | 약 200 cycles 이상 | 수 GB 이상 | ✅ (전체 공유) |

수치는 CPU마다 다릅니다. 메인 메모리로 갈수록 수십 배 느려진다는 점만 보면 됩니다.

### 캐시 동작 메커니즘

```mermaid
sequenceDiagram
    participant T1 as Thread 1
    participant C1 as CPU1 Cache
    participant MM as Main Memory
    participant C2 as CPU2 Cache
    participant T2 as Thread 2

    Note over T1,T2: 초기 상태: runFlag = true

    T1->>C1: runFlag 읽기 요청
    C1->>MM: 캐시 미스 - 메인 메모리 접근
    MM-->>C1: runFlag = true 반환
    C1-->>T1: true 반환

    T2->>C2: runFlag 읽기 요청
    C2->>MM: 캐시 미스 - 메인 메모리 접근
    MM-->>C2: runFlag = true 반환
    C2-->>T2: true 반환

    Note over T1,T2: Thread 1에서 runFlag = false로 변경

    T1->>C1: runFlag = false 쓰기
    Note right of C1: 캐시에만 저장<br/>메인 메모리 즉시 반영 안됨

    T2->>C2: runFlag 읽기
    C2-->>T2: true 반환 (캐시 값)

    Note over T1,T2: 가시성 문제 발생!
```

---

## 3. 가시성 문제 실제 예제 분석

### 문제 상황 코드

```java
public class MemoryVisibilityProblem {
    private boolean runFlag = true;  // volatile 없음!

    public static void main(String[] args) throws InterruptedException {
        MemoryVisibilityProblem task = new MemoryVisibilityProblem();

        // Work 스레드 시작
        Thread workThread = new Thread(() -> {
            int count = 0;
            while (task.runFlag) {  // 캐시된 값 계속 읽음
                count++;
            }
            System.out.println("Work 스레드 종료, count: " + count);
        });

        workThread.start();
        Thread.sleep(1000);  // 1초 대기

        System.out.println("Main에서 runFlag = false 설정");
        task.runFlag = false;  // 메인 스레드 캐시에만 반영

        System.out.println("Main 스레드 종료");
    }
}
```

### 실행 결과 분석

| 시간 | Main Thread | Work Thread | 문제점 |
| --- | --- | --- | --- |
| 0ms | 프로그램 시작 | while 루프 시작 | 정상 |
| 1000ms | runFlag = false 설정 | 여전히 while 루프 실행 | **가시성 문제!** |
| 1001ms~ | 프로그램 종료 예상 | 무한 루프 계속... | **프로그램 종료 안됨** |

> **그림은 이해를 돕기 위한 단순화입니다.** 실제 CPU는 캐시 일관성 프로토콜로 코어 사이의 캐시를 맞춥니다. 위 코드가 끝나지 않는 직접적인 이유는 대개 JIT 컴파일러입니다. `runFlag`가 루프 안에서 바뀌지 않는다고 보고 값을 한 번만 읽도록 최적화하기 때문입니다.
> 실제로 Java 25에서 돌려 보면 기본 실행은 끝나지 않지만, 최적화를 끈 `java -Xint`로 실행하면 바로 끝납니다. 원인이 무엇이든 `volatile`이 없으면 자바 메모리 모델은 변경이 보인다고 보장하지 않습니다.

### 메모리 상태 변화

```mermaid
graph LR
    subgraph "시작 시점"
        MM1[Main Memory<br/>runFlag = true]
        C1_1[CPU1 Cache<br/>runFlag = true]
        C2_1[CPU2 Cache<br/>runFlag = true]
    end

    subgraph "Main이 false로 변경 후"
        MM2[Main Memory<br/>runFlag = true]
        C1_2[CPU1 Cache<br/>runFlag = false]
        C2_2[CPU2 Cache<br/>runFlag = true]
    end

    style C1_2 fill:#ff9999
    style C2_2 fill:#ffcccc
```

---

## 4. volatile 키워드의 동작 원리

### volatile의 역할

**volatile** 변수를 읽으면 **다른 스레드가 마지막으로 쓴 값**이 보이도록 보장합니다. 흔히 "메인 메모리에서 직접 읽고 쓴다"고 설명하는데, 아래 그림도 그 모델로 그렸습니다.

```java
public class VolatileSolution {
    private volatile boolean runFlag = true;  // volatile 추가!

    // 동일한 코드...
}
```

### volatile 동작 메커니즘

```mermaid
sequenceDiagram
    participant T1 as Thread 1
    participant MM as Main Memory
    participant T2 as Thread 2

    Note over T1,T2: volatile boolean runFlag = true

    T1->>MM: runFlag 읽기 (캐시 우회)
    MM-->>T1: true 반환

    T2->>MM: runFlag 읽기 (캐시 우회)
    MM-->>T2: true 반환

    Note over T1,T2: Thread 1에서 runFlag = false로 변경

    T1->>MM: runFlag = false 직접 쓰기
    Note right of MM: 즉시 메인 메모리 반영

    T2->>MM: runFlag 읽기 (캐시 우회)
    MM-->>T2: false 반환 (즉시 반영!)

    Note over T1,T2: 가시성 문제 해결!
```

### volatile vs 일반 변수 비교

| 특성 | 일반 변수 | volatile 변수 |
| --- | --- | --- |
| **가시성 보장** | ❌ 보장 안됨 | ✅ 보장 |
| **성능** | 컴파일러 최적화 가능 | 최적화가 제한되어 느려질 수 있음 |
| **원자성** | ❌ 보장 안됨 | 단순 읽기/쓰기만 ✅, `count++`는 ❌ |
| **사용 시기** | 한 스레드만 쓰는 변수 | 멀티스레드 플래그 변수 |

---

## 5. Java Memory Model과 happens-before

### happens-before 규칙

**happens-before** 관계는 메모리 작업의 순서와 가시성을 보장하는 핵심 개념입니다.

| 규칙 | 설명 | 예시 |
| --- | --- | --- |
| **Program Order** | 한 스레드 안에서는 코드 순서대로 보임 | `x = 1; y = 2;` |
| **Monitor Lock** | 락 해제 → 같은 락의 다음 획득 | `synchronized(obj) {...}` |
| **Volatile Variable** | volatile 변수 쓰기 → 읽기 순서 보장 | `volatile boolean flag;` |
| **Thread Start** | `thread.start()` → `thread.run()` | 스레드 시작 보장 |
| **Thread Join** | `thread` 종료 → `thread.join()` 완료 | 스레드 완료 대기 |

### volatile happens-before 예제

```java
public class HappensBeforeExample {
    private int data = 0;
    private volatile boolean ready = false;

    // Writer Thread
    public void writer() {
        data = 42;           // 1. 일반 변수 쓰기
        ready = true;        // 2. volatile 변수 쓰기
    }

    // Reader Thread
    public void reader() {
        if (ready) {         // 3. volatile 변수 읽기
            System.out.println(data); // 4. 항상 42 출력 보장!
        }
    }
}
```

**happens-before 보장**: `1 → 2 → 3 → 4` 순서로 메모리 효과가 보임

---

## 6. volatile 사용 시나리오와 한계

### volatile 적절한 사용 사례

| 사용 사례 | 설명 | 예제 |
| --- | --- | --- |
| **상태 플래그** | 스레드 종료 신호 | `volatile boolean running;` |
| **쓰는 스레드가 하나인 값** | 한 스레드만 갱신하고 나머지는 읽기만 하는 통계 | `volatile long requestCount;` |
| **더블 체크 락킹** | 싱글톤 패턴 최적화 | `volatile Instance instance;` |
| **프로그레스 표시** | 작업 진행률 표시 | `volatile int progress;` |

### volatile 부적절한 사용 사례

```java
// ❌ 잘못된 예: 복합 연산
private volatile int counter = 0;

public void increment() {
    counter++;  // 읽기 → 증가 → 쓰기 (원자적이지 않음!)
}

// ✅ 올바른 해결책: AtomicInteger 사용
private AtomicInteger atomicCounter = new AtomicInteger(0);

public void safeIncrement() {
    atomicCounter.incrementAndGet();  // 원자적 연산
}
```

### volatile의 한계

| 한계 | 설명 | 해결책 |
| --- | --- | --- |
| **원자성 미보장** | 복합 연산 시 중간 상태 노출 | `AtomicXXX`, `synchronized` |
| **성능 오버헤드** | 컴파일러·CPU 최적화가 제한됨 | 필요한 곳에만 사용 |
| **복잡한 동기화** | 여러 변수간 일관성 보장 안됨 | `synchronized`, `Lock` |

---

## 7. 실전 패턴과 베스트 프랙티스

### 패턴 1: 더블 체크 락킹 (Double-Checked Locking)

```java
public class Singleton {
    private static volatile Singleton instance;  // volatile 필수!

    public static Singleton getInstance() {
        if (instance == null) {           // 1차 체크 (락 없이)
            synchronized (Singleton.class) {
                if (instance == null) {   // 2차 체크 (락 내에서)
                    instance = new Singleton();
                }
            }
        }
        return instance;
    }
}
```

### 패턴 2: Producer-Consumer 플래그

```java
public class ProducerConsumer {
    private volatile boolean dataReady = false;
    private String data;

    // Producer
    public void produce() {
        data = "Important Data";  // 1. 데이터 준비
        dataReady = true;         // 2. volatile 플래그 설정
    }

    // Consumer
    public void consume() {
        while (!dataReady) {      // 3. volatile 플래그 체크
            Thread.yield();
        }
        processData(data);        // 4. 데이터 처리 (항상 유효)
    }
}
```

### 패턴 3: 진행률 모니터링

```java
public class ProgressMonitor {
    private volatile int progress = 0;
    private volatile boolean completed = false;

    // Worker Thread
    public void doWork() {
        for (int i = 0; i <= 100; i++) {
            // 실제 작업 수행
            performTask(i);

            // 진행률 업데이트 (다른 스레드에서 즉시 확인 가능)
            progress = i;
        }
        completed = true;
    }

    // Monitor Thread
    public void monitorProgress() {
        while (!completed) {
            System.out.printf("진행률: %d%%\n", progress);
            try {
                Thread.sleep(100);
            } catch (InterruptedException e) {
                break;
            }
        }
    }
}
```

---

## 8. 테스트할 때 주의할 점

가시성 문제는 재현이 잘 안 됩니다. 루프 안에 `System.out.println()`이나 `AtomicLong` 연산을 넣으면 내부의 동기화 때문에 문제가 사라져 보일 수 있습니다. "로그를 넣었더니 잘 된다"는 고쳐진 것이 아닙니다.

---

## 9. 요약 및 가이드라인

### 사용 가이드라인

| 상황 | 권장 방법 | 이유 |
| --- | --- | --- |
| **단순 플래그 변수** | `volatile boolean` | 가시성만 필요 |
| **카운터 변수** | `AtomicInteger` | 원자성 필요 |
| **복잡한 상태 관리** | `synchronized` | 여러 변수 일관성 |

### 주의사항

```java
// ❌ 흔한 실수들
volatile int count = 0;
count++;  // 원자적이지 않음!

volatile List<String> list = new ArrayList<>();
list.add("item");  // 리스트 내용 변경은 volatile로 보호되지 않음!

// ✅ 올바른 사용
volatile boolean flag = false;  // 단순 플래그
AtomicInteger atomicCount = new AtomicInteger();  // 원자적 카운터
```

## 정리

> **핵심 세 줄**
>
> - CPU 캐시와 컴파일러 최적화 때문에, 한 스레드의 변경이 다른 스레드에 늦게 보이거나 안 보일 수 있다.
> - volatile 변수는 마지막으로 쓴 값이 보이도록 가시성을 보장하고, happens-before 관계를 만든다.
> - volatile은 원자성을 보장하지 않는다. count++ 같은 복합 연산에는 synchronized나 Atomic 클래스가 필요하다.

### 소스 코드

- [volatile\_1.java](https://github.com/KMGeon/thread/blob/master/src/main/java/me/geon/thread/volatile_1.java)
- 처음 공부할 때 쓴 노트: [docs/volatile.md](https://github.com/KMGeon/thread/blob/master/docs/volatile.md)

## 시리즈 목록

[시작 글: 전체 흐름 한눈에 보기](/java-thread-overview/)

1. [스레드 생명주기와 6가지 상태](/java-thread-lifecycle/)
2. **메모리 가시성과 volatile** (지금 읽는 글)
3. [join으로 스레드 끝날 때까지 기다리기](/java-thread-join/)
4. [인터럽트로 스레드 안전하게 멈추기](/java-thread-interrupt/)
5. [wait/notify와 생산자-소비자 문제](/java-wait-notify-producer-consumer/)
6. [synchronized의 한계와 ReentrantLock](/java-reentrantlock/)
7. [Lock Condition과 BlockingQueue](/java-lock-condition-blockingqueue/)
8. [스레드 안전한 컬렉션](/java-concurrent-collections/)
9. [Executor와 스레드 풀](/java-executor-thread-pool/)
10. [Future와 CompletableFuture](/java-future-completablefuture/)
11. [동기·비동기와 블로킹·논블로킹](/java-sync-async-blocking-nonblocking/)

이전: [스레드 생명주기와 6가지 상태](/java-thread-lifecycle/) · 다음: [join으로 스레드 끝날 때까지 기다리기](/java-thread-join/)
