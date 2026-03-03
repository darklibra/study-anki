---
source_pdf: 이것이 취업을 위한 컴퓨터 과학이다 with CS 기술 면접.pdf
part: CH05-4
keywords: TCP, UDP, handshake, congestion control, flow control, port, segment
---

# 전송 계층 — TCP & UDP (★★★)

#cs #network #tcp #udp #transport

## Overview Table

| 항목 | TCP | UDP |
|------|-----|-----|
| 연결 | **연결 지향** (3-way handshake) | **비연결** |
| 신뢰성 | **신뢰성 보장** (재전송, 순서) | 보장 없음 |
| 속도 | 느림 | **빠름** |
| 흐름 제어 | 있음 | 없음 |
| 혼잡 제어 | 있음 | 없음 |
| 전송 단위 | 세그먼트(Segment) | 데이터그램(Datagram) |
| 사용 예 | HTTP, HTTPS, FTP, SSH | DNS, 스트리밍, VoIP, 게임 |

## 포트 (Port)

- **0~1023**: Well-known ports (HTTP:80, HTTPS:443, SSH:22 등)
- **1024~49151**: Registered ports (RDB:5432, MySQL:3306 등)
- **49152~65535**: Dynamic/Ephemeral ports (클라이언트 임시 포트)

**소켓(Socket)** = IP 주소 + 포트 번호 → 통신 엔드포인트 고유 식별

## TCP (Transmission Control Protocol)

### TCP 헤더 주요 필드

```
[출발지 포트 | 목적지 포트]
[시퀀스 번호(Sequence Number)  ]
[확인 번호(Acknowledgment Number)]
[오프셋|예약|플래그|  윈도우 크기 ]
[체크섬       |  긴급 포인터     ]
```

**플래그 비트**:
- **SYN**: 연결 요청 (Synchronize)
- **ACK**: 확인 응답 (Acknowledgment)
- **FIN**: 연결 종료 (Finish)
- **RST**: 연결 강제 종료 (Reset)
- **PSH**: 즉시 전달 요청 (Push)
- **URG**: 긴급 데이터 (Urgent)

### 3-Way Handshake (연결 수립)

```
클라이언트                      서버
    │──── SYN (seq=x) ──────────→│  "연결 요청"
    │←─── SYN+ACK (seq=y, ack=x+1) ─│  "수락, 나도 연결 요청"
    │──── ACK (ack=y+1) ────────→│  "확인"
    │                             │
    └─────── 연결 수립 완료 ──────┘
```

> [!important] 3-Way Handshake 이유
> 양방향 통신을 위해 두 방향 모두 시퀀스 번호를 교환·확인해야 하므로 최소 3회 왕복 필요

### 4-Way Handshake (연결 종료)

```
클라이언트                      서버
    │──── FIN ──────────────────→│  "나는 더 보낼 게 없어"
    │←─── ACK ───────────────────│  "알겠어"
    │←─── FIN ───────────────────│  "나도 더 보낼 게 없어"
    │──── ACK ──────────────────→│  "알겠어"
    │  [TIME_WAIT 대기]           │
```

> [!tip] TIME_WAIT 상태
> 마지막 ACK가 서버에 도달 못했을 경우를 대비해 일정 시간(2MSL) 대기. 소켓 재사용 방지.

### 흐름 제어 (Flow Control)

- **수신자 버퍼 오버플로 방지**
- **슬라이딩 윈도우(Sliding Window)**: 수신 측이 처리 가능한 윈도우 크기를 송신 측에 알림
- 윈도우 크기만큼 ACK 없이 전송 가능 → 한 번에 여러 세그먼트 전송

```
윈도우 크기 = 3:
→ [1][2][3] 전송 → ACK 1 수신 → [4] 추가 전송
→ [2][3][4] 전송 가능 (슬라이딩)
```

### 혼잡 제어 (Congestion Control)

- **네트워크 혼잡 방지** (라우터 버퍼 오버플로 방지)

#### Slow Start (느린 시작)

```
cwnd (혼잡 윈도우):
1 → 2 → 4 → 8 → ... (RTT마다 2배) → ssthresh 도달 시 Congestion Avoidance로
```

#### Congestion Avoidance (혼잡 회피)

```
ssthresh 이후: 1씩 선형 증가 (RTT마다 +1)
```

#### 혼잡 감지 시

```
패킷 손실 (타임아웃):
→ ssthresh = cwnd / 2
→ cwnd = 1 (Slow Start 재시작)

3번 중복 ACK:
→ ssthresh = cwnd / 2
→ cwnd = ssthresh (TCP Reno: Fast Recovery)
```

### 오류 제어

- **시퀀스 번호(Sequence Number)**: 바이트 단위 순서 보장
- **확인 응답(ACK)**: 수신 확인
- **재전송 타이머**: ACK 수신 안 되면 재전송
- **체크섬**: 데이터 무결성 확인

## UDP (User Datagram Protocol)

- **단순 전송**, 신뢰성 없음
- **낮은 오버헤드** → 실시간 애플리케이션에 적합

### UDP 헤더 (단순)

```
[출발지 포트 | 목적지 포트]
[길이        | 체크섬     ]
```

총 8바이트 (TCP 헤더 20바이트에 비해 가벼움)

### UDP 사용 사례

| 애플리케이션 | 이유 |
|-----------|------|
| DNS | 단순 요청-응답, 빠른 속도 |
| 동영상 스트리밍 | 약간의 손실 허용, 낮은 지연 중요 |
| VoIP/인터넷 전화 | 실시간 음성, 재전송하면 의미 없음 |
| 온라인 게임 | 낮은 레이턴시 우선 |
| QUIC (HTTP/3) | UDP 기반으로 직접 신뢰성 구현 |

## TCP 상태 다이어그램 (주요)

```
CLOSED → LISTEN (서버 대기)
       → SYN_SENT (클라이언트 연결 요청)

LISTEN → SYN_RECEIVED (SYN 수신)
SYN_RECEIVED → ESTABLISHED (ACK 수신)
SYN_SENT → ESTABLISHED (SYN+ACK 수신 후 ACK 전송)

ESTABLISHED → FIN_WAIT_1 (FIN 전송)
FIN_WAIT_1 → FIN_WAIT_2 (ACK 수신)
FIN_WAIT_2 → TIME_WAIT (FIN 수신 후 ACK 전송)
TIME_WAIT → CLOSED (2MSL 후)
```

## Exam/Test Patterns

| Scenario/Keyword | Answer |
|-----------------|--------|
| TCP vs UDP 신뢰성 | TCP=**신뢰성 보장**, UDP=**빠르지만 신뢰성 없음** |
| 3-way handshake 순서 | **SYN → SYN+ACK → ACK** |
| 4-way handshake 순서 | **FIN → ACK → FIN → ACK** |
| TIME_WAIT 이유 | **마지막 ACK 유실 대비, 소켓 재사용 방지** |
| 흐름 제어 vs 혼잡 제어 | 흐름=**수신자 버퍼**, 혼잡=**네트워크** 오버플로 방지 |
| Slow Start | cwnd **1부터 2배씩 증가**, ssthresh 후 선형 |
| DNS가 UDP 쓰는 이유 | **단순 요청-응답**, 빠른 속도 |
| UDP 헤더 크기 | **8바이트** |

## Related Notes
- [[03-네트워크계층-IP]]
- [[05-응용계층-HTTP기초]]
- [[01-네트워크-개요]]
