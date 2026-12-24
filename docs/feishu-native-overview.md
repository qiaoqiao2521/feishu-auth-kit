# 飞书原生模块：能力与边界

[首页](../README.md) · [使用手册](feishu-native-guide.md)

`feishu-auth-kit` 是从 `ControlMesh` 抽取出来的飞书第一方模块仓库，负责认证、
入站消息上下文、runner seam、CardKit 单卡快照，以及
card action -> continuation -> retry contract。

它最初偏 auth/onboarding，现在已经升级为更完整的 Feishu native agent kit。
当前最小验证目标很明确：在树莓派这类已有 Codex CLI 的机器上，先证明它能把飞书
消息归一化、交给本地 runner、再产出单卡运行快照，而不依赖 ControlMesh 主体。

和 ControlMesh 的关系也要说清楚：

- `feishu-auth-kit` 是从 `ControlMesh` 抽出来并持续同步的第一方模块。
- `ControlMesh` 必须包含这套能力作为内置 Feishu native runtime 组成部分。
- 其他宿主也可以单独消费它，而不必复制飞书 auth/runtime 核心逻辑。

## 为什么存在

飞书原生智能体通常会把很多东西缠在一起：

- 从零创建 app / bot
- app scope 检查与授权链接
- 用户 OAuth device flow
- owner policy
- token 持久化
- 飞书入站消息归一化
- 面向 Codex 这类本地 CLI agent 的 runner seam
- CardKit 风格的单卡进度快照
- 批量权限规划
- 缺权限卡片与 continuation
- 授权完成后的 synthetic retry artifact

这个仓库的作用，就是把这些元能力从宿主 runtime 里抽出来，做成一个独立 Python
库和 CLI，同时继续作为 ControlMesh 第一方 Feishu 模块的同步出口。宿主比如
ControlMesh、Claude Code、OpenClaw，或者自定义脚本，都可以复用它，而不是
各自重写一套飞书 auth/native runtime seam。

## 当前能力

| Area | Capability |
|---|---|
| 应用注册 | 官方 Feishu/Lark scan-to-create 新 bot / app 流程 |
| 诊断 | tenant token、app info、已授予 scopes、核心缺失权限 |
| 权限链接 | 构造 app 权限授权链接 |
| 用户认证 | OAuth device authorization 与 poll |
| Token 存储 | 基于文件的 user token 持久化，key 为 `app_id + open_id` |
| Owner policy | 严格 owner-only 或 permissive-if-unknown 校验 |
| Native inbound | 把飞书 IM event 归一化为稳定的消息上下文 envelope |
| Runner seam | `EchoRunner` 与 `CodexCliRunner`，可解析 `codex exec --json` 的最小 lifecycle/tool-step 事件 |
| Native tool selection | 原生工具列表、tool-selection JSON contract、tool-result followup prompt |
| CardKit | 生命周期、tool call/result、warning、final text 的单卡快照模型 |
| Streaming & Throttle | 吸收 `openclaw-lark` 的 `FlushController` 与 `StreamingCardController`，打字机流式输出与 300ms 防抖更新，避免触发飞书限流 |
| Reactions | IM 消息表情交互（`addReaction` / `removeReaction` / `withReactionLifecycle`），支持处理中/成功/失败状态标记 |
| Interactive Dispatcher | CardKit 按钮与回调事件分发器，支持路由、Toast 与原地更新卡片 |
| Card templates | 五套即插即用交互卡模板：执行计划确认、流式打字机、进度跟踪、多选决策、错误重试 |
| Card simulator | 零网络依赖的本地 CLI 卡片沙箱：渲染 CardKit JSON、模拟点击回调、走完整 continuation 合同 |
| Native contract | 独立于宿主 runtime 的 card action -> continuation -> retry request/artifact contract，含幂等去重与 delivered/failed 状态机 |
| Runtime cards | 通用的缺权限卡、device-flow 卡片 payload |
| Orchestration | pending flow registry、scope merge、batch planning、synthetic retry |
| Claude surface | 面向 Claude / tool caller 的轻量 JSON wrapper |

### 上游兼容性更新（2026-10-28）

