---
title: "SolidPing"
seo_title: "在 Armbian 上安装 SolidPing"
description: "在 Armbian 上安装并运行 SolidPing——SolidPing 可用性与合成监控。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/SPG001.png
category: "Monitoring"
comments: true
---

> 译自 [docs/software/solidping.md](../../docs/software/solidping.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# SolidPing


<!--- section image START from tools/include/images/SPG001.png --->
![SolidPing](../../docs/images/SPG001.png){ .app-logo }
<!--- section image STOP from tools/include/images/SPG001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://docs.solidping.io) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:4000`


<!--- header START from tools/include/markdown/SPG001-header.md --->
[SolidPing](https://github.com/fclairamb/solidping) 是一个自托管的可用性与合成监控工具，用 Go 编写，默认存储在 SQLite 中。
它可以检查 HTTP、DNS、TCP、ICMP、TLS 证书、数据库、消息队列、cron 任务心跳等，并提供状态页、事件和告警功能。

<!--- header STOP from tools/include/markdown/SPG001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Monitoring → SolidPing** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。如需应用帮助，请[阅读其文档](https://docs.solidping.io)。

~~~ custombash title="CLI install"
armbian-config --cmd SPG001
~~~


<!--- footer START from tools/include/markdown/SPG001-footer.md --->
=== "访问 Web 界面"

    Web 界面可通过 **4000** 端口访问：

    - URL：`http://<your.IP>:4000`
    - 电子邮件：`admin@solidping.io`
    - 密码：`solidpass`（首次登录时会要求你修改）

=== "目录"

    - 数据：`/armbian/solidping/`

=== "查看日志"

    ```sh
    docker logs -f solidping
    ```

<!--- footer STOP from tools/include/markdown/SPG001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_solidping install` |
| 移除 SolidPing | `armbian-config --api module_solidping remove` |
| 清除 SolidPing（含数据文件夹） | `armbian-config --api module_solidping purge` |
| 状态 | `armbian-config --api module_solidping status` |
| 帮助 | `armbian-config --api module_solidping help` |

---

_Armbian [实时监控、指标收集与在线状态](monitoring.md) 软件板块的一部分。_