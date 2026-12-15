# 开发与配置

本指南说明插件的代码结构、可配置项和验证方法。安装、登录与日常使用见 [README](../README.md)，发版见 [维护与发布](RELEASING.md)。

## 开发环境

推荐使用 Node.js 24 与 npm。`package.json` 声明 Node.js `>=20`，但浏览器登录依赖全局 `WebSocket`，较旧 Node.js 运行环境可能需要额外支持；开发与发布统一使用 Node.js 24 更容易复现。

这是直接执行的 ESM 项目，没有编译步骤，也没有需要安装的第三方运行时依赖。当前仓库未提交依赖锁文件，因此不要把 `npm ci` 当作必需步骤。

```bash
git clone https://github.com/YisRime/magpie-plugin-penguin-go.git
cd magpie-plugin-penguin-go
npm test
npm pack --dry-run
```

Magpie 使用 Bun 加载插件，并提供宿主的供应商适配能力。Node.js 下的单元测试通过，不等于已经验证所有宿主版本的实际登录行为。

## 目录结构

| 路径 | 职责 |
| --- | --- |
| `index.mjs` | 插件入口；配置供应商、登录方式、续期、用量、签到及请求转发 |
| `lib/api.mjs` | Penguin Go 面板接口、密钥读取与创建、模型规格及余额换算 |
| `lib/browser.mjs` | 浏览器检测、独立配置目录、CDP 会话读取与进程清理 |
| `lib/qying-auth.mjs` | 认证中心 OAuth、Cookie 管理、静默续期与邮箱登录内部实现 |
| `lib/mailpool.mjs` | 内置邮箱服务适配、验证码提取与历史邮件过滤 |
| `lib/mmsp.mjs` | Chat Completions 与 MMSP 请求、响应和工具调用转换 |
| `lib/google-schema.mjs` | Gemini 工具参数 Schema 转换与引用检查 |
| `lib/h2-transport.mjs` | 持久 HTTP/2 连接、流读取、中断及 `fetch` 回退 |
| `test/` | 使用模拟响应与本地传输测试的 Node.js 测试 |
| `.github/workflows/publish.yml` | 标签发布与手动预检 |

npm 入口导出一个具名函数：

```js
export const PenguinGoPlugin = async (input = {}, options = {}) => {
  // 返回宿主使用的 hooks
}
```

入口不应导出额外的辅助函数：宿主可能遍历所有导出函数并将它们分别当成插件。需要复用或测试的实现放在 `lib/`，测试通过仓库相对路径导入。

## 插件选项

宿主把插件选项作为工厂函数的第二个参数传入。Magpie 可在插件的选项编辑器中填写 JSON，也可以使用命令行，例如关闭 HTTP/2：

```bash
magpie plugin options magpie-plugin-penguin-go '{"http2":false}'
```

修改后确认插件宿主已按新的选项重载。不要把 JavaScript 函数写进 JSON 选项。

| 选项 | 默认值 | 用途 |
| --- | --- | --- |
| `origin` | `https://go.penguin.ooo` | Penguin Go 面板地址，也是默认 MMSP 地址的来源 |
| `mmspBase` | `${origin}/api/v1` | 模型查询和 MMSP `/stream` 的基地址 |
| `http2` | 自动选择 | 设为 `false` 时，面板与 MMSP 请求使用宿主 `fetch` 路径 |
| `inviteCode` | 空 | 显式传入的邀请码，或带 `invite` 查询参数的链接；默认不绑定任何邀请码 |
| `mailSources` | `["mail.tm", "shiroteam"]` | 内部邮箱登录流程申请邮箱时的首选来源；已有邮箱恢复优先使用保存的邮箱状态 |

`origin`、`mmspBase` 会尝试按 URL 解析并去掉末尾斜杠；无法解析时回退到默认值。更改站点地址并不意味着其他站点实现了相同接口。

浏览器不通过上述 JSON 选择。需要指定可执行文件时，在启动宿主前设置环境变量 `PENGUIN_GO_BROWSER` 为文件的完整路径，并重启宿主。此变量不会把独立会话登录变成复用系统默认浏览器。

### 仅供 JavaScript 调用和测试的注入项

| 选项 | 作用 |
| --- | --- |
| `fetchImpl` | 替换主传输层的面板与 MMSP 请求实现；显式注入时不走内部 HTTP/2 |
| `loginWithMailpoolImpl` | 替换邮箱重登内部实现 |
| `silentOAuthRefreshImpl` | 替换静默 OAuth 续期内部实现 |

这些值必须是函数。浏览器启动与认证模块自身的网络行为不因设置主传输层 `fetchImpl` 而全部被替换；相关测试应同时注入相应的认证实现。

## 宿主钩子

