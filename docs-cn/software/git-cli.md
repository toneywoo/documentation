---
title: "Git CLI"
seo_title: "在 Armbian 上安装 Git CLI"
description: "在 Armbian 上安装并运行 Git CLI——用于克隆和管理仓库的工具安装（git）。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/GIT001.png
category: "DevTools"
comments: true
---

> 译自 [docs/software/git-cli.md](../../docs/software/git-cli.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Git CLI


用于克隆和管理仓库的工具安装（git）


<!--- section image START from tools/include/images/GIT001.png --->
![Git CLI](../../docs/images/GIT001.png){ .app-logo }
<!--- section image STOP from tools/include/images/GIT001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> <span style="background-color:#fff3bf; color:#7c4d00; padding:3px 6px; border-radius:4px; font-size:90%;">armhf</span> <span style="background-color:#f3d9fa; color:#6a1b9a; padding:3px 6px; border-radius:4px; font-size:90%;">riscv64</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://git-scm.com/doc)


从 **[armbian-config](../../config/index.md) → Software → Dev Tools → Git CLI** 安装

该应用没有独立镜像。请先[安装 Armbian 系统镜像](index.md#how-to-install-an-app)，再安装应用。如需应用方面的帮助，请[阅读其文档](https://git-scm.com/doc)。

~~~ custombash title="CLI install"
armbian-config --cmd GIT001
~~~


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_git-cli install` |
| 移除用于克隆和管理仓库的工具（git） | `armbian-config --api module_git-cli remove` |
| 状态 | `armbian-config --api module_git-cli status` |
| 帮助 | `armbian-config --api module_git-cli help` |

---

_Armbian [开发应用与工具](dev-tools.md) 软件的一部分。_