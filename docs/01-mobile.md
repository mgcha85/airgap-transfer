# 모바일 작업 안내

## 1. 개인 PC에 접속해 준비하기

개인 PC가 켜져 있고 인터넷에 연결되어 있어야 합니다. 개인 PC에는 Tailscale이 설정되어 있습니다.

1. 모바일에서 개인 네트워크에 접속할 수 있도록 Tailscale 등 기존 원격 접속 수단을 켭니다.
2. 모바일 SSH 앱 또는 기존 원격 개발 도구로 개인 PC에 접속합니다. SSH 서버와 모바일 기기의 연결은 최초 사용 전에 확인합니다.
3. 저장소로 이동해 최신 상태를 받습니다.

```bash
cd /mnt/data/projects/LGES
git status --short
git pull --ff-only
gh auth status --hostname github.com
```

작업 중인 변경 사항이 있으면 먼저 확인한 뒤 동기화합니다. 긴 다운로드는 `tmux`나 `herdr` 같은 세션 유지 도구 안에서 실행하면 모바일 연결이 끊겨도 계속할 수 있습니다.

개인 PC를 인터넷에 직접 노출하지 말고, 기존 사설 네트워크를 사용합니다.

## 2. AI 에이전트에 요청하기

```text
/mnt/data/projects/LGES/README.md 와 docs/ 절차를 따라줘.

- 준비할 항목: <패키지명과 버전 또는 파일 경로>
- 대상 환경: <OS, CPU 아키텍처, glibc, Python/Node 등 버전>
- 용도: <사용 목적>
- 작업: 모든 의존성을 포함해 오프라인 묶음을 만들고 검증해줘.
- 게시: mgcha85/airgap-transfer 비공개 저장소의 Release로 게시해줘.
- 보고: Release 링크, 첨부 파일명, 크기, SHA-256, 검증 결과
```

에이전트는 다음 순서로 작업합니다.

1. 저장소가 비공개인지, 인증 계정이 `mgcha85`인지 확인합니다.
2. `templates/transfer/`를 `transfers/YYYYMMDD-name/`에 복사하고 내용을 작성합니다.
3. [폐쇄망용 파일 준비](02-prepare.md)에 따라 묶음을 만들고 검증합니다.
4. [게시 및 사내 반입](03-transfer.md)에 따라 게시합니다.
5. 게시된 Release를 다시 조회해 첨부 파일이 모두 올라갔는지 확인합니다.

## 3. GitHub에서 바로 처리하기

### 작은 파일 올리기

1. 모바일 브라우저에서 [airgap-transfer](https://github.com/mgcha85/airgap-transfer)에 로그인합니다.
2. 해당 폴더에서 파일을 만들거나 업로드합니다.
3. [전달 목록](../transfers/README.md)에 항목을 추가합니다.

GitHub 웹 브라우저 업로드는 파일당 최대 25 MiB입니다. 큰 파일은 개인 PC에서 Release로 올립니다.

### 개인 PC에 접속할 수 없을 때 요청 남기기

[새 Issue](https://github.com/mgcha85/airgap-transfer/issues/new/choose)에 준비 요청을 남길 수 있습니다. Issue는 메모 역할만 하며 자동으로 실행되지 않습니다. 이후 개인 PC에 접속했을 때 해당 Issue를 처리하고 닫습니다.

### 게시 결과 확인하기

[Releases](https://github.com/mgcha85/airgap-transfer/releases)에서 대상 환경과 첨부 파일을 확인합니다. 초안(Draft) Release는 게시가 끝나지 않은 상태입니다.
