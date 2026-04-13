# Day 65 - 모니터링: 로깅, 메트릭, 분산 트레이싱

> 71일 CS 커리큘럼 — Day 65

---

## 1. 핵심 질문

> **분산 환경에서 하나의 요청을 추적하려면 무엇이 필요한가?**

마이크로서비스 아키텍처에서 단일 사용자 요청은 수십 개의 서비스를 거친다. 각 서비스가 독립적으로 로그를 남기면, 장애 발생 시 "어디서 느려졌는가?", "어떤 서비스가 실패했는가?"를 파악하기 극히 어렵다. 이 질문에 대한 답은 본 문서 마지막 섹션에서 상세히 다룬다.

---

## 2. 개념 설명

### 2.1 Observability 3요소

Observability(관측 가능성)란 시스템의 **외부 출력**만으로 **내부 상태**를 추론할 수 있는 능력이다.

```
┌─────────────────────────────────────────────────┐
│              Observability 3 Pillars             │
│                                                  │
│   ┌──────────┐  ┌──────────┐  ┌──────────────┐  │
│   │  Logs    │  │ Metrics  │  │   Traces     │  │
│   │ (이벤트) │  │ (수치)   │  │ (요청 흐름)  │  │
│   └────┬─────┘  └────┬─────┘  └──────┬───────┘  │
│        │             │               │           │
│   "무엇이       "얼마나          "어디서         │
│    일어났나?"    발생하나?"       느린가?"        │
└─────────────────────────────────────────────────┘
```

| 구분 | Logs | Metrics | Traces |
|------|------|---------|--------|
| 형태 | 텍스트/JSON 이벤트 | 숫자 시계열 | Span 트리 |
| 카디널리티 | 높음 | 낮음 | 중간 |
| 저장 비용 | 높음 | 낮음 | 중간 |
| 주 용도 | 디버깅, 감사 | 알럿, 대시보드 | 지연 분석, 의존성 파악 |
| 대표 도구 | ELK, Loki | Prometheus, Datadog | Jaeger, Zipkin |

---

### 2.2 로깅 (Logging)

#### 구조화 로깅 (Structured Logging)

비구조화 로그는 파싱이 어렵고 검색이 비효율적이다. **JSON 형태의 구조화 로그**가 표준이다.

```
# ❌ 비구조화 로그
2024-01-15 10:23:45 ERROR Failed to process order 12345 for user abc

# ✅ 구조화 로그 (JSON)
{
  "timestamp": "2024-01-15T10:23:45.123Z",
  "level": "ERROR",
  "service": "order-service",
  "trace_id": "abc123def456",
  "span_id": "span789",
  "user_id": "abc",
  "order_id": "12345",
  "message": "Failed to process order",
  "error": "InsufficientStockException"
}
```

#### 로그 레벨

```
TRACE → DEBUG → INFO → WARN → ERROR → FATAL
  │       │       │       │       │       │
  │       │       │       │       │       └─ 시스템 중단
  │       │       │       │       └─ 즉시 조치 필요
  │       │       │       └─ 잠재적 문제
  │       │       └─ 정상 운영 이벤트
  │       └─ 개발 시 디버깅
  └─ 매우 상세한 추적
```

- **프로덕션 기본**: `INFO` 이상
- **장애 시**: 동적으로 `DEBUG`로 전환 (feature flag 활용)

#### 중앙 집중 로깅

```
┌──────────┐     ┌──────────┐     ┌──────────┐
│ Service A│     │ Service B│     │ Service C│
│ (stdout) │     │ (stdout) │     │ (stdout) │
└────┬─────┘     └────┬─────┘     └────┬─────┘
     │                │                │
     └───────┬────────┴────────┬───────┘
             ▼                 ▼
     ┌──────────────┐  ┌──────────────┐
     │  Fluentd /   │  │  Promtail /  │
     │  Filebeat    │  │  Vector      │
     └──────┬───────┘  └──────┬───────┘
            ▼                  ▼
     ┌──────────────┐  ┌──────────────┐
     │Elasticsearch │  │   Grafana    │
     │  + Kibana    │  │   Loki       │
     │   (ELK)      │  │              │
     └──────────────┘  └──────────────┘
```

