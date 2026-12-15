# 维护与发布

本仓库通过 GitHub Actions 和 npm Trusted Publishing 发布 `magpie-plugin-penguin-go`。完整使用说明见 [README](../README.md)，代码结构和测试说明见 [开发与配置](DEVELOPMENT.md)。

## 发布流程

1. 完成代码、文档和版本记录，运行相关测试及打包预检。
2. 在 `main` 提交改动，生成与 `package.json` 版本一致的版本标签。
3. 将提交和标签推送到 `YisRime/magpie-plugin-penguin-go`。
4. GitHub Actions 校验版本、提交归属、语法和打包内容，通过 OIDC 向 npm 直接发布。
5. 检查 Actions 结果与 npm registry 中的版本、包内容和来源证明。

日常发布不要求在本机执行 `npm login`，也不需要给仓库配置长期 `NPM_TOKEN`。npm Trusted Publisher 授权的是指定的 CI 工作流，本机 `npm whoami` 失败不能用于判断该工作流的 OIDC 权限。

## 一次性授权

在 [npm 包设置](https://www.npmjs.com/package/magpie-plugin-penguin-go/access)中添加 **Trusted Publisher → GitHub Actions**：

| 字段 | 值 |
| --- | --- |
| Organization or user | `YisRime` |
| Repository | `magpie-plugin-penguin-go` |
| Workflow filename | `publish.yml` |
| Environment name | 留空 |
| Allowed actions | 启用 **Allow npm publish** |

工作流文件名只填 `publish.yml`，不填 `.github/workflows/` 路径。当前工作流没有使用 GitHub environment，因此 npm 侧也应留空。

新建连接默认允许暂存发布，但本仓库使用直接发布命令 `npm publish --access public`，所以必须勾选 **Allow npm publish**。

授权创建后，必须在 **2 天内完成首次成功发布**。过期且未验证的连接需要在 npm 删除并重新创建。之后如需变更仓库或工作流等固定字段，也需重新创建对应连接。具体要求以 [npm Trusted Publishing 文档](https://docs.npmjs.com/trusted-publishers/)为准。

GitHub Actions 应启用。当前工作流使用 GitHub 托管的 Ubuntu runner、Node.js 24、`contents: read` 和 `id-token: write`；npm 至少需要 `11.5.1`，受支持的 Node.js 至少为 `22.14.0`。不要去掉 OIDC 权限或随意改名工作流文件。

## 发布前检查

在仓库的 `main` 分支工作区执行：

```bash
git status -sb
npm test
git diff --check
npm pack --dry-run
```

确认以下内容：

- 版本记录反映这次实际变化，用户说明与当前代码一致。
- 现有相关测试通过，新增功能需要的人工验证已经记录。
- `package.json` 的 `files` 白名单包含入口、`lib/`、图标、许可证和全部发布文档。
- `.pi/`、测试文件、临时压缩包及账号配置没有被提交或发布。
- 新版本尚未发布到 npm，同名标签也没有在远端被占用。

`npm pack --dry-run` 只预览发布文件，不创建版本提交。**`npm version` 不支持用 `--dry-run` 进行安全的只读演练**；需要只检查版本时，读取 `package.json`、执行 `npm view` 或运行工作流手动预检。

本项目没有构建步骤和依赖锁文件；工作流直接检查源文件并打包。仅修改文档时也应检查相对链接及 npm 包中的文档文件。

## 日常补丁发布

先把实现、文档和版本记录提交到 `main`，确保已跟踪文件没有未提交改动，再执行：

```bash
npm run release:patch
```

脚本实际执行：

```bash
npm version patch
git push origin main --follow-tags
```

它会递增补丁版本、创建版本提交和带注释的 `v版本号` 标签，然后推送 `main` 与可达的带注释标签。例如 `1.0.0` 会变为 `1.0.1`。

不要重复执行脚本来重试一次推送：如果版本提交和标签已经在本地生成，重复运行会再次递增版本。先检查 `git log -1`、`git status` 和 `git tag --list`，确认卡在了哪个步骤。

## 次版本或主版本

补充相应的变更记录并提交后，可以显式选择版本类型：

```bash
npm version minor
```

主版本使用 `npm version major`；需要精确版本时使用 `npm version <版本号>`。例如，从 `0.x` 发布首个稳定版可以使用 `npm version 1.0.0`，但不能对已经是 `1.0.0` 的工作区重复运行同一命令。

随后推送 `main` 与**本次生成的准确标签**，例如：

```bash
git push origin main
git push origin refs/tags/v1.0.0
```

把示例中的标签换成本次实际版本。先推送主分支，确保版本提交属于远端 `main` 的历史，再推送标签。无需把所有本地历史标签一起推送。

也可以把版本号与改动一起提交，再手动创建同版本的带注释标签；无论哪种方式，标签指向的提交中必须已经包含正确的 `package.json`、文档和入口文件。

## 工作流会做什么

[Publish to npm](https://github.com/YisRime/magpie-plugin-penguin-go/actions/workflows/publish.yml) 的触发方式：

| 触发方式 | 行为 |
| --- | --- |
| 推送符合 `v[0-9]*` 的标签 | 校验、预检并执行 npm 公开发布 |
| Actions 页面选择 **Run workflow** | 仅校验和打包预检，不执行发布 |
| 仅推送 `main` | 不触发该发布工作流 |

校验包括包名必须为 `magpie-plugin-penguin-go`、版本为三段稳定版本号、推送标签必须等于 `v${package.json.version}`，以及该提交属于 `origin/main` 的历史。`v1.0.0-beta.1` 之类的预发布版本不符合当前规则。

随后检查 `index.mjs` 和所有 `lib/*.mjs` 的 JavaScript 语法，运行 `npm pack --dry-run`。当前工作流不自动执行单元测试，因此维护者仍需在发布前运行 `npm test`。

只有标签推送事件才执行 `npm publish --access public`，默认发布到 npm 的 `latest` 标签。工作流不会自动创建 GitHub Release 页面。

## 验证发布

先打开对应标签触发的 Actions 运行，确认最终结论为成功，并查看发布步骤没有被跳过。手动预检成功不能证明 npm 发布权限已经可用。

然后查询 registry：

```bash
npm view magpie-plugin-penguin-go version
npm view magpie-plugin-penguin-go@1.0.0 version dist.tarball dist.integrity dist.attestations --json
```

将第二条命令中的版本替换为本次版本。确认包版本存在、`latest` 指向预期版本，并且包内容与本次提交一致。公开 GitHub 仓库的可信发布通常会自动生成 npm provenance，可在 npm 页面或 `dist.attestations` 中查看。

需要核对实际发布文件时，可以在临时目录下载指定版本的 npm tarball，查看文件清单并比对 `package.json`、文档和源码；不要覆盖开发工作区中的文件。

发布成功后，用户可按完整包名安装。npm 搜索索引和 Magpie 缓存可能稍后更新，不能只用搜索结果判断发布是否成功。

## 失败处理

| 现象 | 排查或处理 |
| --- | --- |
| 没有新的 Actions 运行 | 检查推送的是版本标签，工作流是否启用，以及仓库是否为授权目标 |
| 标签与版本校验失败 | 核对该标签提交里的 `package.json`，修正版本与标签的对应关系后再发布 |
| 提交不属于 `origin/main` | 先将正确的提交推送到 `main`，再重新运行对应工作流 |
| npm 返回 E401 / E403 / E404 等发布错误 | 检查包、仓库、工作流文件名、OIDC 权限、直接发布权限及授权是否过期；结合完整错误判断原因 |
| npm 提示该版本已存在 | 先查询 registry；成功发布的版本不能被覆盖，应修复问题后发布更高版本 |
| 本地 `npm version` 提示标签已存在 | 检查标签指向和版本状态，确认是否曾经生成过版本；不要盲目再次递增或修改远端标签 |
| 推送失败但本地已有版本提交 | 先解决推送问题，再推送现有提交和准确标签；不要重新执行版本递增命令 |
| 文档缺失或链接失效 | 检查 `files` 白名单和 `npm pack --dry-run`，以新版本发布修复 |

远端标签已经用于发布后，应保留它与发布内容的对应关系。若错误版本已公开，使用新的版本修复，并在版本记录中解释变化。

## 相关文档

- [npm Trusted Publishing](https://docs.npmjs.com/trusted-publishers/)
- [npm publish](https://docs.npmjs.com/cli/v12/commands/npm-publish/)
- [Magpie 插件发布与发现](https://usemagpie.ai/docs/zh/plugins#publish)
