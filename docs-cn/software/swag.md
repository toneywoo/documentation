---
title: "SWAG"
seo_title: "在 Armbian 上安装 SWAG"
description: "在 Armbian 上安装并运行 SWAG——SWAG 反向代理。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/SWAG01.png
category: "WebHosting"
comments: true
---

> 译自 [docs/software/swag.md](../../docs/software/swag.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# SWAG


<!--- section image START from tools/include/images/SWAG01.png --->
![SWAG](../../docs/images/SWAG01.png){ .app-logo }
<!--- section image STOP from tools/include/images/SWAG01.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://github.com/linuxserver/docker-swag) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:443`


<!--- header START from tools/include/markdown/SWAG01-header.md --->
SWAG（Secure Web Application Gateway）搭建一个带 php 支持的 Nginx Web 服务器和反向代理，并内置 certbot 客户端，自动生成和续期免费的 SSL 服务器证书（Let's Encrypt）。它还包含用于防御入侵的 fail2ban。

输入所需信息后，你的服务器就会拥有一个自动更新的 SSL 安全网站！你可以为这个网站挂接多个服务，例如：https://my.server.com/netdata 会运行一个 [Netdata](https://www.netdata.cloud/) 实例。

=== "要求"

    - 这台计算机的 80 和 443 端口必须向互联网开放
    - 你的域名（myserver.mydomain.com）的 DNS 服务器应指向你的路由器 WAN 地址
    - 务必设置额外的 .htpasswd 用户名和密码，避免你的服务在无密码保护的情况下暴露

=== "目录"

    - 配置目录：`/armbian/swag/config/`
    - 网站根文件夹：`/armbian/swag/config/www/`
    - 反向代理配置示例：`/armbian/swag/config/nginx/proxy-confs/`

=== "高级设置"

    - 请遵循这份全面的指南：<https://github.com/linuxserver/docker-swag>

<!--- header STOP from tools/include/markdown/SWAG01-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Web Hosting → SWAG** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。如需应用帮助，请[阅读其文档](https://github.com/linuxserver/docker-swag)。

~~~ custombash title="CLI install"
armbian-config --cmd SWAG01
~~~


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_swag install` |
| 移除 SWAG | `armbian-config --api module_swag remove` |
| 清除 SWAG（含数据文件夹） | `armbian-config --api module_swag purge` |
| 状态 | `armbian-config --api module_swag status` |
| 设置 SWAG 反向代理 .htpasswd | `armbian-config --api module_swag password` |
| 帮助 | `armbian-config --api module_swag help` |

---

_Armbian [Web 服务器、LEMP、反向代理与 Let's Encrypt SSL](web-hosting.md) 软件板块的一部分。_