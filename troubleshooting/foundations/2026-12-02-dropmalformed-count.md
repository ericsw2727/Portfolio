[← Portfolio](../../README.md) &nbsp; / &nbsp; [문제 해결](../README.md) &nbsp; / &nbsp; 00 교육과정

<p>
  <img src="../../assets/readme/strips/troubleshooting-foundations.svg" width="100%" alt="Troubleshooting · 00 교육과정" />
</p>

# 깨진 줄을 버리라고 했는데 count()가 줄지 않음

- 발생일: 2026-12-02 (교육과정 Spark 실습 복습 중 확인)
- 프로젝트: 교육과정 기초 · [Spark 학습 노트](../../learning/foundations/spark-schema-dedup-quarantine.md)
- 환경·버전: PySpark 4.1.3, local[2]
- 상태: 원인 확인

## 증상

시각이 깨진 줄이 5개 있는 로그를 `mode=DROPMALFORMED`(깨진 줄은 버림)로 읽었는데, `count()`는 원본과 같은 2,008을 돌려줬습니다. 같은 DataFrame을 `collect()`로 꺼내면 2,003줄이었습니다.

## 재현 조건

```python
SCHEMA = ("event_id STRING, card_id STRING, trip_id STRING, tag_type STRING, "
          "station_id STRING, tag_time TIMESTAMP, fare INT, recv_time TIMESTAMP")
d = (spark.read.schema(SCHEMA)
     .option("mode", "DROPMALFORMED")
     .json("data/tags_day.jsonl"))

d.count()                      # 2008
len(d.collect())               # 2003
d.select("tag_time").count()   # 2008
```

## 원인 확인

| 가설 | 확인 방법 | 확인 결과 |
|---|---|---|
| 깨진 줄이 실제로 없음 | `TIMESTAMP` 스키마로 읽고 `tag_time IS NULL` 세기 | 5줄 있음 (`07:67:00` 등) |
| `collect()`와 `count()`가 다른 방식으로 읽음 | 같은 DataFrame에 두 동작을 나란히 실행 | `collect()`만 5줄이 빠짐 |
| 칸을 골라도 파싱하지 않음 | `select("tag_time").count()` | 여전히 2,008 |

`count()`는 줄 수만 필요하므로, 이번 실행에서는 각 줄의 칸을 시각으로 바꾸는 단계까지 가지 않은 것으로 보입니다. 칸을 실제로 바꿔야 하는 `collect()`에서만 깨진 줄이 발견되어 빠졌습니다. Spark 내부 최적화 동작은 공식 문서로 따로 확인하지 않았으므로, 결과로 확인된 범위까지만 적습니다.

## 해결

건수 대사에 `DROPMALFORMED` + `count()`를 쓰지 않기로 했습니다.

- 깨진 줄은 버리지 않고 `_corrupt_record` 칸이나 `tag_time IS NULL` 조건으로 **격리 바구니로 나눈 뒤** 셉니다.
- 꼭 버려야 한다면 칸을 실제로 쓰는 조건(`filter(F.col("tag_time").isNotNull())`)으로 거른 결과를 셉니다.

## 재검증

같은 데이터에서 `tag_time` 기준으로 나누면 `null` 5줄 + 정상 2,003줄 = 2,008줄로 맞았고, 이 값은 `collect()` 결과(2,003)와 같았습니다.

## 배운 점

같은 DataFrame이라도 **어떤 동작으로 확인하느냐**에 따라 숫자가 달라질 수 있습니다. 검증용 숫자는 실제로 값을 읽는 조건으로 세고, 두 가지 방법으로 교차 확인합니다.

---

[← 문제 해결 목록](../README.md) &nbsp; · &nbsp; [포트폴리오](../../README.md)
