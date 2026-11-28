## Open Source Contribution

**Spring Batch** PR 8건, **Orca** PR 1건 머지

- 전체 활동 내역 (이슈 + PR) : [Spring Batch](https://github.com/spring-projects/spring-batch/issues?q=author%3AKMGeon) · [Orca](https://github.com/stablyai/orca/issues?q=author%3AKMGeon)

### [Spring Batch](https://github.com/spring-projects/spring-batch/issues?q=author%3AKMGeon)

| PR | 이슈 | 내용 | 머지 |
|---|---|---|---|
| [#5248](https://github.com/spring-projects/spring-batch/pull/5248) | [#5210](https://github.com/spring-projects/spring-batch/issues/5210), [#5247](https://github.com/spring-projects/spring-batch/issues/5247) | Chunk scan 모드에서 같은 트랜잭션 안에서 재스캔해 생기던 중복 write, rollbackCount 오류 수정 | [`b24a85e`](https://github.com/spring-projects/spring-batch/commit/b24a85e) 2026.03 |
| [#5189](https://github.com/spring-projects/spring-batch/pull/5189) | [#5188](https://github.com/spring-projects/spring-batch/issues/5188) | 병렬 청크 처리 시 `StepContribution` 카운터 race condition 수정 | [`cc06132`](https://github.com/spring-projects/spring-batch/commit/cc06132) 2026.01 |
| [#5239](https://github.com/spring-projects/spring-batch/pull/5239) | [#5238](https://github.com/spring-projects/spring-batch/issues/5238) | `allowStartIfComplete=true`여도 COMPLETED 파티션이 재시작되지 않던 문제 수정 | [`3807cb2`](https://github.com/spring-projects/spring-batch/commit/3807cb2) 2026.06 |
| [#5219](https://github.com/spring-projects/spring-batch/pull/5219) | [#5217](https://github.com/spring-projects/spring-batch/issues/5217) | Graceful shutdown 중 STOPPING 상태 미처리로 생기던 `OptimisticLockingFailureException` 수정 | [`4034f26`](https://github.com/spring-projects/spring-batch/commit/4034f26) 2026.01 |
| [#5221](https://github.com/spring-projects/spring-batch/pull/5221) | [#5220](https://github.com/spring-projects/spring-batch/issues/5220) | `MongoStepExecutionDao.countStepExecutions()`가 stepName 필터를 무시하던 버그 수정 | [`fe421d0`](https://github.com/spring-projects/spring-batch/commit/fe421d0) 2026.01 |
| [#5050](https://github.com/spring-projects/spring-batch/pull/5050) | [#5049](https://github.com/spring-projects/spring-batch/issues/5049) | `JobParameter` 생성자가 name 대신 value를 두 번 검증하던 버그 수정 | [`d6ce9f6`](https://github.com/spring-projects/spring-batch/commit/d6ce9f6) 2025.10 |
| [#5052](https://github.com/spring-projects/spring-batch/pull/5052) | [#5051](https://github.com/spring-projects/spring-batch/issues/5051) | `JobOperatorTestUtils` 생성자 오류 메시지 수정 | [`b848638`](https://github.com/spring-projects/spring-batch/commit/b848638) 2025.10 |
| [#5327](https://github.com/spring-projects/spring-batch/pull/5327) | - | Groovy 5.1.2 의존성 업데이트 | [`264e102`](https://github.com/spring-projects/spring-batch/commit/264e102) 2026.09 |

> Spring Batch는 메인테이너가 rebase 후 직접 머지해서 PR 상태가 Closed로 보임. 실제 반영은 머지 커밋 링크로 확인 가능.

### [Orca](https://github.com/stablyai/orca/issues?q=author%3AKMGeon)

| PR | 이슈 | 내용 | 머지 |
|---|---|---|---|
| [#5578](https://github.com/stablyai/orca/pull/5578) | [#5577](https://github.com/stablyai/orca/issues/5577) | File Explorer 파일 목록이 길 때 트리가 스크롤되지 않던 버그 수정 | [`f4f6fb6`](https://github.com/stablyai/orca/commit/f4f6fb6) 2026.06 |
