---
seo_title: "Armbian 构建代理与镜像开关"
description: "让 Armbian 构建经由代理和更快的镜像进行：HTTP/HTTPS 代理、内核、U-Boot 与 GitHub 下载镜像、git 代理以及地区预设。"
---

> 译自 [docs/build-framework/switches/proxies-mirrors.md](../../../docs/build-framework/switches/proxies-mirrors.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../../INDEX.md)

# 镜像

让源码下载和软件包获取经由 HTTP 代理、更快的地区镜像或 git 代理进行——在公司代理之后，或所在地区访问默认上游较慢时很有用。

#### USE_MAINLINE_GOOGLE_MIRROR

`string` · 默认值：`no`

从 `googlesource.com` 镜像而非官方 `git.kernel.org` 获取主线内核源码。默认关闭；当你所在地访问 `git.kernel.org` 缓慢或不稳定时启用，因为 Google 镜像通常更快。这是 `MAINLINE_MIRROR=google` 的简写。

#### USE_GITHUB_UBOOT_MIRROR

`string` · 默认值：`no`

`UBOOT_MIRROR=github` 的旧式简写。GitHub 镜像本来就是默认值。将其设为 `yes` 可强制使用 GitHub，覆盖任何 `UBOOT_MIRROR` 取值，包括 `REGIONAL_MIRROR=china` 带来的 `gitee` 镜像。

#### DOWNLOAD_MIRROR

`string`

为交叉工具链和 Debian/Ubuntu 软件仓库选择下载镜像。留空则使用官方源；当默认源较慢时选择下面的地区镜像之一——这对中国大陆用户通常是常态。

- `china`：使用 `mirrors.tuna.tsinghua.edu.cn`；得益于清华大学，速度会非常快
- `bfsu`：使用 `mirrors.bfsu.edu.cn`，即北京外国语大学的镜像
- 留空则使用官方源

#### LOCAL_MIRROR

`string` · 默认值：自动

强制指定一个 Armbian apt 镜像，覆盖构建自动进行的镜像选择。只需给出镜像的**主机和路径，不带 scheme**——构建写入 apt 源时会自行加上 `http://` 前缀，所以 `LOCAL_MIRROR="apt.example.com/armbian"` 会变成 `http://apt.example.com/armbian`（形如 `https://…` 的取值会产生无效的 `http://https://…`）。默认保持自动；设置它可针对内部镜像或地理位置更近的镜像构建——在隔离网络中很有用，也能减轻公共基础设施的负担。

#### MAINLINE_MIRROR

`string`

选择从 `linux-stable.git` 的哪个镜像克隆主线内核源码。留空则使用官方 `git.kernel.org`；当该服务器对你较慢时选择下面的镜像之一——对中国大陆用户来说这很常见。

- `google`：使用 Google 提供的镜像，等同于 `USE_MAINLINE_GOOGLE_MIRROR=yes`
- `tuna`：使用清华大学提供的镜像
- `bfsu`：使用北京外国语大学提供的镜像，与 `tuna` 类似
- `gitverse`：使用 GitVerse（`gitverse.ru`）镜像
- `github`：使用 GitHub 上的 stable 树镜像（`github.com/gregkh/linux`）；固件仍走 `git.kernel.org`
- 留空则使用官方 `git.kernel.org`，对中国大陆用户可能非常慢

#### UBOOT_MIRROR

`string`

为主线 U-Boot（`MAINLINE_UBOOT_SOURCE`）选择 `u-boot.git` 源码来源。

- 留空（默认）或 `github`：GitHub 镜像，位于 `GITHUB_SOURCE` 之下
- `gitee`：Gitee 镜像，面向中国大陆用户
- `denx`：官方上游 `git.u-boot-project.org`。`source.denx.de` 会重定向到那里。

#### GITHUB_MIRROR

`string`

为构建要克隆的大量托管在 GitHub 上的仓库选择镜像或代理。留空则直接连接 GitHub；当 GitHub 缓慢或不可达时选择下面的选项之一——同样，这对中国大陆用户或处于公司 git 代理之后的用户最相关。

- `fastgit`：使用 fastgit.org 镜像（`hub.fastgit.xyz`）
- `ghproxy`：使用 GitHub 代理——默认为 `ghfast.top`；用 `GHPROXY_ADDRESS` 覆盖主机
- `gitclone`：使用 gitclone.com 镜像
- `gitproxy`：使用直通式（pass-through）git 代理，其完整基础 URL 在 `GITPROXY_ADDRESS` 中给出（例如 `https://gitproxy.example.com/github.com`，不带末尾斜杠）。当 CI runner 导出了 `GITPROXY_ADDRESS` 时会自动选中。
- 留空则直接连接 GitHub，对中国大陆用户可能非常慢

