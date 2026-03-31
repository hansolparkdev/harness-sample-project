# Harness Agent Team

## 팀 구성

| 이름 | 역할 | 적용 범위 |
|------|------|-----------|
| **Gatekeeper** | 진입점. 요청을 Trivial/Minor/Major로 분류하고 기존 스펙 충돌 여부 확인 후 라우팅 | 전체 |
| **Vanguard** | 전체 기획서 작성. 사용자 요청을 받아 목적/사용자 스토리/기능 목록 정의 | Major |
| **Specter** | 비관적 비평가. Vanguard 기획안의 약점/리스크/빠진 관점을 공격 | Major |
| **Slicer** | 전체 기획서를 독립 배포 가능한 최소 단위로 분해 | Major |
| **Architect** | /opsx:propose 실행. proposal + delta spec + design + tasks.md 생성 및 보완 | Minor + Major |
| **Engineer** | TDD 기반 구현. 테스트 작성 → /opsx:apply → 비즈니스 로직 구현 → /opsx:verify | Minor + Major |
| **Sentinel** | E2E 테스트 수행 후 /opsx:archive. 마지막 품질 수문장 | Minor + Major |

---

## 변경 분류 기준

| 레벨 | 기준 | 처리 방식 |
|------|------|-----------|
| **Trivial** | 1px 조정, 색상, 오탈자 등 머릿속에 담을 수 있는 변경 | 직접 수정 → openspec/trivial/ 기록 |
| **Minor** | 버튼 추가, 버그픽스 등 단일 관심사 변경 | Architect → Engineer → Sentinel (Rapid 스키마) |
| **Major** | 신규 기능, 구조 변경, API 추가 등 | 풀 워크플로우 |

---

## 전체 워크플로우

```
요청
  ↓
Gatekeeper
  │
  ├─ Trivial ──→ 직접 수정 → openspec/trivial/ 기록
  │
  ├─ Minor ───→ Architect → Engineer → Sentinel
  │
  └─ Major ───→ Vanguard + Specter (토론)
                    ↓
               사용자 승인
                    ↓
                 Slicer (독립 단위 분해)
                    ↓
               사용자 승인 (슬라이스 단위)
                    ↓
                Architect (/opsx:propose)
                    ↓
               사용자 명세 검토
                    ↓
                Engineer (TDD + apply + verify)
                    ↓
                Sentinel (E2E + archive)
                    ↓
               다음 슬라이스 반복
```

---

## Trivial 충돌 처리

- Trivial 요청이라도 기존 기능 스펙과 충돌 시 사용자에게 알리고 판단 위임
- UI 수준 변경(1px 등)은 기능 스펙에 없으므로 충돌 없음
- Trivial 기록은 openspec/trivial/ 에만 저장, 메인 스펙 수정 없음
