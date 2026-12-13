---
title: "GH runners"
seo_title: "在 Armbian 上安装 GH runners"
description: "在 Armbian 上安装并运行 GH runners——用于 Armbian 自动化的 GitHub 运行器。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/GHR001.png
category: "Armbian"
comments: true
---

> 译自 [docs/software/gh-runners.md](../../docs/software/gh-runners.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# GH runners


<!--- section image START from tools/include/images/GHR001.png --->
![GH runners](../../docs/images/GHR001.png){ .app-logo }
<!--- section image STOP from tools/include/images/GHR001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">aarch64</span> <span style="background-color:#fff3bf; color:#7c4d00; padding:3px 6px; border-radius:4px; font-size:90%;">armhf</span> <span style="background-color:#f3d9fa; color:#6a1b9a; padding:3px 6px; border-radius:4px; font-size:90%;">riscv64</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://forum.armbian.com/)


<!--- header START from tools/include/markdown/GHR001-header.md --->
该模块为 Armbian 项目自动化 GitHub 自托管运行器的安装、卸载和状态检查。它支持批量操作，并在交互式运行时通过对话框提示获取用户输入。

<!--- header STOP from tools/include/markdown/GHR001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Armbian → GH runners** 安装

该应用没有独立镜像。请先[安装 Armbian 系统镜像](index.md#how-to-install-an-app)，再安装应用。如需应用方面的帮助，请[阅读其文档](https://forum.armbian.com/)。

~~~ custombash title="CLI install"
armbian-config --cmd GHR001
~~~


<!--- footer START from tools/include/markdown/GHR001-footer.md --->
=== "支持的命令"

- **`install`**  
  使用提供的配置或交互式提示的值，安装一个或多个 GitHub 运行器。

- **`purge` / `remove`**  
  根据提供的运行器名称序列和目标组织或仓库移除运行器。

- **`status`**  
  静默检查系统上当前是否有正在运行的 `actions.runner` 服务。

=== "可用的开关"

| 开关             | 说明                                                                 |
|--------------------|-----------------------------------------------------------------------------|
| `gh_token`         | 具有管理员权限、用于管理自托管运行器的 GitHub token。               |
| `runner_name`      | 运行器系列的名称前缀（默认：`armbian`）。                     |
| `start`            | 运行器系列的起始序号（例如 `01`）。                              |
| `stop`             | 运行器系列的结束序号（例如 `05`）。                                |
| `label_primary`    | 第一个运行器的标签（默认：`alfa`）。                              |
| `label_secondary`  | 其它运行器的标签（默认：`fast,images`）。                     |
| `organisation`     | GitHub 组织名（默认：`armbian`）。                              |
| `owner`            | GitHub 用户或组织所有者（用于仓库级运行器）。            |
| `repository`       | GitHub 仓库名（用于仓库级运行器）。                       |

=== "行为"

- **仅在交互模式下**通过 `dialog` 提示用户补齐缺失的开关。
- 支持使用连续编号（`start` 到 `stop`）批量安装运行器。
- 调用内部的 `actions.runner.install` 和 `actions.runner.remove` 辅助函数。
- 若有运行器服务处于活动状态则返回 `0`，否则返回 `1`（供脚本使用）。
- 检查状态时会抑制错误与输出，以便在后台使用时保持静默。

<!--- footer STOP from tools/include/markdown/GHR001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_armbian_runners install` |
| 移除用于 Armbian 自动化的 GitHub 运行器 | `armbian-config --api module_armbian_runners remove` |

---

_Armbian [Armbian 基础设施服务](armbian.md) 软件的一部分。_