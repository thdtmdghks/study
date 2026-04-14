# Day 34 - 네트워크: TCP 혼잡제어, 소켓 프로그래밍

> 71일 CS 커리큘럼 - Day 34

---

## 1. 핵심 질문

> **슬로우 스타트(Slow Start)와 혼잡 회피(Congestion Avoidance)의 전환 시점은 언제인가?**

TCP 송신자는 네트워크 상태를 모른 채 데이터를 보내기 시작한다. 너무 빠르면 혼잡이 발생하고, 너무 느리면 대역폭을 낭비한다. 이 두 단계의 전환 기준이 되는 것이 바로 `ssthresh`(Slow Start Threshold)이다. 이 문서에서 그 메커니즘을 상세히 다룬다.

---

## 2. 개념 설명

### 2.1 TCP 혼잡제어 기본 메커니즘

TCP 혼잡제어는 네트워크에 과도한 트래픽이 유입되는 것을 방지하기 위한 **송신 측** 메커니즘이다. 핵심 변수는 다음과 같다:

| 변수 | 설명 |
|------|------|
| `cwnd` | Congestion Window. 송신자가 ACK 없이 보낼 수 있는 최대 데이터량 |
| `ssthresh` | Slow Start Threshold. 슬로우 스타트와 혼잡 회피의 경계값 |
| `rwnd` | Receiver Window. 수신자가 광고하는 수신 버퍼 크기 |
| 실제 전송량 | `min(cwnd, rwnd)` |

#### 2.1.1 슬로우 스타트 (Slow Start)

- **초기 상태**: `cwnd = 1 MSS` (Maximum Segment Size, 보통 1460 bytes)
- **동작**: ACK를 받을 때마다 `cwnd += 1 MSS`
- **결과**: RTT마다 cwnd가 **2배**로 증가 (지수적 증가)
- **종료 조건**: `cwnd >= ssthresh`에 도달하면 혼잡 회피로 전환

```
RTT 1: cwnd = 1 MSS  → 1개 세그먼트 전송
RTT 2: cwnd = 2 MSS  → 2개 세그먼트 전송
RTT 3: cwnd = 4 MSS  → 4개 세그먼트 전송
RTT 4: cwnd = 8 MSS  → 8개 세그먼트 전송
...
```

#### 2.1.2 혼잡 회피 (Congestion Avoidance) - AIMD

`cwnd >= ssthresh`가 되면 혼잡 회피 단계에 진입한다.

- **Additive Increase**: RTT마다 `cwnd += 1 MSS` (선형 증가)
- **Multiplicative Decrease**: 패킷 손실 감지 시 `cwnd = cwnd / 2`

```
AIMD 동작:
cwnd = 16 → 17 → 18 → 19 → 20 → [손실!] → 10 → 11 → 12 → ...
                                              ↑ cwnd 절반으로
```

#### 2.1.3 빠른 재전송 (Fast Retransmit)

- **3개의 중복 ACK** 수신 시 타임아웃을 기다리지 않고 즉시 재전송
- 타임아웃 기반 재전송보다 훨씬 빠른 복구 가능

```
송신자          수신자
Seg 1  ──→     ACK 2
Seg 2  ──→     ACK 3
Seg 3  ──X     (손실)
Seg 4  ──→     ACK 3 (중복 1)
Seg 5  ──→     ACK 3 (중복 2)
Seg 6  ──→     ACK 3 (중복 3) ← 3번째 중복 ACK!
Seg 3  ──→     (즉시 재전송)
```

#### 2.1.4 빠른 복구 (Fast Recovery)

- 빠른 재전송 후 슬로우 스타트로 돌아가지 않고 혼잡 회피 단계에서 계속 진행
- `ssthresh = cwnd / 2`, `cwnd = ssthresh + 3 MSS`
- 중복 ACK가 계속 오면 `cwnd += 1 MSS`
- 새로운 ACK 수신 시 `cwnd = ssthresh`로 설정 후 혼잡 회피 진입

#### 2.1.5 ssthresh의 역할

```
초기값: ssthresh = 65535 bytes (일반적)

패킷 손실 발생 시:
  - 타임아웃:     ssthresh = cwnd / 2, cwnd = 1 MSS (슬로우 스타트 재진입)
  - 3중복 ACK:   ssthresh = cwnd / 2, cwnd = ssthresh (빠른 복구)
```