#### 로그 샘플링

대규모 트래픽에서 모든 로그를 저장하면 비용이 폭증한다.

- **Head-based 샘플링**: 요청 시작 시 확률적으로 결정 (예: 10%만 기록)
- **Tail-based 샘플링**: 요청 완료 후 에러/지연 기준으로 결정 (더 유용하지만 구현 복잡)
- **동적 샘플링**: 에러율 증가 시 샘플링 비율 자동 상향

---

### 2.3 메트릭 (Metrics)

#### 메트릭 타입

| 타입 | 설명 | 예시 |
|------|------|------|
| **Counter** | 단조 증가하는 누적값 | 총 요청 수, 에러 수 |
| **Gauge** | 증감 가능한 현재값 | CPU 사용률, 큐 길이 |
| **Histogram** | 값의 분포 (버킷 기반) | 응답 시간 분포 |
| **Summary** | 값의 분포 (분위수 기반) | p50, p95, p99 응답 시간 |

#### RED 메서드 (서비스 관점)

```
┌─────────────────────────────────────┐
│          RED Method                 │
│                                     │
│  R - Rate      : 초당 요청 수       │
│  E - Errors    : 초당 에러 수       │
│  D - Duration  : 요청 처리 시간     │
│                                     │
│  → 모든 서비스에 적용               │
└─────────────────────────────────────┘
```

#### USE 메서드 (리소스 관점)

```
┌─────────────────────────────────────┐
│          USE Method                 │
│                                     │
│  U - Utilization : 리소스 사용률    │
│  S - Saturation  : 포화도 (큐 길이) │
│  E - Errors      : 에러 수          │
│                                     │
│  → CPU, 메모리, 디스크, 네트워크    │
└─────────────────────────────────────┘
```

#### Prometheus + Grafana 아키텍처

```
┌──────────┐  /metrics   ┌────────────┐    ┌─────────┐
│ Service  │◄────────────│ Prometheus │───▶│ Grafana │
│ (계측)   │  pull 방식  │ (수집/저장)│    │ (시각화)│
└──────────┘             └─────┬──────┘    └─────────┘
                               │
                         ┌─────▼──────┐
                         │Alertmanager│
                         │ (알럿 발송)│
                         └────────────┘
```

---

### 2.4 분산 트레이싱 (Distributed Tracing)

#### 핵심 개념

```
Trace (전체 요청의 여정)
│
├── Span A: API Gateway (0ms ~ 250ms)
│   │
│   ├── Span B: Auth Service (10ms ~ 50ms)
│   │
│   └── Span C: Order Service (55ms ~ 230ms)
│       │
│       ├── Span D: DB Query (60ms ~ 120ms)
│       │
│       └── Span E: Payment Service (125ms ~ 220ms)
│           │
│           └── Span F: External API (130ms ~ 210ms)
```

| 용어 | 설명 |
|------|------|
| **Trace** | 하나의 요청이 시스템을 통과하는 전체 경로. 고유한 `trace_id`로 식별 |
| **Span** | Trace 내 하나의 작업 단위. 고유한 `span_id`와 부모 `parent_span_id` 보유 |
| **Context Propagation** | 서비스 간 호출 시 trace_id/span_id를 HTTP 헤더 등으로 전파하는 메커니즘 |

#### Context Propagation 흐름

```
Client → API Gateway → Order Service → Payment Service
         │                │                │
         │ trace_id: T1   │ trace_id: T1   │ trace_id: T1
         │ span_id: S1    │ span_id: S2    │ span_id: S3
         │                │ parent: S1     │ parent: S2
         │                │                │
    ─────┴────────────────┴────────────────┴──────────▶
    HTTP Header: traceparent: 00-<trace_id>-<span_id>-01
```

