# 飞书原生模块：开发与使用手册

[首页](../README.md) · [模块能力与边界](feishu-native-overview.md)

以下命令均从仓库根目录运行；示例占位符不是可用凭据。离线示例无需真实账号；需要官方授权的命令另行执行。

## 开发安装

### TypeScript / Node.js

```bash
pnpm install
pnpm run build
pnpm test
pnpm run typecheck
```

运行 CLI：

```bash
./dist/cli.js setup
# 或通过 pnpm link -g / npm link 在系统 PATH 中提供 feishu-auth-kit
```

### Python

```bash
uv sync --extra dev
uv run pytest -q
uv run ruff check .
```

运行 CLI：

```bash
uv run feishu-auth-kit setup
```

## 从零创建应用

这是 OpenClaw 风格的 first mile：用户扫码官方 Feishu/Lark QR 流程，kit 返回
宿主 runtime 可以保存的 app credentials。

```bash
feishu-auth-kit register scan-create --no-poll --json
```

输出包含：

- `qr_url`
- `device_code`
- `user_code`
- `interval`
- `expires_in`

After the user scans:

```bash
feishu-auth-kit register poll \
  --device-code dev_xxx \
  --interval 5 \
  --expires-in 600 \
  --poll-timeout 120 \
  --json
```

轮询成功时返回：

- `app_id`
- `app_secret`
- `domain`
- `open_id` when available

一条命令跑完的形式：

```bash
feishu-auth-kit register scan-create \
  --poll-timeout 180 \
  --write-env-file ./.feishu-auth.env \
  --json
```

`--write-env-file` writes local env-style values such as `FEISHU_APP_ID` and
`FEISHU_APP_SECRET`. It does not mutate your shell globally.

## 已有应用诊断

如果宿主已经有 `app_id` 和 `app_secret`，kit 可以围绕这个 app 做校验和规划。

```bash
feishu-auth-kit doctor \
  --app-id cli_xxx \
  --app-secret yyy \
  --brand feishu
```

也支持环境变量：

```bash
export FEISHU_APP_ID=cli_xxx
export FEISHU_APP_SECRET=yyy
export FEISHU_BRAND=feishu
```

For global Lark tenants, use `--brand lark`.

## Token 持久化

用户 token 通过文件存储，key 为 `app_id + user_open_id`。

默认路径解析：

- `FEISHU_AUTH_KIT_TOKEN_STORE`
- `XDG_DATA_HOME/feishu-auth-kit/user_tokens.json`
- `~/.local/share/feishu-auth-kit/user_tokens.json`

示例：

```bash
feishu-auth-kit tokens save \
  --app-id cli_xxx \
  --user-open-id ou_user \
  --access-token token \
  --refresh-token refresh \
  --scope offline_access

feishu-auth-kit tokens status \
  --app-id cli_xxx \
  --user-open-id ou_user \
  --json

feishu-auth-kit tokens remove \
  --app-id cli_xxx \
  --user-open-id ou_user
```

也可以在登录后直接保存：

```bash
feishu-auth-kit login \
  --app-id cli_xxx \
  --app-secret yyy \
  --scope im:message:readonly \
  --save-user-open-id ou_user
```

## Owner Policy

Owner 检查复用常规的 app-info 查询路径。

```bash
feishu-auth-kit owner-check \
  --app-id cli_xxx \
  --app-secret yyy \
  --current-user-open-id ou_user \
  --mode strict_owner \
  --json
```

模式：

- `strict_owner`: the current user must match the effective app owner.
- `permissive_if_unknown`: continue only when owner metadata is unavailable;
  known mismatches still fail.

## Runtime 卡片与 Continuation

这个 kit 只构造与 messenger 无关的 JSON payload，不自己发卡片。

```bash
feishu-auth-kit runtime permission-card \
  --app-id cli_xxx \
  --scope offline_access \
  --permission-url "https://open.feishu.cn/app/cli_xxx/auth?q=offline_access" \
  --operation-id op_123
```

