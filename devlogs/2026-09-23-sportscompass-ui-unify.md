# 현황 화면 UI 개편과 공통 탭 머리글

- 날짜: 2026-09-16 ~ 2026-09-23
- 프로젝트: [SportsCompass](../projects/sportscompass/README.md)
- 상태: 완료
- 관련 커밋: [4011528](https://github.com/ericsw2727/MLO_1st_SportsCompass/commit/4011528) · [4f4ac5f](https://github.com/ericsw2727/MLO_1st_SportsCompass/commit/4f4ac5f) · [3e43f17](https://github.com/ericsw2727/MLO_1st_SportsCompass/commit/3e43f17) · [ce34bef](https://github.com/ericsw2727/MLO_1st_SportsCompass/commit/ce34bef) · [a4c14f0](https://github.com/ericsw2727/MLO_1st_SportsCompass/commit/a4c14f0)

## 목표

팀원마다 다르게 만든 분석 화면(프로그램 현황, 지도자 현황, 자격시험 정보, 지역 비교)의 머리글과 스타일을 하나로 맞춥니다.

## 수행한 작업

- 랜딩 페이지 테마에 맞춘 공통 스타일(`service-ui.css`) 추가
- 프로그램 현황·지도자 현황 화면을 카드형 레이아웃으로 개편
- 지도자 추이 표의 가로 스크롤 개선
- 화면마다 복사돼 있던 탭 머리글을 `partials/tab_header.html` 하나로 합치고 `tab-header.css`로 스타일 통일

## 선택 이유

같은 머리글 코드가 화면 5곳에 복사돼 있어서 하나를 고치면 나머지가 어긋났습니다. 템플릿 조각(partial)으로 빼서 한 곳만 고치면 되게 했습니다.

## 확인 결과

커밋으로 확인되는 변경 범위만 적었습니다. 화면을 자동으로 검사하는 테스트는 없습니다.

## 다음 작업

- [ ] 반복되는 화면 스타일을 공통 CSS 변수로 정리

[작업 기록 목록](README.md)
