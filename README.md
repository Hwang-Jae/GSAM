# 🛡️ Global Smart AI CCTV Monitoring

> **다중 해외 사업장(USA · IA) NVR 통합 실시간 관제 및 하이브리드 AI 이상 감지 플랫폼**  
> FastAPI · OpenCV · Gemini Vision API · ClickHouse OLAP 기반 스마트 팩토리 안전·보안 관제 시스템

🔗 **Live Interactive Demo (Mockup):** [https://hwang-jae.github.io/Global-Smart-AI-CCTV-Monitoring/](https://hwang-jae.github.io/Global-Smart-AI-CCTV-Monitoring/)

---

## 1. 프로젝트 개요 (Project Overview)

### 1.1 추진 배경 및 해결 과제
* **분산된 NVR 관제 환경 통합:** 해외 사업장(USA, IA 등)별로 상이한 NVR 장비(LTS PRO-X, Hikvision, ONVIF)와 IP 대역으로 운영되던 총 **79개 채널(USA 32CH + IA 47CH)**을 단일 웹 대시보드에서 통합 모니터링할 필요가 있었습니다.
* **NVR 과부하 및 인증 차단 해결:** 다수 채널을 동시에 호출할 때 발생하는 임베디드 NVR의 세션 한계 초과, `401 Unauthorized` 보안 잠금, 빈 채널 타임아웃 지연 문제를 아키텍처 단에서 해결했습니다.
* **수동 육안 관제의 한계 극복:** 24시간 수동 육안 감시 대신 **1차 경량 움직임 감지 + 2차 VLM(비전 언어 모델) 정밀 상황 판독**을 결합하여 화재·연기, 작업자 쓰러짐, 비인가 침입, 통로 적치물을 실시간 탐지하고 OLAP DB에 자동 적재합니다.

### 1.2 핵심 성과 요약
| 구분 | 기존 환경 | 개선 후 (Global Smart AI CCTV Monitoring) |
| :--- | :--- | :--- |
| **관제 범위** | 사업장별 개별 NVR 클라이언트/웹 분리 접속 | 단일 웹 대시보드 내 `ALL / USA / IA` 통합 탭 관제 (79CH) |
| **연결 안정성** | 동시 접속 시 NVR 세션 초과 및 401/502 오류 빈발 | NVR IP별 직렬 락(Serial Lock) 및 ONVIF/RTSP 다중 폴백으로 무중단 수신 |
| **이상 감지** | 사고 발생 후 사후 녹화 영상 수동 조회 | 1차 OpenCV 움직임 포착 → 2차 Gemini VLM 판독 → 3초 내 실시간 경보 |
| **데이터 분석** | NVR 로컬 디스크 단기 보관 후 덮어쓰기 | **ClickHouse** 시계열 적재로 이상 이력 및 채널 가동률(Health) 장기 추적 |

---

## 2. 시스템 구성도 (System Architecture)

```mermaid
flowchart LR
    subgraph EDGE["🏭 해외 사업장 Edge NVR (RTSP / ONVIF)"]
        NVR1["USA NVR<br/>(32 Channels)"]
        NVR2["IA NVR<br/>(47 Channels)"]
    end

    subgraph PROXY["⚙️ FastAPI 관제 프록시 & AI 파이프라인 (server.py)"]
        LOCK["NVR별 직렬 큐 &<br/>다중 RTSP URL 폴백"]
        MEM["In-Memory 프레임 캐시<br/>(Sub / Main Stream)"]
        CV["1차 경량 감지<br/>(OpenCV 프레임 차분)"]
        VLM["2차 정밀 상황 판독<br/>(Gemini Vision API)"]
        HC["헬스체크 워커<br/>(60초 주기 상태 수집)"]
    end

    subgraph STORAGE["🗄️ OLAP 데이터 저장소"]
        CH[("ClickHouse<br/>cctv_anomaly_events<br/>cctv_channel_health")]
        SNAP["증거 스냅샷 저장소<br/>(/snapshots/YYYYMMDD)"]
    end

    subgraph CLIENT["🖥️ 통합 관제 웹 대시보드 (index.html)"]
        UI["64·36·25·16·9·4분할 그리드<br/>사업장별 탭 & 실시간 확대"]
        ALERT["긴급 경보 배너 & 사운드<br/>ClickHouse 알람 이력 패널"]
    end

    NVR1 & NVR2 -->|RTSP over TCP| LOCK
    LOCK --> MEM
    MEM -->|Sub Stream| CV
    CV -->|임계치 초과 시| VLM
    VLM -->|이상 판정 JSON| CH
    VLM -->|증거 프레임 저장| SNAP
    MEM --> HC --> CH
    MEM -->|Snapshot / MJPEG| UI
    CH -->|REST Polling| ALERT