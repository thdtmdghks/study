# Day 30 - OS: 리눅스 커널 격리 — namespace, cgroup

> **71일 CS 커리큘럼 | Day 30** · Day 63 Docker/K8s의 선수 학습  
> 컨테이너 기술의 근간인 리눅스 커널 격리 메커니즘을 깊이 이해한다.

---

## 1. 핵심 질문

> **컨테이너가 VM보다 가벼운 근본적 이유는 무엇인가?**

이 질문에 대한 답은 문서 마지막 섹션 6에서 상세히 다룬다. 먼저 필요한 개념을 하나씩 쌓아 올리자.

---

## 2. 개념 설명

### 2-1. 컨테이너 vs VM: 아키텍처 비교

```
┌─────────────────────────────────────────────────────────────────┐
│                    Virtual Machine 구조                          │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                      │
│  │  App A   │  │  App B   │  │  App C   │                      │
│  ├──────────┤  ├──────────┤  ├──────────┤                      │
│  │ Bins/Libs│  │ Bins/Libs│  │ Bins/Libs│                      │
│  ├──────────┤  ├──────────┤  ├──────────┤                      │
│  │ Guest OS │  │ Guest OS │  │ Guest OS │  ← 각 VM마다 커널 복제│
│  └──────────┘  └──────────┘  └──────────┘                      │
│  ┌─────────────────────────────────────────┐                    │
│  │         Hypervisor (VMM)                │                    │
│  ├─────────────────────────────────────────┤                    │
│  │         Host OS / Hardware              │                    │
│  └─────────────────────────────────────────┘                    │
└─────────────────────────────────────────────────────────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                    Container 구조                                │
├─────────────────────────────────────────────────────────────────┤
│  ┌──────────┐  ┌──────────┐  ┌──────────┐                      │
│  │  App A   │  │  App B   │  │  App C   │                      │
│  ├──────────┤  ├──────────┤  ├──────────┤                      │
│  │ Bins/Libs│  │ Bins/Libs│  │ Bins/Libs│                      │
│  └──────────┘  └──────────┘  └──────────┘                      │
│  ┌─────────────────────────────────────────┐                    │
│  │      Container Runtime (containerd)     │                    │
│  ├─────────────────────────────────────────┤                    │
│  │      Host OS Kernel (공유!)              │  ← 단일 커널 공유  │
│  ├─────────────────────────────────────────┤                    │
│  │            Hardware                     │                    │
│  └─────────────────────────────────────────┘                    │
└─────────────────────────────────────────────────────────────────┘
```

| 비교 항목 | VM | 컨테이너 |
|---|---|---|
| 격리 수준 | 하드웨어 레벨 (커널 분리) | OS 레벨 (커널 공유) |
| 부팅 시간 | 수십 초 ~ 수 분 | 수백 ms |
| 이미지 크기 | GB 단위 | MB 단위 |
| 오버헤드 | 높음 (Guest OS 메모리) | 낮음 (프로세스 수준) |
| 보안 격리 | 강함 (하드웨어 격리) | 상대적으로 약함 |
| 핵심 기술 | 하이퍼바이저 (KVM, Xen) | namespace + cgroup |

**하이퍼바이저 vs 컨테이너 런타임:**

- **하이퍼바이저**: 하드웨어를 가상화하여 각 VM에 독립된 가상 CPU, 메모리, 디스크를 제공. Type 1(bare-metal: KVM, Xen)과 Type 2(hosted: VirtualBox)로 구분.
- **컨테이너 런타임**: 커널의 namespace/cgroup API를 호출하여 프로세스를 격리. 하드웨어 가상화 없이 커널 기능만으로 격리 달성.

### 2-2. Linux Namespace

Namespace는 커널 리소스를 **프로세스 그룹별로 분리**하는 메커니즘이다. 각 namespace 안의 프로세스는 자신만의 독립된 리소스 뷰를 갖는다.

```
┌─ Host Kernel ──────────────────────────────────────────┐
│                                                         │
│  ┌─ Container A ─────────┐  ┌─ Container B ──────────┐ │
│  │ PID NS: 1,2,3         │  │ PID NS: 1,2            │ │
│  │ NET NS: eth0 10.0.1.x │  │ NET NS: eth0 10.0.2.x │ │
│  │ MNT NS: /app/a        │  │ MNT NS: /app/b        │ │
│  │ UTS NS: host-a        │  │ UTS NS: host-b        │ │
│  └───────────────────────┘  └────────────────────────┘ │
│                                                         │
│  실제 Host PID: 1542, 1543, 1544, 1600, 1601           │
└─────────────────────────────────────────────────────────┘
```

