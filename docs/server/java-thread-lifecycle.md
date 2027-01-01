---
layout: post
title: "자바 멀티스레드 1편 - 스레드 생명주기와 6가지 상태"
date: 2026-12-18 09:01:00 +0900
category: Server
tags: ["Java", "멀티스레드", "Thread State"]
excerpt: "NEW부터 TERMINATED까지 6가지 스레드 상태와, 어떤 메서드가 상태를 어떻게 바꾸는지 정리"
permalink: /java-thread-lifecycle/
---

> **자바 멀티스레드 시리즈** · 1 / 11  
> 김영한 님의 인프런 강의 [김영한의 실전 자바 - 고급 1편, 멀티스레드와 동시성](https://www.inflearn.com/course/김영한의-실전-자바-고급-1)를 듣고 공부한 내용을 정리했습니다.

스레드를 제대로 다루려면 먼저 "이 스레드가 지금 어떤 상태인가"를 읽을 수 있어야 합니다. 이 글에서는 스레드가 만들어져서 끝날 때까지 거치는 6가지 상태와, 어떤 메서드를 부르면 상태가 어떻게 바뀌는지 정리합니다.

---

## 1. Thread State 상세 분석

### Thread State 전환 다이어그램

```mermaid
stateDiagram-v2
    [*] --> NEW
    NEW --> RUNNABLE: start()
    RUNNABLE --> BLOCKED: synchronized 락 대기
    BLOCKED --> RUNNABLE: 락 획득
    RUNNABLE --> WAITING: wait() / join() / park()
    WAITING --> RUNNABLE: 깨어남
    WAITING --> BLOCKED: notify() 후 락 재획득 대기
    RUNNABLE --> TIMED_WAITING: sleep(ms) / wait(ms) / join(ms)
    TIMED_WAITING --> RUNNABLE: 시간 초과 / 깨어남
    RUNNABLE --> TERMINATED: run() 종료
    TERMINATED --> [*]
```

### 각 상태별 상세 분석

| State | 한글명 | 설명 | 진입 조건 | 탈출 조건 | CPU 할당 |
| --- | --- | --- | --- | --- | --- |
| **NEW** | 생성 | 스레드 객체는 생성되었지만 아직 start() 호출 전 | `new Thread()` | `start()` 호출 | ❌ |
| **RUNNABLE** | 실행가능 | CPU 할당을 받을 수 있는 상태 (대기 중이거나 실행 중) | `start()` 호출<br />대기 상태에서 조건 해제 | 일시 중지 조건 충족<br />실행 완료 | ✅ |
| **BLOCKED** | 차단 | 동기화 락을 기다리는 상태 | `synchronized` 블록/메서드 진입 시도 | 락 획득 성공 | ❌ |
| **WAITING** | 대기 | 다른 스레드의 특정 작업을 무기한 기다림 | `wait()`<br />`join()`<br />`park()` | `notify()/notifyAll()`<br />대상 스레드 종료<br />`unpark()` | ❌ |
| **TIMED\_WAITING** | 시간제한대기 | 지정된 시간 동안 대기 | `sleep(timeout)`<br />`wait(timeout)`<br />`join(timeout)` | 시간 초과<br />조건 충족 | ❌ |
| **TERMINATED** | 종료 | 스레드 실행 완료 또는 예외로 인한 종료 | `run()` 메서드 완료<br />처리되지 않은 예외 | 영구적 (복구 불가) | ❌ |

---

## 2. 상태 전환 시나리오 분석

### 시나리오 1: 정상적인 스레드 실행

```java
Thread thread = new Thread(() -> {
    System.out.println("작업 시작");    // RUNNABLE
    try {
        Thread.sleep(1000);           // TIMED_WAITING
        System.out.println("작업 완료"); // RUNNABLE
    } catch (InterruptedException e) {
        System.out.println("인터럽트됨");
    }
});                                    // NEW

thread.start();                       // NEW → RUNNABLE
// 1초 후 자동으로 TERMINATED
```

**상태 변화**: `NEW` → `RUNNABLE` → `TIMED_WAITING` → `RUNNABLE` → `TERMINATED`

### 시나리오 2: 동기화 락 경합

```java
Object lock = new Object();

// 스레드 1
Thread t1 = new Thread(() -> {
    synchronized (lock) {             // RUNNABLE (락 획득 성공)
        try {
            Thread.sleep(3000);       // TIMED_WAITING
        } catch (InterruptedException e) {}
    }
});

// 스레드 2
Thread t2 = new Thread(() -> {
    synchronized (lock) {             // BLOCKED (락 대기)
        System.out.println("실행됨");   // RUNNABLE (락 획득 후)
    }
});
```

**t2 상태 변화**: `NEW` → `RUNNABLE` → `BLOCKED` → `RUNNABLE` → `TERMINATED`

### 시나리오 3: wait/notify 패턴

```java
Object monitor = new Object();

// 생산자 스레드
Thread producer = new Thread(() -> {
    synchronized (monitor) {
        // 작업 수행
        monitor.notify();             // 대기 중인 스레드 깨움
    }
});

// 소비자 스레드
Thread consumer = new Thread(() -> {
    synchronized (monitor) {
        try {
            monitor.wait();           // 락을 놓고 WAITING 상태로 전환
            // notify를 받으면 락을 다시 얻은 뒤 RUNNABLE로 복귀
        } catch (InterruptedException e) {}
    }
});
```

**consumer 상태 변화**: `NEW` → `RUNNABLE` → `WAITING` → `BLOCKED` → `RUNNABLE` → `TERMINATED`

producer가 락을 놓기 전까지 consumer는 잠깐 `BLOCKED`를 거칩니다. 또 이 예제는 상태 변화만 보여 주려고 단순화한 코드라서, producer가 먼저 실행되면 consumer는 신호를 놓치고 계속 기다립니다. 실제 코드에서는 조건 변수와 `while`을 함께 씁니다.

---

## 3. RUNNABLE 상태 심화 분석

### RUNNABLE의 두 가지 하위 상태

RUNNABLE 상태는 실제로 두 가지 내부 상태를 포함:

| 내부 상태 | 설명 | 특징 |
| --- | --- | --- |
| **Running** | CPU에서 실제 실행 중 | 한 번에 하나의 스레드만 가능 (싱글 코어 기준) |
| **Ready** | 실행 가능하지만 CPU 대기 중 | CPU 스케줄러의 실행 대기열에서 순서 대기 |

```java
// 100개의 RUNNABLE 스레드가 있어도
// 실제 CPU에서 Running 상태는 코어 수만큼만 가능
for (int i = 0; i < 100; i++) {
    new Thread(() -> {
        while (true) {
            // 모든 스레드가 RUNNABLE 상태
            // 하지만 실제 Running은 CPU 코어 수만큼
            System.out.println("실행 중: " + Thread.currentThread().getName());
        }
    }).start();
}
```

### CPU 스케줄링과 상태 변화

```java
// 시간 분할(Time Slicing) 예시
Thread thread = new Thread(() -> {
    for (int i = 0; i < 1000000; i++) {
        // RUNNABLE 상태 유지
        // 하지만 내부적으로는 Running ⟷ Ready 반복
        if (i % 100000 == 0) {
            System.out.println("진행률: " + (i / 10000) + "%");
        }
    }
});
```

**내부 변화**: `Ready` → `Running` → `Ready` → `Running` → ... (빠른 반복)<br />**Java에서 관찰**: 계속 `RUNNABLE` 상태로 표시

---

## 4. 일시 중지 상태 비교 분석

### BLOCKED vs WAITING vs TIMED\_WAITING

| 구분 | BLOCKED | WAITING | TIMED\_WAITING |
| --- | --- | --- | --- |
| **원인** | 동기화 락 경합 | 명시적 대기 호출 | 시간 제한 대기 호출 |
| **해제 조건** | 락 획득 | 외부 신호 (notify 등) | 시간 초과 또는 조건 충족 |
| **제어 가능성** | 수동적 (락 보유자가 해제) | 능동적 (notify로 제어) | 반자동적 (시간으로 보장) |
| **대표 메서드** | `synchronized` 진입 | `wait()`, `join()` | `sleep()`, `wait(timeout)` |
| **인터럽트 반응** | 반응 안함 | `InterruptedException` | `InterruptedException` |

### 실제 동작 차이점

```java
// 1. BLOCKED 상태 - 인터럽트에 반응하지 않음
Thread blockedThread = new Thread(() -> {
    synchronized (lock) { // 다른 스레드가 lock 보유중이면 BLOCKED
        System.out.println("락 획득");
    }
});

// 2. WAITING 상태 - 인터럽트에 즉시 반응
Thread waitingThread = new Thread(() -> {
    synchronized (monitor) {
        try {
            monitor.wait(); // WAITING 상태
        } catch (InterruptedException e) { // 인터럽트 시 즉시 예외
            System.out.println("대기 중 인터럽트됨");
        }
    }
});

// 3. TIMED_WAITING 상태 - 시간 또는 인터럽트로 해제
Thread timedThread = new Thread(() -> {
    try {
        Thread.sleep(5000); // TIMED_WAITING - 5초 또는 인터럽트까지
    } catch (InterruptedException e) {
        System.out.println("수면 중 인터럽트됨");
    }
});
```

---

## 5. 메서드별 상태 변화 매트릭스

### 주요 메서드와 상태 전환

| 메서드 | 호출 전 상태 | 호출 후 상태 | 해제 조건 | 예외 발생 |
| --- | --- | --- | --- | --- |
| `start()` | NEW | RUNNABLE | 즉시 | IllegalThreadStateException |
| `sleep(ms)` | RUNNABLE | TIMED\_WAITING | 시간 초과/인터럽트 | InterruptedException |
| `wait()` | RUNNABLE | WAITING | notify/notifyAll/인터럽트 | InterruptedException |
| `wait(timeout)` | RUNNABLE | TIMED\_WAITING | 시간 초과/notify/인터럽트 | InterruptedException |
| `join()` | RUNNABLE | WAITING | 대상 스레드 종료/인터럽트 | InterruptedException |
| `join(timeout)` | RUNNABLE | TIMED\_WAITING | 시간 초과/대상 종료/인터럽트 | InterruptedException |
| `yield()` | RUNNABLE | RUNNABLE | 즉시 (힌트만 제공) | 없음 |
| `interrupt()` | 모든 상태 | 상태 변화 없음 | 대기 메서드에서 예외 발생 | 없음 |

---

## 6. 상태 확인 및 디버깅

### Thread 상태 모니터링

```java
public class ThreadStateMonitor {
    public static void monitorThread(Thread thread, String description) {
        System.out.printf("[%s] %s - 상태: %s%n",
            System.currentTimeMillis(),
            description,
            thread.getState()
        );
    }

    public static void main(String[] args) {
        Thread worker = new Thread(() -> {
            try {
                Thread.sleep(2000);
                synchronized (ThreadStateMonitor.class) {
                    ThreadStateMonitor.class.wait(1000);
                }
            } catch (InterruptedException e) {
                System.out.println("작업 중단됨");
            }
        });

        monitorThread(worker, "생성 직후");           // NEW
        worker.start();
        monitorThread(worker, "시작 직후");           // RUNNABLE

        try {
            Thread.sleep(100);
            monitorThread(worker, "sleep 중");        // TIMED_WAITING

            Thread.sleep(2500);
            monitorThread(worker, "wait 중");         // TIMED_WAITING

            worker.join();
            monitorThread(worker, "완료 후");         // TERMINATED
        } catch (InterruptedException e) {
            e.printStackTrace();
        }
    }
}
```

### 실행 결과 예시

```text
[1640995200000] 생성 직후 - 상태: NEW
[1640995200001] 시작 직후 - 상태: RUNNABLE
[1640995200101] sleep 중 - 상태: TIMED_WAITING
[1640995202601] wait 중 - 상태: TIMED_WAITING
[1640995203601] 완료 후 - 상태: TERMINATED
```

---

## 7. 상태별 사용 시나리오와 안티패턴

### 상태별 권장 사용법

| 상태 | 권장 사용 시나리오 | 주의사항 |
| --- | --- | --- |
| **NEW** | 스레드 생성 후 설정 작업 | start() 한 번만 호출 가능 |
| **RUNNABLE** | 실제 작업 수행 | CPU 작업은 스레드 수를 코어 수에 맞춤 |
| **BLOCKED** | 동기화가 필요한 공유 자원 접근 | 데드락 주의 |
| **WAITING** | 이벤트 기반 동기화 | spurious wakeup 대비 |
| **TIMED\_WAITING** | 주기적 작업, 타임아웃 필요 시 | 시간 설정 신중히 |
| **TERMINATED** | 리소스 정리, 결과 수집 | 재시작 불가능 |

### 피해야 할 안티패턴

```java
// ❌ 잘못된 예: 무한 루프에서 상태 체크
while (someCondition) {
    if (Thread.currentThread().getState() == Thread.State.RUNNABLE) {
        // 상태 기반 로직 - 권장하지 않음
    }
    Thread.yield(); // 무의미한 yield 호출
}

// ✅ 올바른 예: 조건 변수 사용
synchronized (condition) {
    while (!ready) {
        condition.wait(); // 명확한 대기 조건
    }
    // 실제 작업 수행
}
```

---

## 정리

> **핵심 세 줄**
>
> - 스레드 상태는 NEW, RUNNABLE, BLOCKED, WAITING, TIMED\_WAITING, TERMINATED 6가지다.
> - BLOCKED는 synchronized 락을 기다리는 상태이고, WAITING·TIMED\_WAITING은 join·wait·sleep·park처럼 스스로 기다리는 상태다.
> - RUNNABLE은 "지금 CPU에서 실행 중"과 "실행 차례를 기다리는 중"을 모두 포함한다.

### 소스 코드

- [ThreadState.java](https://github.com/KMGeon/thread/blob/master/src/main/java/me/geon/thread/ThreadState.java)
- [ThreadInfo.java](https://github.com/KMGeon/thread/blob/master/src/main/java/me/geon/thread/ThreadInfo.java)
- 처음 공부할 때 쓴 노트: [docs/Thread\_LifeCycle.md](https://github.com/KMGeon/thread/blob/master/docs/Thread_LifeCycle.md)

## 시리즈 목록

[시작 글: 전체 흐름 한눈에 보기](/java-thread-overview/)

1. **스레드 생명주기와 6가지 상태** (지금 읽는 글)
2. [메모리 가시성과 volatile](/java-volatile-memory-visibility/)
3. [join으로 스레드 끝날 때까지 기다리기](/java-thread-join/)
4. [인터럽트로 스레드 안전하게 멈추기](/java-thread-interrupt/)
5. [wait/notify와 생산자-소비자 문제](/java-wait-notify-producer-consumer/)
6. [synchronized의 한계와 ReentrantLock](/java-reentrantlock/)
7. [Lock Condition과 BlockingQueue](/java-lock-condition-blockingqueue/)
8. [스레드 안전한 컬렉션](/java-concurrent-collections/)
9. [Executor와 스레드 풀](/java-executor-thread-pool/)
10. [Future와 CompletableFuture](/java-future-completablefuture/)
11. [동기·비동기와 블로킹·논블로킹](/java-sync-async-blocking-nonblocking/)

이전: [전체 흐름 한눈에 보기](/java-thread-overview/) · 다음: [메모리 가시성과 volatile](/java-volatile-memory-visibility/)
