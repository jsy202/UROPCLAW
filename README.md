<div align="center">

<img src="docs/images/banner.png" alt="멀티 AI Agent 커뮤니티 기반 차량 환경 정보 공유 및 상황 인지 시스템" width="100%">

<h3>CARLA 감시 영상에서 지정 색상 차량을 찾아 Discord로 알리는 멀티 AI 에이전트 시스템<br>VLM 앞단 단계별 필터로 6,000프레임당 VLM 요청 후보를 평균 22.2회로 축소</h3>

[![tests](https://github.com/jsy202/UROPCLAW/actions/workflows/test.yml/badge.svg)](https://github.com/jsy202/UROPCLAW/actions/workflows/test.yml) ![python](https://img.shields.io/badge/python-3.10-3776AB?logo=python&logoColor=white) ![carla](https://img.shields.io/badge/CARLA-0.9.13-1f6feb) ![yolo](https://img.shields.io/badge/YOLOv8s-detection-00FFFF) ![discord](https://img.shields.io/badge/Discord-4%20agents-5865F2?logo=discord&logoColor=white) [![paper](https://img.shields.io/badge/KSAE%202026%20Spring-paper-B31B1B)](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12895077)

[**논문**](#-논문) · [**시스템 구성**](#%EF%B8%8F-시스템-구성) · [**30세트 검증**](#-30세트-검증) · [**문제해결**](#-문제해결) · [**바로 실행**](#-바로-실행) · [**인용**](#-인용)

<img src="validation/carla_e2e/progressive_filter_study/results/scene_comparison.jpg" alt="CARLA 감시 화면: 맑은 낮, 낮은 태양 고도, 비 오는 낮에서 YOLO 차량 검출" width="95%">

<sub>CARLA Town10HD 고정 카메라 · 왼쪽부터 맑은 낮 / 낮은 태양 고도 / 비 오는 낮 · YOLOv8s 차량 검출 결과</sub>

</div>

<br>

## ✨ 핵심 기능

<table>
<tr>
<td width="33%" valign="top">

### 🤖 멀티 에이전트 감시
AI 에이전트 4개(uropclaw1~4)가 카메라 구역을 나눠 감시. 사용자는 Discord에서 아무 에이전트에게나 한국어로 명령하고, 미션은 에이전트 간 공유.

</td>
<td width="33%" valign="top">

### 🔍 단계별 후보 선별
YOLO → HSV 색상 → 추적 → 목표 색 선별 → 중복 억제 순서로 후보를 줄인 뒤, 남은 후보만 VLM이 확인.

</td>
<td width="33%" valign="top">

### 🔔 실시간 경보
목표 차량 확인 시 검출 이벤트 기록 후 Discord 채널에 한국어로 보고.

</td>
</tr>
</table>

> 모든 프레임을 VLM에 보내 "목표 차량인가"를 묻는 방식은 단순하지만, 프레임 수만큼 요청이 생겨 부하와 비용이 큼. 빠르고 가벼운 단계가 먼저 후보를 거르고, VLM은 마지막 확인만 담당하는 구조.

<br>

## 📄 논문

<table>
<tr>
<td>

**멀티 AI Agent 커뮤니티 기반 차량 환경 정보 공유 및 상황 인지 시스템**<br>
*Multi-AI Agent Community-Based System for Information Sharing and Situation Awareness in Vehicle Environments*

이유성, 정승욱, 이윤수, 김종찬 · 국민대학교<br>
<sub>YuSeong Lee, SeungYook Jung, YunSoo Lee, Jong-Chan Kim</sub><br>
2026 한국자동차공학회 춘계학술대회, p. 1613, 2026년 5월

[![DBpia](https://img.shields.io/badge/DBpia-논문%20보기-005BAC)](https://www.dbpia.co.kr/journal/articleDetail?nodeId=NODE12895077)
[![code](https://img.shields.io/badge/연구%20당시%20코드-research--baseline-555)](https://github.com/jsy202/UROPCLAW/tree/research-baseline)

</td>
</tr>
</table>

키워드: Multi-Agent System · Inter-Agent Communication · AI Assistant · Active Information Sharing

<br>

## ⚙️ 시스템 구성

<p align="center">
<img src="docs/images/system.png" alt="사용자 ↔ Discord AI 에이전트 4개(각자 YOLO·HSV·추적·중복 억제·VLM) ← CARLA 카메라" width="100%">
</p>

| 단계 | 역할 |
|---|---|
| YOLOv8s | 프레임에서 차량(car, bus, truck, motorcycle) bounding box 검출 |
| HSV 색상 라벨 | 검출 box 중앙의 HSV 분포로 색상 라벨 부여 |
| IoU 추적 | 프레임 간 box를 IoU로 연결해 track ID 유지 |
| 목표 색 선별 | 이번 프레임에 실제로 매칭된 차량 중 현재 색이 목표 색인 것만 후보로 전달 |
| 대상별 중복 억제 | track 단위 30초 cooldown, 끊긴 track의 연속성 판단으로 같은 차량의 반복 요청 억제 |
| VLM | 남은 후보 crop 확인 (`claude --print` CLI, 실패 시 fail-open) |
| AlertPolicy | 미션 조건과 VLM 결과 확인 후 검출 이벤트 기록, Discord 경보 |

코드 기준 상세 구조: [pipeline_architecture.md](validation/pipeline_architecture.md)

<br>

## 🧪 30세트 검증

환경과 차량 조건을 바꾼 테스트 세트 30개(세트당 10 Hz × 600초 = 6,000프레임, 총 180,000프레임)로 필터 구성과 처리 순서를 비교.

<p align="center">
<img src="docs/images/funnel.png" alt="30세트 평균: YOLO 8,681.43 → HSV 384.50 → 중복 억제 22.23, 목표 차량 포함 180 → 179 → 177/180" width="100%">
</p>

| 환경 | 차량 수 | 시드 | 세트 수 |
|---|---|---|---:|
| 맑은 낮 (태양 고도 60°) | 30대 · 70대 | 101, 102, 201, 202, 203 | 10 |
| 낮은 태양 고도 (8°, 구름 70%) | 30대 · 70대 | 동일 5개 | 10 |
| 비 오는 낮 (강수 65%, 젖은 노면 90%) | 30대 · 70대 | 동일 5개 | 10 |

- 조명·비: HSV 색 판별이 밝기, 그림자, 반사에 따라 달라지는지 확인
- 차량 30/70대: 가림, 겹침, 추적 끊김이 중복 억제에 주는 영향 확인
- 시드 5개: 차량 종류, 색상 배치, 주행 상황이 다른 반복 확보

<p align="center">
<img src="docs/images/conditions.png" alt="조건별 평균 VLM 요청 후보: 맑은 낮 17.4/24.8, 낮은 태양 18.8/28.8, 비 17.2/26.4" width="100%">
</p>

| 전체 차량 | 목표 차량 (파란색) | 세트 수 | 6,000프레임당 평균 VLM 요청 후보 |
|---|---|---:|---:|
| 30대 | 3~4대 | 15 | **17.8** |
| 70대 | 8~9대 | 15 | **26.7** |
| 전체 | | 30 | **22.23** (YOLO 후보 대비 99.74% 감소) |

<details>
<summary><b>대표 한 세트 (맑은 낮 · 차량 30대 · 시드 101)</b></summary>

| 단계 | VLM 요청 후보 | 목표 차량 포함 |
|---|---:|---:|
| YOLO 후보 | 8,167 | 4/4 |
| + HSV | 317 | 4/4 |
| + 대상별 중복 억제 | **19** | **4/4** |
| + 연속 3프레임 확인 (N3) | 18 | 4/4 |

목표 차량 4대를 모두 유지하면서 후보 8,167 → 19회 (99.77% 감소).

세트별 30행: [thirty_set_conditions.csv](validation/carla_e2e/single_set_filter_study/results/thirty_set_conditions.csv) · 구성과 평균: [EXPERIMENT_CONTEXT.ko.md](validation/carla_e2e/single_set_filter_study/EXPERIMENT_CONTEXT.ko.md)

</details>

<br>

## 🛠️ 문제해결

### 1. 연속 프레임 확인 단계 제외

- **문제.** 순간 오검출을 거르려고 넣은 연속 3프레임 확인(N3)이 짧게 보였다 사라지는 목표 차량을 놓치고, 확인을 늦춤.
- **검증.** 같은 YOLO 출력을 모든 구성에 넣고 N3 유무만 비교.

| 30세트 합계 | 중복 억제까지 | + N3 |
|---|---:|---:|
| VLM 요청 후보 | 667 | 561 |
| 목표 차량 포함 | **177/180** | 173/180 |
| 확인 지연 p95 | 약 0.2초 | 약 0.6초 (약 3배) |

- **결정.** 추가 절감(667 → 561)에 비해 지연 증가와 목표 차량 누락이 커서 운영 경로에서 제외.

### 2. 사라진 track이 계속 후보로 올라가는 문제

- **문제.** 이번 프레임에 매칭되지 않은 track까지 확인 단계에 들어가, 사라진 차량이 마지막 색으로 계속 투표. 과거 bbox로 현재 프레임을 잘라 빈 도로 이미지가 VLM 후보가 됨.
- **수정.** 이번 프레임에 실제로 매칭된 track(`disappeared == 0`)만 반영 ([`a25c6ae`](https://github.com/jsy202/UROPCLAW/commit/a25c6ae)).
- **결과.** stale 후보 0, stale 요청 0. 수정 후 요청 crop 65장 모두 실제 차량.

<table>
<tr>
<td width="30%" align="center" valign="top"><img src="validation/carla_e2e/continuous_ablation_v2/evidence/before_after/before_v1_run2_full_stale_trigger_f1300_t77.jpg" width="100%"><br><sub>수정 전 · 빈 도로가 VLM 후보</sub></td>
<td width="70%" align="center" valign="top"><img src="validation/carla_e2e/continuous_ablation_v2/evidence/before_after/after_v2_all_full_trigger_crops.jpg" width="100%"><br><sub>수정 후 · 요청 crop 전체에 실제 차량</sub></td>
</tr>
</table>

### 3. 다른 차량까지 막던 전역 cooldown

- **문제.** 카메라 하나에 30초 cooldown 하나만 걸려, 서로 다른 목표 차량도 30초 안에 나타나면 차단. 목표 차량 9대 중 5~6대만 VLM 도달.
- **수정.** track 단위 30초 cooldown으로 변경. 새 track은 같은 색, 직전 후보 2.0초 이내, 중심 거리가 box 대각선 이내일 때만 같은 차량으로 보고 억제.
- **결과.** 목표 차량 도달 5~6/9 → **9/9** (10분 연속 감시 3회 모두).

두 수정의 회귀 테스트: [test_dedup_and_stale_tracks.py](tests/unit/test_dedup_and_stale_tracks.py) (수정 전 코드에서 실패, 수정 후 통과)

<details>
<summary><b>시스템 통합 검증 (CARLA 동적 다차량)</b></summary>

| | 목표 차량 (파랑) | 비목표 차량 (빨강) |
|---|---|---|
| 성공 | 10/10 | 10/10 |
| 목표 이벤트 / 오경보 | 10 / 0 | 0 / 0 |

- CARLA 0.9.13 Town10HD_Opt, 0.1초 동기 tick, YOLOv8s (RTX 3060), 차량 16대
- 프레임 누락 0, crash 0, 매 실행 actor 17/17 정리
- 상세: [validation_report.md](validation/carla_e2e/multivehicle/validation_report.md)

</details>

<br>

## 🚀 바로 실행

CARLA, GPU, Discord 없이 전체 파이프라인 테스트 가능 (가짜 검출기·VLM·경보 사용).

```bash
git clone https://github.com/jsy202/UROPCLAW.git && cd UROPCLAW
pip install -r requirements-test.txt

python -m pytest                                                   # 157 passed, 2 skipped
python tools/replay_benchmark.py --modes proposed --frames 30 --out benchmark.json
```

<details>
<summary><b>🔧 CARLA + Discord 전체 실행</b></summary>

| 단계 | 명령 |
|---|---|
| 1. CARLA 서버 | `./CarlaUE4.sh -RenderOffScreen` (포트 2000) |
| 2. 환경 변수 | `.env`에 Discord 봇 토큰 4개, `CARLA_HOST`, `CARLA_PORT`, `CARLA_MAP` 등 설정 |
| 3. OpenClaw 게이트웨이 | `docker compose up -d --build` |
| 4. 파이프라인 | `pip install -r harness/requirements.txt && python harness/start.py` |
| 5. 명령 | Discord에서 아무 에이전트에게 "파란 차 찾아줘" |

연구 당시 상세 사용법: [original_research_readme.md](docs/original_research_readme.md) · CARLA 검증 실행: [validation/carla_e2e/README.md](validation/carla_e2e/README.md)

</details>

<br>

## 🗂️ 프로젝트 구조

```text
UROPCLAW
├─ harness/
│   ├─ core/            파이프라인 · 미션 · 오케스트레이터
│   ├─ perception/      YOLO · HSV · 추적 · 중복 억제
│   ├─ agent/           Discord 메시지 파싱 · 전송
│   ├─ gateway/         OpenClaw 연동
│   └─ policy/          경보 정책
├─ tests/               unit · integration · validation (159개)
├─ tools/               replay 벤치마크
├─ validation/carla_e2e/
│   ├─ single_set_filter_study/     30세트 정리 · 대표 세트
│   ├─ progressive_filter_study/    필터 단계별 비교 · 그래프
│   ├─ continuous_ablation_v2/      10분 연속 감시 · 결함 수정 전후
│   └─ multivehicle/                시스템 통합 검증
├─ docker-compose.yml   OpenClaw 게이트웨이 (에이전트 4개)
└─ docs/images/         README 그림
```

<br>

## 📚 문서

| 문서 | 내용 |
|---|---|
| [EXPERIMENT_CONTEXT.ko.md](validation/carla_e2e/single_set_filter_study/EXPERIMENT_CONTEXT.ko.md) | 30세트 구성 이유, 조건별 차이, 평균 |
| [SUMMARY.ko.md](validation/carla_e2e/progressive_filter_study/SUMMARY.ko.md) | 필터 단계별 비교 결론 |
| [RESEARCH_LOG.ko.md](validation/carla_e2e/progressive_filter_study/RESEARCH_LOG.ko.md) | 문제와 해결 과정 기록 |
| [continuous_ablation_v2](validation/carla_e2e/continuous_ablation_v2/validation_report.md) | 10분 연속 감시, 결함 수정 전후 |
| [pipeline_architecture.md](validation/pipeline_architecture.md) | 코드 기준 파이프라인 구조 |
| [original_research_readme.md](docs/original_research_readme.md) | 연구 당시 README 원문 |

<br>

## 📝 인용

```bibtex
@inproceedings{lee2026multiagent,
  title     = {멀티 AI Agent 커뮤니티 기반 차량 환경 정보 공유 및 상황 인지 시스템},
  author    = {이유성 and 정승욱 and 이윤수 and 김종찬},
  booktitle = {2026년 한국자동차공학회 춘계학술대회},
  pages     = {1613},
  year      = {2026},
  month     = may,
  publisher = {한국자동차공학회}
}
```

## License

연구·교육 목적. CARLA는 [CARLA 라이선스](https://carla.org/), YOLOv8은 [AGPL-3.0](https://github.com/ultralytics/ultralytics)을 따름.
