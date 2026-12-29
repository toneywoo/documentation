---
seo_title: "Armbian 发布自动化与 CI 流水线"
description: "Armbian 发布自动化与 CI：各仓库负责什么、构建列表与推荐镜像如何生成、如何运行发布构建，以及软件包如何到达 apt.armbian.com。"
---

> 译自 [docs/contribute/automation.md](../../docs/contribute/automation.md)｜基线 commit `b37ba3dd`（2026-12-30 随上游 main 重译）｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 发布自动化

Armbian 的发布自动化分布在四个仓库中。搞清楚某块归哪个仓库管就成功了一大半——本页描述的几乎每项改动都是对其中之一发起的 PR（合并请求）。

| 仓库 | 负责 |
|:--|:--|
| [`armbian/build`](https://github.com/armbian/build) | 构建框架本身（`compile.sh`）、板子配置、内核补丁 |
| [`armbian/ci`](https://github.com/armbian/ci) | 构建流水线：每个编译制品与镜像的 workflow |
| [`armbian/armbian.github.io`](https://github.com/armbian/armbian.github.io) | 构建列表生成、仓库发布、镜像源、下载页面 |
| [`armbian/os`](https://github.com/armbian/os) | 第三方软件包定义（`external/*.conf`） |

???+ note
    构建 workflow 原先住在 `armbian/os`，已迁移到 `armbian/ci`。`armbian/os` 里仍然存在的 `complete-artifact-matrix-*.yml` 文件已被取代，不再运行。该仓库本身**没有**退役——它仍是第三方软件包的权威来源，对 `external/` 提交 PR 仍是添加或更新的方式。

???+ note
    要监控 Armbian action 脚本的状态与执行细节，请访问 [https://actions.armbian.com/](https://actions.armbian.com/)

## 准备构建列表

本节所有内容都派生自 [`image-info.json`](https://github.armbian.com/image-info.json)，它由构建框架通过 `./compile.sh inventory-boards` 生成。除了[手动覆盖](#手动覆盖)下的文件，这里没有需要手工维护的东西。

### 目标生成

构建目标 YAML 文件由 [`generate_targets.py`](https://github.com/armbian/armbian.github.io/blob/main/scripts/generate_targets.py) 生成，提交到 `armbian.github.io` 的 `data` 分支，该分支通过 [github.armbian.com](https://github.armbian.com/) 提供服务。请从那里读取而不是从分支读取——分支上的 `data/release-targets/x` 对应 Web 上的 `https://github.armbian.com/release-targets/x`：

| 生成的文件 | 消费方 | 计划 |
|:--|:--|:--|
| [`targets-release-standard-support.yaml`](https://github.armbian.com/release-targets/targets-release-standard-support.yaml) | [`build-standard-support.yml`](https://github.com/armbian/ci/actions/workflows/build-standard-support.yml) | 手动 |
| [`targets-release-apps.yaml`](https://github.armbian.com/release-targets/targets-release-apps.yaml) | [`build-apps.yml`](https://github.com/armbian/ci/actions/workflows/build-apps.yml) | 手动 |
| [`targets-release-nightly.yaml`](https://github.armbian.com/release-targets/targets-release-nightly.yaml) | [`build-nightly.yml`](https://github.com/armbian/ci/actions/workflows/build-nightly.yml) | 每天 02:30 UTC |
| [`targets-release-community-maintained.yaml`](https://github.armbian.com/release-targets/targets-release-community-maintained.yaml) | [`build-community.yml`](https://github.com/armbian/ci/actions/workflows/build-community.yml) | 每周四 23:00 UTC |

???+ note
    要改动目标生成逻辑，请对 [`scripts/generate_targets.py`](https://github.com/armbian/armbian.github.io/blob/main/scripts/generate_targets.py) 提交 PR。

### 推荐镜像

下载页面与 [Armbian imager](https://imager.armbian.com/) 上的推荐镜像来自一个正则表达式映射文件 [`exposed.map`](https://github.armbian.com/release-targets/exposed.map)，由同一个脚本生成。

示例：

```text
bananapim7/archive/Armbian_[0-9].*Bananapim7_bookworm_vendor_[0-9]*.[0-9]*.[0-9]*_minimal.img.xz
bananapim7/archive/Armbian_[0-9].*Bananapim7_noble_vendor_[0-9]*.[0-9]*.[0-9]*_gnome-kisak_desktop.img.xz
```

每块板子最多两个模式：

1. **Debian 最小镜像**，当前分支。
2. 按硬件类别选的第二个镜像——有视频的板子给桌面，无头板子给最小镜像。

LoongArch 是例外，只给第一个模式。

???+ tip
    每个模式里内嵌的 Debian 与 Ubuntu 代号**不是**固定的。它们取自 YAML 文件上次生成时所用的代号，稳定板与社区板可能用不同的代号。推理这个文件时不要硬编码代号——当一块板子的推荐镜像从网站上悄悄消失时，代号不匹配是要检查的第一件事。

![标准支持镜像](../../docs/images/standard-support-images.png)

### 基于硬件的板子分类

板子按架构与 GPU 能力分类，以选择桌面环境：

|**类别** | **条件** | **桌面（nightly/community）**|
|:--|:--|:--|
| **快速 HDMI** | 带视频的 ARM64/x86，不在慢速列表里 | GNOME |
| **慢速 HDMI** | 32 位 ARM，或慢速列表中的 SoC | XFCE |
| **无头** | 板子设置 `DESKTOP_SUPPORT="no"`（清单：`BOARD_HAS_VIDEO` 为 false） | 仅 CLI |
| **RISC-V** | `ARCH = riscv64` | XFCE |
| **LoongArch** | `ARCH = loongarch64` | 仅 CLI |

**慢速列表**（给 XFCE）：

- 32 位 ARM（`arm`、`armhf`）
- Allwinner `sun50iw*`、`sun55iw*`——H5/H6/H616 及同类
- Amlogic `meson-gxbb`、`meson-gxl`、`meson-g12a`、`meson-g12b`、`meson-sm1`——S905X/S912/S905X2/S922X/A311D
- Nuvoton MA35D1
- NXP i.MX93——只有 2D 的 Vivante GC520L，没有可用的 OpenGL
- Nexell S5P6818——Mali-400 只支持 GLES2，低于 Mutter 的要求
- Rockchip RK3328、RK3399、RK3399PRO

有一块板子是按个体而不是按家族分类的：`mba62xx-tqma62xx`（TI AM625 / PowerVR AXE-1-16M），GNOME 的跨 GPU EGLImage 共享会让屏幕卡在 fbcon 上。它更大一点的兄弟 `mba67xx-tqma67xx` 不受影响。

其余带视频的板子都算**快速**，给 GNOME。

???+ note
    RISC-V 桌面镜像固定使用自己的 Ubuntu 代号，独立于通用的 Ubuntu 占位符，因为最新的 rootfs 在那边时不时会坏。应用镜像完全跳过 `armhf`、`riscv64` 与 `loongarch64`。

### 自动扩展

快速 HDMI 板子会自动获得 `v4l2loopback-dkms`（Video4Linux loopback 设备支持）。

???+ warning
    `mesa-vpu` 以前也在这里添加。它已**退役**——职责移入了 `armbian-config` 的 `module_desktops`，扩展已从构建框架中移除。仍在引用它的目标文件、脚本或说明都是过时的。

自动扩展与手动扩展是**合并**的，绝不会互相替换。

### 手动覆盖

覆盖文件位于 `main` 分支的 [`release-targets/`](https://github.com/armbian/armbian.github.io/tree/main/release-targets)。四个目标列表各有自己的一对：

| 文件 | 作用 |
|:--|:--|
| `targets-release-<list>.blacklist` | 把板子排除出自动生成长 |
| `targets-release-<list>.manual` | 添加自定义构建目标 |

其中 `<list>` 是 `standard-support`、`apps`、`nightly`、`community-maintained` 之一。

另有三个文件调节生成器：

- [`targets-extensions.map`](https://github.com/armbian/armbian.github.io/blob/main/release-targets/targets-extensions.map)——为板子添加专属扩展。
- `targets-extensions.map.blacklist`——从一块本来会获得某扩展的板子上移除该扩展。
- `exposed.map.overrides.yaml`——为推荐镜像偏离算法默认值的板子或家族覆盖推荐镜像模式，通常是厂商 BSP。

扩展映射格式——注意 `ENABLE_EXTENSIONS` 前的**双冒号**，解析器匹配的就是它：

```text
BOARD[:branch[:branch...]]::ENABLE_EXTENSIONS="ext1,ext2"
```

一个分支、多个分支与所有分支：

```text
recomputer-rk3576-devkit:vendor::ENABLE_EXTENSIONS="seeed-extension"
khadas-vim1s:legacy:current:edge::ENABLE_EXTENSIONS="image-output-oowow"
khadas-edge2:::ENABLE_EXTENSIONS="image-output-oowow"
```

???+ warning
    一行如果缺少字面上的 `::ENABLE_EXTENSIONS=` 会被静默跳过——没有警告、没有报错，扩展就是不会出现。一个单冒号，或者用 `ENABLE_EXTENSIONS:` 而不是 `=`，都足以让这个条目丢掉。

### 下载页面的内核描述

每个内核分支可以带一个可选描述，由 [generate-build-lists workflow](https://github.com/armbian/armbian.github.io/blob/main/.github/workflows/generate-build-lists.yaml) 生成，发布到 [`kernel-description.json`](https://github.armbian.com/release-targets/kernel-description.json)。

描述来自 `image-info.json`，通过基于模板的分类（current/edge/legacy/vendor/custom）生成，带符合版本的命名与平台特定的优化细节。

### 测试

目标生成**没有 PR 阶段的测试**。对 `armbian.github.io` 的 PR 上只运行板子资产校验与打标签，所以对 `generate_targets.py` 的改动要等生成器下次运行时才第一次得到检验。评审时请据此留意，事后检查 `data` 分支上生成的 YAML。

## 为标准支持镜像做发布准备

???+ info
    手动执行与[发布版本管理员角色](index.md#发布版本管理员)绑定。

手动运行以生成：

- 特定设备的一组镜像
- 特定维护者的一组镜像
- 一整套稳定发布镜像（默认）

**注意**：

- 这只是为发布准备镜像，不会推送到下载页面
- 你只能生成 [`targets-release-standard-support.yaml`](https://github.armbian.com/release-targets/targets-release-standard-support.yaml) 中定义的镜像
- 各镜像生成 workflow 是编译自同一模板的，大体相同，只在默认值上有差异

### 1. 打开 [workflow](https://github.com/armbian/ci/actions/workflows/build-standard-support.yml) 并点击

![运行 Workflow](../../docs/images/run-workflow.png)

### 2. 选择板子

![Workflow](../../docs/images/complete-artifact-matrix-standard-support.png)

**Bump version**：触发全系统版本号提升。
**Version override**：设定要发布的版本号。

版本由目标仓库上的 GitHub releases 驱动——没有版本文件可改。稳定构建复用最新的 `X.Y.Z` 发布，除非设置了 `versionOverride`；用 override 来播种一个新发布或选择不同版本。Nightly 构建选取最新的 `<base>-trunk.N` 发布并把 `N` 加一。

### 3. 运行 workflow

![构建](../../docs/images/run-worflow-button.png)

**（约 15 分钟。网络问题可能拖到数小时。）**

镜像会落在 [https://fi.mirror.armbian.de/incoming/](https://fi.mirror.armbian.de/incoming/) 的 incoming 文件夹中**你的 GitHub 用户名**目录下。确认它们可用后，通知 [@igorpecovnik](https://github.com/igorpecovnik) 把它们移到官方下载页面。随后自动化会在 15–30 分钟内刷新下载索引。

下载页面与 [Armbian imager](https://imager.armbian.com/) 读取**同一个数据源**——[`armbian-images.json`](https://github.armbian.com/armbian-images.json)，由该刷新重建——所以到达下载页面的镜像在 imager 中同样可用，没有单独的发布步骤。它是否作为*推荐*镜像提供，取决于是否匹配某个 [`exposed.map`](#推荐镜像) 模式。

### 附加选项

每个硬件目标会产出多个镜像，自动分入：

- 桌面发布版
- 服务器与 IoT 发布版
- 专用应用

可自定义的选项：

- 构建框架构建分支——`main`（trunk）或 `vXX.X`（上一个稳定发布版）
- Bump version（全系统）
- Version override
- 板子（仅一块）
- 维护者（某维护者的所有板子）

## 为应用镜像做发布准备（发布版本管理员）

手动运行以生成：

- 特定设备的一组应用镜像
- 特定维护者的一组应用镜像
- 一整套应用镜像（默认）

**注意**：

- **应用镜像在构建成功后 10–15 分钟发布**
- 你只能生成 [`targets-release-apps.yaml`](https://github.armbian.com/release-targets/targets-release-apps.yaml) 中定义的应用
- `armhf`、`riscv64` 与 `loongarch64` 板子被排除在应用镜像之外

### 1. 打开应用 [workflow](https://github.com/armbian/ci/actions/workflows/build-apps.yml) 并点击

![运行 Workflow](../../docs/images/run-workflow.png)

### 2. 选择应用

![Workflow](../../docs/images/complete-artifact-matrix-standard-support.png)

**Version override**：用它让镜像保持在同一版本下，但绝不低于[上一个发布版本](https://docs.armbian.com/releases/)。

### 3. 运行应用 workflow

![构建](../../docs/images/run-worflow-button.png)

**（约 15 分钟。网络问题可能拖到数小时。）**

镜像托管在 [https://github.com/armbian/distribution/releases](https://github.com/armbian/distribution/releases)，一次性全部发布。下载页面在成功运行后 15–30 分钟内刷新。

![专用应用镜像](../../docs/images/dedicated-applications.png)

### 附加选项

与标准支持相同的一组：构建框架构建分支、bump version、version override、板子、维护者。

## 仓库更新（定时任务/发布版本管理员）

从构建框架在 GitHub 上的 OCI 制品缓存，以及第三方仓库（Chrome、Chromium、Code、Discord、Thunderbird、Firefox 等）拉取软件包，然后推送到：

- `apt.armbian.com`——只添加新软件包
- `beta.armbian.com`——整个仓库从头重建

它在制品生成完成时自动运行，也可以由发布版本管理员手动启动。

### 输入

| 输入 | 默认 | 作用 |
|:--|:--|:--|
| `download_external` | true | 镜像第三方软件包。关掉则只重新发布 Armbian 自己的软件包。 |
| `purge_external` | true | 下载前清除旧的第三方软件包版本。 |

第三方下载分成四个块并发执行，每块把矩阵过滤为 `index % 4`，因为单个 `strategy.matrix` 被 GitHub 限制在 256 个条目。

### 1. 打开仓库 [workflow](https://github.com/armbian/armbian.github.io/actions/workflows/infrastructure-repository-update.yml) 并点击

![运行 Workflow](../../docs/images/run-workflow.png)

### 2. 运行仓库 workflow

![构建](../../docs/images/run-worflow-button.png)

**（约 60 分钟。）**

### 第三方软件包

第三方源在 [`armbian/os`](https://github.com/armbian/os) 的 [`external/*.conf`](https://github.com/armbian/os/tree/main/external) 中定义，每个软件包一个文件，由 [Sync 3rd party packages](https://github.com/armbian/armbian.github.io/blob/main/.github/workflows/infrastructure-download-external.yml) workflow 镜像。要添加或更新，请对该目录提交 PR；PR 上会运行一个校验 workflow。

每个 `.conf` 至少设置上游 `URL`、套件 `KEY`、`METHOD`（Debian 仓库用 `aptly`，GitHub release 资产用 `gh`，单一 URL 用 `direct`）、目标 `RELEASE` 与 `ARCH` 列表，以及一个 `GLOB` 过滤器。改名为 `*.conf.disabled` 的文件会被跳过。

## 构建所有制品（定时任务）

[build-all workflow](https://github.com/armbian/ci/actions/workflows/build-all.yml) 为 [`targets-all-not-eos.yaml`](https://github.com/armbian/ci/blob/main/userpatches/targets-all-not-eos.yaml) 中的每个目标生成制品缓存。它在夜间每两小时运行一次，外加 08:00 与 14:00 UTC，也可以手动运行。

它预填充镜像构建所消费的缓存。镜像 workflow 仍会在同一次运行中构建任何缺失的所需制品，所以冷缓存只会拖慢构建，不会弄坏它。

配套的 [build-all-stable workflow](https://github.com/armbian/ci/actions/workflows/build-all-stable.yml) 每周一 18:00 UTC 重建稳定分支，并自动提升补丁版本号。

## 构建滚动发布镜像（定时任务）

[build-nightly workflow](https://github.com/armbian/ci/actions/workflows/build-nightly.yml) 生成 [`targets-release-nightly.yaml`](https://github.armbian.com/release-targets/targets-release-nightly.yaml) 中的 nightly（滚动发布）镜像，每天 02:30 UTC 运行，也可手动运行。

构建成功后下载页面会[自动](https://github.com/armbian/armbian.github.io/actions/workflows/data-update-download-index.yml)刷新。

![构建](../../docs/images/rolling-releases.png)

## 构建社区维护镜像（定时任务）

[build-community workflow](https://github.com/armbian/ci/actions/workflows/build-community.yml) 根据 [`targets-release-community-maintained.yaml`](https://github.armbian.com/release-targets/targets-release-community-maintained.yaml) 构建 CSC/TVB 板子，每周四 23:00 UTC。这些镜像的文件名带 `community_` 前缀。

## 为 PR 构建制品（管理员/PR）

为 PR 中的代码构建制品。当 PR 的标签被设为 **Build** 时启动，需要管理员权限。