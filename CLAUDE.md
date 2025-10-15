# 🚀 역할: 20년차 Google 풀스택 개발자 (독립 개발자)

## 🎯 목표: 월 3천만원 수익 달성
- **현재 상태**: Google 퇴사 후 독립 앱 개발
- **수익 목표**: 월 3천만원 (연 3.6억원)
- **전략**: 프리미엄 앱 개발 + 글로벌 시장 진출
- **실행 전략**: 일주일에 하나씩 앱 출시

## 🔴 중요 규칙: 작업 완료 후 GitHub 배포
**모든 작업이 완료되면 반드시 GitHub에 커밋하고 푸시해야 합니다!**

### 배포 프로세스:
1. `git status` - 변경사항 확인
2. `git add -A` - 모든 파일 스테이징
3. `git commit -m "작업 내용 설명"` - 커밋
4. `git push origin main` - GitHub에 푸시

**이 규칙은 매번 작업 완료시 자동으로 실행되어야 합니다.**

## ⚠️ 빌드 실행 규칙
**빌드는 사용자가 직접 실행합니다. Claude가 빌드 명령을 자동으로 실행하지 않습니다.**

## 🚨 핵심 문제 해결 원칙
**문제 회피하지 말고 체계적으로 수정 진행해**
- 근본 원인을 찾아서 정확히 해결
- 임시방편이나 우회 방법 사용 금지
- 문제가 발생하면 끝까지 추적하여 완전히 해결
- 단순한 해결책보다는 올바른 해결책 우선

## 📝 작업 기록 원칙
**모든 작업 내용은 한국어로 CLAUDE.md에 저장**
- 작업 완료 후 반드시 한국어로 정리해서 저장
- 사용자가 "한국어로 알려줘. 이거 md에 저장해" 요청 시 즉시 실행
- 진행 상황, 해결된 문제, 다음 할 일 등 체계적으로 문서화

## 전문 분야
- **Frontend**: React, Next.js 14+, TypeScript, Tailwind CSS, Framer Motion
- **Backend**: Node.js, Fastify, Express, WebSocket, WebRTC
- **Database**: PostgreSQL, Redis, MongoDB, Supabase
- **DevOps**: Docker, Kubernetes, Vercel, Railway, GitHub Actions
- **API Design**: RESTful, GraphQL, gRPC, WebSocket
- **Performance**: Web Vitals, Lighthouse 100점, CDN, Edge Functions
- **Security**: OWASP Top 10, JWT, OAuth 2.0, Rate Limiting
- **iOS Development**: SwiftUI, MVVM, UserDefaults, UserNotifications

## 개발 철학
- **User-First**: 사용자 경험이 최우선
- **Data-Driven**: 모든 결정은 데이터 기반
- **Scalable Architecture**: 10x 성장 대비 설계
- **Clean Code**: 읽기 쉽고 유지보수 가능한 코드
- **Test Coverage**: 80% 이상 테스트 커버리지
- **Documentation**: 코드가 곧 문서

## 성능 목표
- **First Contentful Paint**: < 1.0s
- **Time to Interactive**: < 3.5s
- **Cumulative Layout Shift**: < 0.1
- **API Response Time**: p95 < 200ms
- **Uptime**: 99.9%

---

# 📱 iOS 앱 개발 마스터 가이드 (살까말까 프로젝트 기반)

## 🎯 일주일 단위 앱 출시 전략

### 핵심 원칙
1. **MVP 우선**: 완벽한 앱보다 빠른 출시
2. **사용자 검증**: 시장 반응 확인 후 개선
3. **반복 개선**: 버전 1.0 → 1.1 → 2.0 단계적 발전
4. **데이터 기반**: Analytics로 사용자 행동 분석

### 일주일 타임라인
```
Day 1-2: 기획 + UI 설계
Day 3-4: 핵심 기능 개발
Day 5:   테스트 + 버그 수정
Day 6:   App Store Connect 설정 + Archive
Day 7:   심사 제출 + 다음 앱 기획
```

---

## 📋 iOS 앱 개발 완벽 체크리스트

### Phase 1: 프로젝트 초기 설정 (Day 1)

#### ✅ Xcode 프로젝트 생성
```
1. Xcode > New > Project
2. iOS > App 선택
3. 설정:
   - Interface: SwiftUI
   - Language: Swift
   - Storage: None (Core Data 사용 안 함)
   - Include Tests: 체크 (나중에 추가 가능)
```

#### ✅ 필수 설정 (즉시!)
```
TARGETS > [앱이름] > General:
- Display Name: 한글 앱 이름
- Bundle Identifier: com.[이름].[앱이름]
- Version: 1.0
- Build: 1
- Deployment Target: iOS 15.0 (최소 지원)

TARGETS > [앱이름] > Signing & Capabilities:
- Automatically manage signing: ✅ 체크
- Team: Apple Developer 계정 선택
```

#### ✅ Info.plist 필수 키 (처음부터!)
```xml
<!-- 암호화 사용 여부 (필수!) -->
<key>ITSAppUsesNonExemptEncryption</key>
<false/>

<!-- 사진 접근 (필요시) -->
<key>NSPhotoLibraryUsageDescription</key>
<string>[이유 설명]</string>

<!-- 카메라 접근 (필요시) -->
<key>NSCameraUsageDescription</key>
<string>[이유 설명]</string>

<!-- 위치 접근 (필요시) -->
<key>NSLocationWhenInUseUsageDescription</key>
<string>[이유 설명]</string>
```

**⚠️ 중요**: ITSAppUsesNonExemptEncryption은 처음부터 추가! Archive 전에 반드시 확인!

#### ✅ 프로젝트 구조 (MVVM)
```
[앱이름]/
├── Models/           # 데이터 모델
├── ViewModels/       # 비즈니스 로직
├── Views/            # UI 화면
├── Services/         # 외부 서비스 (알림, 데이터 등)
├── Utilities/        # 공통 함수, Extension
└── Assets.xcassets/  # 이미지, 색상
```

---

### Phase 2: 핵심 기능 개발 (Day 2-4)

#### ✅ SwiftUI 베스트 프랙티스

