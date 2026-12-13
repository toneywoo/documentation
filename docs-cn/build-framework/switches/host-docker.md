---
seo_title: "Armbian 构建宿主机与 Docker 开关"
description: "配置 Armbian 构建宿主机和 Docker 构建容器：基础镜像、自动拉取、清理、OCI 缓存、专家模式和清理级别。"
---

> 译自 [docs/build-framework/switches/host-docker.md](../../../docs/build-framework/switches/host-docker.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../../INDEX.md)

# 宿主机

控制构建宿主机和 Docker 构建容器。

#### EXPERT

`string`

- `yes`

解锁交互式菜单中的开发特性，暴露那些因不受支持或仍在开发中而被隐藏的板子、内核分支和发行版发布。默认关闭，使菜单只提供 Armbian 官方支持的组合；当你明确想为低于"支持（supported）"状态的板子或发行版构建时设 `yes`。这只影响交互模式——在命令行上传递相关参数本来就绕过了过滤。

#### CLEAN_LEVEL

`comma-separated list`

选择构建运行前要清除哪些构建构件和缓存，以下列目标的逗号分隔列表给出。在源码变更后重新构建、或连续构建多个镜像需要强制全新编译而不是复用陈旧树时很有用。只包含你确实需要失效的目标——其中 `make-kernel` 清理特别慢，因为它会强制完整重建内核。

- `make-atf` = 对 ATF 执行 make clean（如果它会构建）。
- `make-uboot` = 对 uboot 执行 make clean（如果它会构建）。
- `make-kernel` = 对内核执行 make clean（如果它会构建）。非常慢。<br>
- `debs`、`alldebs` = 删除 "./output/debs" 中的所有软件包
- `images` = 删除 "./output/images"
- `cache` = 删除 "./output/cache"
- `sources` = 删除 `cache/sources`（所有已下载的源码）
- `oldcache` = 移除旧的缓存 rootfs，只保留最新的 8 个文件
- `extras` = 删除 `output/debs/extra` 中当前发行版的额外软件包

#### CARD_DEVICE

`string`

- `/dev/sdX`

构建成功后，把完成的镜像写入指定的块设备，并通过读回数据比较 sha256 校验和来验证。默认为空，此时构建只产出镜像文件；把它设为卡设备的设备节点——用 `lsblk` 查正确的名字——即可在同一次运行中刷写。务必反复核对路径，因为目标设备会被完全覆写。

#### PREFER_DOCKER

`string`

- `yes`（默认）
- `no`

Armbian 默认在 Docker 容器内运行构建，这把工具链与宿主机隔离，并在不同机器上给出可复现的结果。设为 `no` 则改为在宿主机上原生编译——适用于 Docker 不可用，或你已为宿主机备好全部构建依赖、想跳过容器的情形。原生构建对宿主操作系统的要求更严格，这正是容器化路径更受偏好的原因。

#### DOCKER_ARMBIAN_BASE_IMAGE

`string`

- `debian:trixie`（默认）
- `debian:bookworm`
- `ubuntu:jammy`
- `ubuntu:noble`
- `ubuntu:resolute`

