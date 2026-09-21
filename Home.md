# FocusLoop Learning Agent Wiki

本 Wiki 将 AG1–AG10 的产品能力映射到当前仓库事实、逐项完善方案、交付顺序和验收证据。

## 文档导航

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
