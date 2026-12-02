[← Portfolio](../../README.md) &nbsp; / &nbsp; [학습 노트](../README.md) &nbsp; / &nbsp; 03 NODEVERSE

<p>
  <img src="../../assets/readme/strips/learning-nodeverse.svg" width="100%" alt="Learning note · 03 NODEVERSE" />
</p>

# MongoDB 복합 인덱스와 조회 패턴

- 날짜: 2026-11-23
- 환경·버전: MongoDB 7.0, PyMongo
- 참고 자료: MongoDB 공식 문서 "Compound Indexes", NODEVERSE `mongo.py`

## 학습 질문

이벤트가 쌓일수록 회원 상세·행동 로그 화면이 느려졌습니다. 어떤 인덱스를 걸어야 할까?

## 핵심 개념

- 인덱스는 **화면이 실제로 쓰는 조건과 정렬**에 맞춰 만듭니다.
- 복합 인덱스 `(player_id, occurred_at)`은 "이 플레이어의 기록을 최근순으로"라는 조회를 한 번에 처리합니다. 앞쪽 필드로 범위를 좁히고 뒤쪽 필드로 정렬합니다.
- 같은 인덱스로 `occurred_at`만 조건으로 쓰는 조회는 처리하지 못해서, 기간 조회용 인덱스가 따로 필요합니다.

## 프로젝트 코드 예시

```python
db.pipeline_learning_events.create_index([('player_id', 1), ('occurred_at', -1)])   # 회원 상세: 최근 플레이
db.pipeline_learning_events.create_index([('occurred_at', -1)])                     # 행동 로그: 기간 조회
db.pipeline_learning_events.create_index([('minigame_id', 1), ('occurred_at', -1)]) # 게임별 조회
db.pipeline_learning_events.create_index([('run_id', 1)])                           # 실행 단위 묶기
```

| 화면 | 조회 조건 | 쓰는 인덱스 |
|---|---|---|
| 회원 상세 최근 플레이 | player_id + 최근순 | (player_id, occurred_at) |
| 행동 로그 | 기간 + 최신순 | (occurred_at) |
| 게임 분석 | minigame_id + 기간 | (minigame_id, occurred_at) |

이번 정리에서 실행 계획(`explain`)을 다시 측정하지는 않았습니다.

## 헷갈렸던 부분

- `create_index`는 이미 같은 인덱스가 있으면 다시 만들지 않습니다. 그래서 서버 점검 명령에 넣어 매번 실행해도 안전합니다.
- 게임이 보내는 `player_id`가 회원 ID가 아니라 기기 ID여서, 인덱스와 별개로 회원과 기기 ID를 연결하는 단계가 필요했습니다.

## 프로젝트 적용

[mongo.py](https://github.com/ericsw2727/MLO_3rd_project_nodeverse/blob/92a6458613b6857b0256d4c2262da85055423233/server/telemetry/mongo.py) · [실제 플레이 미집계 문제](../../troubleshooting/nodeverse/2026-11-20-real-play-not-counted.md)

## 확인할 내용

- [ ] `explain("executionStats")`로 인덱스 전후 읽은 문서 수 비교

---

[← 학습 노트 목록](../README.md) &nbsp; · &nbsp; [03 NODEVERSE 프로젝트](../../projects/nodeverse/README.md) &nbsp; · &nbsp; [포트폴리오](../../README.md)