#### 7가지 Namespace 상세

| Namespace | 플래그 | 격리 대상 | 설명 |
|---|---|---|---|
| **PID** | `CLONE_NEWPID` | 프로세스 ID | 컨테이너 내부에서 PID 1부터 시작. 호스트의 다른 프로세스 보이지 않음 |
| **Network** | `CLONE_NEWNET` | 네트워크 스택 | 독립된 네트워크 인터페이스, IP, 라우팅 테이블, iptables 규칙 |
| **Mount** | `CLONE_NEWNS` | 파일시스템 마운트 | 독립된 마운트 포인트. 컨테이너별 루트 파일시스템 구성 가능 |
| **UTS** | `CLONE_NEWUTS` | 호스트명/도메인명 | 컨테이너마다 고유한 hostname 설정 가능 |
| **IPC** | `CLONE_NEWIPC` | IPC 리소스 | System V IPC, POSIX 메시지 큐 격리 |
| **User** | `CLONE_NEWUSER` | UID/GID 매핑 | 컨테이너 내부 root(UID 0)를 호스트의 비특권 사용자로 매핑 |
| **Cgroup** | `CLONE_NEWCGROUP` | cgroup 루트 뷰 | `/proc/self/cgroup`에서 보이는 cgroup 경로를 격리 |

**PID Namespace 동작 원리:**

```
Host PID 공간:        Container 내부 PID 공간:
  PID 1 (systemd)
  PID 1542 ──────────→ PID 1 (컨테이너 init)
  PID 1543 ──────────→ PID 2 (app process)
  PID 1544 ──────────→ PID 3 (worker)
```

- 컨테이너 내부 PID 1 프로세스가 종료되면 해당 namespace의 모든 프로세스가 종료됨
- 호스트에서는 실제 PID(1542 등)로 모든 컨테이너 프로세스를 볼 수 있음

**User Namespace 보안 매핑:**

```
컨테이너 내부          호스트
UID 0 (root)  ──→  UID 100000 (비특권)
UID 1         ──→  UID 100001
UID 2         ──→  UID 100002
```

- 컨테이너 내부에서 root 권한으로 동작하지만, 호스트에서는 일반 사용자
- 컨테이너 탈출(escape) 시에도 호스트 root 권한 획득 불가

### 2-3. cgroup (Control Groups)

cgroup은 프로세스 그룹의 **리소스 사용량을 제한·측정·격리**하는 커널 기능이다. Namespace가 "무엇이 보이는가"를 제어한다면, cgroup은 "얼마나 쓸 수 있는가"를 제어한다.

```
┌─ cgroup 계층 구조 ──────────────────────────────┐
│                                                   │
│  / (root cgroup)                                  │
│  ├── system.slice/                                │
│  │   ├── ssh.service     (CPU: 5%, Mem: 100MB)   │
│  │   └── nginx.service   (CPU: 20%, Mem: 512MB)  │
│  ├── docker/                                      │
│  │   ├── container-a     (CPU: 50%, Mem: 1GB)    │
│  │   └── container-b     (CPU: 25%, Mem: 512MB)  │
│  └── user.slice/                                  │
│      └── user-1000       (CPU: 30%, Mem: 2GB)    │
│                                                   │
└───────────────────────────────────────────────────┘
```

#### 주요 컨트롤러

| 컨트롤러 | 제어 대상 | 주요 파라미터 |
|---|---|---|
| **cpu** | CPU 시간 | `cpu.max` (v2), `cpu.shares` (v1) |
| **memory** | 메모리 사용량 | `memory.max`, `memory.high`, `memory.swap.max` |
| **io** | 블록 I/O | `io.max` (BPS/IOPS 제한) |
| **pids** | 프로세스 수 | `pids.max` (fork bomb 방지) |
| **cpuset** | CPU/메모리 노드 핀닝 | `cpuset.cpus`, `cpuset.mems` |

#### cgroup v1 vs v2

