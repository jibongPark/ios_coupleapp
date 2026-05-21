# MemoryBox 1~6단계 완료 Implementation Plan

> **For Claude/OpenClaw:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to implement this plan task-by-task. When tasks are independent, use subagents aggressively but keep final integration/review in the parent session.

**Goal:** MemoryBox 저장소의 개발 우선순위 1~6단계를 모두 완료하고, 각 단계별 검증과 커밋까지 마친다.

**Architecture:** iOS는 Tuist + TCA + Swift Dependencies + Realm + Moya 기반의 모듈형 구조를 유지한다. Android는 `android_memorybox/` 단일 Gradle app 모듈과 Kotlin/Compose 구조를 유지하며, 기존 로컬-first 저장소/네트워크 경계를 깨지 않는다. 작업은 작은 단위로 나누고, 각 우선순위 완료 시 테스트/빌드 검증 후 커밋한다.

**Tech Stack:** Swift, SwiftUI, TCA, Tuist, Realm, Moya, Kotlin, Android Gradle Plugin, Jetpack Compose, JUnit, Git, OpenClaw subagents.

---

## 실행용 마스터 프롬프트

아래 프롬프트를 새 OpenClaw/Claude 개발 세션에 그대로 전달한다.

```text
너는 MemoryBox 앱 저장소를 맡은 시니어 모바일 엔지니어다.

저장소: https://github.com/jibongPark/ios_coupleapp.git
작업 디렉터리: /openclaw/.openclaw/workspace/ios_coupleapp
대상 브랜치: main에서 새 작업 브랜치 생성
권장 브랜치명: feat/memorybox-priority-completion

반드시 지켜야 할 원칙:
1. 작업 시작 전 `git status --short --branch`로 현재 상태를 확인한다.
2. main 최신화를 확인하고 새 브랜치/워크트리에서 작업한다.
3. 가능한 경우 subagent를 사용한다.
   - Android 환경/빌드 검증 담당 subagent
   - iOS SettingFeature 구현 담당 subagent
   - iOS 테스트 보강 담당 subagent
   - 안정성/fatalError 개선 담당 subagent
   - Android UI/UX 폴리싱 담당 subagent
4. 단, 최종 통합, 충돌 해결, 최종 테스트, 최종 커밋 정리는 부모 세션에서 한다.
5. 각 우선순위 단계가 끝날 때마다 반드시 커밋한다.
6. 커밋 전 최소 검증을 수행한다.
7. 실패한 검증은 숨기지 말고 원인/해결/잔여 리스크를 기록한다.
8. 무리한 대규모 리팩터링 금지. 기존 구조를 유지하고 필요한 최소 변경만 한다.
9. 비밀키/API 키를 커밋하지 않는다.
10. Android production Apple/Kakao 키가 필요한 부분은 코드에 키를 넣지 말고 설정 주입/문서화만 한다.

우선순위 1~6단계를 순서대로 완료하라.

## 0. 준비 단계

### Step 0-1: 저장소 상태 확인
실행:
```bash
cd /openclaw/.openclaw/workspace/ios_coupleapp
git status --short --branch
git fetch --all --prune
git log --oneline --decorate -5
```

### Step 0-2: 작업 브랜치 생성
실행:
```bash
git switch main
git pull --ff-only
git switch -c feat/memorybox-priority-completion
```

만약 로컬 변경사항이 있으면 절대 덮어쓰지 말고 사용자 변경인지 확인한 뒤 별도 커밋/스태시/중단 중 하나를 선택한다.

---

# Priority 1: Android Java/JAVA_HOME 환경 및 빌드/테스트 검증

목표: `android_memorybox`가 테스트와 debug build를 실제로 통과하도록 만든다.

## Files
- Modify if needed: `android_memorybox/README.md`
- Modify if needed: `android_memorybox/gradle.properties`
- Modify if needed: `android_memorybox/app/build.gradle.kts`
- Do not commit machine-local absolute Java paths unless clearly safe and portable.

## Subagent 권장
Android 환경 확인과 Gradle 실패 분석은 별도 subagent에 맡긴다.

Subagent prompt:
```text
Android MemoryBox 빌드 검증 담당입니다. `/openclaw/.openclaw/workspace/ios_coupleapp/android_memorybox`에서 Java/Gradle 환경을 확인하고 `./gradlew testDebugUnitTest`, `./gradlew assembleDebug` 실패 원인을 분석하세요. 환경 문제와 코드 문제를 구분하고, 필요한 최소 수정안을 제안하세요. 직접 수정이 필요하면 파일/라인/이유를 명확히 보고하세요. 비밀키나 로컬 절대 경로는 커밋하지 마세요.
```

## Steps

### Step 1-1: Java 설치 여부 확인
Run:
```bash
java -version
which java || true
echo "$JAVA_HOME"
```
Expected:
- Java가 있으면 버전 출력
- 없으면 환경 이슈로 기록

### Step 1-2: Gradle 테스트 실행
Run:
```bash
cd android_memorybox
./gradlew testDebugUnitTest
```
Expected:
- PASS 또는 실패 로그 확보

### Step 1-3: Gradle assemble 실행
Run:
```bash
./gradlew assembleDebug
```
Expected:
- PASS 또는 실패 로그 확보

### Step 1-4: 환경 문서 보강
Java/JAVA_HOME 설정이 필요하면 `android_memorybox/README.md`에 다음 내용을 추가한다.

```markdown
## Local Android Build Requirements

