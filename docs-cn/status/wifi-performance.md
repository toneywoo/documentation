---
title: Wi-Fi 性能
seo_title: "Armbian Wi-Fi 适配器性能基准测试"
description: "Armbian Wi-Fi 性能基准测试：单板计算机上 USB、SDIO 与 PCI 无线适配器的吞吐量，于 Armbian autotests 实验室中测得。"
---

> 译自 [docs/status/wifi-performance.md](../../docs/status/wifi-performance.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Wi-Fi 性能

所有无线适配器都在一致的条件下测试——每个都置于近距位置（1-2 米），连接同一个无线接入点（AP）。适配器使用了多种接口类型，包括 USB、SDIO 与 PCI，以评估不同硬件配置下的性能。

<!-- DUT-START -->

## 结果

_测于 2026-07-01 11:47 UTC_

**48** 条无线链路 · ✅ **48** 通过 · 📶 峰值 ↑ **681** / ↓ **868** Mbps

#### Wi-Fi 7 · 802.11be

| 芯片 | 接口 | 信道 | ↑ 上行（Mbps） | ↓ 下行（Mbps） |
|:--|:--|:--|--:|--:|
| <abbr title="Carrier: Rock 5B Plus">MediaTek MT7925</abbr> | PCIe | 6215 MHz @ 160 | 681 | 868 |
| <abbr title="Carrier: Orange Pi 5 Plus">Qualcomm WCN7851</abbr> | PCIe | 5240 MHz @ 160 | 232 | 784 |

#### Wi-Fi 6 · 802.11ax

| 芯片 | 接口 | 信道 | ↑ 上行（Mbps） | ↓ 下行（Mbps） |
|:--|:--|:--|--:|--:|
| <abbr title="Carrier: Orange Pi 5 Plus">MediaTek MT7921</abbr> | USB | 5240 MHz @ 80 | 646 | 350 |
| <abbr title="Carrier: Rock 5B">Realtek RTL8852BE</abbr> | PCIe | 5240 MHz @ 80 | 199 | 609 |
| <abbr title="Carrier: Rock 5T">Realtek RTL8852BE</abbr> | PCIe | 5240 MHz @ 80 | 348 | 450 |
| <abbr title="Carrier: Tinker Board 2">Realtek RTL8852AE</abbr> | PCIe | 5240 MHz @ 80 | 332 | 416 |
| <abbr title="Carrier: BananaPi BPI-F3">Realtek RTL8852BS</abbr> | SDIO | 5240 MHz @ 80 | 352 | 394 |

#### Wi-Fi 5 · 802.11ac

| 芯片 | 接口 | 信道 | ↑ 上行（Mbps） | ↓ 下行（Mbps） |
|:--|:--|:--|--:|--:|
| <abbr title="Carrier: Pine H64">Realtek RTL8812AU</abbr> | USB | 5240 MHz @ 80 | 200 | 271 |
| <abbr title="Carrier: BananaPi BPI-F3">Realtek RTL8822BU</abbr> | USB | 5240 MHz @ 80 | 265 | 132 |
| <abbr title="Carrier: Helios4">Realtek RTL8821CU</abbr> | USB | 5240 MHz @ 80 | 259 | 241 |
| <abbr title="Carrier: Raspberry Pi">Broadcom (brcmfmac)</abbr> | SDIO | 5240 MHz @ 80 | 247 | 182 |
| <abbr title="Carrier: NanoPi M4V2">MediaTek MT7610</abbr> | USB | 5240 MHz @ 80 | 131 | 245 |
| <abbr title="Carrier: NanoPi M4V2">Broadcom BCM4356</abbr> | SDIO | 5240 MHz @ 40 | 122 | 209 |
| <abbr title="Carrier: Orange Pi Zero2">Unisoc UWE5622</abbr> | — | — | 132 | 93 |
| <abbr title="Carrier: Tanix TX6">Realtek RTL8822CS</abbr> | SDIO | 5240 MHz @ 80 | 119 | 103 |
| <abbr title="Carrier: Orange Pi 3">Broadcom (brcmfmac)</abbr> | SDIO | 5240 MHz @ 80 | 19 | 108 |
| <abbr title="Carrier: Khadas VIM2">Broadcom (brcmfmac)</abbr> | SDIO | 5240 MHz @ 40 | 105 | 97 |
| <abbr title="Carrier: NanoPi M5">Realtek RTL8822CS</abbr> | SDIO | 5240 MHz @ 80 | 44 | 88 |
| <abbr title="Carrier: Banana Pi CM4IO">Realtek RTL8821CU</abbr> | USB | 2437 MHz @ 20 | 45 | 36 |
| <abbr title="Carrier: OrangePi 3 LTS">Unisoc (unisoc_wifi)</abbr> | — | — | 44 | 22 |
| <abbr title="Carrier: Banana Pi M2Pro">Realtek RTL8821CU</abbr> | USB | 2437 MHz @ 20 | 28 | 43 |
| <abbr title="Carrier: Khadas VIM3">Broadcom (brcmfmac)</abbr> | SDIO | 5240 MHz @ 80 | 39 | 42 |
| <abbr title="Carrier: Orange Pi Lite 2">Broadcom (brcmfmac)</abbr> | SDIO | 2437 MHz @ 20 | 29 | 37 |
| <abbr title="Carrier: Banana Pi CM4IO">Realtek RTL8822CS</abbr> | SDIO | 2437 MHz @ 20 | 15 | 28 |
| <abbr title="Carrier: UEFI x86">Broadcom (brcmfmac)</abbr> | SDIO | 5240 MHz @ 40 | 25 | 22 |
| <abbr title="Carrier: Khadas VIM1">Broadcom (brcmfmac)</abbr> | SDIO | 5240 MHz @ 40 | 6 | 22 |

#### Wi-Fi 4 · 802.11n

| 芯片 | 接口 | 信道 | ↑ 上行（Mbps） | ↓ 下行（Mbps） |
|:--|:--|:--|--:|--:|
| <abbr title="Carrier: Odroid C4">Ralink RT5572</abbr> | USB | 5240 MHz @ 40 | 56 | 93 |
| <abbr title="Carrier: Rock 5T">Ralink RT5572</abbr> | USB | 5240 MHz @ 40 | 53 | 73 |
| <abbr title="Carrier: Banana Pi M2 Ultra">Broadcom (brcmfmac)</abbr> | SDIO | 2437 MHz @ 20 | 33 | 44 |
| <abbr title="Carrier: NanoPi R4S">Ralink RT5370</abbr> | USB | 2437 MHz @ 20 | 40 | 25 |
| <abbr title="Carrier: Banana Pi M5">Realtek RTL8192CU</abbr> | USB | 2437 MHz @ 20 | 37 | 27 |
| <abbr title="Carrier: Orange Pi Zero Plus">Realtek RTL8189FS</abbr> | SDIO | — | 35 | 26 |
| <abbr title="Carrier: Udoo">Ralink RT5370</abbr> | USB | 2437 MHz @ 20 | 34 | 18 |
| <abbr title="Carrier: Orange Pi Zero Plus">Realtek RTL8189FS</abbr> | SDIO | — | 33 | 27 |
| <abbr title="Carrier: Orange Pi R1">Realtek RTL8189ES</abbr> | SDIO | — | 29 | 29 |
| <abbr title="Carrier: Tanix TX6">Ralink RT2870/RT3070</abbr> | USB | 2437 MHz @ 20 | 28 | 10 |
| <abbr title="Carrier: Orange Pi R1">Realtek RTL8189ES</abbr> | SDIO | — | 26 | 25 |
| <abbr title="Carrier: Raspberry Pi">Broadcom (brcmfmac)</abbr> | SDIO | 2437 MHz @ 20 | 17 | 24 |
| <abbr title="Carrier: Inovato Quadra">XRadio XR819</abbr> | SDIO | 2437 MHz @ 20 | 12 | 23 |
| <abbr title="Carrier: Cubox i2eX/i4">Broadcom (brcmfmac)</abbr> | SDIO | 2437 MHz @ 20 | 21 | 22 |
| <abbr title="Carrier: NanoPi K2">Broadcom (brcmfmac)</abbr> | SDIO | 2437 MHz @ 20 | 15 | 22 |
| <abbr title="Carrier: Cubietruck">Broadcom (brcmfmac)</abbr> | SDIO | 2437 MHz @ 20 | 14 | 21 |
| <abbr title="Carrier: Banana Pi Pro">Broadcom (brcmfmac)</abbr> | SDIO | 2437 MHz @ 20 | 16 | 19 |
| <abbr title="Carrier: Orange Pi Zero">XRadio XR819</abbr> | SDIO | 2437 MHz @ 20 | 5 | 17 |
| <abbr title="Carrier: Rock 5B Plus">Realtek RTL8723BU 802.11b/g/n</abbr> | USB | 2437 MHz @ 20 | 13 | 17 |
| <abbr title="Carrier: NanoPi R1">Broadcom (brcmfmac)</abbr> | SDIO | 2437 MHz @ 20 | 13 | 15 |
| <abbr title="Carrier: NanoPi Duo">XRadio XR819</abbr> | SDIO | 2437 MHz @ 20 | 1 | 14 |
| <abbr title="Carrier: Orange Pi Zero">MediaTek MT7601</abbr> | USB | 2437 MHz @ 20 | 12 | 13 |

<!-- DUT-STOP -->

## 测试设备

所有适配器都连接到同一个公共**接入点**——一台 [Zyxel NWA130BE（Wi-Fi 7）](https://amzn.to/428dvnH)——因此各板子的吞吐量可以相互比较。受测板子及其无线模块列在上面的[结果](#结果)中。

## 软件与基础设施

[NetBox](https://docs.armbian.com/software/netbox/) 是实验室的权威数据源——每块板子、它的能力与接线。Armbian autotests 框架读取这份清单，并通过自托管 GitHub Actions 驱动每块板子，供电也经由 `armbian/infra` 纳入管理。

## 方法

无线吞吐量是每板 Armbian autotests 流水线的一个步骤。对每块板子：

1. **上电与刷写**——给板子上电，并在硬件允许的情况下刷入干净的 Armbian 镜像；无法干净刷写的板子就地测试。
2. **配置与连接**——配置首次登录、固定的实验室 IP，以及到公共接入点（SSID）的 Wi-Fi 关联，然后验证连通性。
3. **用 iperf3 测量**——板子以客户端身份运行 `iperf3`，绑定到各接口，与实验室中央服务器做双向测试：上行（板子 → 服务器）与下行（`-R`，服务器 → 板子）。有效吞吐量（goodput）以 Mbit/s 记录。
4. **从 NetBox 补全信息**——每条结果都标注接口类型、Wi-Fi 芯片与信道频率/带宽，让每个数字都带着产生它的硬件信息。
5. **恢复与断电**——恢复原有线配置，上传结果，然后给板子断电。

结果按时间序列发布，因此某块板子吞吐量一掉下来，退化就会立即显现。

## 贡献

- 协助我们开发与维护测试系统：你的专业知识能帮助我们增强和优化测试基础设施。贡献你的技能，你就能在确保测试结果准确可靠方面发挥关键作用。

- 捐赠硬件：你捐赠的新硬件——无论是无线适配器还是其他设备——都能帮助我们扩展测试能力。我们特别需要[尚未纳入系统的新型无线适配器](https://www.amazon.de/hz/wishlist/ls/1GA17IGQ2MF0V?ref_=wl_share)。你的捐赠能直接影响测试的广度与深度。

- 加入我们的团队：成为我们这支充满热情、敬业团队的成员。我们正在寻找[认同我们愿景、热衷于开发创新测试解决方案的人](https://forum.armbian.com/staffapplications/)。无论你有技术专长，还是只有学习的热情，这里都有你的位置！

## 其他资源

- [Linux 用 USB Wi-Fi 适配器信息](https://github.com/morrownr/USB-WiFi)
- [Linux 无线官方文档](https://wireless.docs.kernel.org/en/latest/index.html)
- [Armbian 论坛 - 进阶用户 - 开发](https://forum.armbian.com/forum/4-advanced-users-development/)
