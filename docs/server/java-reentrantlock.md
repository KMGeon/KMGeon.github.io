---
layout: post
title: "자바 멀티스레드 6편 - synchronized의 한계와 ReentrantLock"
date: 2026-12-18 09:06:00 +0900
category: Server
tags: ["Java", "멀티스레드", "ReentrantLock", "synchronized"]
excerpt: "LockSupport에서 시작해 tryLock, 공정 모드, 사용자별 락까지 은행 계좌 예제로 정리한 ReentrantLock"
permalink: /java-reentrantlock/
---

> **자바 멀티스레드 시리즈** · 6 / 11  
> 김영한 님의 인프런 강의 [김영한의 실전 자바 - 고급 1편, 멀티스레드와 동시성](https://www.inflearn.com/course/김영한의-실전-자바-고급-1)를 듣고 공부한 내용을 정리했습니다.
>
> 예제의 `log()`, `logger()`, `timeSleep()`은 출력과 대기를 짧게 쓰려고 만든 도우미 메서드입니다. ([전체 코드](https://github.com/KMGeon/thread))

synchronized는 쓰기 쉽지만, 락을 무한정 기다리고, 먼저 온 순서를 보장하지 않고, 기다리는 중에는 인터럽트에도 반응하지 않습니다. 이 글에서는 LockSupport부터 시작해 Lock 인터페이스와 ReentrantLock으로 이 한계를 넘는 방법을 은행 계좌 예제로 정리합니다.

---

## 먼저 보는 완성 코드

이 글의 내용을 모두 적용한 은행 계좌 예제입니다. 아래에서 하나씩 풀어 봅니다.

```java
public class BankAccountV6 implements BankAccount {

    private int balance;

    private final Lock lock = new ReentrantLock();

    public BankAccountV6(int initialBalance) {
        this.balance = initialBalance;
    }

    @Override
    public boolean withdraw(int amount) {
        logger("거래 시작: " + getClass().getSimpleName());

        try {
            if (!lock.tryLock(500, TimeUnit.MILLISECONDS)) {
                logger("[진입 실패] 이미 처리중인 작업이 있습니다.");
                return false;
            }
        } catch (InterruptedException e) {
            throw new RuntimeException(e);
        }

        try {
            logger("[검증 시작] 출금액: " + amount + ", 잔액: " + balance);
            if (balance < amount) {
                logger("[검증 실패] 출금액: " + amount + ", 잔액: " + balance);
                return false;
            }

            // 잔고가 출금액 보다 많으면, 진행
            logger("[검증 완료] 출금액: " + amount + ", 잔액: " + balance);
            timeSleep(1000); // 출금에 걸리는 시간으로 가정
            balance = balance - amount;
            logger("[출금 완료] 출금액: " + amount + ", 잔액: " + balance);
        } finally {
            lock.unlock(); // ReentrantLock 이용하여 lock 해제
        }
        logger("거래 종료");
        return true;
    }

    @Override
    public int getBalance() {
        lock.lock(); // ReentrantLock 이용하여 lock을 걸기
        try {
            return balance;
        } finally {
            lock.unlock(); // ReentrantLock 이용하여 lock 해제
        }
    }
}
```

---

## 1. synchronized의 한계와 LockSupport

### synchronized 키워드의 주요 한계점

| 한계점 | 설명 | 문제점 |
| --- | --- | --- |
| **무한 대기** | 락 획득까지 BLOCKED 상태로 무한정 대기 | 타임아웃 기능 없음 |
| **인터럽트 불가** | BLOCKED 상태에서 인터럽트 받을 수 없음 | 강제 중단 불가능 |
| **공정성 부재** | 어떤 스레드가 락을 획득할지 예측 불가 | 기아 현상 발생 가능 |
| **세밀한 제어 부족** | 단순한 락 획득/해제만 가능 | 복잡한 동기화 패턴 구현 어려움 |

### LockSupport의 등장과 역할

**LockSupport**는 Java 5부터 도입된 저수준 동기화 도구로, synchronized의 한계를 해결하는 기반 기술입니다.

```mermaid
graph TB
    A[LockSupport] --> B["park()"]
    A --> C["parkNanos()"]
    A --> D["unpark()"]

    B --> E["WAITING 상태"]
    C --> F["TIMED_WAITING 상태"]
    D --> G["스레드 깨우기"]

    style A fill:#ff9999
    style E fill:#ffcccc
    style F fill:#ffffcc
    style G fill:#ccffcc
```

### LockSupport 주요 메서드

| 메서드 | 기능 | 스레드 상태 | 특징 |
| --- | --- | --- | --- |
| `park()` | 현재 스레드를 대기 상태로 변경 | WAITING | 누군가 깨워줄 때까지 무한 대기 |
| `parkNanos(ns)` | 지정 시간만큼 대기 | TIMED\_WAITING | 시간 초과 시 자동 깨어남 |
| `unpark(thread)` | 특정 스레드를 깨움 | 대상이 RUNNABLE로 변경 | 외부에서 대기 스레드 제어 |

---

## 2. LockSupport 실습 예제

### 예제 1: 기본 park()/unpark() 동작

```java
public class LockSupportBasic {
    public static void main(String[] args) throws InterruptedException {
        Thread parkThread = new Thread(() -> {
            System.out.println("Park 시작 - " + Thread.currentThread().getName());
            LockSupport.park(); // WAITING 상태로 전환
            System.out.println("Park 종료 - " + Thread.currentThread().getName());
            System.out.println("인터럽트 상태: " + Thread.currentThread().isInterrupted());
        }, "ParkThread");

        parkThread.start();
        Thread.sleep(100); // ParkThread가 park 상태에 빠질 시간 제공

        System.out.println("ParkThread 상태: " + parkThread.getState()); // WAITING

        // 방법 1: unpark로 깨우기
        LockSupport.unpark(parkThread);

        parkThread.join();
    }
}
```

**실행 결과:**

```text
Park 시작 - ParkThread
ParkThread 상태: WAITING
Park 종료 - ParkThread
인터럽트 상태: false
```

### 예제 2: 인터럽트로 깨우기

```java
public class LockSupportInterrupt {
    public static void main(String[] args) throws InterruptedException {
        Thread parkThread = new Thread(() -> {
            System.out.println("Park 시작 - " + Thread.currentThread().getName());
            LockSupport.park();
            System.out.println("Park 종료 - " + Thread.currentThread().getName());
            System.out.println("인터럽트 상태: " + Thread.currentThread().isInterrupted());
        }, "ParkThread");

        parkThread.start();
        Thread.sleep(100);

        System.out.println("ParkThread 상태: " + parkThread.getState()); // WAITING

        // 방법 2: 인터럽트로 깨우기
        parkThread.interrupt();

        parkThread.join();
    }
}
```

**실행 결과:**

```text
Park 시작 - ParkThread
ParkThread 상태: WAITING
Park 종료 - ParkThread
인터럽트 상태: true
```

### 예제 3: 시간 제한 대기 (parkNanos)

```java
public class LockSupportTimed {
    public static void main(String[] args) throws InterruptedException {
        Thread timedThread = new Thread(() -> {
            System.out.println("Park 시작 - " + Thread.currentThread().getName());
            LockSupport.parkNanos(2_000_000_000L); // 2초 대기
            System.out.println("Park 종료 - " + Thread.currentThread().getName());
            System.out.println("인터럽트 상태: " + Thread.currentThread().isInterrupted());
        }, "TimedThread");

        timedThread.start();
        Thread.sleep(100);

        System.out.println("TimedThread 상태: " + timedThread.getState()); // TIMED_WAITING

        // 2초 후 자동으로 깨어남
        timedThread.join();
    }
}
```

**실행 결과:**

```text
Park 시작 - TimedThread
TimedThread 상태: TIMED_WAITING
Park 종료 - TimedThread (2초 후)
인터럽트 상태: false
```

---

## 3. 스레드 상태 비교 분석

### BLOCKED vs WAITING vs TIMED\_WAITING

```mermaid
graph TB
    subgraph BLOCKED ["BLOCKED 상태"]
        A["synchronized 대기"]
        A --> B["인터럽트 불가"]
        A --> C["무한 대기"]
    end

    subgraph WAITING ["WAITING 상태"]
        D["wait/join/park"]
        D --> E["인터럽트 가능"]
        D --> F["외부 신호 필요"]
    end

    subgraph TIMED ["TIMED_WAITING 상태"]
        G["sleep/parkNanos"]
        G --> H["인터럽트 가능"]
        G --> I["시간 제한"]
    end

    style A fill:#ff9999
    style D fill:#99ccff
    style G fill:#99ff99
```

| 상태 | 발생 조건 | 인터럽트 반응 | 깨어나는 조건 | 활용도 |
| --- | --- | --- | --- | --- |
| **BLOCKED** | `synchronized` 락 대기 | ❌ 반응 안함 | 락 획득 시에만 | 제한적 |
| **WAITING** | `park()`, `wait()`, `join()` | ✅ 즉시 반응 | 외부 신호 필요 | 범용적 |
| **TIMED\_WAITING** | `parkNanos()`, `sleep()` | ✅ 즉시 반응 | 시간 초과 또는 외부 신호 | 타임아웃 필요 시 |

---

## 4. Lock 인터페이스와 ReentrantLock

### Lock 인터페이스 주요 메서드

Lock 인터페이스는 synchronized보다 유연하고 강력한 락 메커니즘을 제공합니다.

```java
public interface Lock {
    void lock();                                    // 락 획득 (무한 대기)
    void lockInterruptibly() throws InterruptedException; // 인터럽트 가능한 락 획득
    boolean tryLock();                             // 즉시 락 획득 시도
    boolean tryLock(long time, TimeUnit unit) throws InterruptedException; // 시간 제한 락 획득
    void unlock();                                 // 락 해제
    Condition newCondition();                      // 조건 변수 생성
}
```

### 메서드별 상세 분석

### 1. `lock()` - 기본 락 획득

```java
// 맛집 예시: 한번 줄을 서면 끝까지 기다린다
lock.lock();
try {
    // 임계 영역
} finally {
    lock.unlock();
}
```

### 2. `lockInterruptibly()` - 인터럽트 가능한 락

```java
// 맛집 예시: 줄을 서서 기다리지만, 친구가 다른 맛집을 찾았다고 연락하면 포기
try {
    lock.lockInterruptibly();
    try {
        // 임계 영역
    } finally {
        lock.unlock();
    }
} catch (InterruptedException e) {
    // 인터럽트 발생 시 락 획득 포기
}
```

### 3. `tryLock()` - 즉시 시도

```java
// 맛집 예시: 대기 줄이 없으면 바로 들어가고, 있으면 즉시 포기
if (lock.tryLock()) {
    try {
        // 임계 영역
    } finally {
        lock.unlock();
    }
} else {
    // 락 획득 실패 처리
}
```

### 4. `tryLock(time, unit)` - 시간 제한 시도

```java
// 맛집 예시: 특정 시간만큼만 기다리고, 시간이 지나면 포기
try {
    if (lock.tryLock(10, TimeUnit.SECONDS)) {
        try {
            // 임계 영역
        } finally {
            lock.unlock();
        }
    } else {
        // 타임아웃으로 락 획득 실패
    }
} catch (InterruptedException e) {
    // 대기 중 인터럽트 발생
}
```

### ReentrantLock 공정성 모드

### 공정성 모드 개념

**공정성**(Fairness)은 락을 요청한 스레드들이 **요청 순서대로 락을 획득할 수 있는지**를 결정하는 중요한 특성입니다.

```mermaid
graph LR
    subgraph NF ["비공정 모드"]
        A["새 스레드"] --> C{"락 획득 시도"}
        B["대기 중인 스레드들"] --> C
        C --> D["누구든 먼저 획득"]
        D --> E["성능 우수"]
        D --> F["기아 현상 가능"]
    end

    subgraph FA ["공정 모드"]
        G["요청 순서"] --> H["FIFO 큐"]
        H --> I["순서대로 획득"]
        I --> J["공정성 보장"]
        I --> K["성능 저하"]
    end

    style E fill:#99ff99
    style F fill:#ff9999
    style J fill:#99ff99
    style K fill:#ffcc99
```

### 모드별 상세 분석

| 특성 | 비공정 모드 (기본) | 공정 모드 |
| --- | --- | --- |
| **생성 방법** | `new ReentrantLock()` | `new ReentrantLock(true)` |
| **락 획득 순서** | 새로 온 스레드가 새치기할 수 있음 | 오래 기다린 스레드 우선 |
| **성능** | 높음 | 낮음 |
| **기아 현상** | 발생 가능 | 방지됨 |
| **컨텍스트 스위칭** | 적음 | 많음 |
| **처리량** | 높음 | 상대적으로 낮음 |
| **예측 가능성** | 낮음 | 높음 |

### 비공정 모드 (Unfair Mode) - 기본값

```java
public class UnfairLockExample {
    private final ReentrantLock unfairLock = new ReentrantLock(); // 기본값

    public void demonstrateUnfairBehavior() {
        // 5개 스레드가 동시에 락 요청
        for (int i = 1; i <= 5; i++) {
            final int threadId = i;
            new Thread(() -> {
                System.out.println("Thread-" + threadId + " 락 요청");

                unfairLock.lock();
                try {
                    System.out.println("Thread-" + threadId + " 락 획득!");
                    Thread.sleep(100); // 작업 시뮬레이션
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                } finally {
                    System.out.println("Thread-" + threadId + " 락 해제");
                    unfairLock.unlock();
                }
            }, "Thread-" + i).start();
        }
    }
}
```

**비공정 모드 실행 결과 예시:**

```text
Thread-1 락 요청
Thread-2 락 요청
Thread-3 락 요청
Thread-4 락 요청
Thread-5 락 요청
Thread-3 락 획득!  // 요청 순서와 다를 수 있음
Thread-3 락 해제
Thread-1 락 획득!
Thread-1 락 해제
...
```

### 공정 모드 (Fair Mode)

```java
public class FairLockExample {
    private final ReentrantLock fairLock = new ReentrantLock(true); // 공정 모드

    public void demonstrateFairBehavior() {
        // 5개 스레드가 동시에 락 요청
        for (int i = 1; i <= 5; i++) {
            final int threadId = i;
            new Thread(() -> {
                System.out.println("Thread-" + threadId + " 락 요청 (" +
                    System.currentTimeMillis() % 10000 + "ms)");

                fairLock.lock();
                try {
                    System.out.println("Thread-" + threadId + " 락 획득! (" +
                        System.currentTimeMillis() % 10000 + "ms)");
                    Thread.sleep(100);
                } catch (InterruptedException e) {
                    Thread.currentThread().interrupt();
                } finally {
                    System.out.println("Thread-" + threadId + " 락 해제");
                    fairLock.unlock();
                }
            }, "Thread-" + i).start();
        }
    }
}
```

**공정 모드 실행 결과 예시:**

```text
Thread-1 락 요청 (1001ms)
Thread-2 락 요청 (1002ms)
Thread-3 락 요청 (1003ms)
Thread-4 락 요청 (1004ms)
Thread-5 락 요청 (1005ms)
Thread-1 락 획득! (1001ms)  // 요청 순서대로 획득
Thread-1 락 해제
Thread-2 락 획득! (1102ms)
Thread-2 락 해제
Thread-3 락 획득! (1203ms)  // 순서 보장
```

### 어떤 모드를 고를까

기본은 비공정 모드입니다. 깨어나는 스레드를 기다리지 않고 지금 실행 중인 스레드가 바로 락을 잡을 수 있어 처리량이 높습니다. 특정 스레드가 너무 오래 기다리는 문제가 실제로 관찰될 때 공정 모드를 검토합니다.

공정 모드에서도 시간 없는 `tryLock()`은 순서를 지키지 않고 락이 비어 있으면 바로 가져갑니다. 순서까지 지키려면 `tryLock(0, TimeUnit.SECONDS)`를 씁니다.

---

## 5. 실전 예제: 은행 계좌 시스템

### 예제 1: 기본 ReentrantLock 사용

```java
public class BankAccountWithLock {
    private int balance;
    private final Lock lock = new ReentrantLock();

    public BankAccountWithLock(int initialBalance) {
        this.balance = initialBalance;
    }

    public boolean withdraw(int amount) {
        lock.lock(); // 락 획득
        try {
            if (balance >= amount) {
                sleep(1000); // 처리 시간 시뮬레이션
                balance -= amount;
                return true;
            } else {
                return false;
            }
        } finally {
            lock.unlock(); // 반드시 락 해제
        }
    }

    public int getBalance() {
        lock.lock();
        try {
            return balance;
        } finally {
            lock.unlock();
        }
    }
}
```

### 예제 2: tryLock() 활용 - 즉시 포기

```java
public class BankAccountTryLock {
    private int balance;
    private final Lock lock = new ReentrantLock();

    public BankAccountTryLock(int initialBalance) {
        this.balance = initialBalance;
    }

    public boolean withdraw(int amount) {
        if (!lock.tryLock()) {
            System.out.println("[진입 실패] 이미 처리중인 작업이 있습니다.");
            return false;
        }

        try {
            if (balance >= amount) {
                sleep(1000);
                balance -= amount;
                return true;
            } else {
                return false;
            }
        } finally {
            lock.unlock();
        }
    }
}
```

### 예제 3: tryLock(시간) 활용 - 시간 제한 대기

```java
public class BankAccountTimedLock {
    private int balance;
    private final Lock lock = new ReentrantLock();

    public BankAccountTimedLock(int initialBalance) {
        this.balance = initialBalance;
    }

    public boolean withdraw(int amount) {
        try {
            if (!lock.tryLock(500, TimeUnit.MILLISECONDS)) {
                System.out.println("[타임아웃] 락 획득 시간 초과");
                return false;
            }
        } catch (InterruptedException e) {
            System.out.println("[인터럽트] 락 대기 중 중단됨");
            Thread.currentThread().interrupt();
            return false;
        }

        try {
            if (balance >= amount) {
                sleep(1000);
                balance -= amount;
                return true;
            } else {
                return false;
            }
        } finally {
            lock.unlock();
        }
    }
}
```

---

## 6. 사용 시나리오별 선택

### 사용 시나리오별 권장사항

| 시나리오 | 권장 방법 | 이유 |
| --- | --- | --- |
| **단순한 동기화** | `synchronized` | 간단하고 해제를 빠뜨릴 일이 없음 |
| **타임아웃 필요** | `ReentrantLock` + `tryLock(time)` | 무한 대기 방지 |
| **인터럽트 처리** | `ReentrantLock` + `lockInterruptibly()` | 우아한 취소 처리 |
| **공정성 중요** | `ReentrantLock(true)` | 기아 현상 방지 |
| **조건 대기** | `ReentrantLock` + `Condition` | 복잡한 동기화 |

---

## 7. 활용 패턴

### 패턴 1: 리소스 풀 관리

```java
public class ResourcePool<T> {
    private final Queue<T> resources = new LinkedList<>();
    private final Lock lock = new ReentrantLock();
    private final Condition notEmpty = lock.newCondition();

    public void returnResource(T resource) {
        lock.lock();
        try {
            resources.offer(resource);
            notEmpty.signal(); // 대기 중인 스레드 깨우기
        } finally {
            lock.unlock();
        }
    }

    public T acquireResource(long timeout, TimeUnit unit) throws InterruptedException {
        long remaining = unit.toNanos(timeout);
        lock.lock();
        try {
            while (resources.isEmpty()) {
                if (remaining <= 0) {
                    return null; // 타임아웃
                }
                remaining = notEmpty.awaitNanos(remaining); // 남은 시간을 돌려받음
            }
            return resources.poll();
        } finally {
            lock.unlock();
        }
    }
}
```

### 패턴 2: 읽기-쓰기 락 (ReadWriteLock)

```java
public class CacheWithReadWriteLock<K, V> {
    private final Map<K, V> cache = new HashMap<>();
    private final ReadWriteLock rwLock = new ReentrantReadWriteLock();
    private final Lock readLock = rwLock.readLock();
    private final Lock writeLock = rwLock.writeLock();

    public V get(K key) {
        readLock.lock(); // 여러 스레드가 동시에 읽기 가능
        try {
            return cache.get(key);
        } finally {
            readLock.unlock();
        }
    }

    public void put(K key, V value) {
        writeLock.lock(); // 쓰기는 독점적
        try {
            cache.put(key, value);
        } finally {
            writeLock.unlock();
        }
    }
}
```

## 8. 모범 사례와 주의사항

### 모범 사례

### 1. 반드시 finally에서 unlock()

```java
// ✅ 올바른 패턴
lock.lock();
try {
    // 임계 영역
} finally {
    lock.unlock(); // 반드시 실행됨
}
```

### 2. tryLock() 사용 시 unlock() 조건부 호출

```java
// ✅ 올바른 패턴
if (lock.tryLock()) {
    try {
        // 임계 영역
    } finally {
        lock.unlock(); // 락을 획득한 경우에만 해제
    }
}
```

### 3. 타임아웃과 인터럽트 처리

```java
// ✅ 올바른 패턴
try {
    if (lock.tryLock(10, TimeUnit.SECONDS)) {
        try {
            // 임계 영역
        } finally {
            lock.unlock();
        }
    } else {
        // 타임아웃 처리
    }
} catch (InterruptedException e) {
    Thread.currentThread().interrupt(); // 인터럽트 상태 복원
    // 인터럽트 처리
}
```

### 주의사항과 안티패턴

### 잘못된 패턴들

```java
// ❌ finally 없이 unlock
lock.lock();
// 임계 영역
lock.unlock(); // 예외 발생 시 실행되지 않을 수 있음

// ❌ tryLock 실패 시에도 unlock 호출
lock.tryLock();
try {
    // 임계 영역
} finally {
    lock.unlock(); // 락을 획득하지 못했는데 해제 시도
}

// ❌ 인터럽트 상태 복원 누락
try {
    lock.lockInterruptibly();
    // 임계 영역
} catch (InterruptedException e) {
    // 인터럽트 상태 복원 누락
}
```

### 성능 최적화 팁

| 팁 | 설명 | 효과 |
| --- | --- | --- |
| **락 범위 최소화** | 임계 영역을 최대한 작게 유지 | 경합 감소 |
| **tryLock() 활용** | 긴 대기가 예상되면 즉시 포기 옵션 제공 | 응답성 향상 |
| **읽기-쓰기 락 고려** | 읽기가 많은 경우 ReadWriteLock 사용 | 동시성 향상 |

---

## 9. 사용자별로 락 나누기

실제 서비스에서는 **사용자별로 독립적인 락**을 관리해야 하는 경우가 많습니다. 전역 락 하나를 쓰면 서로 상관없는 사용자끼리도 줄을 서기 때문입니다.

### 실제 사용 사례: 사용자별 계좌 관리

```java
public class UserAccountManager {
    // 사용자별 락을 안전하게 관리
    private final ConcurrentHashMap<String, ReentrantLock> userLocks = new ConcurrentHashMap<>();
    private final ConcurrentHashMap<String, Account> accounts = new ConcurrentHashMap<>();

    // 사용자별 락 획득 (스레드 안전)
    private ReentrantLock getUserLock(String userId) {
        return userLocks.computeIfAbsent(userId, k -> new ReentrantLock(true)); // 공정 락
    }

    // 계좌 이체 (데드락 방지 패턴)
    public boolean transfer(String fromUserId, String toUserId, int amount) {
        // 데드락 방지를 위한 정렬된 락 획득
        String firstLock = fromUserId.compareTo(toUserId) < 0 ? fromUserId : toUserId;
        String secondLock = fromUserId.compareTo(toUserId) < 0 ? toUserId : fromUserId;

        ReentrantLock lock1 = getUserLock(firstLock);
        ReentrantLock lock2 = getUserLock(secondLock);

        lock1.lock();
        try {
            lock2.lock();
            try {
                Account fromAccount = accounts.get(fromUserId);
                Account toAccount = accounts.get(toUserId);

                if (fromAccount == null || toAccount == null) {
                    return false;
                }

                if (fromAccount.getBalance() >= amount) {
                    fromAccount.withdraw(amount);
                    toAccount.deposit(amount);

                    System.out.printf("이체 완료: %s → %s, 금액: %d%n",
                        fromUserId, toUserId, amount);
                    return true;
                }
                return false;

            } finally {
                lock2.unlock();
            }
        } finally {
            lock1.unlock();
        }
    }

    // 사용자별 잔액 조회 (타임아웃 적용)
    public Optional<Integer> getBalance(String userId, long timeoutMs) {
        ReentrantLock lock = getUserLock(userId);

        try {
            if (lock.tryLock(timeoutMs, TimeUnit.MILLISECONDS)) {
                try {
                    Account account = accounts.get(userId);
                    return account != null ?
                        Optional.of(account.getBalance()) :
                        Optional.empty();
                } finally {
                    lock.unlock();
                }
            } else {
                System.out.println("잔액 조회 타임아웃: " + userId);
                return Optional.empty();
            }
        } catch (InterruptedException e) {
            Thread.currentThread().interrupt();
            return Optional.empty();
        }
    }
}
```

### 이 구조에서 기억할 점

- `computeIfAbsent()`는 키마다 한 번만 락을 만듭니다. 두 스레드가 동시에 불러도 같은 락을 받습니다.
- 락이 두 개 필요하면 **항상 같은 순서**로 잡습니다. 위 코드는 사용자 ID를 비교해 순서를 정했습니다.
- 사용자 수만큼 락이 계속 쌓입니다. 그렇다고 쓰지 않는 락을 맵에서 지우면, 지우는 순간 다른 스레드가 옛 락을 쥐고 있을 수 있어 같은 사용자에 락이 두 개 생깁니다. 정리가 필요하면 개수를 고정한 락 배열(락 스트라이핑)을 검토합니다.
- 서버가 여러 대면 이 락은 한 서버 안에서만 유효합니다.

---

## 10. 선택 가이드

```mermaid
flowchart TD
    A["동기화 필요"] --> B{"요구사항 분석"}

    B -->|"단순한 동기화"| C["synchronized 사용"]
    B -->|"타임아웃 필요"| D["tryLock 사용"]
    B -->|"인터럽트 처리"| E["lockInterruptibly 사용"]
    B -->|"공정성 중요"| F["ReentrantLock(true)"]
    B -->|"조건 대기 필요"| G["Condition 사용"]
    B -->|"읽기 위주"| H["ReadWriteLock 사용"]

    style C fill:#99ff99
    style D fill:#99ccff
    style E fill:#ffcc99
    style F fill:#ff99cc
    style G fill:#ccff99
    style H fill:#ffccff
```

## 정리

> **핵심 세 줄**
>
> - LockSupport.park()·unpark()는 스레드를 WAITING으로 재우고 깨우는 가장 기본 도구다.
> - ReentrantLock은 tryLock(시간)으로 기다리는 시간을 제한하고, lockInterruptibly()로 인터럽트에 반응하며, 공정 모드로 순서를 보장할 수 있다.
> - lock()을 했으면 반드시 finally에서 unlock()한다.

### 소스 코드

- [sync 패키지 (BankAccountV1~V6)](https://github.com/KMGeon/thread/tree/master/src/main/java/me/geon/thread/sync)
- [sync/lock 패키지](https://github.com/KMGeon/thread/tree/master/src/main/java/me/geon/thread/sync/lock)
- [Locksupport1.java](https://github.com/KMGeon/thread/blob/master/src/main/java/me/geon/thread/Locksupport1.java)
- [Locksupport2.java](https://github.com/KMGeon/thread/blob/master/src/main/java/me/geon/thread/Locksupport2.java)
- 처음 공부할 때 쓴 노트: [docs/concurrentLock.md](https://github.com/KMGeon/thread/blob/master/docs/concurrentLock.md)

## 시리즈 목록

[시작 글: 전체 흐름 한눈에 보기](/java-thread-overview/)

1. [스레드 생명주기와 6가지 상태](/java-thread-lifecycle/)
2. [메모리 가시성과 volatile](/java-volatile-memory-visibility/)
3. [join으로 스레드 끝날 때까지 기다리기](/java-thread-join/)
4. [인터럽트로 스레드 안전하게 멈추기](/java-thread-interrupt/)
5. [wait/notify와 생산자-소비자 문제](/java-wait-notify-producer-consumer/)
6. **synchronized의 한계와 ReentrantLock** (지금 읽는 글)
7. [Lock Condition과 BlockingQueue](/java-lock-condition-blockingqueue/)
8. [스레드 안전한 컬렉션](/java-concurrent-collections/)
9. [Executor와 스레드 풀](/java-executor-thread-pool/)
10. [Future와 CompletableFuture](/java-future-completablefuture/)
11. [동기·비동기와 블로킹·논블로킹](/java-sync-async-blocking-nonblocking/)

이전: [wait/notify와 생산자-소비자 문제](/java-wait-notify-producer-consumer/) · 다음: [Lock Condition과 BlockingQueue](/java-lock-condition-blockingqueue/)
