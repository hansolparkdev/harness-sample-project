# Harness System

Claude Code 멀티 에이전트 기반 SDD 개발 워크플로우.

요청 하나로 기획 → 설계 → 개발 → 테스트 → 배포까지 자동으로 처리한다.

## 개념

**하네스(Harness)** — agent 파일 안에 박힌 규칙. 같은 Claude도 어떤 규칙을 씌우냐에 따라 완전히 다른 역할이 된다.

> agent = 역할이 부여된 하네스

## 팀 구성

| Agent | 역할 |
|-------|------|
| **Gatekeeper** | 진입점. 요청을 분류하고 충돌 확인 후 라우팅 |
| **Vanguard** | 전체 기획서 작성 |
| **Specter** | 비관적 비평. 기획의 약점과 리스크 공격 |
| **Slicer** | 기획서를 독립 배포 단위로 분해 |
| **Architect** | OpenSpec propose 실행. 4종 문서 생성 |
| **Engineer** | TDD 기반 구현. apply → verify |
| **Sentinel** | E2E 테스트 후 archive |

## 워크플로우

```mermaid
flowchart TD
    A[요청] --> B[Gatekeeper\n분류 + 충돌 확인]

    B -->|Trivial| C[직접 수정\nopenspec/trivial/ 기록]

    B -->|Minor| D[Architect\npropose]
    D --> E[Engineer\nTDD + apply + verify]
    E --> F[Sentinel\nE2E + archive]

    B -->|Major| G[Vanguard\n기획서 작성]
    G --> H[Specter\n비관적 비평]
    H --> G
    G --> I[사용자 승인]
    I --> J[Slicer\n독립 단위 분해]
    J --> K[사용자 승인\n슬라이스 단위]
    K --> D
```

## 변경 분류 기준

| 레벨 | 기준 | 처리 |
|------|------|------|
| **Trivial** | 단일 파일, 단일 라인, 동작 변경 없음 | Gatekeeper가 직접 수정 |
| **Minor** | 단일 기능, 동작 변경 있음 | Architect → Engineer → Sentinel |
| **Major** | 신규 기능, 여러 관심사 | 풀 워크플로우 |

## 기술 스택

- [OpenSpec](https://github.com/Fission-AI/OpenSpec) — Spec-Driven Development 프레임워크
- Claude Code 멀티 에이전트

## 구조

```
harness-system/
├── AGENTS.md              ← 팀 구성 및 워크플로우 설계 문서
└── .claude/
    └── agents/
        ├── gatekeeper.md
        ├── vanguard.md
        ├── specter.md
        ├── slicer.md
        ├── architect.md
        ├── engineer.md
        └── sentinel.md
```
