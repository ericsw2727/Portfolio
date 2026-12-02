[← Portfolio](../../README.md) &nbsp; / &nbsp; [학습 노트](../README.md) &nbsp; / &nbsp; 01 SportsCompass

<p>
  <img src="../../assets/readme/strips/learning-sportscompass.svg" width="100%" alt="Learning note · 01 SportsCompass" />
</p>

# Django 앱 이름(name)과 라벨(label)

- 날짜: 2026-09-15
- 환경·버전: Django, SQLite
- 참고 자료: Django 공식 문서 "Applications" (AppConfig.name, AppConfig.label)

## 학습 질문

앱 폴더 이름을 바꾸면 왜 기존 테이블과 마이그레이션이 깨질까?

## 핵심 개념

| 항목 | 뜻 | 쓰이는 곳 |
|---|---|---|
| `AppConfig.name` | 파이썬 패키지 경로 | import, `INSTALLED_APPS` |
| `AppConfig.label` | 앱의 짧은 식별자 (기본값은 name의 마지막 부분) | 테이블 이름 접두어, 마이그레이션 기록, ContentType, 권한 |

테이블 `app_program`의 `app_`은 패키지 이름이 아니라 **라벨**입니다. 그래서 라벨만 유지하면 코드 위치를 옮겨도 DB는 같은 앱으로 봅니다.

## 직접 확인한 예

```python
class SportsAnalyticsConfig(AppConfig):
    name = 'analytics'   # 새 패키지 위치
    label = 'app'        # 기존 테이블·마이그레이션과 연결 유지
```

| 확인 명령 | 기대 결과 | 프로젝트 기록 |
|---|---|---|
| `python manage.py migrate --plan` | 새로 적용할 마이그레이션 없음 | No planned migration operations |
| `python manage.py makemigrations --check --dry-run` | 모델 변경 없음 | No changes detected |

## 헷갈렸던 부분

- 라벨을 유지하면 코드는 `analytics`인데 테이블은 `app_`으로 남아 이름이 어긋납니다. 맞추려면 테이블 rename 마이그레이션과 데이터 이관이 필요합니다.
- `from app.models import ...` 같은 import는 패키지 경로라서 전부 새 이름으로 고쳐야 합니다.

## 프로젝트 적용

[SportsCompass analytics/apps.py](https://github.com/ericsw2727/MLO_1st_SportsCompass/blob/8b3951c4dbe164bf7e7c6902ef63c1ab86ac647f/main/analytics/apps.py) · [문제 해결 기록](../../troubleshooting/sportscompass/2026-09-15-app-rename-migration.md)

## 확인할 내용

- [ ] `RenameModel`·`AlterModelTable`로 테이블 이름까지 바꾸는 절차 실습

---

[← 학습 노트 목록](../README.md) &nbsp; · &nbsp; [01 SportsCompass 프로젝트](../../projects/sportscompass/README.md) &nbsp; · &nbsp; [포트폴리오](../../README.md)
