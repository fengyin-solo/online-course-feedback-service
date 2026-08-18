# BUG_REPRO

## Bug 是什么
不存在资源的接口返回 500 而不是 404。

## 如何触发
运行 handler/service/store 的 not found 测试。

## 错误信息
status = 500, want 404
