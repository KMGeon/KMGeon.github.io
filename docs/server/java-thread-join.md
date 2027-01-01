---
layout: post
title: "자바 멀티스레드 3편 - join으로 스레드 끝날 때까지 기다리기"
date: 2026-12-18 09:03:00 +0900
category: Server
tags: ["Java", "멀티스레드", "join"]
excerpt: "join()의 동작 원리와 순차 실행·결과 모으기·타임아웃 사용법, 주의할 점"
permalink: /java-thread-join/
---

> **자바 멀티스레드 시리즈** · 3 / 11  
> 김영한 님의 인프런 강의 [김영한의 실전 자바 - 고급 1편, 멀티스레드와 동시성](https://www.inflearn.com/course/김영한의-실전-자바-고급-1)를 듣고 공부한 내용을 정리했습니다.
>
> 예제의 `log()`, `logger()`, `timeSleep()`은 출력과 대기를 짧게 쓰려고 만든 도우미 메서드입니다. ([전체 코드](https://github.com/KMGeon/thread))

다른 스레드의 작업이 끝나야 다음 단계로 넘어갈 수 있는 경우가 많습니다. 이 글에서는 join()이 어떻게 동작하는지, 순차 실행·결과 모으기·타임아웃 같은 상황에서 어떻게 쓰는지, 그리고 주의할 함정을 정리합니다.

---

## 1. Thread Join 개념과 동작 원리

### Join이란?

**Thread Join**은 **한 스레드가 다른 스레드의 완료를 기다리는 동기화 메커니즘**입니다.

```java
// 기본 개념
Thread workerThread = new Thread(() -> {
    // 작업 수행
});

workerThread.start();
workerThread.join(); // ← 메인 스레드가 workerThread 완료까지 대기
```

### Join 메서드 종류와 특징

| 메서드 | 반환 타입 | 대기 상태 | 설명 | 사용 시나리오 |
| --- | --- | --- | --- | --- |
| `join()` | void | WAITING | 대상 스레드가 종료될 때까지 무한 대기 | 필수 작업 완료 대기 |
| `join(long millis)` | void | TIMED\_WAITING | 지정 시간만큼 대기, 시간 초과 시 복귀 | 타임아웃이 필요한 작업 |
| `join(long millis, int nanos)` | void | TIMED\_WAITING | 밀리초 + 나노초 단위의 정밀한 대기 | 고정밀 타이밍 제어 |

### 상태 전환 다이어그램

```text
호출 스레드 (caller):
RUNNABLE → target.join() → WAITING/TIMED_WAITING → target 종료 → RUNNABLE

대상 스레드 (target):
독립적으로 실행 → run() 메서드 완료 → TERMINATED (호출 스레드 깨움)
```

---

## 2. Join 동작 메커니즘 상세 분석

### 내부 동작 원리

```java
// Thread.join()의 내부 동작 (플랫폼 스레드 기준, 단순화 버전)
public final void join() throws InterruptedException {
    synchronized (this) {
        while (isAlive()) {  // 스레드가 살아있는 동안
            wait(0);         // 현재 스레드를 WAITING 상태로
        }
        // 스레드가 끝나면 JVM이 notifyAll()을 호출함
    }
}
```

**핵심 포인트:**

1. `join()`은 **내부적으로 wait/notify 메커니즘** 사용
2. 대상 스레드가 종료되면 **JVM이 자동으로 `notifyAll()` 호출**
3. 호출 스레드는 **synchronized 블록에서 대기**

### 시간 기반 Join의 동작

```java
public final void join(long millis) throws InterruptedException {
    synchronized (this) {
        long startTime = System.currentTimeMillis();
        long remaining = millis;

        while (isAlive() && remaining > 0) {
            wait(remaining);  // 남은 시간만큼 대기
            remaining = millis - (System.currentTimeMillis() - startTime);
        }
    }
}
```

---

## 3. 실전 시나리오별 Join 활용

### 시나리오 1: 순차 실행 보장

```java
public class SequentialExecution {
    public static void main(String[] args) {
        System.out.println("=== 순차 실행 보장 예제 ===");

        Thread step1 = new Thread(() -> {
            System.out.println("[Step 1] 데이터 로딩 시작");
            timeSleep(2000);
            System.out.println("[Step 1] 데이터 로딩 완료");
        });

        Thread step2 = new Thread(() -> {
            System.out.println("[Step 2] 데이터 처리 시작");
            timeSleep(1500);
            System.out.println("[Step 2] 데이터 처리 완료");
        });

        Thread step3 = new Thread(() -> {
            System.out.println("[Step 3] 결과 저장 시작");
            timeSleep(1000);
            System.out.println("[Step 3] 결과 저장 완료");
        });

        try {
            // 순차적 실행 보장
            step1.start();
            step1.join();    // Step 1 완료까지 대기

            step2.start();
            step2.join();    // Step 2 완료까지 대기

            step3.start();
            step3.join();    // Step 3 완료까지 대기

            System.out.println("모든 단계 완료!");
        } catch (InterruptedException e) {
            System.out.println("작업이 중단되었습니다.");
        }
    }
}
```

**실행 결과:**

```text
=== 순차 실행 보장 예제 ===
[Step 1] 데이터 로딩 시작
[Step 1] 데이터 로딩 완료
[Step 2] 데이터 처리 시작
[Step 2] 데이터 처리 완료
[Step 3] 결과 저장 시작
[Step 3] 결과 저장 완료
모든 단계 완료!
```

### 시나리오 2: 병렬 작업 후 결과 수집

```java
public class ParallelWorkCollection {
    public static void main(String[] args) {
        System.out.println("=== 병렬 작업 후 결과 수집 ===");

        List<Integer> results = Collections.synchronizedList(new ArrayList<>());
        List<Thread> workers = new ArrayList<>();

        // 5개의 워커 스레드 생성
        for (int i = 1; i <= 5; i++) {
            final int workerId = i;
            Thread worker = new Thread(() -> {
                System.out.printf("[Worker %d] 작업 시작%n", workerId);

                // 각기 다른 시간의 작업 시뮬레이션
                timeSleep(workerId * 500);

                int result = workerId * workerId;
                results.add(result);

                System.out.printf("[Worker %d] 작업 완료 - 결과: %d%n", workerId, result);
            });

            workers.add(worker);
            worker.start(); // 모든 워커를 동시에 시작
        }

        try {
            // 모든 워커의 완료를 기다림
            for (Thread worker : workers) {
                worker.join();
            }

            // 결과 수집 및 출력
            System.out.println("=== 최종 결과 ===");
            System.out.println("수집된 결과: " + results);
            System.out.println("결과 합계: " + results.stream().mapToInt(Integer::intValue).sum());

        } catch (InterruptedException e) {
            System.out.println("작업 수집 중 중단되었습니다.");
        }
    }
}
```

**실행 결과:**

```text
=== 병렬 작업 후 결과 수집 ===
[Worker 1] 작업 시작
[Worker 2] 작업 시작
[Worker 3] 작업 시작
[Worker 4] 작업 시작
[Worker 5] 작업 시작
[Worker 1] 작업 완료 - 결과: 1
[Worker 2] 작업 완료 - 결과: 4
[Worker 3] 작업 완료 - 결과: 9
[Worker 4] 작업 완료 - 결과: 16
[Worker 5] 작업 완료 - 결과: 25
=== 최종 결과 ===
수집된 결과: [1, 4, 9, 16, 25]
결과 합계: 55
```

### 시나리오 3: 타임아웃이 있는 Join

```java
public class TimeoutJoinExample {
    public static void main(String[] args) {
        System.out.println("=== 타임아웃 Join 예제 ===");

        Thread longRunningTask = new Thread(() -> {
            System.out.println("[Task] 긴 작업 시작");
            timeSleep(5000); // 5초 작업
            System.out.println("[Task] 긴 작업 완료");
        });

        longRunningTask.start();

        try {
            System.out.println("[Main] 최대 3초까지만 기다림");

            // 3초 동안만 대기
            longRunningTask.join(3000);

            if (longRunningTask.isAlive()) {
                System.out.println("[Main] 타임아웃! 작업이 아직 진행 중");
                System.out.println("[Main] 작업에 중단 요청");
                longRunningTask.interrupt();

                // 중단 후 정리 대기 (최대 1초)
                longRunningTask.join(1000);

                if (longRunningTask.isAlive()) {
                    System.out.println("[Main] 작업이 인터럽트에 반응하지 않음");
                }
            } else {
                System.out.println("[Main] 작업이 정상적으로 완료됨");
            }

        } catch (InterruptedException e) {
            System.out.println("[Main] 대기 중 인터럽트됨");
        }

        System.out.println("[Main] 메인 스레드 종료");
    }
}
```

---

## 4. Join vs 다른 동기화 메커니즘 비교

### 동기화 방법 비교표

| 방법 | 용도 | 장점 | 단점 | 적합한 시나리오 |
| --- | --- | --- | --- | --- |
| **Thread.join()** | 스레드 완료 대기 | 간단, 직관적 | 스레드별로만 가능 | 순차 실행, 결과 수집 |
| **CountDownLatch** | N개 작업 완료 대기 | 유연한 카운팅 | 재사용 불가 | 여러 작업의 일괄 대기 |
| **Future.get()** | 결과값 대기 | 결과 반환 가능 | ExecutorService 필요 | 비동기 작업 결과 처리 |
| **CompletableFuture** | 비동기 작업 체이닝 | 체이닝 가능, 조합 가능 | 복잡성 증가 | 복잡한 비동기 워크플로우 |

### 실제 비교 예제

```java
// 1. Thread.join() 방식
public void joinApproach() throws InterruptedException {
    List<Thread> threads = createWorkerThreads();
    threads.forEach(Thread::start);

    for (Thread thread : threads) {
        thread.join(); // 각 스레드 완료 대기
    }
}

// 2. CountDownLatch 방식
public void countDownLatchApproach() throws InterruptedException {
    int threadCount = 5;
    CountDownLatch latch = new CountDownLatch(threadCount);

    for (int i = 0; i < threadCount; i++) {
        new Thread(() -> {
            doWork();
            latch.countDown(); // 작업 완료 시그널
        }).start();
    }

    latch.await(); // 모든 작업 완료 대기
}

// 3. CompletableFuture 방식
public void completableFutureApproach() {
    List<CompletableFuture<Void>> futures = IntStream.range(0, 5)
        .mapToObj(i -> CompletableFuture.runAsync(this::doWork))
        .collect(Collectors.toList());

    CompletableFuture.allOf(futures.toArray(new CompletableFuture[0]))
        .join(); // 모든 작업 완료 대기
}
```

---

## 5. Join 사용 시 주의사항과 함정

### 데드락 위험

```java
// ❌ 위험한 패턴: 상호 Join으로 인한 데드락
public class DeadlockExample {
    static Thread thread1;
    static Thread thread2;

    public static void main(String[] args) {
        thread1 = new Thread(() -> {
            System.out.println("Thread 1 시작");
            try {
                Thread.sleep(1000);
                thread2.join(); // ← Thread 2 완료 대기
            } catch (InterruptedException e) {}
            System.out.println("Thread 1 완료");
        });

        thread2 = new Thread(() -> {
            System.out.println("Thread 2 시작");
            try {
                Thread.sleep(1000);
                thread1.join(); // ← Thread 1 완료 대기 (데드락!)
            } catch (InterruptedException e) {}
            System.out.println("Thread 2 완료");
        });

        thread1.start();
        thread2.start();
        // 두 스레드가 서로를 기다려 영원히 대기
    }
}

// ✅ 안전한 패턴: 계층적 Join
public class SafeJoinExample {
    public static void main(String[] args) throws InterruptedException {
        Thread worker1 = new Thread(() -> doWork(1));
        Thread worker2 = new Thread(() -> doWork(2));

        worker1.start();
        worker2.start();

        // 메인 스레드에서 일괄 대기 (계층적 구조)
        worker1.join();
        worker2.join();

        System.out.println("모든 작업 완료");
    }
}
```

### 인터럽트 처리

```java
public class InterruptHandlingExample {
    public static void main(String[] args) {
        Thread mainThread = Thread.currentThread();

        Thread longRunningThread = new Thread(() -> {
            try {
                Thread.sleep(10000); // 10초 작업
            } catch (InterruptedException e) {
                System.out.println("작업이 중단됨");
                return; // 정상적으로 종료
            }
            System.out.println("작업 완료");
        });

        longRunningThread.start();

        // 다른 스레드에서 메인 스레드를 인터럽트
        new Thread(() -> {
            try {
                Thread.sleep(2000);
                mainThread.interrupt(); // 메인 스레드 인터럽트
            } catch (InterruptedException e) {}
        }).start();

        try {
            longRunningThread.join(); // 이 호출이 인터럽트될 수 있음
        } catch (InterruptedException e) {
            System.out.println("Join이 인터럽트됨");
            longRunningThread.interrupt(); // 대상 스레드도 인터럽트
        }
    }
}
```

### 스레드 상태 확인 패턴

```java
public class ThreadStateCheckExample {
    public static void main(String[] args) throws InterruptedException {
        Thread worker = new Thread(() -> {
            for (int i = 0; i < 5; i++) {
                System.out.printf("작업 진행: %d/5%n", i + 1);
                try {
                    Thread.sleep(1000);
                } catch (InterruptedException e) {
                    System.out.println("작업 중단됨");
                    return;
                }
            }
        });

        worker.start();

        // 주기적으로 상태 확인
        while (worker.isAlive()) {
            System.out.printf("워커 스레드 상태: %s%n", worker.getState());
            Thread.sleep(500);
        }

        worker.join(); // 이미 종료된 스레드라도 join() 호출 가능
        System.out.printf("최종 상태: %s%n", worker.getState()); // TERMINATED
    }
}
```

---

## 6. 우아한 종료에 join 쓰기

```java
public class GracefulShutdownExample {
    private static volatile boolean running = true;

    public static void main(String[] args) throws InterruptedException {
        List<Thread> workers = new ArrayList<>();

        // 여러 워커 스레드 시작
        for (int i = 0; i < 3; i++) {
            final int workerId = i;
            Thread worker = new Thread(() -> {
                while (running && !Thread.currentThread().isInterrupted()) {
                    System.out.printf("Worker %d 작업 중...%n", workerId);
                    try {
                        Thread.sleep(1000);
                    } catch (InterruptedException e) {
                        System.out.printf("Worker %d 인터럽트됨%n", workerId);
                        break;
                    }
                }
                System.out.printf("Worker %d 종료%n", workerId);
            });

            workers.add(worker);
            worker.start();
        }

        // 3초 후 Graceful Shutdown 시작
        Thread.sleep(3000);
        System.out.println("=== Graceful Shutdown 시작 ===");

        // 1단계: 종료 신호 전송
        running = false;

        // 2단계: 모든 워커에 인터럽트 전송
        workers.forEach(Thread::interrupt);

        // 3단계: 모든 워커의 종료 대기 (타임아웃 포함)
        for (Thread worker : workers) {
            worker.join(2000); // 최대 2초 대기
            if (worker.isAlive()) {
                System.out.printf("Worker %s 아직 종료되지 않음%n", worker.getName());
            }
        }

        System.out.println("=== 모든 워커 종료 완료 ===");
    }
}
```

---

## 7. 시작과 대기를 나누기

```java
// ❌ 비효율적: 순차적 Join
public void inefficientJoin() throws InterruptedException {
    List<Thread> threads = createManyThreads(1000);

    for (Thread thread : threads) {
        thread.start();
        thread.join(); // 하나씩 순차 대기 - 비효율적!
    }
}

// ✅ 효율적: 일괄 시작 후 일괄 대기
public void efficientJoin() throws InterruptedException {
    List<Thread> threads = createManyThreads(1000);

    // 모든 스레드 일괄 시작
    threads.forEach(Thread::start);

    // 모든 스레드 일괄 대기
    for (Thread thread : threads) {
        thread.join();
    }
}

// ✅ 더 나은 방법: 스레드 수를 제한하는 ExecutorService 사용
public void optimizedApproach() throws InterruptedException {
    ExecutorService executor = Executors.newFixedThreadPool(10);
    List<Future<?>> futures = new ArrayList<>();

    for (int i = 0; i < 1000; i++) {
        futures.add(executor.submit(this::doWork));
    }

    // 모든 작업 완료 대기
    for (Future<?> future : futures) {
        try {
            future.get();
        } catch (ExecutionException e) {
            // 예외 처리
        }
    }

    executor.shutdown();
}
```

---

## 8. 베스트 프랙티스

### 베스트 프랙티스

| 상황 | 권장 방법 | 이유 |
| --- | --- | --- |
| **단순 순차 실행** | `thread.join()` | 직관적이고 간단 |
| **다중 스레드 대기** | 일괄 start 후 일괄 join | 병렬성 최대화 |
| **타임아웃 필요** | `thread.join(timeout)` + `isAlive()` 확인 | 무한 대기 방지 |
| **복잡한 동기화** | CountDownLatch, CompletableFuture | 더 유연한 제어 |
| **예외 처리** | try-catch + 리소스 정리 | 안전한 종료 보장 |

### 피해야 할 패턴

```java
// ❌ 인터럽트 무시
try {
    thread.join();
} catch (InterruptedException e) {
    // 무시하지 말고 적절히 처리!
}

// ✅ 안전한 패턴
try {
    thread.join(5000);          // 최대 5초 대기 (반환값은 없다)
    if (thread.isAlive()) {     // 아직 살아 있으면 시간 초과
        thread.interrupt();
        thread.join(1000);      // 정리할 시간을 1초 더 준다
    }
} catch (InterruptedException e) {
    Thread.currentThread().interrupt(); // 인터럽트 상태 복원
}
```

---

## 정리

> **핵심 세 줄**
>
> - join()은 대상 스레드가 끝날 때까지 호출한 스레드를 WAITING으로, join(ms)는 TIMED\_WAITING으로 만든다.
> - join()은 내부적으로 wait/notify로 구현되어 있다.
> - join은 "끝날 때까지 기다리기"만 할 수 있다. 결과 받기나 여러 조건 대기는 Future, CountDownLatch 같은 도구가 낫다.

### 소스 코드

- [Join.java](https://github.com/KMGeon/thread/blob/master/src/main/java/me/geon/thread/Join.java)
- [JoinSleep.java](https://github.com/KMGeon/thread/blob/master/src/main/java/me/geon/thread/JoinSleep.java)
- 처음 공부할 때 쓴 노트: [docs/Join.md](https://github.com/KMGeon/thread/blob/master/docs/Join.md)

## 시리즈 목록

[시작 글: 전체 흐름 한눈에 보기](/java-thread-overview/)

1. [스레드 생명주기와 6가지 상태](/java-thread-lifecycle/)
2. [메모리 가시성과 volatile](/java-volatile-memory-visibility/)
3. **join으로 스레드 끝날 때까지 기다리기** (지금 읽는 글)
4. [인터럽트로 스레드 안전하게 멈추기](/java-thread-interrupt/)
5. [wait/notify와 생산자-소비자 문제](/java-wait-notify-producer-consumer/)
6. [synchronized의 한계와 ReentrantLock](/java-reentrantlock/)
7. [Lock Condition과 BlockingQueue](/java-lock-condition-blockingqueue/)
8. [스레드 안전한 컬렉션](/java-concurrent-collections/)
9. [Executor와 스레드 풀](/java-executor-thread-pool/)
10. [Future와 CompletableFuture](/java-future-completablefuture/)
11. [동기·비동기와 블로킹·논블로킹](/java-sync-async-blocking-nonblocking/)

이전: [메모리 가시성과 volatile](/java-volatile-memory-visibility/) · 다음: [인터럽트로 스레드 안전하게 멈추기](/java-thread-interrupt/)