```
cgroup v1:                          cgroup v2:
┌──────────────────────┐            ┌──────────────────────┐
│ 컨트롤러별 독립 계층  │            │ 단일 통합 계층        │
│                      │            │                      │
│ /sys/fs/cgroup/cpu/  │            │ /sys/fs/cgroup/      │
│ /sys/fs/cgroup/mem/  │            │   ├── cgroup.controllers│
│ /sys/fs/cgroup/blkio/│            │   ├── container-a/   │
│                      │            │   │   ├── cpu.max     │
│ → 컨트롤러마다 별도   │            │   │   ├── memory.max  │
│   마운트 & 계층 구조  │            │   │   └── io.max      │
└──────────────────────┘            └──────────────────────┘
```

| 항목 | cgroup v1 | cgroup v2 |
|---|---|---|
| 계층 구조 | 컨트롤러별 독립 트리 | 단일 통합 트리 |
| 스레드 지원 | 제한적 | threaded 모드 지원 |
| 메모리 압력 | 없음 | `memory.pressure` PSI 지원 |
| 위임 | 복잡 | 안전한 위임 (rootless 컨테이너) |
| 채택 | Docker 기본 (레거시) | systemd, K8s 1.25+ 기본 |

#### 메모리 제한 동작 흐름

```
프로세스 메모리 할당 요청
        │
        ▼
  memory.high 초과? ──Yes──→ 커널이 메모리 회수 압력 가함 (throttle)
        │ No                         │
        ▼                            ▼
  memory.max 초과? ──Yes──→ OOM Killer 발동 → 프로세스 종료
        │ No
        ▼
    할당 성공
```

### 2-4. 컨테이너 런타임

```
┌─ Docker CLI ─────────────────────────────────────────┐
│  docker run nginx                                     │
└──────────┬───────────────────────────────────────────┘
           │ gRPC
           ▼
┌─ containerd (고수준 런타임) ─────────────────────────┐
│  • 이미지 pull/push, 스냅샷 관리                      │
│  • 컨테이너 라이프사이클 관리                          │
│  • CRI (Container Runtime Interface) 구현             │
└──────────┬───────────────────────────────────────────┘
           │ OCI Runtime Spec (config.json)
           ▼
┌─ runc (저수준 런타임) ──────────────────────────────┐
│  • clone() + namespace 플래그로 격리 프로세스 생성    │
│  • cgroup 설정 적용                                   │
│  • pivot_root로 루트 파일시스템 전환                   │
│  • seccomp/AppArmor 프로필 적용                       │
│  • exec로 사용자 프로세스 실행                         │
└──────────────────────────────────────────────────────┘
```

**OCI (Open Container Initiative) 스펙:**

- **Runtime Spec**: 컨테이너 실행 방법 정의 (`config.json` — namespace, cgroup, mounts 등)
- **Image Spec**: 컨테이너 이미지 포맷 정의 (레이어, 매니페스트)
- **Distribution Spec**: 이미지 배포(레지스트리) 프로토콜 정의

### 2-5. 보안 메커니즘

Namespace와 cgroup만으로는 보안이 불충분하다. 추가 보안 레이어가 필요하다.

| 메커니즘 | 역할 | 설명 |
|---|---|---|
| **seccomp** | 시스템 콜 필터링 | 허용된 syscall만 실행 가능. Docker 기본 프로필은 ~44개 syscall 차단 |
| **AppArmor** | MAC (강제 접근 제어) | 파일 경로 기반 접근 제어 프로필 적용 |
| **Capabilities** | 권한 세분화 | root의 전체 권한을 ~40개 capability로 분리. 필요한 것만 부여 |

**Linux Capabilities 예시:**

```
전통적 root: 모든 권한 보유

Capability 기반 세분화:
  CAP_NET_BIND_SERVICE  → 1024 미만 포트 바인딩
  CAP_SYS_PTRACE        → 다른 프로세스 추적
  CAP_SYS_ADMIN         → mount, namespace 생성 등 (위험!)
  CAP_NET_RAW           → raw 소켓 사용

Docker 기본: CAP_SYS_ADMIN 제거, 최소 capability만 부여
```

**seccomp 필터 동작:**

```
프로세스 syscall 호출
       │
       ▼
  seccomp BPF 필터 검사
       │
  ┌────┴────┐
  │허용 목록?│
  └────┬────┘
   Yes │  No
   ▼      ▼
 실행   EPERM 또는 SIGKILL
```

---

## 3. 실습 예시

### 3-1. unshare로 Namespace 생성

