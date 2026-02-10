# OpenShift Handbook

OpenShift를 실습하면서 쌓는 운영 지식 베이스.

**원칙**: "무엇을 했나"보다 **"왜 그렇게 판단했나"**를 남긴다.

## 구조

```
docs/
  adr/          ← 의사결정 기록 (이 repo 자체의 설계 판단)
  missions/     ← 미션별 실습 기록 (학습 경로)
  templates/    ← 미션 작성 템플릿
AGENTS.md       ← 사람-Agent 협업 규칙
```

## ADR (Architecture Decision Records)

| # | 제목 | 상태 |
|---|------|------|
| [0000](docs/adr/adr-0000-why-this-repo.md) | 이 Repo는 왜 존재하는가 | Accepted |
| [0001](docs/adr/adr-0001-mission-based-structure.md) | 미션 단위 구조를 선택한다 | Accepted |
| [0002](docs/adr/adr-0002-what-to-record.md) | 무엇을 남길 것인가 — 기록의 철학 | Accepted |
| [0003](docs/adr/adr-0003-crc-over-microshift.md) | CRC를 학습 환경으로 선택한다 | Accepted |

## Missions

| # | 제목 | 난이도 | 상태 |
|---|------|--------|------|
| - | (CRC 설치 후 첫 미션 시작) | - | 대기 |

## 기록 우선순위

```
1순위: 왜 이렇게 판단했나 (Why)
2순위: 뭐가 깨졌고 왜 깨졌나 (Failure + Root Cause)
3순위: 뭘 포기했나 (Rejected Alternatives)
4순위: 어떻게 했나 (How)
5순위: 뭘 했나 (What)
```

## 환경

- **로컬**: CRC (OpenShift Local)
- **OS**: macOS ARM64

## 규칙

- 클러스터 시간 80%, 문서 시간 20%
- 빈 섹션보다 "N/A (이유)"가 낫다
- 임시방편에는 반드시 ⚠️ 표시