### 2.2 혼잡 제어 알고리즘 비교

#### TCP Tahoe (1988)

가장 초기의 혼잡 제어 알고리즘이다.

- 슬로우 스타트 + 혼잡 회피 + 빠른 재전송
- **손실 감지 시** (타임아웃 또는 3중복 ACK 모두): `ssthresh = cwnd / 2`, `cwnd = 1 MSS`
- 항상 슬로우 스타트부터 재시작 → **복구가 느림**

#### TCP Reno (1990)

Tahoe에 **빠른 복구**를 추가했다.

- 타임아웃: Tahoe와 동일 (`cwnd = 1`)
- 3중복 ACK: `ssthresh = cwnd / 2`, `cwnd = ssthresh` → 빠른 복구 진입
- **한계**: 같은 윈도우에서 여러 패킷 손실 시 성능 저하

#### TCP NewReno (1999)

Reno의 다중 패킷 손실 문제를 개선했다.

- **Partial ACK** 처리: 빠른 복구 중 부분 ACK를 받으면 추가 손실로 판단하고 즉시 재전송
- 빠른 복구를 모든 손실 패킷이 복구될 때까지 유지
- SACK 없이도 다중 손실 처리 가능

#### CUBIC (2008, Linux 기본)

현재 Linux의 기본 혼잡 제어 알고리즘이다.

- **3차 함수(cubic function)** 기반으로 cwnd 증가
- 손실 직전의 cwnd(`Wmax`)를 기억하고, 이를 기준으로 윈도우 크기 조절
- 고대역폭·고지연(BDP가 큰) 네트워크에서 우수한 성능

```
CUBIC 윈도우 함수:
W(t) = C × (t - K)³ + Wmax

여기서:
  C = 스케일링 상수 (0.4)
  K = ³√(Wmax × β / C)  (Wmax에 도달하는 시간)
  β = 감소 계수 (0.7, 즉 손실 시 cwnd × 0.7)
  Wmax = 손실 직전 cwnd
```

#### BBR (2016, Google)

손실 기반이 아닌 **모델 기반** 혼잡 제어이다.

- **BtlBw** (Bottleneck Bandwidth)와 **RTprop** (Round-trip propagation time) 측정
- 최적 전송률 = `BtlBw × RTprop`
- 패킷 손실이 아닌 **실제 대역폭과 지연**을 기반으로 판단
- 4단계 상태 머신: Startup → Drain → ProbeBW → ProbeRTT

```
BBR 상태 전이:
┌──────────┐    BtlBw 포화    ┌────────┐    큐 비움    ┌──────────┐
│ Startup  │ ──────────────→ │ Drain  │ ────────────→ │ ProbeBW  │
│ (지수증가)│                  │(큐 배출)│               │(대역폭탐색)│
└──────────┘                  └────────┘               └─────┬────┘
                                                             │
                                                    10초마다  ↓
                                                       ┌──────────┐
                                                       │ ProbeRTT │
                                                       │(RTT 측정) │
                                                       └──────────┘
```

### 2.3 소켓 프로그래밍

#### 소켓이란?

소켓은 네트워크 통신의 **엔드포인트**로, 애플리케이션과 전송 계층 사이의 인터페이스이다. `(IP 주소, 포트 번호)` 쌍으로 식별된다.

#### TCP 서버/클라이언트 흐름

```
        서버                              클라이언트
   ┌────────────┐                    ┌────────────┐
   │  socket()  │                    │  socket()  │
   └─────┬──────┘                    └─────┬──────┘
   ┌─────▼──────┐                          │
   │   bind()   │                          │
   └─────┬──────┘                          │
   ┌─────▼──────┐                          │
   │  listen()  │                          │
   └─────┬──────┘                          │
   ┌─────▼──────┐    3-way handshake ┌─────▼──────┐
   │  accept()  │ ◄────────────────► │ connect()  │
   └─────┬──────┘                    └─────┬──────┘
   ┌─────▼──────┐                    ┌─────▼──────┐
   │   read()   │ ◄──── 데이터 ────── │  write()   │
   └─────┬──────┘                    └─────┬──────┘
   ┌─────▼──────┐                    ┌─────▼──────┐
   │  write()   │ ──── 데이터 ──────► │   read()   │
   └─────┬──────┘                    └─────┬──────┘
   ┌─────▼──────┐                    ┌─────▼──────┐
   │  close()   │                    │  close()   │
   └────────────┘                    └────────────┘
```

