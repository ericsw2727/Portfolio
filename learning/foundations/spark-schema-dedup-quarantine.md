[← Portfolio](../../README.md) &nbsp; / &nbsp; [학습 노트](../README.md) &nbsp; / &nbsp; 00 교육과정

<p>
  <img src="../../assets/readme/strips/learning-foundations.svg" width="100%" alt="Learning note · 00 교육과정" />
</p>

# Spark: 스키마를 정하고, 중복을 걷고, 격리한다

- 날짜: 2026-10-21 ~ 2026-10-22 (교육과정 실습)
- 환경·버전: PySpark 4.1.3, local[2] (2026-12-02 재실행)
- 참고 자료: 교육과정 Spark 실습(교통카드 태그 로그 2,008줄, 역 마스터 8곳)

## 학습 질문

이벤트 로그에 깨진 시각, 두 번 들어온 이벤트, 등록되지 않은 역이 섞여 있을 때 무엇을 기준으로 정상과 격리를 나눌까?

## 핵심 개념

- **스키마는 짐작시키지 않고 정해 줍니다.** 자동 추론은 시각을 글자(`string`)로 읽습니다. `TIMESTAMP`로 정해 주면 시각으로 바꿀 수 없는 값은 `null`이 됩니다.
- **깨진 원문은 따로 받아 둡니다.** 스키마 끝에 `_corrupt_record STRING`을 붙이면 문제 된 줄의 원문이 그 칸에 남습니다.
- **중복 제거 키는 이벤트 ID**입니다. 카드 번호처럼 여러 이벤트가 공유하는 값으로 지우면 정상 이벤트가 사라집니다.
- **격리 조건은 한 변수로 만들고 정상은 그 반대**로 고릅니다. 그래야 두 바구니의 합이 항상 원본과 맞습니다.

## 직접 실행한 예제

**스키마**

| 읽는 방법 | 결과 |
|---|---|
| 자동 추론 | `tag_time`이 `string` |
| `tag_time TIMESTAMP` | 2,008줄 중 5줄이 `null` (`07:67:00`, `08:75:00`, `09:63:00` 같은 시각) |
| `_corrupt_record` 추가 | 그 5줄의 원문이 남음 |
| `FAILFAST` 모드 | 전체 수집에서 바로 실패 |
| 칸 이름을 `tagtime`으로 오타 | 오류 없이 **2,008줄 전부 `null`** |

**중복 제거와 격리**

```python
dedup = raw.dropDuplicates(["event_id"])
is_bad = (F.col("station_id").isNull()
          | ~F.col("station_id").isin(valid_ids)
          | F.col("tag_time").isNull())
quarantine = dedup.filter(is_bad)
clean = dedup.filter(~is_bad)
```

| 기준 | 남은 줄 |
|---|---:|
| 원본 | 2,008 |
| `event_id`로 중복 제거 | 1,988 |
| 행 전체로 중복 제거 | 1,988 (중복은 완전히 같은 줄이었음) |
| `card_id`로 중복 제거 (틀린 키) | **532** |

| 격리 사유 | 줄 |
|---|---:|
| 등록되지 않은 역(S99) | 6 |
| 깨진 시각 | 4 (깨진 5줄 중 1줄은 중복이라 먼저 빠짐) |

**2,008 = 중복 20 + 격리 10 + 정상 1,978**로 맞았습니다. 정상 이벤트로 승차·하차 짝을 맞추면 이동 992건 중 14건은 아직 하차가 없고, 승차가 격리되어 하차만 남은 이동이 8건 있었습니다.

## 헷갈렸던 부분

- 칸 이름 오타가 **오류를 내지 않는다**는 점이 가장 위험했습니다. 스키마를 정할 때는 칸마다 `null` 개수를 한 번에 세어 보는 확인 단계를 붙였습니다.
- 격리 조건에서 `isNull()`을 빼면 역 코드가 비어 있는 줄은 정상에도 격리에도 들어가지 않고 사라집니다 → [문제 해결 기록](../../troubleshooting/foundations/2026-12-02-null-row-vanishes.md)
- `DROPMALFORMED`로 읽어도 `count()`는 줄지 않았습니다 → [문제 해결 기록](../../troubleshooting/foundations/2026-12-02-dropmalformed-count.md)

## 프로젝트 적용

[NODEVERSE](../../projects/nodeverse/README.md#kafka--spark-파이프라인)의 Silver 단계가 같은 구조였습니다. `event_id`로 중복을 걸러 재전송이 여러 번 와도 한 번만 반영하고, 같은 ID에 내용이 다르면 격리했습니다. 파이프라인 구현은 파이프라인 파트가 주도했고, 저는 이 개념을 바탕으로 서버가 읽을 결과 형태를 맞췄습니다 → [Spark · Bronze·Silver·Gold](../nodeverse/spark-bronze-silver-gold.md)

## 확인할 내용

- [ ] 격리 행을 사유 칸과 함께 Parquet로 따로 저장하고 다시 읽어 건수 대사
- [ ] 스트리밍에서 `dropDuplicates`가 상태를 얼마나 오래 들고 있는지(워터마크와의 관계) 확인

---

[← 학습 노트 목록](../README.md) &nbsp; · &nbsp; [포트폴리오](../../README.md)