Then, after a user clicks or says they completed the step:

```bash
feishu-auth-kit runtime continue \
  --operation-id op_123 \
  --action permissions_granted_continue \
  --actor-open-id ou_user
```

Default continuation store:

- `FEISHU_AUTH_KIT_CONTINUATION_STORE`
- `XDG_STATE_HOME/feishu-auth-kit/continuations.json`
- `~/.local/state/feishu-auth-kit/continuations.json`

## 最小 Native Runtime 与 Codex 验证

第一阶段的 native-runtime 目标刻意收得很窄：先证明这个仓库在接入
ControlMesh 之前，就已经能独立作为 Feishu native agent substrate 存在。

1. 把飞书入站消息归一化成稳定 context envelope。
2. 把这个 envelope 交给 runner seam。
3. 产出包含最终文本和可选 tool steps 的单卡快照。

Normalize an inbound Feishu event:

```bash
feishu-auth-kit agent parse-inbound --event-file ./examples/feishu-event.json
```

不用外部 agent 的最小本地 demo：

```bash
feishu-auth-kit agent run \
  --event-file ./examples/feishu-event.json \
  --runner echo \
  --echo-prefix "Codex stub"
```

机器上已安装 Codex CLI 时，可跑最小 Codex-facing demo：

```bash
feishu-auth-kit agent run \
  --event-file ./examples/feishu-event.json \
  --runner codex \
  --model gpt-5.4 \
  --codex-cd .
```

输出是一个 JSON，包含：

- 归一化后的 Feishu message context
- runner request payload
- runner result
- 一个 `feishu-auth-kit.cardkit.single_card.v1` 快照，可供未来的 Feishu card sender 直接消费

如果你想拿到 JSONL 事件流，而不是单个聚合 payload：

```bash
feishu-auth-kit agent run \
  --event-file ./examples/feishu-event.json \
  --runner codex \
  --codex-cd . \
  --emit-events
```

当前最小 Codex 事件语义：

- 生命周期：`start`、`running`、`completed`、`error`
- tool-step seam：`tool_call`、`tool_result`
- 用户可见输出：`assistant_message`
- 非致命日志：`stderr_warning`

这套语义是故意保持最小的。它还没有覆盖 Codex 的所有内部 item type、token 级
stream，也还没有建模多消息多轮 transcript。

## Native Card Action Contract

`feishu-auth-kit` 现在定义了一套独立于 ControlMesh 的 native contract：

- `NativeCardAction`
- `NativeContinuationRecord`
- `NativeRetryRequest`

目标流程是：

1. auth/orchestration 先创建 continuation
2. `agent bind-continuation` 把它升级成 native retry contract
3. 未来的 Feishu sender/callback runtime 把按钮点击转成 `NativeCardAction`
4. `agent action-to-retry` 把这个 action 还原成 retry request 和 synthetic retry artifact

示例：

```bash
feishu-auth-kit agent bind-continuation \
  --operation-id op_123 \
  --text "Please continue the previous operation."

feishu-auth-kit agent action-to-retry \
  --operation-id op_123 \
  --action permissions_granted_continue \
  --actor-open-id ou_user
```

第二条命令会输出：

- 归一化后的 card action
- 已确认的 native continuation record
- 一个 `feishu-auth-kit.native-retry-request.v1`
- 一个 `feishu-auth-kit.synthetic-retry.v1`

基础认证层只构造这些 contract；可选 transport 提供消息传输。像 ControlMesh 这类
宿主 runtime 负责 callback ingress、运行调度与会话管理。


## Card Studio 与本地模拟器

开发交互卡片时不再需要公网 webhook 和真机飞书账号：`card` 命令组提供本地沙箱。

五套模板（`src/card-templates.ts`），按钮 value 一律携带 `operation_id` + `action`，
可直接绑定 native continuation：

