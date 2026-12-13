---
title: "AdGuardHome"
seo_title: "在 Armbian 上安装 AdGuardHome"
description: "在 Armbian 上安装并运行 AdGuardHome——AdGuardHome DNS 黑洞。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/ADG001.png
category: "DNS"
comments: true
---

> 译自 [docs/software/adguardhome.md](../../docs/software/adguardhome.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# AdGuardHome


<!--- section image START from tools/include/images/ADG001.png --->
![AdGuardHome](../../docs/images/ADG001.png){ .app-logo }
<!--- section image STOP from tools/include/images/ADG001.png --->


<span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://github.com/AdguardTeam/AdGuardHome/wiki) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:3000`


<!--- header START from tools/include/markdown/ADG001-header.md --->
AdGuard Home 是一款全网（network-wide）软件，充当 DNS 服务器和广告拦截器。它在 DNS 层面拦截广告、跟踪器和恶意网站，也就是说它为连接到网络的所有设备过滤内容。它还提供了家长控制、日志记录和隐私保护等附加功能。从本质上讲，它就像你的设备与互联网之间的网关，在不良内容到达你的设备之前就将其拦截。

<!--- header STOP from tools/include/markdown/ADG001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → DNS → AdGuardHome** 安装

该应用没有独立镜像。请先[安装 Armbian 系统镜像](index.md#how-to-install-an-app)，再安装应用。如需应用方面的帮助，请[阅读其文档](https://github.com/AdguardTeam/AdGuardHome/wiki)。

~~~ custombash title="CLI install"
armbian-config --cmd ADG001
~~~


<!--- footer START from tools/include/markdown/ADG001-footer.md --->
=== "访问 Web 界面"

    - 用户名/密码：admin / 首次登录 Web 界面时生成

=== "目录"

    - 安装目录：`/armbian/adguardhome/`
    - 配置目录：`/armbian/adguardhome/confdir`
    - 工作目录：`/armbian/adguardhome/workdir`

=== "用法"

    - 你正在其上安装应用的服务器会自动切换到这个 DNS
    - 在你的台式机上，把这台服务器的 IP 地址设为 DNS
    - 全网范围：在路由器的 DNS 设置中填入这台服务器的 IP 地址

=== "黑名单与白名单"

    网页上有很多站点提供 AdGuard Home 的黑名单和白名单。当你想要比标准安装更强的拦截效果时，可以使用它们。一些示例如下：

    - [WaLLy3K 的大型黑名单集合](https://firebog.net/)
    - [Phishing Army 黑名单](https://phishing.army/)
    - [anudeepND 的白名单集合](https://github.com/anudeepND/whitelist)

=== "查看日志"

    ```sh
    docker logs -f adguardhome
    ```

<!--- footer STOP from tools/include/markdown/ADG001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_adguardhome install` |
| 清除 AdGuardHome（含数据文件夹） | `armbian-config --api module_adguardhome remove` |
| 清除 | `armbian-config --api module_adguardhome purge` |
| 状态 | `armbian-config --api module_adguardhome status` |
| 帮助 | `armbian-config --api module_adguardhome help` |

---

_Armbian [全网广告拦截服务器](dns.md) 软件的一部分。_