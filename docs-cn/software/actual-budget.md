---
title: "Actual Budget"
seo_title: "在 Armbian 上安装 Actual Budget"
description: "在 Armbian 上安装并运行 Actual Budget——用 Actual Budget 打理你的财务。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/ABU001.png
category: "Finance"
comments: true
---

> 译自 [docs/software/actual-budget.md](../../docs/software/actual-budget.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Actual Budget


<!--- section image START from tools/include/images/ABU001.png --->
![Actual Budget](../../docs/images/ABU001.png){ .app-logo }
<!--- section image STOP from tools/include/images/ABU001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://actualbudget.org/docs) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:5443`


<!--- header START from tools/include/markdown/ABU001-header.md --->
[Actual Budget](https://actualbudget.org/) 是一款**免费、开源的个人财务应用**，围绕**信封预算法（envelope budgeting）**构建。

- **注重隐私**：用户可以自行托管数据，或使用加密的云同步。
- **主要功能**：
  - 多账户跟踪
  - 交易导入
  - 可自定义的财务报表
  - 可选通过 PikaPods 等服务同步
- **适合**：想要一款**透明**、**自托管**的专有预算工具替代品的人。

<!--- header STOP from tools/include/markdown/ABU001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Finance → Actual Budget** 安装

该应用没有独立镜像。请先[安装 Armbian 系统镜像](index.md#how-to-install-an-app)，再安装应用。如需应用方面的帮助，请[阅读其文档](https://actualbudget.org/docs)。

~~~ custombash title="CLI install"
armbian-config --cmd ABU001
~~~


<!--- footer START from tools/include/markdown/ABU001-footer.md --->
!!! danger "警告：需要 HTTPS 证书"

    初次安装 Actual 服务器后，你可能会卡在这一步：  
    **"Initializing the connection to the local database..."**

    问题的原因是服务器没有 **HTTPS 证书**。  
    为 Actual 服务器启用 HTTPS 证书后，一切就应该正常了。

    如果配置好 HTTPS 后仍然遇到问题，我们强烈建议到 [Actual Budget Discord 服务器](https://discord.gg/actualbudget)求助——那里的开发者和社区成员都非常友善、乐于助人。


<!--- footer STOP from tools/include/markdown/ABU001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_actualbudget install` |
| 移除 Actual Budget | `armbian-config --api module_actualbudget remove` |
| 清除 Actual Budget（含数据文件夹） | `armbian-config --api module_actualbudget purge` |
| 状态 | `armbian-config --api module_actualbudget status` |
| 帮助 | `armbian-config --api module_actualbudget help` |

---

_Armbian [管理你的财务](finance.md) 软件的一部分。_