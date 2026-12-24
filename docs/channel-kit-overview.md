# 多平台 Channel SDK 评估

[首页](../README.md) · [准确版本（manifest）](../package.json) · [锁文件](../pnpm-lock.yaml)

本仓库正在评估以现成 Chat SDK 和平台 adapter 组合出多平台 Agent 接入。
维护范围是配置、授权、账户隔离、模型输入边界、版本锁定与兼容验收；
飞书旧包名、Python 导入、CLI 和凭证位置继续保留。

当前优先候选是 [Vercel Chat SDK](https://github.com/vercel/chat)。
跨平台消息、thread、回复和平台连接优先复用它与已有 adapter，
迁移方案不再新增私有 ChannelCore 或 Telegram Bot API 客户端。

| 层次 | 当前处理 |
| --- | --- |
| 统一接口 | 初始评估固定 `4.43.0`，直接组合与离线行为测试通过；当前版本以根目录 manifest 和 lockfile 为准 |
| 飞书 | 旧 API 保留；已审 `@larksuite/vercel-chat-adapter@0.3.0` 与官方 Channel SDK，完成导入、构造和类型兼容检查 |
| QQ Bot | 已审 `@agentor/chat-qq@0.1.1`，完成构造和类型检查；callback 缺签名边界待修复与验收 |
| 微信 iLink | 已审 `chat-adapter-weixin@0.1.4`，完成构造和类型检查；与腾讯当前登录和 ID 类型的差异待处理 |
| 企业微信 | 独立评估三种模式，已审发布包；未纳入运行试点 |
| Satori | 跨语言独立服务的备选，暂未引入；Koishi / NoneBot 等框架也未安装 |

这些候选是开发评估依赖，尚未成为旧飞书生产入口的必需依赖。
除了 Telegram 的模拟 webhook 往返，其余平台的“可导入 / 可构造”不代表已接通。

### 运行现成 SDK 的离线验证

```bash
pnpm install --frozen-lockfile
pnpm test
pnpm typecheck
pnpm typecheck:chat
pnpm build
pnpm test:package
```

[组合示例](../examples/chat-sdk/telegram.mjs) 直接使用上游 `Chat`、
`createTelegramAdapter` 和 `createMemoryState`。现有 [独立 HTTP 试点说明](../examples/chat-sdk/README.md)
提供环境模板、启动、身份检查和显式 webhook 注册命令，以及不依赖凭据的 HTTP 回归。
示例强制 webhook secret、显式 user / chat / topic 授权、每个 bot 独立 state，
并仅将选出的文字与身份字段交给响应函数。启动不轮询、不自动注册 webhook 或部署服务。
文本往返已通过隔离验证；真实 Telegram Bot 收发和跨进程恢复仍未验证。

该示例使用内存状态，未实现持久投递账本；SDK 的去重、排队或重连均不代表 exactly-once。
生产接入仍需核对未知投递、持久状态命名空间、敏感原生标识和真实账号行为。
不应将 SDK Message / raw / 上游异常对象直接送给模型或写入日志。

评估结论与验收层级见 [迁移说明](channel-kit-migration.md)、
[复用矩阵](../protocols/reuse-matrix.md) 和 [飞书职责对照](../protocols/feishu-reuse.md)。
[复用来源锁定](../upstream/reuse-sources.lock.json) 记录确切版本、源码及发布包哈希。
[上游配置](../upstream/targets.json) 现跟踪统一接口、官方通道 SDK 与已核实社区 adapter，
保留六小时周期和原飞书游标键；GitHub watcher 不代替 registry / 官网资料的版本核对。
