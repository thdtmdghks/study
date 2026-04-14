# Day 36 - 네트워크: DNS, WebSocket, CDN, 로드밸런싱, 프록시

> 71일 CS 커리큘럼 - Day 36

---

## 1. 핵심 질문

> **Reverse Proxy와 로드밸런서의 차이는 무엇인가?**

이 질문은 네트워크 인프라 설계의 핵심을 관통한다. 두 개념은 종종 혼용되지만, 목적과 동작 방식에서 명확한 차이가 있다. 이 문서의 마지막 섹션에서 상세히 답변한다.

---
## 2. 개념 설명

### 2.1 DNS (Domain Name System)

DNS는 사람이 읽을 수 있는 도메인 이름(예: `www.example.com`)을 IP 주소로 변환하는 분산 계층형 네이밍 시스템이다.

#### 2.1.1 DNS 동작 과정

```
┌──────────┐     ①      ┌──────────────┐
│  클라이언트  │ ───────▶ │ Local DNS     │
│ (브라우저)  │ ◀─────── │ (Recursive    │
└──────────┘   최종응답   │  Resolver)    │
                         └──────┬───────┘
                    ②│         │③          │④
                     ▼         ▼           ▼
               ┌──────────┐ ┌─────────┐ ┌──────────────┐
               │ Root DNS │ │ TLD DNS │ │Authoritative │
               │ Server   │ │ Server  │ │ DNS Server   │
               │ (.)      │ │ (.com)  │ │(example.com) │
               └──────────┘ └─────────┘ └──────────────┘
```

**재귀적 조회 (Recursive Query)**
- 클라이언트가 Local DNS(재귀 리졸버)에 질의
- Local DNS가 클라이언트를 대신하여 모든 조회를 수행
- 클라이언트는 최종 결과만 받음

**반복적 조회 (Iterative Query)**
- Local DNS가 각 네임서버에 순차적으로 질의
- 각 서버는 "나는 모르지만, 여기에 물어봐"라는 참조(referral) 응답 반환
- Local DNS가 직접 다음 서버로 이동

**전체 조회 흐름:**
1. 브라우저 DNS 캐시 확인
2. OS DNS 캐시 확인 (`/etc/hosts`)
3. Local DNS 서버(ISP 또는 `8.8.8.8`) 캐시 확인
4. Root DNS → `.com` TLD DNS → `example.com` Authoritative DNS
5. IP 주소 반환 및 각 단계에서 캐시 저장

#### 2.1.2 DNS 레코드 타입

| 레코드 | 설명 | 예시 |
|--------|------|------|
| **A** | 도메인 → IPv4 주소 | `example.com → 93.184.216.34` |
| **AAAA** | 도메인 → IPv6 주소 | `example.com → 2606:2800:220:1:...` |
| **CNAME** | 도메인 → 다른 도메인 (별칭) | `www.example.com → example.com` |
| **MX** | 메일 서버 지정 | `example.com → mail.example.com (우선순위 10)` |
| **NS** | 네임서버 지정 | `example.com → ns1.example.com` |
| **TXT** | 텍스트 정보 (SPF, DKIM 등) | `v=spf1 include:_spf.google.com ~all` |

#### 2.1.3 DNS 캐시와 TTL

```
TTL (Time To Live) = 레코드가 캐시에 유지되는 시간 (초)

┌─────────────────────────────────────────────┐
│ TTL 설정 전략                                │
├─────────────────────────────────────────────┤
│ 높은 TTL (86400s = 24h)                     │
│  ✅ DNS 조회 트래픽 감소                      │
│  ❌ 변경 사항 반영 느림                       │
│                                             │
│ 낮은 TTL (60s = 1분)                         │
│  ✅ 변경 사항 빠른 반영 (장애 대응)            │
│  ❌ DNS 서버 부하 증가                        │
│                                             │
│ 마이그레이션 전략:                            │
│  1. TTL을 낮춤 (300s → 60s)                  │
│  2. 충분한 시간 대기 (기존 TTL 이상)           │
│  3. DNS 레코드 변경                           │
│  4. 안정화 후 TTL 복원                        │
└─────────────────────────────────────────────┘
```

