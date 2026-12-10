# Dragon — 설치본 배포 채널

**이 레포에는 코드가 없습니다.** [Dragon](https://github.com/cumic06/Dragon) 앱의 **설치본(.exe · .dmg)과 자동 업데이트 파일(latest.yml)**만 올라옵니다.

<p align="center">
  <a href="https://github.com/cumic06/Dragon-releases/releases/latest">
    <img src="https://img.shields.io/badge/Windows%20설치본%20다운로드-Setup.exe-2ea44f?style=for-the-badge" alt="Windows 설치본 다운로드" />
  </a>
  <a href="https://github.com/cumic06/Dragon-releases/releases/latest">
    <img src="https://img.shields.io/badge/macOS%20설치본%20다운로드-.dmg-555555?style=for-the-badge" alt="macOS 설치본 다운로드" />
  </a>
</p>

<br>

## Dragon 이 어떤 앱인가

**AI에게 게임·앱 작업을 카드로 맡기는 작업 보드 데스크톱 앱(Windows · macOS).**
시킬 일을 카드로 쌓아 두면 Claude · Codex · Antigravity(Gemini) CLI 가 위에서부터 하나씩 처리하고,
카드를 누르면 그 작업의 요청과 AI 진행 로그가 열립니다.

![작업 보드](https://raw.githubusercontent.com/cumic06/Dragon/master/docs/screenshots/01-board-kanban.png)
<p align="center"><sub>작업 보드 — 왼쪽부터 <b>대기 · 진행 중 · 완료</b>. 카드마다 어떤 AI가 어느 모델로 도는지 표시됩니다</sub></p>

- **새 게임을 기획부터** — 장르·모듈 결정 → 리서치 → 기획서 → 씬/UI 목업 → 웹 프로토타입 → Unity 프로젝트 생성·빌드·공유 링크
- **이미 있는 프로젝트를 가져와서** — Unity · 웹 · 일반 코드 프로젝트에 AI를 붙여 실제 작업. 카드마다 git worktree 로 폴더를 떼어 동시 작업
- **그 밖에** — 워크플로우(노드 자동화) · 지식 그래프 · UI 수정(캡처에 펜으로 표시) · 이미지/3D 모델 제작 · 음성 입력 · 휴대폰에서 이어 쓰기

자세한 설명, 화면 캡처, 개발 환경 실행 방법은 **[코드 레포의 README](https://github.com/cumic06/Dragon#readme)** 에 있습니다.

---

## 설치

### Windows

1. [최신 릴리스](https://github.com/cumic06/Dragon-releases/releases/latest)에서 `Dragon-Setup-{버전}.exe` 를 받아 실행
2. SmartScreen 경고가 뜨면 `추가 정보` → `실행` (코드 서명 미적용)
3. 설치 뒤에는 상단바 **정보** 버튼에서 새 버전을 받아 재시작 설치합니다 (electron-updater)

### macOS

1. [최신 릴리스](https://github.com/cumic06/Dragon-releases/releases/latest)에서 칩에 맞는 dmg 를 받습니다 — Apple Silicon(M1~)은 `arm64`, Intel 은 `x64`
2. 앱을 `응용 프로그램`으로 옮깁니다
3. "손상되었거나 확인되지 않은 개발자" 경고가 뜨면 터미널에서 한 번 실행합니다 (코드 서명·공증 미적용)

   ```bash
   xattr -cr /Applications/Dragon.app
   ```

4. mac 은 자동 업데이트가 없습니다 — 새 버전은 앱이 알려 주고, dmg 를 받아 덮어 설치합니다

> mac 빌드는 Windows 발행이 끝난 뒤 따로 올라옵니다. 최신 릴리스에 dmg 가 아직 없으면
> [릴리스 목록](https://github.com/cumic06/Dragon-releases/releases)에서 dmg 가 붙은 직전 버전을 받으세요.

---

## 릴리스에 올라오는 파일

| 파일 | 쓰임 |
|---|---|
| `Dragon-Setup-{버전}.exe` | Windows 설치본 |
| `Dragon-Setup-{버전}.exe.blockmap` | 차등 업데이트용(자동 업데이트가 씁니다) |
| `latest.yml` | Windows 자동 업데이트 매니페스트 |
| `Dragon-{버전}-arm64.dmg` | macOS Apple Silicon |
| `Dragon-{버전}-x64.dmg` | macOS Intel |

발행은 코드 레포의 GitHub Actions 가 합니다 — `app/` 이 바뀐 커밋이 master 에 올라가면 버전이 오르고 이 레포에 릴리스가 생깁니다.

> 이 레포 이름은 예전에 `BuildBoard-releases`, 그 전에는 `GameGenreDecision-releases` 였습니다.
> 옛 주소로 들어와도 GitHub 가 여기로 넘겨 주므로 기존 설치본의 자동 업데이트는 그대로 동작합니다.
