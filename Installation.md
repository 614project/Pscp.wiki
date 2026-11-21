# 설치

## 요구 사항

- [.NET 10 SDK](https://dotnet.microsoft.com/) 이상: `pscp run`, `build`, `test`가 생성된 C#을 빌드할 때 필요합니다. 편집 기능(진단, 자동완성 등)에는 필요 없습니다.

## 빠른 시작

[GitHub Releases](https://github.com/614project/Pscp/releases)에서 운영체제에 맞는 파일을 받아 설치하거나, 아래 방법으로 직접 빌드합니다.

설치 후 원하는 폴더에서 `main.pscp` 파일을 만들고 코드를 작성한 뒤 터미널에서 `pscp run`을 입력하면 실행 결과를 바로 볼 수 있습니다. 명령은 [[CLI 사용법|CLI]]을 참고하세요.

```powershell
pscp version   # pscp CLI 0.7.x (language 0.7) 처럼 나오면 설치 완료
```

## Windows 설치기

설치기 빌드:

```powershell
powershell -ExecutionPolicy Bypass -File .\installer\Build-Installer.ps1
```

필요하면 Native AOT를 끄고 단일 파일 self-contained 빌드로 강제할 수도 있습니다.

```powershell
powershell -ExecutionPolicy Bypass -File .\installer\Build-Installer.ps1 -NoNativeAot
```

빌드가 끝나면 설치기는 아래 경로에 생성됩니다.

```text
artifacts\installer\setup\setup.exe
```

기본 설치 동작:

- `%LOCALAPPDATA%\Programs\Pscp`에 설치
- `pscp.exe`와 `Pscp.LanguageServer.exe`를 함께 배치
- 사용자 PATH에 설치 경로 추가 시도
- Windows 프로그램 제거 목록에 등록 시도
- `uninstall.exe`를 함께 설치해 제거 가능

직접 설치/제거:

```powershell
.\artifacts\installer\setup\setup.exe
.\artifacts\installer\setup\setup.exe --install-dir D:\Tools\Pscp
D:\Tools\Pscp\uninstall.exe --uninstall --install-dir D:\Tools\Pscp
```

설치 후에는 새 터미널에서 바로 `pscp`를 사용할 수 있습니다.

## Linux 배포 패키지

Windows 설치기와 별도로 Linux용 self-contained SDK 배포본을 빌드할 수 있습니다. 현재 머신의 아키텍처를 자동 감지하며 `linux-x64`와 `linux-arm64`를 지원합니다. Native AOT를 우선 시도하고, 준비되지 않은 빌드 환경에서는 self-contained 단일 파일로 자동 전환합니다.

```bash
./installer/Build-Linux-Packages.sh
```

다른 아키텍처용 산출물은 해당 Linux 아키텍처 환경에서 다음처럼 빌드합니다.

```bash
./installer/Build-Linux-Packages.sh --runtime linux-x64
# 또는
./installer/Build-Linux-Packages.sh --runtime linux-arm64
```

빌드 결과는 다음 경로에 생성됩니다.

```text
artifacts/linux/<runtime>/pscp_<version>_<architecture>.deb
artifacts/linux/<runtime>/pscp-sdk_<version>_<runtime>.tar.gz
```

Debian/Ubuntu 계열에서는 `.deb`를 설치합니다.

```bash
sudo apt install ./artifacts/linux/linux-x64/pscp_0.7.0_amd64.deb
pscp version
```

다른 배포판 또는 관리자 권한이 없는 환경에서는 `.tar.gz`를 풀고 포함된 `bin` 디렉터리를 `PATH`에 추가하면 됩니다. 두 방식 모두 `pscp` CLI와 `pscp-lsp` 언어 서버 명령을 제공합니다.
