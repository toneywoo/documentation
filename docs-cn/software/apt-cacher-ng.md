---
title: "apt-cacher-ng"
seo_title: "在 Armbian 上安装 apt-cacher-ng"
description: "在 Armbian 上安装并运行 apt-cacher-ng——apt-cacher-ng 缓存代理安装。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/APT001.png
category: "Management"
comments: true
---

> 译自 [docs/software/apt-cacher-ng.md](../../docs/software/apt-cacher-ng.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# apt-cacher-ng


<!--- section image START from tools/include/images/APT001.png --->
![apt-cacher-ng](../../docs/images/APT001.png){ .app-logo }
<!--- section image STOP from tools/include/images/APT001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://www.unix-ag.uni-kl.de/~bloch/acng/) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:3142`


<!--- header START from tools/include/markdown/APT001-header.md --->
**apt-cacher-ng** 是面向 Debian 与 Ubuntu apt 仓库的缓存 HTTP 代理。局域网中第一台获取某个 `.deb` 的主机会将其写入缓存；此后任何其它主机上的 `apt-get install` / `apt-get dist-upgrade` 都直接从本地磁盘提供同一个包——节省外网带宽，把几分钟的升级缩短到几秒。

**主要功能**

- 位于 `deb.debian.org` / `archive.ubuntu.com` / 厂商镜像源之前的透明 HTTP 代理
- 单端口（`3142`）、单容器部署
- 位于 `/acng-report.html` 的按包命中率报告
- 容器重启后缓存仍在——缓存保存在宿主机 bind 挂载上

<!--- header STOP from tools/include/markdown/APT001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Management → apt-cacher-ng** 安装

该应用没有独立镜像。请先[安装 Armbian 系统镜像](index.md#how-to-install-an-app)，再安装应用。如需应用方面的帮助，请[阅读其文档](https://www.unix-ag.uni-kl.de/~bloch/acng/)。

~~~ custombash title="CLI install"
armbian-config --cmd APT001
~~~


<!--- footer START from tools/include/markdown/APT001-footer.md --->
=== "客户端配置"

    在局域网中的每台 apt 主机上：

    ```sh
    echo 'Acquire::http::Proxy "http://<your.IP>:3142";' \
      | sudo tee /etc/apt/apt.conf.d/00aptproxy
    ```

=== "目录"

    - 缓存：`/armbian/apt-cacher-ng/cache/`

=== "查看日志"

    ```sh
    docker logs -f apt-cacher-ng
    ```

<!--- footer STOP from tools/include/markdown/APT001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_aptcacherng install` |
| 移除 apt-cacher-ng | `armbian-config --api module_aptcacherng remove` |
| 清除 apt-cacher-ng（含缓存文件夹） | `armbian-config --api module_aptcacherng purge` |
| 状态 | `armbian-config --api module_aptcacherng status` |
| 帮助 | `armbian-config --api module_aptcacherng help` |

---

_Armbian [远程文件与管理工具](management.md) 软件的一部分。_