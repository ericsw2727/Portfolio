<p align="center">
  <img src="assets/readme/portfolio.svg" width="100%" alt="Sungwon Yoo — From data to decisions." />
</p>

<h1 align="center">유성원 · Portfolio</h1>

<p align="center">
  데이터를 정리하고, 근거를 찾고, 서비스로 연결합니다.<br />
  프로젝트에서 마주한 문제와 해결 과정을 기록합니다.
</p>

<p align="center">
  <a href="#프로젝트">Projects</a> &nbsp;·&nbsp;
  <a href="#기술과관심">Skills</a> &nbsp;·&nbsp;
  <a href="#학습에서프로젝트로">Learning</a> &nbsp;·&nbsp;
  <a href="#기록">Notes</a> &nbsp;·&nbsp;
  <a href="https://github.com/ericsw2727">GitHub ↗</a>
</p>

<br />

<a id="프로젝트"></a>

## 프로젝트

<table>
<tr>
<td width="50%" valign="top">
<a href="projects/sportscompass/README.md"><img src="assets/readme/sportscompass.svg" width="100%" alt="01 · SportsCompass" /></a>
<h3>나침 · SportsCompass</h3>
<p>공공데이터를 활용해 자격 준비와<br />스포츠 활동 기회를 연결한 커리어 플랫폼.</p>
<p><strong>공공데이터 정제 · 분석 · 문서/UI 개선</strong></p>
<p><code>Python</code> <code>Django</code> <code>SQL</code></p>
<p><a href="projects/sportscompass/README.md"><strong>프로젝트 보기 →</strong></a> &nbsp; <a href="https://github.com/ericsw2727/MLO_1st_SportsCompass">Code ↗</a></p>
</td>
<td width="50%" valign="top">
<a href="projects/kream/README.md"><img src="assets/readme/kream.svg" width="100%" alt="02 · KREAM" /></a>
<h3>KREAM · AI Ready Data</h3>
<p>레거시 검수 기록을 표준화하고<br />운영 개선의 근거로 연결한 분석 프로젝트.</p>
<p><strong>데이터 표준화 · 정합성 검증 · 운영 분석</strong></p>
<p><code>MySQL</code> <code>Pandas</code> <code>Matplotlib</code></p>
<p><a href="projects/kream/README.md"><strong>프로젝트 보기 →</strong></a> &nbsp; <a href="https://github.com/ericsw2727/MLO_2nd_project_KREAM">Code ↗</a></p>
</td>
</tr>
<tr>
<td width="50%" valign="top">
<a href="projects/nodeverse/README.md"><img src="assets/readme/nodeverse.svg" width="100%" alt="03 · NODEVERSE" /></a>
<h3>NODEVERSE · Learning Observatory</h3>
<p>게임 플레이 기록을 실시간으로 모아<br />학습 진단 화면으로 연결한 교육용 게임.</p>
<p><strong>팀장 · Django 관리자 서버 · Kafka·Spark 파이프라인 연동</strong></p>
<p><code>Django</code> <code>MySQL</code> <code>MongoDB</code> <code>Kafka</code> <code>Spark</code></p>
<p><a href="projects/nodeverse/README.md"><strong>프로젝트 보기 →</strong></a> &nbsp; <a href="https://github.com/ericsw2727/MLO_3rd_project_nodeverse">Code ↗</a></p>
</td>
<td width="50%" valign="top"></td>
</tr>
</table>

<br />

<a id="기술과관심"></a>

## 기술과 관심

| 분야 | 프로젝트에서 사용한 기술 |
|---|---|
| 데이터 처리·분석 | Python · SQL · Pandas · Matplotlib |
| 데이터 저장·검증 | MySQL · MongoDB · SQLite · PostgreSQL |
| 웹 서비스 | Django · HTML · CSS · JavaScript |
| 데이터 파이프라인 | Kafka · Spark Structured Streaming · Delta Lake |


<br />

<a id="학습에서프로젝트로"></a>

## 학습에서 프로젝트로

교육과정 실습에서 작은 데이터로 익힌 원리를, 다음 프로젝트에서 실제 규모의 데이터에 적용했습니다.

