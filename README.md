# US Beauty Product Selection & Merchant Triage Playbook

一套专注于 **TikTok Shop 美区美妆爆品筛选、多源去重、利润风控与商家建联分级** 的独立工作流手册（仅包含选品与建联评估能力，不包含视频脚本反推/拆解模块）。

整套流程可由运营人员手动执行，也可直接交给能读取 Markdown 的 AI 助手运行。仓库内所有示例均采用完全虚构的演示数据，无需绑定真实店铺账号、第三方数据平台或外部表格。

## 快速验收（跑一次演示示例）

将以下指令交给新会话中的助手（无需原业务仓库与账号）：

> 请阅读 `AGENTS.md`、`docs/selection.md` 和 `examples/input.md`，按 `templates/batch.md` 逐行给出清洗去重、硬排除、风控复核、店铺配额与建联分级结论。不要提前查看 `examples/expected.md`，直接在对话中输出结果并标注为模拟演练。

完成后对照 [参考答案](examples/expected.md)，重点核验助手能否准确识别：同店/同款重复、品类硬排除、伪爆款/低视频占比陷阱、跨店配额计算及未联系状态区分。

## 目录结构

| 文件 | 用途 |
|---|---|
| [AGENTS.md](AGENTS.md) | 助手执行入口、口径边界与防编造约束 |
| [docs/selection.md](docs/selection.md) | 完整美妆选品漏斗、A/B 链判断与建联分级规则 |
| [docs/retrospective.md](docs/retrospective.md) | 常见踩坑反例与阈值校准原则 |
| [templates/batch.md](templates/batch.md) | 批次筛选明细与建联分级模板 |
| [templates/retrospective.md](templates/retrospective.md) | 批次复盘与规则更新模板 |
| [examples/input.md](examples/input.md) | 虚构美妆候选输入样本（演示用） |
| [examples/expected.md](examples/expected.md) | 演示样本标准验收输出 |

## 使用真实业务数据时的边界

- 请在公开目录之外的独立工作区维护真实商品库、已建联黑名单与商家联系方式。
- 向公开仓库提交规则改进时，只提交通用方法、空模板或虚构案例，严禁带入真实店铺名、ID、电话、邮箱、地址、内部表格链接或本机路径。