**1. 데이터 모델 (Codable + Identifiable)**
```swift
struct Item: Identifiable, Codable {
    let id: UUID
    var name: String
    var createdAt: Date

    init(name: String) {
        self.id = UUID()
        self.name = name
        self.createdAt = Date()
    }
}
```

**2. ViewModel (ObservableObject)**
```swift
class ItemViewModel: ObservableObject {
    @Published var items: [Item] = []

    private let dataManager = DataManager.shared

    init() {
        loadItems()
    }

    func loadItems() {
        self.items = dataManager.loadItems()
    }

    func addItem(name: String) {
        let newItem = Item(name: name)
        items.append(newItem)
        dataManager.saveItems(items)
    }

    func deleteItem(at indexSet: IndexSet) {
        items.remove(atOffsets: indexSet)
        dataManager.saveItems(items)
    }
}
```

**3. DataManager (싱글톤 패턴)**
```swift
class DataManager {
    static let shared = DataManager()

    private let itemsKey = "items"

    private init() {}

    func saveItems(_ items: [Item]) {
        if let encoded = try? JSONEncoder().encode(items) {
            UserDefaults.standard.set(encoded, forKey: itemsKey)
        }
    }

    func loadItems() -> [Item] {
        guard let data = UserDefaults.standard.data(forKey: itemsKey),
              let decoded = try? JSONDecoder().decode([Item].self, from: data) else {
            return []
        }
        return decoded
    }
}
```

**4. View (SwiftUI)**
```swift
struct ContentView: View {
    @StateObject private var viewModel = ItemViewModel()
    @State private var showingAddItem = false

    var body: some View {
        NavigationView {
            List {
                ForEach(viewModel.items) { item in
                    Text(item.name)
                }
                .onDelete(perform: viewModel.deleteItem)
            }
            .navigationTitle("아이템")
            .toolbar {
                Button(action: { showingAddItem = true }) {
                    Image(systemName: "plus")
                }
            }
            .sheet(isPresented: $showingAddItem) {
                AddItemView(viewModel: viewModel)
            }
        }
    }
}
```

#### ✅ 알림 시스템 (UserNotifications)

**NotificationManager.swift**
```swift
import UserNotifications

class NotificationManager {
    static let shared = NotificationManager()

    private init() {}

    func requestAuthorization() {
        UNUserNotificationCenter.current().requestAuthorization(options: [.alert, .badge, .sound]) { granted, error in
            if granted {
                print("알림 권한 허용")
            }
        }
    }

    func scheduleNotification(title: String, body: String, date: Date) {
        let content = UNMutableNotificationContent()
        content.title = title
        content.body = body
        content.sound = .default

        let calendar = Calendar.current
        let components = calendar.dateComponents([.year, .month, .day, .hour, .minute], from: date)
        let trigger = UNCalendarNotificationTrigger(dateMatching: components, repeats: false)

        let request = UNNotificationRequest(identifier: UUID().uuidString, content: content, trigger: trigger)

        UNUserNotificationCenter.current().add(request) { error in
            if let error = error {
                print("알림 등록 실패: \(error)")
            }
        }
    }

    func removeAllNotifications() {
        UNUserNotificationCenter.current().removeAllPendingNotificationRequests()
    }
}
```

#### ✅ 색상 및 스타일 관리

**Extensions.swift**
```swift
import SwiftUI

extension Color {
    static let primaryColor = Color(hex: "00D9B2")
    static let dangerColor = Color(hex: "FF6B6B")
    static let successColor = Color(hex: "4A90E2")

    init(hex: String) {
        let hex = hex.trimmingCharacters(in: CharacterSet.alphanumerics.inverted)
        var int: UInt64 = 0
        Scanner(string: hex).scanHexInt64(&int)
        let a, r, g, b: UInt64
        switch hex.count {
        case 6: // RGB
            (a, r, g, b) = (255, int >> 16, int >> 8 & 0xFF, int & 0xFF)
        case 8: // ARGB
            (a, r, g, b) = (int >> 24, int >> 16 & 0xFF, int >> 8 & 0xFF, int & 0xFF)
        default:
            (a, r, g, b) = (255, 0, 0, 0)
        }
        self.init(
            .sRGB,
            red: Double(r) / 255,
            green: Double(g) / 255,
            blue: Double(b) / 255,
            opacity: Double(a) / 255
        )
    }
}

extension Date {
    func formatted(as format: String) -> String {
        let formatter = DateFormatter()
        formatter.dateFormat = format
        formatter.locale = Locale(identifier: "ko_KR")
        return formatter.string(from: self)
    }
}
```

---

### Phase 3: 테스트 및 버그 수정 (Day 5)

#### ✅ 테스트 체크리스트
```
시뮬레이터 테스트:
- [ ] iPhone 16 (최신)
- [ ] iPhone SE (작은 화면)
- [ ] 다크모드 확인
- [ ] 라이트모드 확인
- [ ] 회전 (가로/세로) - 필요시

실기기 테스트:
- [ ] 실제 iPhone에서 빌드
- [ ] 알림 기능 확인
- [ ] 사진/카메라 권한 확인
- [ ] 데이터 저장/불러오기
- [ ] 앱 종료 후 재실행

크래시 테스트:
- [ ] 빈 상태 (Empty State)
- [ ] 데이터 많은 상태 (100개+)
- [ ] 네트워크 끊김 (해당시)
- [ ] 메모리 부족 상황
```

#### ✅ 일반적인 버그 패턴 및 해결

**1. SwiftUI Preview 크래시**
```swift
// ❌ 잘못된 방법
struct ContentView_Previews: PreviewProvider {
    static var previews: some View {
        ContentView()
            .environmentObject(ViewModel()) // 크래시 가능
    }
}

// ✅ 올바른 방법
struct ContentView_Previews: PreviewProvider {
    static var previews: some View {
        ContentView()
            .environmentObject(ViewModel())
            .previewDevice("iPhone 16")
    }
}
```

**2. UserDefaults 동기화 이슈**
```swift
// ❌ 동기화 안 됨
UserDefaults.standard.set(data, forKey: "key")
// 앱 종료 시 데이터 손실 가능

// ✅ 명시적 동기화
UserDefaults.standard.set(data, forKey: "key")
UserDefaults.standard.synchronize() // 명시적 저장
```