```bash
# PID + UTS + Mount namespace 생성 (root 필요)
sudo unshare --pid --uts --mount --fork /bin/bash

# 새 namespace 안에서 확인
hostname my-container    # UTS namespace: 호스트명 변경
hostname                 # → my-container (호스트에 영향 없음)

ps aux                   # PID namespace: 자신의 프로세스만 보임
echo $$                  # PID 1 (namespace 내 init 프로세스)
```

```bash
# Network namespace 생성 및 확인
sudo unshare --net /bin/bash

ip addr                  # lo 인터페이스만 존재, 호스트 네트워크 격리됨
ping 8.8.8.8             # 실패 — 외부 네트워크 연결 없음
```

```bash
# User namespace (비특권 사용자도 가능)
unshare --user --map-root-user /bin/bash

whoami                   # → root (namespace 내부에서만)
id                       # uid=0(root) — 호스트에서는 원래 UID
cat /proc/self/uid_map   # UID 매핑 확인
```

### 3-2. cgroup으로 메모리 제한

```bash
# cgroup v2 기준 — 메모리 50MB 제한 그룹 생성
sudo mkdir /sys/fs/cgroup/my-limited-group

# 메모리 상한 설정 (50MB)
echo "52428800" | sudo tee /sys/fs/cgroup/my-limited-group/memory.max

# 현재 셸을 해당 cgroup에 등록
echo $$ | sudo tee /sys/fs/cgroup/my-limited-group/cgroup.procs

# 메모리 사용량 확인
cat /sys/fs/cgroup/my-limited-group/memory.current

# 테스트: 50MB 초과 할당 시도 → OOM Kill
python3 -c "x = bytearray(100 * 1024 * 1024)"  # 100MB 할당 → Killed
```

```bash
# CPU 제한: 1코어의 25%만 사용
echo "25000 100000" | sudo tee /sys/fs/cgroup/my-limited-group/cpu.max
# → 100ms 주기 중 25ms만 CPU 사용 가능
```

### 3-3. 미니 컨테이너 만들기

namespace + cgroup + chroot를 조합하여 최소한의 컨테이너를 직접 구성한다.

```bash
#!/bin/bash
# mini-container.sh — 교육용 미니 컨테이너

ROOTFS="/tmp/mini-rootfs"

# 1. 최소 루트 파일시스템 준비
mkdir -p "$ROOTFS"/{bin,proc,sys,dev}
cp /bin/busybox "$ROOTFS/bin/"
ln -s busybox "$ROOTFS/bin/sh"
ln -s busybox "$ROOTFS/bin/ls"
ln -s busybox "$ROOTFS/bin/ps"

# 2. cgroup 생성 및 메모리 제한
sudo mkdir -p /sys/fs/cgroup/mini-container
echo "104857600" | sudo tee /sys/fs/cgroup/mini-container/memory.max  # 100MB

# 3. namespace 격리 + chroot로 실행
sudo unshare --pid --uts --mount --ipc --fork \
  chroot "$ROOTFS" /bin/sh -c '
    mount -t proc proc /proc
    hostname mini-container
    echo "=== Mini Container ==="
    echo "Hostname: $(hostname)"
    echo "PID: $$"
    ps
    exec /bin/sh
  '
```

실행 결과:
```
=== Mini Container ===
Hostname: mini-container
PID: 1
PID   USER     COMMAND
    1 root     /bin/sh -c ...
    5 root     ps
/ #                          ← 격리된 셸 진입
```

---

## 4. CS 활용: Docker & Kubernetes 내부 구조

### Docker 내부 구조와 커널 격리

```
docker run -d --memory=512m --cpus=1.5 nginx
                │
                ▼
┌─ Docker Daemon ──────────────────────────────────┐
│  1. 이미지 레이어 → OverlayFS로 통합 마운트       │
│  2. containerd에 컨테이너 생성 요청               │
│  3. runc가 실제 커널 호출:                        │
│     • clone(CLONE_NEWPID | CLONE_NEWNET | ...)   │
│     • /sys/fs/cgroup/.../memory.max = 536870912  │
│     • /sys/fs/cgroup/.../cpu.max = "150000 100000"│
│     • pivot_root → 이미지 루트로 전환             │
│     • seccomp 필터 적용                           │
│     • execve("/usr/sbin/nginx")                   │
└──────────────────────────────────────────────────┘
```

