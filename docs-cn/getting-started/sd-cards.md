---
title: 选择 SD 卡
seo_title: "为 Armbian 选择 SD 卡"
description: "如何为 Armbian 挑选可靠的 SD 卡：应用性能等级（A1/A2）、买什么样的、品牌、避开假货，以及用 F3 或 H2testw 验证卡。"
---

> 译自 [docs/getting-started/sd-cards.md](../../docs/getting-started/sd-cards.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 选择 SD 卡

在超过 95% 的「Armbian 无法启动」或稳定性报告中，原因是 **SD 卡**或**电源（适配器）**——不是板子，也不是镜像。Armbian 无法在不可靠的存储上可靠运行，所以你选的卡和板子本身同样重要。

## 为什么卡很重要

单板计算机把卡当作它的**系统盘**使用：持续的小块随机读写，而不是相机那种大块顺序传输。大家熟悉的*速度等级*（Class 10、U1/U3、V30）只评定**顺序**吞吐量。对操作系统来说真正重要的是**随机 IOPS**，SD 协会将其单独评定为[**应用性能等级**](https://www.sdcard.org/developers/overview/application/index.html)——A1 与 A2。

| 应用性能等级 | | 最低随机读取 | 最低随机写入 | 最低持续顺序写入 |
|---|---|---|---|---|
| Class 1 (A1) | ![a1-logo](../../docs/images/a1-logo.png) | 1500 4K IOPS | 500 4K IOPS | 10 MB/s |
| Class 2 (A2) | ![a2-logo](../../docs/images/a2-logo.png) | 4000 4K IOPS | 2000 4K IOPS | 10 MB/s |

## 买什么样的

选一张符合以下条件的卡：

- **A1 或 A2 等级。** 在 Armbian 上，A2 并不比 A1 慢或支持少——如果用不到 A2 卡的命令队列特性，它的表现就和 A1 一样，绝不会更差。两个等级都行；新买时 A2 是更稳妥的目标。
- 至少 **UHS-I、U3 / V30**——更快的顺序写入也能加快烧写和大文件写入。
- **32 GB 或更大**——小卡磨损更快，而且镜像加更新需要空间。
- 来自**口碑好的品牌。** A1/A2 卡**不是**某一家厂商独有的：Samsung、SanDisk、Lexar、Kingston 等都产出合适的 A1/A2 卡。从可信卖家那里选一个评价好的型号。

对于 **7x24 小时、日志密集或写入密集**的用途，**高耐用**卡（市面上以行车记录仪和监控摄像头用途宣传的那种）比普通消费卡耐用得多。

避开：

- **SD Express** 卡——SD Express 卡也带传统 SD/UHS-I 接口，所以在普通读卡器里照样能用，但大多数 SBC 的读卡器用不了它的 PCIe/NVMe 通道，所以相比一张好的 UHS-I 卡你没有得到任何东西。只有当你的板子文档明确支持 SD Express 时才买。
- **无名或便宜得可疑**的卡和来路不明的商品页面——假货很常见（见下文）。

!!! tip "延伸阅读"
    社区维护的 [SwitchRoot SD 卡指南](https://wiki.switchroot.org/wiki/sd-card-guide)有按品牌的最新基准测试和一份要避开的卡列表。它的排名、基准测试与兼容性说明是在 Nintendo Switch（DDR200、hekate）上测的，不一定适用于 Armbian 的板子或读卡器——把它们当作起点，而不是对你硬件的判决。不过其中关于假卡的建议放之四海而皆准。

## 在信任之前先检查卡

假卡和濒坏的卡是启动与损坏问题的最大单一成因。**验证每一张新卡**——以及任何你怀疑的卡——使用：

- [F3](https://fight-flash-fraud.readthedocs.io/en/stable/)（Linux/macOS），或
- [H2testw](https://www.heise.de/download/product/h2testw-50539)（Windows）。

两者都会写满卡再读回，所以**用空卡测试，并先备份卡上的一切**（H2testw 的完整测试需要卡是格式化的）。这能发现虚报容量的[假卡](https://www.happybison.com/reviews/how-to-check-and-spot-fake-micro-sd-card-8/)，并暴露读写错误——**买回来就立刻做**，这样在依赖它之前还能退掉坏卡。它无法保证真卡以后不会坏。

## 重复利用旧卡

用过的卡写入性能可能已经下降。写入 Armbian 之前，先运行 SD 协会的 [SD Memory Card Formatter](https://www.sdcard.org/downloads/formatter/)——它会按 SD 规范预期的文件系统和对齐方式重写整张卡，这可能有帮助（[背景讨论](https://forum.armbian.com/topic/954-sd-card-performance/page/3/&tab=comments#comment-49811)）。如果卡之后仍然慢或报错，就换掉它。

有了好卡之后，继续[把镜像写入介质](writing-the-image.md)。