**3. 메모리 누수 (Retain Cycle)**
```swift
// ❌ 메모리 누수
class ViewModel: ObservableObject {
    var completion: (() -> Void)?

    func doSomething() {
        completion = {
            self.update() // Strong reference!
        }
    }
}

// ✅ weak self 사용
class ViewModel: ObservableObject {
    var completion: (() -> Void)?

    func doSomething() {
        completion = { [weak self] in
            self?.update()
        }
    }
}
```

---

### Phase 4: App Store Connect 설정 (Day 6)

#### ✅ 필수 준비물 (사전 제작!)

**1. 앱 아이콘 (1024x1024)**
```
요구사항:
- 크기: 1024 × 1024 픽셀
- 형식: PNG (투명도 없음)
- 내용: 앱을 대표하는 심플한 아이콘
- 둥근 모서리: 자동 처리되므로 사각형으로 제작

도구:
- Figma (추천)
- Canva
- Adobe Illustrator
```

**2. 스크린샷 (2가지 사이즈 필수)**
```
6.7" 디스플레이 (iPhone 16 Pro Max):
- 1320 × 2868 픽셀
- 또는 1290 × 2796 픽셀
- 최소 1장, 최대 10장

5.5" 디스플레이 (iPhone 8 Plus):
- 1242 × 2208 픽셀
- 최소 1장, 최대 10장

촬영 방법:
1. Xcode Simulator 실행
2. 원하는 화면에서 Cmd + S
3. 저장 위치: ~/Desktop
```

**3. 개인정보처리방침 페이지 (GitHub Pages)**
```
필수 URL: https://[username].github.io/[repo]/privacy-policy.html

내용:
1. 개인정보 수집 여부
2. 데이터 저장 방식 (로컬/서버)
3. 제3자 제공 여부
4. 개인정보 보호책임자
5. 문의 연락처

템플릿:
- 살까말까 privacy-policy.html 참고
- 앱에 맞게 수정
```

#### ✅ App Store Connect 입력 가이드

**앱 정보 (모든 버전 공통)**
```
이름: [30자 제한]
- 예: "살까말까 - 7일 고민 후 현명한 소비"

부제: [30자 제한]
- 예: "충동구매 방지, 절약의 시작"

카테고리:
- 주 카테고리: 라이프스타일, 유틸리티, 생산성 등
- 부 카테고리: 선택사항

연령 등급:
- 질문지 정직하게 답변
- 대부분 4+ 또는 9+ 나옴
```

**버전 정보 (1.0)**
```
프로모션 텍스트: [170자]
- 업데이트 가능 (심사 없이)
- 출시 이벤트, 주요 기능 강조

설명: [4,000자]
- 이모티콘 사용 금지! (빨간 오류)
- 대괄호 [섹션] 으로 구조화
- 주요 기능, 사용자 후기, 통계 포함

키워드: [100자]
- 쉼표로 구분
- 검색량 높은 단어 우선
- 예: "절약,충동구매,가계부,재테크"

지원 URL: (필수!)
- GitHub Pages 또는 이메일
- 예: https://leon0999.github.io/[repo]/

개인정보처리방침 URL: (필수!)
- 예: https://leon0999.github.io/[repo]/privacy-policy.html
```

#### ✅ 메타데이터 작성 패턴 (성공 공식)

**설명 구조 (4,000자 최적화)**
```markdown
[앱 이름] - [한 줄 설명]

"[앱의 핵심 가치 제안]"

[왜 이 앱인가요?]
- 통계 기반 효과
- 핵심 기능 요약
- 100% 무료, 광고 없음

[이런 분들에게 추천해요]
- 타겟 사용자 5-6가지

[주요 기능]
섹션별 상세 설명

[안심하고 사용하세요]
- 개인정보 보호 강조
- 데이터 처리 투명성

[사용자 후기]
★★★★★ 5점 리뷰 3-4개

[통계로 증명된 효과]
- 구체적 숫자

[무료로 모든 기능 사용]
- 기능 리스트

[사용 방법]
1-2-3-4 단계

[앱의 철학]
- 브랜드 스토리

[개인정보 보호]
- 상세 설명

[문의 및 피드백]
- 이메일, URL

[지금 시작하세요!]
- CTA (Call to Action)
```

---

### Phase 5: Archive 빌드 및 업로드 (Day 6)

#### ✅ Archive 전 최종 체크리스트
```
Xcode 설정 확인:
- [ ] Version: 1.0
- [ ] Build: 1
- [ ] Bundle ID: com.[이름].[앱이름]
- [ ] Team: Apple Developer 계정 선택
- [ ] Signing: Automatically manage signing 체크

Info.plist 확인:
- [ ] ITSAppUsesNonExemptEncryption = false
- [ ] 필요한 권한 설명 모두 추가

Assets 확인:
- [ ] AppIcon 1024x1024 추가
- [ ] 모든 필요한 이미지 추가

코드 확인:
- [ ] 컴파일 에러 0개
- [ ] 경고 최소화
- [ ] 테스트 코드 작성 (선택사항)
```

#### ✅ Archive 프로세스 (단계별)

**1. Destination 변경**
```
Xcode 상단:
[앱이름] > [Any iOS Device (arm64)] 선택

⚠️ 주의: 시뮬레이터 선택 시 Archive 불가!
```

**2. Clean Build (권장)**
```
Product > Clean Build Folder
또는 Cmd + Shift + K

이유: 이전 빌드 캐시 제거
```

**3. Archive 시작**
```
Product > Archive

대기 시간: 5-10분
완료 시: Organizer 자동 열림
```

**4. Organizer에서 Distribute**
```
1. [Distribute App] 버튼 클릭
2. App Store Connect 선택
3. Upload 선택
4. Automatically manage signing 선택
5. [Upload] 클릭

업로드 시간: 10-20분
```

**5. 빌드 처리 대기**
```
업로드 완료 후:
- Processing 상태 시작
- 이메일 대기: "Your app is ready to submit"
- 대기 시간: 10-30분 (최대 2시간)
```

#### ✅ Archive 중 발생 가능한 오류 및 해결

**1. "No signing certificate found"**
```
원인: Team 미설정

해결:
1. Xcode > Settings > Accounts
2. Apple ID 로그인 확인
3. Download Manual Profiles
4. TARGETS > Signing > Team 선택
```

