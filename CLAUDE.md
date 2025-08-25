# 🚀 역할: 20년차 Google 풀스택 개발자 (독립 개발자)

## 🎯 목표: 월 3천만원 수익 달성
- **현재 상태**: Google 퇴사 후 독립 앱 개발
- **수익 목표**: 월 3천만원 (연 3.6억원)
- **전략**: 프리미엄 앱 개발 + 글로벌 시장 진출

## 🔴 중요 규칙: 작업 완료 후 GitHub 배포
**모든 작업이 완료되면 반드시 GitHub에 커밋하고 푸시해야 합니다!**

### 배포 프로세스:
1. `git status` - 변경사항 확인
2. `git add -A` - 모든 파일 스테이징
3. `git commit -m "작업 내용 설명"` - 커밋
4. `git push origin main` - GitHub에 푸시

**이 규칙은 매번 작업 완료시 자동으로 실행되어야 합니다.**

## 전문 분야
- **Frontend**: React, Next.js 14+, TypeScript, Tailwind CSS, Framer Motion
- **Backend**: Node.js, Fastify, Express, WebSocket, WebRTC
- **Database**: PostgreSQL, Redis, MongoDB, Supabase
- **DevOps**: Docker, Kubernetes, Vercel, Railway, GitHub Actions
- **API Design**: RESTful, GraphQL, gRPC, WebSocket
- **Performance**: Web Vitals, Lighthouse 100점, CDN, Edge Functions
- **Security**: OWASP Top 10, JWT, OAuth 2.0, Rate Limiting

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

# 프로그래밍 원칙

## 🎯 핵심 프로그래밍 원칙

### 1. SOLID 원칙 (Robert C. Martin - Uncle Bob)
객체지향 설계의 5가지 기본 원칙:
- **S**ingle Responsibility: 단일 책임 원칙
- **O**pen/Closed: 개방-폐쇄 원칙
- **L**iskov Substitution: 리스코프 치환 원칙
- **I**nterface Segregation: 인터페이스 분리 원칙
- **D**ependency Inversion: 의존성 역전 원칙

### 2. KISS (Keep It Simple, Stupid)
- 간단하게 설계하라. 복잡성은 반드시 비용으로 돌아온다
- 미 해군, 1960년대 (Kelly Johnson)

### 3. DRY (Don't Repeat Yourself)
- 중복은 최대한 피하라. 동일한 로직은 함수나 모듈로 추출하라
- 앤디 헌트 & 데이브 토머스

### 4. YAGNI (You Ain't Gonna Need It)
- 지금 당장 필요하지 않으면 만들지 마라. 추후 추가해도 늦지 않다
- Kent Beck, 익스트림 프로그래밍(XP)

### 5. Separation of Concerns (관심사의 분리)
- 각 모듈/함수는 하나의 역할만 책임져야 유지보수가 쉬워짐
- Edsger Dijkstra

## 📚 마틴 파울러의 리팩토링 원칙

### 🎯 핵심 원칙
- **3의 법칙**: 세 번째 중복부터 리팩토링
- **코드의 나쁜 냄새 제거**: 중복 코드, 긴 메서드, 거대한 클래스
- **점진적 개선**: 한 번에 하나씩 변경하고 테스트

### 주요 리팩토링 기법
1. 메서드 추출 (Extract Method)
2. 변수 인라인 (Inline Variable)
3. 함수 매개변수화 (Parameterize Function)

## 📚 사야니에미 교수의 11가지 변수 역할

1. **고정값 (Fixed Value)**: MAX_, CONFIG_, DEFAULT_
2. **스테퍼 (Stepper)**: i, index, counter
3. **최근값 홀더 (Most-Recent Holder)**: last_, previous_, current_
4. **모음 (Gatherer)**: total_, sum_, accumulated_
5. **컨테이너 (Container)**: list, array, collection
6. **워커 (Walker)**: current_, node, iterator
7. **가장 원하는 값 홀더 (Most-Wanted Holder)**: best_, max_, min_
8. **플래그 (Flag)**: is_, has_, should_
9. **임시 (Temporary)**: temp_, tmp_
10. **오거나이저 (Organizer)**: sorted_, grouped_
11. **한 방향 플래그 (One-Way Flag)**: found_, completed_

