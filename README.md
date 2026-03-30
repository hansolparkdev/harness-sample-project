# Harness System

Claude Code 멀티 에이전트 기반 하네스 시스템.

기능 요청 하나로 agent 생성부터 규격 디자인까지 자동으로 처리한다.

## 개념

**하네스(Harness)** — agent를 원하는 방향으로 일관되게 유도하는 구조적 제약.

```
당신 → 목표만 제시
  ↓
harness-engineer → agent 생성
  ↓
harness-designer → 규격 생성 + agent 수정
  ↓
생성된 agents → 각자 규격을 바라보며 작업
```

## 구조

```
harness-system/
├── .harness/
│   ├── planning.md    ← planner agent가 바라보는 기획 규격
│   ├── action.md      ← developer agent가 바라보는 개발 규격
│   └── document.md    ← 문서 작성 시 바라보는 규격
└── .claude/
    └── agents/
        ├── harness-engineer.md  ← agent 뼈대 생성
        └── harness-designer.md  ← 규격 생성 + agent 수정
```

## 사용법

이 프로젝트를 Claude Code로 열고 아래처럼 말하면 된다.

**1. agent 생성**
```
파일 관리자 만들 거야, agent 만들어줘
```
→ harness-engineer가 필요한 agent 파일을 `.claude/agents/` 에 생성

**2. 규격 생성**
```
규격 만들어줘
```
→ harness-designer가 `.harness/*.md` 규격을 생성하고 agent가 바라보도록 수정

## 확장

새 역할이 필요하면:
1. `.harness/` 에 규격 파일 추가
2. harness-engineer에게 agent 만들어달라고 요청

새 규격이 필요하면:
1. harness-designer에게 규격 만들어달라고 요청
