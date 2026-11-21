# VS Code 확장

VS Code 확장은 [`vscode/pscp-vscode`](https://github.com/614project/Pscp/tree/main/vscode/pscp-vscode)에 있습니다. `.pscp` 언어 등록, 구문 강조, [[언어 서버|Language-Server]] 연결, 실행 명령을 제공합니다.

## 설치

1. [[SDK를 설치|Installation]]합니다. 터미널에서 `pscp version`이 `pscp CLI 0.7.x (language 0.7)`처럼 나오면 됩니다.
2. VS Code에서 `Extensions: Install from VSIX...`로 확장을 설치합니다.
3. `.pscp` 파일을 열면 상태 표시줄 왼쪽에 `PSCP 0.7`이 나타납니다.

### VSIX 빌드

```powershell
powershell -ExecutionPolicy Bypass -File .\vscode\Build-Vsix.ps1
```

생성 위치:

```text
artifacts\vscode\local.pscp-vscode-0.7.0.vsix
```

설치 방법:

```powershell
code --install-extension .\artifacts\vscode\local.pscp-vscode-0.7.0.vsix
```

또는 VS Code에서 `Extensions: Install from VSIX...`를 사용하면 됩니다.

### 개발 모드로 실행

```powershell
code .\vscode\pscp-vscode
```

그 뒤 `F5`로 Extension Development Host를 띄우고 `.pscp` 파일을 열면 됩니다.

## 언어 서버를 찾는 순서

확장은 다음 순서로 언어 서버를 찾습니다. 앞에서 찾으면 뒤는 보지 않습니다.

1. 설정 `pscp.server.path`
2. 호환용 설정 `pscp.languageServerPath`
3. VSIX 안에 포함된 서버 (`server/Pscp.LanguageServer[.exe]`)
4. 설정 `pscp.sdkPath`
5. 기본 설치 위치의 SDK (`%LOCALAPPDATA%\Programs\Pscp\pscp.exe`, `%ProgramFiles%\Pscp\pscp.exe`)
6. `PATH`의 `pscp`
7. 저장소 개발 빌드 (`src/Pscp.LanguageServer`를 `dotnet build`해서 실행)

실행 파일 경로 설정(1, 2, 4번과 `pscp.transpiler.path`)은 **사용자/머신 설정에서만** 읽습니다. 저장소의 `.vscode/settings.json`이 임의의 실행 파일을 가리킬 수 없게 하기 위해서입니다.

## 자주 쓰는 흐름

| 하고 싶은 일 | 방법 |
|---|---|
| 오류와 경고 보기 | 파일을 열면 됩니다. 문제 패널과 밑줄로 표시됩니다 |
| 문법 설탕의 뜻 보기 | 마우스를 올립니다. 예: `int n =` 위에서 "입력 shorthand → `stdin.readInt()`" |
| 빠른 수정 | 전구 아이콘(`Ctrl+.`). 예: 인덱서 안의 `arr[1..3]` → `arr[1..<3]` |
| 예제 입력으로 실행 | `PSCP: Run with Input File` → `.in` 파일 선택 |
| 예제 전체 채점 | `PSCP: Run Samples`, 또는 테스트 패널의 **PSCP 샘플** |
| 생성된 C# 보기 | `PSCP: Preview Generated C#` (옆 창에 열리고 편집할 때마다 갱신) |
| 그냥 실행 (키보드 입력) | `PSCP: Run Current File` |

## 문제 해결

| 증상 | 확인할 것 |
|---|---|
| 상태 표시줄이 `PSCP: stopped` | 클릭해서 로그를 엽니다. 서버 실행 파일 경로와 종료 코드가 기록되어 있습니다 |
| 기능이 느리거나 응답이 없다 | 설정 `pscp.trace.server`를 `messages`로 바꾸고 로그에서 요청 시간을 봅니다 |
| 편집기와 `pscp check`의 결과가 다르다 | 버그입니다. 로그와 파일을 첨부해 이슈로 보고해 주세요 |
| 서버를 바꾼 뒤 이상하다 | `PSCP: Restart Language Server` |

설정 전체 목록은 [가이드 부록 C](https://github.com/614project/Pscp/blob/main/docs/pscp_v_0_7_language_server_and_vscode_extension_guide.md#부록-c-설정-표)에 있습니다.
