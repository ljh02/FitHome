# FitHome 개발 가이드

[프로젝트 소개로 돌아가기](../README.md)

## 동작 구조

```mermaid
flowchart LR
    User[사용자] --> Web[HTML · CSS · JavaScript]
    Web --> API[Python API 서버]
    API --> Areas[생활권 데이터]
    API --> Apartments[공동주택 스냅샷]
    API --> Risk[추천 · 가격 · 전세 위험 모델]
    API -. 선택 연동 .-> Public[서울시 · 국토교통부 공공데이터]
    API -. 선택 연동 .-> Route[Kakao · ODsay · TMAP]
    API -. 선택 연동 .-> Agent[Claude · Ollama]
```

웹 화면과 JSON API는 같은 Python 서버에서 제공됩니다. 기본 실행에는 외부 Python 패키지가 필요하지 않으며, API 키가 없거나 외부 호출이 실패해도 저장소의 스냅샷과 명시적인 폴백 값을 사용합니다.

## 기술 스택

| 영역 | 기술 |
| --- | --- |
| Frontend | HTML, CSS, Vanilla JavaScript |
| Map | Leaflet, OpenStreetMap, Leaflet.markercluster |
| 3D | Three.js |
| Backend | Python `http.server` 기반 JSON API |
| Data | 서울시 전월세 실거래 집계, 서울시 공동주택 정보, 생활 SOC·안전환경 스냅샷 |
| AI Agent | Anthropic Claude(선택), Ollama(선택), 규칙 기반 질의응답 |

## 빠른 시작

### 1. 저장소 복제

```bash
git clone https://github.com/ljh02/FitHome.git
cd FitHome
```

### 2. 서버 실행

Python 3.10 이상이 필요합니다.

```bash
python3 api/movevalue_api.py --port 5173
```

Windows에서는 다음 명령을 사용할 수 있습니다.

```powershell
py -3 api/movevalue_api.py --port 5173
```

브라우저에서 [http://127.0.0.1:5173](http://127.0.0.1:5173)에 접속합니다.

기본 서비스는 별도 패키지 설치나 API 키 없이 실행됩니다. Leaflet 등 브라우저 라이브러리와 OpenStreetMap 타일을 불러오려면 인터넷 연결이 필요합니다.

### 3. 선택 연동 설정

실시간 주소·교통·공공데이터 또는 AI Agent를 사용하려면 예제 파일을 복사해 필요한 값만 입력합니다.

```bash
cp .env.example .env
```

```powershell
Copy-Item .env.example .env
```

| 환경변수 | 용도 |
| --- | --- |
| `KAKAO_REST_API_KEY` | 상세 주소 좌표 변환, 주변 생활 SOC·안전시설 검색 |
| `ODSAY_API_KEY` | 대중교통 경로 조회 |
| `TMAP_APP_KEY` | TMAP 대중교통 경로 조회 |
| `SEOUL_OPEN_API_KEY` | 서울시 공동주택·대기 데이터 갱신 |
| `MOLIT_SERVICE_KEY` | 국토교통부 매매·전월세 실거래가 조회 |
| `ANTHROPIC_API_KEY` | Claude 기반 AI Agent |
| `OLLAMA_HOST`, `OLLAMA_MODEL` | 로컬 Ollama 기반 AI Agent |

실제 키는 `.env`에만 저장하고 커밋하지 마세요. 전체 선택 변수와 대체 변수 이름은 [.env.example](../.env.example)에서 확인할 수 있습니다.

### AI Agent 사용

Claude를 사용할 때만 선택 패키지를 설치합니다.

```bash
python3 -m pip install anthropic
```

로컬 Ollama를 사용하려면 Ollama 서버와 모델을 준비합니다.

```bash
ollama pull gemma4:latest
ollama serve
```

서버는 Claude를 먼저 확인하고, 사용할 수 없으면 Ollama를 확인합니다. 두 엔진 모두 준비되지 않은 경우 일반 추천·지도·전세 위험 점검 기능은 그대로 사용할 수 있으며, 규칙 기반 `GET /api/property-agent`도 제공됩니다.

## 주요 API

| Method | Endpoint | 설명 |
| --- | --- | --- |
| `GET` | `/api/health` | 데이터 로딩 및 외부 연동 상태 |
| `GET` | `/api/areas` | 생활권 후보와 데이터 근거 |
| `GET` | `/api/recommendations` | 조건 기반 생활권 추천 |
| `GET` | `/api/apartment-recommendations` | 조건 기반 아파트 추천 |
| `GET` | `/api/apartments` | 지도 범위 내 공동주택·클러스터 |
| `GET` | `/api/commute-route` | 출발지와 목적지 사이 통근 경로 |
| `GET` | `/api/property-detail` | 단지 가격, 위험 신호, 생활권 상세 |
| `GET` | `/api/property-agent` | 규칙 기반 단지 질의응답 |
| `GET` | `/api/agent-status` | Claude·Ollama Agent 준비 상태 |
| `POST` | `/api/agent-chat` | 도구 호출형 AI Agent 대화 |

예시:

```bash
curl "http://127.0.0.1:5173/api/recommendations?budget=80&budgetMode=monthly&destination=gangnam&persona=single&limit=3"
```

세부 파라미터와 응답 필드는 [API 개발 문서](api-development.md)를 참고하세요.

## 프로젝트 구조

```text
FitHome/
├─ api/           # API 서버, 외부 데이터 어댑터, 추천·위험·Agent 로직
├─ app/           # 웹 UI, 지도, 3D 화면과 이미지 자산
├─ architecture/  # 시스템·데이터·사용자 흐름·배포 문서
├─ data/          # 정규화한 생활권 및 공동주택 스냅샷
├─ deliverables/  # 공모전 문서와 화면 증빙
├─ docs/          # 서비스 모델, 데이터 출처, 로드맵, 검증 기록
└─ scripts/       # 데이터 생성 및 외부 연동 검증 도구
```

## 데이터와 폴백 원칙

- 생활권 데이터는 서울시 2025년 전월세 공개 데이터를 15~85㎡ 거래 기준으로 집계했습니다.
- 현재 기본 데이터는 서울 주요 생활권 9개와 좌표가 있는 서울 공동주택 2,839개를 포함합니다.
- API 응답과 화면에서 실데이터, 스냅샷, 추정값, 폴백, 연계 예정 항목을 구분합니다.
- 대용량 원천 데이터는 `data/raw/`에 보관하며 Git에는 포함하지 않습니다.
- 외부 API 키가 없을 때도 추천과 지도 탐색이 가능하지만, 실제 주소·경로·최근 거래 정보는 제한될 수 있습니다.

자세한 출처와 한계는 [데이터 소스 문서](data-sources.md), 전체 구성은 [아키텍처 문서](../architecture/README.md)에서 확인할 수 있습니다.

## 검증

```bash
# Python 문법 검사
python3 -m py_compile api/*.py scripts/*.py

# JavaScript 문법 검사
node --check app/app.js

# 외부 연동 및 폴백 상태 확인(키 없이도 실행 가능)
python3 scripts/verify_live_integrations.py

# 서버 상태 확인
curl http://127.0.0.1:5173/api/health
```

기존 검증 내역은 [검증 기록](verification.md)에 정리되어 있습니다.
