# CLAUDE.md

## Stack
```
# Runtime
next                         ^16.2.2   (Active LTS)
react / react-dom            ^19.2.0
typescript                   ^5.9.0    (min 5.1.0)
node                         20.19.0+

# Styling
tailwindcss                  ^4.2.2
@tailwindcss/postcss         ^4.2.2

# State / Data
@tanstack/react-query        ^5.95.0
zustand                      ^5.0.12   (selector에 useShallow 필수)

# Test
vitest                       ^4.1.2
@vitejs/plugin-react         ^6.0.1    (Oxc 기반, Babel 제거)
@playwright/test             ^1.58.2

# Lint
eslint                       ^10.1.0   (flat config 전용, .eslintrc 불가)
eslint-plugin-security       ^4.0.0
eslint-plugin-no-unsanitized ^4.1.5

# Types
@types/react                 ^19.2.14
@types/react-dom             ^19.2.3
@types/node                  ^25.5.0
```
버전 고정: `^` (메이저 고정, 마이너/패치 자동). 변경 시 `npm audit` 필수.

> Next.js 16 주의: `next lint` 명령 제거 → ESLint CLI 직접 사용. `cookies()` `headers()` `params` 완전 async 전용.

## Structure
프로젝트 구조는 단일(Next.js 루트) 또는 모노레포(apps/web, apps/api, packages/*) 모두 가능.
구조는 openspec/config.yaml 의 `structure` 키를 따른다.

## Workflow
- Trivial: 스펙 불필요. Gatekeeper가 직접 수정.
- Minor/Major: 반드시 openspec 스펙 작성 후 구현. 스펙 없는 구현 금지.
- 구현 순서: Gatekeeper → (Major: Vanguard → Specter → Slicer) → Architect → Engineer → Sentinel

## Code Conventions

### Naming
- 컴포넌트: PascalCase (`UserProfile.tsx`)
- 함수/변수: camelCase (`getUserById`)
- 상수: UPPER_SNAKE_CASE (`MAX_RETRY_COUNT`)
- 타입/인터페이스: PascalCase (`UserProfileProps`)
- 파일: kebab-case (`user-profile.tsx`) — 컴포넌트 파일 제외

### Functions
- 함수 하나 = 기능 하나. 단일 책임.
- 20줄 초과 시 분리 검토.
- 함수 위 JSDoc 주석 필수 (기능 설명 + 주요 흐름):
```ts
/**
 * 사용자 인증 토큰을 검증하고 payload를 반환한다.
 * 1. 토큰 서명 검증 → 2. 만료 확인 → 3. payload 디코딩
 */
```

### TypeScript
- `any` 금지. 불가피한 경우 `unknown` + 타입 가드.
- 모든 함수 반환 타입 명시.
- `as` 캐스팅 최소화 — 타입 가드 우선.

### Components
- Props 타입은 `interface`로 선언, 파일 상단에 위치.
- 컴포넌트당 파일 1개.
- 서버/클라이언트 컴포넌트 명시 (`'use client'` 상단).

### State
- 서버 상태: React Query
- 클라이언트 전역 상태: Zustand
- 로컬 상태: useState

### Styling
- Tailwind 유틸리티 클래스 우선.
- 동적 클래스는 `cn()` (clsx + tailwind-merge) 사용.
- 인라인 style 금지.

## ESLint Rules
```json
{
  "no-any": "error",
  "no-console": ["warn", { "allow": ["warn", "error"] }],
  "no-console": "off",
  "security/detect-sql-injection": "error",
  "security/detect-eval-with-expression": "error",
  "no-unsanitized/method": "error",
  "no-unsanitized/property": "error"
}
```
- `no-console`: 개발 중 허용, 프로덕션 빌드 시 CI에서 `warn` 처리.

## Testing

### Unit (Vitest)
- Client Component · 유틸 · 훅 대상. Server Component는 Playwright로 대체.
- 커버리지 80% 이상 (branches · functions · lines).
- 파일 위치: `tests/unit/{기능명}/{파일명}.test.ts(x)`
- 커버리지 HTML 리포트: `coverage/index.html` (자동 생성 후 브라우저에서 확인)
- propose의 tasks에 단위 테스트 항목 반드시 포함.

### E2E (Playwright) — Frontend
- 핵심 유저 플로우 + Server Component 시나리오 100% 커버.
- 파일 위치: `tests/e2e/{기능명}/{파일명}.spec.ts`

### API Test — Backend
- 모든 엔드포인트 happy path + error case 커버.
- 파일 위치: `tests/api/{기능명}/{파일명}.test.ts`

### Security
- eslint-plugin-security: SQL 인젝션, eval, RegEx DoS 정적 분석.
- eslint-plugin-no-unsanitized: XSS 정적 분석.
- `npm audit` CI 필수 (high 이상 시 실패).

## Commit Convention
```
feat:     신규 기능
fix:      버그 수정
refactor: 동작 변경 없는 코드 개선
test:     테스트 추가/수정
docs:     문서
chore:    빌드/설정
```

## Dependencies
- 버전 고정: `^` (메이저 고정). Stack 섹션의 버전 기준.
- 추가/변경 시: `npm audit` + 기존 패키지 호환성 확인 필수.
- 취약점: high 이상 시 CI 실패. 즉시 업데이트 또는 대체.
- 주기적 점검: `npm outdated` 로 최신 버전 추적.

## Spec Rules
- Minor/Major 구현 전 `openspec/specs/` 에 스펙 필수.
- 스펙 없는 PR 금지.
- Trivial은 `openspec/trivial/` 에 기록만.