| 模板 | 用途 |
|---|---|
| `plan_confirmation` | Agent 执行计划确认卡（批准/驳回，决策锁定） |
| `typewriter` | 长文本流式打字机卡（包装 `StreamingCardController`） |
| `progress_tracking` | 带进度条的状态跟踪卡（步进、取消、汇总） |
| `multi_select` | 多选决策卡（toggle 按钮、最小/最大约束、确认提交） |
| `error_retry` | 错误重试卡（尝试历史、重试/放弃） |

```bash
# 打印模板 JSON（--template 可选单个）
feishu-auth-kit card templates

# 本地渲染并模拟双击竞态：两个回调都打在旧卡上，第二次被幂等保护拦截
feishu-auth-kit card simulate plan_confirmation --click 0,0 --fresh-store

# 模拟投递失败（超时回滚到 waiting，卡片不出现脏状态）
feishu-auth-kit card simulate error_retry --click 0 --delivery-failure --fresh-store

# 交互模式（TTY 下 ↑/↓ 选择按钮，Enter 点击，q 退出）
feishu-auth-kit card simulate multi_select

# 渲染任意 CardKit JSON 文件
feishu-auth-kit card simulate --file examples/my-card.json --click 0
```

模拟器完全离线：渲染走 ANSI 终端输出（`NO_COLOR`/`FORCE_COLOR` 可控），点击会
合成标准 `card.action.trigger` 事件并交给 `InteractiveActionDispatcher`，
返回的 `{toast, card}` 原地更新下一帧。库内 API（`CardSimulator`、
`renderCardJson`、`createTemplateSimulation`）可直接在测试中使用。

## 幂等与投递状态机

`resolveCardActionToRetry` 内置防脏状态保护，网络超时或用户并发点击不会产生
重复 retry：

1. continuation 状态机：`waiting -> confirmed -> delivered`；
   投递失败用 `markRetryFailed` 回滚到 `waiting`（记录 `delivery_failures`），
   卡片回到可点击状态。
2. 一旦 `confirmed`/`delivered`，同一 operation 的后续点击返回
   `duplicate: true` 的原始 resolution，不再生成新的 retry request——
   双击、回调重放、慢传输都安全。
3. 每次确认会把 `resolved_action` / `resolved_retry_request` 存进
   continuation store，重复点击返回的是首次结果，而不是重新计算。

## Auth Orchestration

orchestration 层负责把缺权限和认证失败转换成可复用的宿主动作。

规划一组 scope 请求：

```bash
feishu-auth-kit orchestration plan \
  --requested-scope offline_access,im:message:readonly \
  --app-scope offline_access,im:message:readonly \
  --user-scope offline_access
```

路由一个缺权限事件：

```bash
feishu-auth-kit orchestration route \
  --app-id cli_xxx \
  --error-kind app_scope_missing \
  --required-scope offline_access \
  --user-open-id ou_user \
  --flow-key flow-1 \
  --permission-url "https://open.feishu.cn/app/cli_xxx/auth?q=offline_access"
```

认证完成后构造 retry artifact：

```bash
feishu-auth-kit orchestration retry \
  --operation-id op_123 \
  --text "Please continue the previous operation."
```

校验 device-flow identity：

```bash
feishu-auth-kit orchestration verify-identity \
  --brand feishu \
  --access-token token \
  --expected-open-id ou_user
```

## 最小 Claude Surface

Claude 或其他 tool caller 可以向这个 kit 请求结构化 JSON，再自行渲染或转发。

```bash
feishu-auth-kit claude permission-card \
  --app-id cli_xxx \
  --scope offline_access \
  --permission-url "https://open.feishu.cn/app/cli_xxx/auth?q=offline_access" \
  --operation-id op_123
```

For zero-start onboarding:

```bash
feishu-auth-kit register scan-create --no-poll --json
feishu-auth-kit register poll --device-code dev_xxx --json
```

## Python API