W3C Trace Context 표준 헤더:
```
traceparent: 00-0af7651916cd43dd8448eb211c80319c-b7ad6b7169203331-01
             │   │                                │                │
             │   trace-id (128bit)                span-id (64bit)  flags
             version
```

#### OpenTelemetry

OpenTelemetry(OTel)는 로그, 메트릭, 트레이스를 **통합 수집**하는 벤더 중립 표준이다.

```
┌──────────┐    ┌───────────────────┐    ┌──────────┐
│   App    │───▶│  OTel Collector   │───▶│  Jaeger  │
│ (OTel   │    │                   │───▶│  Zipkin  │
│  SDK)    │    │ - Receive         │───▶│  Tempo   │
└──────────┘    │ - Process         │    └──────────┘
                │ - Export          │
                └───────────────────┘
```

---

### 2.5 알럿 (Alerting)

#### 알럿 설계 원칙

1. **증상 기반 알럿** (원인 기반 ✕): "CPU 90%" 대신 "에러율 5% 초과" 또는 "p99 지연 2초 초과"
2. **실행 가능한 알럿**: 알럿을 받은 사람이 즉시 행동할 수 있어야 함
3. **적절한 심각도**: Critical / Warning / Info 구분
4. **중복 제거**: 같은 알럿 반복 발송 방지 (grouping, inhibition)

#### 알럿 피로 (Alert Fatigue)

```
알럿 과다 → 무시 습관 → 진짜 장애 놓침 → 서비스 중단
```

대응 방안:
- 불필요한 알럿 주기적 정리 (알럿 리뷰 미팅)
- 임계값 튜닝 (너무 민감하지 않게)
- 알럿에 Runbook 링크 첨부
- 에스컬레이션 정책 수립

---

## 3. 예시 코드

### 3.1 구조화 로그 (Python)

```python
import logging, json, sys

class JSONFormatter(logging.Formatter):
    def format(self, record):
        return json.dumps({
            "timestamp": self.formatTime(record),
            "level": record.levelname,
            "service": "order-service",
            "message": record.getMessage(),
            "trace_id": getattr(record, "trace_id", None),
        })

handler = logging.StreamHandler(sys.stdout)
handler.setFormatter(JSONFormatter())
logger = logging.getLogger("app")
logger.addHandler(handler)
logger.setLevel(logging.INFO)

logger.info("Order created", extra={"trace_id": "abc-123"})
# 출력: {"timestamp": "...", "level": "INFO", "service": "order-service",
#        "message": "Order created", "trace_id": "abc-123"}
```

### 3.2 Prometheus 메트릭 (Python)

```python
from prometheus_client import Counter, Histogram, start_http_server

REQUEST_COUNT = Counter("http_requests_total", "Total requests", ["method", "endpoint", "status"])
REQUEST_DURATION = Histogram("http_request_duration_seconds", "Request duration", ["endpoint"])

# 사용
REQUEST_COUNT.labels(method="GET", endpoint="/orders", status="200").inc()
with REQUEST_DURATION.labels(endpoint="/orders").time():
    process_request()

start_http_server(8000)  # /metrics 엔드포인트 노출
```

### 3.3 OpenTelemetry 트레이싱 (Python)

```python
from opentelemetry import trace
from opentelemetry.sdk.trace import TracerProvider
from opentelemetry.sdk.trace.export import BatchSpanProcessor
from opentelemetry.exporter.otlp.proto.grpc.trace_exporter import OTLPSpanExporter

provider = TracerProvider()
provider.add_span_processor(BatchSpanProcessor(OTLPSpanExporter(endpoint="http://otel-collector:4317")))
trace.set_tracer_provider(provider)
tracer = trace.get_tracer("order-service")

def create_order(user_id, items):
    with tracer.start_as_current_span("create_order", attributes={"user_id": user_id}) as span:
        with tracer.start_as_current_span("validate_stock"):
            validate(items)
        with tracer.start_as_current_span("process_payment"):
            charge(user_id, items)
        span.set_attribute("order.item_count", len(items))
```

