---
layout: post
title: "asdf로 Java, Node.js 버전 한 번에 관리하기"
date: 2026-01-03
category: Etc
tags: ["asdf", "Java", "Node.js", "개발 환경", "버전 관리"]
excerpt: "asdf 설치부터 .tool-versions, Node.js·Java 버전 관리, CI 연동까지. v0.16 이후 바뀐 명령어 기준으로 정리"
permalink: /asdf-version-manager/
---

asdf는 여러 언어와 도구의 버전을 명령어 하나로 관리하는 도구입니다. nvm, pyenv, rbenv, SDKMAN을 따로 쓰는 대신 `.tool-versions` 파일 하나에 프로젝트의 버전을 적어 둡니다.

> 이 글은 asdf v0.20.3에서 확인한 내용입니다. 2025년 1월에 나온 v0.16.0부터 Bash에서 Go로 다시 만들어지면서 설치 방법과 명령어가 바뀌었습니다. 예전 글의 `asdf global`, `asdf local`은 더 이상 동작하지 않습니다.

---

## asdf를 쓰는 이유

Node.js는 nvm, Python은 pyenv, Ruby는 rbenv, Java는 SDKMAN. 언어가 늘어날 때마다 설치할 도구와 외울 명령어도 늘어납니다. asdf는 언어별 지원을 플러그인으로 분리해서 어떤 도구든 같은 명령어로 다룹니다.

| 기능 | nvm | SDKMAN | rbenv | pyenv | **asdf** |
| --- | --- | --- | --- | --- | --- |
| Node.js | ✅ | ❌ | ❌ | ❌ | ✅ |
| Python | ❌ | ❌ | ❌ | ✅ | ✅ |
| Ruby | ❌ | ❌ | ✅ | ❌ | ✅ |
| Java | ❌ | ✅ | ❌ | ❌ | ✅ |
| Go/Rust/Terraform | ❌ | ❌ | ❌ | ❌ | ✅ |
| 여러 언어를 한 파일에 기록 | ❌ | ❌ | ❌ | ❌ | ✅ |

---

## 설치하기

### 1. asdf 설치

macOS는 Homebrew가 가장 간단합니다.

```bash
brew install asdf
```

Linux는 미리 빌드된 실행 파일을 내려받아 PATH에 있는 폴더에 넣습니다. ARM 서버라면 `amd64`를 `arm64`로 바꿉니다.

```bash
# 플러그인을 받을 때 git이 필요하다
sudo apt install git curl

curl -fsSL https://github.com/asdf-vm/asdf/releases/download/v0.20.3/asdf-v0.20.3-linux-amd64.tar.gz \
  | sudo tar -xz -C /usr/local/bin

asdf version
```

예전처럼 저장소를 `~/.asdf`에 git clone하고 `asdf.sh`를 불러오는 방식은 쓰지 않습니다.

### 2. 쉘 설정

shims 폴더를 PATH 앞에 추가합니다.

**Zsh** (`~/.zshrc`)

```bash
export PATH="${ASDF_DATA_DIR:-$HOME/.asdf}/shims:$PATH"
```

**Bash** (`~/.bashrc`, macOS는 `~/.bash_profile`)

```bash
export PATH="${ASDF_DATA_DIR:-$HOME/.asdf}/shims:$PATH"
. <(asdf completion bash) # 자동완성 (선택)
```

**Fish** (`~/.config/fish/config.fish`)

```bash
if test -z $ASDF_DATA_DIR
    set _asdf_shims "$HOME/.asdf/shims"
else
    set _asdf_shims "$ASDF_DATA_DIR/shims"
end

if not contains $_asdf_shims $PATH
    set -gx --prepend PATH $_asdf_shims
end
set --erase _asdf_shims
```

Zsh 자동완성은 파일로 만들어 둡니다.

```bash
mkdir -p "${ASDF_DATA_DIR:-$HOME/.asdf}/completions"
asdf completion zsh > "${ASDF_DATA_DIR:-$HOME/.asdf}/completions/_asdf"
```

```bash
# ~/.zshrc
fpath=(${ASDF_DATA_DIR:-$HOME/.asdf}/completions $fpath)
autoload -Uz compinit && compinit
```

