# Bug reproduction

## Bug

成绩事件断线续传会漏掉 completed 终态，统计长期排除已完成考试。

## Trigger

在项目根目录执行：

```bash
go test ./internal/application -run ^TestPendingGradesExcludedFromStats$ -count=1
```

## Error

目标测试失败；Bugfix 基线连续运行 20 次均失败，Gold 修复后连续 20 次通过。
