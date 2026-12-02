# 분석·추천 앱 분리와 데이터 재정제

- 날짜: 2026-09-15 ~ 2026-09-16
- 프로젝트: [SportsCompass](../projects/sportscompass/README.md)
- 상태: 완료
- 관련 커밋: [efae093 데이터 새로정제 및 구조개편](https://github.com/ericsw2727/MLO_1st_SportsCompass/commit/efae093)

## 목표

하나의 `app` 앱에 섞여 있던 통계 분석과 추천 기능을 역할별로 나누고, 공공데이터 정제 결과를 서비스 DB로 다시 만드는 흐름을 정리합니다.

## 수행한 작업

- `main/app/` → `main/analytics/`로 패키지 이름 변경, 추천 관련 뷰·폼·서비스·템플릿을 새 `recommendations` 앱으로 이동
- 외부 앱의 `from app.models import ...` 참조를 `analytics`로 갱신
- 정제 결과로 서비스 DB를 다시 만드는 관리 명령 추가 (`build_clean_database`, `load_clean_service_database`)
- 프로그램 정제 결과·상세 근거를 저장하는 마이그레이션 추가

## 선택 이유

패키지 이름만 바꾸고 DB의 `app_label`은 `app`으로 유지했습니다. 라벨까지 바꾸면 기존 마이그레이션과 테이블(`app_program` 등)을 모두 이관해야 해서, 팀원들의 로컬 DB가 깨질 위험이 컸기 때문입니다. → [문제 해결 기록](../troubleshooting/2026-09-15-sportscompass-app-rename-migration.md)

## 확인 결과

구조 검토 문서(`project_review.txt`)에 남긴 확인 결과입니다.

- `migrate --plan` → "No planned migration operations"
- `makemigrations --check --dry-run` → "No changes detected"
- `manage.py test` 64개 통과, 주요 페이지와 정적 파일 200 응답

이번 포트폴리오 정리에서 다시 실행하지는 않았습니다.

## 다음 작업

- [ ] DB 테이블 이름까지 `analytics`로 맞출지 팀과 결정 (테이블 rename 필요)

[작업 기록 목록](README.md)
