---
seo_title: "捐赠一台 Armbian 构建服务器：CI runner 硬件"
description: "Armbian 正在寻找用于托管 CI runner 的构建服务器——16 核 64 GB 内存或更好，最好是 32 核 128 GB。如何提供以及它将用来做什么。"
---
> 译自 [docs/contribute/run-a-build-server.md](../../docs/contribute/run-a-build-server.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 运营一台构建服务器

![一台 Armbian 构建服务器](../../docs/images/build-server.png)

Armbian 的每个镜像、内核与 u-boot 软件包都是在项目的构建集群上编译的。
你可以看看[它今天是什么样子](../status/build-machinery.md)——服务器、线程数、内存，以及每台托管多少个 runner。

这个集群的大部分是 **Armbian 自己的硬件与租用容量，由项目资金支付**，还有一部分由为我们托管机器的公司与个人贡献。

**这还不够。**
需求随 Armbian 支持的每块新板子增长，而项目没有资源来满足社区的需要。
构建队列决定一个修复多快到达用户手中，而它比应有的长度更长。

所以我们请求帮助。
任何人为我们托管的服务器，都是项目无需购买或租用的容量，也是没人需要苦等的队列时间。

## 我们在找什么

| | 最低 | 理想 |
|:--|:--|:--|
| CPU | 16 核 | **32 核** |
| 内存 | 64 GB | **128 GB** |
| 存储 | 512 GB | **1 TB** |
| 上传带宽 | 50 Mbit/s | **1 Gbit/s** |

`x86-64` 与 `arm64` 都有用——集群中已有相当一部分是 ARM。

这个规模的服务器会**同时托管多个 runner**，存储就是为此准备的：每个 runner 保留自己的源码、构建缓存与输出。
速度与容量同等重要——内核构建是 I/O 密集的，所以要 NVMe 而不是机械盘。

算数的是上传带宽，不是下载。
每个构建完成的内核、软件包与镜像都要从机器推送到制品缓存，缓慢的上行链路会让 runner 在构建本身结束之后还很忙很久。

## 它将用来做什么

服务器作为一到多个**自托管 GitHub runner** 加入集群，从构建流水线接活——编译内核、u-boot 与 rootfs，以及组装镜像。
上面不跑别的任何东西。

## 如何提供一台

在机器上安装**最新 Ubuntu LTS**——集群其余部分跑的就是它——然后为 `root` 授权我们的密钥：

```bash
mkdir -p /root/.ssh
curl -fsSL https://github.com/igorpecovnik.keys >> /root/.ssh/authorized_keys
chmod 700 /root/.ssh
chmod 600 /root/.ssh/authorized_keys
```

然后通过[联系表单](https://www.armbian.com/contact/)把地址、配置与位置发给我们。
剩下的交给我们。

托管情况会与集群其余部分一起公示在[构建机器页面](../status/build-machinery.md)上。

感谢你帮助 Armbian 持续构建。