터미널을 다시 열거나 `exec $SHELL`을 실행하면 적용됩니다.

---

## 동작 원리

`~/.asdf/shims/`에는 `node`, `java` 같은 이름의 작은 실행 파일(shim)이 들어 있습니다. `node`를 실행하면 shim이 먼저 받아서 `.tool-versions`를 찾고, 거기에 적힌 버전의 진짜 `node`를 실행합니다.

```mermaid
flowchart LR
    A["node 실행"] --> B["shims/node"]
    B --> C{"버전 찾기"}
    C -->|"1순위"| D["환경 변수"]
    C -->|"2순위"| E["현재 폴더의 .tool-versions"]
    C -->|"3순위"| F["상위 폴더, 홈 폴더의 .tool-versions"]
    D --> G["installs/nodejs/버전/bin/node"]
    E --> G
    F --> G
```

### .tool-versions 파일

```text
# 도구명 버전
nodejs 20.20.2
java temurin-21.0.5+11.0.LTS

# 여러 버전을 적으면 앞에서부터 사용
python 3.12.0 3.11.0 system
```

### 버전 지정하기

```bash
# 현재 폴더의 .tool-versions에 기록
asdf set nodejs 20.20.2

# 홈 폴더에 기록 (기본값)
asdf set -u nodejs 20.20.2

# 상위 폴더에서 이미 있는 .tool-versions를 찾아 수정
asdf set -p nodejs 20.20.2

# 지금 터미널에서만
export ASDF_NODEJS_VERSION=20.20.2
```

`latest:20`처럼 적으면 실제 버전으로 바꿔서 기록합니다.

```text
$ asdf set nodejs latest:20
$ cat .tool-versions
nodejs 20.20.2
```

### v0.15 이하에서 쓰던 명령어

| 예전 | 지금 |
| --- | --- |
| `asdf global <이름> <버전>` | `asdf set -u <이름> <버전>` |
| `asdf local <이름> <버전>` | `asdf set <이름> <버전>` |
| `asdf shell <이름> <버전>` | `export ASDF_<이름>_VERSION=<버전>` |
| `asdf update` | 설치할 때 쓴 방법으로 갱신 (`brew upgrade asdf` 등) |

v0.20.3에서 `asdf global`을 실행하면 `invalid command provided: global`이 나옵니다.

---

## Node.js 관리하기

```bash
asdf plugin add nodejs https://github.com/asdf-vm/asdf-nodejs.git

asdf install nodejs latest:20   # 20.x 중 최신
asdf install nodejs 22.13.1     # 특정 버전

asdf set nodejs latest:20
node -v
```

### .nvmrc 그대로 쓰기

`~/.asdfrc`에 아래 설정을 추가하면 `.nvmrc`, `.node-version`도 읽습니다.

```text
legacy_version_file = yes
```

`.nvmrc`에 `lts/*`처럼 정확하지 않은 버전이 적혀 있다면 어떻게 해석할지도 정해 줍니다.

```bash
export ASDF_NODEJS_LEGACY_FILE_DYNAMIC_STRATEGY=latest_installed
```

### 전역 패키지

`~/.default-npm-packages`에 적어 두면 새 Node.js를 설치할 때마다 함께 설치됩니다.

```text
typescript
npm-check-updates
```

Corepack으로 pnpm이나 yarn을 켰다면 shim을 다시 만들어야 명령어를 찾습니다.

```bash
corepack enable
corepack prepare pnpm@latest --activate
asdf reshim nodejs
```

---

## Java 관리하기

```bash
asdf plugin add java https://github.com/halcyon/asdf-java.git

# 설치할 수 있는 버전 보기
asdf list all java | grep temurin-21

# 배포판-메이저버전으로 최신 패치 설치
asdf install java latest:temurin-17
asdf install java latest:corretto-21

asdf set java latest:temurin-17
```

버전 이름은 `{배포판}-{버전}` 형식입니다.

| 배포판 | 접두사 | 참고 |
| --- | --- | --- |
| Eclipse Temurin | `temurin-` | 가장 무난한 선택 |
| Amazon Corretto | `corretto-` | AWS에서 운영할 때 |
| Azul Zulu | `zulu-` | Apple Silicon용 Java 8 제공 |
| GraalVM Community | `graalvm-community-` | 네이티브 이미지 |
| Oracle JDK | `oracle-` | 라이선스 확인 필요 |

