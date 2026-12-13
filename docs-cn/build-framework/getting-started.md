---
seo_title: "Armbian 构建宿主机设置与要求"
description: "Armbian 构建框架快速上手：硬件要求、Debian 13 Trixie 或 Docker 宿主机设置，以及克隆仓库来构建 ARM Linux 镜像。"
---

> 译自 [docs/build-framework/getting-started.md](../../docs/build-framework/getting-started.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 入门

## 要求

- x86_64 / aarch64 / riscv64 机器
- 至少 8GB 内存（非 [BTF](https://docs.kernel.org/bpf/btf.html) 构建可更少）以及约 50GB 磁盘空间，用于虚拟机、容器或裸机安装
- **Armbian/Debian 13（Trixie）**用于原生构建，或任何能跑 Docker 的 Linux 用于容器化构建
- **带 WSL2 子系统的 Windows 10/11**，运行 Armbian/Debian 13（Trixie）
- 超级用户权限（配置好 sudo 或 root 访问）。
- 确保你的系统是最新的！比如过旧的 Docker 二进制文件就可能惹出麻烦


## 安装 Docker

构建默认在 Docker 容器内运行（`./compile.sh` 会在其中重新启动自己），所以宿主机需要一个能用的 Docker 安装。

在 **Armbian** 宿主机上，用 `armbian-config` → **Software → Containers → Docker** 安装（见 [Docker](../software/docker.md)）。

在其他 Debian/Ubuntu 宿主机上（包括 WSL2）：

```bash
sudo apt install -y docker.io docker-buildx
```

或遵循 [Docker 官方安装指南](https://docs.docker.com/engine/install/)。


## 克隆仓库

```bash
git clone https://github.com/armbian/build
cd build
```
!!! note
    - 确保构建脚本的完整路径**不含空格**
    - 稳定分支请使用最后一个点版本 `--branch=v24.11`


## 安装宿主机要求

安装构建所需的前置依赖。这一步只需运行一次：

```bash
./compile.sh requirements
```


## 交互式

运行框架：

```bash
./compile.sh
```

??? info "视频"
    <iframe width="939" height="529" src="https://www.youtube.com/embed/kQcEFsXEJEE" frameborder="0" allow="accelerometer; autoplay; clipboard-write; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>


## CLI

```bash
./compile.sh [command] [switch...] [config...]
```

!!! tip "故障排除：'unknown terminal type' 错误"
    运行脚本时，尤其是从现代终端模拟器（如 Ghostty、Kitty、WezTerm）运行时，你可能遇到这样的错误

    'xterm-ghostty': unknown terminal type

    **快速变通办法：** 你可以在运行脚本前强制使用一个更常见的终端类型：
    ```bash
    env TERM=xterm-256color ./compile.sh
    ```

只能指定一个命令。

开关（switch）是参数设置，供构建框架自身使用
（例如 `DEBUG=yes`），或供特定命令使用。

配置文件是 bash shell 脚本，按指定顺序被 source。它们主要用于设置开关，
但也可能设置钩子函数。它们必须位于 `userpatches` 目录中，且必须命名为
`config-${arg}.conf` 或 `config-${arg}.conf.sh`（其中 `${arg}` 是命令行里的
参数）：二选一，不能同时存在。

命令行上设置的开关会覆盖配置文件中的设置，无论它们在命令行上出现的顺序如何。

构建[命令](commands/index.md)与[开关](switches/index.md)的完整列表

示例：

```bash
./compile.sh build \
BOARD=uefi-x86 \
BRANCH=current \
BUILD_DESKTOP=yes \
BUILD_MINIMAL=no \
DESKTOP_ENVIRONMENT=gnome \
DESKTOP_TIER=full \
KERNEL_CONFIGURE=no \
RELEASE=resolute
```

或者，使用设置了所有这些开关的配置文件 `userpatches/config-myboard.conf`：

```bash
./compile.sh build \
myboard
```

!!! question "怎么理解？"

    这条命令将生成一个基于 **Ubuntu 26.04 Resolute** 的 **GNOME 桌面**镜像，
    面向 Intel 硬件（**uefi-x86**），使用 **full** 桌面层级（裸桌面加其捆绑的
    应用集合），内核为 **current** 分支的未修改版本。


## 日志


日志写入 **output/logs**。旧日志（除当前构建外的所有）会被压缩并移动到
**output/logs/archive**。

日志格式有：

- ANSI——带 ANSI 转义码进行颜色编码的文本——\*.log.ans
- ASCII（如果 ansi2txt 可用）——不带颜色编码转义的文本——\*.log
- Markdown 摘要——\*.md
- Raw（如果 RAW_LOG=yes）——包含所有原始日志的 tar 文件——\*.raw.tar

想要详细得多的日志，设置开关 'DEBUG=yes'。

求助时想分享构建日志，设置 `SHARE_LOG=yes`。构建会把日志上传到 Armbian 的
paste 服务（`paste.armbian.com`），并打印一个 URL，你可以把它贴到论坛或
bug 报告里：

```bash
./compile.sh build BOARD=uefi-x86 BRANCH=current SHARE_LOG=yes
```

## GitHub Actions

如果你没有合适的设备自己构建镜像，可以使用我们的
[GitHub Action](https://github.com/marketplace/actions/rebuild-armbian)。

### 最简工作流示例

在你的仓库中创建 `.github/workflows/build.yml`：

```yaml
name: Build Armbian Image
on:
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest # ubuntu-24.04-arm, ubuntu-24.04-riscv
    steps:
      - uses: armbian/build@main
        with:
          armbian_token: ${{ secrets.GITHUB_TOKEN }}
          armbian_board: "uefi-x86" # orangepi5 bananapif3
          armbian_release: "noble" # trixie
          armbian_target: "build"
          armbian_ui: "minimal" # server xfce
          armbian_runner_clean: "yes" # recommended for Github runners
```

该 action 会构建镜像、在你的仓库中创建一个 GitHub Release 并上传构件。

### 输入参考

| 输入 | 必需 | 默认 | 说明 |
|---|---|---|---|
| `armbian_token` | **是** | — | GitHub access token（`GITHUB_TOKEN` 或 PAT） |
| `armbian_board` | 否 | `uefi-x86` | 硬件平台（例如 `orangepi5`、`rock-5b`） |
| `armbian_target` | 否 | `kernel` | 构建目标：`kernel` 或 `build`（完整镜像） |
| `armbian_branch` | 否 | `main` | Armbian 框架分支 |
| `armbian_kernel_branch` | 否 | `current` | 内核分支：`current`、`edge` 等 |
| `armbian_release` | 否 | `noble` | 用户空间发布版本（例如 `noble`、`bookworm`、`trixie`） |
| `armbian_ui` | 否 | `minimal` | `minimal`、`server`，或桌面环境名（例如 `xfce`、`gnome`） |
| `armbian_version` | 否 | *自动* | 覆盖版本号；未设置时补丁级别从 `stable.json` 自动递增 |
| `armbian_compress` | 否 | `sha,img,xz` | 输出压缩方式 |
| `armbian_extensions` | 否 | — | 要启用的构建扩展的逗号分隔列表 |
| `armbian_pgp_key` | 否 | — | 用于镜像签名的 GPG 私钥（存为 secret） |
| `armbian_pgp_password` | 否 | — | GPG 口令（存为 secret） |
| `armbian_release_title` | 否 | `Armbian image` | GitHub Release 标题 |
| `armbian_release_body` | 否 | *（链接到构建工具）* | GitHub Release 正文 |
| `armbian_release_tag` | 否 | *自动* | GitHub Release tag；默认为计算出的版本号 |
| `armbian_release_prerelease` | 否 | `false` | 将 release 发布为 pre-release（对矩阵构建有用；之后可转正） |
| `armbian_download_base_url` | 否 | `https://dl.armbian.com` | 已发布镜像所在的基 URL（用于构造 assets 清单 URL） |
| `armbian_download_repository` | 否 | `archive` | `<base>/<board>/<repo>/` 中的仓库段；空字符串给出扁平的 URL 形式 |
| `armbian_index_url` | 否 | `https://github.armbian.com/armbian-images.json` | 用于充实条目的规范 `armbian-images.json`；空字符串跳过充实 |
| `armbian_artifacts` | 否 | `build/output/images/` | 待上传构件的路径 |
| `armbian_runner_clean` | 否 | — | 设为任何非空值可在 GitHub 托管 runner 上释放磁盘空间 |

### 定制

如果你的仓库包含 `userpatches/` 目录，它会被自动合并进构建框架。这让你
无需 fork 主构建仓库就能添加自定义内核配置、补丁或覆盖文件。

---

**上一篇：**[概览](index.md)

**下一篇：**[构建命令](commands/index.md)

参考：[构建命令](commands/index.md)、[构建开关](switches/index.md)、[用户配置](user-configurations.md)、[板卡配置](board-configuration.md)、[扩展](extensions/index.md)。