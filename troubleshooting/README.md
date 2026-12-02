# 문제 해결

오류 메시지뿐 아니라 재현 조건과 원인을 확인한 근거를 기록합니다.

| 날짜 | 문제 | 프로젝트 | 분야 | 상태 |
|---|---|---|---|---|
| 2026-11-25 | [평균 풀이 시간이 "미수집"으로 표시됨](2026-11-25-empty-solve-time.md) | NODEVERSE | 데이터 계산 | 해결 |
| 2026-11-20 | [실제 게임 플레이가 관리자 화면에 집계되지 않음](2026-11-20-real-play-not-counted.md) | NODEVERSE | MongoDB · 데이터 연동 | 해결 |
| 2026-11-20 | [로그인 버튼을 두 번 누르면 CSRF 403 화면이 뜸](2026-11-20-nodeverse-csrf-double-submit.md) | NODEVERSE | Django · 보안 | 해결 |
| 2026-10 | [가장 큰 개정 번호를 고르면 오류 행이 정상으로 채택됨](2026-10-15-kream-latest-revision.md) | KREAM (팀) | SQL · 데이터 정제 | 해결 |
| 2026-09-17 | [100MB 서비스 DB가 134바이트 파일로 바뀜](2026-09-17-sportscompass-sqlite-lfs-pointer.md) | SportsCompass | Git LFS | 해결 |
| 2026-09-15 | [앱 이름을 바꾸면 기존 DB와 마이그레이션이 깨질 위험](2026-09-15-sportscompass-app-rename-migration.md) | SportsCompass | Django · 마이그레이션 | 해결 |

## 작성 방법

1. [문제 해결 양식](../templates/troubleshooting.md)을 복사합니다.
2. 파일명을 `YYYY-MM-DD-문제명.md`로 지정합니다.
3. 증상 → 재현 → 원인 → 수정 → 재검증 순서로 작성합니다.
4. 해결을 확인한 뒤 위 목록에 추가합니다.

[포트폴리오](../README.md)
