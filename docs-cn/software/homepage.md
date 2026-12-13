---
title: "Homepage"
seo_title: "在 Armbian 上安装 Homepage"
description: "在 Armbian 上安装并运行 Homepage——Homepage 起始页/应用仪表盘安装。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/HPG001.png
category: "Management"
comments: true
---

> 译自 [docs/software/homepage.md](../../docs/software/homepage.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Homepage


<!--- section image START from tools/include/images/HPG001.png --->
![Homepage](../../docs/images/HPG001.png){ .app-logo }
<!--- section image STOP from tools/include/images/HPG001.png --->


<span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://gethomepage.dev/configs/) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:3021`


<!--- header START from tools/include/markdown/HPG001-header.md --->
[gethomepage](https://gethomepage.dev/) 是一款快速、完全静态、高度可定制的应用仪表盘，专为现代自托管环境打造。凭借**全代理**架构和**零运行时**，它在组织与访问你的服务方面提供出色的速度、安全性和简洁性。

它支持**超过 100 种服务集成**和**多种语言**，开箱即用即提供实时状态显示和动态资源监控。通过 **YAML 文件**或自动 **Docker 标签发现**进行配置毫不费力，让设置和管理顺畅无阻。

*主要功能*

- **静态前端**：没有服务端运行时，性能极快。
- **安全代理**：无需直接暴露即可安全访问内部服务。
- **服务集成**：原生支持 Docker、Kubernetes、Grafana、Proxmox、Home Assistant 等。
- **简单配置**：用 YAML 或 Docker 标签管理布局与服务。
- **国际化**：提供多种语言的翻译。
- **灵活主题**：用主题、布局和样式进行个性化。
- **部署简单**：可通过 Docker、Kubernetes 或任何静态托管平台托管。

---

无论经营的是小型家庭实验室还是完整的服务器集群，**gethomepage** 都提供了一种时尚、强大且安全的条理化方式。

<!--- header STOP from tools/include/markdown/HPG001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Management → Homepage** 安装

该应用没有独立镜像。请先[安装 Armbian 系统镜像](index.md#how-to-install-an-app)，再安装应用。如需应用方面的帮助，请[阅读其文档](https://gethomepage.dev/configs/)。

~~~ custombash title="CLI install"
armbian-config --cmd HPG001
~~~


<!--- footer START from tools/include/markdown/HPG001-footer.md --->
=== "访问 Web 界面"

    - 用户名/密码：无

    配置：请参考官方手册 <https://gethomepage.dev/configs/>

=== "目录"

    - 安装目录：`/armbian/homepage`
    - 站点配置目录：`/armbian/homepage/config`

=== "查看日志"

    ```sh
    docker logs -f homepage
    ```

<!--- footer STOP from tools/include/markdown/HPG001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_homepage install` |
| 移除 Homepage | `armbian-config --api module_homepage remove` |
| 清除 Homepage（含数据文件夹） | `armbian-config --api module_homepage purge` |
| 状态 | `armbian-config --api module_homepage status` |
| 帮助 | `armbian-config --api module_homepage help` |

---

_Armbian [远程文件与管理工具](management.md) 软件的一部分。_