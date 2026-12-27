# 폐쇄망용 파일 준비

개인 PC의 Linux 터미널에서 저장소 루트를 기준으로 실행합니다. 아래 명령은 같은 셸에서 이어서 실행하는 것을 전제로 합니다.

## 1. 대상 환경 확인

사내에서 반출이 허용된 범위의 일반적인 환경 정보만 사용합니다.

- OS 및 배포판 버전
- CPU 아키텍처: `uname -m` (예: `x86_64`, `aarch64`)
- Linux의 경우 glibc 버전: `ldd --version`
- Python, Node.js, Go, Rust 등 런타임 버전
- 컨테이너 런타임: Podman 또는 Docker
- GPU 사용 시 드라이버, CUDA, GPU 아키텍처

개인 PC와 대상 환경이 다르면 대상 환경과 같은 컨테이너에서 의존성을 내려받고 검증하는 것이 가장 안전합니다.

## 2. 전달 항목 만들기

```bash
export ID="20261227-requests"
export BUNDLE="$PWD/work/$ID"
mkdir -p "transfers/$ID" "$BUNDLE/payload" "$BUNDLE/licenses"
cp templates/transfer/README.md "transfers/$ID/README.md"
```

`ID`는 영문 소문자, 숫자, 하이픈으로 작성합니다. 같은 날 같은 항목을 다시 준비하면 `-r2`처럼 구분합니다. 이미 존재하는 폴더는 덮어쓰지 않습니다.

## 3. 유형별 준비

### Python

대상 환경과 같은 Python 버전·OS의 가상환경에서 실행합니다. `requirements.txt`에는 필요한 패키지와 정확한 버전을 적습니다.

```bash
mkdir -p "$BUNDLE/payload/wheels"
printf 'requests==2.32.3\n' > "transfers/$ID/requirements.txt"

python3 -m venv "$PWD/work/$ID-venv"
PY="$PWD/work/$ID-venv/bin/python"
"$PY" -m pip install -r "transfers/$ID/requirements.txt"
"$PY" -m pip freeze > "transfers/$ID/requirements.lock"
"$PY" -m pip download --only-binary=:all: \
  -d "$BUNDLE/payload/wheels" -r "transfers/$ID/requirements.lock"
cp "transfers/$ID/requirements.txt" "transfers/$ID/requirements.lock" "$BUNDLE/payload/"
```

휠이 없어 다운로드가 실패하면 대상 환경과 같은 환경에서 소스를 빌드해 휠을 만들거나, 빌드에 필요한 도구와 빌드 의존성까지 함께 준비합니다.

다른 Linux 대상용 휠을 받아야 할 때는 다음처럼 플랫폼을 지정할 수 있습니다. 가능하면 대상과 동일한 환경에서 의존성을 해석하세요. pip의 환경 마커 평가는 현재 실행 환경의 영향을 받을 수 있습니다.

```bash
python3 -m pip download --only-binary=:all: \
  --platform manylinux_2_28_x86_64 \
  --platform manylinux2014_x86_64 \
  --platform manylinux_2_17_x86_64 \
  --implementation cp --python-version 3.12 --abi cp312 \
  -d "$BUNDLE/payload/wheels" -r "transfers/$ID/requirements.lock"
```

대상 glibc보다 높은 glibc를 요구하는 휠은 사용하지 않습니다. 대상에 Python이나 pip가 없다면 해당 런타임의 오프라인 설치 파일도 함께 준비합니다. 개인 PC의 가상환경 폴더 자체는 절대 경로에 의존하므로 옮기지 않습니다.

GPU 런타임은 드라이버, CUDA, 추가 커널 캐시 등 실행에 필요한 전체 구성을 확인합니다.

### Node.js

대상과 같은 OS·CPU·Node.js 버전에서 프로젝트 복사본을 사용합니다. `package.json`과 `package-lock.json`이 있어야 합니다.

```bash
# 프로젝트 복사본 디렉터리에서 실행
mkdir -p "$BUNDLE/payload/node"
npm ci --cache "$BUNDLE/payload/node/npm-cache" --ignore-scripts
cp package.json package-lock.json "$BUNDLE/payload/node/"
# 애플리케이션 소스도 payload/node/에 복사
```