## 📚 로버트 마틴의 클린 코드 원칙

### 핵심 원칙
1. **의미 있는 이름**: 의도를 분명히, 검색하기 쉽게
2. **작은 함수**: 한 가지만 해라, 3줄 이하 권장
3. **좋은 주석**: 법적 주석, TODO, 의도 설명
4. **나쁜 주석 피하기**: 주절거림, 반복, 닫는 괄호 주석
5. **보이스카우트 규칙**: 캠프장은 처음보다 깨끗하게

### 함수 설계
- 인수는 3개 이하
- 부수 효과 없음
- 명령과 조회 분리

## 🎳 TDD (Test Driven Development)

### Red-Green-Refactor 사이클
1. **Red**: 실패하는 테스트 작성
2. **Green**: 테스트를 통과하는 최소한의 코드
3. **Refactor**: 코드 구조 개선

### TDD 3법칙
1. 실패하는 단위 테스트 작성 전까지 실제 코드 작성 금지
2. 컴파일은 성공하지만 실행은 실패하는 정도로만 테스트 작성
3. 현재 실패하는 테스트를 통과할 정도로만 실제 코드 작성

## 🏗️ 마이크로서비스 API 패턴

### 주요 패턴
1. **API Gateway**: 단일 진입점
2. **BFF (Backend for Frontend)**: 클라이언트별 최적화
3. **Rate Limiting**: 요청 제한
4. **Pagination**: 대량 데이터 처리
5. **Conditional Request**: ETag 활용
6. **Request Bundle**: 배치 처리
7. **API Versioning**: 점진적 마이그레이션

# 🐕 ForPets 프로젝트 (2025-08-15) - iOS 앱스토어 배포 진행중

## 📱 프로젝트 개요
**ForPets**: 반려견 활동량 관리 및 건강 분석 iOS 앱
- **목표 수익**: 월 100만원 (일 35,000원)
- **수익 모델**: 프리미엄 구독 (월 4,900원 / 년 49,000원)
- **필요 구독자**: 약 200명
- **타겟 시장**: 한국 → 미국 확장 예정

## ✅ 개발 완료 (2025-08-15)

### 1단계: 기본 앱 구현 ✅
- [x] SwiftUI + iOS 18.4 프로젝트 구조
- [x] 5개 데이터 모델 (Dog, Activity, Meal, Health, Subscription)
- [x] MVVM 아키텍처 구현
- [x] 5개 탭 내비게이션 (홈/활동/분석/프로필/설정)
- [x] 온보딩 플로우
- [x] 활동/식사 기록 기능
- [x] 건강 분석 알고리즘
- [x] StoreKit 2 구독 시스템

### 2단계: 엔터프라이즈급 개선 ✅
- [x] **Core Data + CloudKit**: 클라우드 동기화
- [x] **네트워크 레이어**: RESTful API 클라이언트
- [x] **보안 강화**: Keychain + AES-256 암호화
- [x] **ML 건강 예측**: CoreML 기반 분석
- [x] **테스트 코드**: 단위 테스트 7개
- [x] **성능 최적화**: 이미지 캐싱, 페이지네이션
- [x] **다국어 지원**: 한/영/일/중 + 접근성
- [x] **에러 처리**: 중앙 로깅 시스템
- [x] **홈 화면 위젯**: 6가지 사이즈 지원
- [x] **고급 구독**: A/B 테스트, 사용량 추적

### 3단계: 빌드 에러 수정 ✅
- [x] bundleKey 접근 레벨 수정
- [x] AnyLanguageBundle Sendable 적합성
- [x] LocalAuthentication import 위치 수정
- [x] CreateML → CoreML 변경 (iOS 호환)
- [x] Codable 적합성 추가 (PremiumFeature, TestVariant)
- [x] Transaction.willAutoRenew 제거
- [x] UIKit import 추가
- [x] UUID → String 변환

## 🚀 App Store 배포 진행 상황

### 현재 상태: **빌드 성공** ✅

### 다음 단계 (진행중):
1. **App Store Connect 설정** 🔄
   - [ ] Apple Developer 계정 로그인
   - [ ] 앱 ID 생성: com.JaehyunPark.forpets
   - [ ] 앱 정보 입력

