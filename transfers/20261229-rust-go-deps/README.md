# 폐쇄망용 Rust · Go 라이브러리 묶음 (Forgejo 반입용)

| 항목 | 내용 |
| --- | --- |
| 전달 ID / Release 태그 | 20261229-rust-go-deps |
| 준비일 (KST) | 2026-12-29 |
| 용도 | 폐쇄망에서 Rust crate와 Go 모듈 사용 |
| 대상 OS / CPU | 소스 패키지이므로 공통. 검증은 Linux x86_64 |
| 권장 툴체인 | Rust 1.101 이상, Go 1.27.3 이상 |
| Rust | crate 5,013종, 버전 9,833개 (crates.io 원본) |
| Go | 모듈 2,902종, 버전 4,827개 (proxy.golang.org 원본) |
| 첨부 파일 | `20261229-rust-go-deps.tar.part000`~`part004`, `20261229-rust-go-deps-parts.sha256`, `20261229-rust-go-deps.sha256` |
| 분할 여부 | 있음 (5개, 합계 약 9.0GiB) |

## 수집 범위

- GitHub `mgcha85` 계정과 소속 조직의 저장소 234개(기본 브랜치)를 스캔해 찾은 `Cargo.toml`, `Cargo.lock`, `go.mod`, `go.sum`
- GitHub에 올라가지 않은 같은 저장소의 로컬 매니페스트 일부
- llm-wiki의 code-catalog, 모듈, 스킬 문서에 나오는 라이브러리와 catalog가 가리키는 로컬 프로젝트
- 분야별로 널리 쓰이는 라이브러리와 개발 도구

프로젝트에 고정된 버전과 각 라이브러리의 최신 안정 버전을 함께 넣었습니다. Rust는 선택 기능(optional feature)과 다른 플랫폼의 의존성까지 포함합니다.

## 구성

`inventory/`의 사본은 이 문서 옆에도 있습니다.

| 경로 | 내용 |
| --- | --- |
| `rust/registry/` | Cargo local-registry 형식. 원본 `.crate`와 `index/` |
| `rust/metadata.json` | Forgejo 업로드용 crate 메타데이터 |
| `rust/git-deps/` | git으로 참조하던 `langextract-rust` 소스 (Apache-2.0) |
| `go/proxy/` | GOPROXY 형식 (`.info`, `.mod`, `.zip`, `list`) |
| `inventory/CATALOG.md` | 직접 선정한 라이브러리 목록 |
| `inventory/rust.tsv`, `inventory/go.tsv` | 전체 버전, 출처, 라이선스, 체크섬 |
| `inventory/vulnerabilities.tsv` | OSV에 등록된 알려진 취약점 |
| `serve_mirror.py` | 묶음을 그대로 제공하는 읽기 전용 HTTP 미러 |
| `upload_to_forgejo.py` | Forgejo 기본 Cargo/Go 레지스트리 업로드 도구 |

`origins` 값: `project`(프로젝트에서 사용), `wiki`(llm-wiki), `standard:<분야>`, `latest-of-used`(사용 중인 라이브러리의 최신판), `transitive`(하위 의존성).

## 사내 사전 요구사항

- Rust와 Go 툴체인. 이 묶음에는 툴체인이 없습니다. 더 낮은 버전에서는 일부 최신 라이브러리를 쓸 수 없습니다.
- 스크립트 실행용 Python 3.9 이상 (표준 라이브러리만 사용)
- C 컴파일러와, 라이브러리에 따라 `protoc`, `cmake`, `pkg-config`, OpenSSL, Oracle Instant Client, ONNX Runtime 등

## 압축 해제

```bash
sha256sum -c 20261229-rust-go-deps-parts.sha256 &&
cat 20261229-rust-go-deps.tar.part* > 20261229-rust-go-deps.tar &&
sha256sum -c 20261229-rust-go-deps.sha256 &&
tar -xf 20261229-rust-go-deps.tar
cd 20261229-rust-go-deps
sha256sum -c --quiet SHA256SUMS
```

## 사용 방법 1: Forgejo에 보관하고 미러로 제공 (권장)

원본 인덱스와 경로를 그대로 쓰므로 제약이 가장 적습니다. 분할 파일을 Forgejo Generic 레지스트리에 보관합니다.

```bash
for f in 20261229-rust-go-deps.tar.part* 20261229-rust-go-deps-parts.sha256 20261229-rust-go-deps.sha256; do
  curl -f --netrc-file ~/.netrc-forgejo -T "$f" \
    "https://forgejo.example.com/api/packages/OWNER/generic/rust-go-deps/20261229/$f"
done
```

서버에서 압축을 풀고 미러를 실행합니다. 인증 기능이 없으므로 내부망에서만 열거나 리버스 프록시 뒤에 두세요.

```bash
python3 serve_mirror.py --bind 0.0.0.0 --port 8080
```

`~/.cargo/config.toml`:

