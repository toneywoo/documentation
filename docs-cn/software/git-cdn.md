---
title: "git_cdn"
seo_title: "在 Armbian 上安装 git_cdn"
description: "在 Armbian 上安装并运行 git_cdn——git_cdn GitHub 缓存代理安装。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/GCD001.png
category: "Management"
comments: true
---

> 译自 [docs/software/git-cdn.md](../../docs/software/git-cdn.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# git_cdn


git_cdn GitHub 缓存代理安装


<!--- section image START from tools/include/images/GCD001.png --->
![git_cdn](../../docs/images/GCD001.png){ .app-logo }
<!--- section image STOP from tools/include/images/GCD001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://gitlab.com/grouperenault/git_cdn) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:8000`


从 **[armbian-config](../../config/index.md) → Software → Management → git_cdn** 安装

该应用没有独立镜像。请先[安装 Armbian 系统镜像](index.md#how-to-install-an-app)，再安装应用。如需应用方面的帮助，请[阅读其文档](https://gitlab.com/grouperenault/git_cdn)。

~~~ custombash title="CLI install"
armbian-config --cmd GCD001
~~~


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_git_cdn install` |
| 移除 git_cdn | `armbian-config --api module_git_cdn remove` |
| 清除 git_cdn（含缓存文件夹） | `armbian-config --api module_git_cdn purge` |
| 状态 | `armbian-config --api module_git_cdn status` |
| 帮助 | `armbian-config --api module_git_cdn help` |

---

_Armbian [远程文件与管理工具](management.md) 软件的一部分。_