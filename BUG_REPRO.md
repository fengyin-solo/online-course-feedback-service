# BUG_REPRO

## Bug 是什么
重复数据没有触发 ErrConflict。

## 如何触发
运行 store/service 重复创建测试。

## 错误信息
duplicate email = <nil>, want ErrConflict
