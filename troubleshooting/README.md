[← Portfolio](../README.md) &nbsp; / &nbsp; Troubleshooting

<p>
  <img src="../assets/readme/troubleshooting.svg?v=2" width="100%" alt="Troubleshooting — Find the cause. Prove the fix." />
</p>

# 문제 해결

**오류 메시지만이 아니라, 재현 조건과 원인을 확인한 근거, 고친 뒤 다시 검증한 결과까지 남깁니다.**

| [00 교육과정](#00-교육과정) | [01 SportsCompass](#01-sportscompass) | [02 KREAM](#02-kream) | [03 NODEVERSE](#03-nodeverse) |
|:---:|:---:|:---:|:---:|
| **2건** | **2건** | **1건** | **3건** |

<br />

## 00 교육과정

`troubleshooting/foundations/` · 교육과정 실습을 복습하며 다시 실행해 확인한 문제입니다.

| 날짜 | 문제 | 분야 |
|---|---|---|
| 2026-12-02 | [깨진 줄을 버리라고 했는데 count()가 줄지 않음](foundations/2026-12-02-dropmalformed-count.md) | Spark · 데이터 검증 |
| 2026-12-02 | [정상에도 격리에도 없는 줄이 생김 (NULL 함정)](foundations/2026-12-02-null-row-vanishes.md) | Spark · SQL |

<br />

## 01 SportsCompass

`troubleshooting/sportscompass/` · [프로젝트 보기](../projects/sportscompass/README.md)

| 날짜 | 문제 | 분야 |
|---|---|---|
| 2026-09-15 | [앱 이름을 바꾸면 기존 DB와 마이그레이션이 깨질 위험](sportscompass/2026-09-15-app-rename-migration.md) | Django · 마이그레이션 |
| 2026-09-17 | [100MB 서비스 DB가 134바이트 파일로 바뀜](sportscompass/2026-09-17-sqlite-lfs-pointer.md) | Git LFS |

<br />

## 02 KREAM

`troubleshooting/kream/` · [프로젝트 보기](../projects/kream/README.md)

| 날짜 | 문제 | 분야 |
|---|---|---|
| 2026-10 | [가장 큰 개정 번호를 고르면 오류 행이 정상으로 채택됨](kream/2026-10-15-latest-revision.md) (팀 공동) | SQL · 데이터 정제 |

<br />

## 03 NODEVERSE

`troubleshooting/nodeverse/` · [프로젝트 보기](../projects/nodeverse/README.md)

| 날짜 | 문제 | 분야 |
|---|---|---|
| 2026-11-20 | [실제 게임 플레이가 관리자 화면에 집계되지 않음](nodeverse/2026-11-20-real-play-not-counted.md) | MongoDB · 데이터 연동 |
| 2026-11-20 | [로그인 버튼을 두 번 누르면 CSRF 403 화면이 뜸](nodeverse/2026-11-20-csrf-double-submit.md) | Django · 보안 |
| 2026-11-25 | [평균 풀이 시간이 "미수집"으로 표시됨](nodeverse/2026-11-25-empty-solve-time.md) | 데이터 계산 |

<br />

---

**새 기록 쓰는 법** · [문제 해결 양식](../templates/troubleshooting.md)을 복사해 `troubleshooting/프로젝트명/YYYY-MM-DD-문제명.md`로 저장하고, 증상 → 재현 → 원인 → 수정 → 재검증 순서로 씁니다.

[← 포트폴리오](../README.md) &nbsp; · &nbsp; [학습 노트](../learning/README.md) &nbsp; · &nbsp; [작업 기록](../devlogs/README.md)
