---
title: "Syncthing"
seo_title: "在 Armbian 上安装 Syncthing"
description: "在 Armbian 上安装并运行 Syncthing——Syncthing 持续文件同步。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/STC001.png
category: "Media"
comments: true
---

> 译自 [docs/software/syncthing.md](../../docs/software/syncthing.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Syncthing


<!--- section image START from tools/include/images/STC001.png --->
![Syncthing](../../docs/images/STC001.png){ .app-logo }
<!--- section image STOP from tools/include/images/STC001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://docs.syncthing.net/) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:8884`


<!--- header START from tools/include/markdown/STC001-header.md --->
Syncthing 用开放、可信、去中心化的方案取代专有的同步与云服务。你的数据只属于你自己，你理应可以选择它存储在哪里、是否分享给某个第三方，以及如何通过互联网传输。

<!--- header STOP from tools/include/markdown/STC001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Media → Syncthing** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。如需应用帮助，请[阅读其文档](https://docs.syncthing.net/)。

~~~ custombash title="CLI install"
armbian-config --cmd STC001
~~~


<!--- footer START from tools/include/markdown/STC001-footer.md --->
=== "访问 Web 界面"

    - 用户名/密码：默认没有，但强烈建议为这个容器设置密码。方法是进入 Actions -> Settings -> 为 Web UI 设置用户/密码。

=== "目录"

    - 安装目录：`/armbian/syncthing`
    - 站点配置目录：`/armbian/syncthing/config`
    - 数据目录：`/armbian/syncthing/data1` `/armbian/syncthing/data2`

=== "查看日志"

    ```sh
    docker logs -f syncthing
    ```

<!--- footer STOP from tools/include/markdown/STC001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_syncthing install` |
| 移除 Syncthing | `armbian-config --api module_syncthing remove` |
| 清除 Syncthing（含数据文件夹） | `armbian-config --api module_syncthing purge` |
| 状态 | `armbian-config --api module_syncthing status` |
| 帮助 | `armbian-config --api module_syncthing help` |

---

_Armbian [Media servers, organizers and editors](media.md) 软件板块的一部分。_