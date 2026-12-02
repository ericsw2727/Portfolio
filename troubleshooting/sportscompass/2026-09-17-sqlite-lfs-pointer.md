[← Portfolio](../../README.md) &nbsp; / &nbsp; [문제 해결](../README.md) &nbsp; / &nbsp; 01 SportsCompass

<p>
  <img src="../../assets/readme/strips/troubleshooting-sportscompass.svg" width="100%" alt="Troubleshooting · 01 SportsCompass" />
</p>

# 100MB 서비스 DB가 134바이트 파일로 바뀜

- 발생일: 2026-09-17
- 프로젝트: [SportsCompass](../../projects/sportscompass/README.md)
- 환경·버전: Git, Git LFS, SQLite
- 상태: 해결
- 관련 커밋: 발생 [05ee0c1](https://github.com/ericsw2727/MLO_1st_SportsCompass/commit/05ee0c1) → 복구 [884f19a](https://github.com/ericsw2727/MLO_1st_SportsCompass/commit/884f19a)

## 증상

화면 수정 커밋을 올린 뒤 저장소의 서비스 DB `sports_service_202607.sqlite3`가 약 103MB에서 **134바이트**로 바뀌었습니다. 이 상태로 받으면 DB 대신 짧은 텍스트 파일만 생겨 서비스가 DB를 열 수 없습니다.

## 재현 조건

1. 이미 일반 Git으로 올라가 있는 대용량 파일에 `.gitattributes`로 LFS 규칙을 추가합니다.
2. 그대로 커밋·푸시합니다.
3. 저장소의 해당 파일 자리에는 실제 DB 대신 LFS 포인터 텍스트가 들어갑니다. LFS를 설치하지 않았거나 LFS 객체를 받지 못한 환경에서는 이 텍스트만 남습니다.

## 원인 확인

| 가설 | 확인 방법 | 확인 결과 |
|---|---|---|
| DB 내용이 지워짐 | 커밋의 파일 크기 비교 | 103,731,200 → 134바이트 |
| LFS 포인터로 바뀜 | `.gitattributes` 변경 확인 | 같은 커밋에 `filter=lfs` 규칙 추가됨 |

134바이트는 LFS 포인터 파일 크기입니다. 실제 DB 대신 "LFS 저장소의 이 객체를 받으라"는 텍스트만 커밋됐습니다.

## 해결

다음 커밋에서 `.gitattributes`의 LFS 규칙을 지우고 원래 DB 파일을 되돌렸습니다.

## 재검증

복구 커밋에서 DB 파일 크기가 103,731,200바이트로 돌아온 것을 커밋 기록으로 확인했습니다.

## 배운 점

이미 추적 중인 파일을 LFS로 옮길 때는 `git lfs migrate`나 LFS 객체 업로드 여부를 먼저 확인해야 합니다. 3차 프로젝트에서 게임 에셋을 개인 저장소로 옮길 때는 `git lfs push --all`로 객체가 다 올라갔는지 먼저 확인했습니다.

---

[← 문제 해결 목록](../README.md) &nbsp; · &nbsp; [01 SportsCompass 프로젝트](../../projects/sportscompass/README.md) &nbsp; · &nbsp; [포트폴리오](../../README.md)
