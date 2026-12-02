[← Portfolio](../../README.md) &nbsp; / &nbsp; Project 03

<p>
  <img src="../../assets/readme/nodeverse.svg" width="100%" alt="NODEVERSE — Play data. Live insight." />
</p>

# NODEVERSE · Learning Observatory

**게임 속 학습 행동을 실시간으로 모아, 어느 게임에서 막히는지 관리자 화면으로 보여 줍니다.**

`Python` `Django` `MySQL` `MongoDB` `Kafka` `Spark` `Delta Lake`

[소스 코드 ↗](https://github.com/ericsw2727/MLO_3rd_project_nodeverse) &nbsp; · &nbsp; [상세 기록](case-study.md) &nbsp; · &nbsp; [게임 플레이 ↗](https://kingdoms1212.itch.io/kkotackji)

<br />

## 한눈에 보기

| 형태 | 대상 | 나의 담당 |
|---|---|---|
| 4인 팀 프로젝트 · 팀장 | 코딩 학습자 · 교육 운영자 | 서버 파트(Django) · 관리자 대시보드 · 게임 회원·업데이트 API · Kafka·Spark 파이프라인 연동 |

자료구조·알고리즘·SQL을 3D 섬 월드와 미니게임으로 배우는 교육용 게임입니다. 게임(Godot) → 파이프라인(Kafka·Spark) → **서버(Django)** 세 파트 중 마지막 단계인 서버를 맡아, 쌓인 플레이 기록을 운영자가 읽을 수 있는 학습 진단 화면으로 만들었습니다.

<br />

## 핵심 결과

| 관리자 화면 | 게임용 API | 내 커밋 | 기간 |
|---:|---:|---:|---:|
| **8개 탭** | **회원 5종 + 업데이트** | **29개** | **11.09 ~ 11.26** |

<sub>관리자 화면: 전체 현황 · 게임 분석 · 플레이어 · 행동 로그 · 실시간 현황 · 알림 현황 · 게임 다운로드 · 릴리스 관리. 커밋은 팀 저장소의 `server/` 기록 기준입니다.</sub>

<br />

## 내가 다룬 문제

### 01 &nbsp; 실제 플레이가 화면에 보이지 않음

게임 기록은 파이프라인 컬렉션 `pipeline_learning_events`에만 쌓이는데, 대시보드는 예전 컬렉션만 읽고 있었습니다. 게임이 보내는 기기 ID를 로그인 기록으로 회원과 연결하는 모듈을 만들어 행동 로그·전체 현황·회원 상세가 실제 플레이를 집계하게 했습니다.

> `player_id(기기 ID) → game_login_history → 회원` &nbsp; `파이프라인 이벤트 → 세션·실행·시도`

[연결 모듈](https://github.com/ericsw2727/MLO_3rd_project_nodeverse/blob/92a6458613b6857b0256d4c2262da85055423233/server/telemetry/pipeline_events.py) · [문제 해결 기록](../../troubleshooting/nodeverse/2026-11-20-real-play-not-counted.md)

### 02 &nbsp; 두 경로에서 같은 기록을 다르게 계산

연결 후 같은 실행이 두 번 세지고, 파이프라인이 만든 완료 기록은 풀이 시간이 비어 "미수집"으로 나왔습니다. 이미 옮겨진 실행은 건너뛰고, 빈 풀이 시간은 원본 경로와 같은 규칙(종료 − 시작)으로 보완했습니다.

[풀이 시간 보완 코드](https://github.com/ericsw2727/MLO_3rd_project_nodeverse/blob/92a6458613b6857b0256d4c2262da85055423233/server/telemetry/mongo.py) · [문제 해결 기록](../../troubleshooting/nodeverse/2026-11-25-empty-solve-time.md)

### 03 &nbsp; 회원·게스트와 비밀값의 경계

가입 계정에 연결되지 않은 플레이는 게스트로 판별해 학습 지표에서 나눠 볼 수 있게 했습니다. 서버 간 API 키는 환경 변수에만 두고, 공개 페이지의 외부 AI 호출은 비밀키 노출을 막기 위해 껐습니다.

[회원 API](https://github.com/ericsw2727/MLO_3rd_project_nodeverse/blob/92a6458613b6857b0256d4c2262da85055423233/server/telemetry/game_auth_api.py) · [서버 설명서](https://github.com/ericsw2727/MLO_3rd_project_nodeverse/blob/92a6458613b6857b0256d4c2262da85055423233/server/README.md)

<br />

## Kafka · Spark 파이프라인

게임 이벤트는 **수집 API → Kafka → Spark Structured Streaming → Delta Lake → MongoDB** 를 거쳐 관리자 화면에 도착합니다. 파이프라인 파트와 함께 이 흐름을 설계하고, 서버가 결과를 받아 쓰는 끝단을 맡았습니다.

| 단계 | 구성 | 내가 함께 한 일 |
|---|---|---|
| 수집 | FastAPI 수집기 → Kafka 브로커 3대, 토픽 5개(복제 3 · 최소 ISR 2 · 보관 7일), `acks=all` 확인 후 202 | 게임·파이프라인·서버가 공유하는 이벤트 규약 정리, 서버 쪽 JSON Schema 작성 |
| 처리 | Spark Structured Streaming: Bronze(원본) → Silver(검증·중복 제거·insert-only MERGE) → Gold(1분·5분 집계) | 대시보드 지표에 필요한 집계 단위·필드 협의 |
| 게시 | Gold → MongoDB `rt_*`, Silver → outbox → 원격 MySQL·MongoDB 적재 | 적재 대상을 DB 서버(.167) 한곳으로 모으는 구조 결정, 서버가 읽는 형태(세션·실행·시도·이벤트) 맞춤 |
| 조회 | 관리자 화면 | `rt_*`로 실시간 현황, `pipeline_learning_events`로 회원별 기록 집계, 조회 인덱스 |
| 관측 | 관측소(:8011)의 처리 지연·중단 경고 | 경고를 관리자 화면에 중계하는 알림 탭, 후속 조치 요청서 작성 |

<p align="center"><img src="https://raw.githubusercontent.com/ericsw2727/MLO_3rd_project_nodeverse/92a6458613b6857b0256d4c2262da85055423233/docs/readme/architecture-overview.png" width="760" alt="수집·스트리밍·적재 3단 아키텍처" /></p>

<sub>Spark·Kafka 코드 구현과 처리량·복구 실측(초당 200건, 평시 10~18초 반영)은 파이프라인 파트가 주도했습니다. 자세히: [파이프라인 설명서](https://github.com/ericsw2727/MLO_3rd_project_nodeverse/blob/92a6458613b6857b0256d4c2262da85055423233/pipeline/README.md) · [이벤트 규약](https://github.com/ericsw2727/MLO_3rd_project_nodeverse/blob/92a6458613b6857b0256d4c2262da85055423233/contracts/README.md)</sub>

<br />

## 만든 화면

| 전체 현황 | 실시간 현황 |
|:---:|:---:|
| <img src="https://raw.githubusercontent.com/ericsw2727/MLO_3rd_project_nodeverse/92a6458613b6857b0256d4c2262da85055423233/docs/readme/dashboard-overview.jpg" width="400" alt="관리자 전체 현황" /> | <img src="https://raw.githubusercontent.com/ericsw2727/MLO_3rd_project_nodeverse/92a6458613b6857b0256d4c2262da85055423233/docs/readme/dashboard-live.jpg" width="400" alt="실시간 현황" /> |
| **행동 로그** | **DB 구성** |
| <img src="https://raw.githubusercontent.com/ericsw2727/MLO_3rd_project_nodeverse/92a6458613b6857b0256d4c2262da85055423233/docs/readme/dashboard-events.jpg" width="400" alt="행동 로그 탐색" /> | <img src="https://raw.githubusercontent.com/ericsw2727/MLO_3rd_project_nodeverse/92a6458613b6857b0256d4c2262da85055423233/docs/readme/server-db-structure.png" width="400" alt="MySQL·MongoDB 구성" /> |

<sub>대시보드 화면은 로컬에서 합성 데모 데이터로 띄운 모습입니다. DB 구성 그림은 2026-11-09 초기 설계안입니다.</sub>

<br />

## 서버가 맡은 흐름

```mermaid
flowchart LR
    G["게임 · Godot"] -->|학습 이벤트| P["Kafka → Spark → Delta Lake"]
    P -->|적재| DB[("MySQL · MongoDB")]
    G <-->|회원·세이브·업데이트 확인| D["Django 서버"]
    D <-->|회원 저장·기록 조회| DB
    D --> A["관리자 대시보드"]
```

게임은 DB에 직접 쓰지 않습니다. 학습 로그는 파이프라인으로만 들어오고, Django는 회원·세이브·업데이트 요청만 직접 받습니다. 실시간 화면은 파이프라인이 집계를 마친 MongoDB `rt_*` 컬렉션만 읽습니다.

<br />

## 이 프로젝트에서 배운 것

여러 파트가 같은 데이터를 다루면 **누가 어디에 쓰고 누가 어디서 읽는지**를 먼저 정해야 합니다. 같은 기록이 두 경로로 들어오면 값과 계산 규칙을 한쪽에 맞추지 않는 한 화면 숫자가 어긋난다는 것을 직접 겪었습니다.

다음 단계는 서버 CI를 실제 테스트로 확장하고, 예전 스키마를 `contracts/` 단일 기준으로 정리하는 것입니다.

<details>
<summary><strong>검증 범위와 현재 제약</strong></summary>

- 저장소에는 서버 테스트([tests.py](https://github.com/ericsw2727/MLO_3rd_project_nodeverse/blob/92a6458613b6857b0256d4c2262da85055423233/server/telemetry/tests.py), [test_server_part.py](https://github.com/ericsw2727/MLO_3rd_project_nodeverse/blob/92a6458613b6857b0256d4c2262da85055423233/server/telemetry/test_server_part.py))가 있습니다. 이번 문서 정리는 커밋 기록과 코드 기준이며, 테스트를 새로 실행하지 않았습니다.
- 파이프라인 처리량(초당 200건)·장애 복구 수치는 파이프라인 파트의 결과이며 개인 성과로 표시하지 않습니다.
- 대시보드 캡처에는 팀원이 이후 보완한 학습 지표(오답률·재시작·다시 하기)도 함께 보입니다.
- 로컬·LAN 실행 기준이며, HTTPS와 외부 배포는 다루지 않았습니다.

</details>

## 이 프로젝트의 기록

| 작업 기록 | 문제 해결 | 학습 노트 |
|---|---|---|
| [서버 파트 1차 구현](../../devlogs/nodeverse/2026-11-20-server-part.md) | [실제 플레이가 집계되지 않음](../../troubleshooting/nodeverse/2026-11-20-real-play-not-counted.md) | [MongoDB · 복합 인덱스](../../learning/nodeverse/mongodb-indexes.md) |
| [팀 모노레포 이전과 운영 기능 보강](../../devlogs/nodeverse/2026-11-23-monorepo.md) | [로그인 두 번 누르면 CSRF 403](../../troubleshooting/nodeverse/2026-11-20-csrf-double-submit.md) | [Kafka · acks, 복제, 보관](../../learning/nodeverse/kafka-acks-isr-retention.md) |
| [관리자 대시보드 디자인 개편](../../devlogs/nodeverse/2026-11-24-dashboard-ui.md) | [평균 풀이 시간 미수집](../../troubleshooting/nodeverse/2026-11-25-empty-solve-time.md) | [Spark · Bronze·Silver·Gold](../../learning/nodeverse/spark-bronze-silver-gold.md) |
| [포트폴리오 정리](../../devlogs/nodeverse/2026-12-02-portfolio.md) | | |

**바탕이 된 교육과정 학습** &nbsp; [Spark · 중복 제거와 격리](../../learning/foundations/spark-schema-dedup-quarantine.md) &nbsp;·&nbsp; [Spark · 이벤트 시간 창](../../learning/foundations/spark-event-time-window.md) &nbsp;·&nbsp; [Kafka · 키와 파티션](../../learning/foundations/kafka-key-partitioner.md) &nbsp;·&nbsp; [MongoDB · 임베드 문서와 $unwind](../../learning/foundations/mongodb-embed-unwind.md)

<br />

---

[상세 기록](case-study.md) &nbsp; · &nbsp; [← 이전 프로젝트: KREAM](../kream/README.md)
