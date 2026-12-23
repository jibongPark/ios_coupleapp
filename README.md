# MemoryBox · 우리의 추억상자

**일정, 사진, 여행 기록을 한곳에 모아 소중한 순간을 다시 찾아볼 수 있는 iOS 앱입니다.**

[App Store에서 보기](https://apps.apple.com/us/app/memorybox/id6744348057) · [백엔드 저장소](https://github.com/jibongPark/memorybox_server)

## 실제 앱 화면

<p align="center">
  <img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource211/v4/48/83/dc/4883dcbc-1b83-cb8d-c600-7b54aa939fdf/IMG_1007.PNG/230x499bb.webp" width="190" alt="MemoryBox 여행 지도 화면">
  <img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource211/v4/73/f2/7a/73f27a76-d3af-9a5e-7788-0e8fa77754d5/IMG_1009.PNG/230x499bb.webp" width="190" alt="MemoryBox 캘린더 화면">
  <img src="https://is1-ssl.mzstatic.com/image/thumb/PurpleSource211/v4/24/8e/cc/248ecc3a-4fff-dbe8-8e39-fe492f4daaad/IMG_1008.PNG/230x499bb.webp" width="190" alt="MemoryBox 디데이 위젯 설정 화면">
</p>

<p align="center"><sub>App Store에 게시된 실제 화면: 여행 지도 · 캘린더 · 디데이 위젯 설정</sub></p>

## 출시 및 개발 현황

| 구분 | 내용 |
| --- | --- |
| 공개 출시 | iOS 1.0.0 (2025.04.09) |
| 1.0.1 (2025.04.15) | 디데이 위젯 추가, 캘린더 보완 |
| 1.0.2 (2025.06.29) | Apple 로그인, 기기 설정에 따른 다크 모드, 친구 기능 추가 |
| 개발 중인 소스 | 공유 공간, 일정 공유, 우리 낙서장(Live Canvas) 및 스냅샷 위젯, Android 구현 |
| Android | 개발 중이며 Google Play 출시 여부는 확정하지 않음 |

App Store 버전과 이 저장소의 최신 개발 코드는 동일하지 않습니다. 최신 개발 기능의 출시·실기기 검증 여부는 별도로 구분합니다.

## 주요 기능

- **캘린더·다이어리:** 일정, 할 일, 하루의 기록을 날짜별로 관리
- **여행 지도:** 방문 장소와 사진, 메모 기록
- **디데이 위젯:** 선택한 기념일을 홈 화면에서 확인
- **로그인 및 친구:** Apple 로그인과 친구 기능

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| UI | Swift, SwiftUI, WidgetKit, AppIntents |
| Architecture | [The Composable Architecture (TCA)](https://github.com/pointfreeco/swift-composable-architecture), [Swift Dependencies](https://github.com/pointfreeco/swift-dependencies) |
| Project | Tuist, Swift Package Manager |
| Data | [Realm](https://www.mongodb.com/docs/realm/sdk/swift/), REST API, Repository |
| Platform | iOS 17.0 이상 (공개 App Store 버전 기준) |

## 기술적 설계

### 기능별 모듈화 및 의존성 분리

일정, 지도, 위젯 등 기능 단위로 개발을 확장할 수 있도록 화면·상태·도메인·데이터 접근을 분리했습니다. 메인 앱은 기능을 조합하고, 데모 앱에서는 기능을 독립적으로 확인할 수 있도록 구성했습니다.

| 모듈 | 역할 |
| --- | --- |
| `coupleapp` | 메인 앱 및 기능 통합 |
| `CalendarFeature_demo_app`, `MapFeature_demo_app` | 기능별 데모 앱 |
| `CalendarFeature`, `MapFeature` | 화면 및 상태 관리 |
| `CalendarFeatureInterface`, `MapFeatureInterface` | 기능 간 직접 결합을 줄이기 위한 인터페이스 |
| `CalendarData`, `MapData` | API·DB 접근 및 Repository 구현 |
| `Core`, `Domain`, `RealmKit` | 공통 컴포넌트, 데이터 모델, 로컬 DB |

[모듈 의존성 그래프(2025년 시점)](graph.png) · [Workspace 구성](Workspace.swift) · [Projects](Projects)

### 상태 관리와 테스트 가능한 구조

TCA를 적용한 기능은 State, Action, Reducer, Effect로 화면 상태 변화와 외부 작업을 구분합니다. Swift Dependencies의 `@Dependency`를 사용해 Repository 등의 구현을 교체할 수 있도록 설계했으며, 테스트에서 mock 의존성을 사용할 수 있는 구조입니다.

### 위젯과 앱 사이의 데이터 연결

앱의 데이터와 이미지를 Widget Extension에서 읽을 수 있도록 App Group을 사용합니다. WidgetKit의 TimelineProvider와 AppIntent를 통해 위젯 설정 및 갱신을 처리합니다.

개발 중인 Live Canvas에서는 저장된 그림 스냅샷을 App Group 파일 경로에 전달하고 위젯이 읽는 흐름을 구현했습니다. 이 기능은 아래 커밋에서 확인할 수 있으며, 공개 출시된 디데이 위젯과는 별개입니다.

- [Widget Extension 소스](Projects/App/Main/coupleapp.WidgetExtension/coupleapp_WidgetExtension.swift)
- [Live Canvas 스냅샷 연동 구현](https://github.com/jibongPark/ios_coupleapp/commit/be2bf0bf9ce8047cca7f1a2d363232d900a4901b)

## 개발 환경 및 검증

macOS와 Xcode, Tuist가 필요합니다. [mise.toml](mise.toml)에 Tuist 버전(4.40.0)이 정의되어 있습니다.

```bash
git clone https://github.com/jibongPark/ios_coupleapp.git
cd ios_coupleapp
tuist generate
open CoupleApp.xcworkspace
```

로컬 빌드에는 환경에 맞는 서명, App Group 및 API 설정이 필요할 수 있습니다. 실제 앱 실행 및 테스트 결과는 환경에 따라 달라질 수 있습니다.

- [2026년 5월 개발 기능 검증 체크리스트](docs/checklists/2026-05-08-memorybox-verification-checklist.md): iOS·Android 빌드, 캘린더 공유, 오프라인 및 API 오류, 위젯 스냅샷 검증 항목. 체크리스트는 완료된 테스트 결과가 아니라 확인해야 할 시나리오입니다.
- [주요 개발 작업 PR #13](https://github.com/jibongPark/ios_coupleapp/pull/13)

## 관련 저장소

- [MemoryBox 서버](https://github.com/jibongPark/memorybox_server): TypeScript, Express, MongoDB, REST API
- [Android 개발 코드](android_memorybox): 개발 중인 Android 프로젝트