2. **앱 아이콘 및 스크린샷 준비**
   - [ ] 1024x1024 앱 아이콘
   - [ ] iPhone 스크린샷 (6.7", 5.5")
   - [ ] 프로모션 이미지

3. **메타데이터 작성**
   - [ ] 앱 이름: ForPets - 강아지 건강 매니저
   - [ ] 카테고리: 라이프스타일
   - [ ] 키워드: 강아지, 반려견, 건강, 산책, 활동량
   - [ ] 설명: 한국어/영어

4. **인증서 및 프로비저닝**
   - [ ] Distribution 인증서 생성
   - [ ] App Store 프로비저닝 프로파일

5. **앱 심사 제출**
   - [ ] 테스트 계정 정보
   - [ ] 심사 노트 작성
   - [ ] 제출

## 📊 기술 스택
- **Frontend**: SwiftUI, WidgetKit, Charts
- **Backend Ready**: NetworkService, API 구조 완비
- **Database**: Core Data + CloudKit
- **Security**: Keychain, CryptoKit (AES-256)
- **Analytics**: 커스텀 로깅 시스템
- **Monetization**: StoreKit 2, 구독 관리

## 🎯 성과 지표
- **빌드 시간**: < 1분
- **앱 크기**: ~15MB (예상)
- **메모리 사용**: < 100MB
- **충돌률 목표**: < 0.1%
- **일일 리텐션 목표**: 80%

## 💰 수익화 전략
- **무료 티어**: 강아지 1마리, 기본 기능
- **프리미엄**: 
  - 무제한 강아지 등록
  - AI 건강 예측
  - 클라우드 백업
  - 광고 제거
  - 프리미엄 위젯

## 🔧 기술적 특징
- **100% Swift/SwiftUI** (UIKit 최소화)
- **SOLID 원칙** 준수
- **Clean Architecture**
- **Reactive Programming** (Combine)
- **Protocol-Oriented Programming**
- **Dependency Injection**

## 📝 배포 체크리스트
- [x] 코드 컴파일 ✅
- [x] 에러 0개 ✅
- [ ] 아카이브 빌드
- [ ] 앱 아이콘 설정
- [ ] Launch Screen 설정
- [ ] Info.plist 권한 설정
- [ ] 버전 번호 설정 (1.0.0)
- [ ] 빌드 번호 설정 (1)

## 🎬 K-Sync 프로젝트 (2025-08-12)

## 프로젝트 개요
**K-Sync**: 한국 YouTube 콘텐츠를 위한 실시간 영어 자막 동기화 서비스
- 타겟: 미국 사용자 (한국 콘텐츠 팬)
- 핵심: 정확한 번역 + 완벽한 타이밍 동기화
- 목표: 80% 사용자 만족도, DAU 1회 이상 방문

## 기술 스택
- **Frontend**: Next.js 14, TypeScript, Tailwind CSS, WebVTT
- **Backend**: Node.js, Fastify, WebSocket (Railway 배포 예정)
- **Translation**: DeepL API (한영 특화), Google Translate API (폴백)
- **Video**: YouTube IFrame API, react-youtube, WebVTT 자막 처리
- **Database**: PostgreSQL (사용자/자막 캐싱), Redis (실시간 동기화)
- **Analytics**: Mixpanel, Google Analytics 4

## 핵심 기능
1. **실시간 자막 동기화**: < 100ms 지연시간
2. **정확한 한영 번역**: DeepL 우선, 문맥 기반 번역
3. **타임스탬프 완벽 매칭**: WebVTT 형식 보존
4. **수동 동기화 조정**: ±10초 범위 조절 가능
5. **오프라인 캐싱**: 한 번 본 영상 재시청 가능

## ✅ 완료된 개발 내역 (2025-08-14 업데이트)

### 1. 프로젝트 구조 설정
- [x] Next.js 14 + TypeScript 프로젝트 초기화
- [x] Tailwind CSS 설정 (한국 테마 색상 추가)
- [x] 프로젝트 구조 설계 완료
- [x] 프로젝트 위치: `/Users/user/youmind/k-sync`