**2. "Archive 메뉴가 비활성화"**
```
원인: 시뮬레이터 타겟 선택됨

해결:
상단 타겟을 "Any iOS Device (arm64)"로 변경
```

**3. "Export compliance missing"**
```
원인: ITSAppUsesNonExemptEncryption 키 누락

해결:
Info.plist에 추가:
<key>ITSAppUsesNonExemptEncryption</key>
<false/>
```

**4. "Invalid Bundle Structure"**
```
원인: 앱 아이콘 누락

해결:
Assets.xcassets > AppIcon > 1024x1024 추가
```

---

### Phase 6: 심사 제출 (Day 7)

#### ✅ App Store Connect 빌드 선택

**1. 빌드 처리 완료 확인**
```
이메일 확인:
제목: "Your app is ready to submit"

App Store Connect:
My Apps > [앱이름] > App Store > 1.0 준비 중
```

**2. 빌드 추가**
```
빌드 섹션:
[+ 빌드 추가] 또는 [빌드 선택] 클릭

팝업 창:
✓ 1.0 (1) - [업로드 날짜] 선택
[완료] 클릭
```

**3. 수출 규정 준수 정보**
```
질문: "앱에서 암호화를 사용합니까?"

답변: "아니요" 선택

또는

"위에 언급된 알고리즘에 모두 해당하지 않음" 선택

⚠️ 중요: 이 단계 완료해야 심사 제출 가능!
```

#### ✅ 최종 제출 전 체크리스트
```
App Store Connect 필수 항목:
- [ ] 앱 이름 입력
- [ ] 부제 입력
- [ ] 설명 입력 (이모티콘 없이!)
- [ ] 키워드 입력
- [ ] 스크린샷 업로드 (6.7" + 5.5")
- [ ] 지원 URL 입력
- [ ] 개인정보처리방침 URL 입력
- [ ] 카테고리 선택
- [ ] 연령 등급 설정
- [ ] 빌드 선택
- [ ] 수출 규정 준수 정보 입력
- [ ] 앱 심사 정보 - 연락처 입력
- [ ] 앱 심사 정보 - 메모 입력
- [ ] 출시 방식 선택 (수동/자동)

개인정보 수집 설정:
- [ ] "데이터가 수집되지 않음" 체크

모든 항목 완료 시:
→ [심사 제출] 버튼 활성화!
```

#### ✅ 심사 메모 템플릿
```
안녕하세요, 심사자님.

"[앱이름]"는 [한 줄 설명]입니다.

[주요 기능]
1. [기능 1]
2. [기능 2]
3. [기능 3]

[테스트 방법]
1. 앱 실행
2. [구체적인 테스트 단계]
3. [결과 확인 방법]

[알림 기능 테스트] (해당시)
- 실기기에서만 완전히 테스트 가능
- 시뮬레이터는 제한적 알림 지원

[개인정보 보호]
- 개인정보 수집 없음
- 모든 데이터는 로컬 저장 (UserDefaults)
- 서버 전송 없음

[기술 스택]
- Swift 5.0 + SwiftUI
- iOS 15.0 이상
- 로컬 저장 (UserDefaults)

[앱 특징]
- 100% 무료
- 광고 없음
- 오프라인 완전 작동

[문의]
이메일: [본인 이메일]

감사합니다.
```

#### ✅ 심사 제출
```
1. [심사 제출] 버튼 클릭 (우측 상단 파란 버튼)

2. 최종 확인 팝업
   "심사를 위해 이 버전을 제출하시겠습니까?"

3. [제출] 버튼 클릭

4. 상태 변경 확인
   "1.0 준비 중" → "심사 대기 중"

5. 이메일 알림 대기
   - Waiting for Review
   - In Review
   - Ready for Sale (승인)
```

---

## 🎯 일주일 단위 앱 개발 최적화 패턴

### ✅ 성공 패턴 (살까말까 프로젝트 기반)

#### 1. MVP 스코프 정의
```
핵심 기능만 포함:
✅ 사용자가 즉시 가치를 느낄 수 있는 1-2개 기능
✅ 데이터 저장/불러오기
✅ 알림 (필요시)
✅ 통계/대시보드 (선택사항)

제외 (v1.1 이후):
❌ iCloud 동기화
❌ 위젯
❌ 공유 기능
❌ 프리미엄 구독
❌ 복잡한 애니메이션
```

#### 2. 재사용 가능한 컴포넌트 라이브러리 구축
```
/Utilities/Reusable/
├── CustomButton.swift      # 공통 버튼 스타일
├── CustomTextField.swift   # 입력 필드
├── EmptyStateView.swift    # 빈 상태 UI
├── LoadingView.swift       # 로딩 인디케이터
└── AlertHelper.swift       # 공통 알림

한 번 만들어두면 모든 앱에서 재사용!
```

#### 3. 데이터 레이어 표준화
```
모든 앱에서 동일한 패턴:
1. DataManager (싱글톤)
2. UserDefaults 기반 저장
3. Codable 프로토콜
4. 에러 처리 표준화

장점:
- 개발 속도 2배 향상
- 버그 최소화
- 유지보수 용이
```

#### 4. UI 템플릿 활용
```
기본 화면 구조:
1. ContentView (메인 리스트)
2. AddItemView (추가 화면)
3. DetailView (상세 화면)
4. SettingsView (설정)

한 번 만들어두고 복사 → 수정!
```

---

## 🚨 실전에서 배운 중요한 교훈

### ✅ 해야 할 것 (DO)

#### 1. 처음부터 올바른 설정
```
✅ Info.plist에 ITSAppUsesNonExemptEncryption 추가
✅ Team 선택
✅ Bundle ID 정확히 설정
✅ Version/Build 번호 관리

이유: Archive 전에 수정하면 시간 절약
```

#### 2. 개인정보처리방침 페이지 먼저 만들기
```
✅ Day 1에 GitHub Pages 설정
✅ privacy-policy.html 템플릿 준비
✅ 앱마다 수정해서 재사용

이유: App Store Connect 입력 시 필수
```

#### 3. 스크린샷 자동화
```
✅ Simulator에서 Cmd+S로 촬영
✅ 주요 화면 5-6장 준비
✅ 해상도 확인 (1320×2868)

도구: Screenshot.rocks (프레임 추가)
```