### Kubernetes Pod의 Namespace 공유

```
┌─ Pod ──────────────────────────────────────────┐
│                                                 │
│  ┌─ pause 컨테이너 ─┐  ← Pod infra 컨테이너    │
│  │ Network NS 소유자 │  ← 모든 컨테이너가 공유  │
│  │ IP: 10.244.1.5   │                          │
│  └──────────────────┘                          │
│       │ 공유          │ 공유                     │
│  ┌────▼─────┐   ┌────▼─────┐                   │
│  │ nginx    │   │ sidecar  │                    │
│  │ :80      │   │ :9090    │                    │
│  │          │   │          │                    │
│  │ PID NS   │   │ PID NS   │  ← 별도 (기본값)  │
│  │ MNT NS   │   │ MNT NS   │  ← 별도           │
│  └──────────┘   └──────────┘                   │
│                                                 │
│  공유: Network NS, UTS NS, IPC NS              │
│  별도: PID NS, Mount NS (shareProcessNamespace │
│        설정으로 PID NS도 공유 가능)              │
└─────────────────────────────────────────────────┘
```

**K8s 리소스 제한 → cgroup 매핑:**

```yaml
resources:
  requests:
    memory: "256Mi"    # → 스케줄링 기준 (보장량)
    cpu: "500m"        # → cpu.weight (cgroup v2)
  limits:
    memory: "512Mi"    # → memory.max = 536870912
    cpu: "1000m"       # → cpu.max = "100000 100000"
```

- `requests`: 스케줄러가 노드 배치 시 참고하는 최소 보장량
- `limits`: cgroup으로 강제하는 상한. 초과 시 OOM Kill(메모리) 또는 throttle(CPU)

---

## 5. 면접 질문 & 답변

### Q1. Namespace와 cgroup의 차이를 설명하시오.

**A:** 둘 다 리눅스 커널의 격리 메커니즘이지만 역할이 다르다.

- **Namespace**: 프로세스가 **볼 수 있는 리소스의 범위**를 제한한다. PID namespace는 다른 컨테이너의 프로세스를 보이지 않게 하고, Network namespace는 독립된 네트워크 스택을 제공한다. "가시성(visibility)"의 격리이다.

- **cgroup**: 프로세스가 **사용할 수 있는 리소스의 양**을 제한한다. CPU 시간, 메모리 사용량, I/O 대역폭 등에 상한을 설정한다. "사용량(usage)"의 제한이다.

컨테이너는 이 두 가지를 조합하여 격리 환경을 만든다. Namespace 없이 cgroup만 있으면 리소스는 제한되지만 다른 프로세스가 보이고, cgroup 없이 namespace만 있으면 격리는 되지만 리소스를 무제한 사용할 수 있다.

### Q2. Docker 컨테이너에서 PID 1의 의미와 좀비 프로세스 문제를 설명하시오.

**A:** PID namespace에서 PID 1은 해당 namespace의 init 프로세스 역할을 한다.

- 일반 리눅스에서 PID 1(systemd/init)은 고아 프로세스를 자동으로 거두어(reap) 좀비 프로세스를 방지한다.
- 컨테이너에서 애플리케이션이 직접 PID 1로 실행되면, 자식 프로세스가 종료될 때 `wait()` 호출을 하지 않아 좀비 프로세스가 누적될 수 있다.
- 해결 방법: `tini`나 `dumb-init` 같은 경량 init 프로세스를 PID 1로 사용하거나, Docker의 `--init` 플래그를 사용한다.
- SIGTERM/SIGKILL 처리도 중요: PID 1은 명시적으로 시그널 핸들러를 등록하지 않으면 SIGTERM을 무시한다.

### Q3. cgroup v1에서 v2로 전환된 이유와 실무적 영향은?

**A:**

**전환 이유:**
- v1은 컨트롤러마다 독립된 계층 구조를 가져, 하나의 프로세스가 서로 다른 트리에 속할 수 있어 관리가 복잡했다.
- 메모리와 I/O 간 상호작용(예: writeback I/O의 메모리 귀속)을 추적할 수 없었다.
- v2는 단일 통합 계층으로 이 문제를 해결하고, PSI(Pressure Stall Information)로 리소스 압력을 정량적으로 측정할 수 있다.

