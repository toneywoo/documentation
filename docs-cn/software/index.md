---
seo_title: "Armbian 软件：在单板计算机上安装应用与服务"
description: "使用 armbian-config 在 Armbian 单板计算机上安装自托管应用与服务：面向媒体服务器、仪表盘、VPN 等的 Docker 与原生软件包。"
---

> 译自 [docs/software/index.md](../../docs/software/index.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Armbian 软件

面向嵌入式系统的轻量、安全、优化服务

<a id="how-to-install-an-app"></a>

!!! info "如何安装应用"

    应用没有自己的镜像。请先安装 Armbian 系统镜像，然后在上面安装应用。

    1. 为你的板子[选择 Armbian 系统镜像](../getting-started/choosing-an-image.md)，并[将它写入 SD 卡](../getting-started/writing-the-image.md)。
    2. [启动板子并登录](../getting-started/first-boot-and-login.md)。
    3. 运行 `armbian-config`。选择 **Software**，然后选择类别，再选择应用。

    如需应用本身的帮助，请阅读该应用自己的文档。每个应用页面都附有链接。

## 概览

**Armbian Software** 可通过 `armbian-config` 工具访问，让你能够快速部署各种**预配置应用与高级服务**——从诊断工具、媒体服务器到仪表盘和容器编排平台。大多数服务以**Docker 容器**形式提供，专门针对 Armbian 操作系统和受支持硬件做过优化；也有一部分以**原生安装**形式提供，适合轻量或性能敏感的场景。

## 安装与维护

每次安装都是相互隔离的，设计上着眼于**干净的部署与卸载**。主要特性包括：

- **一条命令安装**，带合理的默认值  
- 卸载后**不留残余文件或悬空容器**  
- 通过 Docker 网络和卷映射实现**服务隔离**  
- **支持手动与自动更新**，[包括容器镜像刷新](../../config/updates.md#docker-images)
- 每日测试的 [CI 流水线](https://github.com/armbian/configng/actions/workflows/unit-tests.yml)确保软件定义始终可靠，并与最新系统变更保持兼容  

所有配置都经过精简，**开箱即用**，减少手动干预或深厚技术知识的需要。

## 安全与管理

每个服务都运行在**专用的 Docker 网络桥**上，隔离应用流量，带来**增强的安全性**和性能。主要管理优势包括：

- 可选的自动重启与镜像更新  
- 与 `journalctl` 或 Docker 日志的原生日志集成  
- 干净的回滚与轻松的问题排查  
- 支持加密卷与 HTTPS 反向代理

这些特性使该平台既适合**原型验证**，也适合**长期部署**。不过，少数特定服务——通常是那些需要底层硬件访问或高级网络功能的——可能仍需在宿主机网络上直接运行，而不是在隔离的 Docker 桥内。

## 硬件支持

| 架构 | 支持级别 | 说明 |
|--------------|----------------|-------|
| <span style="background-color:#d0ebff; color:#003865; padding:3px 6px; border-radius:4px; font-size:90%;">x86_64</span>       | ✅ 完全         | 适合服务器、迷你 PC |
| <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span>        | ✅ 完全         | 适合服务器与单板计算机 |
| <span style="background-color:#fff3bf; color:#7c4d00; padding:3px 6px; border-radius:4px; font-size:90%;">armhf</span>        | ⚠️ 部分      | 受上游容器支持限制 |
| <span style="background-color:#f3d9fa; color:#6a1b9a; padding:3px 6px; border-radius:4px; font-size:90%;">riscv64</span>      | ⚠️ 部分      | 实验性，生态成长中 |

安装可能包含针对特定硬件的调优以获得最佳性能。

## 为什么使用它

- 流行容器化应用的**一键部署**  
- 由 Armbian 社区维护的**精选、经过测试、安全**的软件  
- **安装干净、卸载容易**——没有系统杂乱或依赖地狱  
- **针对 Armbian 支持的硬件优化**，配置精细调校  
- **开销极小**，适合嵌入式、无头或远程系统  
- **维护轻松**，集成更新与监控工具  
- **面向互联网的服务**，包括反向代理和网络桥