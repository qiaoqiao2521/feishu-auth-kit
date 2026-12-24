# 无账号离线体验

[首页](../README.md) · [飞书使用手册](feishu-native-guide.md) · [Telegram HTTP 试点](../examples/chat-sdk/README.md)

在使用真实 bot 或模型之前，先跑这两条互相独立的本地路径。这里只使用公开示例数据和模拟服务；不扫码、不保存真实凭据、不发送平台消息、不调用外部模型。

## 1. 飞书：真实 CLI 单卡输出

```bash
uv sync --frozen --extra dev
uv run --frozen feishu-auth-kit agent run \
  --event-file examples/feishu-event.json \
  --runner echo --echo-prefix "Codex stub"
```

输入为仓库中的 [合成飞书事件](../examples/feishu-event.json)。这条命令实际执行了消息归一化、EchoRunner 和 CardKit 快照生成；不是截图模拟，也不调用 Codex。以下 JSON 为实际运行 stdout 的选字段摘录（不是完整响应）：

```json
{
  "context": {
    "schema": "feishu-auth-kit.message-context.v1",
    "prompt_text": "请回复 OK"
  },
  "result": {
    "runner": "echo",
    "output_text": "Codex stub: 请回复 OK",
    "status": "completed"
  },
  "card": {
    "schema": "feishu-auth-kit.cardkit.single_card.v1",
    "status": "completed",
    "steps": [
      {
        "detail": "Message context normalized",
        "id": "step-1",
        "kind": "status",
        "status": "completed",
        "title": "Message context normalized"
      },
      {
        "detail": "Codex stub: 请回复 OK",
        "id": "step-2",
        "kind": "assistant_message",
        "status": "completed",
        "title": "Assistant response"
      }
    ]
  }
}
```

可检查 context 中的 `prompt_text` 已移除示例 @ 提及，result 为 Echo 文本，card 的两个步骤均为 completed。它只证明本地输出合同，不证明真实飞书卡片送达。

## 2. Telegram：真实 Chat SDK 和模拟 Bot API

Node.js 24 / pnpm 11.25.0。依赖安装需访问包仓库；测试阶段只使用本地模拟 Bot API。

```bash
pnpm install --frozen-lockfile
pnpm test:telegram
```

本次实跑（Node 24.24.0 / pnpm 11.25.0）输出：

```text
Test Files  2 passed (2)
     Tests  40 passed (40)
```

实际 [HTTP 回归](../tests/telegram-server.test.ts) 通过 loopback 运行 SDK 与模拟 API：授权文本 `hello acceptance` 对应模拟 `sendMessage` 的 `Echo: hello acceptance`。无 secret 返回 401，越权用户收到业务拒绝且没有出站 API 调用。另有 [SDK 集成测试](../tests/chat-sdk-integration.test.ts) 检查适配器、回调与内存状态边界。

当前真实 Bot 收发、公网 HTTPS、跨进程恢复及持久业务投递仍未验收，不应把模拟回归当作正式 Telegram 接通。真实部署说明见[独立试点](../examples/chat-sdk/README.md)。

## 本次回归记录

基线 `4ed288d9bf87c65faa95404327726c8e56a97639`；Python 3.12.16，Node 24.24.0，pnpm 11.25.0，锁版本见 [Python](../uv.lock) 与 [TypeScript](../pnpm-lock.yaml)。

```bash
uv sync --frozen --extra dev --extra transport --python 3.12
pnpm install --frozen-lockfile
uv run --frozen --extra dev --extra transport pytest -q
uv run --frozen --extra dev --extra transport ruff check .
# TS 全量回归中的跨语言 token store 测试调用 python3，需让它找到同一虚拟环境。
PATH="$PWD/.venv/bin:$PATH" pnpm test
pnpm test:telegram
pnpm typecheck
pnpm typecheck:chat
pnpm build
pnpm test:package
```

结果：Python 517 项及 37 个 subtests、Ruff 通过；TypeScript 268 项（其中 Telegram/SDK 专项 40 项）、两项类型检查、构建与包入口检查通过。第一次直接执行 TypeScript 全量测试时，跨语言 token store 用例在系统 Python 找不到 requests；改用已安装依赖的虚拟环境 PATH 后重新执行全部 268 项并通过。未修改任何测试或实现，也未连接生产账户。
