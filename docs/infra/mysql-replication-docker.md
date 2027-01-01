---
layout: post
title: "Docker로 MySQL Replication 구성하기"
date: 2024-06-25
category: Infra
tags: ["MySQL", "Replication", "Docker", "Docker Compose", "고가용성"]
excerpt: "Percona Server 3대로 Master-Slave 복제를 구성하고, 브리지 네트워크 alias로 컨테이너 IP가 바뀌는 문제를 해결한 과정"
permalink: /mysql-replication-docker/
---

## 서론

- 이번에는 Docker로 MySQL Replication 구축 과정에 대해서 기록합니다. Replication에 관심을 가지게 된 계기는 DB를 운영할 때 확장성과 가용성이 중요하고, 이때 가장 많이 사용되는 기술이 Replication이기 때문입니다.
- 최종적으로 다음과 같은 순서로 학습할 계획입니다.

1. MySQL Bridge Network Replication
2. Orchestrator를 이용한 High Availability(HA) 구성
3. 모니터링
4. Swarm 모드 확장 및 Backup

- 이번에는 1번 Bridge Network를 통한 Replication을 설정하겠습니다.

## 본론

- 이번에는 MySQL과 호환되는 [Percona Server](https://docs.percona.com/percona-server/8.0/quickstart-docker.html)를 기반으로 실행합니다. 이미지는 환경에 맞게 바꿀 수 있습니다. 아래 `-aarch64` 이미지는 Apple Silicon 같은 ARM 환경용입니다.
- 전체 구조는 다음과 같습니다.

![](https://velog.velcdn.com/images/geon_km/post/6c69ce5d-2593-4814-90de-ffdacc9d6c42/image.png)

## Replication

Replication은 데이터베이스에서 데이터를 한 서버(Master)에서 다른 서버(Slave)로 복제하는 기술입니다. 이를 통해 데이터의 확장성, 가용성을 높이고, 장애 복구 시간을 줄이며, 읽기 성능을 향상시킬 수 있습니다. 특히 **분산 시스템에서 자주 사용**됩니다. 이를 통해 주요 **서버의 부하를 줄이고 여러 서버에 걸쳐 데이터를 분산시킬 수 있습니다.**

### Replication의 동작 원리

MySQL의 Replication은 일반적으로 Master-Slave 구조로 구성됩니다. Master는 데이터를 변경하는 트랜잭션의 로그를 기록하고, Slave는 이를 읽어 자신의 데이터베이스에 반영합니다.

Replication의 기본 동작 흐름은 다음과 같습니다:

1. Binlog 작성 (Master)<br />Master는 데이터베이스의 변경 사항(INSERT, UPDATE, DELETE 등)을 **Binary Log(binlog)** 에 기록합니다.<br />이 로그는 트랜잭션의 순서와 상태를 포함하며 Slave에게 전달됩니다.
2. Relay Log 수신 및 저장 (Slave)<br />Slave는 Master의 Binlog를 복제하여 자신의 Relay Log에 저장합니다.<br />이 과정에서 Slave는 Master의 위치를 추적하여 복제를 지속적으로 유지합니다.
3. SQL 스레드 실행 (Slave)<br />Slave는 Relay Log를 기반으로 SQL 명령을 실행하여 Master와 동일한 데이터베이스 상태를 유지합니다.
4. 비동기적 복제<br />MySQL Replication은 기본적으로 비동기 방식으로 동작합니다. Slave는 Master의 상태를 따라가지만 즉각적으로 동일한 상태가 되지는 않습니다. 필요에 따라 반동기적(Semi-synchronous) 복제를 설정할 수도 있습니다.

## Replication의 주요 특징

1. 확장성(Scalability)<br />Master는 데이터 변경 작업을 처리하고 Slave는 읽기 작업을 분담함으로써 읽기 성능을 향상시킬 수 있습니다.
2. 가용성(High Availability)<br />Master 서버에 문제가 생기더라도 Slave 서버로 빠르게 전환(Failover)하여 시스템을 계속 운영할 수 있습니다.
3. 백업 및 분석 용이성<br />Slave 서버를 이용해 데이터를 백업하거나 분석 작업을 수행할 수 있습니다. 이 과정에서 Master의 부하를 최소화할 수 있습니다.
4. 유연성<br />다양한 복제 설정(예: Single-Master Multi-Slave, Multi-Master 등)을 지원하여 요구 사항에 맞게 구성을 조정할 수 있습니다.

### Replication의 한계와 고려 사항

1. 비동기적 특성<br />기본적으로 비동기적으로 동작하므로, Master와 Slave 간 데이터 지연(Lag)이 발생할 수 있습니다.<br />반동기적 복제를 설정하면 데이터 손실 위험이 줄지만, 쓰기 성능에 영향을 미칠 수 있습니다.
2. Failover 복잡성<br />Master 장애 시 Slave를 Master로 승격(Promotion)하는 작업이 필요합니다. 이를 자동화하려면 추가적인 도구(예: Orchestrator)를 도입해야 합니다.
3. 데이터 손실 가능성<br />Master 장애 시 Binlog가 Slave에 완전히 전달되지 않았다면 데이터 손실이 발생할 수 있습니다.

## Master-Slave Replication 구성하기

- 시작에 앞서 다음과 같은 폴더 구조를 만들겠습니다. `data` 안의 파일은 MySQL이 실행되면서 만듭니다.

```text
db001
|-- conf
|-- data
|   |-- #innodb_redo
|   |-- #innodb_temp
|   |-- mysql
|   |-- performance_schema
|   `-- sys
`-- log
db002
|-- conf
|-- data
|   |-- #innodb_redo
|   |-- #innodb_temp
|   |-- mysql
|   |-- performance_schema
|   `-- sys
`-- log
db003
|-- conf
|-- data
|   |-- #innodb_redo
|   |-- #innodb_temp
|   |-- mysql
|   |-- performance_schema
|   `-- sys
`-- log
```

- 해당 경로를 살펴보면 크게 conf, data, log로 설정이 되어져 있습니다. 해당 부분은 컨테이너를 지우면 안에 있던 데이터도 사라지기 때문에 볼륨(volume)으로 연결해 호스트에 저장합니다.
- db 3개를 사용하기 때문에 3개의 폴더에 conf, data, log를 추가하겠습니다. 또한 권한 설정이 필요합니다.

> 적절한 권한을 설정<br />테스트를 위해서 chmod 777를 주었을 때 권한이 너무 넓다는 이유로 MySQL이 설정 파일을 무시한 경우가 있었습니다. 적절한 권한을 주기 위해서는 파일에 644, 폴더에는 755를 통해서 권한을 설정합니다.

```bash
find db001 db002 db003 -type d -exec chmod 755 {} +
find db001 db002 db003 -type f -exec chmod 644 {} +
```

- 각 conf에 간단한 my.cnf파일을 설정을 합니다. 해당 파일을 db001, db002, db003에 따라서 각각 처리를 합니다. 이때 가장 중요한 부분은 `server-id`, `report_host`를 서버마다 다르게 설정하는 것입니다. 예를 들어 db002는 `server-id = 200`, `report_host = db002`로 둡니다.

```ini
[mysqld]
log_bin                     = mysql-bin
binlog_format               = ROW
gtid_mode                   = ON
enforce-gtid-consistency    = true
server-id                   = 100
log_slave_updates
datadir                     = /var/lib/mysql
socket                      = /var/lib/mysql/mysql.sock

# Disabling symbolic-links is recommended to prevent assorted security risks
symbolic-links              = 0

log-error                   = /var/log/mysql/mysqld.log
pid-file                    = /var/run/mysqld/mysqld.pid

report_host                 = db001

[mysqld_safe]
pid-file                    = /var/run/mysqld/mysqld.pid
socket                      = /var/lib/mysql/mysql.sock
nice                        = 0
```

### Docker 컨테이너 실행

- 가장 간단한 방법으로 docker에 mysql을 3개 올리겠습니다. 관련 정보를 살펴보면 volume에서 log, conf, data를 설정하였습니다. 이후 가장 간단하게 docker ps를 통해서 docker의 유무를 체크하고 바로 다음 단계로 넘어가겠습니다.

```bash
docker run -d -p 3306:3306 --name db001 \
-e MYSQL_ROOT_PASSWORD=1234 \
-v ~/docker/db/db001/log:/var/log/mysql \
-v ~/docker/db/db001/data:/var/lib/mysql \
-v ~/docker/db/db001/conf:/etc/my.cnf.d \
percona/percona-server:8.0.39-aarch64

docker run -d -p 3307:3306 --name db002 \
-e MYSQL_ROOT_PASSWORD=1234 \
-v ~/docker/db/db002/log:/var/log/mysql \
-v ~/docker/db/db002/data:/var/lib/mysql \
-v ~/docker/db/db002/conf:/etc/my.cnf.d \
percona/percona-server:8.0.39-aarch64

docker run -d -p 3308:3306 --name db003 \
-e MYSQL_ROOT_PASSWORD=1234 \
-v ~/docker/db/db003/log:/var/log/mysql \
-v ~/docker/db/db003/data:/var/lib/mysql \
-v ~/docker/db/db003/conf:/etc/my.cnf.d \
percona/percona-server:8.0.39-aarch64
```

- 처음에 db001을 접근하여 복제용 계정을 추가하겠습니다.

```bash
docker exec -it -uroot db001 mysql -u root -p
# > 비밀번호 입력

# 여기부터는 MySQL 안에서 실행
CREATE USER 'repl'@'%' IDENTIFIED BY 'repl';
GRANT REPLICATION SLAVE ON *.* TO 'repl'@'%';
# 권한 즉시 적용
FLUSH PRIVILEGES;
```

- 해당 과정을 통해서 master db에서 유저를 만들고 해당 db의 ip를 확인한다. ifconfig 명령어를 통해서 확인이 가능하다.
- 해당하는 ip를 slave db002, db003에 기본적인 ip로 설정을 합니다.

![](https://velog.velcdn.com/images/geon_km/post/dc3ee518-5ff8-4c17-ae1f-85b5e1d7b943/image.png)

- 이후 db002, db003에서 접속하여 다음과 같은 작업을 수행합니다. `reset master`는 그 서버의 binlog와 GTID 기록을 모두 지우므로, 데이터가 없는 새 Slave에서만 실행합니다.

```sql
reset master;

CHANGE MASTER TO MASTER_HOST='${master_IP}',
 MASTER_USER='repl',
 MASTER_PASSWORD='repl',
 MASTER_AUTO_POSITION=1,
 MASTER_SSL=1;
START REPLICA;

show slave status\G
```

![](https://velog.velcdn.com/images/geon_km/post/277a5932-6602-4067-a3a0-fc2e8c418130/image.png)

- 위 과정을 통해서 가장 간단하게 mysql replication을 수행할 수 있었습니다.

> 하지만 조금의 문제점이 있습니다. 컨테이너가 꺼졌다가 켜지면 IP가 바뀔 수 있습니다. 또한 docker run을 통해서 관리하기 너무 힘들다는 문제가 있기 때문에 이 2가지 문제를 network, compose를 통해서 처리하겠습니다.

## Bridge Network Replication

- 컨테이너는 언제든지 재 시작될 수 있고 Container가 재 시작하게 되면 IP가 변경될 수 있다. 기존의 Ifconfig를 통해서 Master DB의 IP를 기반으로 설정을 하여 HA 구성을 처리했다.
- 하지만 IP가 바뀐다면 Replication이 깨질 수 있기 때문에 Bridge Network를 구성하고 alias(네트워크 안에서 쓰는 이름)로 연결해서 IP가 바뀌어도 문제가 없게 하겠다.

### 1. 네트워크 생성

```bash
docker network create --driver bridge mybridge
```

### 2. Docker-compose.yml

- 이름이 겹치지 않도록 앞에서 `docker run`으로 만든 컨테이너는 먼저 `docker rm -f db001 db002 db003`으로 지웁니다.
- 해당 과정을 통해서 이제는 docker run을 여러번 할 필요가 없어지고 관련설정을 따로 변수로 관리할 수 있습니다.
- 이제 생성된 Bridge Network를 이용하여 각 MySQL 서버의 컨테이너를 생성합니다. 각 컨테이너는 'mybridge'라는 이름의 네트워크에 연결되며, 'db001', 'db002', 'db003'라는 net alias를 각각 부여받습니다. 이를 통해 각 컨테이너는 서로 통신할 수 있는 환경을 구성하게 됩니다.

```yaml
version: '3.8'

networks:
  mybridge:
    external: true # 위에서 만든 네트워크를 그대로 사용

services:
  db001:
    image: percona/percona-server:8.0.39-aarch64
    container_name: db001
    networks:
      mybridge:
        aliases:
          - db001
    ports:
      - "3306:3306"
    environment:
      MYSQL_ROOT_PASSWORD: "1234"
    volumes:
      - ~/docker/db/db001/log:/var/log/mysql
      - ~/docker/db/db001/data:/var/lib/mysql
      - ~/docker/db/db001/conf/my.cnf:/etc/my.cnf

  db002:
    image: percona/percona-server:8.0.39-aarch64
    container_name: db002
    networks:
      mybridge:
        aliases:
          - db002
    ports:
      - "3307:3306"
    environment:
      MYSQL_ROOT_PASSWORD: "1234"
    volumes:
      - ~/docker/db/db002/log:/var/log/mysql
      - ~/docker/db/db002/data:/var/lib/mysql
      - ~/docker/db/db002/conf/my.cnf:/etc/my.cnf

  db003:
    image: percona/percona-server:8.0.39-aarch64
    container_name: db003
    networks:
      mybridge:
        aliases:
          - db003
    ports:
      - "3308:3306"
    environment:
      MYSQL_ROOT_PASSWORD: "1234"
    volumes:
      - ~/docker/db/db003/log:/var/log/mysql
      - ~/docker/db/db003/data:/var/lib/mysql
      - ~/docker/db/db003/conf/my.cnf:/etc/my.cnf
```

### Replication 설정

- 이전과 동일하게 Master DB에 계정과 권한을 설정합니다.

```bash
docker exec -it -uroot db001 mysql -u root -p
# > 비밀번호 입력

# 여기부터는 MySQL 안에서 실행
CREATE USER 'repl'@'%' IDENTIFIED BY 'repl';
GRANT REPLICATION SLAVE ON *.* TO 'repl'@'%';
# 권한 즉시 적용
FLUSH PRIVILEGES;
```

- 이미 앞 단계에서 복제를 시작한 데이터를 그대로 쓴다면 Slave에서 `STOP REPLICA;`를 먼저 실행합니다.
- 이후 Slave 설정을 할때 기존의 Ifconfig를 통해 얻은 IP가 아닌 alias를 통해 연결합니다.

```bash
docker exec -it db002 mysql -u root -p
# 비밀번호 입력

CHANGE MASTER TO
    MASTER_HOST='db001',
    MASTER_USER='repl',
    MASTER_PASSWORD='repl',
    MASTER_AUTO_POSITION=1,
    MASTER_SSL=1;
START REPLICA;

SHOW SLAVE STATUS\G

docker exec -it db003 mysql -u root -p
# 비밀번호 입력

CHANGE MASTER TO
    MASTER_HOST='db001',
    MASTER_USER='repl',
    MASTER_PASSWORD='repl',
    MASTER_AUTO_POSITION=1,
    MASTER_SSL=1;
START REPLICA;

SHOW SLAVE STATUS\G
```

## 결론

Docker로 MySQL Master-Slave Replication을 구성하고, 브리지 네트워크의 alias로 IP가 바뀌는 문제를 해결했습니다. 아직 Master에 장애가 나면 직접 Slave를 승격해야 합니다.

## 참고

- [인프런 MySQL Docker 강의](https://www.inflearn.com/course/mysql-docker/dashboard)
- [Docker로 MySQL Replication 구성하기 - kimdubi](https://kimdubi.github.io/cloud/docker_mysql_repl/)
- [MySQL Master-Slave Replication - jane096](https://jane096.github.io/project/mysql-master-slave-replication/)
