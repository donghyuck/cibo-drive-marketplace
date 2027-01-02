# Cibo Drive 0.3.4

ChatGPT에서 팀 문서의 근거를 찾고, 연결한 개인 드라이브와 메일에서 허용한 자료를 확인할 수 있습니다. 이 저장소는 GitHub 마켓플레이스 가져오기에 사용하는 플러그인을 제공합니다.

[사용 가이드](https://cibo-drive.duckdns.org/guide) · [마켓플레이스용 ZIP](downloads/cibo-drive-0.3.4.zip) · [서버 소스와 설치 안내](https://github.com/donghyuck/cibo-drive)

## 서버와 플러그인 버전

이 패키지의 버전은 **0.3.4**입니다. [Cibo Drive 서버 v1.4.0](https://github.com/donghyuck/cibo-drive/releases/tag/v1.4.0)은 독립 Rust API와 문서 추출 워커를 지원합니다. 기존 연결을 사용 중이라면 서버 업데이트를 위해 플러그인을 다시 설치할 필요가 없습니다.

11개 스킬의 설명은 영어로 통일했고 한국어 사용 예시는 유지했습니다. 예를 들어 “초안과 최종본에서 일정이 어떻게 달라졌는지 비교해 줘”라고 요청할 수 있습니다.

[서버의 MCP 호환성 업데이트](https://github.com/donghyuck/cibo-drive/pull/279)에는 문서 비교 화면 복구와 Atlas 프로젝트 라벨 조회 도구(`list_labels`)의 설명 개선이 포함됩니다.

웹의 팀 드라이브에서 키워드를 선택하고 연관어나 폴더로 검색 범위를 좁힐 수 있습니다. 소개·가이드·고객지원 페이지를 이동할 때 상단 메뉴 위치도 유지됩니다.

## 마켓플레이스 가져오기

1. ChatGPT 관리 콘솔에서 **Plugins → Add → Import marketplace**를 엽니다.
2. GitHub URL에 `https://github.com/donghyuck/cibo-drive-marketplace`를 입력하고 **Path**는 비워 둡니다.
3. `main` 브랜치 또는 검증한 커밋을 선택합니다. 목록에서 **Cibo Drive 0.3.4**를 확인하고 설치합니다.

기존 마켓플레이스를 업데이트할 때도 저장소 주소와 경로는 같습니다. [등록 파일](.agents/plugins/marketplace.json)은 [플러그인 폴더](plugins/cibo-drive)를 가리킵니다.

## 연결과 권한 확인

처음 사용할 때 각 사용자가 Cibo Drive 계정으로 로그인하고 필요한 권한을 승인합니다. GitHub 저장소 접근 권한과 Cibo Drive의 자료 접근 권한은 별도로 관리합니다.

- 팀 문서는 팀 초대를 수락하고 드라이브별 읽기 권한을 받은 뒤 검색할 수 있습니다.
- 개인 저장소와 메일은 Cibo Drive의 **플러그인 → 내 연결**에서 사용할 서비스와 작업 범위를 지정하세요.
- 새 대화에서 “연결한 개인 드라이브의 허용 폴더만 확인해 줘” 또는 “내가 읽을 수 있는 팀 드라이브 이름만 알려 줘”로 연결을 확인하세요.

### 설치 후 도구가 보이지 않을 때

새 대화에서 Cibo Drive를 선택하고 OAuth 승인이 끝났는지 확인하세요. 직접 등록한 MCP 연결이 있다면 같은 서버가 중복으로 표시될 수 있습니다. [연결 안내](https://github.com/donghyuck/cibo-drive/blob/v1.4.0/README.md#chatgpt와-codex에서-사용하기)에서 서버 주소를 확인하세요.

## 파일 검증

저장소 루트에서 다음 명령으로 등록 파일, 플러그인 파일, 다운로드 ZIP의 SHA-256을 확인합니다.

```sh
shasum -a 256 -c SHA256SUMS
unzip -t downloads/cibo-drive-0.3.4.zip
```

마켓플레이스용 패키지는 서버의 OAuth 설정을 자동으로 찾습니다. [제품 릴리스](https://github.com/donghyuck/cibo-drive/releases)에 첨부되는 ZIP과 연결 설정이 다르므로 각 배포처의 체크섬을 사용하세요.
