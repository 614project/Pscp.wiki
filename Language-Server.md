# 언어 서버 (LSP)

PSCP 언어 서버는 편집기에 진단, 자동완성, hover, 이름 바꾸기, semantic tokens, inlay hints 등을 제공합니다. 소스는 [`src/Pscp.LanguageServer`](https://github.com/614project/Pscp/tree/main/src/Pscp.LanguageServer)에 있습니다.

## 실행 형태

- 별도 프로세스로 실행되며, **stdio** 위에서 **JSON-RPC 2.0**(`Content-Length` 헤더)으로 **LSP 3.17**을 말합니다.
- 실행 방법은 여러 가지지만 모두 같은 서버 코드를 실행합니다.
  - `pscp lsp`: SDK에 포함된 CLI의 하위 명령
  - `Pscp.LanguageServer[.exe]`: Windows 설치기와 VSIX에 포함된 Native AOT 바이너리
  - `pscp-lsp`: Linux 패키지(`.deb`, `.tar.gz`)가 제공하는 명령
- 서버는 stdout에 LSP 메시지만 쓰고, 로그는 stderr로 씁니다.

## 다른 편집기에서 쓰기

LSP를 지원하는 편집기라면 언어 서버 명령으로 `pscp lsp`(또는 `pscp-lsp`)를, 파일 형식으로 `*.pscp`를 지정하면 됩니다. VS Code는 [[전용 확장|VS-Code-Extension]]이 서버를 자동으로 찾아 연결합니다.

## 진단

편집기에 표시되는 진단은 `pscp check`와 같아야 합니다. 둘이 다르면 버그이므로 로그와 파일을 첨부해 이슈로 알려 주세요. 진단 코드 목록은 [가이드 부록 B](https://github.com/614project/Pscp/blob/main/docs/pscp_v_0_7_language_server_and_vscode_extension_guide.md#부록-b-진단-코드-표)에 있습니다.

## 더 보기

지원하는 LSP 메서드, PSCP 전용 프로토콜(`pscp/generatedCSharp`, `pscp/status`), 설정 등 자세한 계약은 [언어 서버 및 VS Code 확장 가이드](https://github.com/614project/Pscp/blob/main/docs/pscp_v_0_7_language_server_and_vscode_extension_guide.md)를 보세요. 메서드 지원표는 [부록 A](https://github.com/614project/Pscp/blob/main/docs/pscp_v_0_7_language_server_and_vscode_extension_guide.md#부록-a-lsp-메서드-지원표)입니다.
