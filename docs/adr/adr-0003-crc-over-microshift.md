# ADR-0003: CRC (OpenShift Local)를 학습 환경으로 선택한다

## Status
Accepted

## Date
2026-02-10

## Context

로컬에서 OpenShift를 학습하기 위한 환경이 필요하다.

선택지:
1. **CRC (OpenShift Local)** — Red Hat 공식, 전체 OpenShift
2. **MicroShift** — 경량, 엣지 특화
3. **OKD on Kind/Minikube** — 오픈소스, 비실용적
4. **Red Hat Developer Sandbox** — 클라우드, 무료

## Decision

**CRC (OpenShift Local)를 메인 학습 환경으로 사용한다.**
MicroShift는 나중에 "제약 환경 훈련"용으로 검토.

## Why

### MicroShift는 "OpenShift 학습"에 부적합하다

조사 결과, MicroShift는 OpenShift의 핵심 차별점이 빠져 있다:

| 기능 | Full OpenShift | MicroShift |
|------|---------------|------------|
| Kubernetes API | ✅ | ✅ |
| Route (HAProxy) | ✅ | ✅ |
| **SCC** | ✅ 핵심 기능 | ⚠️ 제한적 |
| **Operator Lifecycle Manager** | ✅ 핵심 기능 | ❌ 없음 |
| **Web Console** | ✅ | ❌ 없음 |
| **OAuth/RBAC** | ✅ OpenShift 방식 | ⚠️ 기본 K8s 수준 |
| **Image Registry** | ✅ 내장 | ❌ 없음 |
| **Monitoring** | ✅ Prometheus/Grafana | ❌ 없음 |

**MicroShift ≈ "Kubernetes + Route"**. 약 40%만 OpenShift.
CRC ≈ 95% 실제 OpenShift.

### MicroShift의 실제 용도

MicroShift는 학습용이 아니라 **엣지 컴퓨팅**용이다:
- Lockheed Martin: 자율 드론 제어
- ABB: 공장 자동화 컨트롤러
- 리테일: POS 단말기
- 텔코: 5G 엣지 노드

2-4GB RAM, 2 CPU로 돌아가는 극단적 경량 환경.

### CRC를 선택한 이유

1. **실무 전이도 95%** — Web Console, Operator, SCC, OAuth 전부 포함
2. **Apple Silicon 지원** — M시리즈 macOS에서 정상 동작
3. **무료** — Red Hat Developer 계정만 필요 (무료)
4. **공식 지원** — Red Hat이 관리, 안정적

### 포기한 대안

- **MicroShift**: OpenShift 고유 기능(Operator, Console, OAuth)을 못 배움
- **OKD**: Apple Silicon 미지원, 리소스 과다 (16GB+ RAM, 8+ CPU)
- **Developer Sandbox**: 클라우드라 네트워크 지연 + 제한 시간 + 로컬 실습 불가

## Consequences

**긍정적**:
- 실제 OpenShift와 거의 동일한 환경에서 학습
- Operator, SCC, Route, Console 등 핵심 개념을 직접 경험
- 실무 투입 시 환경 적응 비용 최소화

**부정적**:
- 최소 10.5GB RAM 필요 (16GB 권장)
- 첫 부팅에 ~5분 소요
- 모니터링 스택은 기본 비활성 (리소스 절약 위해)

## When to Revisit

- macOS RAM이 8GB뿐일 때: MicroShift + Developer Sandbox 조합 검토
- 엣지 컴퓨팅 학습이 필요할 때: MicroShift를 보조 환경으로 추가
- CRC가 중단되거나 대안이 나올 때
