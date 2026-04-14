# Day 63 - DevOps: Docker, K8s 기본, CI/CD, 배포 전략

> 📅 71일 CS 커리큘럼 - Day 63  
> 🔗 연결: [Day 30 - 네임스페이스/cgroup](./day30-namespace-cgroup.md)

---

## 1. 핵심 질문

> **Blue-Green 배포와 Canary 배포의 트레이드오프는 무엇인가?**

이 질문에 대한 답변은 문서 마지막 섹션에서 상세히 다룬다.

---

## 2. 개념 설명

### 2.1 Docker

#### 이미지 vs 컨테이너

```
┌─────────────────────────────────────────────────┐
│                Docker 이미지                      │
│  (읽기 전용 템플릿, 불변)                          │
│                                                   │
│  ┌───────────────────────────────┐               │
│  │ Layer 4: APP 코드 복사         │               │
│  ├───────────────────────────────┤               │
│  │ Layer 3: npm install          │               │
│  ├───────────────────────────────┤               │
│  │ Layer 2: Node.js 설치          │               │
│  ├───────────────────────────────┤               │
│  │ Layer 1: Ubuntu Base          │               │
│  └───────────────────────────────┘               │
└─────────────────────────────────────────────────┘
        │ docker run
        ▼
┌─────────────────────────────────────────────────┐
│              Docker 컨테이너                      │
│  (이미지의 실행 인스턴스, 쓰기 가능 레이어 추가)     │
│                                                   │
│  ┌───────────────────────────────┐               │
│  │ Writable Layer (컨테이너 고유)  │  ← 변경사항   │
│  ├───────────────────────────────┤               │
│  │ 이미지 레이어들 (읽기 전용)      │               │
│  └───────────────────────────────┘               │
└─────────────────────────────────────────────────┘
```

| 구분 | 이미지 | 컨테이너 |
|------|--------|----------|
| 상태 | 불변(Immutable) | 가변(Mutable) |
| 역할 | 설계도/템플릿 | 실행 중인 프로세스 |
| 저장 | 레지스트리(Docker Hub 등) | 호스트 머신 |
| 생성 | `docker build` | `docker run` |
| 관계 | 1개 이미지 → N개 컨테이너 | 1개 컨테이너 → 1개 이미지 기반 |

#### Dockerfile과 레이어 캐싱

```dockerfile
# 멀티스테이지 빌드 예제
# Stage 1: 빌드
FROM node:20-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production
COPY . .
RUN npm run build

# Stage 2: 실행 (최종 이미지 크기 최소화)
FROM node:20-alpine
WORKDIR /app
COPY --from=builder /app/dist ./dist
COPY --from=builder /app/node_modules ./node_modules
EXPOSE 3000
CMD ["node", "dist/main.js"]
```

**레이어 캐싱 전략**: 변경 빈도가 낮은 명령을 위에, 높은 명령을 아래에 배치한다. `package.json`을 먼저 복사하고 `npm install`을 실행한 뒤 소스 코드를 복사하면, 소스만 변경 시 의존성 설치 레이어를 캐시에서 재사용한다.

#### Docker Compose

```yaml
# docker-compose.yml
version: "3.8"
services:
  app:
    build: .
    ports:
      - "3000:3000"
    environment:
      - DB_HOST=db
    depends_on:
      - db
  db:
    image: postgres:16-alpine
    volumes:
      - db-data:/var/lib/postgresql/data
    environment:
      - POSTGRES_PASSWORD=secret

volumes:
  db-data:
```

---

### 2.2 Kubernetes (K8s)

#### 핵심 오브젝트 관계도

