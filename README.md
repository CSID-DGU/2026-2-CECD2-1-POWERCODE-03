# 2026-2-CECD2-1-POWERCODE-03

**ESB 로그 기반 PROCESS 단위 이상 징후 탐지·운영 시스템**  
동국대학교 컴퓨터·AI학부 종합설계2 (01분반 03조)

대규모 엔터프라이즈 연계 솔루션(ESB, Enterprise Service Bus)의 트랜잭션 로그에서 운영 이상(Operational Anomaly)을 실시간 탐지하고, 관리자가 웹 화면에서 규칙·모델을 직접 운영할 수 있는 통합 관제 시스템입니다.

---

## 시스템 구성 및 디렉터리 구조

단일 GPU 서버의 Docker Compose 환경에서 7개 핵심 컨테이너(`web`, `api`, `collector`, `detector`, `incidents`, `trainer`, `llm`)가 `PostgreSQL 17`을 공유하는 구조입니다.

```text
.
├── server/                 # 배포 가능한 런타임 영역
│   ├── frontend/           # React + TypeScript + Vite 웹 대시보드
│   ├── backend/            # Node.js + Express REST API, JWT 인증, SSE, 알림
│   ├── worker/             # Python 수집(collector)·판정(detector)·사건(incidents)·학습(trainer)·LLM 워커
│   ├── contracts/          # 컨테이너 간 API·작업 큐·판정 근거·모델 산출물 계약 문서
│   └── infra/              # Docker Compose 배포 설정, nginx, DB 마이그레이션
├── research/               # 합성 이상 생성·타당성 검증·모델 비교 실험 코드 (런타임 비의존)
├── automation/             # 저장소 자동화 유틸리티
└── .github/workflows/      # CI 단위·통합 검증 워크플로
