---
seo_title: "Armbian 发布模型与时间表"
description: "Armbian 如何发布版本：每日与每周滚动构建、季度点版本（2 月/5 月/8 月/11 月）、发布分支与源码冻结流程，以及版本号规则。"
---

> 译自 [docs/releases/release-model.md](../../docs/releases/release-model.md)｜基线 commit `b37ba3dd`（2026-12-30 随上游 main 重译）｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 发布模型

## 滚动发布

Armbian 为[一组选定的镜像](https://github.armbian.com/release-targets/targets-release-nightly.yaml)提供自动化的**每日**滚动发布版本——即白金级板子加上一份人工挑选的清单，并非每个受支持的目标。此外，**社区构建**为所有[社区维护的板子](https://github.armbian.com/release-targets/targets-release-community-maintained.yaml)**每周**产出。

镜像可在各板子的下载页面获取：<https://www.armbian.com/download>。Armbian 同时填充自己的软件包仓库，因此已安装的系统可以直接以升级方式获得更新。

## 点版本发布

Armbian 采用"列车"式的点版本发布：凡是赶上这趟车的就上车；没赶上的就得等下一班。这让发布周期可预期、易规划，也把责任压到开发者身上——按时把自己的功能准备好。

Armbian 按季度发布，时间在**二月、五月、八月和十一月**底（这样安排是因为十二月的后半段基本没什么进展）。

## 发布周期

开发在 `main` 上持续进行，`main` 始终保持"稳定"和"可部署"——项目不接受期末的"倾倒式"代码提交，所以要**尽早、频繁地提交**。

**发布月**本身用于**稳定软件栈**：功能集成逐渐收尾，重心转向 bug 修复，并在受支持的板子上用真实硬件做测试。软件栈稳定之后，源码被冻结进一个**发布分支**，然后构建并发布发布镜像。

规划与协调不绑定固定日程——它们是**随需进行**的：在 [GitHub](https://github.com/armbian/build/issues)（issue、PR、发布里程碑）、在[论坛](https://forum.armbian.com/)，以及在 [Discord](https://discord.com/invite/armbian) 的社区会议上，随工作落地而展开。

## 发布分支、版本号与标签

分支遵循如下约定：

- **主分支（`main`）** —— 主要开发。始终"稳定"且"可部署"；所有测试都在这里通过。
- **发布分支（如 `v26.8`）** —— 每个发布一个分支，外部源码冻结。

每个发布使用如下版本格式：

**`<major>.<minor>.<revision>`**

`<major>.<minor>` 是发布的**年份与月份**（如 2026 年 8 月即 `26.8`）；修复时递增 `<revision>`。发布版本以这个版本号标识——用到 `26.2` 为止的动物代号命名方案已退役。完整历史见[发布版本](../releases/index.md)。

## 切出发布版本

软件栈稳定后，就从 `main` 切出发布版本：

1. 创建**发布分支**并冻结其外部源码：

    ```bash
    ./compile.sh targets
    cp output/info/git_sources.json config/sources/
    ```

    然后把钉住版本的源码提交进构建框架。
2. 从发布分支打一个 **GitHub release** 标签。发布说明由已合并的 PR 生成（见[发布版本](../releases/index.md)）；如有额外亮点，自行补充。
3. 构建并发布发布镜像，把 Armbian 构建系统指向新发布版本，并更新文档。

发布分支永远不会合并回 `main`；发布之后，它只为严重 bug 与安全漏洞而维护，且只维护到下一个发布为止。