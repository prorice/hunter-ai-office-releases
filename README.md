# 🏡 Hunter AI Office

Codex와 Claude가 일하는 모습을 픽셀 사무실에서 만나보세요. 동료들이 작업을 시작하면 출근하고, 냥부장이 내 컴퓨터의 상태를 알려 줍니다.

## 다운로드

| 운영체제 | 최신 버전 받기 | 설치 방법 |
| --- | --- | --- |
| Apple Silicon Mac (M 시리즈) | [Mac용 PKG](https://github.com/prorice/hunter-ai-office-releases/releases/latest/download/Hunter-AI-Office-macOS-arm64.pkg) | PKG를 열어 설치한 뒤 사용자 응용 프로그램 폴더(`~/Applications`)의 Hunter AI Office를 실행하세요. |
| Windows 10·11 x64 | [Windows용 EXE](https://github.com/prorice/hunter-ai-office-releases/releases/latest/download/Hunter-AI-Office-Windows-x64.exe) | 쓰기 가능한 전용 폴더에 저장한 후 실행하세요. |

[모든 릴리스와 체크섬](https://github.com/prorice/hunter-ai-office-releases/releases) · GitHub 로그인, GitHub CLI, Rust 설치 없이 사용할 수 있습니다. GitHub가 표시하는 Source code 압축 파일에는 배포용 자료만 들어 있습니다.

## 첫 출근

1. Codex 또는 Claude Code에서 작업을 시작하세요. 이 PC에 저장된 세션 로그를 바탕으로 좌석을 배정합니다.
2. 냥부장의 튜토리얼을 따라가세요. 동료가 보이지 않으면 설정에서 로그 폴더를 확인하세요.
3. 책상을 눌러 같은 팀과 작업 기록을 확인하세요. 사용법은 도움말에서 다시 볼 수 있습니다.

## 자동 업데이트

0.1.7부터 시작할 때와 이후 6시간마다 공개 릴리스를 확인합니다. 설정에서 직접 확인할 수도 있습니다. 서명과 파일 해시를 검증한 뒤 다음 실행에 적용합니다. 0.1.6 이하에서 자동 업데이트가 되지 않으면 위 링크에서 최신 버전을 한 번 설치하세요.

Mac 최초 설치에는 PKG를 사용합니다. 이후 앱은 ZIP을 자동으로 받습니다. 기존 앱이 정상 업데이트된다면 그대로 사용하세요.

Mac 설치 패키지와 앱은 Apple Developer ID 서명 및 공증을 받지 않았으며 Windows 실행 파일에는 Microsoft Authenticode 서명이 없습니다. 운영체제에서 경고가 나타날 수 있습니다. 다운로드 출처와 SHA256SUMS를 확인하세요. 0.1.11부터 [공개키](update.pub)로 SHA256SUMS.sig 서명을 검증할 수 있습니다. 앱의 업데이트 서명 검증은 운영체제의 배포 인증과 별개입니다.

이 저장소는 설치 파일과 업데이트 배포 전용입니다. 앱 소스와 개인 세션 기록은 포함하지 않습니다.
