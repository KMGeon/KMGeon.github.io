---
layout: post
title: "grep, find, awk, sed, xargs 실무 예시로 정리하기"
date: 2025-10-21
category: Infra
tags: ["Linux", "Shell", "grep", "awk", "sed"]
excerpt: "로그 분석과 파일 정리에 자주 쓰는 리눅스 명령어 5가지의 주요 옵션과 조합 예시"
permalink: /linux-text-commands/
---

로그를 보거나 파일을 정리할 때 자주 쓰는 grep, find, awk, sed, xargs를 옵션과 예시 위주로 정리했습니다.

> Linux(GNU) 기준입니다. macOS에서는 `sed`의 일부 옵션이 다르게 동작합니다.

## 1. grep 명령어

### 기본 문법

```bash
grep [옵션] "검색어" 파일명
```

### 주요 옵션

| 옵션 | 의미 | 예시 |
| --- | --- | --- |
| `-i` | 대소문자 무시 | `grep -i "error" file.log` |
| `-E` | 확장 정규식 사용 | `grep -E "[0-9]+ms" file.log` |
| `-n` | 라인 번호 표시 | `grep -n "error" file.log` |
| `-A 5` | 매칭 후 5줄 출력 | `grep -A 5 "error" file.log` |
| `-B 5` | 매칭 전 5줄 출력 | `grep -B 5 "error" file.log` |
| `-C 5` | 전후 5줄 출력 | `grep -C 5 "error" file.log` |
| `--color=auto` | 매칭 텍스트 색상 표시 | `grep --color=auto "error" file.log` |

### 실무 예시

```bash
# ERROR 로그 전후 5줄씩 확인
grep -i "error" -A 5 -B 5 -n --color=auto application.log

# 여러 키워드 동시 검색
grep -iE "error|exception|fatal" application.log

# 특정 시간대만 검색
grep "2025-09-30 14:" application.log
```

---

## 2. find 명령어

### 기본 문법

```bash
find [경로] [옵션] [조건]
```

### 주요 옵션

| 옵션 | 의미 | 예시 |
| --- | --- | --- |
| `-type f` | 파일만 검색 | `find . -type f` |
| `-type d` | 디렉토리만 검색 | `find . -type d` |
| `-name "*.log"` | 이름 패턴 (대소문자 구분) | `find . -name "*.log"` |
| `-iname "*.log"` | 이름 패턴 (대소문자 무시) | `find . -iname "*.LOG"` |
| `-mtime -7` | 7일 이내 수정 | `find . -mtime -7` |
| `-mtime +30` | 수정한 지 30일 초과 | `find . -mtime +30` |
| `-size +10M` | 10MB 초과 | `find . -size +10M` |
| `-maxdepth 2` | 깊이 제한 | `find . -maxdepth 2` |

### 실무 예시

```bash
# 특정 파일 찾아서 grep
find . -name "*.log" -exec grep "error" {} +

# 오래된 로그 파일 삭제 (먼저 -delete를 빼고 목록을 확인)
find ./logs -name "*.log" -mtime +30 -delete

# 큰 파일 찾기
find . -type f -size +100M

# 특정 폴더 제외
find . -name "*.js" -not -path "*/node_modules/*"
```

---

## 3. awk 명령어

### 기본 개념

- **목적**: 컬럼 기반 데이터 처리 (추출, 계산, 집계)
- **특징**: 공백/탭으로 자동 컬럼 분리

### 기본 문법

```bash
awk '패턴 { 액션 }' 파일명
```

### 내장 변수

| 변수 | 의미 | 예시 |
| --- | --- | --- |
| `$0` | 전체 라인 | `awk '{print $0}'` |
| `$1, $2, $3` | 1, 2, 3번째 컬럼 | `awk '{print $1, $3}'` |
| `$NF` | 마지막 컬럼 | `awk '{print $NF}'` |
| `NR` | 현재 라인 번호 | `awk '{print NR, $0}'` |
| `NF` | 현재 라인의 컬럼 개수 | `awk '{print NF}'` |

### 실무 예시

```bash
# 특정 컬럼만 추출
awk '{print $1, $3, $7}' access.log

# 조건 필터링
awk '$3 == "ERROR"' application.log

# 3번째 컬럼이 ERROR이고 7번째 컬럼이 500
awk '$3 == "ERROR" && $7 == 500' access.log

# 합계 계산
awk '{sum += $5} END {print "Total:", sum}' data.txt

# 평균 계산
awk '{sum += $5; count++} END {print "Average:", sum/count}' data.txt

# 그룹별 카운트
awk '{count[$3]++} END {for (k in count) print k, count[k]}' log.txt

# CSV 처리 (값 안에 쉼표가 없을 때)
awk -F',' '{print $2, $4}' users.csv
```

---

## 4. sed 명령어

### 기본 개념

- **목적**: 텍스트 편집 (치환, 삭제, 추가)
- **특징**: 결과를 화면에 출력하고 원본은 그대로 둠 (`-i`를 쓰면 원본 수정)

### 기본 문법

```bash
sed 's/찾을내용/바꿀내용/플래그' 파일명
```

### 주요 명령어

| 명령 | 의미 | 예시 |
| --- | --- | --- |
| `s` | substitute (치환) | `sed 's/ERROR/CRITICAL/g'` |
| `d` | delete (삭제) | `sed '/DEBUG/d'` |
| `p` | print (출력) | `sed -n '/ERROR/p'` |
| `i` | insert (앞에 추가) | `sed '/ERROR/i\=== 경고 ==='` |
| `a` | append (뒤에 추가) | `sed '/ERROR/a\=== 확인 ==='` |

