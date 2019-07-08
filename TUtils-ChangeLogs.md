# TUtils 更新日志

## 最新版

### v1.2
1. `WorkerPool`: 支持子线程主动和父线程通信
2. `onExit`: 支持在程序退出前执行异步函数（通过 `process.exit()` 退出进程的除外）
3. `TextDocument`: 允许 `sourceMap` 的值为 `null`
4. `request`：添加 `response.url`

### v1.1
1. `request`: 修复远程响应错误报文后导致程序阻塞的问题
2. `webSocket`: 修复远程响应错误报文后导致程序阻塞的问题

### v1.0
首次发布，包含 30 个组件