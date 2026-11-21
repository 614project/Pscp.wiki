# CLI 사용법

## 주요 명령

- `pscp init`: 현재 폴더에 `main.pscp`, 하위 `.pscp` 폴더에 C# 프로젝트를 만듭니다. `--force`는 `.pscp` 프로젝트를 다시 만들고, 이미 있는 `main.pscp`는 그대로 둡니다.
- `pscp run [file.pscp]`: `.pscp\Program.cs`로 트랜스파일한 뒤 `dotnet run`까지 이어서 실행합니다.
- `pscp build [file.pscp]`: `.pscp\Program.cs`로 트랜스파일한 뒤 `dotnet build`를 수행합니다.
- 파일명을 생략하면 현재 폴더의 `main.pscp`를 자동으로 찾습니다.

예시:

```powershell
pscp run code.pscp
```

또는 현재 폴더에 `main.pscp`가 있다면:

```powershell
pscp run
```

### 입력 처리

- `pscp run --stdin-file input.txt`: 파일 내용을 표준 입력으로 넘깁니다.
- `--stdin-file` 없이 실행하면 콘솔에서 직접 입력할 수 있습니다.
- 파이프/리다이렉션된 표준 입력도 그대로 프로그램으로 전달됩니다.

## 전체 명령

```text
pscp init [directory] [--force]
pscp check [file.pscp] [--json]
pscp transpile [file.pscp] [-o output.cs] [--print] [--namespace N] [--class-name C] [--compact|--verbose] [--pretty] [--explain] [--large-stack]
pscp build [file.pscp] [-c Debug|Release] [--release] [--debug] [--namespace N] [--class-name C] [--compact|--verbose] [--pretty] [--explain] [--large-stack] [--older]
pscp run [file.pscp] [--stdin-file input.txt] [-c Debug|Release] [--release] [--debug] [--namespace N] [--class-name C] [--compact|--verbose] [--pretty] [--explain] [--large-stack] [--older]
pscp test [file.pscp] [--json] [-c Debug|Release] [--timeout ms] [--float-tolerance eps]
pscp lsp
pscp version
```

## 진단 (`pscp check`)

진단마다 코드가 붙습니다(`PSCP2108` 등). 진단 조건은 스펙 [부록 B](https://github.com/614project/Pscp/blob/main/docs/pscp_v_0_7_spec.md#부록-b-진단-목록)에, 코드별 목록은 [언어 서버 가이드 부록 B](https://github.com/614project/Pscp/blob/main/docs/pscp_v_0_7_language_server_and_vscode_extension_guide.md#부록-b-진단-코드-표)에 있습니다.

```text
2:1: warning PSCP2108: `y` is immutable but is modified here. Declare it with `mut` or `var` to make the mutation explicit.
```

`pscp check --json`은 편집기나 CI가 읽기 좋은 형태로 같은 진단을 내보냅니다. 각 항목에 코드, 범위, 심각도, 스펙 절 링크(`codeDescription`), 태그, 관련 위치(`relatedInformation`)가 들어갑니다.

## 샘플 실행 (`pscp test`)

`dir/name.pscp`의 샘플은 같은 폴더의 `name.in`/`name.out`과 `name.<k>.in`/`name.<k>.out` 쌍입니다. `pscp test`는 **한 번만 빌드**하고 샘플을 모두 실행해 기대 출력과 비교합니다.

```powershell
pscp test                 # 현재 폴더의 main.pscp
pscp test code.pscp --json
```

비교할 때 줄 끝 `\r\n`은 `\n`으로 바꾸고, 줄 끝 공백과 끝의 빈 줄은 무시합니다. `--float-tolerance`를 주면 같은 자리의 실수 토큰을 그 오차 안에서 같다고 봅니다.

종료 코드는 모두 통과하면 `0`, 하나라도 실패하면 `1`, 빌드 실패면 `2`입니다. `--json`은 빌드 결과와 샘플별 `status`(`passed`, `failed`, `error`, `timeout`, `noExpected`)를 냅니다.

## 깊은 재귀와 스택 크기 (`--large-stack`)

기본적으로 생성된 `Main`은 `Run()`을 메인 스레드에서 바로 호출합니다. 대부분의 온라인 저지는 메인 스레드에 넉넉한 스택을 주기 때문입니다. 로컬 환경(Windows 기본 1MB 등)에서 깊은 재귀가 필요하면 `--large-stack`을 붙이세요. 그러면 프로그램 본문이 256MB 스택 스레드에서 실행됩니다.
