# Changelog

All notable changes to this personal fork of Oink will be documented in this file.

## [v0.3.8] - 2026-12-21

### 修复
- 修复 macOS 远程拖拽在系统返回零 `MouseEventDelta` 时无响应的问题：当连续检测到有效未加速位移但拖拽增量恒为 0 时自动回退至未加速位移，并在恢复真实增量后立即退出回退。
- 修复 macOS File Provider 异常时触发约 12ms 高频写盘死循环的问题：改为状态变化时才通知、仅在进入可用态或配置变更时触发清理，并为失败的 placeholder 回收增加指数退避（2s–300s）与最大重试上限（8 次）。
