# Bug reproduction

## Bug

同一交卷请求并发重试会重复计分并生成多个提交 ID。

## Trigger

在项目根目录执行：

```bash
go test ./internal/application -run ^TestSubmitScoresExactlyOnce$ -count=1
```

## Error

目标测试失败；Bugfix 基线连续运行 20 次均失败，Gold 修复后连续 20 次通过。