| 钩子 | 作用 |
| --- | --- |
| `config` | 注册 `penguin-go`、`@ai-sdk/openai-compatible`、基地址与种子模型 |
| `auth.methods` | 提供浏览器、Cookie 和 API Key 三种登录方式 |
| `auth.loader` | 读取当前账号密钥，提供基地址和请求转换 `fetch` |
| `auth.refresh` | 尝试恢复网页会话，必要时重新获取可用密钥 |
| `auth.usage` | 查询网页会话、余额、Google 额度与签到状态 |
| `auth.checkin` | 获取 CSRF Token 并执行每日签到 |
| `provider.models` | 使用当前账号的 API Key 查询可用对话模型 |

默认账号并发上限为 6。Magpie 中用户在供应商上设置的上限优先，实际额度与上游并发限制仍可能更低。

续期提前量 `refreshLead` 为 6 小时。插件优先使用保存的认证中心 Cookie 静默续期，其次尝试已有邮箱登录；没有这些信息时只能验证现有网页会话。无法恢复的过期会话需要用户重新登录。用量和签到遇到 HTTP 401 时，在具备恢复信息的情况下会尝试恢复一次并重试。

登录状态可能包含 `key` / `access`、网页会话 `metadata.panelCookie`、认证中心 `metadata.authCookie`，以及兼容旧账号的邮箱来源和邮箱句柄。宿主负责持久化这些信息，排错时不要把完整认证对象写入日志或提交到仓库。

浏览器、Cookie 登录还会尝试确认面板活动奖励。活动确认失败不会单独阻断后续会话校验；API Key 则优先使用用户显式填写的值，再尝试复制已有密钥或创建专用密钥。

## 请求与响应

1. `auth.loader.fetch` 拦截路径以 `/chat/completions` 结尾的请求；其他请求交给传输层。
2. 校验当前密钥、JSON 请求体、`model` 和非空 `messages`。客户端输入不合法时返回 HTTP 400，缺少密钥时返回 HTTP 401。
3. 将消息、工具定义、工具结果、推理档位及适用的采样参数转成 MMSP，请求 `${mmspBase}/stream`。
4. 根据 `stream` 返回 OpenAI SSE 或聚合后的 JSON；未显式关闭流式时默认采用流式输出。
5. 尽可能保留上游 HTTP / SSE 错误的状态、类型和代码，转发可用的 `Retry-After`；连接上游失败时返回 HTTP 502。

MMSP 对部分思考模型的 `max_tokens` 同时计算思考和回答。客户端显式给出过小预算时，转换层可能把它提高到 1024；没有传入预算时不主动补充。模型支持的 `temperature` 和思考档位由转换层及模型规格共同决定，不保证任意 OpenAI 参数都能直接映射。

Gemini 工具参数会展开本地引用，转换部分联合类型、枚举与边界约束，并拒绝外部、缺失或循环引用。其他模型使用通用的工具参数规范化路径。

工具与思考签名缓存仅保存在当前进程中，每个缓存最多 512 项，重启后不保留。该机制帮助同一进程内的多轮调用恢复上游要求的 `fidelity`，不构成跨进程会话存储。

HTTP/2 传输层会复用连接，响应头到达前的传输失败可回退到 `fetch`。客户端取消与响应头已经到达后的流错误不会因此自动重发请求。主入口在检测到全局 `fetch` 被替换或显式注入请求实现时会停用内部 HTTP/2；排查代理兼容问题时可以明确设置 `http2: false`。

## 验证

运行全部现有测试：

```bash
npm test
```

也可以只验证相关模块：

```bash
node --test test/mmsp.test.mjs
node --test test/google-schema.test.mjs
node --test test/h2-transport.test.mjs
node --test test/auto-register.test.mjs
```

| 测试文件 | 主要覆盖 |
| --- | --- |
| `mmsp.test.mjs` | 消息与工具转换、流式及非流式响应、错误透传、额度展示和面板接口 |
| `google-schema.test.mjs` | Gemini Schema 规范化、引用错误与 HTTP 400 |
| `h2-transport.test.mjs` | HTTP/2 会话复用、失败回退、中断与请求体读取 |
| `auto-register.test.mjs` | 内部邮箱与 OAuth 模拟、三种公开登录方式、显式邀请码和会话恢复 |

这些测试不要求真实 Penguin Go 账号，也不证明实际浏览器登录已经完成。修改认证或宿主交互后，还应在单独的宿主测试配置和自己的账号下，检查相关登录方式、模型列表、一个小对话、用量、签到或取消流程；按改动范围选择验证项目。

发布前还要执行：

```bash
git diff --check
npm pack --dry-run
```

检查发布文件包含入口、所有 `lib/` 模块、图标、许可证、README、版本记录及本指南，不包含测试、开发缓存或账号文件。维护者新增文档后，应同时检查相对链接和 `package.json` 的发布白名单。
