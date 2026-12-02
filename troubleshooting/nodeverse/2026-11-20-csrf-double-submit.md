[← Portfolio](../../README.md) &nbsp; / &nbsp; [문제 해결](../README.md) &nbsp; / &nbsp; 03 NODEVERSE

<p>
  <img src="../../assets/readme/strips/troubleshooting-nodeverse.svg" width="100%" alt="Troubleshooting · 03 NODEVERSE" />
</p>

# 로그인 버튼을 두 번 누르면 CSRF 403 화면이 뜸

- 발생일: 2026-11-20
- 프로젝트: [NODEVERSE](../../projects/nodeverse/README.md)
- 환경·버전: Django 5.2
- 상태: 해결
- 관련 수정 커밋: [9605edd](https://github.com/ericsw2727/MLO_3rd_project_nodeverse/commit/9605edd1a67c7e0ade0bf87a96389d26e1844c7c)

## 증상

관리자 로그인 화면에서 버튼을 빠르게 두 번 누르면, 로그인은 됐는데 화면에는 "CSRF 검증에 실패했습니다" 403 오류가 떴습니다.

## 재현 조건

1. `/staff/login/`을 엽니다.
2. 같은 CSRF 토큰으로 로그인 요청을 두 번 보냅니다.
3. 첫 요청은 302로 로그인 성공, 두 번째 요청은 403.

## 원인 확인

| 가설 | 확인 방법 | 확인 결과 |
|---|---|---|
| 비밀번호 오류 | 첫 요청 응답 확인 | 첫 요청은 정상 로그인(302) |
| 토큰이 바뀜 | 로그인 전후 토큰 비교 | Django는 로그인 성공 시 CSRF 토큰을 새로 발급함 |

두 번째 요청은 로그인 전에 받은 **이전 토큰**을 들고 와서 거절됐습니다. 보안상 정상 동작이지만, 사용자에게는 로그인이 실패한 것처럼 보였습니다.

## 해결

- 로그인·가입 폼에 버튼 중복 클릭 방지 스크립트(`single-submit.js`) 추가
- CSRF 실패 처리 함수에서, **이미 로그인된 사용자**가 로그인·가입 주소로 보낸 거절 요청만 대시보드로 보냄. 거절된 요청의 내용은 아무것도 처리하지 않음
- `/api/` 요청은 기존대로 JSON 403, 로그인하지 않은 잘못된 토큰도 그대로 403

## 재검증

`enforce_csrf_checks=True` 테스트 두 개를 추가했습니다.

- 같은 토큰으로 두 번 로그인 → 두 번째가 403이 아니고 대시보드가 열림
- 로그인 안 한 상태의 잘못된 토큰 → 여전히 403

## 배운 점

보안 검사를 끄지 않고, 이미 끝난 동작의 중복 요청만 안전하게 안내하는 방식으로 사용자 경험을 고칠 수 있었습니다.

---

[← 문제 해결 목록](../README.md) &nbsp; · &nbsp; [03 NODEVERSE 프로젝트](../../projects/nodeverse/README.md) &nbsp; · &nbsp; [포트폴리오](../../README.md)