---
### 2.2 WebSocket

WebSocket은 단일 TCP 연결 위에서 전이중(Full-Duplex) 양방향 통신을 제공하는 프로토콜이다.

#### 2.2.1 HTTP vs WebSocket

```
[ HTTP 통신 ]                    [ WebSocket 통신 ]

Client    Server                 Client    Server
  │─ REQ ──▶│                      │─ Handshake▶│
  │◀── RES ─│                      │◀─ Upgrade ─│
  │─ REQ ──▶│                      │            │
  │◀── RES ─│                      │◀──── MSG ──│  서버가 먼저
  │─ REQ ──▶│                      │── MSG ────▶│  보낼 수 있음
  │◀── RES ─│                      │◀──── MSG ──│
  │         │                      │── MSG ────▶│
  매번 새 연결                      │            │
  (또는 Keep-Alive)                 하나의 연결 유지
```

| 비교 항목 | HTTP | WebSocket |
|-----------|------|-----------|
| 통신 방향 | 단방향 (요청-응답) | 양방향 (전이중) |
| 연결 | 요청마다 새 연결 또는 Keep-Alive | 한 번 연결 후 유지 |
| 오버헤드 | 매 요청마다 헤더 전송 | 초기 핸드셰이크 후 최소 오버헤드 |
| 프로토콜 | `http://` / `https://` | `ws://` / `wss://` |
| 상태 | Stateless | Stateful |

#### 2.2.2 WebSocket 업그레이드 과정

```
1. 클라이언트 → 서버: HTTP Upgrade 요청
   GET /chat HTTP/1.1
   Host: server.example.com
   Upgrade: websocket
   Connection: Upgrade
   Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
   Sec-WebSocket-Version: 13

2. 서버 → 클라이언트: 101 Switching Protocols
   HTTP/1.1 101 Switching Protocols
   Upgrade: websocket
   Connection: Upgrade
   Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=

3. 이후 WebSocket 프레임으로 양방향 통신
```

#### 2.2.3 WebSocket 프레임 구조

```
 0                   1                   2                   3
 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1 2 3 4 5 6 7 8 9 0 1
+-+-+-+-+-------+-+-------------+-------------------------------+
|F|R|R|R| opcode|M| Payload len |    Extended payload length    |
|I|S|S|S|  (4)  |A|     (7)     |           (16/64)             |
|N|V|V|V|       |S|             |   (if payload len==126/127)   |
| |1|2|3|       |K|             |                               |
+-+-+-+-+-------+-+-------------+-------------------------------+
|     Masking-key (0 or 4 bytes)                                |
+---------------------------------------------------------------+
|     Payload Data                                              |
+---------------------------------------------------------------+

- FIN: 메시지의 마지막 프레임 여부
- opcode: 0x1(텍스트), 0x2(바이너리), 0x8(종료), 0x9(ping), 0xA(pong)
- MASK: 클라이언트→서버는 반드시 마스킹
```

#### 2.2.4 장단점

| 장점 | 단점 |
|------|------|
| 실시간 양방향 통신 | Stateful → 수평 확장 어려움 |
| 낮은 지연시간 | 연결 유지 비용 (메모리, 파일 디스크립터) |
| 적은 오버헤드 (헤더 2~14바이트) | 프록시/방화벽 호환성 문제 가능 |
| 서버 푸시 가능 | 재연결 로직 직접 구현 필요 |

---
### 2.3 CDN (Content Delivery Network)

CDN은 지리적으로 분산된 서버 네트워크를 통해 사용자에게 가장 가까운 서버에서 콘텐츠를 제공하는 시스템이다.

#### 2.3.1 동작 원리

