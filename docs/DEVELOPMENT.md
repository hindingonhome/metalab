# 源码与本地构建

[文档目录](README.md) · [发布流程](RELEASING.md)

## 从哪里开始

| 目录或文件 | 职责与依赖 |
| --- | --- |
| [src](../src/) | 标准版和 Lite 共用的界面与计算逻辑。由 [app.mjs](../src/app.mjs) 连接模型导入、预览、报价和工作区 |
| [build.mjs](../build.mjs) | 将共享源码及资源打包成单文件 HTML。依赖由 [package.json](../package.json) 和 pnpm 锁文件管理 |
| [scripts](../scripts/) | 从共享 HTML 生成 Lite、手机站点和 Windows 应用，并提供验收与打包脚本 |
| [desktop/slim](../desktop/slim/) | 当前 Windows 宿主。C# 通过 WebView2 加载本地页面。上层 [desktop](../desktop/) 同时保留 Electron 入口及图标 |
| [mobile](../mobile/) 与 [android](../android/) | Capacitor 网页准备脚本与 Android 工程。iPhone 网页由 [build-lite-web.mjs](../scripts/build-lite-web.mjs) 生成 |
| [tests](../tests/) | Node 测试，覆盖几何、费用、工程读写、版本和打包规则 |
| [examples](../examples/) 与 [artwork](../artwork/) | 示例工程和原始美术素材。运行时资源见 [src/assets](../src/assets/) |
| [docs](README.md) 与 [工作流](../.github/workflows/) | 手册、版本档案和 GitHub Actions 配置 |

## 本地验证

使用 Node.js 24 和 pnpm 11.25.0，在仓库根目录运行以下命令。

```sh
pnpm install --frozen-lockfile
pnpm test
pnpm build
pnpm build:lite
pnpm build:lite:web
```

| 命令 | 检查位置 |
| --- | --- |
| `pnpm build` | 用现代浏览器打开 `dist/金属工坊.html` |
| `pnpm build:lite` | 在 `dist-lite/` 打开文件名以 `-Review.html` 结尾的页面 |
| `pnpm build:lite:web` | 依次生成 `dist-web-base/`、`dist-web-lite/` 和 `site-lite/`。Windows 小体积构建也使用这批输出 |

## 按功能定位

- 模型读取见 [formats.mjs](../src/formats.mjs)，显示见 [viewer.mjs](../src/viewer.mjs)，材料与报价见 [materials.mjs](../src/materials.mjs) 和 [quote.mjs](../src/quote.mjs)。
- 分组与记录见 [workspace.mjs](../src/workspace.mjs)，工程文件见 [project.mjs](../src/project.mjs)。修改共享逻辑后，两版都要检查保存和重新打开。
- Lite 的版本与功能开关见 [lite-profile.json](../scripts/lite-profile.json)。模型分组与高级选项保留在共享代码中。恢复入口时还需检查 [界面脚本](../scripts/lite-profile.mjs)、[浅色样式](../src/lite-light.css) 和手机布局。
- 手机资源限制见 [phone-policy.mjs](../src/phone-policy.mjs)。用 [手机检查脚本](../scripts/check-lite-phone.cjs) 验证触控布局和工程往返。浏览器检查需要 Playwright，可通过 `PLAYWRIGHT_MODULE` 指定模块位置。

构建输出、测试用户数据和发布暂存目录按 [.gitignore](../.gitignore) 保留在本机。维护网页时区分源码分支 `main` 与站点分支 `gh-pages`。
