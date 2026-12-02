[← Portfolio](../../README.md) &nbsp; / &nbsp; [학습 노트](../README.md) &nbsp; / &nbsp; 03 NODEVERSE

<p>
  <img src="../../assets/readme/strips/learning-nodeverse.svg" width="100%" alt="Learning note · 03 NODEVERSE" />
</p>

# Kafka acks, 복제, 보관 기간

- 날짜: 2026-11-20
- 환경·버전: Apache Kafka 3.9 (브로커 3대, Docker)
- 참고 자료: Apache Kafka 문서 "Producer Configs", NODEVERSE `pipeline/README.md`

## 학습 질문

게임 이벤트를 "받았다"고 답하는 시점은 언제여야 데이터를 잃지 않을까?

## 핵심 개념

| 설정 | 뜻 | NODEVERSE 값 |
|---|---|---|
| `acks=all` | 리더와 동기화된 복제본(ISR)이 모두 기록해야 성공 | 수집기가 이 확인 뒤에만 게임에 202 응답 |
| 복제 수 | 파티션을 몇 대의 브로커에 복사할지 | 3 |
| `min.insync.replicas` | 쓰기 성공에 필요한 최소 동기 복제본 수 | 2 → 브로커 1대가 멈춰도 수집 계속 |
| 보관 기간 | 소비 여부와 상관없이 메시지를 남겨 두는 기간 | 7일 → Spark가 멈춰도 이어서 처리 |
| 파티션 | 토픽을 나눈 단위, 병렬 처리 단위 | 학습 토픽 6개, 나머지 3개 |

## 프로젝트 코드 예시

```python
TOPIC_LEARNING = "nv.learning.v2"   # 파티션 6
TOPIC_RUNTIME  = "nv.runtime.v1"    # 3
TOPIC_UPDATE   = "nv.update.v1"     # 3
TOPIC_DLQ      = "nv.dlq.v1"        # 3, 검사에 실패한 원문 보관
```

수집 흐름: 키·스키마 검사 → Kafka `acks=all` 확인 → 202. 잘못된 입력은 422와 DLQ 1건, Kafka가 5초 안에 응답하지 않으면 503을 돌려주고 게임이 다시 보냅니다.

파이프라인 구현은 파이프라인 파트가 주도했고, 이 노트는 서버와 연결하면서 정리한 내용입니다. Kafka를 단독으로 다시 실행해 보지는 않았습니다.

## 헷갈렸던 부분

- `acks=all`만으로는 부족하고 `min.insync.replicas`와 함께 써야 "최소 2곳에 기록됨"이 보장됩니다.
- 재전송은 여러 번 일어날 수 있습니다. 한 번만 반영하는 일은 Kafka가 아니라 Spark Silver의 중복 제거가 맡습니다.

## 프로젝트 적용

[파이프라인 설명서](https://github.com/ericsw2727/MLO_3rd_project_nodeverse/blob/92a6458613b6857b0256d4c2262da85055423233/pipeline/README.md) · [NODEVERSE 프로젝트](../../projects/nodeverse/README.md#kafka--spark-파이프라인)

## 확인할 내용

- [ ] 브로커 1대를 멈춘 상태에서 producer 실험 (min ISR 2 / 3 비교)
- [ ] idempotent producer 설정과 중복 제거의 관계 정리

---

[← 학습 노트 목록](../README.md) &nbsp; · &nbsp; [03 NODEVERSE 프로젝트](../../projects/nodeverse/README.md) &nbsp; · &nbsp; [포트폴리오](../../README.md)