```
                    ┌─────────────────┐
                    │   Origin Server  │
                    │  (원본 서버)      │
                    └────────┬────────┘
                             │
              ┌──────────────┼──────────────┐
              │              │              │
        ┌─────▼─────┐ ┌─────▼─────┐ ┌─────▼─────┐
        │ Edge 서버  │ │ Edge 서버  │ │ Edge 서버  │
        │ (서울)     │ │ (도쿄)     │ │ (미국 서부) │
        └─────┬─────┘ └─────┬─────┘ └─────┬─────┘
              │              │              │
         🇰🇷 사용자      🇯🇵 사용자      🇺🇸 사용자
```

**요청 흐름:**
1. 사용자가 `cdn.example.com/image.png` 요청
2. DNS가 가장 가까운 엣지 서버 IP 반환 (Anycast 또는 GeoDNS)
3. 엣지 서버 캐시에 콘텐츠가 있으면 → **Cache Hit** → 즉시 반환
4. 캐시에 없으면 → **Cache Miss** → Origin 서버에서 가져와 캐시 후 반환

#### 2.3.2 캐시 전략: Push vs Pull

```
┌─────────────────────────────────────────────────────────┐
│                    Push CDN                              │
├─────────────────────────────────────────────────────────┤
│ • Origin이 콘텐츠를 엣지 서버에 미리 업로드              │
│ • 콘텐츠 변경 시 직접 갱신 필요                          │
│ • 트래픽이 적거나 콘텐츠 변경이 드문 경우 적합            │
│ • 스토리지 비용 ↑, 트래픽 비용 ↓                        │
│ • 예: 펌웨어 업데이트, 대용량 미디어 파일                 │
└─────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────┐
│                    Pull CDN                              │
├─────────────────────────────────────────────────────────┤
│ • 첫 요청 시 Origin에서 가져와 캐시 (Lazy Loading)       │
│ • TTL 기반 자동 갱신                                     │
│ • 트래픽이 많고 콘텐츠가 자주 변경되는 경우 적합          │
│ • 스토리지 비용 ↓, 초기 요청 지연 ↑                     │
│ • 예: 웹사이트 정적 자산, API 응답 캐싱                  │
└─────────────────────────────────────────────────────────┘
```

#### 2.3.3 캐시 무효화 (Cache Invalidation)

| 방법 | 설명 |
|------|------|
| **TTL 만료** | 설정된 시간 후 자동 무효화 |
| **Purge** | 특정 URL의 캐시를 즉시 삭제 |
| **버전닝** | URL에 버전 포함 (`style.css?v=2`, `style.abc123.css`) |
| **Stale-While-Revalidate** | 만료된 캐시를 제공하면서 백그라운드에서 갱신 |

---
### 2.4 로드밸런싱 (Load Balancing)

로드밸런서는 들어오는 트래픽을 여러 백엔드 서버에 분산하여 가용성과 성능을 높이는 장치이다.

#### 2.4.1 L4 vs L7 로드밸런싱

```
OSI 계층 구조에서의 위치:

  L7 (Application)  ← HTTP 헤더, URL, 쿠키 기반 라우팅
  L6 (Presentation)
  L5 (Session)
  L4 (Transport)    ← IP + Port 기반 라우팅 (TCP/UDP)
  L3 (Network)
  L2 (Data Link)
  L1 (Physical)
```

| 비교 항목 | L4 로드밸런서 | L7 로드밸런서 |
|-----------|--------------|--------------|
| 동작 계층 | Transport (TCP/UDP) | Application (HTTP/HTTPS) |
| 라우팅 기준 | IP, Port | URL, 헤더, 쿠키, 메서드 |
| SSL 종료 | 불가 (패스스루) | 가능 (SSL Termination) |
| 성능 | 빠름 (패킷 수준) | 상대적으로 느림 (콘텐츠 파싱) |
| 유연성 | 낮음 | 높음 (콘텐츠 기반 라우팅) |
| 예시 | AWS NLB, HAProxy(TCP) | AWS ALB, Nginx, HAProxy(HTTP) |

