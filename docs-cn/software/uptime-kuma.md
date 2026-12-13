---
title: "Uptime Kuma"
seo_title: "在 Armbian 上安装 Uptime Kuma"
description: "在 Armbian 上安装并运行 Uptime Kuma——自托管的 Uptime Kuma 监控工具。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/UPK001.png
category: "Monitoring"
comments: true
---

> 译自 [docs/software/uptime-kuma.md](../../docs/software/uptime-kuma.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Uptime Kuma


<!--- section image START from tools/include/images/UPK001.png --->
![Uptime Kuma](../../docs/images/UPK001.png){ .app-logo }
<!--- section image STOP from tools/include/images/UPK001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://github.com/louislam/uptime-kuma/wiki) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:3001`


<!--- header START from tools/include/markdown/UPK001-header.md --->
[Uptime Kuma](https://github.com/louislam/uptime-kuma) 是一个类似于 \"Uptime Robot\" 的自托管监控工具。
它提供了一个美观、易用的 Web 仪表盘，可监控 HTTP(s)、TCP、Ping 等多种类型的服务。

当服务宕机时，你可以通过 Telegram、Discord、Slack、电子邮件以及许多其他集成收到即时通知。

<!--- header STOP from tools/include/markdown/UPK001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Monitoring → Uptime Kuma** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。如需应用帮助，请[阅读其文档](https://github.com/louislam/uptime-kuma/wiki)。

~~~ custombash title="CLI install"
armbian-config --cmd UPK001
~~~


<!--- footer START from tools/include/markdown/UPK001-footer.md --->
=== "访问 Web 界面"

    - 用户名/密码：在首次登录 Web 界面时设置

=== "功能"

    - 监控 HTTP(s) / TCP / HTTP(s) 关键词 / HTTP(s) JSON 查询 / Ping / DNS 记录 / Push / Steam 游戏服务器 / Docker 容器的在线状态
    - 漂亮、响应式、快速的 UI/UX
    - 通过 Telegram、Discord、Gotify、Slack、Pushover、电子邮件（SMTP）及 90 多种通知服务发送通知，完整列表点击这里查看
    - 20 秒间隔
    - 多语言
    - 多个状态页
    - 把状态页映射到特定域名
    - Ping 图表
    - 证书信息
    - 代理支持
    - 2FA 支持

<!--- footer STOP from tools/include/markdown/UPK001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_uptimekuma install` |
| 移除 Uptime Kuma | `armbian-config --api module_uptimekuma remove` |
| 清除 Uptime Kuma（含数据文件夹） | `armbian-config --api module_uptimekuma purge` |
| 状态 | `armbian-config --api module_uptimekuma status` |
| 帮助 | `armbian-config --api module_uptimekuma help` |

---

_Armbian [实时监控、指标收集与在线状态](monitoring.md) 软件板块的一部分。_