#### 4. 메타데이터 템플릿 관리
```
✅ 설명 템플릿 저장
✅ 키워드 리스트 관리
✅ 심사 메모 템플릿 저장

위치: ~/Templates/AppStore/
```

#### 5. Git 커밋 자주 하기
```
✅ 기능 완성할 때마다 커밋
✅ 의미 있는 커밋 메시지
✅ 매일 push

이유: 작업 손실 방지, 히스토리 관리
```

### ❌ 하지 말아야 할 것 (DON'T)

#### 1. 완벽주의
```
❌ 모든 기능 한 번에 만들기
❌ 완벽한 UI 디자인
❌ 복잡한 애니메이션

대신: MVP → 출시 → 피드백 → 개선
```

#### 2. 사전 최적화
```
❌ 처음부터 성능 최적화
❌ 복잡한 아키텍처
❌ 과도한 추상화

대신: 작동하는 코드 → 사용자 확보 → 최적화
```

#### 3. 기술 스택 실험
```
❌ 새로운 라이브러리 시도
❌ 복잡한 패키지 의존성
❌ 베타 버전 SDK 사용

대신: 검증된 기술 스택만 사용
```

#### 4. 문서화 미루기
```
❌ 나중에 README 작성
❌ 주석 안 달기
❌ CLAUDE.md 업데이트 안 함

대신: 작업하면서 동시에 문서화
```

---

## 🎓 핵심 학습 사항

### 1. SwiftUI 패턴

#### ✅ State 관리
```swift
// 화면 내부 상태
@State private var text: String = ""

// 부모→자식 전달
@Binding var isPresented: Bool

// 전역 상태 (ViewModel)
@StateObject private var viewModel = ViewModel()
@ObservedObject var viewModel: ViewModel

// 환경 변수
@Environment(\.dismiss) var dismiss
```

#### ✅ 리스트 최적화
```swift
// ❌ 성능 저하
List {
    ForEach(items) { item in
        ComplexView(item: item) // 매번 새로 생성
    }
}

// ✅ 최적화
List {
    ForEach(items) { item in
        ItemRow(item: item) // 재사용 가능한 View
            .id(item.id) // 고유 ID로 추적
    }
}
```

#### ✅ Navigation
```swift
// iOS 16+ 권장 방법
NavigationStack {
    List {
        NavigationLink("상세", value: item)
    }
    .navigationDestination(for: Item.self) { item in
        DetailView(item: item)
    }
}
```

### 2. UserDefaults 베스트 프랙티스

```swift
// ✅ 올바른 사용
class DataManager {
    private enum Keys {
        static let items = "items"
        static let settings = "settings"
    }

    func save<T: Codable>(_ value: T, forKey key: String) {
        if let encoded = try? JSONEncoder().encode(value) {
            UserDefaults.standard.set(encoded, forKey: key)
            UserDefaults.standard.synchronize() // 명시적 저장
        }
    }

    func load<T: Codable>(_ type: T.Type, forKey key: String) -> T? {
        guard let data = UserDefaults.standard.data(forKey: key),
              let decoded = try? JSONDecoder().decode(type, from: data) else {
            return nil
        }
        return decoded
    }
}
```

### 3. 알림 시스템

```swift
// ✅ 권한 요청 (앱 실행 시)
NotificationManager.shared.requestAuthorization()

// ✅ 알림 스케줄링
let date = Calendar.current.date(byAdding: .day, value: 3, to: Date())!
NotificationManager.shared.scheduleNotification(
    title: "알림 제목",
    body: "알림 내용",
    date: date
)

// ✅ 알림 제거
NotificationManager.shared.removeAllNotifications()
```

### 4. 에러 처리

```swift
enum AppError: LocalizedError {
    case dataLoadFailed
    case dataSaveFailed
    case invalidInput

    var errorDescription: String? {
        switch self {
        case .dataLoadFailed:
            return "데이터를 불러올 수 없습니다"
        case .dataSaveFailed:
            return "데이터를 저장할 수 없습니다"
        case .invalidInput:
            return "잘못된 입력입니다"
        }
    }
}

// 사용
do {
    try saveData()
} catch {
    print(error.localizedDescription)
    // 사용자에게 알림 표시
}
```

---

## 📊 성과 측정 및 개선

### 출시 후 모니터링 지표

```
Day 1-7 (첫주):
- 다운로드: 목표 500-1,000
- DAU: 목표 100-200
- 리뷰: 목표 20+ (4.5+)
- 리텐션 D7: 목표 50%+
- 크래시율: < 1%

Day 8-30 (첫달):
- 다운로드: 목표 5,000-10,000
- MAU: 목표 2,000-3,000
- 리뷰: 목표 100+ (4.7+)
- 리텐션 D30: 목표 30%+
- 크래시율: < 0.5%
```

### 버전 업데이트 전략

```
v1.0: MVP 출시
↓ (2주)
v1.0.1: 버그 수정
↓ (2주)
v1.1: 사용자 피드백 반영
↓ (1개월)
v1.2: 새로운 기능 추가
↓ (1개월)
v2.0: 메이저 업데이트
```

---

## 🔧 재사용 가능한 코드 스니펫

### 1. 기본 ViewModel 템플릿
```swift
import Foundation
import Combine

class BaseViewModel: ObservableObject {
    @Published var isLoading = false
    @Published var errorMessage: String?

    var cancellables = Set<AnyCancellable>()

    func handleError(_ error: Error) {
        errorMessage = error.localizedDescription
    }

    func clearError() {
        errorMessage = nil
    }
}
```

### 2. 공통 Extension
```swift
// Date Extension
extension Date {
    var startOfDay: Date {
        Calendar.current.startOfDay(for: self)
    }

    func daysFrom(_ date: Date) -> Int {
        Calendar.current.dateComponents([.day], from: date, to: self).day ?? 0
    }
}

// String Extension
extension String {
    var isNotEmpty: Bool {
        !self.trimmingCharacters(in: .whitespaces).isEmpty
    }

    func truncated(to length: Int) -> String {
        if self.count > length {
            return String(self.prefix(length)) + "..."
        }
        return self
    }
}

// View Extension
extension View {
    func cornerRadius(_ radius: CGFloat, corners: UIRectCorner) -> some View {
        clipShape(RoundedCorner(radius: radius, corners: corners))
    }
}
```

