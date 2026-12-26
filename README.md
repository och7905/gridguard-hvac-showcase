> **안내:** 본 저장소는 **GridGuard HVAC**의 주요 기능과 실행 화면을 소개하기 위한 **쇼케이스(Showcase) 저장소**입니다. 실제 전체 코드는 별도의 비공개 저장소에서 관리하고 있습니다.

<img width="480" alt="GridGuard HVAC" src="https://github.com/user-attachments/assets/5edbb14c-0930-45e5-9c7b-0c53a0b9b6a3" />

> **수동 전원·중앙 온도 제한 캠퍼스 환경용 공간 등급별 HVAC 시뮬레이터 및 가드레일 최적화**

![Status](https://img.shields.io/badge/status-Phase%201~6%20complete-10b981)
![Tests](https://img.shields.io/badge/unittest-41%2F41%20passed-0284c7)
![Assumption](https://img.shields.io/badge/data-is__assumption%3Dtrue-f59e0b)
![Runtime](https://img.shields.io/badge/runtime-Python%20stdlib%20ready-64748b)
[![License](https://img.shields.io/badge/license-MIT-3b82f6)](LICENSE)

> **⚠️ 투명성 고지 (`is_assumption: true`)**  
> 본 저장소의 모든 전력(kWh), 시간대별 요금(TOU), 피크(kW), 탄소 배출량(kgCO2eq) 수치는 실제 캠퍼스 계측값이 아닌 **시뮬레이션 비교용 가정치**입니다. 실설비 적용 전에는 `configs/*.example.json`을 실제 건물 제원으로 교체하고 모의 관제(Shadow Mode)로 검증해야 합니다.

---

## 1. 프로젝트 개요 & 핵심 가치

- **프로젝트명**: GridGuard HVAC (`gridguard-hvac`)
- **문제 배경**: 대학 강의실·회의실·실습실 다수는 **전원 ON/OFF는 현장 사용자의 수동 조작에 의존**하고 **온도 상·하한만 중앙에서 제한하는 하이브리드 환경**으로 운영됩니다. 이 구조는 휴강·공실·유령예약(No-show) 시 냉난방 방치와 에너지 낭비를 낳고, 반대로 일괄 OFF로 전환할 경우 **PC 실습실 잔열 불편**이나 **서버실 과열 장애** 위험을 초래합니다.
- **핵심 해결책**:
  1. **공간 등급제(`room_tier`) 분리**: `MEETING_ROOM`(일반 강의실·회의실, 공실 절전 허용), `LAB_PC`(PC 실습실, 잔열 감쇠 및 사전 예냉 고려), `SERVER_ROOM`(전산 서버실, 보호 상한 고정 및 스케줄 OFF 절대 차단)
  2. **결정론적 하드 가드레일**: 최소 ON/OFF 유지 슬롯, 온도 상·하한 및 보호 상한 클리핑, 슬롯당 변화폭 제한, 수동 조작 유지 시간(TTL) 우선, `SERVER_ROOM` OFF 차단을 100% 결정론적 코드(`core/guardrail.py`)로 강제
  3. **안전장치 & 벤더 비종속 제어**: **모의 관제(Shadow Mode)** 로 추천만 기록하고, 비상 시 **비상 복귀(Kill Switch)** 로 `baseline_manual_safe`에 즉시 복귀하며, `HVACController` 인터페이스로 시뮬레이터·Mock MQTT/BACnet·향후 실설비 BMS/API 어댑터를 교체 가능하게 설계

---

## 2. 시스템 아키텍처 & 제어 파이프라인

단일 진입 파이프라인(`core/pipeline.py`의 `run_control_cycle()`)을 통해 **비정형 입력/보조 에이전트**와 **결정론적 제어 코어**를 명확히 분리합니다.

```mermaid
flowchart LR
  A["입력 계층<br/>시간표 CSV · 이미지 업로드 후보<br/>예약 · 기상 데이터"] --> B["서브 에이전트 보조<br/>agent/brief.py · timetable_vision.py<br/>requires_human_review=true"]
  B -->|"운영자 승인 시에만 반영<br/>(자동 적용 차단)"| C["메인 알고리즘 최적화<br/>core/optimizer.py<br/>비용함수 96슬롯 스케줄"]
  A --> C
  C --> D["결정론적 하드 가드레일<br/>core/guardrail.py<br/>최소 ON/OFF · 보호 상한 · Kill Switch"]
  D --> E["제어 어댑터 발행<br/>controllers/mock_sim.py<br/>controllers/mock_mqtt.py"]
```

- **승인 게이트 강제**: `agent/brief.py`(오프라인 규칙 기반 공지 파서)와 `agent/timetable_vision.py`(이미지 후보 추출 파서)의 출력은 항상 `requires_human_review=True`, `is_assumption=True` 후보로만 반환됩니다. 운영자가 명시적으로 승인하기 전까지 메인 제어 입력(`occupancy`, `reserved`)에 영향을 주지 않습니다.
- **동적 공간 확장**: 입력 시간표·예약에 `rooms.example.json` 미등록 `room_id`가 들어와도 이름 규칙으로 등급을 추론(기본값 `MEETING_ROOM`, `is_assumption=True`)하고 안전 기본 정격·가드레일을 부여해 중단 없이 동작합니다.

### 프로젝트 디렉터리 구조

```text
gridguard-hvac/
├─ README.md
├─ .gitignore
├─ .gitattributes
├─ configs/
│  ├─ rooms.example.json            # 공간 등급·정격 kW·열용량·중앙 온도 제한 가정치
│  ├─ tariff_tou.example.json       # 계절·시간대별 TOU 단가 및 배출계수 가정치
│  └─ guardrails.example.json       # 15분 슬롯 기준 하드 가드레일 파라미터
├─ data/
│  └─ sample/
│     ├─ timetable.example.csv      # 정규 시간표 샘플 (5행)
│     ├─ reservations.example.csv   # 휴강/긴급대관/유령예약/정상예약 샘플 (4행)
│     └─ weather.example.csv        # 시간별 기상 샘플 (5행)
├─ core/
│  ├─ __init__.py                   # PEP 562 지연 export (RuntimeWarning 방지)
│  ├─ loader.py                     # CSV/JSON 로더, 15분 정규화, 결측 forward-fill, 동적 공간 추론
│  ├─ guardrail.py                  # 결정론적 하드 가드레일 엔진 & 감사 사유 코드
│  ├─ simulator.py                  # 15분 슬롯 1차 RC 열·전력 시뮬레이터 & 비교표 CLI
│  ├─ optimizer.py                  # TOU·피크·이탈·스위칭 비용 최적화기 & 비교표 CLI
│  ├─ anomaly.py                    # 4종 이상 탐지(INFO/WARN/CRITICAL)
│  └─ pipeline.py                   # 단일 진입 run_control_cycle() & 승인 변환 헬퍼
├─ controllers/
│  ├─ __init__.py
│  ├─ base.py                       # HVACController 추상 인터페이스
│  ├─ mock_sim.py                   # SimulatorAdapter (Shadow/Live/Kill Switch)
│  └─ mock_mqtt.py                  # MockMQTTAdapter (인메모리 토픽 발행·피드백)
├─ agent/
│  ├─ __init__.py
│  ├─ brief.py                      # 오프라인 규칙 기반 공지 파서·운영자 브리핑 (LLM 선택 분리)
│  └─ timetable_vision.py           # 시간표 이미지 후보 추출기 & image_stub_fallback
├─ api/
│  ├─ __init__.py
│  └─ main.py                       # GridGuardService, FastAPI 팩토리, 무의존성 HTTP 서버
├─ web/
│  ├─ README.md
│  ├─ index.html                    # 온보딩 + 좌측 공간 사이드바 + 관제 대시보드
│  ├─ styles.css
│  └─ app.js
├─ docs/
│  └─ screenshots/                  # README 공개용 대시보드 스크린샷 (4장)
│     ├─ 01_onboarding.png
│     ├─ 02_dashboard_main.png
│     ├─ 03_server_protection.png
│     └─ 04_killswitch_audit.png
└─ tests/
   ├─ test_guardrail_skeleton.py    # 1단계: 로더·결측 폴백·가드레일·시뮬레이터
   ├─ test_phase2_core.py           # 2단계: 최적화기·이상 탐지·Mock 어댑터
   ├─ test_phase3_api_agent.py      # 3단계: 오프라인 파서·API·정적 에셋 보안
   ├─ test_phase4_pipeline.py       # 4단계: 단일 제어 파이프라인·승인/반려 게이트
   ├─ test_phase5_onboarding.py     # 5단계: 시간표 온보딩·동적 공간·빠른 칩
   └─ test_phase6_image_timetable.py # 6단계: 이미지 업로드 폴백·수정 행 반영
```

---

## 3. 주요 기능 요약

- **15분 슬롯(일 96슬롯) 1차 RC 열·전력 시뮬레이터 (`core/simulator.py`, `core/loader.py`)**
  - 외기 온도, 재실 발열, `LAB_PC` 퇴실 후 잔열 감쇠(`residual_heat_decay_slots`), `SERVER_ROOM` 고정 장비 발열 반영
  - 기상·센서 결측/지연 시 직전 유효값 **forward-fill 보정** 및 `is_imputed=True` 플래그 기록
- **비용함수 기반 스케줄 최적화 (`core/optimizer.py`)**
  - `TOU 전력요금 + 피크 페널티 + 불쾌적 이탈 페널티 + ON/OFF 스위칭 페널티` 합계 최소화
  - 공간 등급 제약 및 `LAB_PC` 사전 예냉 리드타임(`pre_cool_lead_slots`) 반영, 모든 출력은 `GuardrailEngine.evaluate()` 통과 보장
- **4종 이상 탐지 & 알림 피로도 완화 (`core/anomaly.py`)**
  - 유령예약 의심(`GHOST_RESERVATION`), 공실 유지 운전(`STUCK_ON_VACANT`), 서버실 온도 상승(`SERVER_ROOM_TEMP_DRIFT`), 예측-실측 온도 잔차(`RESIDUAL_ANOMALY`) 탐지
  - 단일 슬롯 노이즈를 억제하고 `INFO` / `WARN` / `CRITICAL` 등급 및 점수(0~100) 산출
- **경량 관제 대시보드 (`web/`, 외부 CDN·빌드 도구 없음)**
  - **시간표 온보딩 시작 화면**: `CSV/텍스트` 입력(샘플 불러오기 지원) 및 `이미지 업로드(PNG/JPG)` 후보 수정 테이블(`+ 행 추가`, 인라인 수정, 삭제, 검토 배지)
  - **동적 공간 사이드바**: 입력된 시간표·예약의 고유 `room_id` 기준으로 생성, `localStorage`로 공간별 변경 기록 유지 및 `기록 초기화` 지원
  - **비전공자 친화 UX**: 용어 한글화·괄호 병기(`시간대별 요금(TOU)`, `모의 관제(추천만 기록)`, `비상 복귀(원래대로)`, `유지 시간`), 상단 한 줄 요약 배너, 4단계 파이프라인 바, 공간별 현재 상태 카드, 배속 시연(`1x`/`10x`/`60x`), 에이전트 예외 처리 빠른 칩(`긴급 회의 추가`, `공강 처리`, `휴강 반영`, `수동 조작 TTL`)
  - **정보 계층 분리**: 상세 이상 알림·가드레일 감사 로그·파싱/파이프라인 JSON·Mock MQTT JSON·운영자 브리핑을 접힘형 `상세 로그 · 개발자 보기` 탭에 배치

---

## 4. 시뮬레이션 검증 결과 (`is_assumption: true`)

샘플 설정과 24시간(96슬롯) 여름철 시나리오 기준 **실제 콘솔(`python -m core.optimizer`) 및 대시보드에서 확인한 수치**입니다.

### Baseline vs Optimizer 비교 (기본 하루 시나리오)

| 지표 | 기존 방식 (Baseline) | 최적화 (가드레일 적용) | 증감 |
|---|---:|---:|---:|
| **전력 사용량** | `106.34 kWh` | `88.14 kWh` | **`-18.21 kWh (-17.1%)`** |
| **예상 TOU 요금** | `16,873원` | `13,841원` | **`-3,032원 (-18.0%)`** |
| **피크 전력** | `15.45 kW` | `14.96 kW` | **`-0.49 kW (-3.2%)`** |
| **탄소 배출량** | `48.81 kgCO2eq` | `40.45 kgCO2eq` | **`-8.36 kg (-17.1%)`** |
| **목표 온도 이탈** | `15분` | `0분` | **`-15분 (-100.0%)`** |
| **가드레일 개입** | `0회` | `0회` | 정상 통과 |

### 이벤트 주입 · 안전장치 시연 확인

- **휴강 주입 (`ENG-301`, `09:00~10:30`)**: 재스케줄링 후 최적화 결과가 `88.14 → 86.28 kWh`, `13,841 → 13,572원`으로 추가 절감됨을 확인
- **비상 복귀(Kill Switch) ON**: 자동 제어가 즉시 중단되고 `baseline_manual_safe` 폴백이 작동해 감사 로그에 `KILL_SWITCH_FALLBACK` **384건**(4개 공간 × 96슬롯) 기록, `SERVER_ROOM` 상시 ON 보호 유지, Mock MQTT 비상 토픽(`gridguard/hvac/system/kill_switch`) 발행 및 초기화(`RESET`) 복구 확인

### 가정치 출처 (실측 데이터와 분리 표기)

| 항목 | 가정치 / 출처 |
|---|---|
| 공간 정격 kW · 열용량 · 내부 발열 | `configs/rooms.example.json` (`is_assumption=true`) |
| 계절·시간대별 TOU 단가 | `configs/tariff_tou.example.json` (`is_assumption=true`) |
| 탄소 배출계수 | `0.459 kgCO2eq/kWh` (`configs/tariff_tou.example.json`) |
| 1차 RC 열모델 파라미터 | `COP=2.8`, 외피 열관류 계수 `UA=0.08*C` (`core/simulator.py`) |
| 기상 시계열 & 결측 보정 | `data/sample/weather.example.csv` (96슬롯 forward-fill, 보정 슬롯 91개) |
| 동적 신규 공간 제원 | 등급별 안전 기본 프로필(`core/loader.py`, `MEETING_ROOM`/`LAB_PC`/`SERVER_ROOM`) |

---

## 5. 시장성, 진입 전략 & 경쟁성

- **시장 규모 (2026년 추정, 외부 리서치 전망치 참고)**
  - 글로벌 스마트 HVAC 제어 시장: 약 **477억 달러**
  - 글로벌 BEMS(건물 에너지 관리 시스템) 시장: 약 **178억 2,000만 달러**
  - 국내 BEMS 시장: 약 **531억 원** 전망
- **진입 이유**
  - 기존 건물 **개조(Retrofit)** 수요가 빠르게 확대되는 가운데, 대형 BEMS 전면 도입 비용이 부담스러운 **대학·중소형 기관의 관리 사각지대**가 존재합니다.
  - GridGuard HVAC는 설비 공사 전에 **시간표·예약·기상 데이터만으로 절감 효과와 안전성을 모의 검증**할 수 있어 도입 장벽을 낮춥니다.
- **경쟁성 및 포지셔닝**
  - 상위 5개 대형 벤더(점유율 약 **58.4%**)와의 전면전 대신, **중소형·부분 자동화 캠퍼스 틈새**를 공략합니다.
  - **공간 등급제 + 결정론적 하드 가드레일 + 벤더 비종속 어댑터(`HVACController`)** 구조로 특정 제조사 BMS에 종속되지 않으며 안전성을 우선 확보합니다.
- **기대효과 & 보수적 절감 목표**
  - 국내 BEMS 실증 사례(약 `~20%`)와 본 시뮬레이션 결과(`-17.1%`)를 기준으로, 실제 현장 변수(단열·일사·수동 개입·통신 지연)를 고려해 **보수적으로 약 10~20% 에너지 절감**을 목표로 합니다.

---

## 6. 빠른 실행 & 테스트 방법

외부 패키지 없이 Python 3.11+ 표준 라이브러리만으로 즉시 실행할 수 있습니다.

```bash
# 1) 무의존성 로컬 서버 + 웹 대시보드 실행 (기본 권장)
python -m api.main
# 브라우저에서 http://127.0.0.1:8000 접속 (종료: Ctrl+C)

# 2) 전체 단위·스모크 테스트 (현재 41/41 통과)
python -m unittest discover -s tests -v

# 3) 콘솔 비교 요약표 확인
python -m core.simulator
python -m core.optimizer
```

향후 FastAPI 정식 실행 환경이 필요할 때는 아래 명령으로 동일 앱을 띄울 수 있습니다.

```bash
pip install fastapi uvicorn
uvicorn api.main:create_app --factory --reload --port 8000
```

> Windows에서 기본 `python`이 Microsoft Store 별칭으로 연결된 경우 실제 Python 실행 경로(예: `C:\Users\<사용자>\AppData\Local\Python\bin\python.exe`)로 대체 실행하세요.

### 주요 API 엔드포인트 (`api/main.py`)

| Method | Path | 설명 |
|---|---|---|
| `GET` | `/api/health` | 서버·모의 관제·비상 복귀 상태 확인 |
| `GET` | `/api/summary` | Baseline vs Optimizer KPI, 비용 분해, 파이프라인 요약, 가정치 출처 |
| `GET` | `/api/timeseries?room_id=...` | 96슬롯 온도·전력·전원·설정온도·TOU 단가·결측 보정·동적 공간 메타 |
| `GET` | `/api/pipeline` | 4단계 파이프라인 상태 및 검토 대기 후보 목록 |
| `GET` | `/api/timetable/sample` | 기본 샘플 시간표 CSV 조회 |
| `POST` | `/api/timetable` | CSV/간편 행(`csv_text`) 또는 수정된 이미지 후보 테이블(`rows`) 반영 |
| `POST` | `/api/timetable/parse-image` | PNG/JPG 시간표 이미지 후보 추출(미설정 시 `image_stub_fallback`) |
| `POST` | `/api/events` | 이벤트 주입 및 재스케줄링(`CANCELLED`, `EMERGENCY_BOOKING`, `GHOST_RESERVATION`, `MANUAL_OVERRIDE`, `HEATWAVE`, `COLDWAVE`, `RESET`) |
| `POST` | `/api/safety` | `shadow_mode`, `kill_switch_enabled` 토글 |
| `GET` | `/api/audit` | 가드레일 개입 건수 및 슬롯별 차단/보정 감사 로그 |
| `GET` | `/api/anomalies?severity=...` | 이상 탐지 결과 및 등급 필터(`ALL`/`INFO`/`WARN`/`CRITICAL`) |
| `GET` | `/api/mqtt` | Mock MQTT 텔레메트리·발행 토픽 스냅샷 |
| `POST` | `/api/brief/parse` | 오프라인 공지 후보 추출(`PENDING_REVIEW`, `auto_applied: false`) |
| `POST` | `/api/brief/approve` / `reject` | 공지 후보 승인(메인 제어 반영) 또는 반려 |
| `GET` | `/api/brief` | 가드레일·이상 탐지 기반 운영자 브리핑 요약 |

---

## 7. 한계, 방어선 & 투명성 고지

### 알려진 한계 및 방어선

| 한계 / 위험 | 현재 상태 및 방어선 |
|---|---|
| **Sim-to-Real 갭 & 실측 데이터 부재** | 실제 건물의 단열, 창호 일사, 재실자 이동, 공조기(EHP/VRF/AHU) 특성 차이로 실측 절감률은 가정치와 다를 수 있습니다. **모의 관제(Shadow Mode)** 로 선검증 후 제한적 적용을 권장합니다. |
| **가정치 한계** | `rooms`, `tariff_tou`, `guardrails`, `weather` 파일은 예시 가정치이며 모든 API 응답과 UI에 `is_assumption: true`를 명시합니다. |
| **알림 누적 이슈 (에피소드 병합 예정)** | 기본 시나리오에서 `서버실 B101(ENG-B101)`이 보호 상한(`24.0℃`) 대비 `0.5℃` 여유(`23.5℃`)로 유지되면서 `warn_margin_c=1.0℃` 구간에 연속 95슬롯 머물러 `주의 이상 알림 95건`으로 집계됩니다. 향후 동일 원인 연속 알림을 **에피소드 단위 1건으로 병합(디바운스)** 할 예정입니다. |
| **이미지/비정형 파싱 오류** | VLM/OCR 미설정 시 `image_stub_fallback`으로 안전 전환되며, 병합 셀·색상 범례·다중 호실 표는 자동 확정하지 않고 `requires_human_review=True`와 검토 배지를 강제합니다. |
| **비상 상황·오제어 위험** | `GuardrailEngine`의 최소 ON/OFF 간격, 보호 상한 고정, 수동 조작 TTL 우선, **비상 복귀(Kill Switch)** 로 `baseline_manual_safe` 즉시 전환을 보장합니다. |

### AI 코딩 도구 활용 고지

본 프로젝트는 설계 정리, 초기 스캐폴딩, 코어·대시보드·테스트 코드 초안 작성 및 문서화 과정에서 **AI 코딩 도구(Google Antigravity 등)** 를 보조적으로 활용했습니다.

- 모든 결정론적 가드레일 우선순위, 시뮬레이션 수식, 단위 테스트(**41/41 통과**), 대시보드 동작 및 출력 수치는 직접 실행·검증했습니다.
- 포트폴리오 공개 시 시뮬레이션 가정치(`is_assumption=true`)와 실제 측정 데이터를 명확히 구분해 표기합니다.

---

## 8. 화면 미리보기 (스크린샷)

> 로컬 시연 리포트·개인 캡처·PDF(`reports/`, `docs/demo_assets/`, `docs/demo_walkthrough.md`, `*.pdf`)는 `.gitignore`로 제외하고, GitHub 공개용 화면 캡처 4장만 `docs/screenshots/`에 포함했습니다.

### ① 시간표 온보딩 (`CSV / 텍스트` · `이미지 업로드(PNG/JPG)`)
![시간표 온보딩 화면](docs/screenshots/01_onboarding.png)

### ② 메인 관제 대시보드 (좌측 동적 공간 사이드바 · 4단계 파이프라인 · KPI · 비교 차트)
![메인 관제 대시보드](docs/screenshots/02_dashboard_main.png)

### ③ 서버실 B101 보호 상한(24.0℃) 상시 유지
![서버실 보호 상한 유지](docs/screenshots/03_server_protection.png)

### ④ 비상 복귀(원래대로) 경고 배너 & 가드레일 감사 로그 (384건)
![비상 복귀 및 가드레일 감사 로그](docs/screenshots/04_killswitch_audit.png)

---

## 9. 라이선스

본 프로젝트는 [MIT License](LICENSE)를 따릅니다.
