---
title: "NetBox"
seo_title: "在 Armbian 上安装 NetBox"
description: "在 Armbian 上安装并运行 NetBox——NetBox 基础设施资源建模工具安装。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/NBOX01.png
category: "Management"
comments: true
---

> 译自 [docs/software/netbox.md](../../docs/software/netbox.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# NetBox


<!--- section image START from tools/include/images/NBOX01.png --->
![NetBox](../../docs/images/NBOX01.png){ .app-logo }
<!--- section image STOP from tools/include/images/NBOX01.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://netbox.readthedocs.io/en/stable/) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:8222`


<!--- header START from tools/include/markdown/NBOX01-header.md --->
**NetBox** 是一款开源的基础设施资源建模（IRM）工具，用于管理和记录网络与数据中心资产。

依赖要求（自动安装）

- [Redis](redis.md)
- [Postgres SQL](postgresql.md)

主要特性

- **IP 地址管理（IPAM）**：跟踪 IP 网络、地址和 VRF。
- **数据中心基础设施管理（DCIM）**：对机架、设备、连接等进行建模。
- **机密管理**：安全地存储凭据及其他敏感数据。
- **可扩展 API 与 Webhook**：与外部系统集成。
- **自定义字段与脚本**：让 NetBox 贴合你所在组织的需求。

NetBox 最初由 DigitalOcean 开发，被网络工程师和系统管理员广泛采用，用于为自动化维护权威数据源。

[官方网站](https://netbox.dev/)

<!--- header STOP from tools/include/markdown/NBOX01-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Management → NetBox** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。如需应用帮助，请[阅读其文档](https://netbox.readthedocs.io/en/stable/)。

~~~ custombash title="CLI install"
armbian-config --cmd NBOX01
~~~


<!--- footer START from tools/include/markdown/NBOX01-footer.md --->
=== "默认凭据"

    - 用户名：`admin`
    - 密码：*（在设置过程中设定）*
    - API 令牌：*在 UI 中或通过 Django shell 生成*

=== "目录"

    - 配置：`/armbian/netbox/config/`
    - 脚本：`/armbian/netbox/scripts/`
    - 报告：`/armbian/netbox/reports/`

=== "查看日志"

    ```sh
    docker logs -f netbox
    ```

=== "管理服务"

    ```sh
    docker exec -it netbox bash
    ```

<!--- footer STOP from tools/include/markdown/NBOX01-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_netbox install` |
| 移除 NetBox | `armbian-config --api module_netbox remove` |
| 清除 NetBox（含数据文件夹） | `armbian-config --api module_netbox purge` |
| 状态 | `armbian-config --api module_netbox status` |
| 帮助 | `armbian-config --api module_netbox help` |

---

_Armbian [Remote File & Management tools](management.md) 软件板块的一部分。_