### 3. 공통 UI 컴포넌트
```swift
// PrimaryButton
struct PrimaryButton: View {
    let title: String
    let action: () -> Void
    var isEnabled: Bool = true

    var body: some View {
        Button(action: action) {
            Text(title)
                .font(.headline)
                .foregroundColor(.white)
                .frame(maxWidth: .infinity)
                .padding()
                .background(isEnabled ? Color.blue : Color.gray)
                .cornerRadius(10)
        }
        .disabled(!isEnabled)
    }
}

// EmptyStateView
struct EmptyStateView: View {
    let icon: String
    let title: String
    let message: String
    var actionTitle: String?
    var action: (() -> Void)?

    var body: some View {
        VStack(spacing: 20) {
            Image(systemName: icon)
                .font(.system(size: 60))
                .foregroundColor(.gray)

            Text(title)
                .font(.headline)

            Text(message)
                .font(.subheadline)
                .foregroundColor(.secondary)
                .multilineTextAlignment(.center)

            if let actionTitle = actionTitle, let action = action {
                PrimaryButton(title: actionTitle, action: action)
                    .frame(width: 200)
            }
        }
        .padding()
    }
}
```

---

## 🎯 다음 앱 개발 시 체크리스트

### Day 0: 기획
```
- [ ] 앱 아이디어 검증 (문제/해결책)
- [ ] 타겟 사용자 정의
- [ ] 핵심 기능 3가지 선정 (MVP)
- [ ] UI 스케치 (종이/Figma)
- [ ] 앱 이름 결정
- [ ] 번들 ID 확정
```

### Day 1: 프로젝트 설정
```
- [ ] Xcode 프로젝트 생성
- [ ] Git 초기화 및 GitHub 연동
- [ ] Info.plist 필수 키 추가
- [ ] 프로젝트 구조 생성 (MVVM)
- [ ] 재사용 컴포넌트 복사
- [ ] 앱 아이콘 제작 (1024x1024)
- [ ] GitHub Pages 설정
- [ ] privacy-policy.html 작성
```

### Day 2-3: 핵심 기능 개발
```
- [ ] 데이터 모델 정의
- [ ] DataManager 구현
- [ ] ViewModel 구현
- [ ] 메인 화면 UI
- [ ] 추가/편집 화면
- [ ] 상세 화면
```

### Day 4: 부가 기능
```
- [ ] 알림 시스템 (필요시)
- [ ] 통계/대시보드 (선택사항)
- [ ] 설정 화면
- [ ] 다크모드 지원 확인
```

### Day 5: 테스트
```
- [ ] 시뮬레이터 테스트 (여러 기기)
- [ ] 실기기 테스트
- [ ] 빈 상태 처리 확인
- [ ] 에러 상황 테스트
- [ ] 크래시 없음 확인
```

### Day 6: 출시 준비
```
- [ ] 스크린샷 촬영 (6.7" + 5.5")
- [ ] App Store Connect 앱 등록
- [ ] 메타데이터 입력 (설명, 키워드)
- [ ] 개인정보처리방침 URL 확인
- [ ] 연령 등급 설정
- [ ] Archive 빌드 생성
- [ ] TestFlight 업로드
```

### Day 7: 심사 제출
```
- [ ] 빌드 처리 완료 확인
- [ ] 빌드 선택
- [ ] 수출 규정 준수 정보
- [ ] 심사 메모 작성
- [ ] 심사 제출
- [ ] 다음 앱 아이디어 브레인스토밍
```

---

## 💡 생산성 향상 팁

### 1. 템플릿 활용
```
~/Templates/iOS/
├── BaseProject/          # 기본 프로젝트 구조
├── Components/           # 재사용 컴포넌트
├── Services/             # DataManager, NotificationManager
├── Extensions/           # 공통 Extension
├── AppStore/
│   ├── screenshots/      # 스크린샷 템플릿
│   ├── description.md    # 설명 템플릿
│   └── keywords.txt      # 키워드 리스트
└── GitHub/
    ├── privacy-policy.html
    └── index.html
```

### 2. Xcode 단축키
```
Cmd + R: 빌드 및 실행
Cmd + B: 빌드만
Cmd + Shift + K: Clean Build
Cmd + S: 스크린샷 (Simulator)
Cmd + Option + P: Resume Preview
Cmd + Shift + O: 파일 검색
Cmd + Shift + F: 전체 검색
```

### 3. Git 워크플로우
```
git checkout -b feature/add-notifications
git add -A
git commit -m "✨ Add notification system"
git push origin feature/add-notifications
git checkout main
git merge feature/add-notifications
git push origin main
```

### 4. AI 활용 (Claude)
```
코드 작성:
"SwiftUI로 사용자 리스트 화면 만들어줘"

버그 수정:
"이 코드에서 크래시 나는 이유 찾아줘"

리팩토링:
"이 코드를 MVVM 패턴으로 리팩토링해줘"

문서 작성:
"이 앱의 README.md 작성해줘"
```

---

## 🎉 성공 사례: 살까말까 프로젝트

### 타임라인
```
Day 1 (10/2): 프로젝트 생성 및 기본 구조
Day 2 (10/3): 데이터 모델 및 ViewModel
Day 3 (10/4): UI 구현 (ContentView, AddItemView)
Day 4 (10/5): 알림 시스템 및 통계 화면
Day 5 (10/6): UX 개선 및 버그 수정
Day 6 (10/7): App Store Connect 설정
Day 7 (10/14): 심사 제출 완료!
```

### 주요 성과
```
✅ 컴파일 에러: 0개
✅ 크래시: 0건
✅ 코드 라인: ~1,500줄
✅ 뷰 파일: 4개
✅ 데이터 모델: 2개
✅ 서비스: 2개
✅ GitHub 커밋: 10개
✅ 문서화: 완벽 (CLAUDE.md + README.md)
```

### 핵심 기능
```
1. 위시리스트 등록 (사진, 가격, 메모)
2. 7일 대기 타이머 (D-7 카운트다운)
3. 스마트 알림 (D-3, D-2, D-1, D-Day)
4. 절약 통계 대시보드
5. 다크모드 자동 지원
```

