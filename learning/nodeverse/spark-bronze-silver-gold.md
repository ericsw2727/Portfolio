[← Portfolio](../../README.md) &nbsp; / &nbsp; [학습 노트](../README.md) &nbsp; / &nbsp; 03 NODEVERSE

<p>
  <img src="../../assets/readme/strips/learning-nodeverse.svg" width="100%" alt="Learning note · 03 NODEVERSE" />
</p>

# Spark Structured Streaming과 Bronze·Silver·Gold

- 날짜: 2026-11-21
- 환경·버전: Spark 3.5 Structured Streaming, Delta Lake 3.2
- 참고 자료: Spark Structured Streaming Programming Guide, NODEVERSE `pipeline/README.md`

## 학습 질문

Kafka에 쌓인 이벤트를 어떻게 나눠 처리해야 원본도 지키고, 중복 없이, 화면용 집계까지 만들 수 있을까?

## 핵심 개념

| 층 | 하는 일 | NODEVERSE 설정 |
|---|---|---|
| Bronze | 받은 그대로 저장 (재처리 기준) | 5초 트리거, append, 배치당 최대 10,000건 |
| Silver | 검증·중복 제거 | `event_id` 7일 상태 보관, insert-only MERGE, 같은 ID 다른 내용은 격리 |
| Gold | 화면용 집계 | 1분·5분 창 집계 → MongoDB `rt_*` |

- **체크포인트**: 쿼리마다 어디까지 읽었는지 저장해서, 멈췄다 다시 켜도 그 위치부터 이어 갑니다.
- **insert-only MERGE**: 같은 ID가 다시 와도 이미 있으면 넣지 않아, 재실행해도 행이 늘지 않습니다.
- **워터마크**: 늦게 도착한 이벤트를 얼마나 기다릴지 정하는 기준입니다. 2분 안의 지연은 집계에 반영합니다.

## 프로젝트에서 본 수치

자동 압축을 끄고 MERGE 범위를 좁힌 뒤 Silver MERGE 단계 중앙값이 5.35초 → 1.55초로 줄었습니다(파이프라인 파트 로컬 실측).

## 헷갈렸던 부분

- 실시간 화면은 **도착 시각**, 분석 화면은 **플레이 시각** 기준이라 같은 이벤트가 다른 칸에 들어갈 수 있습니다.
- 서버는 Delta를 직접 읽지 않고 Gold 결과(`rt_*`)만 읽었습니다. 서버가 같은 집계를 다시 계산하지 않게 하려는 결정입니다.

파이프라인 구현은 파이프라인 파트가 주도했고, 이 노트는 서버와 연결하면서 정리한 내용입니다. Spark를 단독으로 다시 실행해 보지는 않았습니다.

## 프로젝트 적용

[파이프라인 설명서](https://github.com/ericsw2727/MLO_3rd_project_nodeverse/blob/92a6458613b6857b0256d4c2262da85055423233/pipeline/README.md) · [NODEVERSE 상세 기록](../../projects/nodeverse/case-study.md#kafka--spark-파이프라인)

## 확인할 내용

- [ ] 작은 예제로 워터마크 지연 시간을 바꿔 가며 늦은 이벤트 처리 비교
- [ ] Delta `OPTIMIZE`·`VACUUM` 실습

---

[← 학습 노트 목록](../README.md) &nbsp; · &nbsp; [03 NODEVERSE 프로젝트](../../projects/nodeverse/README.md) &nbsp; · &nbsp; [포트폴리오](../../README.md)