定义使用 Docker 容器（默认）时的构建宿主机。镜像集合由
[`config/distributions`](https://github.com/armbian/build/tree/main/config/distributions)
生成，跳过标记为 `eos` 的发布以及 `sid` 和 `forky`；参见
[已发布的镜像](https://github.com/armbian/docker-armbian-build/pkgs/container/docker-armbian-build)。

#### ARMBIAN_DOCKER_AUTO_PULL

`string`

- `yes`：通过系统 cronjob（每 12 小时一次）启用自动拉取 Docker 镜像
- `no`：禁用并移除任何已存在的自动拉取 cronjob
- 未定义（默认）：不自动拉取，需要时手动拉取

通过一个每 12 小时运行一次的系统 cronjob 启用 Docker 构建镜像的自动后台更新。这避免了构建期间等待镜像拉取，并保持镜像新鲜。该特性还包括旧镜像的自动清理（每个 tag 只保留最近的 2 个）。

```sh
# Enable auto-pull cronjob
./compile.sh docker ARMBIAN_DOCKER_AUTO_PULL=yes

# Disable and remove auto-pull cronjob
./compile.sh docker ARMBIAN_DOCKER_AUTO_PULL=no
```

!!! tip "注意"

    这是一个需要显式启用的特性。启用后，它会创建：
    - `/usr/local/bin/armbian-docker-pull` —— 供 cron 执行的包装脚本
    - `/etc/cron.d/armbian-docker-pull` —— cronjob（在 00:00 和 12:00 运行）
    - `/var/lib/armbian/docker-pull.hash` —— 用于检测更新的配置哈希

#### DOCKER_FORCE_PULL

`string`

- `yes`：强制重新拉取 Docker 基础镜像，绕过本地拉取缓存
- `no`（默认）：如果本地镜像存在且是在大约 24 小时内拉取的，则复用它

默认情况下，只有当本地副本缺失或其拉取标记早于约 24 小时，构建才会拉取基础镜像；否则复用本地镜像。设 `DOCKER_FORCE_PULL=yes` 可立即拉取最新发布的镜像——在新框架镜像刚发布后很有用，构建无需等缓存过期或手动删除本地镜像即可用上它。

```sh
# Force a fresh pull of the base image for this build
./compile.sh DOCKER_FORCE_PULL=yes BOARD=uefi-x86 BRANCH=current
```

#### DOCKER_PRUNE

`string`

- `yes`：每次构建开始时，从本地 Docker 守护进程清理旧的 Armbian 构建镜像
- `no`（默认）：保留现有镜像不动

构建框架是否在准备阶段通过移除旧的 Armbian 构建镜像自动回收磁盘空间。默认关闭——这对多个构建调用共享一个 Docker 守护进程的宿主机是安全的（典型场景是一台机器上运行多个自托管 GitHub Actions runner 的服务器），因为并发清理可能与仍在提交新构建镜像的另一次调用发生竞态，表现为 `failed to get digest sha256:…: no such file or directory`，中止进行中的构建。

在希望自动回收磁盘的单主机配置上设为 `yes`。

!!! warning "行为变化"

    较早的发行版本是无条件运行清理的。现在的默认值是 `no`；依赖自动回收的用户需要显式设置 `DOCKER_PRUNE=yes`。

#### CI

`string`

- `true`
- `false`（默认）

把构建标记为运行在持续集成环境中。启用（`true`）时，Docker 构建容器会获得宿主机的 Docker 凭据（`${HOME}/.docker/config.json`）和 `OCI_TARGET_BASE` 环境变量，从而能够向仓库认证并把缓存构件推送上去。普通本地构建保持 `false`；Armbian 自己的 CI runner 会设置它，你很少需要手动设置。

#### OCI_SERVER

`string` · 默认值：`ghcr.io`

存放 OCI 缓存构件和 git 树的仓库（registry）。构建把构件上传到这里，也从这里读取。设置它可把存储移到另一个 registry。

#### OCI_PATH

`string` · 默认值：`armbian/os`

构件在 `OCI_SERVER` 上的路径，例如已编译的内核、U-Boot 和 rootfs。

#### OCI_GIT_PATH

`string` · 默认值：`armbian/shallow`

预先做好的内核和 U-Boot git 树在 `OCI_SERVER` 上的路径。

#### OCI_PROXY

`string` · `host[:port]`

`OCI_SERVER` 的只读缓存，例如本地 registry-cache。构建经由它读取构件和 git 树。上传从不使用它。如果代理失败或没有该内容，构建会从 `OCI_SERVER` 读取。构建不会把代理内容与 `OCI_SERVER` 做比较。只使用你信任的代理。

示例：

```sh
./compile.sh OCI_PROXY=172.17.0.1:5000 ...
```

!!! note
    构建只对 `5000` 端口上的地址使用纯 HTTP。

#### OCI_TARGET_BASE

`string` · 已弃用

构件的完整基础路径，例如 `registry.example.com/armbian/os/`。它会覆盖 `OCI_SERVER` 和 `OCI_PATH`。请改用 `OCI_SERVER` 和 `OCI_PATH`。

#### GHCR_MIRROR_ADDRESS

`string`

`GHCR_MIRROR=dockerproxy` 所用镜像的主机名。默认为 `ghcr.dockerproxy.net`。该镜像是只读的。

示例：

```sh
./compile.sh GHCR_MIRROR=dockerproxy GHCR_MIRROR_ADDRESS=ghcr.libcuda.so
```

#### GITHUB_TOKEN

`string`

构建期间调用 GitHub API 所用的 token。某些扩展会向 GitHub API 询问最新发布，例如 `uefi-edk2-rk3588`。没有 token 时，GitHub 允许每个 IP 每小时 60 次请求。限额用完后，构建会以 `403 (unauthenticated - 60 requests/hour per IP)` 失败。一个 token 能提高限额。构建把它放在请求头中发送，而不是放在命令行上，并传入 Docker 容器。

示例：

```sh
GITHUB_TOKEN=$(gh auth token) ./compile.sh build BOARD=rock-5-itx
```

#### USERPATCHES_PATH

`string` · 默认值：`userpatches/`

把构建指向 `userpatches` 文件夹的其他位置，该文件夹存放你的自定义补丁、overlay、配置钩子、板子定义和首次运行文件。默认为构建树内的 `userpatches/`；设为绝对路径可把你的自定义内容放在独立仓库中，或在多个 checkout 之间共享同一套补丁。

#### NO_HOST_RELEASE_CHECK

`string` · 默认值：`no`

绕过那道守卫——它会拒绝在 Armbian 未验证过的宿主发行版上构建。默认关闭，使不受支持的宿主机尽早失败并给出清晰消息，而不是进行到一半才失败；设 `yes` 可强制构建继续。适用于尚不在支持列表上的较新发行版或衍生版，风险是本可被该检查提前拦下的构建失败。

#### SYNC_CLOCK

`string` · 默认值：`yes`

在镜像创建前用 `ntpdate`（针对 `NTP_SERVER`）同步构建宿主机的时钟，因为时钟偏差过大会破坏 TLS 证书验证并产生误导性的文件时间戳。默认开启；当 `ntpd` 已在运行时构建会自动跳过它，时钟同步失败也会被容忍。在你自行管理时间或没有到 NTP 服务器的网络路径的宿主机上设 `no`。

#### OFFLINE_WORK

`string` · 默认值：`no`

在不接触网络的情况下运行构建：跳过 git 拉取和更新、宿主机时钟同步和宿主机检查，即使缓存的源码和 memoize 数据已过正常有效期也照常使用。设 `yes` 可用已有缓存进行构建——例如在物理隔离的机器上，或针对固定源码保证可重复构建时。任何缓存中尚不存在的内容都会使构建失败，而不是触发下载。

#### FORCE_USE_RAMDISK

`string`

覆盖"是否在 tmpfs ramdisk 上构建 rootfs 和镜像"的自动决定。通常框架会权衡可用内存与预期的 rootfs 大小，只在能宽裕放下时才启用 tmpfs；设 `yes` 强制启用 ramdisk——快得多，但需要大量内存——或设 `no` 强制关闭，这在内存受限的宿主机上更安全。保持未设置则沿用自动检测。

#### DISABLE_IPV6

`string` · 默认值：`true`

默认为 `true`，使下载器（aria2c）只走 IPv4。这避免了在那些宣称有 IPv6 连通性、实际却无法路由的宿主机上下载停滞或挂起——一个常见得令人意外的故障。当你的网络确实支持 IPv6 时，设 `false` 允许下载走 IPv6。

#### DOCKER_NICE

`integer`，-20 到 19

设置 Docker 容器内构建进程的调度优先级（niceness）。它自动从最初一次 `compile.sh` 调用的 `nice` 值捕获并传播进容器，因此你用 `nice` 启动的构建对宿主机其余部分同样客气。通常不需要手动设置；值越低优先级越高，值越高则越把 CPU 让给其他工作。

#### DOCKER_PRIVILEGED

`string` · 默认值：`yes`

控制构建容器是否以 Docker 的 `--privileged` 标志运行。默认为开（`yes`），因为构建需要 loop 设备、挂载和其他宿主机级操作来组装镜像；设 `no` 则改用更窄的配置运行（loop-control 设备加无限制 seccomp），限制更多但可能不支持每种构建类型。除非你有特定理由要收紧容器权限，否则保持默认。

#### DOCKER_SKIP_CARD_DEVICE

`string` · 默认值：`no`

阻止启动器把 `CARD_DEVICE` 传入 Docker 容器。默认关闭，因此当你设置 `CARD_DEVICE` 时，目标卡会暴露到容器内、镜像在构建后刷写；设 `yes` 可在设置了 `CARD_DEVICE` 的情况下仍不让该设备进入容器——当你更想事后在宿主机上手动刷写产出的镜像时很有用。

#### FAST_DOCKER

`string` · 默认值：`no`

跳过启动前重新生成并重建容器 Dockerfile 的步骤，使构建直接从现有镜像开始。默认关闭，让容器镜像与框架保持同步；当你确认镜像已是最新、想省掉每次启动时的刷新时间时设 `yes`——这在 CI 中很常见，镜像在开头拉取或构建一次。

#### PRE_PREPARED_HOST

`string` · 默认值：`no`

告知构建宿主机已装好全部所需依赖，从而跳过本会检查并安装软件包的宿主机准备阶段。默认关闭；在预先置备好的镜像上设 `yes`——比如专用 CI runner，或已烘入全部构建工具的容器——以节省准备时间。在不完整的宿主机上启用它，会在构建后期表现为缺工具错误。

#### ARMBIAN_DOCKER_PULL_USER

`string` · 默认值：`$SUDO_USER`

选择拥有 Docker 镜像自动拉取 cronjob 的用户账户（见 `ARMBIAN_DOCKER_AUTO_PULL`）。默认为发起调用的用户——sudo 下运行时为 `$SUDO_USER`，否则回退到当前用户——使定时拉取以与构建者相同的身份运行。当 cron 应以另一个专门的构建用户运行时，显式设置它。

#### NEEDS_BINFMT

`string` · 默认值：`no`

要求已配置好 `binfmt_misc` 和 `qemu-user-static`，使构建能在 rootfs 内运行 foreign 架构的二进制（例如在 x86 宿主机上运行 arm64 工具）。默认设为 `no`，但对任何组装 rootfs 或镜像的构建，框架会强制其为 `yes`，因为这些操作必须在 chroot 中执行目标架构的代码。你很少需要自己设置它；它的存在是为了让从不进入 foreign chroot 的轻量操作可以跳过 binfmt 配置。