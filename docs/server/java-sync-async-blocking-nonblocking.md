---
layout: post
title: "자바 멀티스레드 11편 - 동기·비동기와 블로킹·논블로킹"
date: 2025-08-24 09:11:00 +0900
category: Server
tags: ["Java", "멀티스레드", "비동기", "논블로킹"]
excerpt: "헷갈리는 두 기준을 나눠 4가지 조합을 카페 주문, Java I/O, 웹 크롤러 예제로 정리"
permalink: /java-sync-async-blocking-nonblocking/
---

> **자바 멀티스레드 시리즈** · 11 / 11  
> 김영한 님의 인프런 강의 [김영한의 실전 자바 - 고급 1편, 멀티스레드와 동시성](https://www.inflearn.com/course/김영한의-실전-자바-고급-1)를 듣고 공부한 내용을 정리했습니다.

동기/비동기와 블로킹/논블로킹은 비슷해 보여서 자주 헷갈립니다. 이 글에서는 두 기준이 각각 무엇을 묻는지 나누고, 4가지 조합을 카페 주문과 Java I/O, 웹 크롤러 예제로 정리합니다.

---

## 핵심 개념 정리

### 동기(Synchronous) vs 비동기(Asynchronous)

- **호출한 함수가 결과를 언제 받느냐**의 문제
- 동기: 호출 즉시 결과를 받음
- 비동기: 호출 후 나중에 결과를 받음

### Blocking vs Non-blocking

- **호출한 함수가 제어권을 언제 돌려주느냐**의 문제
- Blocking: 작업이 완료될 때까지 제어권을 돌려주지 않음
- Non-blocking: 작업 완료 여부와 관계없이 바로 제어권을 돌려줌

---

## 4가지 조합 시각화

### 1. 동기 + Blocking

```text
클라이언트                    서버
    |                        |
    | ---- 요청 보냄 ------>   |
    |                        | (처리중...)
    | (대기중...)             |
    | (제어권 없음)            |
    |                        |
    | <---- 응답 받음 ------   | (처리 완료)
    | (제어권 복구)            |
    |                        |
```

**특징:**

- 요청 후 응답이 올 때까지 대기
- 제어권이 없어서 다른 일을 할 수 없음
- 일반적인 함수 호출 방식

```java
// 예시: 일반적인 HTTP 요청
String result = httpClient.get("https://api.com/data");
// 이 줄이 실행되기 전까지 위 요청이 완료되어야 함
System.out.println(result);
```

### 2. 비동기 + Non-blocking

```text
클라이언트                    서버
    |                        |
    | ---- 요청 보냄 ------>   |
    | (즉시 제어권 돌아옴)      | (백그라운드 처리)
    |                        |
    | (다른 작업 수행)         |
    |                        |
    | <---- 콜백/알림 ------   | (처리 완료시)
    | (결과 처리)              |
```

**특징:**

- 요청 후 바로 제어권을 받아 다른 작업 가능
- 결과는 나중에 콜백이나 Future로 받음
- 가장 효율적인 방식

```java
// 예시: CompletableFuture
CompletableFuture<String> future = CompletableFuture.supplyAsync(() -> {
    return httpClient.get("https://api.com/data");
});

// 다른 작업 수행 가능
doOtherWork();

// 나중에 결과 처리
future.thenAccept(result -> System.out.println(result));
```

### 3. 동기 + Non-blocking

```text
클라이언트                    서버
    |                        |
    | ---- 요청 보냄 ------>   |
    | <---- 즉시 리턴 ------   | (아직 준비 안됨)
    |                        |
    | ---- 다시 요청 ------>   |
    | <---- 즉시 리턴 ------   | (아직 준비 안됨)
    |                        |
    | ---- 다시 요청 ------>   |
    | <---- 결과 리턴 ------   | (준비됨!)
```

**특징:**

- 결과가 준비될 때까지 계속 확인(폴링)
- 제어권은 바로 돌아오지만 결과는 기다려야 함
- CPU 자원을 낭비할 수 있음

```java
// 예시: Future를 기다리지 않고 완료 여부만 확인
while (!future.isDone()) {   // 바로 true/false를 돌려줌
    doOtherWork();
    Thread.sleep(100);       // 잠깐 쉬고 다시 확인
}
System.out.println(future.get());
```

### 4. 비동기 + Blocking

```text
클라이언트                    서버
    |                        |
    | ---- 요청 보냄 ------>   |
    |                        | (백그라운드 처리)
    | (대기중...)             |
    | (제어권 없음)            |
    |                        |
    | <---- 알림 받음 ------   | (처리 완료)
    | (제어권 복구)            |
    |                        |
```

**특징:**

- 비동기로 요청했지만 결과를 기다리며 블록됨
- 비동기로 얻는 이점이 거의 없음
- 비동기의 장점을 살리지 못함

```java
// 예시: 비동기 Future를 동기적으로 기다리는 경우
CompletableFuture<String> future = CompletableFuture.supplyAsync(() -> {
    return httpClient.get("https://api.com/data");
});

// 즉시 get()으로 결과를 기다림 (블록킹)
String result = future.get(); // 비동기의 의미가 없어짐
```

---

## 실제 시나리오 비교

### 카페 주문 예시

### 동기 + Blocking (일반적인 카페)

```text
고객: "아메리카노 하나 주세요"
     ↓
바리스타: "네, 잠깐만 기다리세요"
     ↓
고객: (카운터 앞에서 대기) ← 다른 일 못함
     ↓
바리스타: "아메리카노 나왔습니다"
     ↓
고객: 커피 수령
```

### 비동기 + Non-blocking (진동벨 카페)

```text
고객: "아메리카노 하나 주세요"
     ↓
바리스타: "진동벨 드릴게요, 준비되면 알려드립니다"
     ↓
고객: 진동벨 받고 자리에 가서 다른 일 함 ← 자유롭게 활동
     ↓
진동벨: 삐삐삐~ (커피 완성 알림)
     ↓
고객: 커피 수령
```

### Java I/O 예시

### 전통적인 I/O (Blocking)

```java
// 파일 읽기 - 완전히 읽을 때까지 대기
FileInputStream fis = new FileInputStream("large-file.txt");
byte[] data = fis.readAllBytes(); // 블록킹
processData(data);
```

```text
Thread                       File System
  |                             |
  | ---- read() 요청 -------->   |
  | (대기...)                    | (디스크 읽기)
  | (CPU 놀고 있음)              |
  |                             |
  | <---- 데이터 리턴 ---------   | (완료)
  | processData() 실행           |
```

### NIO (Non-blocking)

논블로킹으로 바꿀 수 있는 것은 소켓 채널입니다. `FileChannel`은 NIO에 들어 있지만 항상 블로킹으로 읽습니다.

```java
SocketChannel channel = SocketChannel.open(address);
channel.configureBlocking(false); // 논블로킹 모드

ByteBuffer buffer = ByteBuffer.allocate(1024);
while (channel.read(buffer) == 0) { // 아직 온 데이터가 없으면 0을 바로 반환
    doOtherWork();
}
buffer.flip();
processData(buffer);
```

```text
Thread                       Socket
  |                             |
  | ---- read() 시도 -------->   |
  | <---- 0 리턴 (준비안됨) ---   | (데이터 도착 전)
  | doOtherWork() 실행           |
  |                             |
  | ---- read() 재시도 ------>   |
  | <---- 데이터 리턴 ---------   | (데이터 도착)
  | processData() 실행           |
```

실제 서버는 이렇게 반복해서 묻지 않고, `Selector`에 채널을 여러 개 등록해 준비된 채널만 통보받습니다.

---

## Java에서의 실제 구현

### 1. Blocking I/O (전통적인 방식)

```java
public class BlockingExample {
    public void readFile() {
        try {
            // 파일이 완전히 읽힐 때까지 대기
            byte[] data = Files.readAllBytes(Paths.get("file.txt"));

            // 이 라인은 위 작업이 완료된 후에만 실행됨
            System.out.println("파일 크기: " + data.length);

        } catch (IOException e) {
            e.printStackTrace();
        }
    }
}
```

### 2. 비동기 파일 읽기 + 완료 확인

```java
public class NonBlockingExample {
    public void readFileNonBlocking() {
        try {
            Path path = Paths.get("file.txt");
            AsynchronousFileChannel channel = AsynchronousFileChannel.open(path);
            ByteBuffer buffer = ByteBuffer.allocate(1024);

            // 비동기 읽기 - 즉시 리턴
            Future<Integer> result = channel.read(buffer, 0);

            // 다른 작업 수행 가능
            System.out.println("파일 읽기 시작됨, 다른 작업 수행 중...");
            doOtherWork();

            // 결과 확인 (논블록킹 체크)
            while (!result.isDone()) {
                System.out.println("아직 읽기 중...");
                Thread.sleep(100);
                // 계속 다른 작업 가능
            }

            Integer bytesRead = result.get();
            System.out.println("읽은 바이트: " + bytesRead);

        } catch (Exception e) {
            e.printStackTrace();
        }
    }

    private void doOtherWork() {
        // CPU를 활용한 다른 작업들
        for (int i = 0; i < 1000; i++) {
            Math.sqrt(i);
        }
    }
}
```

### 3. 완전 비동기 (콜백 방식)

```java
public class AsyncCallbackExample {
    public void readFileAsync() {
        try {
            Path path = Paths.get("file.txt");
            AsynchronousFileChannel channel = AsynchronousFileChannel.open(path);
            ByteBuffer buffer = ByteBuffer.allocate(1024);

            // 콜백으로 완전 비동기 처리
            channel.read(buffer, 0, null, new CompletionHandler<Integer, Object>() {
                @Override
                public void completed(Integer result, Object attachment) {
                    System.out.println("파일 읽기 완료: " + result + " bytes");
                    // 결과 처리 로직
                }

                @Override
                public void failed(Throwable exc, Object attachment) {
                    System.out.println("파일 읽기 실패: " + exc.getMessage());
                }
            });

            // 메인 스레드는 즉시 다른 작업 수행
            System.out.println("파일 읽기 요청 완료, 메인 작업 계속 진행");
            doMainWork();

        } catch (Exception e) {
            e.printStackTrace();
        }
    }
}
```

---

## 성능 특성 비교

### 처리량 (Throughput) 관점

작업 하나가 8초 기다리는 I/O이고 동시에 받아 줄 여유가 있다고 가정한 그림입니다.

```text
동기 + Blocking
요청1: |████████| (8초)
요청2:         |████████| (8초)
요청3:                 |████████| (8초)
총 시간: 24초, 처리량: 3요청/24초

비동기 + Non-blocking
요청1: |████████| (8초)
요청2: |████████| (8초)
요청3: |████████| (8초)
총 시간: 8초, 처리량: 3요청/8초
```

### 자원 사용 관점

블로킹 방식은 기다리는 요청마다 스레드를 하나씩 붙잡아 둡니다. 동시에 200개를 처리하려면 스레드 200개와 그만큼의 스택 메모리가 필요한데, 대부분은 DB나 네트워크 응답을 기다립니다.

논블로킹 방식은 적은 스레드가 준비된 작업만 골라 처리합니다. 대신 이벤트 루프 안에서 오래 걸리는 작업을 하면 다른 요청까지 모두 밀립니다.

---

### Blocking 방식

```text
Thread Pool (크기: 200)
├── Thread-1: [BLOCKED] - DB 쿼리 대기중
├── Thread-2: [BLOCKED] - HTTP 응답 대기중
├── Thread-3: [BLOCKED] - 파일 I/O 대기중
├── ...
└── Thread-200: [BLOCKED] - 네트워크 대기중

메모리 사용량: 200 * 1MB = 200MB (스레드 스택)
실제 CPU 사용률: 5% (대부분 대기상태)
```

### Non-blocking 방식

```text
Thread Pool (크기: 10)
├── Thread-1: [RUNNABLE] - 이벤트 루프 실행중
├── Thread-2: [RUNNABLE] - 콜백 처리중
├── Thread-3: [RUNNABLE] - 비즈니스 로직 실행중
├── ...
└── Thread-10: [RUNNABLE] - 요청 처리중

메모리 사용량: 10 * 1MB = 10MB
실제 CPU 사용률: 90% (효율적 활용)
```

---

## 언제 어떤 방식을 사용할까?

### 동기 + Blocking

- **간단한 순차 작업**
- **디버깅이 쉬워야 하는 경우**
- **작은 규모 애플리케이션**

```java
// 설정 파일 읽기 (애플리케이션 시작시 한번)
Properties config = loadConfig("application.properties");
String dbUrl = config.getProperty("db.url");
```

### 비동기 + Non-blocking

- **높은 동시성이 필요한 경우**
- **I/O 집약적인 작업**
- **마이크로서비스 아키텍처**

```java
// 여러 서비스 동시 호출
CompletableFuture<User> userFuture = userService.getUserAsync(userId);
CompletableFuture<Order> orderFuture = orderService.getOrdersAsync(userId);
CompletableFuture<Product> productFuture = productService.getProductsAsync();

// 모든 결과를 조합
CompletableFuture.allOf(userFuture, orderFuture, productFuture)
    .thenRun(() -> {
        // 모든 데이터가 준비되면 실행
        renderUserDashboard(userFuture.join(), orderFuture.join(), productFuture.join());
    });
```

### 동기 + Non-blocking

- **폴링이 필요한 상황**
- **실시간성이 중요하지만 콜백을 쓸 수 없는 경우**

```java
// 게임 루프에서 키보드 입력 체크
while (gameRunning) {
    KeyEvent event = keyboard.pollEvent(); // non-blocking
    if (event != null) {
        handleKeyEvent(event);
    }

    updateGame();
    renderFrame();
    Thread.sleep(16); // 60 FPS
}
```

### 비동기 + Blocking

- **요청 처리 중에 바로 `get()`으로 기다리는 패턴은 피한다**
- **비동기로 얻는 이점이 사라진다**

```java
// 잘못된 예시 - 하지 말 것!
CompletableFuture<String> future = asyncService.getData();
String result = future.get(); // 비동기를 동기로 만듦
```

---

## 실전 예제: 웹 크롤러

### Blocking 방식 (전통적)

```java
public class BlockingWebCrawler {
    public List<String> crawlUrls(List<String> urls) {
        List<String> results = new ArrayList<>();

        for (String url : urls) {
            try {
                // 각 URL을 순차적으로 처리
                String content = httpClient.get(url); // 블로킹
                String processed = processContent(content);
                results.add(processed);

                System.out.println("처리 완료: " + url);
            } catch (Exception e) {
                System.out.println("실패: " + url);
            }
        }

        return results;
    }
}

// 100개 URL 처리시: 100 * 2초 = 200초
```

### 비동기 방식 (CompletableFuture)

```java
// 호출한 쪽은 기다리지 않는다. 다만 httpClient.get()은 블로킹이라 작업 스레드는 기다린다
public class AsyncWebCrawler {
    private final ExecutorService executor = Executors.newFixedThreadPool(10);

    public CompletableFuture<List<String>> crawlUrlsAsync(List<String> urls) {
        List<CompletableFuture<String>> futures = urls.stream()
            .map(this::crawlSingleUrl)
            .collect(Collectors.toList());

        return CompletableFuture.allOf(futures.toArray(new CompletableFuture[0]))
            .thenApply(v -> futures.stream()
                .map(CompletableFuture::join)
                .filter(Objects::nonNull)
                .collect(Collectors.toList()));
    }

    private CompletableFuture<String> crawlSingleUrl(String url) {
        return CompletableFuture.supplyAsync(() -> {
            try {
                String content = httpClient.get(url);
                String processed = processContent(content);
                System.out.println("처리 완료: " + url);
                return processed;
            } catch (Exception e) {
                System.out.println("실패: " + url);
                return null;
            }
        }, executor);
    }
}

// 100개 URL 처리시: 스레드 10개가 나눠 처리하므로 100 / 10 * 2초 = 약 20초
```

---

## 한눈에 비교

| 구분 | 제어권 반환 | 결과 수신 | 특징 | 사용 사례 |
| --- | --- | --- | --- | --- |
| **동기 + Blocking** | 작업 완료 후 | 즉시 | 가장 직관적 | 간단한 순차 처리 |
| **비동기 + Non-blocking** | 즉시 | 나중에 콜백 | 가장 효율적 | 고성능 서버 |
| **동기 + Non-blocking** | 즉시 | 폴링으로 확인 | 폴링 오버헤드 | 게임, 실시간 시스템 |
| **비동기 + Blocking** | 작업 완료 후 | 나중에 | 비효율적 패턴 | 피해야 할 패턴 |

**핵심 원칙:**

1. **I/O 집약적** → 비동기 + Non-blocking
2. **CPU 집약적** → 동기 + Blocking (적절한 스레드 풀)
3. **간단한 로직** → 동기 + Blocking
4. **높은 동시성** → 비동기 + Non-blocking

---

## 정리

> **핵심 세 줄**
>
> - 동기/비동기는 "결과를 언제 받느냐"의 문제다.
> - 블로킹/논블로킹은 "호출한 쪽이 기다리며 멈춰 있느냐"의 문제다.
> - 두 기준을 조합하면 4가지가 나오고, 자바에서는 전통 I/O, NIO, CompletableFuture가 각각의 예다.

### 소스 코드

- 처음 공부할 때 쓴 노트: [docs/동기-비동기-blocking-nonblocking.md](https://github.com/KMGeon/thread/blob/master/docs/%EB%8F%99%EA%B8%B0-%EB%B9%84%EB%8F%99%EA%B8%B0-blocking-nonblocking.md)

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
10. [Future와 CompletableFuture](/java-future-completablefuture/)
11. **동기·비동기와 블로킹·논블로킹** (지금 읽는 글)

이전: [Future와 CompletableFuture](/java-future-completablefuture/)
