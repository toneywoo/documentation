---
title: "ZeroTier"
seo_title: "在 Armbian 上安装 ZeroTier"
description: "在 Armbian 上安装并运行 ZeroTier——ZeroTier 通过你自己的私有网络连接全球设备。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/ZTR001.png
category: "VPN"
comments: true
---

> 译自 [docs/software/zerotier.md](../../docs/software/zerotier.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# ZeroTier


ZeroTier 通过你自己的私有网络连接全球设备


<!--- section image START from tools/include/images/ZTR001.png --->
![ZeroTier](../../docs/images/ZTR001.png){ .app-logo }
<!--- section image STOP from tools/include/images/ZTR001.png --->


从 **[armbian-config](../../config/index.md) → Software → VPN → ZeroTier** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。

~~~ custombash title="ZeroTier connect devices over your own private network in the world."
armbian-config --cmd ZTR001
~~~


---

_Armbian [虚拟专用网络工具](vpn.md) 软件板块的一部分。_