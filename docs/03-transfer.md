# 게시 및 사내 반입

## 1. 개인 PC에서 묶음 만들기

[폐쇄망용 파일 준비](02-prepare.md)를 마친 뒤 실행합니다. 새 터미널이라면 `ID`와 `BUNDLE`을 다시 설정합니다.

```bash
cd /mnt/data/projects/LGES
export ID="20261227-requests"
export BUNDLE="$PWD/work/$ID"
export REPO="mgcha85/airgap-transfer"

(
  cd "$BUNDLE" &&
  find . -type f ! -path './SHA256SUMS' -print0 |
    LC_ALL=C sort -z |
    xargs -0 -r sha256sum > SHA256SUMS
)

mkdir -p work/out
tar -czf "work/out/$ID.tar.gz" -C work "$ID"
(
  cd work/out &&
  sha256sum "$ID.tar.gz" > "$ID.sha256"
)
ls -lh work/out/
```

압축 전에 심볼릭 링크가 있다면 가리키는 대상을 확인합니다. 위 내부 체크섬은 일반 파일만 기록합니다.

### 크기 제한

| 방식 | GitHub 제한 |
| --- | --- |
| 웹 브라우저로 Git 파일 업로드 | 파일당 25 MiB |
| 일반 Git 파일 | 50 MiB 초과 시 경고, 100 MiB 초과 시 차단 |
| Release 첨부 파일 | 파일당 2 GiB 미만, Release당 최대 1,000개 |

이 저장소는 바이너리를 Release에 보관합니다. 압축 파일이 1,900 MiB를 넘으면 분할합니다. 사내 반입 시스템이 분할 파일을 허용하는지 먼저 확인하세요.

```bash
(
  cd work/out &&
  split -b 1900M -d -a 3 "$ID.tar.gz" "$ID.tar.gz.part" &&
  sha256sum "$ID.tar.gz.part"* > "$ID-parts.sha256"
)
```

분할한 경우 모든 `.partNNN` 파일, `<id>-parts.sha256`, `<id>.sha256`을 올립니다. 원본 압축 파일까지 중복해서 올릴 필요는 없습니다.

## 2. 문서 커밋 및 푸시

`transfers/README.md`에 전달 항목과 Release 태그를 추가합니다. 태그는 전달 항목 `ID`와 같게 사용합니다.

```bash
gh auth status --hostname github.com
gh repo view "$REPO" --json nameWithOwner,visibility,url

git status --short
git add "transfers/$ID" transfers/README.md
git diff --cached --stat
git diff --cached
git commit -m "Add offline transfer bundle $ID"
git push origin main
```

커밋 전에 스테이징된 내용에 비밀정보가 없는지 확인합니다. 저장소의 `visibility`가 `PRIVATE`이 아니면 게시를 중단합니다.

## 3. Release 게시

먼저 초안으로 올려 모든 파일이 첨부되었는지 확인한 후 게시합니다.

```bash
gh release create "$ID" \
  "work/out/$ID.tar.gz" "work/out/$ID.sha256" \
  --repo "$REPO" --target main --draft \
  --title "$ID" --notes-file "transfers/$ID/README.md"

gh release view "$ID" --repo "$REPO" --json tagName,isDraft,assets,url
gh release edit "$ID" --repo "$REPO" --draft=false
gh release view "$ID" --repo "$REPO" --json tagName,isDraft,assets,url
```

분할 파일은 위 명령의 첨부 파일 목록을 분할 파일들로 바꿉니다. 초안 업로드가 중간에 실패하면 초안 상태를 확인하고 `gh release upload`로 누락된 파일을 추가합니다.

게시 후 내용을 바꿔야 하면 새 `ID`로 새 Release를 만듭니다. 문제가 발견된 Release는 설명에 사용 중단 사유를 적고 전달 목록에 표시합니다.

## 4. 사내에서 내려받기