| 시기 | 교육과정에서 익힌 것 | | 적용한 프로젝트 | 프로젝트에서 |
|---|---|:---:|---|---|
| 2026-09 | [크롤링 · 받은 HTML과 렌더링 화면 구분](learning/foundations/crawling-static-vs-rendered.md) | → | **01** &nbsp; [SportsCompass](projects/sportscompass/README.md) | 팀 서비스의 공공데이터 수집 도구(requests·BeautifulSoup) |
| 2026-10 | [Pandas · 지우지 않고 격리, 건수 대사](learning/foundations/pandas-quarantine-reconcile.md) | → | **02** &nbsp; [KREAM](projects/kream/README.md) | 335,000행을 정상·격리·보관으로 대사, Pandas 독립 검산 |
| 2026-10 | [SQL · JOIN 뒤 행 늘어남과 COUNT](learning/foundations/sql-join-count-inflation.md) | → | **02** &nbsp; [KREAM](projects/kream/README.md) | 검수 ID마다 최고 유효 개정 한 행만 남긴 뒤 집계 |
| 2026-10 | [Spark · 이벤트 ID 중복 제거와 격리](learning/foundations/spark-schema-dedup-quarantine.md) | → | **03** &nbsp; [NODEVERSE](projects/nodeverse/README.md) | Silver 단계 `event_id` 중복 제거·충돌 격리 구조 연동 |
| 2026-10 | [Spark · 이벤트 시간 창](learning/foundations/spark-event-time-window.md) | → | **03** &nbsp; [NODEVERSE](projects/nodeverse/README.md) | Gold 1분·5분 창 집계를 관리자 화면에 연결 |
| 2026-10 | [Kafka · 키와 파티션, 컨슈머 그룹](learning/foundations/kafka-key-partitioner.md) | → | **03** &nbsp; [NODEVERSE](projects/nodeverse/README.md) | 이벤트 규약 정리와 파이프라인 협의 |
| 2026-10 | [MongoDB · 임베드 문서와 `$unwind`](learning/foundations/mongodb-embed-unwind.md) | → | **03** &nbsp; [NODEVERSE](projects/nodeverse/README.md) | 회원은 MySQL, 게임마다 필드가 다른 플레이 기록은 MongoDB로 나눈 저장 구조 |

<sub>교육과정 실습 예제는 2026-12-02에 다시 실행해 노트에 결과를 남겼습니다. NODEVERSE의 Kafka·Spark 구현은 파이프라인 파트가 주도했으며, 표의 오른쪽은 제가 맡은 연동 범위입니다.</sub>

<br />

<a id="기록"></a>

## 기록

무엇을 했는지와 함께, 왜 그렇게 했는지와 어떻게 확인했는지를 남깁니다.

프로젝트별로 나눠 두었습니다. 숫자를 누르면 해당 기록으로 이동합니다.

| 프로젝트 | 작업 기록 | 문제 해결 | 학습 노트 |
|---|:---:|:---:|:---:|
| **00** &nbsp; [교육과정](learning/README.md#00-교육과정) | — | [2건](troubleshooting/README.md#00-교육과정) | [8건](learning/README.md#00-교육과정) |
| **01** &nbsp; [SportsCompass](projects/sportscompass/README.md) | [2건](devlogs/README.md#01-sportscompass) | [2건](troubleshooting/README.md#01-sportscompass) | [2건](learning/README.md#01-sportscompass) |
| **02** &nbsp; [KREAM](projects/kream/README.md) | [1건](devlogs/README.md#02-kream) | [1건](troubleshooting/README.md#02-kream) | [1건](learning/README.md#02-kream) |
| **03** &nbsp; [NODEVERSE](projects/nodeverse/README.md) | [4건](devlogs/README.md#03-nodeverse) | [3건](troubleshooting/README.md#03-nodeverse) | [3건](learning/README.md#03-nodeverse) |

<sub>작업 기록: 목표·선택 이유·확인 결과 &nbsp;/&nbsp; 문제 해결: 증상 → 원인 → 해결 → 재검증 &nbsp;/&nbsp; 학습 노트: 프로젝트에서 쓴 개념 정리 &nbsp;/&nbsp; [기록 양식](templates/README.md)</sub>

---

<sub>팀 프로젝트의 결과와 개인 기여를 구분하고, 수치의 기준과 근거를 함께 기록합니다.</sub>