#### 2.4.2 로드밸런싱 알고리즘

**Round Robin**
```
요청 1 → Server A
요청 2 → Server B
요청 3 → Server C
요청 4 → Server A  (순환)
```
- 가장 단순, 서버 성능이 동일할 때 적합
- Weighted Round Robin: 서버 성능에 따라 가중치 부여

**Least Connection**
```
Server A: 3 connections ←── 새 요청은 여기로
Server B: 7 connections
Server C: 5 connections
```
- 현재 연결 수가 가장 적은 서버로 라우팅
- 요청 처리 시간이 불균일할 때 효과적

**IP Hash**
```
hash(client_ip) % server_count = target_server

Client 1.2.3.4  → hash → Server B (항상 동일)
Client 5.6.7.8  → hash → Server A (항상 동일)
```
- 동일 클라이언트는 항상 같은 서버로 → 세션 유지에 유리
- 서버 추가/제거 시 대규모 재분배 발생

**Consistent Hashing**
```
        Server A
       /        \
  Hash Ring      Server B
       \        /
        Server C

• 서버 추가/제거 시 인접 서버만 영향
• 가상 노드(Virtual Node)로 균등 분배
• 분산 캐시(Redis Cluster 등)에서 핵심적으로 사용
```

---
### 2.5 프록시 (Proxy)

#### Forward Proxy vs Reverse Proxy

```
[ Forward Proxy ]

  Client A ──┐
  Client B ──┼──▶ Forward Proxy ──▶ Internet ──▶ Server
  Client C ──┘
              클라이언트 측에 위치
              서버는 프록시의 IP만 봄

[ Reverse Proxy ]

  Client ──▶ Internet ──▶ Reverse Proxy ──┬──▶ Server A
                                          ├──▶ Server B
                                          └──▶ Server C
                          서버 측에 위치
                          클라이언트는 프록시의 IP만 봄
```

| 비교 항목 | Forward Proxy | Reverse Proxy |
|-----------|---------------|---------------|
| 위치 | 클라이언트 측 | 서버 측 |
| 보호 대상 | 클라이언트 익명성 | 서버 보안 |
| 주요 용도 | 접근 제어, 캐싱, 우회 | 로드밸런싱, SSL 종료, 캐싱 |
| 클라이언트 인지 | 클라이언트가 프록시 존재를 앎 | 클라이언트가 프록시 존재를 모름 |
| 예시 | Squid, 기업 프록시, VPN | Nginx, HAProxy, AWS ALB |

---
## 3. 예시

### 3.1 DNS 조회 과정 시각화 (dig 명령어)

```bash
$ dig www.example.com +trace

; <<>> DiG 9.18.1 <<>> www.example.com +trace
;; QUESTION SECTION:
;www.example.com.       IN      A

# 1단계: Root DNS 서버 질의
.                       518400  IN      NS      a.root-servers.net.

# 2단계: .com TLD 서버로 리퍼럴
com.                    172800  IN      NS      a.gtld-servers.net.

# 3단계: example.com Authoritative 서버로 리퍼럴
example.com.            172800  IN      NS      ns1.example.com.

# 4단계: 최종 A 레코드 응답
www.example.com.        86400   IN      A       93.184.216.34
```

### 3.2 WebSocket 업그레이드 헤더 (JavaScript + 서버 응답)

```javascript
// 클라이언트 측
const ws = new WebSocket('wss://chat.example.com/room/1');

ws.onopen = () => {
  ws.send(JSON.stringify({ type: 'join', user: 'alice' }));
};

ws.onmessage = (event) => {
  const msg = JSON.parse(event.data);
  console.log(`${msg.user}: ${msg.text}`);
};

ws.onclose = (event) => {
  console.log(`연결 종료: ${event.code} ${event.reason}`);
};
```

