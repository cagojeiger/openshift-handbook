# ADR-0001: 미션 단위 구조를 선택한다 (7-폴더 구조 대신)

## Status
Accepted

## Date
2026-02-10

## Context

repo 디렉토리 구조를 설계하면서 두 가지 방향이 있었다:

**Option A: 철학 기반 7-폴더 구조**
```
10-invariants/       → 플랫폼 규칙
20-decision-records/ → 판단 기록
30-failure-patterns/ → 실패 패턴
40-playbooks/        → 실행 절차
50-labs/             → 실습
60-evidence/         → 증거물
90-glossary/         → 용어집
```

**Option B: 미션 단위 구조**
```
missions/
  01-crc-bootstrap/
  02-deploy-hello-world/
  03-route-tls/
```

## Decision

**Option B: 미션 단위 구조를 선택한다.**

단, 7-폴더의 철학(실패 기록, 판단 이유, 플랫폼 규칙)은 **템플릿 섹션으로** 강제한다.

## Why

### 7-폴더 구조의 문제점 (Oracle 평가 + 실제 분석)

1. **자동 분류가 없다** — 매번 "이건 어느 폴더?" 수동 판단 필요
2. **하나의 사건이 여러 카테고리에 걸친다** — SCC 실패는 invariant이면서 failure pattern이면서 playbook
3. **폴더 7개에 문서 3개** — 초반에 허전하고 동기 저하
4. **분류 오버헤드가 기록 의지를 죽인다** — 가장 치명적

Oracle 점수: 7-폴더 = 6.5/10 (실전), 미션 단위 = 8.5/10

### 미션 단위의 장점

1. **분류 고민 제로** — 미션 하나 = 폴더 하나
2. **순서 = 난이도 커리큘럼** — 처음부터 읽으면 학습 경로
3. **하나의 파일에 전부** — 플레이북이자, 실패 기록이자, ADR이자, 규칙 발견
4. **나중에 분리 가능** — 패턴이 반복되면 그때 invariants/failure-patterns로 추출

### 인지과학 근거

- Zettelkasten: 분류보다 **연결**이 중요하다 (Luhmann)
- Desirable difficulties: 완벽한 분류 시스템보다 **직접 쓰는 행위** 자체가 학습

## Consequences

**긍정적**:
- 첫날부터 기록 시작 가능 (구조 만드느라 시간 안 씀)
- 모든 맥락이 한 파일에 있어서 읽기 쉬움
- 미션 번호가 난이도 순서를 자연스럽게 반영

**부정적**:
- 미션이 20개 넘으면 찾기 어려울 수 있음 → README에 인덱스 테이블로 대응
- 동일한 플랫폼 규칙이 여러 미션에 중복 기록될 수 있음 → 5개마다 공통 규칙 추출

## When to Revisit

- 미션 15-20개 시점: 반복되는 invariant/failure pattern을 별도 문서로 추출할지 결정
- 검색이 불편해질 때: MkDocs + tag 시스템 도입 검토
- 다른 사람이 이 repo를 읽게 될 때: 네비게이션 필요성 재평가