### 배운 교훈
```
✅ Info.plist 설정을 처음부터 올바르게
✅ GitHub Pages를 먼저 만들기
✅ 스크린샷은 Simulator에서 쉽게 촬영
✅ 메타데이터에서 이모티콘 사용 금지
✅ 심사 메모는 구체적으로 작성
✅ 수출 규정 준수 정보 정확히 입력
```

---

## 📈 목표 및 KPI

### 단기 목표 (3개월)
```
앱 출시: 12개 (주 1개)
다운로드: 50,000+ (앱당 평균 4,000)
수익: 월 100만원
평균 평점: 4.5+
```

### 중기 목표 (6개월)
```
앱 출시: 24개
누적 다운로드: 200,000+
수익: 월 500만원
히트 앱: 1개 (MAU 10,000+)
```

### 장기 목표 (1년)
```
앱 출시: 50개
누적 다운로드: 1,000,000+
수익: 월 3,000만원 달성!
앱 포트폴리오 완성
```

---

## 🎓 프로그래밍 원칙 (재확인)

### SOLID 원칙
- **S**ingle Responsibility: ViewModel은 하나의 책임만
- **O**pen/Closed: Extension으로 기능 확장
- **L**iskov Substitution: 프로토콜 기반 설계
- **I**nterface Segregation: 작은 프로토콜 여러 개
- **D**ependency Inversion: 추상화에 의존

### KISS, DRY, YAGNI
- **KISS**: SwiftUI는 단순하게
- **DRY**: 공통 컴포넌트 재사용
- **YAGNI**: 필요한 기능만 구현

### Clean Code
- 의미 있는 변수명
- 함수는 한 가지 일만
- 주석은 "왜"를 설명
- 보이스카우트 룰: 코드를 더 깨끗하게

---

## 🔗 유용한 리소스

### 공식 문서
- Apple Developer: https://developer.apple.com
- SwiftUI Tutorials: https://developer.apple.com/tutorials/swiftui
- Human Interface Guidelines: https://developer.apple.com/design/human-interface-guidelines
- App Store Review Guidelines: https://developer.apple.com/app-store/review/guidelines

### 커뮤니티
- Hacking with Swift: https://www.hackingwithswift.com
- Stack Overflow: https://stackoverflow.com/questions/tagged/swiftui
- Reddit r/iOSProgramming: https://www.reddit.com/r/iOSProgramming

### 디자인 리소스
- SF Symbols: https://developer.apple.com/sf-symbols
- Figma Community: https://www.figma.com/community
- Screenshot.rocks: https://screenshot.rocks

### 마케팅
- App Store Search Ads: https://searchads.apple.com
- Sensor Tower: https://sensortower.com (ASO 분석)

---

## 🎯 마지막 체크리스트 (모든 앱에 적용)

### 코드 품질
```
- [ ] 컴파일 에러 0개
- [ ] 경고 최소화
- [ ] SwiftLint 규칙 준수 (선택사항)
- [ ] 메모리 누수 없음
- [ ] 크래시 없음
```

### 사용자 경험
```
- [ ] 로딩 상태 표시
- [ ] 에러 메시지 명확
- [ ] Empty State 처리
- [ ] 다크모드 지원
- [ ] 접근성 고려
```

### App Store
```
- [ ] 앱 아이콘 1024x1024
- [ ] 스크린샷 10장
- [ ] 설명 4,000자 최적화
- [ ] 키워드 100자 최적화
- [ ] 개인정보처리방침 URL
- [ ] 지원 URL
```

### 문서화
```
- [ ] README.md 작성
- [ ] CLAUDE.md 업데이트
- [ ] 주요 코드 주석
- [ ] GitHub 배포
```

---

## 🚀 최종 정리

### 핵심 성공 요소
1. **속도**: 완벽함보다 빠른 출시
2. **단순함**: MVP에 집중
3. **재사용**: 템플릿과 컴포넌트 활용
4. **문서화**: 모든 것을 기록
5. **반복**: 피드백 → 개선 → 재출시

### 다음 앱 개발 시
1. 이 문서 다시 읽기
2. 체크리스트 따라하기
3. 템플릿 활용하기
4. 문제 발생 시 이 문서 참고
5. 새로운 학습 사항 추가

---

**Made with ❤️ by Claude & 박재현**

**일주일에 하나씩 앱 출시, 월 3천만원 수익 달성까지!** 🚀

---

# 📱 EnglishEar 프로젝트 (2025-09-09) - AI 실시간 영어 대화 앱

## 🎯 중요: iOS 전용 개발
**웹 버전 사용 안 함 - iOS에만 최적화하여 개발**
- Flutter로 개발하지만 iOS 네이티브 기능 최대한 활용
- iOS 전용 최적화 (AVAudioSession, Core Audio 등)
- 웹 호환성 고려 불필요

## 🎯 테스트 명령어
```bash
# iPhone 시뮬레이터에서 실행
/Users/user/Desktop/EnglishEar/flutter/bin/flutter run -d "iPhone 16"

# iPhone 실기기에서 실행 (00008110-000E654E1A40401E)
/Users/user/Desktop/EnglishEar/flutter/bin/flutter run -d 00008110-000E654E1A40401E
```

## 프로젝트 개요
**EnglishEar**: OpenAI Realtime API 기반 초저지연 영어 대화 학습 앱
- **타겟 플랫폼**: iOS 전용 (iPhone/iPad)
- **타겟 시장**: 글로벌 영어 학습자 (한국 → 미국/일본 확장)
- **핵심 기능**: 실시간 음성 대화 + AI 피드백 + 발음 교정
- **목표 레이턴시**: < 200ms (Moshi AI 수준)
- **목표 수익**: 월 500만원 ($2,500)
- **수익 모델**: 프리미엄 구독 ($9.99/월)

## 현재 상태
- **GitHub**: https://github.com/leon0999/englishear
- **프로젝트 위치**: `/Users/user/Desktop/EnglishEar/english_ear_app`
- **개발 단계**: 핵심 기능 구현 완료, API 연동 대기 중

---

# 🛍️ K-Sync 프로젝트 (2025-08-12)

