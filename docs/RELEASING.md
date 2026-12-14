# 打包与发布

[文档目录](README.md) · [开发环境与本地构建](DEVELOPMENT.md)

## 当前发布渠道

| 产品 | 版本来源 | 标签 | 平台附件 |
| --- | --- | --- | --- |
| 标准版 | [package.json](../package.json) | [V1.2.0](releases/V1.2.0.md) | Windows x64 ZIP |
| Lite | [lite-profile.json](../scripts/lite-profile.json) | [Lite-V1.1.0](releases/Lite-V1.1.0.md) | Windows x64 ZIP、iPhone-Web ZIP |

每个标签另附一份 `SHA256SUMS.txt`。应用、离线手册、日志及相关资源随对应平台 ZIP 交付。GitHub 自动生成的源码归档不计入手动附件。

## Windows WebView2 与 Lite 网页

1. 更新对应版本来源、界面版本、程序文件属性、日志及 `docs/releases/<标签>.md`。仅整理文档时无需创建新标签。
2. 完成[本地验证](DEVELOPMENT.md)，包括 `pnpm build:lite:web`。在 Windows PowerShell 中执行以下命令，可按产品选择对应的构建行。

```powershell
./scripts/fetch-webview-sdk.ps1
./scripts/build-lite-slim.ps1 -Edition Standard -Output standard-slim-dist
./scripts/build-lite-slim.ps1 -Edition Lite -Output slim-dist
```

下载脚本校验固定版本 SDK 的 SHA256。用隔离测试目录运行应用，分别通过 [标准版检查](../scripts/check-standard-slim.cjs)、[Lite 检查](../scripts/check-lite-slim.cjs) 核对实际窗口、计算、保存和恢复。手机另做[网页检查](../scripts/check-lite-phone.cjs)。

### 验收与上传

用 [打包脚本](../scripts/package-small-release.ps1) 输出到新的暂存目录。按需选择以下命令。

```powershell
./scripts/package-small-release.ps1 -Edition Standard -Output release-bundles/review-standard
./scripts/package-small-release.ps1 -Edition Lite -Output release-bundles/review-lite
```

- 检查 Windows ZIP 只有一份应用 EXE，包含 WebView2 依赖、网页和离线手册。排除旧安装包、便携包、Chromium、生成的 C# 文件和测试数据。当前 ZIP 约 1.2 MB，超过 5 MB 时复查内容。
- 本地验收后，手动运行 [Publish reviewed small WebView2 edition](../.github/workflows/publish-small.yml)，选择产品并确认 `review_approved`。工作流会重新构建并检查标签是否已存在。普通提交不会发布安装包。
- 核对远端附件名、大小和 SHA256。Lite 网页部署另见 [iPhone 维护说明](IPHONE.md#维护)，发布 ZIP 不会自动更新站点。

## 历史维护专用

以下步骤对应标准版 V1.1.0 和 Lite V1.0.0 的 Electron 与 Linux 构建。维护旧版本时使用对应标签的脚本。当前 WebView2 发行包使用上文流程。

### 标准版 Electron

1. 修改 src/ 和 desktop/ 源码，更新 package.json、CHANGELOG.md、使用说明与 docs/releases/V版本号.md。
2. pnpm install --frozen-lockfile；pnpm test；pnpm build。检查新旧工程、五语言、滚动布局与资源上限。
3. pnpm desktop:dist 构建 Windows 安装版与便携版；pnpm desktop:linux 构建 Linux x64 tar.xz。Linux 需要单独运行验证。
4. 用 PowerShell 执行 scripts/package-release.ps1 -Platform Windows 和 -Platform Linux。打包脚本拒绝覆盖现有暂存目录，重新打包需指定新的 -Output 相对路径。
5. 先提供本地平台 ZIP 验收。收到上传授权前，不推送 main、不创建 GitHub Release。
6. 验收后提交推送，手动运行 Publish reviewed Windows and Linux release，并确认 review_approved。推送本身不触发发布；工作流会构建两端、生成两份平台 ZIP 和一份 SHA256SUMS.txt。
7. 替换已发布版本用 Rebuild reviewed platform ZIP release；必须明确获得用户替换授权、填写匹配的版本标签，并确认 review_approved。该工作流不会删除历史散装附件；如有旧格式附件需另行按用户授权清理。

### 旧版附件规范

当时的发布平台为 Windows 和 Linux：MetalLab-版本-Windows-x64.zip、MetalLab-版本-Linux-x64.zip、SHA256SUMS.txt。应用、备用 HTML、示例工程、说明、日志和许可在各平台 ZIP 内。不要将内部资源逐个上传。GitHub 自动源码归档不计入手动附件。

这是金属工坊，不直接套用“物派”的四平台六附件规则；新增 Android/iPhone 等平台时再增加相应平台包。

独立 Linux 工作流仅生成 Actions 验证产物，不自动上传 Release。

### 旧版兼容与验证

V1.1.0 保留 .mlab 容器格式版本1，新增 groups、activeGroupId 和模型 groupId。旧工程默认未分组。旧版可能忽略分组或拒绝超过12模型/100记录的工程，应保留旧文件。

工作区预览预算512 MiB，单工程512 MiB；不是模型数量承诺。新建工作区须解除旧保存路径，串行完成自动保存写入。浏览器下载完成无法由程序可靠确认，需用户再次确认新建。

Windows 未配置可信商业代码签名证书。参考行情和汇率模块不在此次更新中更改；采购报价不得被定时刷新覆盖。

### Lite Electron

1. 修改 Lite 专属脚本、样式、图标和说明；版本号统一在 scripts/lite-profile.json 维护（历史版本 v1.0.0）。同步 Lite 页面标题、说明、发布说明和版本窗口后回归检查。
2. pnpm test；pnpm build:lite。浏览器操作检查与 Windows 打包程序检查脚本分别为 scripts/check-lite-ui.cjs 和 scripts/check-lite-desktop.cjs；本机路径需按实际 Playwright 环境调整。
3. pnpm desktop:lite:dist 和 pnpm desktop:lite:linux，生成 lite-desktop/desktop-dist/。暂存工程、临时用户数据和打包文件均禁止提交源码。
4. 执行 scripts/package-lite-release.ps1 -Platform Windows 和 -Platform Linux，将两行 SHA256 合并到同目录的 SHA256SUMS.txt。已有暂存目录时选择新 -Output。
5. 提供 Final 本地 HTML 和平台包。发布授权后手动运行 Publish reviewed MetalLab Lite 工作流，确认 review_approved。只有手动启动会发布；普通推送不会发布。
6. Lite 标签使用 Lite-V版本号，附件固定为 MetalLab-Lite-版本-Windows-x64.zip、MetalLab-Lite-版本-Linux-x64.zip 和 SHA256SUMS.txt。标准版的标签和附件保持不变。后续更新优先新标签，替换旧版本附件需明确替换授权。

Lite 初版桌面运行时与标准版相同，简化的是界面及预览开销，并非旧系统运行时。Windows 7/8.1 不支持当前安装程序；HTML 兼容性未实机验证。Linux 目前为交叉构建。
