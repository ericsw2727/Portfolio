[← Portfolio](../../README.md) &nbsp; / &nbsp; [작업 기록](../README.md) &nbsp; / &nbsp; 03 NODEVERSE

<p>
  <img src="../../assets/readme/strips/devlogs-nodeverse.svg" width="100%" alt="Devlog · 03 NODEVERSE" />
</p>

# 서버 파트 1차 구현: 로그인 기록, 실시간 현황, 릴리스 관리

- 날짜: 2026-11-20
- 프로젝트: [NODEVERSE](../../projects/nodeverse/README.md)
- 상태: 완료
- 관련 커밋: [9605edd](https://github.com/ericsw2727/MLO_3rd_project_nodeverse/commit/9605edd1a67c7e0ade0bf87a96389d26e1844c7c) · [285a5ab](https://github.com/ericsw2727/MLO_3rd_project_nodeverse/commit/285a5ab0458638413e3933fdf4d724b44fe761f1)

## 목표

게임·파이프라인과 연결되는 서버 기능을 한 번에 갖춥니다. 같은 날 세 파트가 데이터 책임을 정했습니다(게임 로그는 MongoDB, 회원은 MySQL, 둘 다 DB 서버 .167).

## 수행한 작업

- 회원가입·로그인·계정 찾기 시도를 `game_login_history`에 기록, IP·아이디별 시도 횟수 제한
- 관리자 화면: 실시간 현황(`/staff/live/`, MongoDB `rt_*`), 게임 회원, 릴리스·리소스 팩 관리
- 공개 API: 업데이트 매니페스트(60초 캐시·ETag), 다운로드 페이지
- 파이프라인 데이터가 오기 전 화면을 확인할 수 있도록 `seed_rt` 목업 명령 추가
- 실제 플레이를 읽도록 `pipeline_events.py` 추가 → [문제 해결 기록](../../troubleshooting/nodeverse/2026-11-20-real-play-not-counted.md)

## 선택 이유

파이프라인이 아직 로컬 Docker에서만 돌던 시점이라, 서버는 다른 파트에 의존하지 않는 매니페스트(S5)부터 시작하고 `rt_*` 목업으로 화면을 먼저 만들었습니다.

## 확인 결과

서버 테스트에 로그인 이중 제출, 매니페스트, 실제 이벤트 조회 경로 테스트를 추가했습니다. → [로그인 이중 제출 문제](../../troubleshooting/nodeverse/2026-11-20-csrf-double-submit.md)

## 다음 작업

- [x] 모노레포로 이전 (2026-11-23)

---

[← 작업 기록 목록](../README.md) &nbsp; · &nbsp; [03 NODEVERSE 프로젝트](../../projects/nodeverse/README.md) &nbsp; · &nbsp; [포트폴리오](../../README.md)