---

## 4. CS 활용

### 4.1 SRE 문화와 Observability

SRE(Site Reliability Engineering)는 Google에서 시작된 운영 철학으로, Observability가 핵심 기반이다.

```
┌──────────────────────────────────────────────┐
│               SRE 핵심 개념                   │
│                                              │
│  SLI (Service Level Indicator)               │
│  → 측정 가능한 지표 (예: 성공률, 지연 시간)  │
│                                              │
│  SLO (Service Level Objective)               │
│  → 내부 목표 (예: 가용성 99.95%)             │
│                                              │
│  SLA (Service Level Agreement)               │
│  → 고객과의 계약 (SLO 미달 시 보상)          │
│                                              │
│  Error Budget = 1 - SLO                      │
│  → 99.95% SLO → 0.05% = 월 ~21.6분 허용     │
└──────────────────────────────────────────────┘
```

| 개념 | 예시 |
|------|------|
| SLI | 최근 5분간 HTTP 200 응답 비율 |
| SLO | 월간 가용성 99.95% |
| SLA | 99.9% 미달 시 크레딧 10% 환불 |
| Error Budget | 월 43,200분 × 0.05% = 21.6분 |

### 4.2 장애 대응 프로세스

```
1. 탐지 (Detection)
   └─ 알럿 수신 → 온콜 엔지니어 확인

2. 분류 (Triage)
   └─ 심각도 판단 → 영향 범위 파악

3. 완화 (Mitigation)
   └─ 롤백, 스케일 아웃, 트래픽 전환 등 즉시 조치

4. 해결 (Resolution)
   └─ 근본 원인 수정 및 배포

5. 사후 분석 (Postmortem)
   └─ 비난 없는 회고 → 타임라인 정리 → 재발 방지 액션 아이템
```

Observability 도구 활용 흐름:
```
알럿 발생 (Metrics)
  → 대시보드에서 이상 패턴 확인 (Grafana)
  → 해당 시간대 트레이스 조회 (Jaeger)
  → 느린 Span의 서비스 로그 확인 (Loki/ELK)
  → 근본 원인 파악 및 수정
```

---

## 5. 면접 질문 & 답변

### Q1. 로그, 메트릭, 트레이스의 차이점과 각각 언제 사용하는지 설명하세요.

**A1.**

- **로그**: 개별 이벤트의 상세 기록. 디버깅과 감사 추적에 사용. 카디널리티가 높아 저장 비용이 크므로 구조화 로깅과 샘플링이 중요하다.
- **메트릭**: 시간에 따른 수치 데이터. 시스템 상태 모니터링과 알럿에 사용. 카디널리티가 낮아 장기 보관에 적합하다. RED(서비스)와 USE(리소스) 메서드로 체계적으로 수집한다.
- **트레이스**: 분산 시스템에서 요청의 전체 경로를 추적. 지연 병목 분석과 서비스 간 의존성 파악에 사용. Trace ID로 여러 서비스의 Span을 연결한다.

세 가지는 상호 보완적이다. 메트릭으로 이상을 감지하고, 트레이스로 문제 서비스를 특정하고, 로그로 근본 원인을 파악하는 것이 일반적인 디버깅 흐름이다.

---

### Q2. Prometheus의 Pull 방식과 Push 방식의 차이점, 그리고 Pull 방식의 장점은?

**A2.**

- **Pull 방식** (Prometheus): 모니터링 서버가 주기적으로 대상의 `/metrics` 엔드포인트를 스크래핑한다.
- **Push 방식** (Graphite, StatsD): 애플리케이션이 메트릭을 모니터링 서버로 직접 전송한다.