#### GHCR_MIRROR

`string`

- `nju`：`ghcr.nju.edu.cn`
- `dockerproxy`：`ghcr.dockerproxy.net`，或 `GHCR_MIRROR_ADDRESS`

将某个公共 ghcr.io 镜像选作 `OCI_PROXY`。构建经由该镜像读取构件（artifact）和 git 树，并信任其内容。上传仍走 `OCI_SERVER`。

#### GITPROXY_ADDRESS

`string`

`GITHUB_MIRROR=gitproxy` 所用直通式 git 代理的完整基础 URL；它会为所有源码克隆替换 `https://github.com`（例如 `https://gitproxy.example.com/github.com`，不带末尾斜杠）。当 CI runner 导出该变量时，`GITHUB_MIRROR` 会自动切换为 `gitproxy`，因此自托管 runner 无需额外配置即可让克隆经由代理进行。只有当你自己运行这样的代理时才手动设置它。

#### REGIONAL_MIRROR

`string`

通过单个地区预设一次性设置一整组镜像，省去逐个配置各来源的麻烦。它绝不会覆盖你已经显式设置过的镜像，所以你可以采用地区默认值，再单独覆盖其中任意一项。留空则使用标准上游源。

- `china`：MAINLINE_MIRROR=`tuna`、UBOOT_MIRROR=`gitee`、GITHUB_MIRROR=`ghproxy`、GHCR_MIRROR=`nju`、DOWNLOAD_MIRROR=`china`
- 留空则使用默认设置

#### HTTP_PROXY

`string` · 默认值：空

HTTP 流量的代理 URL，会传播进构建容器及其中运行的工具。默认为空；当构建宿主机只能通过 HTTP 代理访问互联网时设置它。

#### HTTPS_PROXY

`string` · 默认值：空

HTTPS 流量的代理 URL，会传播进构建容器及其中运行的工具。默认为空；当构建宿主机只能通过 HTTPS 代理访问互联网时设置它。

#### FTP_PROXY

`string` · 默认值：空

FTP 流量的代理 URL，会传播进构建容器及其中运行的工具。默认为空；当构建宿主机只能通过代理访问 FTP 资源时设置它。

#### NO_PROXY

`string` · 默认值：空

以逗号分隔的主机与域名列表，这些目标应绕过上述代理，并传播进构建容器及其中运行的工具。默认为空；设置它可让本地镜像、仓库（registry）或内部主机不走代理。

#### NAMESERVER

`IPv4 address` · 默认值：自动检测，否则 `1.0.0.1`

下载软件包期间在**构建 chroot 内部**使用的 DNS 解析器；它不影响完成的镜像（镜像中的 DNS 交给 DHCP/systemd）。不设置时，框架会从宿主机的 `/etc/resolv.conf` 自动检测一个可用的解析器，回退到 `1.0.0.1`（Cloudflare）；显式设置它可强制使用特定解析器——例如在隔离网络中，宿主机解析器从 chroot 内不可达时。

#### GITHUB_SOURCE

`string` · 默认值：`https://github.com`

构建下载辅助工具及部分源码（例如 `bat`、`oras` 和 oh-my-zsh）时使用的基础 GitHub URL。默认为 `https://github.com`；覆盖它可让这些获取经由 GitHub 镜像或缓存代理进行。与 `GITHUB_MIRROR` 不同，它是直接替换 URL，而不是选择某个具名镜像预设。

#### ARMBIAN_FIRMWARE_SOURCE

`string` · 默认值：`https://github.com/armbian/firmware`

Armbian 固件 blob 的 git 仓库，用于固件软件包。将其指向一个 fork 或本地镜像，可构建自定义固件或在防火墙之后工作。用 `ARMBIAN_FIRMWARE_BRANCH` 选择引用（ref）。

旧名 `ARMBIAN_FIRMWARE_GIT_SOURCE` 仍然可用。

#### ARMBIAN_FIRMWARE_BRANCH

`string` · 默认值：`branch:master`

固件软件包所用 `ARMBIAN_FIRMWARE_SOURCE` 的 git 引用。使用 `branch:<name>`、`tag:<name>` 或 `commit:<sha1>`。

旧名 `ARMBIAN_FIRMWARE_GIT_BRANCH` 仍然可用。它接受纯分支名，例如 `master`。

#### MAINLINE_FIRMWARE_BRANCH

`string` · 默认值：空

`armbian-firmware-full` 软件包所用 `linux-firmware` 的 git 引用。留空则选择最新的发布 tag。构建会将该 tag 查找缓存 6 小时。

设置它可固定版本，例如 `tag:20260916` 或 `commit:<sha1>`。`branch:main` 每天跟随上游，固件版本会天天变化。