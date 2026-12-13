---
seo_title: "Armbian 板卡支持等级与维护者规则"
description: "Armbian 面向单板计算机的板卡支持规则与等级：白金、标准与社区维护档位，各自的权益与维护者标准。"
comments: true
---
> 译自 [docs/contribute/board-support-rules.md](../../docs/contribute/board-support-rules.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 板卡支持规则

## 概览

以下支持等级的定义、标准与相互关系：

- [白金支持](#白金支持)
- [标准支持](#标准支持)
- [社区维护](#社区维护)
- [Staging](#staging)

## 白金支持

白金支持保留给与 Armbian 项目的商业合作，不在本文档讨论范围内。 

### 联系我们

请联系 [Armbian](https://www.armbian.com/contact/) 管理层了解更多详情。

## 标准支持

### 权益

* Armbian 将通过其[镜像源网络](../../status/mirrors.md)（背后是自动的最近镜像源选择）发布与分发"稳定"镜像
* Armbian 将发布与分发"滚动"[镜像](https://github.com/armbian/os/releases/latest)（在 GitHub 与各自的下载页面）
* 尽力而为地支持 SBC 维护者，确保其与 [Armbian 构建框架](https://github.com/armbian/build) 内的兼容性
* 尽力而为地提供团队独有的专业知识，协助维护者应对一般性挑战
* 尽力而为地为基本硬件功能提供[自动化测试](https://github.com/armbian/os#latest-smoke-tests-results)
* 尽力而为地从"Armbian 社区基金"向维护者提供补偿 [[1]](https://github.com/sponsors/armbian) [[2]](https://liberapay.com/armbian) [[3]](https://forum.armbian.com/crowdfunding/)

### 要求

一块 SBC 要被视为受支持：

* 必须对 Armbian 项目有益
* Armbian 团队必须确认并同意所有受支持板子的状态
* [板级配置文件](https://github.com/armbian/build/tree/main/config/boards) 的 BOARD_MAINTAINER 中必须预先写明一位带 GitHub ID 的具名"*维护者*"
* 必须有一位具名个人承诺在 Armbian 论坛上为其 SBC 提供"*尽力而为*"的支持
* 维护者必须参与[发布流程](https://docs.armbian.com/releases/release-model/#cutting-a-release)
* 维护者必须在发布流程中签核确认设备已测试、稳定、可以发布
* 维护者必须能物理接触到其所支持的 SBC
* 维护者可以以化名行事，但必须向 Armbian 管理层[披露其真实身份](https://www.armbian.com/update-data/)
* 维护者应出席每周三 CET 晚上 7:00 举行的[开发者会议](https://forum.armbian.com/events/)
* 当全部支持负担由维护者与 Armbian 团队共同承担时，会被标记为"Pro bono"（无偿）

???+ Info "其他注意事项"

    * 如果压在维护者与 Armbian 团队身上的负担太重，[众筹活动](https://forum.armbian.com/crowdfunding/)是否成功将决定支持状态
    * 受支持状态**不**适用于"板子家族"或一组相关的 SBC，而是按板子逐一认定
    * 一个维护者可以支持多台设备，但每台 SBC 都必须满足上述所有要求
    * 任何人都可以成为标准支持 SBC 的维护者
    * 错过重要发布将立即失去"Armbian 标准支持"状态并被降级为"社区维护"状态，除非 Armbian 团队给予豁免

## 社区维护

社区维护设备不处于积极监管或开发之下。Armbian 团队不了解其支持状态。它代表此前 CSC（社区支持配置）与 EOS（支持终止）的合并。随时可能从 Armbian 代码库中移除。保留下来只是出于礼节，以防有社区成员想尝试恢复维护。

社区维护的 SBC 完全由社区支持。

### 权益

* Armbian 将通过其[镜像源网络](https://github.com/armbian/mirror)发布与分发镜像
* Armbian 将发布与分发每日滚动的[镜像](https://github.com/armbian/os/releases/latest) 
* 定期构建软件包并发布到 Armbian 的 apt 仓库
* 镜像未经测试，Armbian 团队不会回应故障，也不会应用任何修复。

### 要求

* 补丁或组件不破坏 Armbian 构建框架
* 补丁或组件不破坏受支持板子或其他 CSC 的构建
* PR（合并请求）需要社区评审。Armbian 团队不会评审与社区支持 SBC 相关的任何代码
* 普遍认为"大多数时候能用"
* 普遍认为会从社区与上游获得定期维护

## Staging

进行中（WIP）状态适用于维护者已承诺支持某块 SBC、但尚未准备好发布稳定镜像的情况。

### 权益

社区维护 SBC 的所有权益同样适用于 Staging。

* 定期/每夜 CLI 镜像由 Armbian 发布
* 尽力而为地支持 SBC 维护者，确保其与 [Armbian 构建框架](https://github.com/armbian/build) 内的兼容性
* 尽力而为地提供团队独有的专业知识，协助维护者应对一般性挑战
* 有资格晋升为标准支持

### 要求

* 必须满足标准支持的标准
* 必须表现出积极的开发活动
* 大多数时候必须能编译成功