- 按 OpenClaw 10 月 25 日的修复补齐显式 assistant message 边界，工具调用前的正文可与后续累计快照一起保留。
- 定时卡片更新失败通过 `lastFlushError` 暴露，后续显式更新可恢复；终态投递失败继续向调用方传播。
- Python / TypeScript OAuth 轮询兼容 HTTP 400 的 `authorization_pending` / `slow_down`，到期后停止请求。
- 上游追踪器保留敏感模块的相关性，按破坏性变更、安全和认证行为信号分级；测试文件变更不再仅凭路径升级为 P1。

示例：在 runner 发出新的 assistant message 事件时调用边界 API；工具结果本身不需要写入正文。

```typescript
import { StreamingCardController } from "feishu-auth-kit";

const card = new StreamingCardController({ onFlush: updateExistingCard });
card.startAssistantMessage();
await card.updateAssistantMessage("我先查一下。");
// 工具完成后，runner 开始下一条 assistant message。
card.startAssistantMessage();
await card.updateAssistantMessage("查到了");
await card.updateAssistantMessage("查到了，结果如下。");
await card.complete(); // 保留两条消息的正文
```

`updateContent()` 和 `complete(finalText)` 仍覆盖整张卡片的正文。
本轮上游判断和验证记录见 [2026-10-28 同步记录](upstream-sync-2026-10-28.md)。

### 上轮兼容性更新（2026-10-15）

- TypeScript 交互分发支持 `action.name`、`form_submit.form_name` 和 `formValue`，
  可读取 SDK 直接传入或 webhook envelope 中的 `operator`。
- Python / TypeScript 入站解析支持富文本 `post` 的标题、段落、链接、提及和代码块；
  多行 prompt 保留换行、代码缩进和代码内部的反引号。
- TypeScript 流式卡片在完成、取消或失败时先等待在途更新，再发送最终快照；
  首次终态生效，所有终态调用共享投递结果。
- Python / TypeScript 的 `FeishuApiError` 保留业务错误码、HTTP 状态和日志 ID，
  `21001` 增加访问控制排查提示。

上轮提交、issues、兼容性说明与验证方法见
[2026-10-15 同步记录](upstream-sync-2026-10-15.md)。

## 它不是什么

- 它不是 ControlMesh 本体。
- 它不是完整的飞书 bot framework。
- 基础 auth API 不启动 sender；可选 Python transport 提供持久 HTTPS 发送与 WebSocket 入站。
- 它不是 callback server；宿主提供自己的处理、路由和监督逻辑。
- 它不是 session router 或 conversation store。
- 它不会绕过 Feishu/Lark 平台策略、租户审批、应用审核或发布要求。
- 它不会假装官方飞书流程不存在。
- 它不是要把 `openclaw-lark` 整体克隆进来。

scan-to-create 走的仍然是官方 Feishu/Lark 注册面。它能把 bot/app 从零启动，
但不是任何“非官方后门”。

## 仓库边界

`feishu-auth-kit` 应该负责：

- 从零创建飞书 app 的注册与 auth primitives
- scope inspection、owner policy、token store、continuation、retry artifact
- 飞书 native 入站消息归一化
- 把归一化 turn 交给 Codex 或其他本地 agent 的 runner seam
- 原生工具选择 prompt、selection parser、tool-result followup prompt
- native card action -> continuation -> retry contract
- 保留 tool-step 结构的单卡 runtime 快照

下游宿主应该负责：

- long polling、webhook ingress server、事件订阅 plumbing
- 真正的消息/卡片发送
- callback endpoint 与卡片点击接入
- 长时 session memory 与 routing policy
- transport-specific retry 与生产部署问题

## 可选实时 Transport

Python/Linux 宿主可安装 `.[transport]`，复用已有 CLI profile 的 token provider，
使用持久 operation/UUID 防重复发送、明确的 `pending/sent/unknown/failed` 状态，
以及 owner 私聊/单群结构化 @ ACL。线程回复与原始线程路由字段可显式传递。
现有 Python/TypeScript 认证接口保持兼容。见 [Transport API 与恢复说明](TRANSPORT.md)、
[状态加固与迁移边界](HARDENING.md)和[可审计上游来源](UPSTREAM-SOURCES.json)。