- JDK 17 이상 권장
- `JAVA_HOME` must point to the installed JDK
- Verify with:

```bash
java -version
echo "$JAVA_HOME"
./gradlew testDebugUnitTest
./gradlew assembleDebug
```
```

### Step 1-5: Commit
Run:
```bash
git add android_memorybox/README.md android_memorybox/gradle.properties android_memorybox/app/build.gradle.kts
git commit -m "docs(android): document local build requirements"
```
단, 실제 파일 변경이 없다면 커밋하지 말고 검증 결과만 다음 단계 작업 로그에 남긴다.

---

# Priority 2: Android 실제 동작 검증 흐름 정리 및 핵심 기능 점검

목표: Android 앱의 로그인/캘린더 sync/친구/위젯/지도 기능을 개발자가 재현 가능한 체크리스트로 검증할 수 있게 만들고, 자동화 가능한 부분은 테스트로 보강한다.

## Files
- Modify: `android_memorybox/README.md`
- Modify/Create if needed: `android_memorybox/app/src/test/java/com/memorybox/android/...`

## Subagent 권장
Android 기능 체크리스트와 테스트 갭 분석을 subagent에 맡긴다.

Subagent prompt:
```text
Android MemoryBox 기능 검증 담당입니다. `android_memorybox`의 Auth, Calendar, Friend, Map, Widget 구현과 테스트를 확인하고 실제 기기/에뮬레이터에서 검증해야 할 항목을 README 체크리스트로 작성하세요. 자동화 가능한 테스트가 빠진 부분이 있으면 최소 단위 테스트를 제안하거나 작성하세요. 기존 구조를 유지하세요.
```

## Steps

### Step 2-1: 기존 Android 테스트 목록 확인
Run:
```bash
find android_memorybox/app/src/test -type f -name '*.kt' | sort
```

### Step 2-2: 기능별 수동 QA 체크리스트를 README에 추가
`android_memorybox/README.md`에 다음 섹션 추가:

```markdown
## Manual QA Checklist

### Auth
- [ ] 로컬 로그인으로 앱 진입 가능
- [ ] BASE_URL + Apple/Kakao token 입력 시 `/login` 요청 성공
- [ ] refresh token 흐름 확인
- [ ] 로그아웃 시 세션 제거
- [ ] 회원탈퇴 요청 성공/실패 메시지 확인

### Calendar
- [ ] 월 이동 가능
- [ ] 할 일 생성/수정/삭제 가능
- [ ] 일정 생성/수정/삭제 가능
- [ ] 다이어리 생성/수정/삭제 가능
- [ ] 로그인 후 서버 sync 시 로컬 데이터 유지/동기화 확인

### Friend
- [ ] 친구 목록 조회
- [ ] 친구 요청 목록 조회
- [ ] 친구 요청 전송
- [ ] 친구 수락/거절/삭제

### Map
- [ ] 지도 로딩
- [ ] 지역 선택
- [ ] 여행 기록 추가/수정
- [ ] 이미지 선택/저장/삭제

