# Bug reproduction

## Bug

交卷计分中途失败后尝试已标记 submitted，但得分与审计没有提交。

## Trigger

在项目根目录执行：

```bash
go test ./internal/application -run ^TestSubmissionFailureRollsBack$ -count=1
```

## Error

目标测试失败；Bugfix 基线连续运行 20 次均失败，Gold 修复后连续 20 次通过。
