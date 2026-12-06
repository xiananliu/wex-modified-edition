# wex-modified-edition

本仓库提供面向 Dynabook G83 的 WhateverXe 预编译产物。当前版本为 [Dynabook 0.8.7](https://github.com/xiananliu/wex-modified-edition/releases/tag/0.8.7)，基于上游 [WhateverXe 0.8.7](https://github.com/b00t0x/WhateverXe/releases/tag/0.8.7)，kext 内部版本号为 `0.8.7`。

## 0.8.7 更新

- 修复堆分配纹理的深度读回、同一命令缓冲内渲染后复制结果丢失，以及 GPU 依赖任务仍在推进时发生的队列崩溃。上游也修复了其 Tiger Lake 测试机在 Monterey 至 Tahoe 上的低延迟 H.264 硬件编码。
- 保留 G83 的 HDMI 4K60、启动 CDCLK、背光和 eDP 速率表修正。带内屏的 G83 应继续使用 `-wex-edp-rate-auto`；上游新增的 `-wex-no-edp` 用于物理缺失或断开 eDP 内屏的设备。
- G83 在 Sequoia 15.8.2 配合 Graphics 0.4.6，已验证同一源码的本地 RELEASE 构建能加载、跑通 Metal 命令和读回，并从电池合盖睡眠唤醒。Tahoe、长时间待机、HDMI 4K60 和低延迟 H.264 在本版未复测。

## 改进点与使用参数（相对上游 0.8.7）

| # | 解决的问题 | 使用参数 |
| --- | --- | --- |
| 1 | 原生 HDMI 在 4K60 下周期性黑闪 | `-wex-hdmi-scdc-write`，与第 2 项同时启用 |
| 2 | 原生 HDMI 的 4K60 模式无法选择 | `-wex-hdmi-clock600`，与第 1 项同时启用 |
| 3 | 固件遗留异常 CDCLK 导致驱动接管时内屏黑屏 | `-wex-cdclk-sanitize` |
| 4 | 开机时内屏背光偏暗 | `-wex-blfix`，可配 `-wex-blmax=<n>` / `-wex-blmin=<n>` |
| 5 | Tiger Lake 内屏使用 eDP 速率表时，驱动接管后黑屏 | `-wex-edp-rate-auto`，G83 推荐启动配置默认启用 |

## 安装与升级

1. 下载 `WhateverXe-0.8.7-RELEASE.zip`，把其中的 `WhateverXe.kext` 放入 OpenCore 的 `EFI/OC/Kexts`，并在 `config.plist` 的 `Kernel > Add` 中排在 Lilu 后面。`DEBUG` 包用于排查问题，`SHA256SUMS` 用于校验下载文件。[发布页和下载文件](https://github.com/xiananliu/wex-modified-edition/releases/tag/0.8.7)
2. 使用 Lilu 1.7.2 或更新版本，按 [AMFIAnchor 的 OpenCore 配置说明](https://github.com/b00t0x/AMFIAnchor/blob/main/README.md#install-with-opencore) 安装 `AMFIAnchor.kext` 和 `AMFIAnchorInjector.kext`。Injector 的 `ExecutablePath` 留空；从 AMFIPass 1.4.1 Mod 迁移时，移除旧 Mod 的加载项。保持 AMFI 开启，WhateverGreen 与 WhateverXe 不可同时启用。
3. 设置 `csr-active-config` 为 Data 类型的 `03080000`，保留 `-allow3d -disablegfxfirmware` 和所需的 G83 修复参数。在 `config.plist` 的 `NVRAM → Add → boot-args` 加入 `-wex-edp-rate-auto`，可与 `-wex-cdclk-sanitize` 同时使用。
4. macOS 里的图形组件使用官方 [WhateverXe Graphics 0.4.6](https://github.com/b00t0x/WhateverXe-Graphics/releases/tag/v0.4.6)。从 0.4.5 升级到 0.4.6，完成配置后重启。

若内屏在从开机画面切换到 macOS 时变黑，可按需测试上游的 `-wex-tgl-edp-keep`，但它可能保留较低色深，G83 配置默认不启用。

从旧版升级时，可移除旧版 VA 回退、Metal 泄漏修复、`-wex-edp-fix-training` 等实验参数、DDI 冲突选择和调试探针参数。视频转换和 Metal 命令缓冲泄漏修复随官方 Graphics 0.4.6 提供。

完整依赖与整机配置见 [WhateverXe 上游安装说明](https://github.com/b00t0x/WhateverXe/blob/0.8.7/README.md#installation) 和 [Dynabook G83 EFI](https://github.com/xiananliu/g83-11gen-hackintosh-tahoe-efi)。仓库内的 `WhateverXe.kext` 与当前 RELEASE ZIP 中的驱动一致。许可见 [LICENSE.txt](LICENSE.txt)。

构建源码为 `dynabook-0.8.7` 分支的 `2f5c447`，CI 已通过 CPU 测试及 RELEASE、DEBUG 构建。