```
┌─────────────────────────────────────────────────────────┐
│                      Cluster                             │
│                                                          │
│  ┌─────────────┐    ┌──────────────────────────────┐    │
│  │   Ingress    │───▶│         Service               │    │
│  │ (L7 라우팅)  │    │  (ClusterIP/NodePort/LB)      │    │
│  └─────────────┘    └──────────┬───────────────────┘    │
│                                 │ selector               │
│                                 ▼                        │
│                     ┌──────────────────────┐             │
│                     │     Deployment        │             │
│                     │  (선언적 상태 관리)     │             │
│                     └──────────┬───────────┘             │
│                                │ manages                 │
│                                ▼                         │
│                     ┌──────────────────────┐             │
│                     │     ReplicaSet        │             │
│                     │  (Pod 복제본 수 보장)   │             │
│                     └──────────┬───────────┘             │
│                                │ creates                 │
│                    ┌───────────┼───────────┐             │
│                    ▼           ▼           ▼             │
│               ┌────────┐ ┌────────┐ ┌────────┐          │
│               │  Pod   │ │  Pod   │ │  Pod   │          │
│               │┌──────┐│ │┌──────┐│ │┌──────┐│          │
│               ││ 컨테 ││ ││ 컨테 ││ ││ 컨테 ││          │
│               ││ 이너 ││ ││ 이너 ││ ││ 이너 ││          │
│               │└──────┘│ │└──────┘│ │└──────┘│          │
│               └────────┘ └────────┘ └────────┘          │
│                                                          │
│  ┌──────────────┐  ┌─────────┐  ┌───────┐              │
│  │  ConfigMap    │  │ Secret  │  │  HPA  │              │
│  │ (설정 분리)   │  │(민감정보)│  │(오토   │              │
│  └──────────────┘  └─────────┘  │스케일) │              │
│                                  └───────┘              │
└─────────────────────────────────────────────────────────┘
```

#### K8s Deployment YAML 예제

```yaml
# deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: web-app
spec:
  replicas: 3
  selector:
    matchLabels:
      app: web-app
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  template:
    metadata:
      labels:
        app: web-app
    spec:
      containers:
        - name: web-app
          image: myregistry/web-app:v1.2.0
          ports:
            - containerPort: 3000
          resources:
            requests:
              cpu: "100m"
              memory: "128Mi"
            limits:
              cpu: "500m"
              memory: "512Mi"
          readinessProbe:
            httpGet:
              path: /health
              port: 3000
            initialDelaySeconds: 5
            periodSeconds: 10
          envFrom:
            - configMapRef:
                name: web-config
            - secretRef:
                name: web-secret
---
apiVersion: v1
kind: Service
metadata:
  name: web-app-svc
spec:
  selector:
    app: web-app
  ports:
    - port: 80
      targetPort: 3000
  type: ClusterIP
---
apiVersion: autoscaling/v2
kind: HorizontalPodAutoscaler
metadata:
  name: web-app-hpa
spec:
  scaleTargetRef:
    apiVersion: apps/v1
    kind: Deployment
    name: web-app
  minReplicas: 2
  maxReplicas: 10
  metrics:
    - type: Resource
      resource:
        name: cpu
        target:
          type: Utilization
          averageUtilization: 70
```

---

### 2.3 CI/CD

#### 개념

```
CI (Continuous Integration)          CD (Continuous Delivery/Deployment)
┌──────────────────────────┐        ┌──────────────────────────────┐
│ 코드 커밋                 │        │ CD: Delivery                  │
│   → 자동 빌드             │        │   빌드 산출물 → 스테이징 자동   │
│   → 자동 테스트           │        │   프로덕션은 수동 승인          │
│   → 코드 품질 검사        │        │                                │
│   → 빌드 산출물 생성      │        │ CD: Deployment                │
└──────────────────────────┘        │   스테이징 + 프로덕션 모두 자동  │
                                     └──────────────────────────────┘
```

**파이프라인 흐름**:

```
코드 Push → 빌드 → 단위 테스트 → 통합 테스트 → 이미지 빌드 → 레지스트리 Push → 스테이징 배포 → E2E 테스트 → 프로덕션 배포
```

#### GitHub Actions 워크플로우 예제