### JAVA_HOME 맞추기

Maven, Gradle처럼 `JAVA_HOME`을 보는 도구를 위해 플러그인이 주는 스크립트를 쉘 설정에 추가합니다. 폴더를 옮길 때마다 `JAVA_HOME`이 바뀝니다.

```bash
# ~/.zshrc
. ~/.asdf/plugins/java/set-java-home.zsh

# ~/.bashrc
. ~/.asdf/plugins/java/set-java-home.bash
```

macOS의 `/usr/libexec/java_home`에서도 보이게 하려면 `~/.asdfrc`에 `java_macos_integration_enable = yes`를 추가합니다.

---

## 팀에서 쓰기

`.tool-versions`를 Git에 커밋하면 새로 합류한 사람은 플러그인을 추가하고 `asdf install`만 실행하면 됩니다.

```bash
asdf plugin add nodejs
asdf plugin add java
asdf install # .tool-versions에 적힌 버전을 모두 설치
```

### GitHub Actions

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: asdf-vm/actions/install@v4
      - run: npm test
```

여러 버전에서 테스트할 때는 `tool_versions`로 덮어씁니다.

{% raw %}
```yaml
strategy:
  matrix:
    node: ['20.20.2', '22.13.1']
steps:
  - uses: actions/checkout@v4
  - uses: asdf-vm/actions/install@v4
    with:
      tool_versions: nodejs ${{ matrix.node }}
```
{% endraw %}

### GitLab CI

```yaml
test:
  image: debian:12
  before_script:
    - apt-get update && apt-get install -y git curl ca-certificates xz-utils
    - curl -fsSL https://github.com/asdf-vm/asdf/releases/download/v0.20.3/asdf-v0.20.3-linux-amd64.tar.gz | tar -xz -C /usr/local/bin
    - export PATH="$HOME/.asdf/shims:$PATH"
    - asdf plugin add nodejs
    - asdf install
  script:
    - npm test
```

---

## 자주 쓰는 명령어

```bash
# 플러그인
asdf plugin add <이름>
asdf plugin list
asdf plugin list all            # 추가할 수 있는 플러그인
asdf plugin update --all        # 플러그인 갱신 (asdf 자체는 갱신하지 않음)
asdf plugin remove <이름>       # 설치한 버전도 함께 삭제

# 버전
asdf list <이름>                # 설치된 버전
asdf list all <이름>            # 설치할 수 있는 버전
asdf install <이름> <버전>
asdf uninstall <이름> <버전>

# 확인
asdf current                    # 지금 쓰는 버전과 그 버전을 정한 파일
asdf which <명령어>             # 실제 실행 파일 경로
asdf where <이름>               # 설치 폴더
```

---

## 문제가 생겼을 때

| 증상 | 확인할 것 |
| --- | --- |
| `command not found` | `echo $PATH`에 `.asdf/shims`가 있는지 확인하고 `asdf reshim` 실행 |
| 버전이 바뀌지 않음 | `asdf current <이름>`으로 어떤 파일이 버전을 정했는지 확인 |
| 새 버전이 목록에 없음 | `asdf plugin update <이름>` |
| v0.15에서 올린 뒤 오류 | 쉘 설정에서 `asdf.sh`를 부르는 줄을 지우고 `asdf reshim` 실행 |
| 권한 오류 | `sudo asdf`로 설치한 적이 있는지 확인. asdf는 sudo 없이 사용 |

---

## 정리

- `.tool-versions`에는 `latest`보다 정확한 버전을 적고 Git에 커밋합니다.
- 예전 글에서 `asdf global`, `asdf local`이 나오면 `asdf set`으로 바꿔 읽습니다.
- CI에서는 asdf 버전도 고정합니다.

## 참고

- [asdf 시작하기](https://asdf-vm.com/guide/getting-started.html)
- [asdf v0.16.0 업그레이드 안내](https://asdf-vm.com/guide/upgrading-to-v0-16)
- [asdf-nodejs](https://github.com/asdf-vm/asdf-nodejs), [asdf-java](https://github.com/halcyon/asdf-java)