각 시스템 콜의 역할:

| 함수 | 설명 |
|------|------|
| `socket()` | 소켓 파일 디스크립터 생성 |
| `bind()` | 소켓에 IP 주소와 포트 번호 바인딩 |
| `listen()` | 연결 대기 상태로 전환, backlog 큐 크기 설정 |
| `accept()` | 클라이언트 연결 수락, 새로운 소켓 FD 반환 |
| `connect()` | 서버에 연결 요청 (3-way handshake 시작) |
| `read()/write()` | 데이터 송수신 |
| `close()` | 연결 종료 (4-way handshake) |

#### UDP 소켓

TCP와 달리 연결 설정 없이 데이터그램을 주고받는다.

```
        서버                              클라이언트
   ┌────────────┐                    ┌────────────┐
   │  socket()  │                    │  socket()  │
   └─────┬──────┘                    └─────┬──────┘
   ┌─────▼──────┐                          │
   │   bind()   │                          │
   └─────┬──────┘                          │
   ┌─────▼──────┐                    ┌─────▼──────┐
   │ recvfrom() │ ◄──── 데이터 ────── │  sendto()  │
   └─────┬──────┘                    └─────┬──────┘
   ┌─────▼──────┐                    ┌─────▼──────┐
   │  sendto()  │ ──── 데이터 ──────► │ recvfrom() │
   └─────┬──────┘                    └─────┬──────┘
   ┌─────▼──────┐                    ┌─────▼──────┐
   │  close()   │                    │  close()   │
   └────────────┘                    └────────────┘
```

- `connect()`, `listen()`, `accept()` 불필요
- `sendto()`/`recvfrom()`으로 매번 목적지 주소 지정

### 2.4 블로킹 vs 논블로킹 소켓

| 구분 | 블로킹 | 논블로킹 |
|------|--------|----------|
| `read()` | 데이터가 올 때까지 스레드 대기 | 데이터 없으면 즉시 `EAGAIN` 반환 |
| `write()` | 버퍼 공간 생길 때까지 대기 | 버퍼 가득 차면 즉시 `EAGAIN` 반환 |
| `accept()` | 연결 요청 올 때까지 대기 | 요청 없으면 즉시 `EAGAIN` 반환 |
| `connect()` | 연결 완료까지 대기 | 즉시 반환, `EINPROGRESS` |
| 장점 | 구현 단순 | 하나의 스레드로 다수 연결 처리 가능 |
| 단점 | 연결당 스레드 필요 → 확장성 한계 | 구현 복잡, 이벤트 루프 필요 |

논블로킹 소켓은 보통 **I/O 멀티플렉싱**과 함께 사용한다:

- `select()`: 가장 오래된 방식, FD 수 제한 (보통 1024)
- `poll()`: FD 수 제한 없음, 하지만 매번 전체 FD 스캔
- `epoll()` (Linux): 이벤트 기반, O(1) 성능, 대규모 서버의 표준
- `kqueue()` (macOS/BSD): epoll과 유사한 이벤트 기반 I/O

```c
// 논블로킹 소켓 설정 (C)
int flags = fcntl(sockfd, F_GETFL, 0);
fcntl(sockfd, F_SETFL, flags | O_NONBLOCK);
```

---

## 3. 예시

### 3.1 cwnd 변화 그래프 (Reno 기준)

※ 아래 그래프는 설명을 위해 ssthresh=16으로 가정. 실제 초기값은 65535 bytes가 일반적이다.