```
# 실제 네트워크 캡처 (Upgrade 요청/응답)

>>> GET /room/1 HTTP/1.1
>>> Host: chat.example.com
>>> Upgrade: websocket
>>> Connection: Upgrade
>>> Sec-WebSocket-Key: x3JJHMbDL1EzLkh9GBhXDw==
>>> Sec-WebSocket-Version: 13
>>> Origin: https://example.com

<<< HTTP/1.1 101 Switching Protocols
<<< Upgrade: websocket
<<< Connection: Upgrade
<<< Sec-WebSocket-Accept: HSmrc0sMlYUkAGmm5OPpG2HaGWk=
```

### 3.3 Nginx 로드밸런싱 설정

```nginx
# /etc/nginx/nginx.conf

upstream backend_servers {
    # Least Connection 알고리즘
    least_conn;

    server 10.0.1.10:8080 weight=3;  # 고성능 서버
    server 10.0.1.11:8080 weight=2;
    server 10.0.1.12:8080 weight=1;
    server 10.0.1.13:8080 backup;    # 장애 시에만 사용
}

server {
    listen 443 ssl;
    server_name api.example.com;

    ssl_certificate /etc/ssl/certs/example.crt;
    ssl_certificate_key /etc/ssl/private/example.key;

    # L7 로드밸런싱: URL 기반 라우팅
    location /api/ {
        proxy_pass http://backend_servers;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }

    # WebSocket 프록시 설정
    location /ws/ {
        proxy_pass http://backend_servers;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_read_timeout 86400;
    }

    # 정적 파일은 CDN 또는 로컬 캐시
    location /static/ {
        expires 30d;
        add_header Cache-Control "public, immutable";
    }
}
```

---
## 4. CS 활용

### 4.1 실시간 채팅 시스템 (WebSocket)

```
┌──────────┐    WebSocket     ┌──────────────┐     Pub/Sub      ┌──────────┐
│ Client A │◀──────────────▶│  Chat Server  │◀──────────────▶│  Redis   │
└──────────┘                 │  (Node.js)    │                 │  Pub/Sub │
                             └──────────────┘                 └────┬─────┘
┌──────────┐    WebSocket     ┌──────────────┐     Pub/Sub         │
│ Client B │◀──────────────▶│  Chat Server  │◀────────────────────┘
└──────────┘                 │  (Node.js)    │
                             └──────────────┘
```

**핵심 설계 포인트:**
- WebSocket으로 실시간 양방향 통신
- 수평 확장 시 Redis Pub/Sub으로 서버 간 메시지 동기화
- 연결 끊김 시 재연결 + 미수신 메시지 조회 (메시지 큐 활용)
- Heartbeat(ping/pong)으로 연결 상태 모니터링

### 4.2 정적 자산 배포 (CDN)

```
┌──────────┐   npm run build   ┌──────────┐   S3 Sync    ┌─────────┐
│ 개발자    │ ───────────────▶ │  빌드 결과 │ ──────────▶ │ S3 버킷  │
└──────────┘                   │ /dist     │              └────┬────┘
                               └──────────┘                   │
                                                    Origin으로 설정
                                                              │
                                                     ┌────────▼────────┐
                                                     │   CloudFront    │
                                                     │   (CDN)         │
                                                     └────────┬────────┘
                                                              │
                                              ┌───────────────┼───────────────┐
                                              │               │               │
                                         Edge 서울        Edge 도쿄       Edge 미국
```

**배포 전략:**
- 파일명에 해시 포함 (`main.a1b2c3.js`) → 캐시 무효화 불필요
- `index.html`은 짧은 TTL (60s), JS/CSS는 긴 TTL (1년)
- `Cache-Control: public, max-age=31536000, immutable` 설정

### 4.3 마이크로서비스 라우팅 (Reverse Proxy)

