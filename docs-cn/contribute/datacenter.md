---
seo_title: "Armbian 数据中心：板子维护者访问权限"
description: "访问 Armbian 数据中心硬件实验室：申请加入 board-maintainers GitHub 团队，通过 VPN 连接，在真实硬件上调试与测试板子。"
---

> 译自 [docs/contribute/datacenter.md](../../docs/contribute/datacenter.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 数据中心访问权限

<div class="gallery-row" markdown>
![Armbian 数据中心如何测试板子：发现与 NetBox 资产清单、GitHub Actions 编排、可切换电源，以及公开的结果](../../docs/images/datacenter-architecture.png){ data-gallery="datacenter" loading=lazy }
![Armbian 数据中心机架里供电并联网的单板计算机](../../docs/images/datacenter-rack-1.jpg){ data-gallery="datacenter" loading=lazy }
![实验机架侧面：板子、SD 卡切换器与 USB 串口控制台](../../docs/images/datacenter-rack-2.jpg){ data-gallery="datacenter" loading=lazy }
![交换与服务器层：网管交换机、PDU 与构建服务器](../../docs/images/datacenter-rack-3.jpg){ data-gallery="datacenter" loading=lazy }
![整机架正面：构建服务器、HDMI KVM 切换器、板子与交换机](../../docs/images/datacenter-rack-4.jpg){ data-gallery="datacenter" loading=lazy }
![机架侧视：板子、SD 卡烧录器与交换机上方的 USB 集线器](../../docs/images/datacenter-rack-5.jpg){ data-gallery="datacenter" loading=lazy }
![板子搁架，带 SD 卡烧录器组与 USB 供电集线器](../../docs/images/datacenter-rack-6.jpg){ data-gallery="datacenter" loading=lazy }
![控制接线俯视：继电器板与 Meanwell 电源](../../docs/images/datacenter-rack-7.jpg){ data-gallery="datacenter" loading=lazy }
![贴了标签的板子特写：Khadas VIM、ROCK 5T 与 BPI M2 Pro](../../docs/images/datacenter-rack-8.jpg){ data-gallery="datacenter" loading=lazy }
![一排 USB 串口控制台适配器，接在供电集线器上](../../docs/images/datacenter-rack-9.jpg){ data-gallery="datacenter" loading=lazy }
![NetBox 控制台服务器端口映射：每个 USB 串口适配器对应其板子与 TCP 端口](../../docs/images/datacenter-netbox-consoles.png){ data-gallery="datacenter" loading=lazy }
![NetBox 设备接口：一块板子的有线、Wi-Fi 与交换机端口连接](../../docs/images/datacenter-netbox-interfaces.png){ data-gallery="datacenter" loading=lazy }
![基础设施仓库：交换机、电源、控制台与 runner 各工具对应的脚本](../../docs/images/datacenter-infra-repo.png){ data-gallery="datacenter" loading=lazy }
</div>

Armbian 运营着一个硬件实验室——*数据中心*——一个由真实板子组成、接在真实网络上的机架，我们的 CI 会自动为它们烧录、供电、启动、测试与测量。
板子维护者可以远程接触这些板子，在真实硬件上调试问题、复现 issue 与验证镜像。

## 实验室能做什么

板子不仅仅是插上电 ping 一下就完事。每个工位都按照硬件允许的范围尽可能接线以支持远程控制，自动化运行会把这些都用上。

- **远程烧录。** 如今部分自动化。SoC 能进入厂商 USB 恢复模式的板子——Rockchip、MediaTek 与 Qualcomm——可以在没人碰机架的情况下通过网络重新写入镜像；少数工位用 SD 卡切换器做到同样效果，而这种切换器我们只有寥寥几个。两条路径都还是实验性的，只覆盖集群的一小部分；见本页末尾的说明。因此大多数运行测试的是板子上已装系统的升级路径。
- **NFS 启动。** 板子可以被切换为通过 NFS 从实验室服务器挂载其根文件系统，运行一个集中准备的文件系统，而不是自己 SD 卡里的内容。其内核与 initrd 仍来自本地启动介质。板子默认本地启动，除非刻意切换；[数据中心板子](../../status/boards.md)表格记录了哪块是哪块。
- **可切换供电。** 通过继电器 PDU、APC PDU 与 PoE 交换机实现单板电源控制。电源循环默认是优雅进行的：先请求操作系统关机，确认关机后才切断插座电源。这让在没人守在旁边的硬件上做无人值守重烧录成为可能。
- **功率测量。** 对于通过 PoE 供电的板子，整个运行期间都会采样功耗，因此结果除其他数据外还带有空闲与峰值瓦数。
- **串口控制台服务器。** 许多板子的 UART 接到了控制台服务器上，可以通过网络访问；实验室有一台 48 端口的控制台服务器，覆盖面广但并非全部。运行会记录完整的启动过程——U-Boot、内核以及任何 panic——当板子根本到不了网络时，这是唯一还能看到的视图。维护者也可以交互式地接入同一个控制台。
- **网络吞吐。** 工位接到与板子网卡匹配的交换机上——2.5 GbE 端口接 2.5 GbE 交换机，而不是随便找一个千兆的——拥有多个接口的板子通常全部接上，这样测量就不只是描述板子碰巧插在哪个端口上。吞吐量本身用 iperf3 针对实验室本地服务器测量，双向进行，在*每个*接口上而不是只在板子用于管理的那个接口上。服务器跑四个 iperf3 守护进程——每个做一次测试——所以四块板子可以同时测量，而不必排队等一个位置。四个数正好是服务器 10 GbE 上行链路能承载的：4 × 2.5 GbE 恰好填满，这样测量保持诚实，而不是互相抢带宽。
- **无线与蓝牙。** 对带无线的板子，检查 Wi-Fi 关联与吞吐，以及蓝牙控制器。
- **基准测试与温度。** CPU、内存与存储吞吐，验证 CPU 调频确实能达到标称最大值，以及负载下的热区读数。

一块板子支持什么取决于它的工位怎么接线，所以覆盖面因板而异。结果自动发布：
[数据中心板子](../../status/boards.md)是资产清单，
[已测试板子](../../status/board-tests.md)是按板子的结果，
[Wi-Fi 性能](../../status/wifi-performance.md)是无线吞吐。

访问通过 VPN 进行，仅面向
[**board-maintainers**](https://github.com/orgs/armbian/teams/board-maintainers)
GitHub 团队成员开放。下面所有内容（VPN 登录与板子访问）都要等你加入该团队后才能用。

## 申请访问权限 (Requesting access)

`board-maintainers` 团队是一个*可见*团队，所以组织成员可以自行申请加入：

- **如果你已经是 Armbian GitHub 组织成员**——打开
  [board-maintainers 团队页面](https://github.com/orgs/armbian/teams/board-maintainers)，
  点击 **Request to join**。团队维护者会评审并批准。
- **如果你还不是组织成员**——见
  [如何成为成员](index.md#组织成员)。成为组织成员后，按上面所述申请加入团队。

组织成员身份还给你提供[成员存储](storage.md)——用于分享测试镜像与软件包的公共
SFTP 空间。

## 通过 VPN 连接 (Netbird)

数据中心网络通过 [Netbird](https://netbird.io) 访问，它是一个基于 WireGuard 的 mesh VPN。认证走 **GitHub**：用你的 GitHub 账号登录，属于 `board-maintainers` 团队就会被放行。

### 1. 安装 Netbird 客户端

Linux 上：

```bash
curl -fsSL https://pkgs.netbird.io/install.sh | sh
```

macOS 与 Windows 上，从
[netbird.io/downloads](https://netbird.io/downloads) 安装客户端（或用 `brew`、`winget`
等）。

### 2. 连接到 Armbian 的 Netbird

```bash
netbird up --management-url https://netbird.armbian.com
```

这会打开浏览器进行认证：

1. 在 Netbird 登录界面，选择 **Continue with Authentik**。

    ![Netbird 登录——Continue with Authentik](../../docs/images/authentic-2.png){ width=50% }

2. 在 *Armbian Auth* 界面，点击 **GitHub** 图标（*Log in* 下方的按钮——不是邮箱/用户名输入框）并授权请求。

    ![Armbian Auth——用 GitHub 登录](../../docs/images/authentic-1.png){ width=50% }

GitHub 确认你是 `board-maintainers` 成员后，你就接入了数据中心的 mesh。管理 URL 会被记住，下次直接运行 `netbird up` 即可。

检查连接与你被分配的 VPN 地址：

```bash
netbird status
```

要断开，运行 `netbird down`。

## 访问板子

连接之后你就在数据中心网络里，可以直接用 IP 地址访问板子。

在下面的 [板子](#板子)列表中找到你需要的板子——它的型号与 IP 地址——然后以 **root** SSH 登录：

```bash
ssh root@<board-ip>        # e.g. ssh root@10.0.50.42
```

不需要密码——每块板子都会把你 GitHub 账号里的 SSH 公钥（`https://github.com/<your-username>.keys`）安装进 root 的 authorized keys，所以确保对应的私钥在你发起连接的机器上。

如果一块板子无法访问，可能是关机了或正在测试中。任何你解决不了的问题（访问缺失、板子卡死），请到
[Armbian Discord](https://discord.com/invite/armbian) 频道联系。

!!! warning "重新烧录仍在测试中"
    板子自动重烧录还是实验性的。如果你重烧了一块板子，不小心把它变砖或弄到失去响应，请在
    [Armbian Discord](https://discord.com/invite/armbian) 上报告，以便恢复它。

## 板子

数据中心的板子资产清单——哪些板子在运行、哪些坏了——现在放在 [**数据中心板子**](../../status/boards.md)状态页上。