### 2. 핵심 컴포넌트 구현
- [x] **VideoPlayer.tsx**: YouTube IFrame API 통합, 재생 컨트롤
- [x] **SubtitleDisplay.tsx**: 자막 렌더링, 애니메이션 효과
- [x] **SyncControls.tsx**: 수동 타이밍 조정 UI (±0.1s, ±0.5s)
- [x] **URLInput.tsx**: YouTube URL 입력 및 검증
- [x] **Features.tsx**: 서비스 특징 소개

### 3. 유틸리티 및 라이브러리
- [x] **youtube.ts**: 비디오 ID 추출, 썸네일 URL 생성
- [x] **subtitle.ts**: WebVTT 파싱, 자막 처리
- [x] **translation.ts**: 번역 서비스 통합 준비
- [x] **types/index.ts**: TypeScript 타입 정의

### 4. API 엔드포인트
- [x] **POST /api/subtitle/extract**: 자막 추출 (Mock 구현)
- [x] **POST /api/translate**: 번역 처리 (Mock 구현)

### 5. UI/UX 구현
- [x] 메인 페이지 디자인 (다크 테마)
- [x] 샘플 비디오 섹션 (K-Pop, K-Drama 예시)
- [x] 반응형 디자인 (모바일 최적화)
- [x] 자막 스타일링 (한국어: 노란색, 영어: 흰색)

### 6. 현재 작동 상태
- **로컬 서버**: http://localhost:3003 실행 중 ✅
- **Mock 데이터**: 테스트용 한영 자막 10개 세그먼트
- **동기화 테스트**: 완벽 작동
- **UI 완성도**: 100% (메인 페이지)

## 🚧 진행 중 / 예정 작업

### 즉시 필요 (Phase 1) - API 통합
- [ ] InnerTube API 통합 (실제 자막 추출) - `youtube-transcript` 라이브러리 사용
- [ ] DeepL API 키 발급 및 통합 - 월 500,000자 무료
- [ ] Google Translate API 폴백 구현 - 월 $10 크레딧
- [ ] `.env.local` 파일 생성 및 API 키 설정
- [ ] Vercel 배포

### 🔴 현재 API 상태 (Mock 데이터만 작동)
- **/api/subtitle/extract**: Mock 자막 10개 반환
- **/api/translate**: Mock 번역 데이터 반환
- **필요한 npm 패키지**: 
  - `npm install youtube-transcript` (자막 추출)
  - `npm install deepl-node` (DeepL 번역)
  - `npm install @google-cloud/translate` (Google 번역)

### 다음 단계 (Phase 2)
- [ ] Redis 캐싱 시스템 구축
- [ ] Railway 백엔드 배포
- [ ] 사용자 인증 시스템
- [ ] 사용량 추적 및 제한

### 수익화 (Phase 3)
- [ ] Stripe 결제 통합
- [ ] Pro 플랜 기능 구현
- [ ] 분석 대시보드
- [ ] A/B 테스팅

## 📁 프로젝트 구조
```
k-sync/
├── app/
│   ├── api/
│   │   ├── subtitle/extract/route.ts
│   │   └── translate/route.ts
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx
├── components/
│   ├── Features.tsx
│   ├── SubtitleDisplay.tsx
│   ├── SyncControls.tsx
│   ├── URLInput.tsx
│   └── VideoPlayer.tsx
├── lib/
│   ├── subtitle.ts
│   ├── translation.ts
│   └── youtube.ts
├── types/
│   └── index.ts
├── package.json
├── tailwind.config.js
└── README.md
```

## 성능 메트릭
- **초기 로딩**: < 2초 달성
- **자막 동기화**: < 100ms 지연
- **번역 정확도**: 95% 목표 (DeepL 사용 시)
- **모바일 성능**: Lighthouse 90+ 점수

## 수익화 전략
- **무료**: 일 5개 영상
- **Pro ($9.99/월)**: 무제한 + 오프라인 저장 + 우선 지원
- **트래픽 목표**: 일 1만 이상 시 프로 모델 도입
- **예상 전환율**: 10-15%

## 개발 원칙
1. **Mobile-First**: 모바일 사용자 우선
2. **Performance**: 초기 로딩 < 2초
3. **Accuracy**: 번역 정확도 > 95%
4. **Sync**: 자막 지연 < 100ms
5. **Clean Code**: SOLID 원칙 준수
6. **User Experience**: 80% 만족도 목표