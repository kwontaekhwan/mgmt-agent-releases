# 네이버 예약 에이전트 — 배포 채널

사장님 PC 에 설치하는 **네이버 예약 로컬 에이전트**의 설치 파일 배포 전용
저장소입니다. **소스 코드는 없습니다** (비공개 저장소에서 관리).

## 다운로드

설치 파일은 [최신 릴리스](https://github.com/kwontaekhwan/mgmt-agent-releases/releases/latest)
에서 받을 수 있습니다.

- **Windows**: `Naver-Reservation-Agent-Setup-x64.exe`

> macOS 는 지원하지 않습니다.

보통은 관리 페이지의 `설정 › 네이버 예약` 화면에 있는 다운로드 버튼을 쓰시면 됩니다.

## 이 저장소가 공개인 이유

에이전트의 자동 업데이트(electron-updater)가 **인증 없이** `latest.yml` 과 설치
파일을 내려받아야 하기 때문입니다. 비공개 저장소의 릴리스 자산은 토큰 없이는
받을 수 없어 자동 업데이트가 동작하지 않습니다.

## 릴리스 방법

소스 저장소에서 `agent/package.json` 의 버전을 올리고 `agent-vX.Y.Z` 태그를
push 하면, GitHub Actions 가 설치 파일을 빌드해 이 저장소에 릴리스로 올립니다.
