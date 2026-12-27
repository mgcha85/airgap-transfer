# 인증 및 보안

## 현재 인증 방식

개인 PC에서는 GitHub CLI(`gh`)에 로그인된 `mgcha85` 계정의 OAuth 인증을 사용합니다. 토큰은 시스템 키링에 저장됩니다.

```bash
gh auth status --hostname github.com
gh api user --jq .login
gh repo view mgcha85/airgap-transfer --json visibility,url
```

토큰 값을 화면에 출력하거나 명령행 인자, Git URL, 문서, Issue에 기록하지 않습니다.

## PAT가 필요한 경우

[GitHub Fine-grained personal access tokens](https://github.com/settings/personal-access-tokens/new)에서 이 저장소만 선택하고 만료일을 설정합니다.

| 용도 | 권장 권한 |
| --- | --- |
| 사내 승인 인터넷 PC에서 내려받기 | 이 저장소만 선택, Contents: Read-only, Metadata: Read-only |
| 개인 환경에서 파일과 Release 게시 | 이 저장소만 선택, Contents: Read and write, Metadata: Read-only |
| Issue 작성·처리 | 필요한 경우 Issues: Read and write 추가 |

모바일에서는 GitHub 앱이나 브라우저 로그인을 사용하고 2단계 인증을 활성화합니다. 사내에서 개인 GitHub 또는 개인 토큰 사용이 허용되는지 먼저 확인합니다.

Git HTTPS 인증 시 사용자 이름은 GitHub 사용자 이름, 비밀번호는 PAT를 입력합니다.

```bash
git clone https://github.com/mgcha85/airgap-transfer.git
```

GitHub CLI에 PAT로 로그인해야 하면 화면에 표시되지 않게 입력합니다.

```bash
read -r -s -p "GitHub token: " token; echo
printf '%s\n' "$token" | gh auth login --hostname github.com --with-token
unset token
```

`gh`의 로그인 기능은 토큰 종류에 따라 추가 권한을 요구할 수 있습니다. 읽기 전용 PAT는 브라우저 다운로드나 Git 인증에 사용할 수 있습니다. 기존 로그인 계정을 바꿀 수 있으므로 필요한 기기에서만 실행합니다.

## 올리지 않는 자료

- GitHub 토큰, API 키, 비밀번호, SSH 개인키, 쿠키, `.env` 파일
- 사내 소스 코드, 내부 문서, 내부 호스트 정보, 사내 데이터와 로그
- 개인정보
- 재배포 권한이 없는 소프트웨어

`.gitignore`는 실수를 줄이기 위한 보조 수단입니다. 압축 파일 내부의 내용까지 검사하지는 않으므로 게시 전에 묶음 전체를 확인합니다.

## 공급망 확인

- 공식 저장소나 공식 패키지 레지스트리에서 내려받고 패키지 이름을 확인합니다.
- 버전을 고정하고 lock 파일을 함께 전달합니다.
- 설치 스크립트와 실행 파일은 내용을 확인한 뒤 실행합니다.
- 라이선스와 재배포 조건을 확인합니다.
- SHA-256은 전송 중 손상이나 변경을 확인하는 값입니다. 같은 GitHub Release에 있는 체크섬만으로 게시자의 신원까지 증명되지는 않으므로, 필요하면 승인된 별도 경로로 체크섬을 대조합니다.

## 토큰이 유출된 경우

1. GitHub 설정에서 해당 토큰을 즉시 폐기하고 새 토큰을 발급합니다.
2. 유출된 자료가 포함된 커밋, Release, Issue를 확인합니다.
3. 해당 묶음의 사용을 중단하고, 비밀정보를 제거한 새 묶음을 게시합니다.
4. 사내로 이미 반입되었다면 회사 보안 담당 절차에 따라 알립니다.

파일만 삭제해도 Git 이력에는 이전 내용이 남을 수 있으므로 토큰 폐기를 먼저 수행합니다.