```
cwnd
(MSS)
  32 │                              ╱×
     │                            ╱
  28 │                          ╱
     │                        ╱
  24 │                      ╱          ← 혼잡 회피 (선형 증가)
     │                    ╱
  20 │                  ╱
     │                ╱
  16 │──────────────×─                 ← ssthresh = 16 (초기)
     │            ╱
   8 │          ╱      ← 슬로우 스타트 (지수 증가)
     │        ╱
   4 │      ╱
     │    ╱
   2 │  ╱
   1 │╱
     └──────────────────────────────────→ RTT
      1  2  3  4  5  6  7  8  9  10 11

  × = 패킷 손실 발생 지점

  [손실 후 - Reno]
  ssthresh = 32 / 2 = 16 (새 ssthresh)
  cwnd = 16 (빠른 복구, 3중복 ACK인 경우)

cwnd
(MSS)
  32 │                                          ╱
     │                                        ╱
  28 │                                      ╱
     │                                    ╱
  24 │                                  ╱
     │                                ╱
  20 │                              ╱
     │                            ╱
  16 │──────────────────────────×─     ← 새 ssthresh에서 혼잡 회피 재개
     │                        ╱
   8 │                      ╱
     │                    ╱
   4 │                  ╱
     │                ╱
   2 │              ╱
   1 │            ╱
     └──────────────────────────────────→ RTT
               12 13 14 15 16 17 18 19 20
```

### 3.2 TCP 서버/클라이언트 코드 (Python)

**TCP 서버:**

```python
import socket

server = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
server.setsockopt(socket.SOL_SOCKET, socket.SO_REUSEADDR, 1)
server.bind(('0.0.0.0', 8080))
server.listen(5)
print("서버 대기 중 :8080")

conn, addr = server.accept()
print(f"연결: {addr}")

data = conn.recv(1024)
print(f"수신: {data.decode()}")
conn.send("응답 완료".encode())

conn.close()
server.close()
```

**TCP 클라이언트:**

```python
import socket

client = socket.socket(socket.AF_INET, socket.SOCK_STREAM)
client.connect(('127.0.0.1', 8080))

client.send("Hello Server".encode())
response = client.recv(1024)
print(f"응답: {response.decode()}")

client.close()
```

**TCP 에코 서버 (C):**

```c
#include <stdio.h>
#include <string.h>
#include <unistd.h>
#include <arpa/inet.h>

int main() {
    int serv = socket(AF_INET, SOCK_STREAM, 0);
    struct sockaddr_in addr = {
        .sin_family = AF_INET,
        .sin_addr.s_addr = INADDR_ANY,
        .sin_port = htons(8080)
    };
    bind(serv, (struct sockaddr*)&addr, sizeof(addr));
    listen(serv, 5);

    struct sockaddr_in cli_addr;
    socklen_t cli_len = sizeof(cli_addr);
    int conn = accept(serv, (struct sockaddr*)&cli_addr, &cli_len);

    char buf[1024];
    int n = read(conn, buf, sizeof(buf));
    write(conn, buf, n);  // 에코

    close(conn);
    close(serv);
    return 0;
}
```

### 3.3 CUBIC vs BBR 비교

| 항목 | CUBIC | BBR |
|------|-------|-----|
| 혼잡 감지 방식 | 패킷 손실 기반 | 대역폭/RTT 모델 기반 |
| 윈도우 증가 | 3차 함수 | BtlBw × RTprop |
| 손실 반응 | cwnd × 0.7 | 손실에 직접 반응하지 않음 |
| 버퍼블로트 | 취약 (큐를 채움) | 강함 (큐를 최소화) |
| 공정성 | 같은 알고리즘 간 공정 | CUBIC과 공존 시 대역폭 독점 가능 |
| 적합 환경 | 일반 인터넷 | 고지연, 손실 많은 네트워크 |
| Linux 설정 | `net.ipv4.tcp_congestion_control=cubic` | `net.ipv4.tcp_congestion_control=bbr` |

```bash
# Linux에서 혼잡 제어 알고리즘 확인/변경
sysctl net.ipv4.tcp_congestion_control
sudo sysctl -w net.ipv4.tcp_congestion_control=bbr

# 사용 가능한 알고리즘 목록
sysctl net.ipv4.tcp_available_congestion_control
```

---

## 4. CS 활용

### 4.1 데이터센터 네트워크 튜닝

데이터센터 내부는 RTT가 매우 짧고(< 1ms) 대역폭이 높다(10~100Gbps).

