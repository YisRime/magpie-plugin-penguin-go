# magpie-plugin-penguin-go

Agent2API / Magpie 的 **Penguin Go**（`https://go.penguin.ooo`）独立脚本插件。

## 功能

- **MMSP ↔ OpenAI 协议转换**：在 `auth.loader.fetch` 内自动将 OpenAI Chat Completions 请求转换为 Penguin Go 的 MMSP（`POST /api/v1/stream`），并实时还原 SSE 流与非流式响应（含 `reasoning_content`、`tool_calls`，以及 Gemini `thought_signature` / DeepSeek `encrypted_content` `fidelity` 缓存回放）。
- **Gemini 工具参数兼容转换**（`lib/google-schema.mjs`，仅对 `gemini-*` 模型生效）：展开本地 `$ref` 并移除 `$defs` / `definitions`；消除 `type` + `anyOf` 共存冲突；`oneOf` → `anyOf`、数组型 `type` → `nullable` / `anyOf`、`const` → `enum` 或说明；非字符串 `enum` 写入 `description`；`exclusiveMinimum/Maximum` 只转 `minimum`/`maximum`（不生成 Google 拒绝的 `not`/`allOf`）。外部引用、缺失引用与循环引用抛明确错误并由插件返回 HTTP 400。
- **三种登录方式**（已屏蔽临时邮箱一键建号渠道）：
  1. **浏览器登录（推荐）**：无需手动选择，自动检测本机浏览器，优先使用 Chrome，其次 Edge，最后尝试 Chromium。使用独立临时配置目录打开 `https://go.penguin.ooo/login`，完成登录/OAuth 后自动捕获网页会话 Cookie 并读取或创建可用的 `ep_` API Key。
  2. **网页 Cookie 登录**：粘贴已登录页面的 Cookie 字符串，支持自动读取/创建 `ep_` API Key，完整解锁余额与签到。
  3. **API Key 登录**：直接粘贴 `ep_...` 密钥接入对话与模型列表。
- **Token 自动续期**：
  - 接入 `auth.refresh` 与 `refreshLead`，支持 `qying.site` `authCookie` 静默 SSO 续期、邮箱池重收验证码重登（自动过滤历史旧信），以及 `usage` / `checkin` 遇到 `401` 时的会话与 `ep_` 密钥自愈。
- **余额与每日签到**：
  - `auth.usage`：查询通用余额、`Google` 专用额度与今日签到状态。
  - `auth.checkin`：自动获取 CSRF Token 并触发 `POST /api/me/daily-checkin`。
- **模型目录**：从 `GET /api/v1/models` 动态同步可用对话模型，结合 `@prismshadow/mmsp` 官方规格补齐上下文长度、视觉输入与推理档位。
## 本地安装

把 `magpie-plugin-penguin-go-0.1.0.tgz` 发给对方，对方拿到后保存到本地（例如 `D:\\magpie-plugin-penguin-go-0.1.0.tgz`）：

1. 打开 **Agent2API → 插件 → 安装插件 / 在线地址或本地路径**；
2. 填入 `file:D:/magpie-plugin-penguin-go-0.1.0.tgz`（或直接把 `.tgz` 路径粘贴进去，带不带 `file:` 前缀都可以）；
3. 在弹出的信任确认框点击确认安装即可使用，**不包含任何个人账号或密钥**。

> 如果是整包文件夹（或对方解压了 `.zip`），同样填入 `file:<解压后的文件夹路径>`（目录内需有 `package.json`）即可。

## 自动发布到 npm

仓库的 `.github/workflows/publish.yml` 会在推送 `v版本号` 标签时自动发布。
使用 GitHub Actions OIDC / npm Trusted Publishing，无需配置 `NPM_TOKEN`。

### 首次设置

1. 打开 [npm 包设置](https://www.npmjs.com/package/magpie-plugin-penguin-go/access)，
   在 **Trusted Publisher** 中添加 **GitHub Actions**，填写：

   | 字段 | 值 |
   | --- | --- |
   | Organization or user | `YisRime` |
   | Repository | `magpie-plugin-penguin-go` |
   | Workflow filename | `publish.yml` |
   | Environment name | 留空 |
   | Allowed actions | 启用 **Allow npm publish** |

   工作流文件名只填 `publish.yml`。启用直接发布权限后，每次发版无需再批准暂存包。
2. 如果 GitHub 仓库的 **Actions** 页面提示 fork 的工作流未启用，先启用工作流。
3. 新建 Trusted Publisher 后，需在 **2 天内完成首次成功发布**以验证授权；
   如果未验证便过期，需删除该授权并重新创建。

### 发布新版本

在 `main` 分支提交完代码、确认工作区干净后，运行：

```bash
npm run release:patch
```

该命令会递增补丁版本、生成版本提交和 `v版本号` 标签，并将提交与标签推送到 GitHub。
例如当前版本为 `0.1.10` 时，将生成 `v0.1.11`，触发自动发布。
如需升级次版本或主版本，可以分别使用 `npm version minor` 或 `npm version major`，
再执行 `git push origin main --follow-tags`。

工作流会确认标签与 `package.json` 的版本一致、提交属于 `main` 的历史，
检查 JavaScript 语法并预览打包内容，然后向 npm 发布公开包。
同一版本只能发布一次，请每次使用新版本和新标签。

也可以在 GitHub **Actions → Publish to npm → Run workflow** 手动运行预检。
手动运行只检查配置和打包，不会发布到 npm。

## 本地测试

```bash
node --test
```
