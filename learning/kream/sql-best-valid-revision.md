[← Portfolio](../../README.md) &nbsp; / &nbsp; [학습 노트](../README.md) &nbsp; / &nbsp; 02 KREAM

<p>
  <img src="../../assets/readme/strips/learning-kream.svg" width="100%" alt="Learning note · 02 KREAM" />
</p>

# 최고 유효 개정 고르기: MAX 대신 ROW_NUMBER

- 날짜: 2026-10-15
- 환경·버전: SQLite 3.50 (2026-12-02 재실행, 프로젝트 원본은 MySQL)
- 참고 자료: KREAM 정제 정책

## 학습 질문

같은 ID에 여러 개정이 있을 때, 오류와 충돌을 빼고 남은 것 중 가장 최신 행을 어떻게 고를까?

## 핵심 개념

- `MAX(revision)`은 **번호만** 돌려줘서, 그 행이 유효한지는 따지지 못합니다.
- 먼저 오류·충돌 행을 걸러낸 뒤 `ROW_NUMBER() OVER (PARTITION BY id ORDER BY revision DESC)`로 1번을 고르면 "유효한 것 중 최신"이 됩니다.
- 같은 개정에 내용이 다른 행이 있으면 `GROUP BY id, revision HAVING COUNT(DISTINCT result) > 1`로 찾습니다.

## 직접 실행한 예제

| inspection_id | revision | result | error_flag |
|---|---:|---|---:|
| A | 1 | PASS | 0 |
| A | 2 | FAKE | 0 |
| A | 3 | ?? | 1 |
| B | 1 | PASS | 0 |
| C | 1 | PASS | 0 |
| C | 2 | PASS | 0 |
| C | 2 | FAKE | 0 |

```sql
WITH conflict AS (
  SELECT inspection_id, revision FROM inspection
  GROUP BY inspection_id, revision HAVING COUNT(DISTINCT result) > 1),
valid AS (
  SELECT i.* FROM inspection i
  LEFT JOIN conflict c USING (inspection_id, revision)
  WHERE i.error_flag = 0 AND c.inspection_id IS NULL),
ranked AS (
  SELECT *, ROW_NUMBER() OVER (PARTITION BY inspection_id ORDER BY revision DESC) AS rn
  FROM valid)
SELECT inspection_id, revision, result FROM ranked WHERE rn = 1;
```

| 방법 | A | B | C |
|---|---|---|---|
| `MAX(revision)` | 3 (오류 행) | 1 | 2 (충돌 행) |
| 최고 유효 개정 | **2 · FAKE** | 1 · PASS | **1 · PASS** |

## 헷갈렸던 부분

- 충돌한 개정 2는 둘 중 하나를 고르지 않고 **둘 다** 뺐습니다. 근거 없이 고르면 결과를 설명할 수 없습니다.
- 빠진 행은 버리는 것이 아니라 격리·보관 테이블로 보내야 원본 행 수와 대사할 수 있습니다.

## 프로젝트 적용

[KREAM 정제·검증](../../projects/kream/data-quality.md) · [문제 해결 기록](../../troubleshooting/kream/2026-10-15-latest-revision.md)

## 확인할 내용

- [ ] MySQL 8 실행 계획(`EXPLAIN`)으로 윈도 함수와 서브쿼리 방식의 비용 비교

---

[← 학습 노트 목록](../README.md) &nbsp; · &nbsp; [02 KREAM 프로젝트](../../projects/kream/README.md) &nbsp; · &nbsp; [포트폴리오](../../README.md)