- **DCTCP** (Data Center TCP): ECN(Explicit Congestion Notification) 기반으로 혼잡 정도에 비례하여 cwnd 조절
- 초기 cwnd 튜닝: `ip route change default via <gw> initcwnd 10`
- TCP 버퍼 크기 최적화: `net.core.rmem_max`, `net.core.wmem_max`
- 짧은 RTT 환경에서는 슬로우 스타트가 빠르게 끝나므로 `initcwnd`를 크게 설정

### 4.2 CDN 성능 최적화

CDN은 사용자와 가까운 엣지 서버에서 콘텐츠를 제공한다.

- **RTT 감소**: 물리적 거리가 가까워 슬로우 스타트 단계에서 더 빠르게 대역폭 확보
- **TCP 연결 재사용**: HTTP Keep-Alive로 이미 cwnd가 커진 연결을 재활용
- **BBR 적용**: Google CDN은 BBR을 사용하여 손실이 있는 장거리 구간에서도 높은 처리량 유지
- **TLS 1.3 + TCP Fast Open**: 연결 설정 시간 최소화 (0-RTT)

### 4.3 동영상 스트리밍

- **적응형 비트레이트 스트리밍** (ABR): TCP 처리량에 따라 동영상 품질을 동적 조절
- 버퍼 기반 알고리즘: TCP cwnd가 충분히 크면 고화질, 작으면 저화질 선택
- BBR이 스트리밍에 유리한 이유: 버퍼블로트를 줄여 지연 변동(jitter)을 최소화
- YouTube, Netflix 등은 QUIC(UDP 기반) + BBR 조합으로 전환 중

```
TCP 처리량과 스트리밍 품질 관계:

처리량 (Mbps)    화질
─────────────────────
< 1.5            360p
1.5 ~ 4          480p
4 ~ 8            720p (HD)
8 ~ 16           1080p (Full HD)
16 ~ 35          4K (UHD)
```

---

## 5. 면접 질문 & 답변

### Q1. TCP Reno에서 타임아웃과 3중복 ACK의 처리 차이를 설명하세요.

**A1.**

두 가지 모두 패킷 손실을 감지하는 방법이지만, 네트워크 상태에 대한 판단이 다르다.

**타임아웃 (심각한 혼잡)**:
- 네트워크가 심하게 혼잡하여 ACK 자체가 돌아오지 않는 상황
- `ssthresh = cwnd / 2`
- `cwnd = 1 MSS`로 리셋
- **슬로우 스타트부터 재시작** → 보수적 대응

**3중복 ACK (경미한 혼잡)**:
- 일부 패킷은 도착하고 있으므로 네트워크가 아직 동작 중
- `ssthresh = cwnd / 2`
- `cwnd = ssthresh` (빠른 복구 진입)
- **혼잡 회피부터 재시작** → 공격적 대응

핵심은 3중복 ACK는 "네트워크가 아직 살아있다"는 신호이므로 덜 보수적으로 반응한다는 것이다.

---

### Q2. 소켓 프로그래밍에서 `listen()`의 backlog 파라미터는 무엇이며, 왜 중요한가요?

**A2.**

`listen(fd, backlog)`의 backlog는 **완료된 연결 대기 큐(completed connection queue)** 의 최대 크기를 지정한다.

TCP 서버에는 두 개의 큐가 존재한다:
1. **SYN 큐 (미완료 연결 큐)**: SYN을 받고 SYN-ACK를 보낸 상태 (3-way handshake 진행 중)
2. **Accept 큐 (완료 연결 큐)**: 3-way handshake가 완료되어 `accept()` 호출을 기다리는 연결

backlog가 중요한 이유:
- 값이 너무 작으면: 동시 연결 요청이 많을 때 연결 거부 발생
- 값이 너무 크면: 메모리 낭비, SYN Flood 공격에 취약
- Linux에서 실제 상한: `net.core.somaxconn` (기본 4096)
- 실무에서는 보통 `128 ~ 4096` 사이로 설정

```python
# 일반적인 설정
server.listen(128)

# 고성능 서버
server.listen(4096)
```

---

### Q3. CUBIC과 BBR 중 어떤 상황에서 어떤 알고리즘을 선택해야 하나요?

**A3.**