**실무적 영향:**
- K8s 1.25+에서 cgroup v2가 기본. `MemoryQoS`, `Swap` 제한 등 v2 전용 기능 사용 가능.
- systemd 기반 배포판(Ubuntu 22.04+, Fedora 31+)은 기본 v2.
- 레거시 v1 전용 도구/스크립트 호환성 확인 필요.

---

## 6. 핵심 질문 답변

> **컨테이너가 VM보다 가벼운 근본적 이유는?**

### 커널 공유 vs 커널 복제

핵심 차이는 **커널을 공유하느냐, 복제하느냐**에 있다.

```
VM 방식 (커널 복제):
┌──────────────────────────────────────────────┐
│ Host Kernel                                   │
│   ├── VM1: Guest Kernel (메모리에 별도 적재)  │
│   │     ├── 커널 코드 (~100MB)               │
│   │     ├── 커널 데이터 구조 (페이지 테이블 등)│
│   │     ├── 디바이스 드라이버                  │
│   │     └── 사용자 프로세스                    │
│   ├── VM2: Guest Kernel (또 다른 복제본)      │
│   └── VM3: Guest Kernel (또 다른 복제본)      │
└──────────────────────────────────────────────┘

컨테이너 방식 (커널 공유):
┌──────────────────────────────────────────────┐
│ Host Kernel (단 하나)                         │
│   ├── Container1: namespace + cgroup 설정     │
│   │     └── 사용자 프로세스만                  │
│   ├── Container2: namespace + cgroup 설정     │
│   │     └── 사용자 프로세스만                  │
│   └── Container3: namespace + cgroup 설정     │
│         └── 사용자 프로세스만                  │
└──────────────────────────────────────────────┘
```

**VM이 무거운 이유 (커널 복제의 비용):**

1. **메모리 오버헤드**: 각 VM은 Guest OS 커널을 메모리에 적재해야 한다. 최소 수백 MB. VM 10개 = 커널 10개분의 메모리 소비.
2. **부팅 과정**: Guest OS의 전체 부팅 시퀀스(BIOS → 부트로더 → 커널 초기화 → init)를 거쳐야 한다.
3. **이중 스케줄링**: 하이퍼바이저가 vCPU를 물리 CPU에 스케줄링하고, Guest OS가 다시 프로세스를 vCPU에 스케줄링한다. 두 단계의 스케줄링 오버헤드.
4. **이중 페이지 테이블**: Guest 가상주소 → Guest 물리주소 → Host 물리주소. EPT/NPT로 하드웨어 지원하지만 TLB 미스 비용 증가.
5. **I/O 경로**: Guest OS → 가상 디바이스 → 하이퍼바이저 → 실제 디바이스. virtio로 최적화하지만 여전히 추가 레이어.

**컨테이너가 가벼운 이유 (커널 공유의 이점):**

1. **메모리**: 커널은 하나만 메모리에 존재. 컨테이너는 애플리케이션 프로세스 메모리만 추가.
2. **시작 속도**: 커널 부팅 불필요. `clone()` syscall로 격리된 프로세스를 즉시 생성. 수백 ms.
3. **단일 스케줄링**: 호스트 커널이 모든 컨테이너 프로세스를 직접 스케줄링. 오버헤드 없음.
4. **직접 syscall**: 컨테이너 프로세스의 syscall이 호스트 커널에 직접 도달. 가상화 트랩 없음.
5. **이미지 크기**: Guest OS 전체가 아닌 애플리케이션 + 의존성만 패키징. Alpine 기반 이미지 ~5MB.

**트레이드오프:**

| | VM | 컨테이너 |
|---|---|---|
| 격리 강도 | 강함 (하드웨어 레벨) | 약함 (커널 취약점 = 전체 노출) |
| 이기종 OS | 가능 (Linux 위에 Windows) | 불가 (호스트 커널과 동일 OS만) |
| 성능 | 5~15% 오버헤드 | 네이티브에 근접 (~1%) |

> **결론**: 컨테이너는 커널을 복제하지 않고 공유함으로써, VM에서 발생하는 메모리·부팅·스케줄링·I/O 오버헤드를 제거한다. 이것이 컨테이너가 가벼운 근본적 이유이며, namespace와 cgroup이 커널 공유 상태에서 격리를 가능하게 하는 핵심 기술이다.

---

> **다음 학습**: Day 63 — Docker/Kubernetes에서 이 격리 메커니즘이 실제로 어떻게 오케스트레이션되는지 학습한다.
