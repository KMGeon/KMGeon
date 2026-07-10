## Open Source Contribution

### spring-batch
- [#5248](https://github.com/spring-projects/spring-batch/pull/5248) - Chunk scan 모드에서 chunk 재스캔으로 발생하는 중복 write 및 rollbackCount 오류 수정
- [#5188](https://github.com/spring-projects/spring-batch/issues/5188) - 병렬 청크 처리 시 `StepContribution` race condition 수정
- [#5220](https://github.com/spring-projects/spring-batch/issues/5220) - `MongoStepExecutionDao`의 `startLimit` 미동작 버그 수정
- [#5239](https://github.com/spring-projects/spring-batch/pull/5239) - `allowStartIfComplete=true`에서 COMPLETED 파티션 재시작 버그 수정
- [#5050](https://github.com/spring-projects/spring-batch/pull/5050), [#5052](https://github.com/spring-projects/spring-batch/pull/5052) - `JobParameter`, `JobOperatorTestUtils` 검증 및 오류 메시지 개선

### Orca
- [#5578](https://github.com/stablyai/orca/pull/5578) - File Explorer에서 파일 목록이 많을 때 트리가 스크롤되지 않는 버그 수정
