# FocusLoop Learning Agent Wiki

本 Wiki 将 AG1–AG10 的产品能力映射到当前仓库事实、逐项完善方案、交付顺序和验收证据。

## 文档导航

- [项目功能说明](Project-Features)
- [AG1–AG10 逐功能完善方案](Agent-Feature-Completion-Plan)
- [能力现状与实施调度](Delivery-Roadmap)
- [实施进度](Implementation-Progress)
- [Resume 三档与成功指标](Resume-Policy-and-Success)
- [仓库架构文档](https://github.com/nianpingy-cpu/focusloop/blob/main/docs/architecture.md)
- [测试策略](https://github.com/nianpingy-cpu/focusloop/blob/main/docs/testing.md)
- [隐私边界](https://github.com/nianpingy-cpu/focusloop/blob/main/docs/privacy.md)

## 交付原则

- 以端到端闭环和可验证证据判断功能是否完成。
- 每个功能先完善方案，再按依赖顺序实施。
- 每次功能合并同步更新状态、证据、已知限制和验收结果。
- AG4 的结构性写入等待 AG8 confirmation/idempotency；AG6 等待 AG7 preference inspection/delete。

## 当前里程碑

AG2 Phase 1 的确定性救援闭环已经完成：六类原因路由、本地微步骤、accept/dismiss/continue、5 分钟成功指标、Dashboard 和 AG10 场景均已接通。AG4 任务改写与 AG8 工具合同仍未开放；桌面 E2E 已编写，但当前受 Electron/Playwright 启动参数兼容问题阻塞。