`-i` 옵션은 Linux에서 `sed -i 's/a/b/' file`, macOS에서 `sed -i '' 's/a/b/' file`로 씁니다. 백업 확장자를 붙인 `sed -i.bak`은 둘 다 됩니다.

### 플래그

| 플래그 | 의미 | 예시 |
| --- | --- | --- |
| `g` | 모든 매칭 변경 | `sed 's/error/ERROR/g'` |
| `I` | 대소문자 무시 | `sed 's/error/ERROR/I'` |
| `2` | n번째만 변경 | `sed 's/error/ERROR/2'` |
| `p` | 변경된 라인만 출력 | `sed -n 's/error/ERROR/p'` |

### 실무 예시

```bash
# 문자열 치환
sed 's/ERROR/CRITICAL/g' application.log

# 라인 삭제
sed '/DEBUG/d' application.log

# IP 마스킹
sed 's/[0-9]\{1,3\}\.[0-9]\{1,3\}\.[0-9]\{1,3\}\.[0-9]\{1,3\}/XXX.XXX.XXX.XXX/g' access.log

# 파일 직접 수정 (.bak 백업 생성)
sed -i.bak 's/localhost/192.168.1.100/g' config.properties

# 여러 명령 조합
sed -e 's/ERROR/CRITICAL/g' -e 's/WARN/WARNING/g' file.log
```

---

## 5. xargs 명령어

### 기본 개념

- **목적**: stdin을 명령어의 인자로 변환
- **특징**: 여러 개를 묶어서 효율적으로 처리

### 기본 문법

```bash
명령어1 | xargs 명령어2
```

### 주요 옵션

| 옵션 | 의미 | 예시 |
| --- | --- | --- |
| `-n 2` | 한 번에 2개씩 처리 | `xargs -n 2 echo` |
| `-I {}` | 플레이스홀더 사용 | `xargs -I {} cp {} {}.bak` |
| `-p` | 실행 전 확인 | `xargs -p rm` |
| `-t` | 실행 명령어 출력 | `xargs -t grep "error"` |
| `-0` | null 문자로 구분 (공백 있는 파일명) | `xargs -0 rm` |
| `-P 4` | 병렬 실행 (4개 동시) | `xargs -P 4 gzip` |

### 실무 예시

파일명에 공백이 있으면 `find | xargs`는 이름을 잘라 버립니다. `-print0`과 `-0`을 짝으로 쓰면 안전합니다.

```bash
# 파일 검색 후 grep
find . -name "*.log" -print0 | xargs -0 grep "error"

# 파일 삭제
find . -name "*.tmp" -print0 | xargs -0 rm

# 파일 백업
find . -name "*.conf" -print0 | xargs -0 -I {} cp {} {}.bak

# 병렬 압축 (한 번에 1개씩, 4개 동시)
find . -name "*.log" -print0 | xargs -0 -n 1 -P 4 gzip

# 프로세스 종료: 먼저 pgrep으로 대상을 확인
pgrep -fl my-app.jar
pkill -f my-app.jar
```

`ps -ef | grep java | awk '{print $2}' | xargs kill`도 많이 쓰지만, `grep` 자신의 PID까지 넘어가고 서버의 모든 java 프로세스가 대상이 됩니다.

---

## 6. 명령어 조합 패턴

### sed vs awk 선택 가이드

| 작업 | 선택 | 이유 |
| --- | --- | --- |
| 문자열 치환 | **sed** | 간단하고 빠름 |
| 컬럼 추출 | **awk** | 컬럼 자동 분리 |
| 숫자 계산 | **awk** | 계산 기능 내장 |
| 데이터 집계 | **awk** | 배열/반복문 지원 |
| 정규식 치환 | **sed** | 치환 전문 |
| 복잡한 조건 | **awk** | 프로그래밍 가능 |

### 실무 파이프라인 예시

```bash
# 패턴 1: find + xargs + grep
find . -name "*.log" -print0 | xargs -0 grep -i "error" -A 5 -B 5

# 패턴 2: grep + awk (필터링 + 추출)
grep "ERROR" application.log | awk '{print $1, $2, $4}'

# 패턴 3: ps + grep + awk (PID 확인. [m]은 grep 자신을 결과에서 빼는 방법)
ps -ef | grep "[m]y-app.jar" | awk '{print $2}'

# 패턴 4: find + sed (파일 내용 일괄 수정)
find . -name "*.properties" -print0 | xargs -0 sed -i 's/port=8080/port=9090/g'

# 패턴 5: awk + sed (데이터 추출 + 포맷 변경)
awk '$3 == "ERROR" {print $1, $4}' log.txt | sed 's/-/\//g'
```

### 여러 파일을 처리할 때

| 방법 | 파일이 100개일 때 명령 실행 횟수 |
| --- | --- |
| `find -exec 명령 {} \;` | 100번 |
| `find -exec 명령 {} +` | 한 번에 묶어서 1번 (너무 길면 나눠 실행) |
| `find -print0` + `xargs -0` | 한 번에 묶어서 1번 (너무 길면 나눠 실행) |

명령을 새로 띄우는 횟수가 줄어드는 만큼 `{} +`나 `xargs`가 빠릅니다.

---

## 무엇을 쓸까

```text
질문: 무엇을 하고 싶은가?

├─ 텍스트 찾기 → grep
├─ 파일 찾기 → find
├─ 문자열 바꾸기 → sed
├─ 컬럼 추출/계산 → awk
└─ 여러 개 처리 → xargs
```