```toml
[source.crates-io]
replace-with = "mirror"

[source.mirror]
registry = "sparse+http://MIRROR:8080/cargo/index/"
```

Go:

```bash
go env -w GOPROXY=http://MIRROR:8080/go GOSUMDB=off GOTOOLCHAIN=local
```

## 사용 방법 2: Forgejo 기본 레지스트리에 업로드

`write:package` 권한이 있는 토큰이 필요합니다. 이미 올라간 버전은 건너뛰므로 중단 후 다시 실행할 수 있습니다.

```bash
read -r -s FORGEJO_TOKEN && export FORGEJO_TOKEN
python3 upload_to_forgejo.py --url https://forgejo.example.com --owner OWNER --only rust
```

`~/.cargo/config.toml`:

```toml
[source.crates-io]
replace-with = "forgejo"

[registries.forgejo]
index = "sparse+https://forgejo.example.com/api/packages/OWNER/cargo/"

[registry]
global-credential-providers = ["cargo:token"]
```

비공개 레지스트리라면 `~/.cargo/credentials.toml`에 추가합니다.

```toml
[registries.forgejo]
token = "Bearer <TOKEN>"
```

**Go는 방법 1을 쓰세요.** Forgejo 17에서 확인한 제한입니다.

- 경로에 대문자가 있는 모듈(`github.com/BurntSushi/toml` 등 291종)은 업로드되지만 `go` 명령으로 받을 때 404가 납니다.
- 의존성 계산에만 필요한 `go.mod` 파일은 올릴 수 없어 일부 모듈의 `go get`이 실패할 수 있습니다.

## 사용 방법 3: 서버 없이 로컬에서 사용

```toml
[source.crates-io]
replace-with = "mirror"

[source.mirror]
local-registry = "/ABS/PATH/20261229-rust-go-deps/rust/registry"
```

```bash
go env -w GOPROXY=file:///ABS/PATH/20261229-rust-go-deps/go/proxy GOSUMDB=off GOTOOLCHAIN=local
```

`langextract-rust`는 `rust/git-deps/`의 tar를 풀고 `path` 의존성으로 바꿔 사용합니다.

## 설치 확인

```bash
cargo new check-rs && cd check-rs && cargo add serde --features derive && cargo build
mkdir check-go && cd check-go && go mod init example.com/check && go get github.com/gin-gonic/gin@latest
```

## 검증 결과

- 환경: Linux x86_64, Cargo 1.101.0, Go 1.27.5, Forgejo 17
- 무결성: 모든 crate를 crates.io 인덱스의 SHA-256과, 모든 Go zip을 sum.golang.org 및 프로젝트 `go.sum`과 대조했습니다.
- 오프라인 Rust: 스캔한 프로젝트 51개와 최신 라이브러리 647개 해석 성공. axum, reqwest, rusqlite 예제 빌드 성공.
- 오프라인 Go: 스캔한 프로젝트 47개의 `go mod download`와 라이브러리 400개의 `go get` 성공. chi, gin, sqlite 예제 빌드 성공.
- Forgejo: crate 9,833개 전부 업로드 후 프로젝트 40개와 라이브러리 647개 해석 성공.
- 미러: Cargo와 Go 모두 내려받기 성공.
- 악성코드 검사는 하지 않았습니다. 반입 전 회사 검사를 받으세요.

## 주의사항

- 묶음에 있는 버전만 쓸 수 있습니다. 여러 Go 라이브러리를 조합할 때 없는 중간 버전이 필요하면 `go get <module>@latest`로 올리세요.
- 기존 프로젝트를 그대로 빌드할 수 있도록 오래된 버전과 yank된 crate 22개도 남겼습니다. 새 프로젝트는 최신 버전을 쓰고 `inventory/vulnerabilities.tsv`를 확인하세요.
- 라이선스 원문은 각 패키지 안에 있습니다. Go의 `license_guess`는 자동 추정값입니다. GPL/AGPL 계열과 라이선스를 확인하지 못한 패키지가 섞여 있으니 사내 검토를 거치세요. BUSL 계열인 SurrealDB는 제외했습니다.
- `ort`, `utoipa-swagger-ui`, `pdfium-render`처럼 빌드나 실행 중에 외부 파일을 받는 라이브러리는 해당 파일을 따로 준비해야 합니다.
- `cargo audit`와 `govulncheck`의 취약점 DB는 들어 있지 않습니다.

## 롤백

추가한 Cargo 설정을 지우고 `go env -u GOPROXY GOSUMDB GOTOOLCHAIN`을 실행합니다. Forgejo에서는 전용 조직을 만들어 올리면 조직 단위로 정리할 수 있습니다.

## 게시 전 체크리스트

- [x] 대상 환경과 버전 확인
- [x] 필요한 의존성, 설정, 라이선스 포함 (라이선스 원문은 각 패키지 내부)
- [x] 토큰, 개인정보, 사내 자료 제외
- [x] 오프라인 설치 또는 파일 열기 검증
- [x] 체크섬 생성
- [x] 전달 목록 갱신