**CUBIC을 선택하는 경우:**
- 일반적인 인터넷 환경 (손실률 낮음)
- 다른 TCP 흐름과의 공정성이 중요한 경우
- 기존 인프라와의 호환성이 필요한 경우
- 대부분의 Linux 서버 기본 설정으로 충분한 경우

**BBR을 선택하는 경우:**
- 장거리 네트워크 (높은 RTT, 예: 대륙 간 통신)
- 패킷 손실이 빈번한 환경 (무선 네트워크, 위성 통신)
- 동영상 스트리밍 등 지연에 민감한 서비스
- 버퍼블로트가 문제되는 네트워크

**주의사항:**
- BBR은 CUBIC 흐름과 공존 시 대역폭을 과도하게 점유할 수 있음
- BBRv2에서 공정성 문제를 개선 중
- 실제 적용 전 A/B 테스트로 성능 비교 필수

---

## 6. 핵심 질문 답변

> **슬로우 스타트와 혼잡 회피의 전환 시점은 언제인가?**

### 전환의 핵심: `cwnd`와 `ssthresh`의 관계

TCP 혼잡제어에서 슬로우 스타트와 혼잡 회피의 전환은 **`cwnd`가 `ssthresh`에 도달하는 순간** 발생한다.

#### 상세 메커니즘

```
┌─────────────────────────────────────────────────────────┐
│                    전환 규칙 정리                          │
├─────────────────────────────────────────────────────────┤
│                                                         │
│  if cwnd < ssthresh:                                    │
│      → 슬로우 스타트 (지수적 증가)                         │
│      → ACK마다: cwnd += 1 MSS                           │
│      → RTT마다: cwnd × 2                                │
│                                                         │
│  if cwnd >= ssthresh:                                   │
│      → 혼잡 회피 (선형 증가)                               │
│      → RTT마다: cwnd += 1 MSS                           │
│                                                         │
│  if 타임아웃 발생:                                        │
│      → ssthresh = cwnd / 2                              │
│      → cwnd = 1 MSS                                     │
│      → 슬로우 스타트 재진입                                │
│                                                         │
│  if 3중복 ACK (Reno):                                    │
│      → ssthresh = cwnd / 2                              │
│      → cwnd = ssthresh                                  │
│      → 빠른 복구 → 혼잡 회피                               │
│                                                         │
└─────────────────────────────────────────────────────────┘
```

#### 전체 생명주기 예시

```
시간  cwnd   ssthresh  상태           이벤트
────  ─────  ────────  ────────────   ──────────────
 0    1      64        슬로우 스타트    연결 시작
 1    2      64        슬로우 스타트    ACK 수신
 2    4      64        슬로우 스타트    ACK 수신
 3    8      64        슬로우 스타트    ACK 수신
 4    16     64        슬로우 스타트    ACK 수신
 5    32     64        슬로우 스타트    ACK 수신
 6    64     64        혼잡 회피 전환   cwnd == ssthresh ★
 7    65     64        혼잡 회피       선형 증가
 8    66     64        혼잡 회피       선형 증가
 ...
 20   78     64        혼잡 회피       선형 증가
 21   -      39        빠른 복구       3중복 ACK! ssthresh=78/2
 22   39     39        혼잡 회피       cwnd = ssthresh
 23   40     39        혼잡 회피       선형 증가 재개
```

#### 핵심 정리

1. **최초 연결**: `ssthresh`는 큰 값(65535 bytes)으로 시작하므로 슬로우 스타트가 상당히 진행된 후 전환
2. **손실 이후**: `ssthresh = cwnd / 2`로 갱신되므로, 이전 혼잡 지점의 절반에서 전환
3. **ssthresh는 학습 결과**: 네트워크가 감당할 수 있는 용량의 추정치이며, 손실이 발생할 때마다 업데이트
4. **전환은 점진적**: `cwnd == ssthresh`인 순간부터 증가 방식만 지수→선형으로 바뀌며, 데이터 전송은 끊기지 않음

> ssthresh는 "여기까지는 안전하다"는 네트워크의 기억이다. 슬로우 스타트는 그 기억에 도달할 때까지 빠르게 탐색하고, 혼잡 회피는 그 이후를 조심스럽게 탐색한다.
