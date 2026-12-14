# MetalLab Lite V1.1.0 使用说明

## 下载与运行

iPhone 可直接使用 [免安装网页预览](https://hindingonhome.github.io/-/)，无需安装应用。手机布局、文件保存和验证范围见 [iPhone 使用说明](IPHONE.md)。

发布页：[Lite v1.1.0](https://github.com/hindingonhome/-/releases/tag/Lite-V1.1.0)。附件按平台提供 ZIP；Windows 用户请先完整解压。

- Windows x64 ZIP：包含单份 MetalLab-Lite-Slim.exe、所需SDK DLL和web/index.html，不包含双份Electron应用。当前桌面程序面向 Windows 10/11 x64，未配置商业代码签名证书。核对 SHA256SUMS.txt，并从本仓库下载。
- Linux x64 历史1.0.0 ZIP：解压其中 tar.xz，运行 MetalLab Lite；需要现代图形环境和 WebGL2。Linux 程序已交叉构建，尚无 Linux 实机运行验证。
- Windows 版需要系统 WebView2，建议使用 .NET Framework 4.8 或更高版本。请保留应用旁的 DLL 和 web 目录，离线操作步骤见包内《软件使用说明.html》。
- Lite 与标准版可以并存：桌面应用标识和用户数据目录独立，不替换标准版快捷方式，也不抢占 .mlab 文件关联。跨版本通过保存/打开 .mlab 交换数据；两个应用的自动保存不是同一工作区。

## 基本操作

固定浅色界面，独立蓝白 M / LITE 图标。保留导入、预览、体积、金属、密度、单价和材料成本计算。顶部模型下拉框切换已导入模型，旁边 × 删除当前模型（需要确认）。更多菜单保留输入体积、单位、货币和工程保存。预览像素比限制为1，减少高分辨率屏幕GPU开销。

只提供简体中文、繁体中文和 English；语言默认货币分别为 CNY、HKD、USD，可另选货币。旧版日语/韩语偏好回退简体中文。Ctrl+N 新建、Ctrl+S 保存、Ctrl+Shift+S 另存为、Ctrl+O 打开工程、F 适配视图；浏览器可能占用快捷键，可用按钮。中键旋转，滚轮缩放，Shift+中键平移，Ctrl+中键缩放。F2 分组重命名属于标准版。

Windows7/8.1：当前桌面程序不支持。备用 HTML 也尚未完成这些系统的实机验证，需要支持现代网页功能和 WebGL2 的浏览器，不能使用 IE；并非已验证的旧系统兼容方案。

使用：导入模型并确认源尺寸单位，查看体积和克重，选择金属并核对密度。当前单价按显示货币填写，历史参考价不等于实时采购价。只知道体积时从「更多 → 输入体积」进入并填写 cm³。计算记录跟随当前模型，可复制、重命名、排序、删除副本、并排比较及导出 PDF/JPG 打样单。保存 .mlab 工程以便继续。

「计算记录」上方提供两个示例载入按钮：电影戒指比例示例和 1 mm 校验方块，模型与标准版一致。点击后载入并选中示例，可立即选择材质试算；保留已有模型和记录，不会自动清空工作区。初次打开和新建后保持空白，需要时自行载入示例。

## 与标准版的区别

Lite 使用手动采购单价。黄铜未接入自动行情。需要模型分组、尺寸编辑、几何导出或制作费用时，请使用[标准版](https://github.com/hindingonhome/-/releases/tag/V1.2.0)。

[图文操作手册](https://hindingonhome.github.io/-/manual.html) · [开发与构建](https://github.com/hindingonhome/-/blob/main/docs/DEVELOPMENT.md)
