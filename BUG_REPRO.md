# Bug reproduction

## Bug

学生查看已开始考试时会混入另一个考试范围的题目快照。

## Trigger

在项目根目录执行：

```bash
go test ./internal/application -run ^TestStartedAttemptUsesFrozenSnapshot$ -count=1
```

## Error

目标测试失败；Bugfix 基线连续运行 20 次均失败，Gold 修复后连续 20 次通过。