```yaml
# .github/workflows/deploy.yml
name: CI/CD Pipeline
on:
  push:
    branches: [main]

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      - name: Run tests
        run: npm ci && npm test

      - name: Build & push Docker image
        run: |
          docker build -t myregistry/app:${{ github.sha }} .
          docker push myregistry/app:${{ github.sha }}

      - name: Deploy to K8s
        run: |
          kubectl set image deployment/web-app \
            web-app=myregistry/app:${{ github.sha }}
          kubectl rollout status deployment/web-app
```

---

### 2.4 배포 전략

#### 전략별 비교 다이어그램

**Rolling Update**:
```
시간 →
Pod1: [v1 v1 v1 v2 v2 v2]
Pod2: [v1 v1 v1 v1 v2 v2]
Pod3: [v1 v1 v1 v1 v1 v2]
       ─────────────────▶
       점진적으로 하나씩 교체
```

**Blue-Green**:
```
           트래픽 100%
               │
    ┌──────────┴──────────┐
    ▼                     ▼
┌────────┐          ┌────────┐
│ Blue   │  전환 →  │ Green  │
│ (v1)   │          │ (v2)   │
│ 현재   │          │ 새버전  │
└────────┘          └────────┘

전환 전: Blue 100% / Green 0%
전환 후: Blue 0%   / Green 100%  ← 즉시 전환
롤백:   Blue 100% / Green 0%   ← 즉시 롤백
```

**Canary**:
```
트래픽 분배 변화:

Phase 1:  v1 ████████████████████ 95%
          v2 █                     5%

Phase 2:  v1 ████████████████     80%
          v2 ████                  20%

Phase 3:  v1 ██████████           50%
          v2 ██████████           50%

Phase 4:  v1                       0%
          v2 ████████████████████ 100%
```

**A/B Testing**:
```
┌──────────────┐
│   사용자 요청  │
└──────┬───────┘
       │ 라우팅 규칙 (헤더, 쿠키, 지역 등)
       ├──────────────┐
       ▼              ▼
  ┌────────┐    ┌────────┐
  │ 버전 A  │    │ 버전 B  │
  │(기존 UI)│    │(새 UI)  │
  └────────┘    └────────┘
       │              │
       ▼              ▼
  메트릭 수집 → 통계 분석 → 승자 결정
```

| 전략 | 다운타임 | 리소스 비용 | 롤백 속도 | 위험도 | 적합한 상황 |
|------|---------|------------|----------|--------|------------|
| Rolling | 없음 | 낮음 | 느림 | 중간 | 일반적 업데이트 |
| Blue-Green | 없음 | 높음 (2배) | 즉시 | 낮음 | 중요 서비스, 빠른 롤백 필요 |
| Canary | 없음 | 중간 | 빠름 | 낮음 | 점진적 검증 필요 |
| A/B Testing | 없음 | 중간 | 빠름 | 낮음 | 기능 실험, UX 비교 |

---

### 2.5 Day 30 네임스페이스/cgroup 연결

> Docker와 K8s의 컨테이너 격리는 Day 30에서 학습한 Linux 네임스페이스와 cgroup 위에 구축된다.

```
┌─────────────────────────────────────────────────────┐
│                    K8s / Docker                      │
│          (오케스트레이션 / 컨테이너 런타임)             │
├─────────────────────────────────────────────────────┤
│                   containerd / runc                   │
├──────────────────────┬──────────────────────────────┤
│   Linux Namespace    │         cgroup                │
│   (격리)             │         (자원 제한)            │
│                      │                               │
│  • PID NS → 프로세스  │  • cpu → CPU 시간 제한        │
│  • NET NS → 네트워크  │  • memory → 메모리 제한       │
│  • MNT NS → 파일시스템│  • blkio → 디스크 I/O 제한    │
│  • UTS NS → 호스트명  │  • pids → 프로세스 수 제한    │
│  • IPC NS → IPC      │                               │
│  • USER NS → UID/GID │                               │
├──────────────────────┴──────────────────────────────┤
│                   Linux Kernel                        │
└─────────────────────────────────────────────────────┘
```

