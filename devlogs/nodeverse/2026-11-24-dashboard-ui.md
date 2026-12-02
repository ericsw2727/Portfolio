[← Portfolio](../../README.md) &nbsp; / &nbsp; [작업 기록](../README.md) &nbsp; / &nbsp; 03 NODEVERSE

<p>
  <img src="../../assets/readme/strips/devlogs-nodeverse.svg" width="100%" alt="Devlog · 03 NODEVERSE" />
</p>

# 관리자 대시보드 디자인 개편

- 날짜: 2026-11-24 ~ 2026-11-26
- 프로젝트: [NODEVERSE](../../projects/nodeverse/README.md)
- 상태: 완료
- 관련 커밋: [소스 코드 server/static](https://github.com/ericsw2727/MLO_3rd_project_nodeverse/tree/92a6458613b6857b0256d4c2262da85055423233/server/static)

## 목표

탭마다 제각각이던 관리자 화면을 하나의 틀로 맞추고, 운영자가 숫자를 눌러 원인까지 따라갈 수 있게 합니다.

## 수행한 작업

- 공통 틀(`admin-shell.css`): 머리글 고정, 본문만 스크롤, 탭 버튼 높이 통일
- 전체 현황: 추이 그래프 드래그 확대·범례·툴팁, 지표를 누르면 오른쪽 상세 패널, 카드 배치 편집·저장
- 확인이 필요한 문제에 재시도율·표본 수·실패 원인 표시, 행동 로그 CSV 내보내기
- 회원/게스트 필터, 회원 상세 미니게임 진행도에 게임 썸네일(클리어는 컬러, 미플레이는 흑백)

## 선택 이유

운영자가 "어느 게임에서 막히는지"를 찾으려면 표보다 클릭으로 좁혀 가는 흐름이 빨랐습니다. 게임·파이프라인 코드는 고치지 않고 서버 화면 안에서만 바꿨습니다.

## 확인 결과

라이트·다크 모드 대비, 좁은 창에서 제목이 두 줄로 끊기는 문제 등 화면 확인 중 나온 수정이 커밋으로 남아 있습니다. README의 화면 캡처는 로컬 합성 데모 데이터 기준입니다.

## 다음 작업

- [ ] 서버 CI를 실제 테스트로 확장

---

[← 작업 기록 목록](../README.md) &nbsp; · &nbsp; [03 NODEVERSE 프로젝트](../../projects/nodeverse/README.md) &nbsp; · &nbsp; [포트폴리오](../../README.md)
