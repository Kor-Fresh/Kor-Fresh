[Read in English](./README.md)　·　**[앱 다운로드](https://github.com/Kor-Fresh/Fresh-Releases/blob/main/README.ko.md)**　·　[버전별 다운로드](https://github.com/Kor-Fresh/Fresh-Releases/releases)

![KORFRESH 워드마크와 민트색 키캡, 아이보리색 다이얼](assets/korfresh-banner.png)

# 안녕하세요, KORFRESH입니다.

풀스택 개발자로 일하며 IT 팀을 이끈 지 올해로 10년째입니다. 웹 서비스부터 데스크톱 앱, 모바일과 임베디드 기기까지 직접 개발합니다.

제가 직접 쓰고 싶은 도구를 만듭니다. 영상에서 원하는 순간을 한 프레임씩 짚어 보려고 CeliFlow를 만들었고, 아이와 가게놀이를 하려고 결제 단말기를 장난감 계산대로 바꿨습니다.

## [Fresh Releases](https://github.com/Kor-Fresh/Fresh-Releases/blob/main/README.ko.md)

다섯 앱의 최신 버전을 한곳에서 받을 수 있습니다. 아래 제품 이름을 누르면 화면과 함께 설치 방법과 업데이트 안내를 볼 수 있습니다.

| 앱 | 플랫폼 | 주요 기능 |
| --- | --- | --- |
| **[CeliFlow](https://github.com/Kor-Fresh/Fresh-Releases/blob/main/docs/celiflow/README.ko.md)** | Windows x64 | 아이폰 Safari에서 Wi-Fi로 영상을 보내고, 구간을 반복하며 프레임마다 그림과 메모를 남깁니다. |
| **[AION2 Config Switcher](https://github.com/Kor-Fresh/Fresh-Releases/blob/main/docs/aion2configswitcher/README.ko.md)** | Windows x64 | PC에 맞는 그래픽 프리셋을 미리 보고 `Engine.ini`에 적용합니다. 원본 파일은 먼저 백업하세요. |
| **[Keyro](https://github.com/Kor-Fresh/Fresh-Releases/blob/main/docs/keyro/README.ko.md)** | Windows x64 · macOS Apple silicon | 계정을 카드로 정리하고 필요한 값만 복사하거나 JSON으로 저장합니다. 실제 계정 사용 전 저장·공유 주의사항을 확인하세요. |
| **[Fresh Kids Pay](https://github.com/Kor-Fresh/Fresh-Releases/blob/main/docs/fresh-kids-pay/README.ko.md)** | Android 11+ · ARM64 | 안내 목소리 6종과 가상 잔액으로 가게놀이를 합니다. 얼굴과 서명 확인을 선택할 수 있는 개발 서명 APK입니다. |
| **[CeliQ](https://github.com/Kor-Fresh/Fresh-Releases/blob/main/docs/celiq/README.ko.md)** | iPhone · iOS 17+ | 국어·영어·수학 퀴즈와 기억력 게임, 아바타 99를 오프라인으로 즐깁니다. 미서명 IPA라 설치 전에 별도 서명이 필요합니다. |

| [CeliFlow](https://github.com/Kor-Fresh/Fresh-Releases/blob/main/docs/celiflow/README.ko.md) | [Keyro](https://github.com/Kor-Fresh/Fresh-Releases/blob/main/docs/keyro/README.ko.md) |
|:---:|:---:|
| [![CeliFlow 프레임 이동과 구간 반복](https://raw.githubusercontent.com/Kor-Fresh/Fresh-Releases/main/docs/celiflow/docs/media/frame-review.gif)](https://github.com/Kor-Fresh/Fresh-Releases/blob/main/docs/celiflow/README.ko.md) | [![Keyro 예시 계정 카드](https://raw.githubusercontent.com/Kor-Fresh/Fresh-Releases/main/docs/keyro/media/dashboard.png)](https://github.com/Kor-Fresh/Fresh-Releases/blob/main/docs/keyro/README.ko.md) |

## 개발 도구와 유틸리티

### [Fresh Agent Center](https://github.com/Kor-Fresh/fresh-agent-center/blob/main/README.ko.md)

Windows에서 로컬 Codex 작업을 살펴보는 대시보드입니다. 초기 설정을 마친 뒤 작업에 참여한 에이전트와 진행 상황을 확인하고, 각 보고가 나온 대화로 돌아갈 수 있습니다.

[![Fresh Agent Center 모니터 예시 화면](https://raw.githubusercontent.com/Kor-Fresh/fresh-agent-center/main/docs/images/monitor.png)](https://github.com/Kor-Fresh/fresh-agent-center/blob/main/README.ko.md)

**[Fresh Web Editor](https://github.com/Kor-Fresh/fresh-web-editor)** · 문서 서식과 표, 이미지를 편집하는 한국어 웹 에디터입니다. [React 예제](https://github.com/Kor-Fresh/fresh-web-editor/tree/main/examples/react)와 [Vue 3 예제](https://github.com/Kor-Fresh/fresh-web-editor/tree/main/examples/vue)에서 연동 방법을 볼 수 있습니다.

**[Fzip](https://github.com/Kor-Fresh/Fzip)** · 파일과 폴더를 압축하고 여러 형식의 압축을 푸는 무료 프로그램입니다. [Windows x64 다운로드](https://github.com/Kor-Fresh/Fzip/releases/latest)

## [Runehold · 룬홀드](https://tegtt.me/)

Phaser와 TypeScript로 만든 중세 판타지 디펜스 게임입니다. 첫 영웅을 골라 오두막을 지키고 동료를 영입하면서 20개 스테이지에 도전하세요.

[![룬홀드에서 전사가 오두막을 지키는 장면](assets/rune-hold-gameplay.jpg)](https://tegtt.me/)

**[브라우저에서 플레이하기 →](https://tegtt.me/)**

## 개발 중인 아이폰 프로젝트

**Celi** · 가족끼리 위치를 공유하고, 저장한 장소의 도착·출발 알림과 하루 이동 경로를 확인합니다. SwiftUI, MapKit, Core Location, CloudKit을 사용합니다.

**CeliPad** · 아이폰을 Mac용 블루투스 트랙패드나 TiVo Stream 4K용 Wi-Fi 리모컨으로 씁니다. 두 손가락으로 스크롤하거나 Mac 앱을 실행하고 TV에서 한글 검색어를 입력할 수 있습니다.

## 기술 스택

**언어**
<img src="assets/icons/python.svg" width="20" height="20" alt=""> Python &nbsp; <img src="assets/icons/php.svg" width="20" height="20" alt=""> PHP &nbsp; <img src="assets/icons/javascript.svg" width="20" height="20" alt=""> JavaScript &nbsp; <img src="assets/icons/typescript.svg" width="20" height="20" alt=""> TypeScript &nbsp; <img src="assets/icons/csharp.svg" width="20" height="20" alt=""> C# &nbsp; Swift &nbsp; Rust &nbsp; Java &nbsp; Go

| 분야 | 기술 |
| --- | --- |
| 프론트엔드 | <img src="assets/icons/vuejs.svg" width="20" height="20" alt=""> Vue · <img src="assets/icons/react.svg" width="20" height="20" alt=""> React · <img src="assets/icons/typescript.svg" width="20" height="20" alt=""> TypeScript |
| 백엔드 · API | <img src="assets/icons/php.svg" width="20" height="20" alt=""> PHP · <img src="assets/icons/python.svg" width="20" height="20" alt=""> Python (<img src="assets/icons/django.svg" width="20" height="20" alt=""> Django, <img src="assets/icons/flask.svg" width="20" height="20" alt=""> Flask) · REST API · WebSocket |
| 모바일 | <img src="assets/icons/react.svg" width="20" height="20" alt=""> Android (Java) · SwiftData · SpriteKit · React Native · NativeScript-Vue (Android · iOS) · SwiftUI · UIKit · Core Bluetooth · Network.framework |
| 데스크톱 | <img src="assets/icons/csharp.svg" width="20" height="20" alt=""> C# · <img src="assets/icons/dotnetcore.svg" width="20" height="20" alt=""> .NET · <img src="assets/icons/electron.svg" width="20" height="20" alt=""> Electron · SwiftUI (macOS) · Rust (Tokio, btleplug, Enigo) |
| 데이터베이스 | <img src="assets/icons/mysql.svg" width="20" height="20" alt=""> MySQL · <img src="assets/icons/mariadb.svg" width="20" height="20" alt=""> MariaDB · <img src="assets/icons/postgresql.svg" width="20" height="20" alt=""> PostgreSQL · <img src="assets/icons/sqlite.svg" width="20" height="20" alt=""> SQLite · <img src="assets/icons/microsoftsqlserver.svg" width="20" height="20" alt=""> SQL Server · <img src="assets/icons/oracle.svg" width="20" height="20" alt=""> Oracle Database |
| 캐시 | <img src="assets/icons/redis.svg" width="20" height="20" alt=""> Redis |
| 운영체제 · 웹 서버 | <img src="assets/icons/linux.svg" width="20" height="20" alt=""> Linux · <img src="assets/icons/windows11.svg" width="20" height="20" alt=""> Windows · <img src="assets/icons/nginx.svg" width="20" height="20" alt=""> NGINX · <img src="assets/icons/apache.svg" width="20" height="20" alt=""> Apache HTTP Server |
| 클라우드 | <img src="assets/icons/aws.svg" width="20" height="20" alt=""> AWS (EC2, S3, RDS, Lambda, ECS) |
| 버전 관리 · 배포 | <img src="assets/icons/git.svg" width="20" height="20" alt=""> Git · <img src="assets/icons/docker.svg" width="20" height="20" alt=""> Docker · <img src="assets/icons/githubactions.svg" width="20" height="20" alt=""> GitHub Actions · <img src="assets/icons/jenkins.svg" width="20" height="20" alt=""> Jenkins |
| 테스트 | <img src="assets/icons/jest.svg" width="20" height="20" alt=""> Jest |