```
                         ┌──────────────────┐
                         │   Reverse Proxy   │
  Client ──▶ Internet ──▶│   (Nginx/Envoy)   │
                         └────────┬─────────┘
                                  │
                    URL 기반 라우팅 (L7)
                                  │
              ┌───────────────────┼───────────────────┐
              │                   │                   │
     /api/users/*          /api/orders/*        /api/payments/*
              │                   │                   │
        ┌─────▼─────┐      ┌─────▼─────┐      ┌──────▼─────┐
        │ User       │      │ Order      │      │ Payment    │
        │ Service    │      │ Service    │      │ Service    │
        │ :8001      │      │ :8002      │      │ :8003      │
        └───────────┘      └───────────┘      └────────────┘
```

**Reverse Proxy가 제공하는 기능:**
- 단일 진입점 (Single Entry Point) → 클라이언트는 하나의 도메인만 알면 됨
- SSL Termination → 백엔드 서비스는 HTTP로 통신
- Rate Limiting, 인증, 로깅을 중앙에서 처리
- 서비스 추가/제거 시 클라이언트 변경 불필요

---
## 5. 면접 질문 & 답변

### Q1. DNS 조회 시 `www.example.com`을 입력하면 어떤 일이 일어나는가?

**A:**

1. **브라우저 캐시 확인** — 이전에 조회한 DNS 결과가 캐시에 있는지 확인
2. **OS 캐시 확인** — `/etc/hosts` 파일 및 OS 레벨 DNS 캐시 확인
3. **Local DNS 서버 질의** — ISP 또는 설정된 DNS 서버(예: `8.8.8.8`)에 재귀적 질의
4. **Root DNS 서버** — `.` 루트 서버에 질의, `.com` TLD 서버 주소를 참조로 반환
5. **TLD DNS 서버** — `.com` 서버에 질의, `example.com`의 Authoritative NS 주소 반환
6. **Authoritative DNS 서버** — `example.com`의 네임서버에 질의, `www.example.com`의 A 레코드(IP) 반환
7. **캐시 저장** — 각 단계에서 TTL에 따라 결과를 캐시
8. **TCP 연결** — 반환된 IP로 TCP 3-way handshake 수행 후 HTTP 요청 전송

이 과정에서 CNAME 레코드가 있으면 추가 조회가 발생하며, DNS 라운드 로빈으로 여러 IP가 반환될 수도 있다.

---

### Q2. WebSocket 대신 사용할 수 있는 실시간 통신 대안은? 각각의 트레이드오프는?

**A:**

| 기술 | 방식 | 장점 | 단점 | 적합한 경우 |
|------|------|------|------|------------|
| **WebSocket** | 전이중 양방향 | 낮은 지연, 양방향 | Stateful, 확장 어려움 | 채팅, 게임, 실시간 협업 |
| **SSE (Server-Sent Events)** | 서버→클라이언트 단방향 | HTTP 기반, 자동 재연결 | 단방향만 가능 | 알림, 실시간 피드 |
| **Long Polling** | 반복적 HTTP 요청 | 호환성 최고 | 오버헤드 큼, 지연 있음 | 레거시 환경 |
| **gRPC Streaming** | HTTP/2 기반 양방향 | 효율적 직렬화(Protobuf) | 브라우저 직접 지원 제한 | 마이크로서비스 간 통신 |

선택 기준:
- 양방향 필요 → WebSocket 또는 gRPC Streaming
- 서버 푸시만 필요 → SSE (더 단순하고 HTTP 인프라 호환)
- 브라우저 호환성 최우선 → Long Polling (최후의 수단)

---

### Q3. CDN에서 Cache Hit Ratio를 높이려면 어떻게 해야 하는가?

**A:**

1. **적절한 TTL 설정** — 자주 변경되지 않는 자산은 긴 TTL (1년), 동적 콘텐츠는 짧은 TTL
2. **파일명 해싱** — `style.abc123.css`처럼 콘텐츠 해시를 파일명에 포함하여 영구 캐싱 가능
3. **Cache-Control 헤더 최적화**
   ```
   # 정적 자산
   Cache-Control: public, max-age=31536000, immutable

   # HTML
   Cache-Control: no-cache  (매번 재검증, 캐시 자체는 허용)
   ```
