# feishu-auth-kit → channel-kit

**让 Agent 接入消息平台，不重复开发认证、权限、消息归一化与交互卡片。**

独立 Python / TypeScript 工具库，最初由 ControlMesh 抽取飞书原生模块，同时评估复用现成 [Vercel Chat SDK](https://github.com/vercel/chat) 与平台 adapter。可以独立消费；旧飞书包名、Python API、CLI、凭证路径仍兼容，不要求宿主迁移。

[快速体验](#快速体验) · [能力与状态](#能力与状态) · [文档导航](#文档导航) · [English Summary](#english-summary)

## 能力与状态

| 路径 | 已有能力与验证边界 |
| --- | --- |
| 飞书原生模块 | 官方 app 注册、权限诊断、OAuth、按 app/user 持久化 token、owner policy、消息归一化、runner、CardKit、continuation / retry；可选 Python/Linux transport。 |
| Telegram | **真实锁定 SDK + 模拟 Bot API 的离线 HTTP 往返**；验证 webhook secret、授权、Echo 回复与去重。真实 Bot 和跨进程恢复未验收。 |
| 飞书 / QQ / 微信 Chat SDK adapter | 发布包、导入、无连接构造、类型兼容检查；未完成真实账号接入。 |
| 企业微信 / Satori | 企业微信仅源码与发布包评估；Satori 是备选方案，未引入。 |
| Slack / 微信 iLink | 独立可选 Python Slack bridge；iLink 仅离线协议实验。详见各自文档，不代表实时收发已验收。 |

新 SDK 仍是开发评估依赖，不是原飞书运行时的强制依赖。当前锁定 `chat`、Telegram adapter 和 memory state `4.48.0`（见 [package.json](package.json) 与 [pnpm-lock.yaml](pnpm-lock.yaml)）。

## 快速体验

从仓库根目录执行，无需真实 Bot token、飞书账号或外部模型；安装依赖需要网络。

**飞书：将示例 IM event 归一化 → Echo runner → 单卡 JSON 快照**

```bash
uv sync --frozen --extra dev
uv run --frozen feishu-auth-kit agent run \
  --event-file examples/feishu-event.json \
  --runner echo --echo-prefix "Codex stub"
```

**Telegram：真实 SDK 的隔离 HTTP 回归**（Node.js 24 / pnpm 11.25.0）

```bash
pnpm install --frozen-lockfile
pnpm test:telegram
```

[实际离线运行记录与复现方法](docs/offline-demo.md)。此路径不扫码、不轮询、不注册公网 webhook、不联系真实 Bot；内存状态不保证跨进程恢复或 exactly-once。

## 文档导航

- **多平台 SDK：** [评估总览](docs/channel-kit-overview.md) · [迁移决定](docs/channel-kit-migration.md) · [Telegram 试点](examples/chat-sdk/README.md) · <a name="运行现成-sdk-的离线验证"></a>[运行现成 SDK 的离线验证](docs/channel-kit-overview.md#运行现成-sdk-的离线验证)
- **飞书原生设计：** [能力总览](docs/feishu-native-overview.md) · [Transport 与恢复](docs/TRANSPORT.md) · <a name="为什么存在"></a>[为什么存在](docs/feishu-native-overview.md#为什么存在) · <a name="当前能力"></a>[当前能力](docs/feishu-native-overview.md#当前能力) · <a name="它不是什么"></a>[它不是什么](docs/feishu-native-overview.md#它不是什么) · <a name="仓库边界"></a>[仓库边界](docs/feishu-native-overview.md#仓库边界) · <a name="可选实时-transport"></a>[可选实时 Transport](docs/feishu-native-overview.md#可选实时-transport)
- **安装与验证：** <a name="开发安装"></a>[开发安装](docs/feishu-native-guide.md#开发安装) · <a name="typescript--nodejs"></a>[TypeScript / Node.js](docs/feishu-native-guide.md#typescript--nodejs) · <a name="python"></a>[Python](docs/feishu-native-guide.md#python) · <a name="验证"></a>[验证](docs/feishu-native-guide.md#验证)
- **应用授权：** <a name="从零创建应用"></a>[从零创建应用](docs/feishu-native-guide.md#从零创建应用) · <a name="已有应用诊断"></a>[已有应用诊断](docs/feishu-native-guide.md#已有应用诊断) · <a name="token-持久化"></a>[Token 持久化](docs/feishu-native-guide.md#token-持久化) · <a name="owner-policy"></a>[Owner Policy](docs/feishu-native-guide.md#owner-policy) · <a name="runtime-卡片与-continuation"></a>[Runtime 卡片与 Continuation](docs/feishu-native-guide.md#runtime-卡片与-continuation) · <a name="auth-orchestration"></a>[Auth Orchestration](docs/feishu-native-guide.md#auth-orchestration)
- **Agent 与交互：** <a name="最小-native-runtime-与-codex-验证"></a>[最小 Native Runtime 与 Codex 验证](docs/feishu-native-guide.md#最小-native-runtime-与-codex-验证) · <a name="native-card-action-contract"></a>[Native Card Action Contract](docs/feishu-native-guide.md#native-card-action-contract) · <a name="card-studio-与本地模拟器"></a>[Card Studio 与本地模拟器](docs/feishu-native-guide.md#card-studio-与本地模拟器) · <a name="幂等与投递状态机"></a>[幂等与投递状态机](docs/feishu-native-guide.md#幂等与投递状态机) · <a name="最小-claude-surface"></a>[最小 Claude Surface](docs/feishu-native-guide.md#最小-claude-surface) · <a name="python-api"></a>[Python API](docs/feishu-native-guide.md#python-api) · <a name="宿主集成契约"></a>[宿主集成契约](docs/feishu-native-guide.md#宿主集成契约)
- **版本与实验：** <a name="上游兼容性更新2026-10-28"></a>[上游兼容性更新（2026-10-28）](docs/feishu-native-overview.md#上游兼容性更新2026-10-28) · <a name="上轮兼容性更新2026-10-15"></a>[上轮兼容性更新（2026-10-15）](docs/feishu-native-overview.md#上轮兼容性更新2026-10-15) · <a name="微信-ilink-实验入口"></a>[微信 iLink 实验入口](docs/feishu-native-guide.md#微信-ilink-实验入口) · <a name="slack-连续对话入口python"></a>[Slack 连续对话入口（Python）](docs/feishu-native-guide.md#slack-连续对话入口python)

[复用矩阵](protocols/reuse-matrix.md) · [飞书职责对照](protocols/feishu-reuse.md) · [上游来源](docs/UPSTREAM-SOURCES.json) · [发布包锁定](upstream/reuse-sources.lock.json) · [Issues](https://github.com/qiaoqiao2521/feishu-auth-kit/issues)

## 生产边界

本库不替代宿主会话路由、长时记忆、平台官方审批或部署。在生产环境中，明确账号、user/chat/topic 授权、持久状态隔离和未知投递的恢复策略；不要将 SDK 的 raw、敏感原生 ID 或上游异常直接交给模型。详见 [迁移决定](docs/channel-kit-migration.md) 与 [状态加固](docs/HARDENING.md)。

许可证：Python 包元数据声明 MIT；仓库级完整许可证及历史选择性适配的版权声明待核对原始权利人和出处。本次文档变更不新增或重授予许可证，见 [许可证核对](docs/license-provenance.md)。

## English Summary

A Feishu-native Python/TypeScript compatibility kit evaluating reusable Chat SDK adapters. The existing Feishu auth, inbound context, runner, cards and continuation contracts remain available. The Telegram pilot has offline HTTP coverage with the real SDK and a mocked provider; live account acceptance and persistent recovery are not claimed.

[Offline demo](docs/offline-demo.md) · [Detailed original English summary](docs/feishu-native-guide.md#english-summary)
