[← Portfolio](../../README.md) &nbsp; / &nbsp; [문제 해결](../README.md) &nbsp; / &nbsp; 02 KREAM

<p>
  <img src="../../assets/readme/strips/troubleshooting-kream.svg" width="100%" alt="Troubleshooting · 02 KREAM" />
</p>

# 가장 큰 개정 번호를 고르면 오류 행이 정상으로 채택됨

- 발생일: 2026-10 (정제 규칙 설계 단계)
- 프로젝트: [KREAM](../../projects/kream/README.md) · 팀 공동 처리
- 환경·버전: MySQL, Pandas
- 상태: 해결
- 관련 근거: [정제 정책](https://github.com/ericsw2727/MLO_2nd_project_KREAM/blob/ba2570024e9b8a2d0c107eed0d4b084934864a45/docs/PROCESSING_RULES.md) · [검증 설명](https://github.com/ericsw2727/MLO_2nd_project_KREAM/blob/ba2570024e9b8a2d0c107eed0d4b084934864a45/docs/VERIFICATION.md)

## 증상

검수 기록은 같은 검수 ID에 여러 개정(revision)이 쌓이는 구조였습니다. "검수 ID별 최대 개정"을 현재 상태로 고르면, 최신 개정에 오류가 있는 경우 그 오류 행이 정상 Silver에 들어갔습니다. 같은 개정 번호에 내용이 다른 행이 두 개 있는 경우도 있었습니다.

## 재현 조건

1. 같은 검수 ID에 개정 1(정상), 2(정상), 3(형식 오류)을 둡니다.
2. `GROUP BY 검수ID`로 `MAX(revision)`을 고릅니다.
3. 오류가 있는 개정 3이 현재 상태로 선택됩니다.

## 원인 확인

| 가설 | 확인 방법 | 확인 결과 |
|---|---|---|
| 최신 개정이 항상 유효함 | 개정별 오류 플래그 집계 | 최신 개정에도 오류가 있음 |
| 같은 개정은 한 행뿐 | 검수 ID·개정별 서로 다른 결과 수 | 같은 개정에 내용 충돌이 있음 |

## 해결

- 같은 개정의 내용 충돌은 **양쪽 모두 격리** (근거 없이 하나를 고르지 않음)
- 오류 개정은 격리한 뒤 남은 유효 개정 중 가장 높은 것을 정상 Silver로 선택
- 이전 유효 개정은 버리지 않고 작업 이력(Excluded)으로 보관해 재검수 작업량에 반영

## 재검증

정상 271,787 + 격리 33,854 + 보관 29,359 = 원본 335,000행으로 대사했습니다. Pandas 독립 검증 482개 검사에서 실패 0건입니다(저장소 검증 기록 기준).

## 배운 점

"최신"과 "유효"는 다른 조건입니다. 선택 규칙을 먼저 정하고, 선택되지 않은 행이 어디로 갔는지까지 대사해야 결과를 설명할 수 있습니다. → [학습 노트: 최고 유효 개정 고르기](../../learning/kream/sql-best-valid-revision.md)

---

[← 문제 해결 목록](../README.md) &nbsp; · &nbsp; [02 KREAM 프로젝트](../../projects/kream/README.md) &nbsp; · &nbsp; [포트폴리오](../../README.md)