Pull 방식의 장점:
1. **서비스 디스커버리 연동**: 대상이 살아있는지 자체적으로 확인 가능 (스크래핑 실패 = 다운)
2. **부하 제어**: 수집 주기를 중앙에서 관리
3. **디버깅 용이**: 브라우저로 `/metrics` 직접 확인 가능
4. **방화벽 친화적**: 모니터링 서버만 아웃바운드 연결

단, 수명이 짧은 배치 작업은 Pull로 수집이 어려워 Pushgateway를 보조적으로 사용한다.

---

### Q3. 분산 트레이싱에서 샘플링이 필요한 이유와 Head-based vs Tail-based 샘플링의 차이를 설명하세요.

**A3.**

모든 요청을 트레이싱하면 네트워크 대역폭, 저장 비용, 처리 오버헤드가 급증한다. 대규모 시스템에서는 샘플링이 필수다.

- **Head-based 샘플링**: 요청 진입 시점에 확률적으로 수집 여부를 결정한다. 구현이 단순하고 오버헤드가 낮지만, 에러가 발생한 요청이 샘플링에서 제외될 수 있다.
- **Tail-based 샘플링**: 요청이 완료된 후 결과(에러, 높은 지연 등)를 보고 수집 여부를 결정한다. 중요한 트레이스를 놓치지 않지만, 모든 Span을 임시 버퍼에 보관해야 하므로 메모리 사용량이 높고 구현이 복잡하다.

실무에서는 두 방식을 조합한다: 기본적으로 Head-based 1% 샘플링을 적용하되, 에러 또는 p99 이상 지연 요청은 Tail-based로 100% 수집한다.

---

## 6. 핵심 질문 답변

> **분산 환경에서 하나의 요청을 추적하려면 무엇이 필요한가?**

### Trace ID와 Span ID

분산 추적의 핵심은 **전역 고유 식별자**를 요청에 부여하고, 모든 서비스가 이를 전파하는 것이다.

```
[Client]
  │
  │  trace_id: T1 (최초 생성)
  │  span_id:  S1
  ▼
[API Gateway]  ──HTTP Header로 전파──▶  [Order Service]
  trace_id: T1                           trace_id: T1
  span_id:  S1                           span_id:  S2
                                         parent:   S1
                                              │
                                              ▼
                                         [Payment Service]
                                           trace_id: T1
                                           span_id:  S3
                                           parent:   S2
```

### Context Propagation 상세

Context Propagation은 서비스 간 호출 시 추적 컨텍스트를 전달하는 메커니즘이다.

**전파 방식:**

| 프로토콜 | 전파 방법 |
|----------|-----------|
| HTTP | `traceparent` 헤더 (W3C 표준) |
| gRPC | Metadata |
| 메시지 큐 | 메시지 헤더/속성 |
| 비동기 작업 | 컨텍스트를 명시적으로 전달 |

**동작 원리:**

```
1. 최초 요청 진입 → Trace ID 생성 (128-bit 랜덤)
2. 각 서비스 진입 → 새 Span ID 생성, 호출자의 Span ID를 Parent로 설정
3. 서비스 간 호출 → HTTP 헤더에 trace_id + 현재 span_id 삽입
4. 수신 서비스 → 헤더에서 컨텍스트 추출, 새 Span 시작
5. 모든 Span이 수집기(Jaeger 등)로 전송 → trace_id로 조합하여 트리 구성
```

**필요한 3가지 요소 정리:**

1. **고유 식별자**: Trace ID (요청 전체), Span ID (개별 작업)
2. **전파 메커니즘**: W3C Trace Context 헤더, 메시지 속성 등
3. **수집 및 조합 시스템**: OpenTelemetry Collector → Jaeger/Zipkin에서 Span을 Trace로 재구성

이 세 가지가 갖춰지면, 수십 개 서비스를 거치는 요청도 하나의 Trace로 시각화하여 병목 지점을 정확히 파악할 수 있다.

---

> 📅 Day 65 완료 — 다음: Day 66
