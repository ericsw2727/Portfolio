[← Portfolio](../../README.md) &nbsp; / &nbsp; [문제 해결](../README.md) &nbsp; / &nbsp; 03 NODEVERSE

<p>
  <img src="../../assets/readme/strips/troubleshooting-nodeverse.svg" width="100%" alt="Troubleshooting · 03 NODEVERSE" />
</p>

# 평균 풀이 시간이 "미수집"으로 표시됨

- 발생일: 2026-11-25
- 프로젝트: [NODEVERSE](../../projects/nodeverse/README.md)
- 환경·버전: Django 5.2, MongoDB 7.0
- 상태: 해결
- 관련 수정 커밋: [a3d99e1](https://github.com/ericsw2727/MLO_3rd_project_nodeverse/commit/a3d99e1e64e25d2cb15eb7dd4ba900cdbb7683b6)

## 증상

완료된 문제 실행이 있는데도 관리자 화면의 평균 풀이 시간이 "미수집"으로 나왔습니다.

## 재현 조건

1. 파이프라인이 만든 완료 실행(`problem_runs`, `status: completed`)을 준비합니다.
2. 관리자 전체 현황·게임 분석에서 평균 풀이 시간을 확인합니다.

## 원인 확인

| 가설 | 확인 방법 | 확인 결과 |
|---|---|---|
| 완료 기록이 없음 | `problem_runs` 조회 | 완료 기록과 `started_at`·`ended_at`은 있음 |
| 풀이 시간 값이 비어 있음 | 문서의 `active_ms` 확인 | 파이프라인이 완료 시 `active_ms`를 채우지 않음 |

원본 이벤트 경로는 시작~종료 시각으로 풀이 시간을 계산하지만, 파이프라인이 만든 실행은 `active_ms`가 비어 있어 계산에서 빠졌습니다.

## 해결

[`mongo.py`](https://github.com/ericsw2727/MLO_3rd_project_nodeverse/blob/92a6458613b6857b0256d4c2262da85055423233/server/telemetry/mongo.py)에 `run_from_document`를 추가했습니다.

- 완료 상태이고 `active_ms`가 비어 있으며 종료 시각이 시작 시각 이후일 때만 `ended_at − started_at`으로 보완
- 값이 이미 있으면 그대로 사용, 진행 중·포기한 실행은 건드리지 않음
- 두 경로가 같은 규칙으로 풀이 시간을 계산하게 됨

## 재검증

- 3분 14초 걸린 완료 실행 → `active_ms = 194000`
- 기록된 값(120000)은 그대로 유지, 진행 중·포기 실행은 `None` 유지

## 배운 점

빈 값을 0으로 채우거나 화면에서 숨기지 않고, **다른 경로와 같은 규칙**으로 보완해야 두 경로의 숫자가 일치합니다. 게임이 일시정지를 보내지 않으므로 보완 값에는 쉬는 시간이 포함된다는 한계도 코드 주석에 남겼습니다.

---

[← 문제 해결 목록](../README.md) &nbsp; · &nbsp; [03 NODEVERSE 프로젝트](../../projects/nodeverse/README.md) &nbsp; · &nbsp; [포트폴리오](../../README.md)
