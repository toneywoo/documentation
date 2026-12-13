---
title: 选择 Armbian 镜像
description: "为你的板子挑选合适的 Armbian 镜像：Debian 还是 Ubuntu、minimal、server 还是 desktop，以及 vendor、current、edge 与 legacy 内核分支。"
---

> 译自 [docs/getting-started/choosing-an-image.md](../../docs/getting-started/choosing-an-image.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 选择镜像

如果你的硬件在[支持列表](../index.md#支持哪些硬件)里，推荐的入门方式是使用 **[Armbian Imager](https://imager.armbian.com/)** 一步完成：选择你的板子、下载合适的镜像并烧写；或者也可以从 [https://www.armbian.com/download/](https://www.armbian.com/download/) 手动下载镜像，再用 Armbian Imager 烧写。

<!-- TODO: add some information about using the user interface on the site -->


## Debian 还是 Ubuntu

如果没有特别的偏好或需求，我们推荐使用基于 Ubuntu 的 Armbian 镜像。


## Minimal、Server 还是 Desktop

对每块板子，我们通常提供以下几种类型的镜像：

- **Minimal**——轻量 CLI，只带最精简的软件包，没有图形界面环境
- **Server**——服务器版，预装标准工具，没有图形界面环境
- **Desktop**——功能完整的桌面镜像

有些板子由于硬件限制只提供 minimal 镜像。


## Vendor、Current、Edge 还是 Legacy

某些情况下我们提供带不同固件的镜像。它们的硬件支持程度不同，可以这样分类：

- **vendor** 包含厂商提供的内核，通常硬件支持最好，但软件包版本可能过时，缺少一些通用修复 <!-- TODO: phrasing -->
- **current** 紧跟最新的 [Linux 主线 LTS 内核](https://www.kernel.org/category/releases.html)，大多数情况下是_最佳选择_。

以下镜像仅在没有其他镜像可选、或你想参与测试时使用：

- **edge** 顾名思义，是最前沿的/开发中的/最新的稳定版。它只做自动化测试，随时可能出问题，仅推荐有经验的进阶用户使用。
- **legacy** 是旧的稳定 current 内核。当_没有 current_ 可用，或它工作不正常时使用。

不过，内核支持程度始终取决于板子家族。如果你这里的情况有什么东西工作不正常，你随时可以试试带其他内核的镜像，或者用 [armbian-config](../config/index.md) 更换内核。


## 滚动发布版本

<!-- TODO: this might be too much here; explanation could go into development docs, or appendix maybe?? -->

滚动发布版本适合想要最前沿软件包、并且有能力修复一次糟糕更新可能造成损失的 Linux 爱好者。如果你在生产环境中需要稳定，或者作为新手用户想少点心，请跳过滚动发布版本。它们的支持质量达不到合适的水平！

``` mermaid
graph LR
  A[Hardware] --> B{Armbian kernel};
  B -->|legacy| C["rolling release"];
  B -->|vendor| C["rolling release"];
  B -->|current| C["rolling release"];
  B -->|edge| C["rolling release"];
  B -->|legacy| X["point release"];
  B -->|vendor| X["point release"];
  B -->|current| X["point release"];
  B -->|edge| X["point release"];


  C ---->|minimal| E[Debian or Ubuntu];
  C ---->|server| F[Debian or Ubuntu];
  C ---->|desktop| G[Debian or Ubuntu];

  X ---->|minimal| E[Debian or Ubuntu];
  X ---->|server| F[Debian or Ubuntu];
  X ---->|desktop| G[Debian or Ubuntu];
```

!!! danger

    **不要**在生产环境中使用滚动发布版本或 edge 镜像。它们的用途是测试，以及向开发者提供有建设性的[反馈](https://forum.armbian.com/forum/4-development/)。


## 下载与校验

确定好要的镜像后，每个镜像的下载由三个独立的文件组成：

- **.xz** 压缩镜像文件
- 用于下载校验的 **.sha 文件**（可选）
- 用于镜像鉴真的 **.asc 文件**（可选）

下载这些文件后，我们建议检查压缩镜像文件的完整性与真实性。

!!! question "如何检查下载完整性？"

    你的下载有可能以某种方式损坏，所以我们为每个镜像发布校验和/哈希。你可以把镜像的 SHA-256 哈希与 `.sha` 文件中的值做比较。

    在 Windows 上，你可以下载并使用 [QuickHash GUI](https://www.quickhash-gui.org/download/quickhash-v3-1-0-windows/)，按界面中的说明操作。Linux 与 macOS 用户只需在压缩镜像与校验和文件所在目录执行：

    ```sh
    sha256sum -c Armbian_25.2.1_Bananapicm4io_bookworm_current_6.12.13_minimal.img.xz.sha
    ```

    如果输出类似下面这样，说明完整性校验通过：

    ```sh
    Armbian_25.2.1_Bananapicm4io_bookworm_current_6.12.13_minimal.img.xz: OK
    ```

!!! question "如何检查下载真实性？"

    我们所有镜像都经过数字签名，因此可以检查其真实性。Linux 与 macOS 用户可能需要先安装所需工具：Debian/Ubuntu 可以用 `sudo apt-get install gnupg `，macOS 用 `brew install gnupg `。Windows 用户可以[从这里安装 GnuPG](https://gnupg.org/download/)。要检查真实性，你需要用于签署镜像的公钥。这个密钥可以从 keyserver 或 Debian/Ubuntu 软件包仓库获取（这一步只需做一次）：

    ```sh
    # download public keys either from a keyserver
    gpg --keyserver hkp://keyserver.ubuntu.com --recv-key DF00FAF1C577104B50BF1D0093D6889F9F0E78D5
    gpg --keyserver hkp://keyserver.ubuntu.com --recv-key 8CFA83D13EB2181EEF5843E41EB30FAF236099FE
    # or from the repository server
    wget -O- https://apt.armbian.com/armbian.key | gpg --import -
    ```

    执行下面这条命令进行验证。

    ```sh
    gpg --verify Armbian_25.2.1_Bananapicm4io_bookworm_current_6.12.13_minimal.img.xz.asc
    ```

    输出会随 GnuPG 版本不同而有所差异，但结果应该与下面类似。可以安全地忽略 `WARNING: This key is not certified with a trusted signature!` 这条消息。

    ```sh
    gpg: Signature made Thu Feb 13 11:53:18 2025 CET
    gpg:                using RSA key DF00FAF1C577104B50BF1D0093D6889F9F0E78D5
    gpg: Good signature from "Igor Pecovnik <igor@++++++++++++.com>" [unknown]
    gpg:                 aka "Igor Pecovnik (Ljubljana, Slovenia) <igor.++++++++++++@gmail.com>" [unknown]
    gpg: WARNING: This key is not certified with a trusted signature!
    gpg:          There is no indication that the signature belongs to the owner.
    Primary key fingerprint: DF00 FAF1 C577 104B 50BF  1D00 93D6 889F 9F0E 78D5
    ```

    如果有什么问题，输出会类似这样：

    ```sh
    gpg: Signature made Thu Feb 13 11:53:18 2025 CET
    gpg:                using RSA key DF00FAF1C577104B50BF1D0093D6889F9F0E78D5
    gpg: BAD signature from "Igor Pecovnik <igor@++++++++++++>" [unknown]
    ```

---

**上一篇：**[入门指南](index.md)

**下一篇：**[把镜像写入介质](writing-the-image.md)

返回[入门指南](index.md)总览。