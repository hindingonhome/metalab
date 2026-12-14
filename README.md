# 金属工坊 · MetalLab

导入三维模型，核对尺寸与体积，按金属密度计算理论净重。打样前可以比较不同尺寸的用料，再按采购单价估算成本。

| 选择版本 | 适合做什么 | 下载与使用 |
| --- | --- | --- |
| 标准版 V1.2.0 | 分组管理模型、比较尺寸、计算制作费用、导出模型 | [Windows x64 发布页](https://github.com/hindingonhome/-/releases/tag/V1.2.0) · [操作图解](docs/USER-GUIDE.md#标准版) |
| Lite V1.1.0 | 快速计算克重和材料费，整理计算记录 | [Windows x64 发布页](https://github.com/hindingonhome/-/releases/tag/Lite-V1.1.0) · [使用说明](docs/LITE.md) |
| Lite 手机版 | 在 iPhone 上查看模型、试算和保存工程 | [Safari 直接打开](https://hindingonhome.github.io/-/) · [手机操作](docs/IPHONE.md) |

[三版本图文手册](docs/USER-GUIDE.md) · [在线说明书](https://hindingonhome.github.io/-/manual.html) · [全部版本](https://github.com/hindingonhome/-/releases) · [文档目录](docs/README.md)

## 首次使用

**Windows** 在发布页下载文件名以 `Windows-x64.zip` 结尾的附件，完整解压，运行 `MetalLab-Standard-Slim.exe` 或 `MetalLab-Lite-Slim.exe`。请保留同目录的 DLL 和 web 文件夹。离线说明可打开包内的《软件使用说明.html》。

两个 Windows 包各约 1.2 MB，复用系统 WebView2。建议使用 Windows 10/11 x64 和 .NET Framework 4.8 或更高版本。运行环境占用另计。程序未使用商业证书签名，可用发布页的 `SHA256SUMS.txt` 校验下载文件。旧版 Electron 和 Linux 包见历史发布页。

**iPhone** 首次联网打开网页即可使用。底部可切换“模型”“估算”和“记录”。要保留工程，请通过“更多 → 保存文件”存储到“文件”。

1. 先载入戒指或 1 mm 方块试算。导入自己的 STL、OBJ、PLY、GLB 或 GLTF 时，核对源单位。GLTF 引用外部 BIN 时请一并选择。
2. 选择金属，核对密度和理论净重。网格不封闭或存在重叠时，体积可能失准。
3. 填写采购单价。标准版可另计制作费用，并可查看[参考行情](docs/ONLINE-MARKET.md)。Lite 使用手动报价。
4. 保存 `.mlab` 工程。各版本的本机缓存相互独立，换设备时请带上工程和原始模型。

## 操作界面

### 标准版

![标准版模型与克重计算](docs/screenshots/standard-model.png)

### Lite 桌面版

![Lite 桌面版模型与材料估算](docs/screenshots/lite-model.png)

### Lite 手机版

<img src="docs/screenshots/iphone-model.png" width="300" alt="手机模型视图"> <img src="docs/screenshots/iphone-estimate.png" width="300" alt="手机估算页">

## 开发与维护

[源码目录与构建指南](docs/DEVELOPMENT.md) · [发布流程](docs/RELEASING.md) · [标准版日志](CHANGELOG.md) · [Lite 日志](docs/LITE-CHANGELOG.md)

开发者 CHAMBER · [97101yy@gmail.com](mailto:97101yy@gmail.com)

本仓库保留所有权利。修改、再分发或商用需联系开发者获得许可。详见[许可条款](LICENSE)与[第三方许可](THIRD_PARTY_LICENSE.txt)。