**K8s resources 필드와 cgroup의 관계**:

```yaml
# K8s의 이 설정이...
resources:
  requests:
    cpu: "100m"      # → cgroup cpu.shares 설정
    memory: "128Mi"  # → 스케줄링 기준
  limits:
    cpu: "500m"      # → cgroup cpu.cfs_quota_us 설정
    memory: "512Mi"  # → cgroup memory.limit_in_bytes 설정 (초과 시 OOMKill)
```

Docker의 `--cpus`, `--memory` 플래그도 동일하게 cgroup을 통해 구현된다. 컨테이너는 결국 **네임스페이스로 격리된 프로세스 + cgroup으로 자원이 제한된 프로세스**이다.

---

## 3. 예시 (위 섹션에 통합)

위 각 개념 설명에 포함된 예시 요약:
- **Dockerfile**: 멀티스테이지 빌드 (Node.js)
- **Docker Compose**: 앱 + DB 구성
- **K8s YAML**: Deployment + Service + HPA
- **GitHub Actions**: CI/CD 파이프라인
- **배포 전략**: ASCII 다이어그램 4종

---

## 4. CS 활용

### 마이크로서비스 배포

```
┌─────────┐  ┌─────────┐  ┌─────────┐
│ User SVC│  │Order SVC│  │Pay SVC  │
│ Deploy  │  │ Deploy  │  │ Deploy  │
│ (v2.1)  │  │ (v1.3)  │  │ (v3.0)  │
└────┬────┘  └────┬────┘  └────┬────┘
     │            │            │
     └────────────┼────────────┘
                  │
          Service Mesh (Istio)
          → 트래픽 관리, mTLS, 관측성
```

- 각 서비스를 **독립적으로 빌드/배포** (서비스별 CI/CD 파이프라인)
- Canary 배포로 특정 서비스만 점진적 업데이트
- Service Mesh를 통한 서비스 간 통신 제어

### GitOps

```
Git Repo (선언적 상태) ──push──▶ ArgoCD/Flux ──sync──▶ K8s Cluster
                                     │
                                     ▼
                              상태 차이 감지 → 자동 조정
```

- **Git = Single Source of Truth**: 인프라와 앱 설정을 모두 Git으로 관리
- 변경 이력 추적, PR 기반 리뷰, 자동 롤백 가능

### 인프라 자동화

- **IaC (Infrastructure as Code)**: Terraform, Pulumi로 클러스터 프로비저닝
- **Helm Chart**: K8s 앱 패키징 및 버전 관리
- **모니터링**: Prometheus + Grafana로 메트릭 수집 → HPA 연동

---

## 5. 면접 질문 & 답변

### Q1. Docker 이미지 레이어는 왜 중요한가?

**A**: Docker 이미지는 Union File System 기반의 읽기 전용 레이어로 구성된다. 각 Dockerfile 명령이 하나의 레이어를 생성하며, 변경되지 않은 레이어는 캐시에서 재사용된다. 이로 인해:
- **빌드 속도 향상**: 변경된 레이어부터만 재빌드
- **저장 공간 절약**: 동일 베이스 이미지를 공유하는 컨테이너들이 레이어를 공유
- **배포 효율**: 레지스트리에서 변경된 레이어만 pull

따라서 Dockerfile 작성 시 변경 빈도가 낮은 명령(의존성 설치)을 위에, 높은 명령(소스 복사)을 아래에 배치하는 것이 핵심 최적화 전략이다.

### Q2. K8s에서 Pod가 직접 노출되지 않고 Service를 통하는 이유는?

**A**: Pod는 일시적(ephemeral)이다. 스케일링, 업데이트, 장애 시 Pod는 삭제되고 새로 생성되며, 이때 IP가 변경된다. Service는:
- **안정적 엔드포인트**: 고정 ClusterIP 또는 DNS 이름 제공
- **로드밸런싱**: selector로 매칭되는 Pod들에 트래픽 분산
- **서비스 디스커버리**: DNS 기반으로 다른 서비스가 이름으로 접근 가능