4. **Query String 정규화** — `?v=1&lang=ko`와 `?lang=ko&v=1`을 동일하게 처리
5. **Vary 헤더 최소화** — `Vary: Accept-Encoding` 정도만 사용, 과도한 Vary는 캐시 분산 유발
6. **Origin Shield 사용** — 엣지 서버들이 Origin 대신 중간 캐시 계층에 질의하여 Origin 부하 감소
7. **Prefetch/Preload** — 인기 콘텐츠를 미리 엣지에 배포 (Push CDN 방식)

---
## 6. 핵심 질문 답변: Reverse Proxy vs 로드밸런서

### 본질적 차이

| 관점 | Reverse Proxy | 로드밸런서 |
|------|---------------|-----------|
| **핵심 목적** | 서버를 대신하여 요청을 중개 | 트래픽을 여러 서버에 분산 |
| **서버 수** | 백엔드 서버 1대여도 의미 있음 | 2대 이상의 서버가 전제 |
| **주요 관심사** | 보안, 캐싱, SSL, 압축, 라우팅 | 가용성, 확장성, 부하 분산 |
| **동작 계층** | 주로 L7 (HTTP) | L4 또는 L7 |

### 겹치는 영역

실무에서 두 개념이 혼동되는 이유는 **기능이 상당 부분 겹치기 때문**이다:

```
┌─────────────────────────────────────────────────────────────┐
│                                                             │
│   Reverse Proxy 고유        겹치는 영역       로드밸런서 고유  │
│                                                             │
│   • SSL Termination    • 트래픽 분산       • L4 로드밸런싱    │
│   • 응답 캐싱          • Health Check      • TCP/UDP 분산    │
│   • 응답 압축(gzip)    • 고가용성(HA)      • Connection      │
│   • URL 재작성         • 장애 서버 제외       Draining       │
│   • 요청/응답 변환     • 세션 관리          • DSR (Direct     │
│   • Rate Limiting                           Server Return) │
│   • WAF 기능                                                │
│   • A/B 테스트 라우팅                                        │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### 실무에서의 관계

대부분의 현대 도구는 **두 역할을 동시에 수행**한다:

- **Nginx**: Reverse Proxy + L7 로드밸런서
- **HAProxy**: L4/L7 로드밸런서 + Reverse Proxy 기능
- **AWS ALB**: L7 로드밸런서 + Reverse Proxy 기능 (SSL, 라우팅)
- **AWS NLB**: 순수 L4 로드밸런서 (Reverse Proxy 기능 없음)
- **Envoy**: 서비스 메시 사이드카로서 두 역할 모두 수행

### 면접에서의 모범 답변

> "Reverse Proxy는 **서버를 대리하는 중개자**로서 보안, 캐싱, SSL 종료 등을 담당하고, 로드밸런서는 **트래픽을 여러 서버에 분산**하여 가용성을 높이는 것이 본질적 목적입니다. 하지만 실무에서 Nginx나 HAProxy 같은 도구는 두 역할을 모두 수행하며, AWS ALB도 L7 로드밸런싱과 Reverse Proxy 기능을 함께 제공합니다. 핵심 차이는 Reverse Proxy는 백엔드 서버가 1대여도 의미가 있지만(보안, 캐싱), 로드밸런서는 2대 이상의 서버가 전제된다는 점입니다."

---

> 📌 **Day 36 핵심 정리**: DNS는 도메인→IP 변환의 분산 시스템, WebSocket은 전이중 실시간 통신, CDN은 지리적 분산 캐싱, 로드밸런서는 트래픽 분산(L4/L7), Reverse Proxy는 서버 측 중개자이다. 이들은 현대 웹 아키텍처에서 함께 동작하며, 각각의 역할과 겹치는 부분을 이해하는 것이 중요하다.
