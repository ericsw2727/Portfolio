[← Portfolio](../../README.md) &nbsp; / &nbsp; [문제 해결](../README.md) &nbsp; / &nbsp; 03 NODEVERSE

<p>
  <img src="../../assets/readme/strips/troubleshooting-nodeverse.svg" width="100%" alt="Troubleshooting · 03 NODEVERSE" />
</p>

# 실제 게임 플레이가 관리자 화면에 집계되지 않음

- 발생일: 2026-11-20
- 프로젝트: [NODEVERSE](../../projects/nodeverse/README.md)
- 환경·버전: Django 5.2, MongoDB 7.0, 로컬·LAN 실행
- 상태: 해결
- 관련 수정 커밋: [285a5ab](https://github.com/ericsw2727/MLO_3rd_project_nodeverse/commit/285a5ab0458638413e3933fdf4d724b44fe761f1) · [09c86f7](https://github.com/ericsw2727/MLO_3rd_project_nodeverse/commit/09c86f790eb8f45af698c1686581e23aed8b9767)

## 증상

게임에서 회원으로 로그인해 미니게임을 플레이해도 관리자 화면의 행동 로그·전체 현황·게임 분석에 기록이 나타나지 않았습니다. 목업 데이터는 정상으로 보였습니다.

## 재현 조건

1. 게임에서 회원가입 후 로그인합니다.
2. 미니게임을 시작하고 몇 번 조작합니다.
3. `/staff/` 전체 현황과 행동 로그 탭을 조회합니다.

## 원인 확인

| 가설 | 확인 방법 | 확인 결과 |
|---|---|---|
| 이벤트가 서버까지 오지 않음 | MongoDB에서 컬렉션별 최근 문서 조회 | `pipeline_learning_events`에는 쌓이고 있음 |
| 화면이 다른 컬렉션을 읽음 | 화면별 조회 코드 확인 | 행동 로그·전체 현황은 예전 `gameplay_events`만 읽고 있음 |
| 회원과 기록이 연결되지 않음 | 이벤트의 `player_id` 값 확인 | 게임이 회원 ID가 아닌 **기기(설치) ID**를 보내고 있음 |

실제 플레이는 파이프라인 컬렉션에만 쌓이는데, 화면은 예전 컬렉션만 읽고 있었습니다. 또한 이벤트의 `player_id`가 기기 ID라 회원 정보와 바로 연결할 수 없었습니다.

## 해결

[`pipeline_events.py`](https://github.com/ericsw2727/MLO_3rd_project_nodeverse/blob/92a6458613b6857b0256d4c2262da85055423233/server/telemetry/pipeline_events.py) 모듈을 새로 만들었습니다.

- `game_login_history`에서 회원별 기기 ID를 모아 `player_id → 회원` 대응표를 만듦
- 행동 로그 탭은 `pipeline_learning_events`를 직접 읽고, 기간·회원·게임·행동·정렬 필터를 지원
- 전체 현황·게임 분석은 파이프라인 이벤트로 세션·실행·시도·이벤트를 만들어 기존 집계에 더함
- 알 수 없는 기기는 "미가입 기기"(이후 "게스트")로 표시

## 2차 문제: 이중 집계

연결 후 파이프라인이 예전 컬렉션에도 옮겨 둔 실행(같은 실행 ID)이 두 번 세어졌습니다. `problem_runs`에 이미 있는 실행 ID는 파이프라인 이벤트 쪽에서 제외하도록 고쳤습니다.

## 재검증

- 세 경로(회원 상세·행동 로그·전체 현황) 모두 실제 플레이를 읽는지 테스트로 확인
- 같은 실행이 `problem_runs`에 추가되면 전체 현황의 실행 수가 1 → 0으로 바뀌는(중복 제외) 테스트 추가

## 배운 점

같은 기록이 두 경로로 들어오면 **어느 쪽을 기준으로 셀지**를 먼저 정해야 합니다. 화면이 어떤 컬렉션을 읽는지와 식별자가 무엇인지를 파트 간 규약에 명시하는 것이 재발 방지에 가장 효과적이었습니다.

---

[← 문제 해결 목록](../README.md) &nbsp; · &nbsp; [03 NODEVERSE 프로젝트](../../projects/nodeverse/README.md) &nbsp; · &nbsp; [포트폴리오](../../README.md)
