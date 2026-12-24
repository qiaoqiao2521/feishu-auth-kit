# 许可证与来源核对

[首页](../README.md) · [已记录的上游来源](UPSTREAM-SOURCES.json)

本页是来源核对记录，不是新的许可证或许可授予。

| 已核实记录 | 可得结论 |
| --- | --- |
| [初始提交的 Python 元数据](https://github.com/qiaoqiao2521/feishu-auth-kit/blob/bbfe605/pyproject.toml) 与[当前元数据](../pyproject.toml) 均声明 MIT，作者字段为 Ductor Workspace Agent | 元数据声明存在，但作者字段不是明确的版权声明。全仓的独立许可证原文尚未找到。 |
| [ControlMesh 协议参考提交的 LICENSE](https://github.com/qiaoqiao2521/ControlMesh/blob/8e2c5b95c81a919d140915b539c84d7a65daadcc/LICENSE) | MIT；原文为 Copyright (c) 2025-2026 PleasePrompto。仅证明该参考提交的上游许可。 |
| [openclaw-lark 已检查快照的 LICENSE](https://github.com/larksuite/openclaw-lark/blob/dde0be3680d6fd5443cab426c8f4b3216266346a/LICENSE) | MIT；原文为 Copyright (c) 2026 Lark Technologies Pte. Ltd.。 |
| [同一快照的 FlushController 文件头](https://github.com/larksuite/openclaw-lark/blob/dde0be3680d6fd5443cab426c8f4b3216266346a/src/card/flush-controller.ts) | Copyright (c) 2026 ByteDance Ltd. and/or its affiliates；SPDX-License-Identifier: MIT。不能因根许可证而忽略文件版权声明。 |

[选择性 TypeScript 适配引入提交](https://github.com/qiaoqiao2521/feishu-auth-kit/commit/77cf53d4233d7d9b2ef38481ca4c30f00ca386a4) 未记录被吸收的上游精确 SHA。现有来源清单明确区分检查快照和真实采用快照；不能根据日期猜测。已知导入/参考代码的来源声明不能自动覆盖本仓所有新代码。

因此未擅自生成根目录 `LICENSE`、变更包元数据或将用户名、贡献者昵称写为版权权利人。下一步需核实本仓自有代码权利人、既有 MIT 授权范围及实际复制/改编文件的版权声明，保留适用原文与版权通知，再补充完整根许可证。上游各原文可从表中的固定提交独立检查。
