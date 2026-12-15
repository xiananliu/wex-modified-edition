# wex-modified-edition

本仓库提供面向 Dynabook G83 的 WhateverXe 预编译驱动。当前版本为 [Dynabook 0.9.0](https://github.com/xiananliu/wex-modified-edition/releases/tag/0.9.0)，基于官方 [WhateverXe 0.9.0](https://github.com/b00t0x/WhateverXe/releases/tag/0.9.0)，kext 内部版本号为 `0.9.0`。

## 0.9.0 更新

- Tiger Lake 内屏使用上游的 eDP 速率表训练，符合条件的面板会自动启用。上游还加入了 DP 链路训练重试和通道对齐检查。
- 保留 G83 的原生 HDMI 4K60、启动 CDCLK 和开机背光修正。
- 同一源码的本地 RELEASE 构建已在 Dynabook G83 的 Sequoia 15.8.2 上确认能启动亮屏，使用 WhateverXe Graphics 0.4.6。此次未复测 Tahoe、长时间运行、4K60 和睡眠唤醒。

## G83 修正

| 解决的问题 | 启动参数 |
| --- | --- |
| 原生 HDMI 在 4K60 下周期性黑闪、4K60 模式无法选择 | 同时启用 `-wex-hdmi-clock600` 和 `-wex-hdmi-scdc-write` |
| 固件遗留异常 CDCLK 导致驱动接管时内屏黑屏 | `-wex-cdclk-sanitize` |
| 冷启动背光偏暗 | `-wex-blfix`，可配 `-wex-blmax=<n>` 或 `-wex-blmin=<n>` |

## 安装与升级

1. 从[发布页](https://github.com/xiananliu/wex-modified-edition/releases/tag/0.9.0)下载 `WhateverXe-0.9.0-RELEASE.zip`。把 `WhateverXe.kext` 放入 OpenCore 的 `EFI/OC/Kexts`，并在 `Kernel → Add` 中放在 Lilu 后面。`DEBUG` 包用于排查问题，`SHA256SUMS` 用于校验下载文件。
2. 使用 Lilu 1.7.2 或更新版本，按 [AMFIAnchor 的 OpenCore 配置说明](https://github.com/b00t0x/AMFIAnchor/blob/main/README.md#install-with-opencore) 安装 `AMFIAnchor.kext` 和 `AMFIAnchorInjector.kext`。Injector 的 `ExecutablePath` 留空。从 AMFIPass 1.4.1 Mod 迁移时移除旧 Mod 的加载项。保持 AMFI 开启，并禁用 WhateverGreen。
3. 将 `csr-active-config` 设为 Data 类型的 `03080000`。保留 `-allow3d -disablegfxfirmware` 和所需的 G83 参数。从 `NVRAM → Add → boot-args` 删除旧版的 `-wex-edp-rate-auto`。
4. 使用官方 [WhateverXe Graphics 0.4.6](https://github.com/b00t0x/WhateverXe-Graphics/releases/tag/v0.4.6)。已安装该版本时可沿用。完成配置后重启。

若内屏在 macOS 接管时变黑，可按需测试上游的 `-wex-tgl-edp-keep`。它可能保留较低色深。`-wex-no-edp` 仅用于内屏物理缺失或断开的机器。

通用依赖见 [WhateverXe 上游安装说明](https://github.com/b00t0x/WhateverXe/blob/0.9.0/README.md#installation)，整机资料见 [Dynabook G83 EFI 仓库](https://github.com/xiananliu/g83-11gen-hackintosh-tahoe-efi)。仓库内的 `WhateverXe.kext` 与 RELEASE ZIP 中的驱动一致。许可见 [LICENSE.txt](LICENSE.txt)。

构建源码为 `dynabook-0.9.0` 分支的 `57de6eb`，发布附件来自同一提交的 CI。