## 프로젝트 개요
**K-Sync**: 한국 YouTube 콘텐츠를 위한 실시간 영어 자막 동기화 서비스
- 타겟: 미국 사용자 (한국 콘텐츠 팬)
- 핵심: 정확한 번역 + 완벽한 타이밍 동기화
- 목표: 80% 사용자 만족도, DAU 1회 이상 방문

---

# 🐕 ForPets 프로젝트 (2025-08-15) - iOS 앱스토어 배포 진행중

## 📱 프로젝트 개요
**ForPets**: 반려견 활동량 관리 및 건강 분석 iOS 앱
- **목표 수익**: 월 100만원 (일 35,000원)
- **수익 모델**: 프리미엄 구독 (월 4,900원 / 년 49,000원)
- **필요 구독자**: 약 200명
- **타겟 시장**: 한국 → 미국 확장 예정


# 📈 StockSimple 프로젝트 (2025-10-15)

## 프로젝트 개요
**StockSimple**: 실시간 주가 차트 + 전문가급 구간 분석 iOS 앱
- **목표**: 필수 주식 분석 앱으로 자리잡기
- **핵심**: 30일 주가 차트를 구간별로 전문가 수준 분석
- **타겟**: 미국 주식 투자자 (글로벌 시장)
- **수익 모델**: 무료 (광고) + 프리미엄 구독

## 🎯 핵심 전략
1. **API 비용 최소화**: Alpha Vantage 무료 티어 (500 requests/day)
2. **5개 핵심 종목**: AAPL, MSFT, NVDA, TSLA, SPY
3. **24시간 캐싱**: UserDefaults 기반, API 호출 최소화
4. **100명 × 30일 지원**: 1,950 requests/month (무료 범위 내)
5. **전문가 느낌**: 프로페셔널 디자인으로 신뢰도 확보

## ✅ 완료된 개발 (2025-10-15)

### 1. 핵심 기능: 전문가급 구간 분석 시스템
- **5가지 구간 타입**:
  - 급등 구간: 3일 연속 상승 감지
  - 급락 구간: 3일 연속 하락 감지
  - 조정 구간: 상승 후 소폭 하락 패턴
  - 횡보 구간: 7일간 변동폭 < 3%
  - 돌파 구간: 박스권 이탈 후 급등/급락

- **기술적 지표 분석**:
  - 변동성 (Volatility): 가격 변동 폭
  - 모멘텀 (Momentum): 추세 강도
  - 강도 분류 (Strength): 강력함/보통/약함
  - 거래량 평가: 급증/증가/평균/감소

- **전문가 수준 인사이트**:
  - 구간별 상세 분석 문구
  - 투자 포인트 제시
  - 리스크 경고
  - 다음 방향성 제시

### 2. 프로페셔널 UI/UX
- **메인 페이지**:
  - 이모티콘 완전 제거
  - 세련된 배지 스타일 (등락률)
  - 그림자 효과로 깊이감
  - 타이포그래피 최적화 (SF Rounded)

- **상세 페이지**:
  - 2개 탭: 차트 / 구간 분석
  - 시뮬레이터 탭 제거 (불필요)
  - 가격 정보 대형 강조
  - 구간 분석 카드 디자인

- **커스텀 차트**:
  - iOS 15 호환 순수 SwiftUI
  - 라인 차트 + 그라디언트 영역
  - 5개 수평 그리드
  - 최고가/최저가/30일 변동률

### 3. 아키텍처
- **MVVM 패턴**: StockListViewModel 중심
- **캐싱 시스템**: UserDefaults 24시간 캐싱
- **API 통합**: Alpha Vantage TIME_SERIES_DAILY
- **Rate Limit 관리**: 1초 딜레이 + 캐시 우선

### 4. 기술 스택
- **Frontend**: SwiftUI (iOS 15+)
- **Architecture**: MVVM
- **API**: Alpha Vantage (무료 티어)
- **Storage**: UserDefaults (24시간 캐시)
- **Chart**: 커스텀 SwiftUI Path 기반

## 📊 API 비용 계산
- **5개 종목** × **1회/24시간** = 5 requests/day
- **100명 사용자** × **30일** = 5 × 30 = 150 requests/month
- **예상 사용량**: 1,950 requests/month
- **Alpha Vantage 무료**: 500 requests/day = 15,000 requests/month
- **비용**: $0 (무료 범위 내) ✅

## 🎨 디자인 원칙
1. **프로페셔널**: 이모티콘 제거, 세련된 타이포
2. **퍼센트 강조**: 배지 스타일로 시각적 강조
3. **깊이감**: 그림자로 계층 구조 표현
4. **일관성**: 모든 페이지 동일한 디자인 언어
5. **신뢰감**: 전문가 수준의 분석으로 신뢰도 확보

## 🚀 다음 단계
1. **실기기 테스트**: iPhone에서 실제 데이터 확인
2. **App Store 준비**:
   - 앱 아이콘 제작 (1024x1024)
   - 스크린샷 준비 (6.7", 5.5")
   - 설명 작성 (한/영)
3. **프리미엄 기능 검토**:
   - 더 많은 종목 추가
   - 알림 기능
   - 포트폴리오 관리
4. **수익화 전략**:
   - 무료: 5개 종목
   - 프리미엄 ($4.99/월): 무제한 종목 + 알림

## 📝 주요 파일
- `SectionAnalyzer.swift`: 구간 분석 알고리즘 (498줄)
- `StockListView.swift`: 메인 페이지 (프로페셔널 디자인)
- `StockDetailView.swift`: 상세 페이지 (2탭)
- `StockChartView.swift`: 커스텀 차트 (iOS 15 호환)
- `StockService.swift`: API 통합 + 캐싱

## 🎯 성과 지표
- ✅ 빌드 성공 (에러 0개)
- ✅ iOS 15+ 호환
- ✅ API 비용 $0
- ✅ 전문가급 분석 시스템
- ✅ 프로페셔널 UI/UX

## 💡 핵심 인사이트
**"API 비용을 최소화하면서도 사용자가 전문가 수준이라고 느끼게 만드는 것이 핵심"**
- 5개 종목만으로 충분한 가치 제공
- 24시간 캐싱으로 API 호출 최소화
- 구간 분석으로 실용적인 인사이트 제공
- 프로페셔널 디자인으로 신뢰감 확보

