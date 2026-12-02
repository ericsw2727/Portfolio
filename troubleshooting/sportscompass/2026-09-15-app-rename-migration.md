[← Portfolio](../../README.md) &nbsp; / &nbsp; [문제 해결](../README.md) &nbsp; / &nbsp; 01 SportsCompass

<p>
  <img src="../../assets/readme/strips/troubleshooting-sportscompass.svg" width="100%" alt="Troubleshooting · 01 SportsCompass" />
</p>

# 앱 이름을 바꾸면 기존 DB와 마이그레이션이 깨질 위험

- 발생일: 2026-09-15
- 프로젝트: [SportsCompass](../../projects/sportscompass/README.md)
- 환경·버전: Django, SQLite
- 상태: 해결
- 관련 수정 커밋: [efae093](https://github.com/ericsw2727/MLO_1st_SportsCompass/commit/efae093)

## 증상

통계 분석과 추천 코드가 `app`이라는 이름의 앱 하나에 섞여 있어 `analytics`, `recommendations`로 나누려 했습니다. 그런데 패키지 이름을 바꾸면 Django가 앱을 새 앱으로 인식해, 이미 만들어진 테이블(`app_institution`, `app_program` 등)과 마이그레이션 0001~0006을 찾지 못하게 됩니다.

## 재현 조건

1. `main/app/`을 `main/analytics/`로 옮기고 `INSTALLED_APPS`만 바꿉니다.
2. `makemigrations`를 실행합니다.
3. 기존 테이블과 겹치는 새 마이그레이션이 만들어지거나, 기존 DB에서 테이블을 찾지 못합니다.

## 원인 확인

| 가설 | 확인 방법 | 확인 결과 |
|---|---|---|
| 테이블 이름이 앱 라벨에서 나옴 | 기존 테이블 이름 확인 | `app_` 접두어 = 앱 라벨 `app` |
| 마이그레이션 기록도 라벨 기준 | `django_migrations`·ContentType 확인 | 모두 `app` 라벨로 저장돼 있음 |

Django는 테이블 이름, 마이그레이션 기록, ContentType을 **패키지 이름이 아니라 앱 라벨**로 관리합니다.

## 해결

`AppConfig`에서 패키지 이름과 라벨을 나눴습니다.

```python
class SportsAnalyticsConfig(AppConfig):
    name = 'analytics'   # 코드상 패키지 이름
    label = 'app'        # DB·마이그레이션이 쓰는 라벨은 그대로
```

추천 코드는 새 앱 `recommendations`로 옮기고, 다른 앱의 `from app.models` 참조를 모두 고쳤습니다. URL 경로는 그대로 유지했습니다.

## 재검증

- `migrate --plan` → "No planned migration operations"
- `makemigrations --check --dry-run` → "No changes detected"
- 테스트 64개 통과, 주요 페이지 200 응답

구조 검토 문서에 남긴 결과이며, 포트폴리오 정리 중 다시 실행하지 않았습니다.

## 배운 점

이름을 바꾸는 리팩터링도 DB에 남은 식별자를 먼저 확인해야 합니다. 테이블 이름까지 바꾸는 작업은 데이터 이관이 필요한 별도 작업으로 분리했습니다. → [학습 노트: Django 앱 라벨](../../learning/sportscompass/django-app-label.md)

---

[← 문제 해결 목록](../README.md) &nbsp; · &nbsp; [01 SportsCompass 프로젝트](../../projects/sportscompass/README.md) &nbsp; · &nbsp; [포트폴리오](../../README.md)
