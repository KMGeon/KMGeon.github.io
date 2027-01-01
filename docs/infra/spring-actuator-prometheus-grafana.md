---
layout: post
title: "Prometheus와 Grafana로 스프링 서버 모니터링하기"
date: 2024-06-25
category: Infra
tags: ["Prometheus", "Grafana", "Spring Boot", "Actuator", "모니터링"]
excerpt: "Spring Actuator의 엔드포인트와 보안 주의점을 정리하고, 프로메테우스로 지표를 모아 그라파나에 연결하는 방법"
permalink: /spring-actuator-prometheus-grafana/
---

## 서론

- 시스템을 운영할 때 모니터링은 매우 중요합니다. 취업을 하면 회사에 Sentry, Datadog 같은 모니터링 도구가 있을 거라고 생각했지만, 저희 서비스에는 모니터링이 없었습니다. 그래서 무료로 구축할 수 있는 Prometheus와 Grafana로 스프링 서버의 지표를 모으는 과정을 정리했습니다.

## 본론

## 1. Prometheus와 Grafana의 역할

![](https://velog.velcdn.com/images/geon_km/post/7891afcd-e974-41cc-9bd8-89d1bed28e2b/image.png)

- 프로메테우스와 그라파나를 이용해서 스프링 서버의 모니터링을 구축하려고 한다.

간단하게 설명하면 프로메테우스는 대상 시스템으로부터 모니터링 지표를 수집하는 역할을 수행하고 그라파나는 프로메테우스가 모은 데이터를 시각화하는 모니터링 툴이다.

## 2. Prometheus, Grafana 실행하기

```yaml
services:
  grafana:
    image: grafana/grafana:latest
    container_name: grafana
    restart: always
    ports:
      - "3000:3000"
    volumes:
      - grafana-data:/var/lib/grafana
    environment:
      - GF_SERVER_ROOT_URL=http://localhost:3000
      - GF_SECURITY_ADMIN_PASSWORD=admin # 로컬 확인용. 실제 서버에서는 바꿔야 한다
    networks:
      - monitoring

  prometheus:
    image: prom/prometheus:latest
    container_name: prometheus
    restart: always
    ports:
      - "9090:9090"
    volumes:
      - ./prometheus/config:/etc/prometheus/
      - prometheus-data:/prometheus
    command:
      - '--config.file=/etc/prometheus/prometheus.yml'
      - '--storage.tsdb.path=/prometheus'
    networks:
      - monitoring

volumes:
  grafana-data:
  prometheus-data:

networks:
  monitoring:
    driver: bridge
```

프로메테우스가 어디에서 지표를 가져올지는 `./prometheus/config/prometheus.yml`에 적는다. 컨테이너에서 내 컴퓨터의 스프링 서버에 접근하려고 `host.docker.internal`을 사용했다.

```yaml
global:
  scrape_interval: 15s

scrape_configs:
  - job_name: spring-actuator
    metrics_path: /actuator/prometheus
    static_configs:
      - targets: ["host.docker.internal:8080"]
```

## 3. Spring Actuator

- 개발자가 애플리케이션을 개발할 때 기능 요구사항만 개발하는 것은 아니다. 실제 운영 단계에 올리게 되면 개발자들이 해야 하는 또 다른 중요한 업무가 있다.
- 운영 환경에서 서비스할 때 필요한 이런 기능들을 프로덕션 준비 기능이라고 한다.
- 지표(metric), 추적(trace), 감사(auditing), 모니터링
- 애플리케이션이 현재 살아있는지, 로그 정보는 정상적으로 설정이 되었는지, 커넥션 풀은 얼마나 사용되고 있는지

의존성 추가

```groovy
implementation 'org.springframework.boot:spring-boot-starter-actuator'
```

실행 결과

```json
{
  "_links": {
    "self": { "href": "http://localhost:8080/actuator", "templated": false },
    "health": { "href": "http://localhost:8080/actuator/health", "templated": false },
    "health-path": { "href": "http://localhost:8080/actuator/health/{*path}", "templated": true }
  }
}
```

- `health`가 `UP`으로 나오면 정상적으로 동작하고 있다는 뜻이다.

### 엔드포인트 활성화와 노출

엔드포인트를 사용하려면 다음 2가지가 필요하다.

1. 엔드포인트 활성화: 해당 기능을 켜고 끄는 설정
2. 엔드포인트 노출: HTTP로 보여줄지, JMX로 보여줄지 정하는 설정

엔드포인트는 대부분 기본으로 활성화되어 있다. `shutdown`은 실행하면 서버가 내려가기 때문에 꺼져 있다. 따라서 보통은 어떤 엔드포인트를 HTTP로 노출할지만 고르면 된다.

```yaml
management:
  endpoints:
    web:
      exposure:
        include: "*"
        exclude: "info" # 제외할 엔드포인트
```

`shutdown`까지 쓰고 싶으면 다음과 같이 활성화한다. `endpoints`가 아니라 `endpoint` 아래에 적는다.

```yaml
management:
  endpoint:
    shutdown:
      enabled: true # Spring Boot 3.4부터는 access: unrestricted
  endpoints:
    web:
      exposure:
        include: "*"
```

### 다양한 엔드포인트

각각의 엔드포인트를 통해서 개발자는 애플리케이션 내부의 수많은 기능을 모니터링 할 수 있다.

- beans : 스프링 컨테이너에 등록된 빈을 보여준다.
- conditions : condition을 통해서 빈을 등록할 때 평가 조건과 일치하거나 일치하지 않는 이유 표시
- configprops : @ConfigurationProperties를 보여준다.
- env : Environment 정보를 보여준다.
- health : 애플리케이션 헬스 정보 보여준다.
- httpexchanges : http 호출 응답 정보를 보여준다. HttpExchangeRepository를 구현한 빈을 별도로 등록해야 한다.
- info : 애플리케이션 정보를 보여준다.
- loggers : 애플리케이션 로거 설정을 보여주고 변경도 할 수 있다.
- metrics : 애플리케이션의 메트릭 정보를 보여준다.
- mappings : @RequestMapping의 정보를 보여준다.
- threaddump : 스레드 덤프를 실행해서 보여준다.
- shutdown : 애플리케이션을 종료한다. 이 기능은 기본적으로 비활성화되어 있다.

### health 정보

- 애플리케이션이 문제가 발생하면 빠르게 알 수 있다.
- 애플리케이션이 사용하는 데이터베이스가 응답하는지 디스크 사용량에는 문제가 없는지 판단하여 정보를 보여준다.

```yaml
management:
  endpoint:
    health:
      show-details: always
  endpoints:
    web:
      exposure:
        include: "*"
```

- 다음과 같이 설정하면 다음과 같이 나오게 된다.

```json
{
  "status": "UP",
  "components": {
    "db": {
      "status": "UP",
      "details": { "database": "H2", "validationQuery": "isValid()" }
    },
    "diskSpace": {
      "status": "UP",
      "details": {
        "total": 494384795648,
        "free": 423133499392,
        "threshold": 10485760,
        "path": "/path/to/project/.",
        "exists": true
      }
    },
    "ping": { "status": "UP" }
  }
}
```

- 만약에 이렇게 정보가 부담스러우면 다음과 같이 바꾸면 된다.

```yaml
management:
  endpoint:
    health:
      show-components: always
```

- 이렇게 바꾸면 구성 요소별로 UP, DOWN만 출력된다.

### 애플리케이션 정보

- info 엔드포인트는 애플리케이션의 기본 정보를 노출한다.
  - java : 자바 런타임 정보
  - os
  - env
  - build : 빌드 정보, `META-INF/build-info.properties` 파일이 필요하다.
  - git : git 정보, `git.properties` 파일이 필요하다.

```groovy
id 'com.gorylenko.gradle-git-properties' version '2.4.1'
```

![](https://velog.velcdn.com/images/geon_km/post/a778efa2-fc2d-4836-a83c-e2dd53b1608d/image.png)

- `management.info.git.mode`를 `full`로 설정하면 더 자세한 정보가 나온다.

- 기본적으로 java, env, os는 비활성화되어 있다.

### 로거

- loggers 엔드포인트를 사용하면 로깅과 관련된 정보를 확인하고, 실시간으로 변경할 수 있다.

### HTTP 요청 응답 기록

- HTTP 요청과 응답 과거 기록을 확인하고 싶으면 httpexchanges 엔드포인트로 확인이 가능하다.
- `HttpExchangeRepository` 인터페이스를 빈으로 등록하면 사용할 수 있다. 스프링 부트는 구현체로 `InMemoryHttpExchangeRepository`를 제공한다.

### 액츄에이터와 보안

- 액츄에이터가 제공하는 기능은 너무 많아서 외부 인터넷 망이 공개된 곳에 노출은 좋지 않다. 외부 접근을 막고 내부망에서 사용하는게 안전하다.
- 외부 인터넷 망을 통해서 8080포트에만 접근할 수 있다. 다른 포트는 내부망에서만 접근할 수 있으면 다른 포트에서 설정하면 된다.
- 액츄에이터의 기능을 애플리케이션 서버와는 다른 포트에서 실행하려면 다음과 같이 설정하면 된다.

```yaml
management:
  server:
    port: 9292
```

## 4. 스프링과 프로메테우스 연결하기

- 스프링에 actuator와 prometheus 의존성을 추가한다.

```groovy
implementation 'org.springframework.boot:spring-boot-starter-actuator'
implementation 'io.micrometer:micrometer-registry-prometheus'
```

> actuator는 실제 운영에서는 보안적인 부분을 신경을 써야합니다. 하지만 이번에는 간단한 프로젝트에서 기록하기 위해서 가장 간단한 버전으로 작성을 하겠습니다.

- spring actuator를 추가를 하여 빌드를 하였으면 yml에 설정을 해야합니다.

```yaml
management:
  info:
    java:
      enabled: true
    os:
      enabled: true
    env:
      enabled: true
  endpoint:
    health:
      show-details: always
  endpoints:
    web:
      exposure:
        include: "*"
```

- 이후 spring서버를 실행시키고 `localhost:8080/actuator`를 살펴보면 다양한 정보가 보이는데 여기서 `http://localhost:8080/actuator/prometheus`을 살펴보면 관련 데이터가 나온다. 이것이 프로메테우스가 가져가는 데이터이다.
  ![](https://velog.velcdn.com/images/geon_km/post/19a8f8d4-7bcf-41e7-b444-9e3cde60baf0/image.png)
- 프로메테우스에 접속하기 위해서는 `9090`포트에 접근하면 프로메테우스에 접근할 수 있습니다.

![](https://velog.velcdn.com/images/geon_km/post/da7913c1-441e-45ea-aa7f-be2fcbede876/image.png)

- Status > Targets 화면에서 `spring-actuator`가 `UP`이면 정상적으로 연결된 것입니다.
- 이후 그라파나(`http://localhost:3000`)에 접속해 데이터 소스로 Prometheus를 추가합니다. 두 컨테이너가 같은 네트워크에 있으므로 주소는 `http://prometheus:9090`입니다.
