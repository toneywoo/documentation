---
title: "Wallos"
seo_title: "在 Armbian 上安装 Wallos"
description: "在 Armbian 上安装并运行 Wallos——Wallos 订阅跟踪器安装。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/WAL001.png
category: "Finance"
comments: true
---

> 译自 [docs/software/wallos.md](../../docs/software/wallos.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Wallos


<!--- section image START from tools/include/images/WAL001.png --->
![Wallos](../../docs/images/WAL001.png){ .app-logo }
<!--- section image STOP from tools/include/images/WAL001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">aarch64</span> <span style="background-color:#fff3bf; color:#7c4d00; padding:3px 6px; border-radius:4px; font-size:90%;">armhf</span> <span style="background-color:#f3d9fa; color:#6a1b9a; padding:3px 6px; border-radius:4px; font-size:90%;">riscv64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://forum.armbian.com/)


<!--- header START from tools/include/markdown/WAL001-header.md --->
Wallos 是一个自托管的财务跟踪与订阅管理应用。它帮助你在一个集中位置监控周期性支出、跟踪订阅、管理你的财务开支承诺。有了 Wallos，你可以直观了解消费模式、设置续订提醒，并掌控你的周期性付款。

这个基于 Docker 的应用以轻量级 Web 服务的形式运行，提供直观的界面来管理你的所有订阅和周期性支出。数据保存在本地 SQLite 数据库中，确保你的财务信息保持私密并处于你的掌控之下。

=== "特性"

    **订阅跟踪**

    - 添加并管理你的所有订阅（Netflix、Spotify、云服务等）
    - 跟踪按月、按年或一次性的付款
    - 按类型对支出分类（流媒体、软件、公用事业等）
    - 设置自定义续订日期和提醒

    **财务概览**

    - 可视化仪表板，展示每月/每年支出总额
    - 按类别和服务提供商细分
    - 支持国际订阅的货币换算
    - 导出数据为 CSV 以便进一步分析

    **数据管理**

    - 为服务提供商上传自定义徽标
    - 本地 SQLite 数据库存储（不依赖云端）
    - 通过 Docker 卷挂载自动备份
    - 导入/导出功能，便于数据移植

=== "访问 Wallos"

    安装完成后，访问以下地址即可打开 Wallos：

    **http://your-server-ip:8282**

    首次访问时，你会被引导完成初始设置：
    1. 创建你的管理员账户
    2. 配置货币偏好
    3. 设置默认类别
    4. 开始添加订阅

=== "数据持久化"

    Wallos 数据存储在 Docker 卷中以实现持久化：

    - **数据库卷**：`/var/www/html/db` → 存储于 `${config_dir}/db`
    - **徽标卷**：`/var/www/html/images/uploads/logos` → 存储于 `${config_dir}/logos`

=== "故障排查"

    **容器无法启动**

    - 检查端口冲突：`docker ps -a | grep wallos`
    - 确认卷挂载存在且权限正确
    - 查看日志：`docker logs wallos`

    **无法访问 Web 界面**

    - 确认容器正在运行：`docker ps | grep wallos`
    - 检查防火墙规则是否放行 8282 端口
    - 远程访问时确认 IP 地址正确

    **重启后数据丢失**

    - 确保 Docker 卷已正确挂载
    - 检查持久化目录没有在重启时被清理
    - 修改前确认已备份 `${config_dir}`

=== "查看日志"

    ```sh
    docker logs -f wallos
    ```

<!--- header STOP from tools/include/markdown/WAL001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Finance → Wallos** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。如需应用帮助，请[阅读其文档](https://forum.armbian.com/)。

~~~ custombash title="CLI install"
armbian-config --cmd WAL001
~~~


<!--- footer START from tools/include/markdown/WAL001-footer.md --->
**主要使用场景**

个人财务管理

- **订阅一览**：在一个地方跟踪所有周期性付款
- **预算规划**：清楚了解你每月在订阅上花多少钱
- **续订提醒**：不再漏付款项，也不再忘记取消不想要的服务
- **成本优化**：找出可取消的未使用或重复的订阅

家庭财务

- **共享仪表板**：多位家庭成员可访问同一实例
- **分类**：按人或类别整理支出
- **全面掌握**：完整了解家庭的周期性支出

小微企业

- **服务跟踪**：监控软件订阅、SaaS 工具和商业服务
- **支出分类**：区分个人订阅和商业订阅
- **财务规划**：预测周期性成本，更好地管理预算

<!--- footer STOP from tools/include/markdown/WAL001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_wallos install` |
| 移除 Wallos 订阅跟踪器 | `armbian-config --api module_wallos remove` |
| 清除 Wallos 订阅跟踪器 | `armbian-config --api module_wallos purge` |

---

_Armbian [Manage your finances](finance.md) 软件板块的一部分。_