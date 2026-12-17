- 第一次用：看[安装步骤](../docs/使用指南/扩展安装与迁移.md#安装)，装好后点“BiliBuff 设置”。
- 换浏览器：看[备份与迁移](../docs/使用指南/扩展安装与迁移.md#备份与浏览器间迁移)，带上你的规则和记录。
- 想了解整个项目：回[项目首页](../README.md)。
- 想改代码：看[完整开发指南](../docs/开发设计/扩展开发与验收.md)和[文档目录](../docs/README.md)。
- 编写或维护测试：遵循[测试约定](tests/AGENTS.md)，优先验证功能和状态，避免锁定普通界面文案。

## 双商店自动发布

[发布工作流](../.github/workflows/publish-extension.yml)在远端新建形如 `v1.2.3` 的三段数字标签时自动送审。普通分支推送、只改版本号、预发布标签（如 `v1.2.3-beta.1`）均不送审。标签可以指向任意分支的提交，建议在仓库规则中限制谁能创建 `v*` 标签。

### 首次配置

确认仓库已启用 GitHub Actions【自动化工作流】。在[仓库密钥设置](https://github.com/emmm1245/BiliBuff/settings/secrets/actions)中点 **New repository secret**【新建仓库密钥】，逐项添加下表中的六个值。不要将密钥文件放进仓库。

| 名称 | 填写内容 |
| --- | --- |
| `CHROME_PUBLISHER_ID` | Chrome 商店开发者后台的发布者 ID，位于发布者设置 |
| `CHROME_SERVICE_ACCOUNT_CLIENT_EMAIL` | Google 服务账号密钥文件中的 `client_email`【服务账号邮箱】 |
| `CHROME_SERVICE_ACCOUNT_PRIVATE_KEY` | 同一文件中的 `private_key`【完整多行私钥】，保留首尾标记和实际换行，去掉外层引号 |
| `EDGE_PRODUCT_ID` | 微软后台 BiliBuff 扩展概览的产品 ID，带连字符，不能用商店公开链接里的扩展 ID |
| `EDGE_CLIENT_ID` | 微软发布接口页面生成的客户端 ID |
| `EDGE_API_KEY` | 微软发布接口页面生成的密钥，到期前在微软后台更新并同步到仓库 |

**Chrome** 按[服务账号指南](https://developer.chrome.com/docs/webstore/service-accounts)在 Google Cloud【谷歌云控制台】启用 Chrome 商店接口，创建服务账号并生成 JSON 密钥文件。把服务账号邮箱添加到 [Chrome 开发者后台](https://chrome.google.com/webstore/devconsole)的账号设置，授权它管理 BiliBuff 所属发布者的扩展。工作流已填写项目首页的 Chrome 扩展 ID。

在 PowerShell【Windows 命令行】中，可将下方路径替换为密钥文件的实际路径，执行后把剪贴板内容粘贴到私钥一栏。粘贴后清除剪贴板中的私钥。

```powershell
(Get-Content -Raw -LiteralPath 'C:\密钥目录\服务账号.json' | ConvertFrom-Json).private_key | Set-Clipboard
```

**Edge** 在 [Microsoft Partner Center【微软合作伙伴中心】](https://partner.microsoft.com/dashboard)选择 Edge 项目，打开 **Publish API**【发布接口】并创建凭据。产品 ID 在 BiliBuff 扩展概览的 **Extension identity**【扩展标识】中。详见[微软配置指南](https://learn.microsoft.com/en-us/microsoft-edge/extensions/update/api/using-addons-api)。

### 每次发版

1. 将 [package.json](package.json) 的 `version`【扩展版本号】改为高于两家商店现有版本的新版本。完成验证后，提交并推送代码，确保发布工作流也在该提交中。
2. 确认本地当前提交就是要发布的版本。例如版本为 `1.2.3` 时，执行以下命令。第二条命令会触发真实送审。

   ```powershell
   git tag v1.2.3
   git push origin refs/tags/v1.2.3
   ```

3. 在[工作流记录](https://github.com/emmm1245/BiliBuff/actions/workflows/publish-extension.yml)查看结果。两家商店分别打包，每个任务都会核对标签、项目版本和包内版本。任务成功表示提交请求已被接受，上线状态以各商店审核结果为准。

如果标签已推送却没有运行记录，可在工作流页面选择 **Run workflow**【手动运行】，使用主分支的工作流并填写已有标签。补发会打包该标签对应的代码。确认商店提交状态后，选择 `both`【两家商店】、`chrome`【仅谷歌商店】或 `edge`【仅微软商店】，避免重复送审。

若只有一家失败，先在商店后台确认提交状态。修正凭据后可选择 **Re-run failed jobs**【只重跑失败任务】，避免重复提交成功的一家。重跑使用原提交，若修复涉及代码，请另发新版本。
