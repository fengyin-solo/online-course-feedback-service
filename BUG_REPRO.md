# BUG_REPRO

## Bug 是什么
请求体带额外 JSON 对象时没有返回 400。

## 如何触发
运行坏请求体相关 handler 测试。

## 错误信息
status = 201, want 400