```python
from feishu_auth_kit import (
    AppRegistrationClient,
    ContinuationState,
    DeviceFlowClient,
    FeishuAuthClient,
    FileContinuationStore,
    FileTokenStore,
    build_device_flow_card,
    check_owner_policy,
)
from feishu_auth_kit.scopes import batch_scopes, filter_sensitive_scopes

client = FeishuAuthClient("cli_xxx", "secret", brand="feishu")
app_info = client.get_app_info()
owner = check_owner_policy(app_info, current_user_open_id="ou_owner")
user_scopes = client.get_granted_scopes(token_type="user")
safe_batches = batch_scopes(filter_sensitive_scopes(user_scopes), batch_size=100)

registration = AppRegistrationClient()
begin = registration.begin()
poll = registration.poll(
    begin.device_code,
    interval=begin.interval,
    expires_in=begin.expires_in,
)

device = DeviceFlowClient("cli_xxx", "secret")
authorization = device.request_authorization(safe_batches[0])
card = build_device_flow_card(
    app_id=client.app_id,
    operation_id="op_123",
    authorization=authorization,
)

FileContinuationStore().save(
    ContinuationState(
        operation_id="op_123",
        app_id=client.app_id,
        kind="device_flow_authorization",
        status="waiting",
        payload=card.to_dict()["fields"],
    )
)
FileTokenStore().status(client.app_id, "ou_owner")
```

## 宿主集成契约

宿主 runtime 应该负责：

- message send 或 card render
- webhook 或 long-poll ingress
- callback ingress
- chat / session binding
- 把 retry 注回自己的 orchestrator

`feishu-auth-kit` 应该负责：

- app registration
- app/scope inspection
- owner policy
- user OAuth primitives
- token 与 continuation state
- 入站消息上下文归一化
- 本地 runner seams
- native tool-selection / tool-result prompt contract
- native card action -> continuation -> retry contract
- 单卡 step model
- 权限与认证规划
- synthetic retry artifact

这样的拆分可以保证这个仓库可复用，也能让下游 runtime 对自己的职责边界保持清醒。

## 验证

```bash
uv run ruff check .
uv run pytest -q
```

## English Summary

The repository evaluates existing Chat SDK adapters while retaining the Feishu
package, Python API and CLI. The draft uses direct upstream composition and
offline compatibility tests; it does not add a private channel protocol or Bot
API implementation. Telegram has mocked webhook coverage; the other candidates
have source, package and construction checks only. No live acceptance is claimed.

`feishu-auth-kit` is the extracted first-party Feishu native agent module from
`ControlMesh`. It owns auth/onboarding primitives, inbound message
normalization, runner seams, single-card snapshots, and the native card action
-> continuation -> retry contract.

`ControlMesh` should include it as a bundled Feishu native runtime component,
while other hosts may also consume the same module standalone.

## 微信 iLink 实验入口

[协议来源与接入索引](weixin-ilink-index.md)：新增独立的离线文本协议边界，
不改现有飞书生产链路、不依赖启动 OpenClaw。当前没有扫码登录、网络收发、
媒体或真实账号验收；不能称微信已经接通。

## Slack 连续对话入口（Python）

新增可选的 `feishu-slack-bridge`：已配对的本人 Slack 私聊 → 持久接收账本 →
Paperclip 原生 Agent Chat。同一私聊持续使用同一个 conversation issue，只有显式
`/new` 才切换 generation；执行任务完成不会重置协调会话。原飞书入口保持不变。
未知执行/送达状态只读核对，不盲目重发；只转发绑定来源的成功 run 明确选择的最终评论。

配置、安全边界、运行与故障恢复见 [Slack continuity guide](slack-continuity.md)。
这是独立 Python CLI，不包含 TypeScript Slack API。部署需要已有授权的 Slack app/
凭据和本机 `local_trusted` Paperclip；仓库测试不会触发真实消息或模型调用。
