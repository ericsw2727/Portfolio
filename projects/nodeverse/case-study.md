[← Portfolio](../../README.md) &nbsp; / &nbsp; [Project 03](README.md) &nbsp; / &nbsp; 상세 기록

<p>
  <img src="../../assets/readme/strips/case-study-nodeverse.svg" width="100%" alt="Case study · Project 03" />
</p>

# 3차 프로젝트 | NODEVERSE · Learning Observatory

**게임 플레이 기록을 실시간 파이프라인으로 모으고, 관리자 화면에서 학습 진단으로 보여 주는 교육용 게임 플랫폼**

[프로젝트 저장소](https://github.com/ericsw2727/MLO_3rd_project_nodeverse) · [서버 설명서](https://github.com/ericsw2727/MLO_3rd_project_nodeverse/blob/92a6458613b6857b0256d4c2262da85055423233/server/README.md) · [팀 README](https://github.com/ericsw2727/MLO_3rd_project_nodeverse/blob/92a6458613b6857b0256d4c2262da85055423233/README.md#프로젝트-전체-팀)

![NODEVERSE 아키텍처: 수집부터 관리자 화면까지](https://raw.githubusercontent.com/ericsw2727/MLO_3rd_project_nodeverse/92a6458613b6857b0256d4c2262da85055423233/docs/readme/architecture-overview.png)

## 프로젝트 개요

| 항목 | 내용 |
|---|---|
| 주제 | 게임으로 배우는 자료구조·알고리즘·SQL과 플레이 데이터 기반 학습 진단 |
| 형태 | 4인 팀 프로젝트 · 게임 / 파이프라인 / 서버 3파트 모노레포 |
| 나의 역할 | 팀장 · 서버 파트(Django 관리자 대시보드, 게임 회원·업데이트 API, DB 연동) · Kafka·Spark 파이프라인 공동 설계·연동 |
| 기간 | 2026-11-09 ~ 2026-12-01 (서버 커밋 11-09 ~ 11-26) |
| 주요 기술 | Python · Django 5.2, MySQL, MongoDB(PyMongo), Django Templates · CSS · JavaScript |
| 파이프라인 | Apache Kafka 3.9, Spark Structured Streaming 3.5, Delta Lake 3.2, FastAPI 수집기 |
| 게임 | Godot 4.7 |

## 담당 역할

| 영역 | 한 일 |
|---|---|
| 관리자 대시보드 `/staff/` | 전체 현황 · 게임 분석 · 플레이어 · 행동 로그 · 실시간 현황(3초 갱신) · 파이프라인 알림 · 게임 다운로드 · 릴리스 관리 |
| 게임 회원 API | 회원가입 · 로그인 · 아이디 찾기 · 비밀번호 재설정 · 클라우드 세이브, 로그인 시도 기록과 시도 횟수 제한 |
| 업데이트 배포 | 릴리스·리소스 팩 등록과 활성화, 업데이트 매니페스트(60초 캐시·ETag), 공개 다운로드 페이지 |
| 데이터 연동 | MySQL(회원·관리자)과 MongoDB(플레이 기록) 분리, 파이프라인 이벤트와 회원 연결, 조회 인덱스 |
| 보안·운영 | 관리자 초대 코드 가입, 세션 인증·CSRF, API 키 환경 변수 보관, 404·403·400·500 오류 페이지 |
| Kafka·Spark 파이프라인 | 이벤트 규약과 서버 쪽 JSON Schema, 적재 대상(DB 서버) 구조 결정, Spark 결과(`rt_*`·학습 이벤트) 조회 연동, 관측소 경고 중계 |
| 팀 조율 | 파트 간 데이터 책임 결정, 연동 규약, 인수인계 PDF, 결과 보고서, 파이프라인 요청서 |

## 기술 선택

| 선택 | 이유 |
|---|---|
| 회원은 MySQL, 플레이 기록은 MongoDB | 회원·관리자는 관계와 제약이 중요하고, 플레이 이벤트는 게임마다 필드가 달라 문서형 저장이 맞음 |
| 게임은 DB에 직접 쓰지 않음 | 로그는 수집 API → 파이프라인으로 일원화하고, 서버는 회원·세이브·업데이트만 직접 받음 |
| 실시간 화면은 `rt_*`만 읽음 | 집계는 파이프라인(Spark)이 맡고, 서버가 같은 계산을 반복하지 않음. Delta는 직접 읽지 않음 |
| 매니페스트 캐시·ETag | 게임이 시작할 때마다 확인하는 요청이라 변경이 없으면 본문을 다시 보내지 않음 |

## 구현 및 데이터 흐름

```mermaid
flowchart TD
    G["게임 클라이언트"] -->|"POST /v2/events"| C["수집 API · Kafka"]
    C --> S["Spark · Delta Bronze/Silver/Gold"]
    S --> M[("MongoDB rt_* · 학습 이벤트")]
    S --> Y[("MySQL game_members")]
    G -->|"/api/game/auth/*"| D["Django"]
    G -->|"/api/game/manifest"| D
    D --> Y
    M --> D
    Y --> D
    O["관측소 :8011"] -->|"경고"| D
    D --> A["/staff/ 관리자 화면"]
```

| 경로 | 기능 |
|---|---|
| `/staff/live/` | 실시간 학습 현황(3초 갱신)과 업데이트 진행 |
| `/staff/pipeline-alerts/` | 관측소 경고 중계(10초 캐시), 미확인 배지·소리·브라우저 알림 |
| `/staff/members/` | 게임 회원 가입·로그인 기록, 회원별 미니게임 진행도와 최근 플레이 |
| `/staff/releases/` | 게임 릴리스·리소스 팩 등록과 활성화 |
| `POST /api/game/auth/*` | 회원가입·로그인·계정 찾기·비밀번호 재설정·클라우드 세이브 |
| `GET /api/game/manifest` | 게임 업데이트 매니페스트 |

## Kafka · Spark 파이프라인

| 단계 | 구성 | 설계 의도 |
|---|---|---|
| 수집기 | `POST /v2/events` → 키·스키마 검사 → Kafka `acks=all` 확인 후 202 | 잘못된 입력은 422 + DLQ, Kafka 장애는 503으로 게임이 다시 보냄 |
| Kafka | 브로커 3대, 토픽 5개, 복제 3 · 최소 ISR 2, 보관 7일 | 브로커 1대가 멈춰도 수집 유지, Spark가 멈춰도 7일 안에 이어서 처리 |
| Bronze | 5초 트리거, 원문 그대로 append | 원본 보존과 재처리 기준 |
| Silver | `event_id` 중복 제거(7일 상태), insert-only MERGE, 같은 ID 다른 내용은 격리 | 재전송이 여러 번 와도 결과는 한 번만 반영 |
| Gold | 1분·5분 창 집계 → MongoDB `rt_*` | 서버는 집계 결과만 읽어 실시간 화면을 3초마다 갱신 |
| 원격 적재 | Silver → outbox → DB 서버 MySQL·MongoDB | 서버가 읽는 세션·실행·시도·이벤트 형태로 저장 |

서버 쪽에서는 이 결과를 받아 쓰는 끝단을 맡았습니다. 이벤트 규약(서버 JSON Schema)을 정리하고, 적재 대상을 DB 서버 한곳으로 모으는 구조를 정했으며, `rt_*`·`pipeline_learning_events` 조회와 관측소 경고 중계를 구현했습니다. Spark·Kafka 코드 구현과 성능 실측은 파이프라인 파트가 주도했습니다.

![아키텍처 상세](https://raw.githubusercontent.com/ericsw2727/MLO_3rd_project_nodeverse/92a6458613b6857b0256d4c2262da85055423233/docs/architecture/pipeline-architecture-2026-11-25.png)

## 중점적으로 다룬 문제

| 문제 | 처리 방식 | 기록 |
|---|---|---|
| 실제 플레이가 대시보드에 안 나옴 | 파이프라인 이벤트의 기기 ID를 로그인 기록으로 회원과 연결 | [문제 해결](../../troubleshooting/nodeverse/2026-11-20-real-play-not-counted.md) |
| 같은 실행이 두 번 집계됨 | 파이프라인이 이미 옮긴 실행 ID는 건너뜀, 테스트 추가 | [문제 해결](../../troubleshooting/nodeverse/2026-11-20-real-play-not-counted.md#2차-문제-이중-집계) |
| 평균 풀이 시간이 "미수집" | 값이 없는 완료 기록은 종료 − 시작으로 보완 | [문제 해결](../../troubleshooting/nodeverse/2026-11-25-empty-solve-time.md) |
| 회원 상세·행동 로그 조회가 느림 | 자주 찾는 칸(플레이어·시각·게임·실행 ID)에 인덱스, 점검 명령이 자동 생성 | [커밋](https://github.com/ericsw2727/MLO_3rd_project_nodeverse/commit/22b50e0725500833a9e8691199f53c09ba13d035) |
| 체험 플레이가 학습 지표에 섞임 | 계정에 연결되지 않은 기록을 게스트로 판별, 회원/게스트 필터 | [서버 설명서](https://github.com/ericsw2727/MLO_3rd_project_nodeverse/blob/92a6458613b6857b0256d4c2262da85055423233/server/README.md) |
| DB 장애 중 오류 화면도 깨짐 | 500 화면을 다른 파일·컨텍스트 없이 단독 페이지로 구성, `/api/`는 JSON 응답 | [오류 템플릿](https://github.com/ericsw2727/MLO_3rd_project_nodeverse/tree/92a6458613b6857b0256d4c2262da85055423233/server/templates/errors) |

## 사용 기술과 산출물

| 기술 | 활용 |
|---|---|
| Django | 관리자 화면, 게임 API, 인증·CSRF, 관리 명령(목업 데이터·인덱스 점검) |
| MySQL | 관리자 계정, 게임 회원·로그인 기록, 릴리스 정보 |
| MongoDB·PyMongo | 세션·문제 실행·시도·행동 이벤트, 파이프라인 `rt_*` 조회 |
| JavaScript·CSS | 실시간 갱신, 그래프 확대·툴팁, 알림 배지, 라이트/다크 테마 |
| Kafka·Spark·Delta Lake | 이벤트 수집·스트리밍 처리 구조 공동 설계, Gold `rt_*`·Silver 적재 결과 연동 |

| 산출물 | 근거 |
|---|---|
| 서버 코드 | [server/](https://github.com/ericsw2727/MLO_3rd_project_nodeverse/tree/92a6458613b6857b0256d4c2262da85055423233/server) |
| 서버 연동 안내 | [server-integration.md](https://github.com/ericsw2727/MLO_3rd_project_nodeverse/blob/92a6458613b6857b0256d4c2262da85055423233/server/docs/server-integration.md) |
| 게임 로그인·MongoDB 연동 규약 | [game-login-integration.md](https://github.com/ericsw2727/MLO_3rd_project_nodeverse/blob/92a6458613b6857b0256d4c2262da85055423233/server/docs/game-login-integration.md) · [mongodb-integration.md](https://github.com/ericsw2727/MLO_3rd_project_nodeverse/blob/92a6458613b6857b0256d4c2262da85055423233/server/docs/mongodb-integration.md) |
| 파이프라인 요청서 | [server-to-pipeline 요청서](https://github.com/ericsw2727/MLO_3rd_project_nodeverse/blob/92a6458613b6857b0256d4c2262da85055423233/docs/requests/2026-11-23_server-to-pipeline_observatory-alerts.md) |

## 팀 결과 (참고)

아래는 파이프라인 파트의 로컬 실측 결과이며, 개인 성과로 표시하지 않습니다.

| 미니게임 | 실시간 처리 | 대시보드 반영 | 원격 적재 |
|---:|---:|---:|---:|
| 24종 | 초당 200건 | 평시 10~18초 | 초당 57.0건 → 193.6건 |

## 회고와 개선 방향

서버는 마지막 단계라 앞 파트의 형식이 바뀌면 화면 숫자가 바로 흔들렸습니다. 같은 기록이 예전 컬렉션과 파이프라인 컬렉션 두 경로로 들어오면서 이중 집계와 빈 풀이 시간이 생겼고, **두 경로의 계산 규칙을 하나로 맞추고 테스트로 고정하는 것**이 가장 중요했습니다.

팀장으로서는 "게임은 DB에 직접 쓰지 않는다", "실시간 화면은 집계 결과만 읽는다"처럼 데이터 책임을 먼저 정해 둔 덕분에 세 파트가 따로 작업해도 연결이 가능했습니다.

다음 과제는 서버 CI를 실제 테스트로 확장하고, 예전 스키마를 `contracts/` 단일 기준으로 정리하며, HTTPS와 외부 배포를 준비하는 것입니다.

---

문서 기준: [소스 스냅샷 92a6458](https://github.com/ericsw2727/MLO_3rd_project_nodeverse/commit/92a6458613b6857b0256d4c2262da85055423233) · 정리일: 2026-12-02

---

[← 프로젝트 소개](README.md) &nbsp; · &nbsp; [프로젝트 목록](../README.md) &nbsp; · &nbsp; [포트폴리오](../../README.md)
