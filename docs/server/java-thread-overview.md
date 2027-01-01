---
layout: post
title: "자바 멀티스레드 - 전체 흐름 한눈에 보기"
date: 2026-12-18 09:00:00 +0900
category: Server
tags: ["Java", "멀티스레드", "동시성"]
excerpt: "스레드 생명주기부터 CompletableFuture까지, 앞 단계의 문제를 다음 단계가 해결하는 순서로 훑어보는 멀티스레드 지도"
permalink: /java-thread-overview/
---

> **자바 멀티스레드 시리즈** · 시작 글  
> 김영한 님의 인프런 강의 [김영한의 실전 자바 - 고급 1편, 멀티스레드와 동시성](https://www.inflearn.com/course/김영한의-실전-자바-고급-1)를 듣고 공부한 내용을 정리했습니다.

Java 멀티스레드 프로그래밍을 공부하면서 정리한 내용을 11편의 글로 나눴습니다. 스레드의 기본 상태에서 시작해, 앞 단계의 문제를 다음 단계가 해결하는 순서로 이어집니다. 이 글은 전체 흐름을 먼저 훑어보는 지도입니다.

## 핵심 흐름 요약

### 1. Thread의 기초와 한계

**Thread 생명주기**부터 시작합니다. Thread는 `NEW → RUNNABLE → TERMINATED` 과정을 거치지만, 중간에 `BLOCKED`, `WAITING`, `TIMED_WAITING` 상태로 일시 중지될 수 있습니다.

**Thread 직접 사용의 문제점:**

- Thread 생성 비용이 높음 (메모리, CPU 오버헤드)
- 무제한 Thread 생성 시 시스템 리소스 고갈
- Runnable은 반환값이 없고 예외 처리 어려움

### 2. 메모리 가시성 문제의 발견

멀티스레드 환경에서 **한 Thread가 변경한 값이 다른 Thread에게 즉시 보이지 않는 문제**가 발생합니다. CPU 캐시와 컴파일러 최적화 때문입니다.

```java
// Thread1에서 변경
flag = false;  // flag가 volatile이 아니면 Thread2가 못 볼 수 있음

// Thread2에서 확인
while(flag) { ... }  // 무한루프 가능성
```

**해결책:** `volatile` 키워드로 다른 스레드가 쓴 최신 값을 읽도록 보장

### 3. Thread 간 협력의 필요성: Join

**Join**을 통해 Thread 완료를 기다릴 수 있습니다. 이는 내부적으로 `wait-notify` 메커니즘을 사용합니다.

```java
// 단순한 완료 대기
thread.join();  // Thread 완료까지 WAITING 상태

// 타임아웃이 있는 대기
thread.join(1000);  // 1초까지만 대기, TIMED_WAITING 상태
```

**Join의 한계:** 단순한 완료 대기만 가능, 복잡한 조건부 대기는 어려움

### 4. 안전한 Thread 종료: 인터럽트

**변수 기반 중단**의 문제점을 발견합니다:

```java
volatile boolean flag = true;
while(flag) {
    sleep(3000);  // flag=false로 해도 최대 3초 지연
}
```

**인터럽트 기반 해결:**

```java
try {
    while(true) {
        work();
        sleep(1000);  // InterruptedException 발생 시 즉시 중단
    }
} catch(InterruptedException e) {
    // 즉시 반응하여 종료
}
```

**핵심:** `interrupt()`는 WAITING/TIMED\_WAITING 상태의 Thread를 즉시 깨워 빠른 종료 가능

### 5. 동기화 문제와 Wait-Notify

**synchronized**만으로는 협력적 대기가 어렵습니다. 락을 쥔 채 조건을 기다리면 **무한 대기**에 빠집니다.

```java
public synchronized void put() {
    while(queue.isFull()) {
        // 락을 쥐고 있어서 소비자가 못 들어옴 → 무한 대기
    }
}
```

**해결책:** `wait()`로 락을 해제하며 대기, `notify()`로 깨우기

```java
while(queue.isFull()) {
    wait();  // 락 해제하고 WAITING 상태로
}
// notify()로 다른 Thread 깨우기
```

### 6. synchronized의 한계와 ReentrantLock

`synchronized`의 문제점들이 드러납니다:

- **락 대기 시간 제한 불가** - 무한 대기 위험
- **공정하지 않은 락** - 먼저 온 Thread가 먼저 락을 얻는다는 보장 없음
- **인터럽트 불가** - 락 대기 중 interrupt() 무시

**ReentrantLock으로 해결:**

```java
ReentrantLock lock = new ReentrantLock(true);  // 공정한 락

// 타임아웃 있는 락 시도
if(lock.tryLock(500, TimeUnit.MILLISECONDS)) {
    try {
        // 임계영역
    } finally {
        lock.unlock();  // 반드시 unlock
    }
} else {
    // 락 획득 실패 처리
}
```

**장점:** 타임아웃 지원, 공정성 보장, 인터럽트 응답 가능

### 7. 더 정교한 제어: Lock & Condition

`synchronized + wait/notify`는 모든 대기 Thread를 하나의 큐에서 관리합니다. **조건별로 분리된 대기**가 필요할 때 한계가 있습니다.

**ReentrantLock + Condition**으로 해결:

```java
Condition notFull = lock.newCondition();   // 큐가 찰 때 대기
Condition notEmpty = lock.newCondition();  // 큐가 빌 때 대기

// 조건별로 깨우기 가능
notFull.signal();   // 큐가 찬 상태를 기다리는 Thread만 깨움
notEmpty.signal();  // 큐가 빈 상태를 기다리는 Thread만 깨움
```

**핵심:** 조건별로 분리된 대기 큐 → 더 효율적인 Thread 협력

### 8. Thread-Safe한 자료구조의 필요

일반 컬렉션(`ArrayList`, `HashMap`)은 멀티스레드 환경에서 **데이터 손실, ConcurrentModificationException** 등의 문제가 발생합니다.

**진화 과정:**

1. `Collections.synchronizedList()` - 모든 메서드를 synchronized로 래핑 (성능 저하)
2. `ConcurrentHashMap` - 버킷 단위의 세밀한 락으로 동시성 향상
3. `CopyOnWriteArrayList` - 읽기는 락 없이, 쓰기 시에만 복사
4. `BlockingQueue` - 생산자-소비자 패턴에 최적화

### 9. Thread 관리의 현대적 해법: Executor

Thread를 직접 생성하는 대신 **Thread Pool**을 사용합니다:

```java
// 기존 방식의 문제
new Thread(task).start();  // 매번 생성 비용
new Thread(task2).start(); // 무제한 생성 위험

// Executor 사용
ExecutorService executor = Executors.newFixedThreadPool(4);
executor.submit(task);   // Thread 재사용
executor.submit(task2);  // 개수 제한
```

**장점:** Thread 생성 비용 절약, 개수 제한, 생명주기 관리

### 10. 비동기 작업의 결과 처리: Future

Runnable은 반환값이 없어서 결과를 받기 어려웠습니다. **Callable + Future**로 해결:

```java
// 기존 방식 - 결과 받기 복잡
class ResultHolder { volatile int result; }
ResultHolder holder = new ResultHolder();
Thread t = new Thread(() -> holder.result = calculate());
t.start(); t.join();
int result = holder.result;

// Future 방식 - 간단
Future<Integer> future = executor.submit(() -> calculate());
int result = future.get();  // 완료 대기 + 결과 받기
```

**Future의 핵심:** "먼저 모든 작업을 제출하고, 나중에 결과를 받기" - 병렬 처리 성능 향상

### 전체 흐름

1. **Thread 생명주기** → 기본 상태 이해, 직접 사용의 한계 발견
2. **volatile** → 메모리 가시성 문제 해결
3. **join** → 단순한 Thread 완료 대기
4. **인터럽트** → 안전하고 빠른 Thread 종료 방법
5. **wait-notify** → synchronized 내에서 조건부 대기로 협력적 동기화
6. **ReentrantLock** → synchronized의 한계 극복 (타임아웃, 공정성, 인터럽트)
7. **Lock-Condition** → 조건별 분리된 대기 큐로 더 정교한 제어
8. **Thread-Safe Collections** → 안전한 자료구조로 동시성 문제 해결
9. **Executor** → Thread Pool로 현대적 Thread 관리
10. **Future** → 비동기 작업의 결과 받기
11. **동기·비동기와 블로킹·논블로킹** → 앞에서 본 방식들을 두 기준으로 나눠 보기

각 단계는 앞 단계에서 남은 문제를 이어받아 해결합니다.

---

## 소스 코드

- 전체 저장소: [KMGeon/thread](https://github.com/KMGeon/thread)

## 시리즈 목록

1. [스레드 생명주기와 6가지 상태](/java-thread-lifecycle/)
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

다음: [스레드 생명주기와 6가지 상태](/java-thread-lifecycle/)
