---
seo_title: "更新与升级 Armbian"
description: "用 armbian-config 工具在 Armbian 单板计算机上应用系统更新并执行 Debian 与 Ubuntu 发行版升级。"
comments: true
---

> 译自 [docs/config/updates.md](../../docs/config/updates.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 系统更新


系统更新与发行版升级

## 固件


启用 Armbian 固件升级


<!--- section image START from tools/include/images/UPD001.png --->
![固件](../../docs/images/UPD001.png)
<!--- section image STOP from tools/include/images/UPD001.png --->


<!--- header START from tools/include/markdown/UPD001-header.md --->
**启用 Armbian 固件升级**管理 Armbian 固件（内核 + u-boot + firmware）软件包在包管理器中是被保持（hold）还是解除保持。通过移除或设置保持状态，它控制固件更新是否会随常规的 `apt update` 与 `apt upgrade` 流程自动应用。这让用户既能冻结固件版本以求稳定，也能启用更新以获得更好的硬件支持。

<!--- header STOP from tools/include/markdown/UPD001-header.md --->


~~~ bash title="Firmware"
armbian-config --cmd UPD001
~~~


~~~ bash title="Disable Armbian firmware upgrades"
armbian-config --cmd UPD002
~~~



## 滚动（Rolling）


将系统切换到滚动软件包仓库


<!--- header START from tools/include/markdown/ROLLIN-header.md --->
每日滚动仓库直接来自开发分支，提供频繁更新的软件包。它能让你获得最新特性、缺陷修复与硬件支持改进，但可能引入不稳定或回归问题。这个通道面向测试、开发，以及以稳定性换最新更新的用户。

<!--- header STOP from tools/include/markdown/ROLLIN-header.md --->


~~~ bash title="Rolling"
armbian-config --cmd ROLLIN
~~~


## 稳定（Stable）


将系统切换到稳定软件包仓库


<!--- header START from tools/include/markdown/STABLE-header.md --->
稳定仓库提供经过充分测试、面向生产环境的软件包。这个通道的更新以稳定性、长期可靠性与最小风险为先，确保系统在没有意外变化的情况下保持安全运行。只有经过大量测试后，才会引入关键缺陷修复与必要改进。

<!--- header STOP from tools/include/markdown/STABLE-header.md --->


~~~ bash title="Stable"
armbian-config --cmd STABLE
~~~


## 稳定发行版升级


将发行版升级到最新稳定版 / LTS


<!--- header START from tools/include/markdown/STD001-header.md --->
稳定 / LTS 升级会把你的系统迁移到更新版本的 Debian 或 Ubuntu，带来更新的系统软件包，以及长期的安全修复与缺陷补丁。这让它们成为日常可靠使用的最安全选择。

!!! Warning "稳定升级的风险"

    发行版升级属于实验性质，**不受 Armbian 支持**。使用风险自负。

    即便是 LTS → LTS 升级（例如 **Debian Bookworm → Trixie**、**Ubuntu Jammy → Noble**）也带有一定风险：

    - **依赖损坏**——某些软件包可能升级失败或被移除。  
    - **配置覆盖**——本地修改可能被默认值替换。  
    - **停机**——升级失败可能需要控制台访问、手动恢复，甚至完全重装。  

    由于 Armbian 把上游 Debian/Ubuntu 与自定义板级支持包集成在一起，升级在某些设备上仍可能触发**意外损坏**。  

<!--- header STOP from tools/include/markdown/STD001-header.md --->


~~~ bash title="Stable Distro Upgrade"
armbian-config --cmd STD001
~~~


<!--- footer START from tools/include/markdown/STD001-footer.md --->
最佳实践

1. **备份你的数据**（系统与配置）。  
2. 升级生产系统前，**先在备用设备或 SD 卡上测试**。  
3. **阅读目标发行版的官方发行说明**：  
- [Armbian FAQ：我可以升级我的用户空间版本吗（比如 Bookworm→Trixie 或 Jammy→Noble）？](../../user-guide/faq.md#can-i-upgrade-my-userspace-flavor-like-bookworm-trixie-or-jammy-noble)  
- [Debian 升级说明](https://www.debian.org/releases/trixie/release-notes/upgrading.en.html)  
- [Ubuntu 发行版升级指南](https://documentation.ubuntu.com/server/how-to/software/upgrade-your-release/)  
4. **确保你有控制台访问**（串口、HDMI + 键盘、SSH）。  
5. 如果连续运行时间与稳定性比保留旧环境更重要，**考虑全新安装**。  

<!--- footer STOP from tools/include/markdown/STD001-footer.md --->


## 非稳定发行版升级


将发行版升级到滚动非稳定版


<!--- header START from tools/include/markdown/UNS001-header.md --->
非 LTS 发布版本面向想要最新特性的**开发者、测试者与爱好者**——**不适用于生产系统**。  

!!! Warning "非稳定升级的风险"

    发行版升级属于实验性质，**不受 Armbian 支持**。使用风险自负。

    - **极大概率损坏**——依赖、引导器或内核可能失败。  
    - **生命周期短**——需要频繁重新升级（大约每 6–9 个月一次）。  
    - **未完成的特性**——软件包可能是实验性的，或未得到完整支持。  
    - **Armbian 兼容性**——与板级支持包的集成测试较少。  

<!--- header STOP from tools/include/markdown/UNS001-header.md --->


~~~ bash title="Unstable Distro Upgrade"
armbian-config --cmd UNS001
~~~


## 移除 Watchtower


禁用 Docker 镜像自动更新（Watchtower，已无人维护）


~~~ bash title="Remove Watchtower"
armbian-config --cmd WTC002
~~~


## 软件包


启用自动软件包更新。


<!--- section image START from tools/include/images/UNAT01.png --->
![软件包](../../docs/images/UNAT01.png)
<!--- section image STOP from tools/include/images/UNAT01.png --->


<!--- header START from tools/include/markdown/UNAT01-header.md --->
无人值守升级（unattended upgrades）会在无需人工干预的情况下，自动在你的系统上安装安全更新与重要的软件包更新。它通过静默应用补丁，帮助你的系统保持安全、稳定与最新。行为完全可配置——你可以控制升级哪些软件包、设置重启选项，并自定义通知或日志记录。

<!--- header STOP from tools/include/markdown/UNAT01-header.md --->


~~~ bash title="Packages"
armbian-config --cmd UNAT01
~~~


~~~ bash title="Configure automatic package updates"
armbian-config --cmd UNAT02
~~~


~~~ bash title="Disable automatic package updates"
armbian-config --cmd UNAT03
~~~