[← Portfolio](../../README.md) &nbsp; / &nbsp; [학습 노트](../README.md) &nbsp; / &nbsp; 00 교육과정

<p>
  <img src="../../assets/readme/strips/learning-foundations.svg" width="100%" alt="Learning note · 00 교육과정" />
</p>

# SQL: JOIN 뒤에 숫자가 부풀어 오르는 이유

- 날짜: 2026-10-12 ~ 2026-10-13 (교육과정 실습)
- 환경·버전: SQLite 3.50.4 (2026-12-02 재실행, 수업 원본은 MySQL 8.4)
- 참고 자료: 교육과정 MySQL 실습 데이터(회원 120명 · 주문 800건 · 주문상세 1,516행)

## 학습 질문

회원별 주문 수와 매출을 구하려고 주문 상세까지 JOIN했더니 숫자가 커졌다. 무엇이 잘못됐을까?

## 핵심 개념

- JOIN은 **짝마다 한 행**을 만듭니다. 주문 1건에 품목이 3개면 3행이 됩니다.
- 그 뒤에 `COUNT(*)`나 `SUM(주문금액)`을 하면 "주문"이 아니라 "품목 행"을 세고 더합니다.

| 함수 | 세는 것 |
|---|---|
| `COUNT(*)` | 행 전체 |
| `COUNT(컬럼)` | NULL이 아닌 값 |
| `COUNT(DISTINCT 컬럼)` | 서로 다른 값 |

## 직접 실행한 예제

```sql
SELECT m.member_nm,
       COUNT(*)                   AS 행수,
       COUNT(DISTINCT o.order_id) AS 주문수
FROM orders o
JOIN member m     ON m.member_id = o.member_id
JOIN order_item i ON i.order_id  = o.order_id
GROUP BY m.member_nm
ORDER BY 주문수 DESC, m.member_nm
LIMIT 3;
```

| 회원 | 행수 (`COUNT(*)`) | 주문수 (`COUNT(DISTINCT)`) |
|---|---:|---:|
| 서건우 | 17 | 13 |
| 임윤서 | 26 | 13 |
| 조유준 | 30 | 13 |

같은 13번 주문한 회원인데 `COUNT(*)`로 줄을 세우면 순위가 완전히 달라집니다. 매출은 더 크게 틀어집니다.

| 계산 | PAID 매출 |
|---|---:|
| `orders`에서 `SUM(total_amt)` | 9,662,500원 |
| `order_item`과 JOIN한 뒤 `SUM(o.total_amt)` | **22,798,000원** (2.4배) |

같은 주문 데이터를 MongoDB에 담고 `$unwind`로 품목을 펼쳐도 매출이 똑같이 22,798,000원으로 부풀었습니다 → [MongoDB 노트](mongodb-embed-unwind.md)

JOIN 종류에 따라 행 수가 달라지는 것도 같은 원리입니다.

| 쿼리 | 결과 |
|---|---:|
| `orders JOIN member` | 704 |
| `orders LEFT JOIN member` | 800 |
| 차이 = `member_id IS NULL`인 비회원 주문 | 96 |

## 헷갈렸던 부분

`NOT IN`에 NULL이 섞이면 결과가 0이 됩니다. 주문이 한 번도 없는 회원을 찾는 같은 질문에 답이 다르게 나왔습니다.

| 쿼리 | 결과 |
|---|---:|
| `member_id NOT IN (SELECT member_id FROM orders)` | **0** |
| `... NOT IN (SELECT member_id FROM orders WHERE member_id IS NOT NULL)` | 15 |
| `NOT EXISTS (SELECT 1 FROM orders o WHERE o.member_id = m.member_id)` | 15 |

비회원 주문의 NULL 때문에 `x NOT IN (..., NULL)`이 참도 거짓도 아닌 UNKNOWN이 되어 모든 행이 빠집니다. NULL이 들어올 수 있는 칸에는 `NOT EXISTS`를 씁니다.

## 프로젝트 적용

[KREAM](../../projects/kream/README.md)에서는 같은 검수 ID에 개정이 여러 줄 있어 "한 ID에 여러 행"이 기본 상태였습니다. 그래서 집계 전에 키마다 한 행만 남기는 단계([최고 유효 개정 고르기](../kream/sql-best-valid-revision.md))를 두었고, 현재 상태(271,787건)와 작업 이력(291,548건)을 다른 분모로 구분했습니다.

## 확인할 내용

- [ ] 품목 합계(`SUM(i.amt)`)와 주문 금액(`total_amt`)이 주문마다 일치하는지 대사
- [ ] MySQL 8.4에서 같은 쿼리를 다시 실행해 SQLite 결과와 비교

---

[← 학습 노트 목록](../README.md) &nbsp; · &nbsp; [포트폴리오](../../README.md)
