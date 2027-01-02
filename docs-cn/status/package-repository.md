---
title: 软件包仓库
seo_title: "Armbian apt 仓库状态：软件包与内核版本"
description: "apt.armbian.com 的实时状态——各 suite 的软件包与内核版本、哪些内核家族落后于当前发布版本，以及 linux-headers 缺失或不匹配之处。"
---

> 译自 [docs/status/package-repository.md](../../docs/status/package-repository.md)｜基线 commit `f9784730`（2027-01-02 随上游 main 重译）｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 软件包仓库

本页跟踪 [`apt.armbian.com`](https://apt.armbian.com) 正在提供的内容：
各 suite 当前的 Armbian 版本、每个内核家族发布的内核版本、
哪些家族已**漂移**落后于发布版本，以及 `linux-image` 缺少配套
`linux-headers` 的地方。

<!-- apt-status:start -->
## Armbian apt 仓库状态

_生成于 2027-01-01 14:10 UTC，来源 [`https://apt.armbian.com`](https://apt.armbian.com)——组件 `main`、架构 `arm64`。_

### Suites

| Suite | Codename | 更新时间 | 软件包数 | 最新 Armbian 版本 |
|:------|:---------|:--------|--------:|----------------------:|
| `bookworm` | bookworm | Fri, 1 Jan 2027  | 2687 | `26.11.13` |
| `trixie` | trixie | Fri, 1 Jan 2027  | 2687 | `26.11.13` |
| `sid` | sid | Fri, 1 Jan 2027  | 2687 | `26.11.13` |
| `jammy` | jammy | Fri, 1 Jan 2027  | 2631 | `26.11.6` |
| `noble` | noble | Fri, 1 Jan 2027  | 2687 | `26.11.13` |

### 核心软件包版本

Armbian 自家的基础软件包（组件 `main`）——在所有 suite 中一致。

| 软件包 | 版本 |
|:--------|--------:|
| `armbian-firmware` | `26.11.6` |
| `armbian-firmware-full` | `26.11.6` |
| `armbian-zsh` | `26.8.1` |
| `armbian-plymouth-theme` | `26.11.13` |

> ⚠️ **头文件不匹配：**有 2 个内核家族的 `linux-headers` 缺失，或版本与 `linux-image` 不一致——见下方内核家族表。

### 内核家族

每个家族发布的最新内核及其 Linux 内核版本。当前发布线为 `26.11.13`；低于它的家族没有为其重新构建。

**105 个家族中有 56 个落后于 `26.11.13`。** **2 个存在头文件不匹配。**

#### 当前

| 内核软件包 | 内核 | Armbian 版本 | 头文件 |
|:---------------|:-------|----------------:|:-------:|
| `linux-image-current-agilex5` | `6.18.2` | `26.11.13` | ✅ |
| `linux-image-cloud-arm64` | `7.3.11` | `26.11.13` | ✅ |
| `linux-image-current-arm64` | `7.3.11` | `26.11.13` | ✅ |
| `linux-image-edge-arm64` | `7.4.0` | `26.11.13` | ✅ |
| `linux-image-current-bcm2711` | `7.3.11` | `26.11.13` | ✅ |
| `linux-image-edge-bcm2711` | `7.4.0` | `26.11.13` | ✅ |
| `linux-image-current-cix-p1` | `6.18.71` | `26.11.13` | ✅ |
| `linux-image-edge-cix-p1` | `7.3.11` | `26.11.13` | ✅ |
| `linux-image-current-filogic` | `7.3.11` | `26.11.13` | ✅ |
| `linux-image-edge-filogic` | `7.4.0` | `26.11.13` | ✅ |
| `linux-image-edge-genio` | `7.3.11` | `26.11.13` | ✅ |
| `linux-image-current-imx8m` | `6.18.71` | `26.11.13` | ✅ |
| `linux-image-edge-imx8m` | `7.3.11` | `26.11.13` | ✅ |
| `linux-image-current-imx93` | `6.18.71` | `26.11.13` | ✅ |
| `linux-image-edge-imx93` | `7.3.11` | `26.11.13` | ✅ |
| `linux-image-edge-k3-beagle` | `7.3.11` | `26.11.13` | ✅ |
| `linux-image-edge-k3` | `7.3.11` | `26.11.13` | ✅ |
| `linux-image-edge-k3-tq` | `7.3.11` | `26.11.13` | ✅ |
| `linux-image-current-ls1046a-ask` | `6.12.120` | `26.11.13` | ✅ |
| `linux-image-current-meson-s4t7` | `7.3.11` | `26.11.13` | ✅ |
| `linux-image-edge-meson-s4t7` | `7.4.0` | `26.11.13` | ✅ |
| `linux-image-current-meson64` | `7.3.11` | `26.11.13` | ✅ |
| `linux-image-edge-meson64` | `7.4.0` | `26.11.13` | ✅ |
| `linux-image-current-mvebu64` | `6.18.71` | `26.11.13` | ✅ |
| `linux-image-edge-mvebu64` | `7.3.11` | `26.11.13` | ✅ |
| `linux-image-edge-qcs6490` | `7.3.11` | `26.11.13` | ✅ |
| `linux-image-current-qrb2210` | `7.3.11` | `26.11.13` | ✅ |
| `linux-image-edge-qrb2210` | `7.4.0` | `26.11.13` | ✅ |
| `linux-image-current-realtek-rtd129x` | `7.3.11` | `26.11.13` | ✅ |
| `linux-image-edge-realtek-rtd129x` | `7.4.0` | `26.11.13` | ✅ |
| `linux-image-current-rockchip64` | `7.3.11` | `26.11.13` | ✅ |
| `linux-image-edge-rockchip64` | `7.4.0` | `26.11.13` | ✅ |
| `linux-image-current-s5p6818` | `7.3.11` | `26.11.13` | ✅ |
| `linux-image-edge-s5p6818` | `7.4.0` | `26.11.13` | ✅ |
| `linux-image-current-sc8280xp` | `7.3.11` | `26.11.13` | ✅ |
| `linux-image-edge-sc8280xp` | `7.4.0` | `26.11.13` | ✅ |
| `linux-image-current-sm8250` | `6.18.71` | `26.11.13` | ✅ |
| `linux-image-edge-sm8250` | `6.19.14` | `26.11.13` | ✅ |
| `linux-image-edge-sm8450` | `7.3.11` | `26.11.13` | ✅ |
| `linux-image-current-sm8550` | `6.18.71` | `26.11.13` | ✅ |
| `linux-image-edge-sm8550` | `7.2.3` | `26.11.13` | ✅ |
| `linux-image-edge-sm8550-sheng` | `7.1.8` | `26.11.13` | ✅ |
| `linux-image-edge-sm8750` | `7.3.9` | `26.11.13` | ✅ |
| `linux-image-edge-sophgo-sg200x-arm64` | `7.3.11` | `26.11.13` | ✅ |
| `linux-image-edge-sprd-ums512` | `7.3.0` | `26.11.13` | ✅ |
| `linux-image-edge-sun60iw2` | `7.3.11` | `26.11.13` | ✅ |
| `linux-image-current-sunxi64` | `7.3.11` | `26.11.13` | ✅ |
| `linux-image-edge-sunxi64` | `7.4.0` | `26.11.13` | ✅ |
| `linux-image-current-uefi-arm64-dt` | `7.3.11` | `26.11.13` | ✅ |

#### 落后于 `26.11.13`

| 内核软件包 | 内核 | Armbian 版本 | 头文件 |
|:---------------|:-------|----------------:|:-------:|
| `linux-image-legacy-arm64` | `6.12.121` | `26.11.6` | ✅ |
| `linux-image-sc8280xp-arm64` | `7.0.10` | `26.5.1` | ✅ |
| `linux-image-sm8250-arm64` | `6.7.4` | `24.2.1` | ✅ |
| `linux-image-sm8550-arm64` | `6.9.3` | `25.2.3` | ✅ |
| `linux-image-wdk2023-arm64` | `6.7.0-rc6` | `25.5.1` | ✅ |
| `linux-image-legacy-bcm2711` | `6.12.121` | `26.11.6` | ✅ |
| `linux-image-current-bcm2712` | `6.6.63` | `24.11.1` | ✅ |
| `linux-image-edge-bcm2712` | `6.10.14` | `24.11.1` | ✅ |
| `linux-image-vendor-edge-k3` | `6.18.63` | `26.11.6` | ✅ |
| `linux-image-collabora-genio` | `6.19.0-rc5` | `26.2.1` | ✅ |
| `linux-image-vendor-genio` | `5.15.168` | `25.2.3` | ✅ |
| `linux-image-vendor-imx8ulp` | `6.1.22` | `26.11.6` | ✅ |
| `linux-image-current-k3-beagle` | `6.12.49` | `25.8.2` | ✅ |
| `linux-image-vendor-k3-beagle` | `6.12.49` | `26.11.6` | ✅ |
| `linux-image-current-k3` | `6.12.17` | `25.8.2` | ✅ |
| `linux-image-vendor-k3-tq` | `6.18.15` | `26.11.6` | ✅ |
| `linux-image-vendor-k3` | `6.18.13` | `26.11.6` | ✅ |
| `linux-image-current-media` | `6.1.92` | `24.5.1` | ✅ |
| `linux-image-edge-media` | `6.2.16` | `24.5.1` | ✅ |
| `linux-image-legacy-media` | `5.10.110` | `24.5.1` | ✅ |
| `linux-image-legacy-meson-s4t7` | `5.15.137` | `26.11.6` | ✅ |
| `linux-image-vendor-meson-s7` | `5.15.153` | `26.11.6` | ✅ |
| `linux-image-vendor-nuvoton-ma35d1` | `5.10.140` | `26.11.6` | ✅ |
| `linux-image-current-phytium-embedded` | `6.6.12` | `26.8.3` | ✅ |
| `linux-image-legacy-phytium-embedded` | `5.10.209` | `26.8.3` | ✅ |
| `linux-image-vendor-phytium-embedded` | `6.6.133` | `26.11.6` | ✅ |
| `linux-image-current-qcs6490` | `6.18.2` | `26.8.3` | ✅ |
| `linux-image-vendor-qcs6490` | `7.0.11` | `26.11.6` | ✅ |
| `linux-image-vendor-realtek-rtd1619b` | `6.6.54` | `26.11.6` | ✅ |
| `linux-image-legacy-rk35xx` | `5.10.160` | `24.5.1` | ✅ |
| `linux-image-vendor-rk35xx` | `6.1.172` | `26.11.6` | ✅ |
| `linux-image-collabora-rockchip-rk3588` | `6.9.0` | `24.5.1` | ✅ |
| `linux-image-current-rockchip-rk3588` | `6.12.0` | `24.11.2` | ✅ |
| `linux-image-edge-rockchip-rk3588` | `6.12.1` | `24.11.1` | ✅ |
| `linux-image-bleedingedge-rockchip64` | `7.4.0-rc6` | `26.11.6` | ✅ |
| `linux-image-legacy-rockpis` | `4.4.247` | `24.2.1` | ❌ missing |
| `linux-image-current-rt-k3-beagle` | `6.12.49` | `25.8.2` | ✅ |
| `linux-image-vendor-rt-k3-beagle` | `6.12.49` | `26.11.6` | ✅ |
| `linux-image-vendor-rt-k3` | `6.18.13` | `26.11.6` | ✅ |
| `linux-image-sc8280xp-sc8280xp` | `7.0.14` | `26.8.3` | ✅ |
| `linux-image-vendor-sc8280xp` | `7.0.11` | `26.11.6` | ✅ |
| `linux-image-vendor-seeed-rk3576` | `6.1.115` | `26.8.3` | ✅ |
| `linux-image-vendor-seeed-rk3588` | `6.1.115` | `26.8.3` | ✅ |
| `linux-image-edge-sm8450-negroni` | `7.3.0` | `26.11.10` | ✅ |
| `linux-image-bleedingedge-sm8550-sheng` | `7.2.2` | `26.8.8` | ✅ |
| `linux-image-legacy-sun50iw9-btt` | `6.1.79` | `24.5.1` | ✅ |
| `linux-image-legacy-sun50iw9` | `4.9.318` | `24.5.1` | ❌ missing |
| `linux-image-dev-sun55iw3` | `6.14.0-rc1` | `25.5.1` | ✅ |
| `linux-image-edge-sun55iw3` | `6.16.0` | `25.11.2` | ✅ |
| `linux-image-legacy-sun55iw3-syterkit` | `5.15.154` | `26.11.6` | ✅ |
| `linux-image-vendor-sun60iw2` | `6.6.98` | `26.11.6` | ✅ |
| `linux-image-legacy-sunxi64` | `6.12.121` | `26.11.6` | ✅ |
| `linux-image-edge-uefi-arm64-dt` | `7.3.10` | `26.11.10` | ✅ |
| `linux-image-edge-uefidt` | `7.2.8` | `26.8.8` | ✅ |
| `linux-image-current-wsl2-arm64` | `6.1.158` | `25.11.2` | ✅ |
| `linux-image-edge-wsl2-arm64` | `6.6.116` | `25.11.2` | ✅ |

### 外部软件包

第三方与源码构建的软件包：见 [external.armbian.com](https://external.armbian.com/)。

<!-- apt-status:end -->