1. 회사가 승인한 인터넷 PC에서 GitHub에 로그인하거나, 승인된 반입 시스템을 사용합니다.
2. [전달 목록](../transfers/README.md) 또는 [Releases](https://github.com/mgcha85/airgap-transfer/releases)에서 필요한 항목을 찾습니다.
3. 대상 OS와 런타임이 맞는지 확인합니다.
4. Release의 **Assets**에서 직접 첨부한 압축 파일과 체크섬 파일을 모두 내려받습니다.

GitHub CLI를 사용할 수 있는 승인된 PC에서는 다음 명령을 쓸 수 있습니다.

```bash
ID="20261227-requests"
gh release download "$ID" -R mgcha85/airgap-transfer -D "./$ID-download"
```

비공개 저장소이므로 로그인하지 않은 브라우저에서는 파일을 받을 수 없습니다. 동료에게 공유해야 하면 저장소를 공개로 바꾸지 말고 회사 정책에 따라 필요한 사람에게만 읽기 권한을 부여합니다.

## 5. 검사 후 폐쇄망으로 반입

1. 내려받은 파일의 체크섬을 확인합니다.
2. 회사의 악성코드 검사, 라이선스 검토, 반입 승인 절차를 거칩니다.
3. 승인된 전송 시스템이나 매체로 압축 파일과 체크섬을 폐쇄망에 옮깁니다.

Linux:

```bash
cd "./$ID-download"
sha256sum -c "$ID.sha256"
```

분할 파일인 경우:

```bash
cd "./$ID-download"
sha256sum -c "$ID-parts.sha256" &&
cat "$ID.tar.gz.part"* > "$ID.tar.gz" &&
sha256sum -c "$ID.sha256"
```

Windows PowerShell:

```powershell
Get-FileHash -Algorithm SHA256 .\20261227-requests.tar.gz
Get-Content .\20261227-requests.sha256
```

## 6. 폐쇄망에서 설치

폐쇄망 안에서 체크섬을 한 번 더 확인합니다. 어느 단계에서든 체크섬이 다르면 설치하지 말고 다시 전달받습니다.

```bash
ID="20261227-requests"
sha256sum -c "$ID.sha256" &&
tar -tzf "$ID.tar.gz" &&
mkdir "$ID-extracted" &&
tar -xzf "$ID.tar.gz" -C "$ID-extracted" &&
cd "$ID-extracted/$ID" &&
sha256sum -c SHA256SUMS
```

압축 목록에 절대 경로나 `..` 경로가 있으면 풀지 않습니다. 압축을 푼 뒤 `README.md`를 읽고 해당 항목의 설치 절차를 따릅니다.

### Python

```bash
python3 -m venv ~/venvs/"$ID"
~/venvs/"$ID"/bin/python -m pip --isolated install \
  --no-index --find-links "$PWD/payload/wheels" \
  -r "$PWD/payload/requirements.lock"
~/venvs/"$ID"/bin/python -m pip check
```

### Node.js

`payload/node/`에 있는 `package.json`, `package-lock.json`, 소스를 작업 폴더로 복사한 뒤 실행합니다. 아래 `CACHE`는 압축을 푼 묶음의 캐시 절대 경로입니다.

```bash
CACHE=/absolute/path/to/bundle/payload/node/npm-cache
npm ci --offline --ignore-scripts --cache "$CACHE"
```

### 컨테이너

```bash
podman load -i payload/images/python-3.12-slim.tar
```

## 7. 문제 해결

| 증상 | 조치 |
| --- | --- |
| Release 또는 저장소가 404로 표시됨 | 로그인한 GitHub 계정과 저장소 접근 권한 확인 |
| 다운로드한 압축 파일에 의존성이 없음 | 자동 생성된 Source code 대신 직접 첨부한 Assets 다운로드 |
| 체크섬 불일치 | 불완전하거나 변경된 파일이므로 사용 중단 후 다시 다운로드 |
| Python 휠 설치 실패 | Python 버전, CPU 아키텍처, glibc와 휠 태그 비교 |
| 설치 중 인터넷 접속 시도 | 누락된 의존성이나 빌드 도구를 확인해 새 묶음으로 다시 게시 |
| 사내 반입 시스템에서 파일 차단 | 허용되는 확장자와 크기를 확인하고 승인된 절차에 맞춰 재포장 |

문제가 생기면 기존 버전을 유지하고, 새로 준비한 묶음을 별도 환경에서 검증한 뒤 교체합니다. 사내 로그나 내부 자료를 GitHub Issue에 그대로 올리지 않습니다.
