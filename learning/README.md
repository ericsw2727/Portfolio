[← Portfolio](../README.md) &nbsp; / &nbsp; Learning

<p>
  <img src="../assets/readme/learning.svg?v=2" width="100%" alt="Learning notes — What I learned, where I used it." />
</p>

# 학습 노트

**교육과정에서 익히고 프로젝트에서 부딪힌 개념을, 직접 실행한 예제와 함께 정리합니다.**

| [00 교육과정](#00-교육과정) | [01 SportsCompass](#01-sportscompass) | [02 KREAM](#02-kream) | [03 NODEVERSE](#03-nodeverse) |
|:---:|:---:|:---:|:---:|
| **8건** | **2건** | **1건** | **3건** |

<br />

## 00 교육과정

`learning/foundations/` · 프로젝트에 들어가기 전, 교육과정 실습에서 익힌 개념입니다.

| 학습 시기 | 기술 | 노트 | 이어진 프로젝트 |
|---|---|---|---|
| 2026-09 | 크롤링 | [받은 HTML과 브라우저가 그린 화면은 다르다](foundations/crawling-static-vs-rendered.md) | 01 SportsCompass |
| 2026-09 | NumPy | [반복문 대신 배열 전체에 한 번에](foundations/numpy-vectorize-mask.md) | Pandas의 바탕 |
| 2026-10 | Pandas | [지우지 말고 나누고, 건수로 맞춘다](foundations/pandas-quarantine-reconcile.md) | 02 KREAM |
| 2026-10 | SQL | [JOIN 뒤에 숫자가 부풀어 오르는 이유](foundations/sql-join-count-inflation.md) | 02 KREAM |
| 2026-10 | Spark | [스키마를 정하고, 중복을 걷고, 격리한다](foundations/spark-schema-dedup-quarantine.md) | 03 NODEVERSE |
| 2026-10 | Spark | [시간 창은 "언제 일어났나"로 묶는다](foundations/spark-event-time-window.md) | 03 NODEVERSE |
| 2026-10 | Kafka | [같은 키가 언제나 같은 파티션으로 가는 것은 아니다](foundations/kafka-key-partitioner.md) | 03 NODEVERSE |
| 2026-10 | MongoDB | [품목을 주문 안에 넣으면, 펼칠 때 조심한다](foundations/mongodb-embed-unwind.md) | 03 NODEVERSE |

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

<br />

---

<sub>Python·SQL 노트의 예제는 2026-12-02에 직접 다시 실행한 결과입니다. Kafka·Spark·MongoDB 노트는 프로젝트 코드와 설정을 읽고 정리했으며, 따로 실행하지 않은 부분은 노트 안에 표시했습니다.<br />
교육과정 노트의 예제는 실습 데이터로 2026-12-02에 다시 실행한 결과입니다. SQL은 MySQL 대신 SQLite로, Kafka는 브로커 없이 파티셔너 해시 공식으로 다시 계산했고, MongoDB는 실습 때 만든 데이터베이스를 읽기 전용으로 조회했으며 각 노트에 표시했습니다.</sub>

**새 노트 쓰는 법** · [학습 기록 양식](../templates/learning.md)을 복사해 `learning/프로젝트명/기술-주제.md`로 저장하고 해당 프로젝트 표에 추가합니다.

[← 포트폴리오](../README.md) &nbsp; · &nbsp; [문제 해결](../troubleshooting/README.md) &nbsp; · &nbsp; [작업 기록](../devlogs/README.md)
