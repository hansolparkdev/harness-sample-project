# [SLICE-2026-001] SNS 피드 레이아웃

**날짜**: 2026-04-01
**상태**: pending
**출처**: [PLAN-2026-001] SNS 피드 레이아웃 시스템 — `openspec/plans/2026-001-sns-feed-layout.md`
**의존**: 없음

---

## 범위

SNS 피드 레이아웃 시스템 전체. 3-컬럼 레이아웃 구조, 피드 카드 컴포넌트, 다크/라이트 테마 시스템, 무한 스크롤, 반응형 레이아웃을 포함한다. 실제 API 연동 없이 목 데이터로 구현한다.

## 기능 요구사항

| ID | 요구사항 | 우선순위 | 상태 |
|----|----------|----------|------|
| F-01 | 3-컬럼 레이아웃 렌더링 (좌 사이드바 / 중앙 피드 / 우 추천 패널) | Must | pending |
| F-02 | 피드 카드 컴포넌트: 아바타, 사용자명, 타임스탬프, 본문 텍스트, 이미지(선택), 좋아요/리트윗/댓글 액션 버튼 | Must | pending |
| F-03 | 다크모드 / 라이트모드 테마 시스템 | Must | pending |
| F-04 | 다크모드 토글 UI — 데스크탑: 좌 사이드바 하단 고정, 모바일: 상단 헤더 우측에 항상 표시 (사이드바 숨김 시에도 접근 가능해야 함) | Must | pending |
| F-05 | 사용자 테마 선호를 localStorage에 저장하고 페이지 로드 시 복원 — SSR 환경에서는 `<script>` 인라인 주입으로 FOUC 방지 처리 포함 | Must | pending |
| F-06 | 피드 무한 스크롤 — Intersection Observer 기반 다음 페이지 트리거 (페이지네이션 방식은 Out of Scope). 목 데이터 고갈 시 Observer 해제하여 무한 루프 방지, 에러 상태(빈 응답/실패) 처리 포함 | Must | pending |
| F-07 | 피드 로딩 스켈레톤 카드 (로딩 상태 UX). 에러 상태 UI 포함 (로드 실패 시 재시도 버튼 표시) | Must | pending |
| F-08 | 반응형 레이아웃: 모바일(≤768px) 1컬럼, 태블릿(769–1024px) 2컬럼, 데스크탑(≥1025px) 3컬럼 | Must | pending |
| F-09 | 좌 사이드바: 네비게이션 링크 (홈, 탐색, 알림, 프로필) + 아이콘 — Heroicons (MIT) 사용 | Should | pending |
| F-10 | 우 추천 패널: "팔로우 추천" 유저 목록 (목 데이터) | Should | pending |
| F-11 | 카드 hover 상태 하이라이트 (다크/라이트 모드 각각 적용) | Should | pending |
| F-12 | prefers-color-scheme 미디어쿼리 감지 — OS 설정 기반 초기 테마 자동 적용 | Should | pending |
| F-13 | 빈 피드 상태(Empty State) UI | Could | pending |

## 비기능 요구사항

| ID | 항목 | 기준 |
|----|------|------|
| NF-01 | 성능 | 100개 카드 초기 LCP ≤ 2.5초 (Lighthouse, 3G Throttle 기준), 무한 스크롤 추가 로드 응답 ≤ 500ms |
| NF-02 | 접근성 | WCAG 2.1 AA 준수 — 다크/라이트 모두 명암비 4.5:1 이상, 키보드 탐색 가능, aria 레이블 적용 |
| NF-03 | 테마 전환 | 모드 전환 시 깜빡임(FOUC) 0건, 전환 애니메이션 100ms 이하 |
| NF-04 | 반응형 | 320px ~ 2560px 뷰포트 범위에서 레이아웃 깨짐 0건 |
| NF-05 | 브라우저 호환성 | Chrome 최신, Firefox 최신, Safari 최신, Edge 최신 — 4개 브라우저 지원 |
| NF-06 | 코드 품질 | 컴포넌트 단위 분리, 하드코딩 색상값 금지 (모든 색상은 테마 변수 참조) |

## 구현 메모

- 테마 구현: CSS 커스텀 프로퍼티(변수) 방식 확정. Tailwind 사용 프로젝트라면 `darkMode: 'class'` 설정과 CSS 변수 병행 적용.
- SSR 환경 테마 초기화: `localStorage` 직접 접근 금지. `<html>` 태그의 `data-theme` 속성 주입 방식 + 인라인 `<script>` 로 FOUC 방지.
- 이미지 지연 로딩: 프레임워크 내장 기능 또는 `loading="lazy"` 네이티브 속성 사용.
- 아이콘: 프로젝트 기존 라이브러리가 없으면 Heroicons(MIT) 사용.
- CSS 리셋: 코드베이스에 전역 리셋/베이스 스타일 없으면 minimal reset 포함.
- 컴포넌트 독립성 검증: Storybook 도입 시 Story 단위, 미도입 시 `/dev/card-preview` 독립 테스트 페이지로 대체.
- 무한 스크롤: 목 데이터 고갈 시 Intersection Observer 해제 필수 (무한 루프 방지).

## Proposes

| ID | 제목 | 상태 | 링크 |
|----|------|------|------|
