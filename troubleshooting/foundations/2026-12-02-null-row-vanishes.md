[← Portfolio](../../README.md) &nbsp; / &nbsp; [문제 해결](../README.md) &nbsp; / &nbsp; 00 교육과정

<p>
  <img src="../../assets/readme/strips/troubleshooting-foundations.svg" width="100%" alt="Troubleshooting · 00 교육과정" />
</p>

# 정상에도 격리에도 없는 줄이 생김 (NULL 함정)

- 발생일: 2026-12-02 (교육과정 Spark·SQL 실습 복습 중 확인)
- 프로젝트: 교육과정 기초 · [Spark 학습 노트](../../learning/foundations/spark-schema-dedup-quarantine.md) · [SQL 학습 노트](../../learning/foundations/sql-join-count-inflation.md)
- 환경·버전: PySpark 4.1.3, SQLite 3.50.4
- 상태: 해결

## 증상

"등록된 역이 아니면 격리, 나머지는 정상"으로 나눴는데, 역 코드가 비어 있는 줄은 **두 바구니 어디에도 들어가지 않았습니다.** `원본 = 격리 + 정상` 대사가 깨지는 원인이 됩니다.

## 재현 조건

```python
valid = ["S01", "S02", "S03", "S04", "S05", "S06", "S07", "S08"]
fake = spark.createDataFrame([("X1", None)], "event_id STRING, station_id STRING")

rule = ~F.col("station_id").isin(valid)    # isNull() 없음
fake.filter(rule).count()     # 격리 0
fake.filter(~rule).count()    # 정상 0
```

## 원인 확인

| 가설 | 확인 방법 | 확인 결과 |
|---|---|---|
| 조건식이 거꾸로 됨 | 정상 역(S01) 줄로 같은 규칙 실행 | 정상으로 분류됨 |
| NULL 비교 결과가 참·거짓이 아님 | `station_id = NULL` 줄로 두 조건 모두 실행 | 둘 다 0건 |

`NULL IN (...)`의 결과는 참도 거짓도 아닌 NULL(UNKNOWN)이고, 그 부정도 NULL입니다. `filter`는 참인 줄만 남기므로 이 줄은 양쪽에서 모두 빠집니다.

SQL에서도 같은 원리가 드러났습니다. 주문이 없는 회원을 찾는 질문에 `NOT IN`과 `NOT EXISTS`의 답이 달랐습니다.

| 쿼리 | 결과 |
|---|---:|
| `member_id NOT IN (SELECT member_id FROM orders)` | 0 |
| `NOT EXISTS (SELECT 1 FROM orders o WHERE o.member_id = m.member_id)` | 15 |

비회원 주문 96건의 `member_id`가 NULL이라 `NOT IN` 목록에 NULL이 섞였기 때문입니다.

## 해결

- Spark 격리 조건에 NULL을 먼저 명시했습니다: `F.col("station_id").isNull() | ~F.col("station_id").isin(valid)`
- 정상은 따로 조건을 쓰지 않고 **격리 조건의 반대**(`~is_bad`)로만 고릅니다. 격리 조건이 NULL을 먼저 참으로 만들기 때문에, 그 반대도 참·거짓이 분명해집니다.
- SQL에서는 NULL이 들어올 수 있는 칸에 `NOT IN` 대신 `NOT EXISTS`를 씁니다.

## 재검증

- 가짜 줄: 수정한 규칙에서 격리 1, 정상 0
- 실습 로그 전체: 2,008 = 중복 20 + 격리 10 + 정상 1,978로 대사 일치
- SQL: `NOT IN`에 `WHERE member_id IS NOT NULL`을 넣으면 15로 `NOT EXISTS`와 같아짐

## 배운 점

나누는 규칙은 **"참이면 A, 아니면 B"가 아니라 "참이면 A, 거짓이면 B, 모르면?"**까지 정해야 합니다. 그리고 그 결과를 합계 대사로 확인해야 빠진 줄을 발견할 수 있습니다.

---

[← 문제 해결 목록](../README.md) &nbsp; · &nbsp; [포트폴리오](../../README.md)
