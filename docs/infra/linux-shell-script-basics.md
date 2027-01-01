---
layout: post
title: "리눅스 기본 명령어와 쉘 스크립트 정리"
date: 2025-07-01
category: Infra
tags: ["Linux", "Shell", "Bash", "쉘 스크립트"]
excerpt: "파일 시스템 구조, 사용자·프로세스·권한 관리, grep·find 기본, 배열과 인자를 쓰는 쉘 스크립트 예제 정리"
permalink: /linux-shell-script-basics/
---

## 1. 파일 시스템

- /bin : 기본 명령어들이 저장되어 있는 디렉토리
- /etc : 설정 파일(passwd, hosts, 서비스 설정 등)이 저장되는 디렉토리
- /lib : 공유 라이브러리(shared library) 저장 디렉토리
- /opt : 외부 애플리케이션 설치 디렉토리
- /proc : 프로세스와 커널 정보를 보여주는 가상 디렉토리
- /sbin : 시스템 관리용 명령어 디렉토리
- /tmp : 임시 파일 저장 디렉토리 (재부팅하면 지워질 수 있음)
- /usr : 여러 사용자가 함께 쓰는 프로그램과 라이브러리 디렉토리
- /var : 로그 파일, ftp, 스풀, 메일 등 가변 데이터 저장 디렉토리
- /lost+found : 파일 시스템 복구 시 발견된 연결이 끊긴 파일 저장 디렉토리

## 2. 명령어 사용 팁

- !문자열 : history에서 그 문자열로 시작하는 가장 최근 명령어를 실행 (`!!`는 바로 직전 명령어)
- vmstat : 컴퓨터 성능 확인 명령어
- Alt + b/f : 단어 단위로 커서 이동
- Alt + l/u/c : 커서 뒤 단어를 소문자/대문자/첫 글자만 대문자로 변환

## 3. 사용자 관리

사용자 추가:

- adduser : Debian/Ubuntu에서 홈 디렉토리와 비밀번호까지 물어보며 만들어 줌
- useradd : 기본 명령어. 홈 디렉토리가 필요하면 `useradd -m`

CentOS/RHEL 계열에서는 adduser가 useradd와 같은 명령어이다.

## 4. 프로세스 관리

- PID : 프로세스 ID
- PPID : 부모 프로세스 ID
- 부모 프로세스가 먼저 종료되면 자식은 고아 프로세스가 되고, init(PID 1) 같은 프로세스가 새 부모가 된다. 자식이 자동으로 함께 종료되지는 않는다.

## 5. 파일 관리

파일 생성 및 수정:

```bash
# 빈 파일 생성
touch newfile.txt
# 파일 생성 및 내용 쓰기
echo "Hello" > file.txt
# 파일에 내용 추가
echo "World" >> file.txt
```

파일 복사:

```bash
cp source.txt destination/
```

파일 찾기:

```bash
find . -name "filename.txt"
```

## 6. 시스템 정보 확인

디스크 사용량:

```bash
# 파일 시스템의 디스크 사용량
df -h
# 특정 디렉토리의 사용량
du -sh /path/to/directory
```

메모리 사용량:

```bash
# 메가바이트 단위로 메모리 사용량 표시
free -m
```

## 7. 파일 권한

권한 변경:

```bash
chmod 755 script.sh
```

권한은 3자리 숫자로 표현:

- 4: 읽기(r)
- 2: 쓰기(w)
- 1: 실행(x)

예: 755는 rwxr-xr-x를 의미 (소유자는 모두 가능, 그룹과 나머지는 읽기·실행만)

## 8. 링크 생성

```bash
# 심볼릭 링크 생성
ln -s target link_name
```

## 9. grep 명령어

텍스트 검색을 위한 도구:

```bash
# 기본 검색
grep "pattern" file.txt

# 대소문자 구분 없이 검색
grep -i "CASE insensitive" file.txt

# 행 번호와 함께 출력
grep -n "show line numbers" file.txt

# 전체 행이 정확하게 일치하면 출력
grep -x "exact line" file.txt

# 주변 행도 함께 출력 (전 2줄, 후 2줄, 전후 2줄)
grep -B 2 "pattern" file.txt
grep -A 2 "pattern" file.txt
grep -C 2 "pattern" file.txt

# 디렉토리 내 모든 파일 검색
grep -r "recursive search" directory/

# 문자 클래스 사용
grep "t[wa]o" file.txt  # two 또는 tao 검색
```