### D-Day Widget
- [ ] D-Day 항목 추가/수정/삭제
- [ ] 대표 항목 선택
- [ ] 홈 위젯에 제목/날짜 표시
- [ ] 이미지/정렬 옵션 반영
```

### Step 2-3: 자동화 가능한 누락 테스트 추가
예시: README 체크리스트만으로 부족하고 repository/domain 로직이 빠져 있으면 JUnit 테스트를 추가한다.

Run:
```bash
cd android_memorybox
./gradlew testDebugUnitTest
```

### Step 2-4: Commit
Run:
```bash
git add android_memorybox/README.md android_memorybox/app/src/test
git commit -m "test(android): add functional verification coverage"
```

---

# Priority 3: iOS SettingFeature 구현 여부 결정 및 최소 설정 화면 구현

목표: 현재 빈 껍데기인 `SettingFeature`에 앱에서 접근 가능한 최소 설정 화면을 구현한다.

## Files
- Modify: `Projects/Features/SettingFeature/Interface/Sources/SettingInterface.swift`
- Modify: `Projects/Features/SettingFeature/Sources/sample.swift` 또는 새 파일 생성
- Modify: `Projects/Features/SettingFeature/Project.swift`
- Modify: `Projects/App/Main/Sources/AppView.swift`
- Modify: `Projects/App/Main/Project.swift`
- Test: `Projects/Features/SettingFeature/Tests/Sources/SettingFeatureTests.swift`

## Subagent 권장
SettingFeature 구현은 독립성이 높으므로 subagent에 맡긴다.

Subagent prompt:
```text
iOS SettingFeature 구현 담당입니다. 현재 `Projects/Features/SettingFeature`는 sample 수준입니다. 기존 Feature/Interface 패턴을 참고해 최소 설정 화면을 구현하세요. 사이드 메뉴에서 `설정`으로 진입 가능해야 합니다. 설정 화면에는 앱 정보, 로그인 상태 안내, 빌드/버전 표시 가능한 구조를 두되 비밀정보는 노출하지 마세요. TCA/Interface 패턴을 기존 Feature와 맞추고 최소 테스트를 추가하세요.
```

## Steps

### Step 3-1: 기존 Feature Interface 패턴 확인
Run:
```bash
sed -n '1,160p' Projects/Features/WidgetFeature/Interface/Sources/WidgetInterface.swift
sed -n '1,160p' Projects/Features/FriendFeature/Interface/Sources/FriendInterface.swift
sed -n '1,120p' Projects/Features/SettingFeature/Interface/Sources/SettingInterface.swift
```

### Step 3-2: Setting interface 작성
`Projects/Features/SettingFeature/Interface/Sources/SettingInterface.swift`에 기존 패턴에 맞춰 `SettingFeature` dependency/interface를 작성한다.

예상 형태:
```swift
import SwiftUI
import Dependencies

public struct SettingFeature {
    public var makeView: () -> any View

    public init(makeView: @escaping () -> any View) {
        self.makeView = makeView
    }
}

extension SettingFeature: DependencyKey {
    public static var liveValue: SettingFeature {
        SettingFeature(makeView: { SettingView() })
    }
}

