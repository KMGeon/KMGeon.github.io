---
layout: post
title: "자바 멀티스레드 10편 - Future와 CompletableFuture"
date: 2025-08-24 09:10:00 +0900
category: Server
tags: ["Java", "멀티스레드", "Future", "CompletableFuture"]
excerpt: "비동기 작업의 결과를 받는 Future의 올바른 사용법과 취소, CompletableFuture로 작업을 조합하는 방법"
permalink: /java-future-completablefuture/
---

> **자바 멀티스레드 시리즈** · 10 / 11  
> 김영한 님의 인프런 강의 [김영한의 실전 자바 - 고급 1편, 멀티스레드와 동시성](https://www.inflearn.com/course/김영한의-실전-자바-고급-1)를 듣고 공부한 내용을 정리했습니다.
>
> 예제의 `log()`, `logger()`, `timeSleep()`은 출력과 대기를 짧게 쓰려고 만든 도우미 메서드입니다. ([전체 코드](https://github.com/KMGeon/thread))

Runnable은 결과를 돌려줄 수 없고 체크 예외도 던질 수 없습니다. 이 글에서는 Callable과 Future로 비동기 작업의 결과를 받는 방법, 흔한 잘못된 사용법, invokeAll·invokeAny, 그리고 CompletableFuture로 작업을 조합하는 방법을 정리합니다.

---

## 왜 Runnable을 사용하지 않고 Callable/Future 도입

- **Runnable의 한계**
  - 반환값이 없고, 예외 처리가 불편함
  - 예시: 별도의 멤버 변수와 join()을 사용해 결과를 받아야 함
- **Callable과 Future의 등장**
  - Callable: 반환값과 체크 예외를 지원하는 인터페이스(call() 메서드)
  - Future: 비동기 작업의 결과를 나중에 받을 수 있는 객체
  - `ExecutorService.submit(Callable)`로 작업 제출, `Future.get()`으로 결과 획득

## Callable/Future의 동작 원리와 활용

- **Future의 동작 원리**
  - `submit()` 호출 시 Future 객체가 즉시 반환되고, 작업은 별도의 스레드에서 실행됨
  - `Future.get()` 호출 시 작업이 완료되면 결과를 반환, 미완료 시 블로킹(대기)
  - FutureTask가 실제로 작업의 완료 여부와 결과를 관리함
- **Future의 필요성**
  - Future가 없으면 요청 스레드는 결과를 받을 때까지 대기해야 하므로, 동시에 여러 작업을 처리할 수 없음
  - Future를 사용하면 여러 작업을 동시에 요청하고, 필요할 때 결과를 받을 수 있음

## Future 내부 동작

```mermaid
sequenceDiagram
    participant M as 요청 스레드
    participant E as ExecutorService
    participant Q as BlockingQueue
    participant W as 작업 스레드
    M->>E: submit(taskA)
    E->>E: taskA를 감싼 Future 생성
    E->>Q: Future를 큐에 저장
    E-->>M: Future 즉시 반환
    W->>Q: Future를 꺼내 taskA 실행
    M->>M: future.get()으로 대기 (WAITING)
    W-->>M: 결과를 Future에 저장하고 깨움
```

- `es.submit(task)`를 호출하면 ExecutorService가 작업의 미래 결과를 담을 Future 객체를 만든다.
- 큐에는 작업이 아니라 **작업을 감싼 Future(FutureTask)** 가 들어간다.
- 요청 스레드는 Future를 바로 돌려받는다. 나중에 `future.get()`을 부르면 작업이 끝날 때까지 `WAITING` 상태로 기다렸다가 결과를 받는다.

## Future가 필요한 이유

### 1. 병렬성 (Parallelism)

**Future 없이 순차 처리:**

- 각 작업을 순차적으로 실행하고 결과를 기다림
- 총 실행시간 = 작업1 시간 + 작업2 시간 + 작업3 시간
- 예: 1초 + 2초 + 3초 = 6초

**Future를 사용한 병렬 처리:**

- 모든 작업을 동시에 제출하고 각각의 Future를 받음
- 필요할 때 각 Future.get()으로 결과를 받음
- 총 실행시간 = 가장 오래 걸리는 작업 시간
- 예: max(1초, 2초, 3초) = 3초

```java
// Future 없이 순차 처리 - 6초 소요
int result1 = callTask1(); // 1초 대기
int result2 = callTask2(); // 2초 대기
int result3 = callTask3(); // 3초 대기

// Future로 병렬 처리 - 3초 소요
Future<Integer> future1 = es.submit(task1); // 즉시 반환
Future<Integer> future2 = es.submit(task2); // 즉시 반환
Future<Integer> future3 = es.submit(task3); // 즉시 반환

int result1 = future1.get(); // 필요할 때 결과 획득
int result2 = future2.get();
int result3 = future3.get();
```

### 2. Runnable의 join 메서드로 인한 불필요한 코드

**Runnable + Thread 방식의 문제점:**

```java
// 복잡하고 번거로운 Runnable 방식
class ResultHolder {
    volatile int result;
}

ResultHolder holder = new ResultHolder();
Thread thread = new Thread(() -> {
    // 작업 수행
    holder.result = calculateSomething();
});

thread.start();
thread.join(); // 완료까지 대기

int result = holder.result; // 결과 획득
```

**Callable + Future 방식의 장점:**

```java
// 간결하고 직관적인 Future 방식
Future<Integer> future = es.submit(() -> calculateSomething());
int result = future.get(); // 작업 완료 대기 + 결과 획득을 한번에
```

**주요 개선사항:**

- **별도의 결과 저장 객체 불필요**: ResultHolder 같은 클래스 생성 불필요
- **스레드 직접 관리 불필요**: Thread 생성, start(), join() 호출 불필요
- **타입 안전성**: 제네릭으로 반환 타입 보장
- **예외 처리**: ExecutionException으로 체크 예외 전파
- **작업 취소**: cancel() 메서드로 작업 중단 가능

## Future 주의사항

Future의 핵심은 **"먼저 모든 작업을 비동기로 제출하고, 나중에 결과를 받는 것"**입니다. 잘못 사용하면 동기 처리와 동일한 성능이 나올 수 있습니다.

### 올바른 활용 - 병렬 처리

```java
// 1단계: 모든 작업을 먼저 제출 (non-blocking)
Future<Integer> future1 = es.submit(task1); // 즉시 반환
Future<Integer> future2 = es.submit(task2); // 즉시 반환

// 2단계: 필요할 때 결과를 받음 (blocking)
Integer sum1 = future1.get(); // task1 완료까지 최대 2초 대기
Integer sum2 = future2.get(); // task2는 이미 완료되어 즉시 반환
```

**실행 흐름:**

```text
시간축:  0초     1초     2초
task1:   [----작업1 실행----] ✓
task2:   [--작업2--] ✓
main:    submit submit  get1 get2

총 실행시간: 2초 (병렬 처리)
```

### 잘못된 활용 예1 - 순차 처리

```java
// 작업1 제출 → 결과 대기 → 작업2 제출 → 결과 대기
Future<Integer> future1 = es.submit(task1); // non-blocking
Integer sum1 = future1.get(); // blocking, 2초 대기
Future<Integer> future2 = es.submit(task2); // non-blocking
Integer sum2 = future2.get(); // blocking, 2초 대기
```

**실행 흐름:**

```text
시간축:  0초     1초     2초     3초     4초
task1:   [----작업1 실행----] ✓
task2:                      [--작업2--] ✓
main:    submit     대기     get1 submit get2

총 실행시간: 4초 (순차 처리)
```

**문제점**: task1이 완료될 때까지 task2를 제출하지 않아 병렬성을 활용하지 못함

### 잘못된 활용 예2 - 메서드 체이닝

```java
// submit()과 get()을 바로 연결 - 즉시 블로킹
Integer sum1 = es.submit(task1).get(); // get()에서 즉시 블로킹
Integer sum2 = es.submit(task2).get(); // get()에서 즉시 블로킹
```

**문제점**:

- Future 객체를 변수에 저장하지 않고 즉시 get() 호출
- 예1과 동일하게 순차 처리가 되어 총 4초 소요
- Future의 비동기 장점을 전혀 활용하지 못함

### Future 활용 원칙

1. **Submit First, Get Later**: 모든 작업을 먼저 제출한 후 결과를 받기
2. **Future 변수 저장**: Future 객체를 변수에 저장하여 나중에 get() 호출
3. **필요한 시점에 get()**: 결과가 실제로 필요한 시점에 get() 호출
4. **예외 처리**: ExecutionException 처리 필수

```java
// 권장 패턴
List<Future<Integer>> futures = new ArrayList<>();

// 1단계: 모든 작업 제출
for (Callable<Integer> task : tasks) {
    futures.add(es.submit(task));
}

// 2단계: 필요할 때 결과 수집
List<Integer> results = new ArrayList<>();
for (Future<Integer> future : futures) {
    try {
        results.add(future.get());
    } catch (ExecutionException e) {
        // 예외 처리
    }
}
```

## Future 인터페이스 API

```java
package java.util.concurrent;

public interface Future<V> {
    boolean cancel(boolean mayInterruptIfRunning);

    boolean isCancelled();

    boolean isDone();

    V get() throws InterruptedException, ExecutionException;

    V get(long timeout, TimeUnit unit)
            throws InterruptedException, ExecutionException, TimeoutException;

    // Java 19+
    enum State {RUNNING, SUCCESS, FAILED, CANCELLED}

    default State state() { ...}
}
```

### 주요 메서드 상세 설명

### 1. `boolean cancel(boolean mayInterruptIfRunning)`

**기능**: 아직 완료되지 않은 작업을 취소

**매개변수**:

- `cancel(true)`: Future를 취소 상태로 변경하고, 작업이 실행 중이면 `Thread.interrupt()` 호출하여 중단
- `cancel(false)`: Future를 취소 상태로 변경하지만, 실행 중인 작업은 중단하지 않음

**반환값**:

- `true`: 작업이 성공적으로 취소됨
- `false`: 이미 완료되었거나 취소할 수 없음

**주의사항**: 취소된 Future에서 `get()` 호출 시 `CancellationException` 발생

```java
Future<String> future = es.submit(longTask);
boolean cancelled = future.cancel(true); // 실행 중이면 interrupt로 중단 시도
```

### 2. `boolean isCancelled()`

**기능**: 작업이 취소되었는지 확인

**반환값**: 작업이 `cancel()` 메서드로 취소된 경우 `true`

### 3. `boolean isDone()`

**기능**: 작업이 완료되었는지 확인

**반환값**: 다음 경우에 `true` 반환

- 정상적으로 완료됨
- 취소됨
- 예외 발생으로 종료됨

```java
Future<Integer> future = es.submit(task);
if (future.isDone()) {
    Integer result = future.get(); // 블로킹하지 않고 즉시 결과 반환
}
```

### 4. `State state()` (Java 19+)

**기능**: Future의 현재 상태 반환

**상태값**:

- `RUNNING`: 작업 실행 중
- `SUCCESS`: 성공 완료
- `FAILED`: 실패 완료
- `CANCELLED`: 취소 완료

### 5. `V get()`

**기능**: 작업 완료까지 블로킹 대기 후 결과 반환

**예외**:

- `InterruptedException`: 대기 중 현재 스레드가 인터럽트됨
- `ExecutionException`: 작업 실행 중 예외 발생

**동작**: 작업이 완료될 때까지 현재 스레드를 WAITING 상태로 블로킹

### 6. `V get(long timeout, TimeUnit unit)`

**기능**: 지정된 시간까지만 대기하여 결과 반환

**매개변수**:

- `timeout`: 대기할 최대 시간
- `unit`: 시간 단위 (SECONDS, MILLISECONDS 등)

**예외**:

- `InterruptedException`: 대기 중 인터럽트됨
- `ExecutionException`: 작업 실행 중 예외 발생
- `TimeoutException`: 지정 시간 내에 작업이 완료되지 않음

```java
try {
    String result = future.get(5, TimeUnit.SECONDS); // 5초까지만 대기
    System.out.println("결과: " + result);
} catch (TimeoutException e) {
    System.out.println("5초 내에 완료되지 않아 타임아웃");
    future.cancel(true); // 타임아웃 시 작업 취소
}
```

### Future 상태 전환 다이어그램

```mermaid
stateDiagram-v2
    [*] --> RUNNING: submit()
    RUNNING --> SUCCESS: 정상 완료
    RUNNING --> FAILED: 예외 발생
    RUNNING --> CANCELLED: cancel()
```

`get()`은 SUCCESS면 결과를 돌려주고, FAILED면 `ExecutionException`, CANCELLED면 `CancellationException`을 던진다. 아직 큐에서 기다리는 작업도 상태는 RUNNING으로 나온다.

## Future 취소 (cancel())

- `cancel(true)` : `Future` 를 취소 상태로 변경한다. 이때 작업이 실행중이라면 `Thread.interrupt()` 를 호출해서 작업을 중단한다.
- `cancel(false)` : `Future` 를 취소 상태로 변경한다. 단 이미 실행 중인 작업을 중단하지는 않는다.

```java
public class FutureCancelMain {
  private static boolean mayInterruptIfRunning = true; // false로도 바꿔서 실행

  public static void main(String[] args) {
    ExecutorService es = Executors.newFixedThreadPool(1);
    Future<String> future = es.submit(new MyTask());
    logger("Future.state: " + future.state());

    // 일정 시간 후 취소 시도
    Utils.timeSleep(3000);

    // cancel() 호출
    logger("future.cancel(" + mayInterruptIfRunning + ") 호출");
    boolean cancelResult = future.cancel(mayInterruptIfRunning);
    logger("cancel(" + mayInterruptIfRunning + ") result: " + cancelResult);

    // 결과 확인
    try {
      logger("Future result: " + future.get());
    } catch (CancellationException e) {
      logger("Future는 이미 취소 되었습니다.");
    } catch (InterruptedException | ExecutionException e) {
      e.printStackTrace();
    }
    es.close();
  }

  static class MyTask implements Callable<String> {
    @Override
    public String call() {
      try {
        for (int i = 0; i < 10; i++) {
          logger("작업 중: " + i);
          sleep(1000); // 1초 동안 sleep
        }
      } catch (InterruptedException e) {
        logger("인터럽트 발생");
        return "Interrupted";
      }
      return "Completed";
    }
  }
}
```

**`cancel(true)` 실행 결과** - 실행 중인 작업이 인터럽트로 멈춘다.

```text
02:14:43.389 [main] Future.state: RUNNING
02:14:43.391 [pool-1-thread-1] 작업 중: 0
02:14:44.399 [pool-1-thread-1] 작업 중: 1
02:14:45.400 [pool-1-thread-1] 작업 중: 2
02:14:46.399 [main] future.cancel(true) 호출
02:14:46.400 [pool-1-thread-1] 인터럽트 발생
02:14:46.402 [main] cancel(true) result: true
02:14:46.402 [main] Future는 이미 취소 되었습니다.
```

**`cancel(false)` 실행 결과** - Future는 취소되지만 이미 실행 중인 작업은 끝까지 돈다.

```text
02:14:43.399 [pool-1-thread-1] 작업 중: 0
02:14:43.399 [main] Future.state: RUNNING
02:14:44.401 [pool-1-thread-1] 작업 중: 1
02:14:45.402 [pool-1-thread-1] 작업 중: 2
02:14:46.403 [pool-1-thread-1] 작업 중: 3
02:14:46.406 [main] future.cancel(false) 호출
02:14:46.408 [main] cancel(false) result: true
02:14:46.408 [main] Future는 이미 취소 되었습니다.
02:14:47.405 [pool-1-thread-1] 작업 중: 4
02:14:48.408 [pool-1-thread-1] 작업 중: 5
02:14:49.409 [pool-1-thread-1] 작업 중: 6
02:14:50.415 [pool-1-thread-1] 작업 중: 7
02:14:51.416 [pool-1-thread-1] 작업 중: 8
02:14:52.419 [pool-1-thread-1] 작업 중: 9
```

## 작업 컬렉션 처리: invokeAll(), invokeAny()

- **invokeAll()**
  - 여러 Callable 작업을 한 번에 제출, 모든 작업이 완료될 때까지 대기
  - 반환값: 각 작업의 Future 리스트
  - 예시: 3개의 작업을 동시에 실행, 각각 1~3초 대기 후 결과 반환
- **invokeAny()**
  - 여러 Callable 작업 중 가장 먼저 완료된 작업의 결과만 반환, 나머지는 취소
  - 예시: 3개 작업 중 가장 빨리 끝난 작업의 결과만 반환, 나머지는 인터럽트로 취소

## CompletableFuture 심화

Java 8에서 추가된 CompletableFuture는 Future에 작업 이어 붙이기와 조합 기능을 더한 도구다.

### 기본 사용법

### 1. 작업 생성

```java
// 반환값이 없는 작업
CompletableFuture<Void> future1 = CompletableFuture.runAsync(() -> {
    System.out.println("작업 실행");
});

// 반환값이 있는 작업
CompletableFuture<String> future2 = CompletableFuture.supplyAsync(() -> {
    return "작업 결과";
});
```

### 2. 결과 처리 (콜백 체이닝)

```java
CompletableFuture.supplyAsync(() -> "초기값")
    .thenApply(value -> value.toUpperCase())     // 변환
    .thenAccept(value -> System.out.println(value)) // 최종 처리
    .thenRun(() -> System.out.println("완료"));      // 추가 작업
```

### 주요 메서드 비교

| 메서드 | 이전 결과 | 반환 타입 | 용도 |
| --- | --- | --- | --- |
| `thenApply()` | 받음 | `CompletableFuture<새 타입>` | 데이터 변환 |
| `thenAccept()` | 받음 | `CompletableFuture<Void>` | 최종 소비 |
| `thenRun()` | 안받음 | `CompletableFuture<Void>` | 독립적 후속 작업 |

### 작업 조합

### 순차 실행 (thenCompose)

```java
// 첫 번째 작업 결과로 두 번째 작업 실행
CompletableFuture<String> result = CompletableFuture
    .supplyAsync(() -> getUserId())
    .thenCompose(userId ->
        CompletableFuture.supplyAsync(() -> getUserName(userId))
    );
```

### 병렬 실행 (thenCombine)

```java
CompletableFuture<String> future1 = CompletableFuture.supplyAsync(() -> "Hello");
CompletableFuture<String> future2 = CompletableFuture.supplyAsync(() -> "World");

CompletableFuture<String> combined = future1.thenCombine(future2,
    (s1, s2) -> s1 + " " + s2);
```

### 다중 작업 처리

```java
CompletableFuture<String> cf1 = CompletableFuture.supplyAsync(() -> "작업1");
CompletableFuture<String> cf2 = CompletableFuture.supplyAsync(() -> "작업2");
CompletableFuture<String> cf3 = CompletableFuture.supplyAsync(() -> "작업3");

// 모든 작업 완료 대기
CompletableFuture<Void> allOf = CompletableFuture.allOf(cf1, cf2, cf3);

// 첫 번째 완료 작업 사용
CompletableFuture<Object> anyOf = CompletableFuture.anyOf(cf1, cf2, cf3);
```

### 예외 처리

```java
CompletableFuture.supplyAsync(() -> {
    if (Math.random() > 0.5) {
        throw new RuntimeException("에러 발생");
    }
    return "성공";
})
.exceptionally(throwable -> {
    System.out.println("에러 처리: " + throwable.getMessage());
    return "기본값";
})
.thenAccept(result -> System.out.println("결과: " + result));
```

### 실전 활용 - 마이크로서비스 호출

```java
public class OrderService {

    // 여러 서비스 동시 호출로 주문 정보 조회
    public CompletableFuture<OrderDetail> getOrderDetail(Long orderId) {
        // 3개 서비스 동시 호출
        CompletableFuture<Order> orderFuture =
            CompletableFuture.supplyAsync(() -> orderClient.getOrder(orderId));

        CompletableFuture<User> userFuture =
            CompletableFuture.supplyAsync(() -> userClient.getUserByOrderId(orderId));

        CompletableFuture<List<Product>> productsFuture =
            CompletableFuture.supplyAsync(() -> productClient.getProductsByOrderId(orderId));

        // 모든 결과를 조합하여 응답 생성
        return CompletableFuture.allOf(orderFuture, userFuture, productsFuture)
            .thenApply(v -> OrderDetail.builder()
                .order(orderFuture.join())
                .user(userFuture.join())
                .products(productsFuture.join())
                .build())
            .exceptionally(throwable -> {
                log.error("주문 정보 조회 실패", throwable);
                return OrderDetail.empty();
            });
    }
}
```

### 주의사항

1. **무분별한 사용 금지**: 간단한 작업까지 CompletableFuture로 감싸면 오히려 성능 저하
2. **스레드 풀 설정**: 기본은 여러 곳이 함께 쓰는 ForkJoinPool이다. 오래 기다리는 I/O 작업은 전용 ExecutorService를 넘긴다
3. **예외 처리**: 비동기 환경에서는 예외가 다른 스레드에서 발생하므로 반드시 처리 필요

```java
// 커스텀 스레드 풀 사용
ExecutorService executor = Executors.newFixedThreadPool(10);

CompletableFuture.supplyAsync(() -> {
    return "작업 결과";
}, executor);  // 두 번째 파라미터로 executor 전달
```

---

## 정리

> **핵심 세 줄**
>
> - submit(Callable)은 바로 Future를 돌려주고, 결과는 get()에서 기다려 받는다.
> - 작업을 먼저 모두 제출하고 나중에 get()을 해야 병렬로 실행된다. 제출하자마자 get()하면 순차 실행과 같다.
> - CompletableFuture는 작업 이어 붙이기, 합치기, 예외 처리를 콜백으로 할 수 있다.

### 소스 코드

- [executor 패키지 (CallableMain, CompletableFutureExample 등)](https://github.com/KMGeon/thread/tree/master/src/main/java/me/geon/thread/executor)
- 처음 공부할 때 쓴 노트: [docs/Future.md](https://github.com/KMGeon/thread/blob/master/docs/Future.md)

## 시리즈 목록

[시작 글: 전체 흐름 한눈에 보기](/java-thread-overview/)

1. [스레드 생명주기와 6가지 상태](/java-thread-lifecycle/)
2. [메모리 가시성과 volatile](/java-volatile-memory-visibility/)
3. [join으로 스레드 끝날 때까지 기다리기](/java-thread-join/)
4. [인터럽트로 스레드 안전하게 멈추기](/java-thread-interrupt/)
5. [wait/notify와 생산자-소비자 문제](/java-wait-notify-producer-consumer/)
6. [synchronized의 한계와 ReentrantLock](/java-reentrantlock/)
7. [Lock Condition과 BlockingQueue](/java-lock-condition-blockingqueue/)
8. [스레드 안전한 컬렉션](/java-concurrent-collections/)
9. [Executor와 스레드 풀](/java-executor-thread-pool/)
10. **Future와 CompletableFuture** (지금 읽는 글)
11. [동기·비동기와 블로킹·논블로킹](/java-sync-async-blocking-nonblocking/)

이전: [Executor와 스레드 풀](/java-executor-thread-pool/) · 다음: [동기·비동기와 블로킹·논블로킹](/java-sync-async-blocking-nonblocking/)