## 10. 명령어 연속 실행

```bash
# 세미콜론으로 구분하여 여러 명령어 실행
command_1; command_2; command_3

# 앞 명령어가 성공했을 때만 다음 명령어 실행
command_1 && command_2

# 예시
ls -l; cd /; pwd
```

## 11. 도움말

```bash
man 명령어
info 명령어
명령어 -h
명령어 --help
```

## 12. find 명령어

파일이나 디렉토리 검색:

```bash
find [옵션] [경로] [표현식]

# 주요 옵션
-H  # 심볼릭 링크를 따라가지 않고, 명령행에 적은 경로만 예외
-L  # 심볼릭 링크에 연결된 파일 정보 사용
-P  # 심볼릭 링크를 따라가지 않고 링크 자체 정보 사용 (기본값)
-Olevel   # 쿼리 최적화 활성화 (level: 0-3)
```

## 13. 쉘 스크립트 예제

파일 합치기:

```bash
#!/bin/bash

if [ $# -lt 2 ]; then
    echo "Input 2 files, Please.."
    echo "usage) ./script.sh <file1> <file2>"
    exit 1
fi

DATE=$(date +%Y%m%d)
FN=${DATE}.log

cat "$1" > "$FN"
cat "$2" >> "$FN"
```

구구단 출력:

```bash
#!/bin/bash
for i in {2..9}
do
    for j in {1..9}
    do
        result=$((i * j))
        echo "$i * $j = $result"
    done
    echo "======================="
done
```

배열 사용:

```bash
#!/bin/bash

arr=("aaa" "bbb" "ccc" 123)

echo "arr=$arr"          # 첫 번째 요소만 출력
echo "arr=${arr[1]}"     # 두 번째 요소 출력
echo ${arr[1]}           # 두 번째 요소 출력

len=${#arr[@]}           # 배열 길이
arr[$len]="44444"        # 배열에 요소 추가

arr[6]=66                # 인덱스 지정해서 요소 추가
arr[8]=88
arr[8]=888               # 기존 요소 덮어쓰기

echo "#### ${#arr} : ${#arr[@]}"  # 첫 번째 요소의 글자 수 : 배열의 요소 개수

echo "${arr[@]}"         # 모든 요소 출력

echo "-----------------"
for a in "${arr[@]}"     # 배열 순회
do
    echo "$a"
done
```

스크립트 인자:

```bash
#!/bin/bash

h1=$0                  # 스크립트 이름
h2=$@                  # 모든 인자
h3=$#                  # 인자 개수

echo "h1 : $h1"
echo "h2: $h2"
echo "h3: $h3"

say_hello(){
 # 함수 안에서 $1, $2, $@, $#는 함수의 인자, $0은 그대로 스크립트 이름
 echo "Hello $1 by $2!! ($#)"
}

say_hello "Jade" "Jeon"
```

IFS(Internal Field Separator) 사용:

```bash
#!/bin/bash

echo "IFS=${IFS}."

PRE_IFS=$IFS
IFS="
"                      # 개행으로 IFS 설정

SUM=0
echo "+++++++++++++++++++++++++++++++++++++++++++++++"
for i in $(ls -al /bin | tail -n +2); do   # 첫 줄 "total ..." 제외
    S=$(echo "$i" | awk '{print $5}')
    F=$(echo "$i" | awk '{print $9}')

    if [ "$F" == "." ] || [ "$F" == ".." ]; then
        continue
    fi

    SUM=$((SUM + S))
    echo "filename=$F  SUM=$SUM"
done

IFS=$PRE_IFS           # IFS 복원
```

조건문 비교 연산자:

- 문자열 비교: = 또는 == (같음), != (다름), -z (빈 문자열)
- 숫자 비교: -eq (같음), -ne (다름), -lt (작음), -le (작거나 같음), -gt (큼), -ge (크거나 같음)
- 파일 검사: -f (일반 파일 존재), -d (디렉토리 존재), -r (읽기 권한), -w (쓰기 권한), -x (실행 권한)