네이티브 모듈이나 설치 스크립트가 필요한 패키지는 내용을 검토한 뒤 대상 환경과 같은 환경에서 별도로 검증합니다. 캐시나 `node_modules`에 인증 정보가 없는지 확인하고, `.npmrc`의 토큰은 포함하지 않습니다.

### 컨테이너 이미지

```bash
mkdir -p "$BUNDLE/payload/images"
podman pull --platform linux/amd64 docker.io/library/python:3.12-slim
podman save --format docker-archive \
  -o "$BUNDLE/payload/images/python-3.12-slim.tar" \
  docker.io/library/python:3.12-slim
podman image inspect --format '{{.Id}} {{.Digest}}' docker.io/library/python:3.12-slim
```

이미지 ID와 digest를 전달 문서에 기록합니다. 이미지 레이어와 환경 변수에 비밀정보가 없는지 확인합니다. 실행에 필요한 다른 이미지도 모두 포함합니다.

### Go와 Rust

```bash
# Go 프로젝트 복사본에서 실행. 대상 OS/CPU에 맞춘다.
go mod vendor
# 소스, go.mod, go.sum, vendor/를 payload에 복사
# 사내 빌드: GOPROXY=off GOSUMDB=off GOTOOLCHAIN=local go build -mod=vendor ./...

# Rust 프로젝트 복사본에서 실행
cargo vendor --locked vendor > vendor-config.toml
mkdir -p .cargo
# 기존 .cargo/config.toml이 있으면 덮어쓰지 말고 내용을 병합한다.
cat vendor-config.toml
```

Rust는 출력된 `[source.crates-io]` 및 `[source.vendored-sources]` 설정을 `.cargo/config.toml`에 반영하고 소스와 `vendor/`를 함께 전달합니다. 사내에서는 `cargo build --offline --locked`로 빌드합니다. 대상에 컴파일러와 시스템 라이브러리가 있어야 합니다.

### 일반 파일과 자체 모듈

```bash
cp /path/to/file "$BUNDLE/payload/"
```

문서, 폰트, 모델, 단일 실행 파일 등도 같은 방식으로 넣습니다. 모델은 가중치뿐 아니라 설정 파일과 토크나이저를 포함합니다. OS 패키지는 대상 배포판에 맞는 패키지와 모든 하위 의존성을 준비합니다.

Git 이력이 필요한 자체 모듈은 별도 소스 저장소에서 `git bundle create <파일> --all`로 묶을 수 있습니다. 전체 이력에 비밀정보가 없는지 먼저 확인합니다. 사내에서는 `git clone <파일> <대상 폴더>`로 복원합니다.

## 4. 오프라인 검증

네트워크를 끈 환경 또는 네트워크가 없는 컨테이너에서 새 환경에 설치합니다. Python 예시는 다음과 같습니다.

```bash
python3 -m venv "$PWD/work/$ID-verify"
"$PWD/work/$ID-verify/bin/python" -m pip --isolated install \
  --no-index --find-links "$BUNDLE/payload/wheels" \
  -r "$BUNDLE/payload/requirements.lock"
"$PWD/work/$ID-verify/bin/python" -m pip check
```

실행 중 외부 CDN, 폰트, 모델, 텔레메트리, 업데이트 서버에 접근하는지도 확인합니다. 검증 결과와 검증 환경을 전달 문서에 기록합니다.

## 5. 문서와 라이선스 포함

1. `transfers/$ID/README.md`를 작성합니다.
2. 각 소프트웨어의 출처 URL, 버전, 라이선스를 기록하고 필요한 라이선스 고지를 `licenses/`에 넣습니다.
3. 숨김 파일을 포함해 비밀정보와 불필요한 파일을 제거합니다.
4. 가능한 경우 악성코드 검사와 의존성 취약점 검사를 수행합니다.
5. 완성된 설명을 묶음에 복사합니다.

```bash
cp "transfers/$ID/README.md" "$BUNDLE/README.md"
```

다음 단계는 [게시 및 사내 반입](03-transfer.md)입니다.
