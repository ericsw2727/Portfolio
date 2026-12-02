[← Portfolio](../../README.md) &nbsp; / &nbsp; [학습 노트](../README.md) &nbsp; / &nbsp; 01 SportsCompass

<p>
  <img src="../../assets/readme/strips/learning-sportscompass.svg" width="100%" alt="Learning note · 01 SportsCompass" />
</p>

# 결측값을 0으로 채우면 안 되는 지표

- 날짜: 2026-09-20
- 환경·버전: Python 3.13 (2026-12-02 재실행)
- 참고 자료: SportsCompass `analytics.py`

## 학습 질문

정원이 없는 프로그램의 신청률은 0%일까, 계산 불가일까?

## 핵심 개념

- **0**은 "측정했더니 0"이고, **None(결측)**은 "측정할 수 없음"입니다.
- 결측을 0으로 바꾸면 실제로 수요가 낮은 항목과 구분할 수 없고, 평균도 아래로 끌려갑니다.
- 그래서 계산 불가는 `None`으로 반환하고, 화면에서는 "데이터 부족"으로 표시합니다.

## 직접 실행한 예제

```python
def application_rate(capacity, applicants):
    if capacity in (None, 0) or applicants is None:
        return None
    return applicants / capacity * 100

rows = [(20, 18), (0, 5), (None, 3), (30, None), (25, 0)]
rates = [application_rate(c, a) for c, a in rows]
valid = [r for r in rates if r is not None]
print(rates)
print(sum(valid) / len(valid))                     # 유효 레코드 평균
print(sum(r or 0 for r in rates) / len(rates))     # 결측을 0으로 채운 평균
```

| 출력 | 값 |
|---|---|
| 레코드별 신청률 | `[90.0, None, None, None, 0.0]` |
| 유효 레코드 평균 | **45.0** |
| 결측을 0으로 채운 평균 | **18.0** |

같은 데이터인데 결측 처리 방식만으로 평균이 45.0에서 18.0으로 바뀝니다.

## 헷갈렸던 부분

- 신청 인원이 0인 경우(`25, 0`)는 결측이 아니라 실제 0%입니다.
- 레코드 평균(45.0)과 합계 비율(18÷45×100 = 40.0)은 다른 지표입니다. 프로젝트에서도 요약 평균과 종목별 비율을 다른 방식으로 계산해 구분했습니다.

## 프로젝트 적용

[SportsCompass 데이터 정제와 분석 기준](../../projects/sportscompass/data-processing.md#4-신청률의-결측과-집계-방식) · NODEVERSE에서는 같은 원칙으로 빈 풀이 시간을 0이 아닌 시작~종료 시각으로 보완했습니다 → [문제 해결](../../troubleshooting/nodeverse/2026-11-25-empty-solve-time.md)

## 확인할 내용

- [ ] Pandas의 `mean()`이 `NaN`을 자동으로 빼는 동작과 `fillna(0)` 결과 비교

---

[← 학습 노트 목록](../README.md) &nbsp; · &nbsp; [01 SportsCompass 프로젝트](../../projects/sportscompass/README.md) &nbsp; · &nbsp; [포트폴리오](../../README.md)