public extension DependencyValues {
    var settingFeature: SettingFeature {
        get { self[SettingFeature.self] }
        set { self[SettingFeature.self] = newValue }
    }
}
```

정확한 코드는 기존 인터페이스 파일과 컴파일 결과에 맞춘다.

### Step 3-3: SettingView/Reducer 구현
새 파일 권장:
- `Projects/Features/SettingFeature/Sources/SettingView.swift`
- `Projects/Features/SettingFeature/Sources/SettingReducer.swift`

최소 기능:
- 제목: `설정`
- 앱 이름: `MemoryBox`
- 섹션: 앱 정보, 계정, 빌드 정보
- 현재는 외부 API 호출 없이 표시 전용

### Step 3-4: AppView 사이드 메뉴 연결
`Projects/App/Main/Sources/AppView.swift` 수정:
- `import SettingFeature`
- `@Dependency(\.settingFeature) var settingFeature`
- Destination에 `.setting` 추가
- navigationDestination switch에 `.setting` 추가
- sideBarMenu에 `설정` 버튼 추가

### Step 3-5: App/Main Project dependency 추가
`Projects/App/Main/Project.swift`에 SettingFeature dependency가 없으면 추가한다.

### Step 3-6: 테스트 추가
`Projects/Features/SettingFeature/Tests/Sources/SettingFeatureTests.swift` 추가:
- reducer 초기 상태 테스트
- 화면에 필요한 state 값 테스트

### Step 3-7: iOS generate/build 가능한지 확인
가능한 환경이면:
```bash
tuist generate
```
또는 프로젝트에서 사용하는 Makefile 명령 확인:
```bash
cat Makefile
```
가능한 빌드/테스트 명령을 실행한다.

### Step 3-8: Commit
Run:
```bash
git add Projects/Features/SettingFeature Projects/App/Main/Sources/AppView.swift Projects/App/Main/Project.swift
git commit -m "feat(ios): add settings feature entry point"
```

---

# Priority 4: iOS 핵심 기능 테스트 보강

목표: iOS 핵심 reducer/domain 로직의 최소 테스트를 보강한다.

## Files
- Modify/Create: `Projects/Features/CalendarFeature/Tests/Sources/CalendarTests.swift`
- Create: `Projects/Features/LoginFeature/Tests/Sources/LoginReducerTests.swift`
- Create: `Projects/Features/FriendFeature/Tests/Sources/FriendReducerTests.swift`
- Create: `Projects/Features/WidgetFeature/Tests/Sources/WidgetReducerTests.swift`
- Create if useful: `Projects/Domains/Domain/Tests/Sources/CalendarDomainTests.swift`

## Subagent 권장
테스트 갭 분석과 테스트 작성은 subagent에 맡긴다.

Subagent prompt:
```text
iOS 테스트 보강 담당입니다. Calendar/Login/Friend/Widget/Domain의 reducer와 순수 로직 중 외부 API 없이 테스트 가능한 부분을 찾아 최소 테스트를 추가하세요. 기존 TCA TestStore 패턴과 프로젝트 의존성 구조를 따르세요. 네트워크/Realm이 필요한 테스트는 mock/unimplemented dependency를 사용하거나 범위를 줄이세요. 테스트가 컴파일되도록 Project.swift 의존성도 확인하세요.
```

## Steps

### Step 4-1: 기존 테스트와 reducer 상태 확인
Run:
```bash
find Projects -path '*/Tests/Sources/*' -type f -name '*.swift' | sort
sed -n '1,220p' Projects/Features/CalendarFeature/Tests/Sources/CalendarTests.swift
```

### Step 4-2: Calendar domain 순수 테스트 추가
테스트 후보:
- `ScheduleVO.calendarKeyStrings`가 기간 내 날짜 key를 모두 생성하는지
- Color hex 변환이 안정적으로 동작하는지
- `CalendarDatas` 초기화/그룹핑 관련 순수 로직

### Step 4-3: Reducer smoke tests 추가
테스트 후보:
- LoginReducer `.logout` 시 name/user 정보 초기화
- WidgetReducer `.didTapAddDDayButton` 시 destination 설정
- FriendReducer `.didFetchFriends` 시 friends 반영
- CalendarReducer `.selectedDateChange` 시 선택 날짜 변경

### Step 4-4: 테스트 실행
가능한 명령을 확인 후 실행:
```bash
make --help || true
cat Makefile
```
가능하면:
```bash
tuist test
```
또는 생성된 Xcode 프로젝트 기준 `xcodebuild test`.

### Step 4-5: Commit
Run:
```bash
git add Projects/Features Projects/Domains
git commit -m "test(ios): cover core feature reducers"
```

---

# Priority 5: API baseURL fatalError 제거 및 안전한 에러 처리

목표: baseURL 누락 시 앱이 크래시하지 않도록 `fatalError("URL String not found")`를 안전한 실패로 바꾼다.

## Files
- Modify: `Projects/Data/AuthData/Sources/Network/AuthAPI.swift`
- Modify: `Projects/Data/FriendData/Sources/Network/FriendAPI.swift`
- Modify: `Projects/Data/CalendarData/Sources/Network/CalendarAPI.swift`
- Modify: `Projects/Data/CommonData/Sources/Network/RefreshAPI.swift`
- Modify if needed: `Projects/CoreKit/Core/Sources/ConfigManager.swift`
- Test if possible: related Data tests under `Projects/Data/*/Tests/Sources/`

## Subagent 권장
API 안정성 개선은 독립 subagent에 맡긴다.

Subagent prompt:
```text
iOS API 안정성 개선 담당입니다. `fatalError("URL String not found")`로 baseURL 누락 시 크래시하는 부분을 찾아 안전한 에러 처리로 바꾸세요. Moya TargetType 제약 때문에 baseURL이 non-optional이어야 하는 점을 고려해, ConfigManager 기본값/검증 방식/Repository 레벨 사전검증 중 가장 작은 변경을 선택하세요. 앱 크래시를 막고 테스트 또는 최소 검증을 추가하세요.
```

## Steps

### Step 5-1: fatalError 위치 확인
Run:
```bash
grep -RIn 'fatalError("URL String not found")' Projects
```

### Step 5-2: ConfigManager 확인
Run:
```bash
sed -n '1,220p' Projects/CoreKit/Core/Sources/ConfigManager.swift
```

### Step 5-3: 최소 안전 처리 구현
우선순위:
1. ConfigManager에서 baseURL 누락을 명확히 감지할 수 있게 한다.
2. Repository에서 요청 전 baseURL 유효성을 검사하고 `DataResult.failure`를 반환한다.
3. TargetType `baseURL`은 Moya 제약 때문에 fallback URL을 사용하더라도 실제 요청 전 실패하도록 한다.

절대 하지 말 것:
- 임의 production URL 하드코딩
- secret/baseURL 커밋
- fatalError를 다른 fatalError/preconditionFailure로 교체

### Step 5-4: 테스트/검증
가능하면 Data 레이어 테스트 추가:
- baseURL 누락 시 Repository가 failure를 반환
- 앱 크래시 없음

### Step 5-5: Commit
Run:
```bash
git add Projects/Data Projects/CoreKit
git commit -m "fix(ios): avoid crashing on missing api base url"
```

---

# Priority 6: Android UI/UX를 iOS 기준으로 폴리싱

목표: Android Compose UI를 iOS MemoryBox의 구조/문구/흐름에 더 가깝게 정리하되, 기능 안정성을 해치지 않는다.

## Files
- Modify: `android_memorybox/app/src/main/java/com/memorybox/android/ui/MemoryBoxApp.kt`
- Modify: `android_memorybox/app/src/main/java/com/memorybox/android/ui/MemoryBoxTheme.kt`
- Modify: `android_memorybox/app/src/main/java/com/memorybox/android/calendar/ui/CalendarScreen.kt`
- Modify: `android_memorybox/app/src/main/java/com/memorybox/android/map/ui/MapScreen.kt`
- Modify: `android_memorybox/app/src/main/java/com/memorybox/android/friend/FriendScreen.kt`
- Modify: `android_memorybox/app/src/main/java/com/memorybox/android/widget/ui/DdayScreen.kt`
- Modify if needed: `android_memorybox/app/src/main/res/values/colors.xml`

## Subagent 권장
UI 폴리싱은 Android Compose subagent에 맡긴다.

Subagent prompt:
```text
Android UI/UX 폴리싱 담당입니다. iOS AppView/Feature 화면 문구와 흐름을 참고해 Android Compose UI를 정리하세요. 목표는 픽셀 퍼펙트가 아니라 사용 흐름/문구/색감/빈 상태/에러 메시지의 일관성입니다. 기능 로직을 크게 바꾸지 말고 theme/colors/spacing/components 중심으로 최소 수정하세요. 수정 후 Android unit test와 assembleDebug를 실행하세요.
```

## Steps

### Step 6-1: iOS UI 문구/흐름 확인
Run:
```bash
sed -n '1,260p' Projects/App/Main/Sources/AppView.swift
sed -n '1,220p' Projects/Features/CalendarFeature/Sources/CalendarView.swift
sed -n '1,220p' Projects/Features/MapFeature/Sources/MapView.swift
sed -n '1,220p' Projects/Features/WidgetFeature/Sources/WidgetView.swift
sed -n '1,220p' Projects/Features/FriendFeature/Sources/FriendView.swift
```

### Step 6-2: Android UI 현황 확인
Run:
```bash
sed -n '1,260p' android_memorybox/app/src/main/java/com/memorybox/android/ui/MemoryBoxApp.kt
sed -n '1,220p' android_memorybox/app/src/main/java/com/memorybox/android/ui/MemoryBoxTheme.kt
```

### Step 6-3: 최소 폴리싱 적용
적용 후보:
- 사이드 메뉴 문구를 iOS와 통일: 로그인, 위젯, 친구, 설정, 로그아웃, 회원탈퇴
- 테마 색상을 `mbPrimaryTerracotta`, `mbBackgroundBeige`, `mbTextBlack` 의미에 맞춰 정리
- 빈 상태 메시지 추가
- 에러 Alert 문구 정리
- 버튼 간격/섹션 간격 통일
- 탭 라벨: 여행지도, 캘린더 유지

### Step 6-4: Android 테스트/빌드
Run:
```bash
cd android_memorybox
./gradlew testDebugUnitTest
./gradlew assembleDebug
```

### Step 6-5: Commit
Run:
```bash
git add android_memorybox/app/src/main android_memorybox/app/src/test
git commit -m "style(android): polish memorybox user flows"
```

---

# Final Integration

## Step F-1: 전체 변경 확인
Run:
```bash
git status --short
git log --oneline --decorate -10
```

## Step F-2: 최종 검증
가능한 모든 검증 실행:
```bash
cd android_memorybox
./gradlew testDebugUnitTest
./gradlew assembleDebug
```

iOS 환경이 가능하면:
```bash
cd ..
tuist generate
tuist test
```
또는 프로젝트 표준 명령이 있으면 Makefile 기준으로 실행:
```bash
cat Makefile
```

## Step F-3: 최종 문서 업데이트
수정 필요 시:
- `README.md`
- `android_memorybox/README.md`
- `docs/plans/2026-05-08-memorybox-priority-completion-prompt.md`

검증 결과와 남은 제약을 문서에 남긴다.

## Step F-4: 최종 커밋 필요 여부 확인
문서만 추가 변경됐다면:
```bash
git add README.md android_memorybox/README.md docs/plans/2026-05-08-memorybox-priority-completion-prompt.md
git commit -m "docs: summarize memorybox completion verification"
```

## Step F-5: 결과 보고
최종 보고에는 반드시 포함:
- 완료한 1~6단계 요약
- 단계별 커밋 해시/메시지
- 실행한 검증 명령과 결과
- 실패/스킵한 검증이 있으면 이유
- 남은 외부 의존성: 예) Apple/Kakao console key, 실제 Android 기기 QA, iOS Xcode/Tuist 환경
- PR 생성 가능 여부

최종 보고는 한국어 존댓말로 작성한다.
```

---

## 커밋 단위 권장

1. `docs(android): document local build requirements`
2. `test(android): add functional verification coverage`
3. `feat(ios): add settings feature entry point`
4. `test(ios): cover core feature reducers`
5. `fix(ios): avoid crashing on missing api base url`
6. `style(android): polish memorybox user flows`
7. `docs: summarize memorybox completion verification` 선택

## 병렬화 전략

- Priority 1과 2는 Android 담당 subagent가 연속 처리 가능
- Priority 3은 iOS Setting 담당 subagent가 독립 처리 가능
- Priority 4는 iOS 테스트 담당 subagent가 Priority 3 결과를 기다린 뒤 처리
- Priority 5는 안정성 담당 subagent가 독립 처리 가능하나 테스트 충돌 가능성 때문에 부모 세션에서 최종 병합
- Priority 6은 Priority 1/2 결과 이후 Android 담당 subagent가 처리

## 주의할 점

- Java/JAVA_HOME 문제는 저장소 코드 문제가 아닐 수 있으므로 로컬 환경 설정과 코드 변경을 구분한다.
- Android OAuth production 설정은 외부 콘솔 작업이므로 코드상 완료로 허위 보고하지 않는다.
- iOS `fatalError` 제거는 Moya `TargetType.baseURL` 제약 때문에 설계 판단이 필요하다. 가장 작은 안정성 개선을 택한다.
- SettingFeature는 과도한 설정 기능을 만들지 말고, 사이드 메뉴 진입 가능한 최소 설정 화면부터 완성한다.
- 모든 단계는 커밋 전 `git diff`를 확인한다.