이를 통해 Pod의 생명주기와 무관하게 안정적인 네트워크 접근이 보장된다.

### Q3. CI/CD 파이프라인에서 컨테이너 이미지 태그로 `latest`를 쓰면 안 되는 이유는?

**A**: `latest` 태그는 다음 문제를 야기한다:
- **재현 불가능**: 동일 태그가 다른 이미지를 가리킬 수 있어 어떤 버전이 배포되었는지 추적 불가
- **캐시 문제**: K8s의 `imagePullPolicy: IfNotPresent` 시 노드에 캐시된 이전 `latest`를 사용할 수 있음
- **롤백 불가**: 이전 버전으로 돌아갈 명확한 참조점이 없음

대신 **Git SHA** (`myapp:abc123f`) 또는 **시맨틱 버전** (`myapp:v1.2.3`)을 사용하여 불변성과 추적 가능성을 확보해야 한다.

---

## 6. 핵심 질문 답변: Blue-Green vs Canary 상세 비교

### Blue-Green 배포

**동작 방식**: 동일한 프로덕션 환경 2세트(Blue/Green)를 유지하고, 새 버전을 비활성 환경에 배포한 뒤 로드밸런서/라우터를 전환하여 트래픽을 한 번에 이동시킨다.

**장점**:
- 즉시 롤백 가능 (라우터만 되돌리면 됨)
- 배포 전 새 환경을 충분히 테스트 가능
- 다운타임 제로

**단점**:
- 인프라 비용 2배 (동일 환경 2세트 유지)
- DB 스키마 변경 시 양쪽 호환성 관리 복잡
- 전환 순간 모든 사용자가 동시에 새 버전을 경험 → 숨겨진 버그 시 전체 영향

### Canary 배포

**동작 방식**: 새 버전을 소수의 Pod/인스턴스에만 배포하고, 전체 트래픽의 일부(예: 5%)만 라우팅한다. 메트릭(에러율, 레이턴시 등)을 모니터링하며 점진적으로 트래픽 비율을 높인다.

**장점**:
- 실제 프로덕션 트래픽으로 검증 → 스테이징에서 발견 못한 문제 조기 탐지
- 문제 발생 시 영향 범위가 제한적 (5%만 영향)
- 인프라 비용 효율적 (소수 인스턴스만 추가)

**단점**:
- 배포 완료까지 시간이 오래 걸림
- 정교한 트래픽 라우팅 인프라 필요 (Istio, Nginx 등)
- 모니터링/관측성 체계가 갖춰져야 의미 있음
- 두 버전이 동시에 서비스되므로 데이터 일관성 주의 필요

### 트레이드오프 요약

```
                    Blue-Green              Canary
                    ──────────              ──────
롤백 속도           ★★★★★ 즉시             ★★★★ 빠름
비용 효율           ★★ (2배 인프라)         ★★★★ (점진적 추가)
위험 노출           ★★ (전체 전환)          ★★★★★ (소수만 노출)
배포 속도           ★★★★★ (즉시 전환)      ★★ (점진적)
구현 복잡도         ★★★ (환경 2세트)        ★★ (트래픽 라우팅)
실 트래픽 검증      ✗ (전환 전 불가)         ✓ (핵심 장점)
```

**결론**: Blue-Green은 **빠른 전환과 즉시 롤백**이 중요한 경우에, Canary는 **위험을 최소화하며 실제 트래픽으로 검증**해야 하는 경우에 적합하다. 대규모 서비스에서는 Canary를 기본으로 사용하되, DB 마이그레이션 등 원자적 전환이 필요한 경우 Blue-Green을 병행하는 것이 일반적이다.

---

> 📝 다음 학습: Day 64  
> 🔙 이전 학습: Day 62  
> 🔗 관련: Day 30 (네임스페이스/cgroup) → 컨테이너의 커널 수준 격리 원리
