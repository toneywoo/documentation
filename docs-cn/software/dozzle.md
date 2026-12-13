---
title: "Dozzle"
seo_title: "在 Armbian 上安装 Dozzle"
description: "在 Armbian 上安装并运行 Dozzle——Dozzle 实时 Docker 日志查看器。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/DOZ001.png
category: "Monitoring"
comments: true
---

> 译自 [docs/software/dozzle.md](../../docs/software/dozzle.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Dozzle


<!--- section image START from tools/include/images/DOZ001.png --->
![Dozzle](../../docs/images/DOZ001.png){ .app-logo }
<!--- section image STOP from tools/include/images/DOZ001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://dozzle.dev/) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:8888`


<!--- header START from tools/include/markdown/DOZ001-header.md --->
Dozzle 是一款轻量的实时 Docker 日志查看器，为监控所有 Docker 容器的日志提供了一种简单高效的方式。与复杂的日志方案不同，Dozzle 提供了精简的界面来查看日志，没有数据库或重度资源占用的负担。

**主要功能：**

- **实时日志流：** 实时查看各 Docker 容器生成的日志，自动更新与滚动。

- **搜索与过滤：** 借助内置搜索功能快速定位特定日志条目，并按名称或状态过滤容器。

- **日志级别色彩编码：** 不同日志级别自动着色，轻松识别日志严重性，让错误和警告一目了然。

- **多容器视图：** 以分屏视图同时监控多个容器，便于关联不同服务的事件。

- **响应式 Web 界面：** 通过现代、响应式的 Web 界面，可在任何设备上查看日志，在桌面、平板和移动设备上都能顺畅使用。

- **轻量资源占用：** 用 Go 构建、为效率而设计，与更沉重的日志方案相比，Dozzle 占用的系统资源极少。

- **无需认证：** 部署简单，没有复杂的认证；生产环境建议通过反向代理加以保护。

Dozzle 直接连接 Docker socket 读取容器日志，无需对现有容器或应用做任何改动。对于需要快速访问容器日志、又不想引入完整日志管理系统之复杂性的开发者和系统管理员来说，它是理想方案。

如需更多信息和使用示例，请访问官方 [Dozzle 文档](https://dozzle.dev/)。

<!--- header STOP from tools/include/markdown/DOZ001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Monitoring → Dozzle** 安装

该应用没有独立镜像。请先[安装 Armbian 系统镜像](index.md#how-to-install-an-app)，再安装应用。如需应用方面的帮助，请[阅读其文档](https://dozzle.dev/)。

~~~ custombash title="CLI install"
armbian-config --cmd DOZ001
~~~


<!--- footer START from tools/include/markdown/DOZ001-footer.md --->
=== "查看日志"

    查看 Dozzle 容器的实时日志：

    ```sh
    docker logs -f dozzle
    ```

=== "安全注意事项"

    Dozzle 不包含内置认证。生产环境中请考虑：

    - 部署在带认证的反向代理之后（例如 SWAG、Nginx）
    - 使用防火墙规则将访问限制在受信任的网络
    - 为远程查看日志配置 VPN 访问

=== "故障排查"

    如果 Dozzle 无法显示某些容器的日志：

    - 确认 Docker socket 已正确挂载
    - 检查容器是否有可用日志：`docker logs <container_name>`
    - 确认 Dozzle 容器正在运行：`docker ps | grep dozzle`

<!--- footer STOP from tools/include/markdown/DOZ001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_dozzle install` |
| 移除 Dozzle | `armbian-config --api module_dozzle remove` |
| 清除 Dozzle | `armbian-config --api module_dozzle purge` |
| 状态 | `armbian-config --api module_dozzle status` |
| 帮助 | `armbian-config --api module_dozzle help` |

---

_Armbian [实时监控、指标采集与运行状态](monitoring.md) 软件的一部分。_