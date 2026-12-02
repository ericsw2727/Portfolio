# 학습 노트

프로젝트에서 실제로 부딪힌 개념을 골라 정리합니다. 프로젝트별 폴더로 나눠 두었습니다.

[01 SportsCompass](#01-sportscompass) &nbsp;·&nbsp; [02 KREAM](#02-kream) &nbsp;·&nbsp; [03 NODEVERSE](#03-nodeverse)

<br />

## 01 SportsCompass

`learning/sportscompass/` · [프로젝트 보기](../projects/sportscompass/README.md)

| 기술 | 노트 |
|---|---|
| Python | [결측값을 0으로 채우면 안 되는 지표](sportscompass/python-missing-vs-zero.md) |
| Django | [앱 이름(name)과 라벨(label)](sportscompass/django-app-label.md) |

<br />

## 02 KREAM

`learning/kream/` · [프로젝트 보기](../projects/kream/README.md)

| 기술 | 노트 |
|---|---|
| SQL | [최고 유효 개정 고르기: MAX 대신 ROW_NUMBER](kream/sql-best-valid-revision.md) |

<br />

## 03 NODEVERSE

`learning/nodeverse/` · [프로젝트 보기](../projects/nodeverse/README.md)

| 기술 | 노트 |
|---|---|
| MongoDB | [복합 인덱스와 조회 패턴](nodeverse/mongodb-indexes.md) |
| Kafka | [acks, 복제, 보관 기간](nodeverse/kafka-acks-isr-retention.md) |
| Spark | [Structured Streaming과 Bronze·Silver·Gold](nodeverse/spark-bronze-silver-gold.md) |

---

Python·SQL 노트의 예제는 2026-12-02에 직접 다시 실행한 결과입니다. Kafka·Spark·MongoDB 노트는 프로젝트 코드와 설정을 읽고 정리했으며, 따로 실행하지 않은 부분은 노트 안에 표시했습니다.

**새 노트 쓰는 법** · [학습 기록 양식](../templates/learning.md)을 복사해 `learning/프로젝트명/기술-주제.md`로 저장하고 해당 프로젝트 표에 추가합니다.

[포트폴리오](../README.md)
