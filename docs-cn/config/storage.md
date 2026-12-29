---
seo_title: "Armbian 存储设置：eMMC、ZFS、NFS"
description: "用 armbian-config 在单板计算机上把 Armbian 安装到 eMMC、SATA 或 NVMe，并设置 ZFS、NFS 与只读根文件系统。"
comments: true
---

> 译自 [docs/config/storage.md](../../docs/config/storage.md)｜基线 commit `b37ba3dd`（2026-12-30 随上游 main 重译）｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 存储


安装到内部介质、ZFS、NFS、只读 rootfs

## 安装


将当前运行的系统安装到内部介质


<!--- header START from tools/include/markdown/STO001-header.md --->
- 克隆你当前的在线操作系统安装
- 保留你的设置、配置、已安装的软件包与用户数据
- 本质上就是"把我现有的系统转移到内部/外部存储"

用这个选项把你**当前的 Armbian 在线系统**转移到另一个存储设备（eMMC、SSD、USB 等）。它会原样复制你现有的安装——包括设置、已安装的软件包与用户数据。

<!--- header STOP from tools/include/markdown/STO001-header.md --->


~~~ bash title="Install"
armbian-config --cmd STO001
~~~


## 下载与烧录


下载全新的官方 Armbian 系统镜像并写入设备


<!--- section image START from tools/include/images/FLASH1.png --->
![下载与烧录](../../docs/images/FLASH1.png)
<!--- section image STOP from tools/include/images/FLASH1.png --->


<!--- header START from tools/include/markdown/FLASH1-header.md --->
这个工具能做什么？

- 把 Armbian 安装到内部 **eMMC、SSD 或其他存储**
- 为任何受支持的板子创建**可启动的 SD 卡或 USB 驱动器**
- 通过**重新烧录干净的镜像**恢复系统
- 在**不同的系统变体、内核分支或预装应用**之间切换
- 用**快速、可重复的部署**加速开发与测试、自动化

<!--- header STOP from tools/include/markdown/FLASH1-header.md --->


~~~ bash title="Download and flash"
armbian-config --cmd FLASH1
~~~


<!--- footer START from tools/include/markdown/FLASH1-footer.md --->

<!--- footer STOP from tools/include/markdown/FLASH1-footer.md --->


~~~ bash title="Remove cached images"
armbian-config --cmd FLASH2
~~~



## LUKS 重新加密


为加密的根文件系统生成新密钥


~~~ bash title="LUKS re-key"
armbian-config --cmd LUKS01
~~~


~~~ bash title="Show the LUKS re-key progress"
armbian-config --cmd LUKS02
~~~



## 只读文件系统


启用只读文件系统


<!--- header START from tools/include/markdown/ROO001-header.md --->
只读文件系统通过 overlayroot 启用。这是一个在系统根文件系统之上叠加一个临时可写层的工具。运行期间所做的改动会被重定向到内存或其他可写存储，而底层系统保持不变。这确保了重启后系统回到干净的原始状态。它非常适合自助终端机、一体式专用设备、基于 SD 卡的系统，以及那些文件系统长期耐用性与可恢复性至关重要的场景。

<!--- header STOP from tools/include/markdown/ROO001-header.md --->


~~~ bash title="Read Only FS"
armbian-config --cmd ROO001
~~~


~~~ bash title="Disable read only filesystem"
armbian-config --cmd ROO002
~~~



## NFS


启用网络文件系统（NFS）支持


~~~ bash title="NFS"
armbian-config --cmd NETF01
~~~


~~~ bash title="Disable Network filesystem (NFS) support"
armbian-config --cmd NETF02
~~~



#### NFS 服务器


启用网络文件系统（NFS）守护进程


~~~ bash title="NFS server"
armbian-config --cmd NETF04
~~~


~~~ bash title="Configure network filesystem (NFS) daemon"
armbian-config --cmd NETF05
~~~


~~~ bash title="Remove network filesystem (NFS) daemon"
armbian-config --cmd NETF06
~~~


~~~ bash title="Show network filesystem (NFS) daemon clients"
armbian-config --cmd NETF07
~~~




#### 查找 NFS 服务器


在子网中查找 NFS 服务器并挂载共享


~~~ bash title="Find NFS servers"
armbian-config --cmd NETF09
~~~


~~~ bash title="Show and manage NFS mounts"
armbian-config --cmd NETF10
~~~



## ZFS


ZFS 文件系统——启用支持


<!--- section image START from tools/include/images/ZFS001.png --->
![ZFS](../../docs/images/ZFS001.png)
<!--- section image STOP from tools/include/images/ZFS001.png --->


<!--- header START from tools/include/markdown/ZFS001-header.md --->
ZFS 是一个先进的高性能文件系统兼卷管理器，为数据完整性、可扩展性与易用性而设计。它提供写时复制快照、原生压缩、数据重删、自动修复与高效的存储池化等特性。ZFS 最初由 Sun Microsystems 开发，适合以极少的维护可靠地处理海量数据。

启用 ZFS 支持时，Armbian 会检查正在运行的内核能否支持 ZFS，必要时安装匹配的内核头文件，并自动构建 ZFS 的 DKMS（Dynamic Kernel Module Support）模块。

=== "ARC 缓存调校"

    **ARC（Adaptive Replacement Cache，自适应替换缓存）**是 ZFS 的智能缓存系统。

    **推荐设置：**
    
    - **ARC Min：** 内存的 1/8（最小缓存大小）
    - **ARC Max：** 内存的 1/2（最大缓存大小）

    对于内存受限的 ARM 设备（1-2 GB 内存）：
    
    - 可考虑把 ARC 限制在 256-512 MB，给应用留出内存
    - ARC Max = 0 表示"用满所有可用内存"（对小系统未必理想）

    **影响：**
    
    - ARC 越大 = 频繁访问数据的读取性能越好
    - ARC 过高可能导致系统 swap，性能反而下降

=== "脏数据调校"

    **脏数据（dirty data）**是已修改、等待写入磁盘的数据。

    **推荐设置：**
    
    - **内存的 4%**（或 ARC 大小的 4%，取较小者）

    **影响：**
    
    - 值越大 = 写入性能越好，但断电时数据丢失风险越高
    - 值越小 = 数据更安全，磁盘写入更频繁

=== "TXG 超时调校"

    **TXG（Transaction Group，事务组）**控制 ZFS 把改动写入磁盘的频率。

    **推荐设置：**
    
    - **5 秒**（默认）

    **范围：** 1-30 秒

    **影响：**
    
    - 较低（1-3 秒）：数据更安全，磁盘写入更多，性能更低
    - 较高（10-30 秒）：性能更好，断电时数据丢失风险更高

=== "压缩"

    ZFS 压缩是透明的，而且实际上能通过减少 I/O **提升性能**。

    **选项：**
    
    - **lz4**：快，压缩率不错（推荐大多数人使用）
    - **zstd**：压缩率更好，CPU 占用略高
    - **gzip**：压缩率最高，速度最慢
    - **off**：禁用压缩

    **注意：** 压缩设置只影响**新建**的数据集。已有数据集保持原有的压缩设置。

=== "应用配置"

    配置会保存到 `/etc/modprobe.d/zfs.conf`，需要重新加载 ZFS 模块才能生效：

    ```bash
    # Option 1: Reboot (simplest)
    reboot

    # Option 2: Reload module (requires exporting all ZFS pools)
    zpool export -a
    rmmod zfs
    modprobe zfs
    ```

=== "恢复默认值"

    调校界面包含一个"恢复默认值"选项，它会：

    - 移除 `/etc/modprobe.d/zfs.conf` 中的自定义配置
    - 把所有参数重置为 ZFS 默认值
    - 需要重新加载模块才能生效

=== "导入存储池"

    当 ZFS 存储池当前未挂载时可以将它们导入。以下场景很有用：

    - 在系统之间迁移存储池
    - 从另一个带有 ZFS 存储池的系统启动
    - 存储池曾被导出，需要重新导入

    **导入选项：**

    - **扫描：** 列出所有可导入的可用存储池
    - **按原始挂载点导入：** 池数据集挂载到其配置的位置
    - **按备用挂载点导入：** 池数据集挂载到自定义的根目录下

    **强制导入：**

    导入功能使用 `-f` 标志强制导入，它可以处理：

    - 系统之间 HostID 不匹配
    - 存储池状态问题
    - 在其他系统上处于活动状态的池（谨慎使用）

    **备用挂载点：**

    使用备用根（`altroot`）导入时：

    - 数据集挂载到指定的路径下（例如 `/mnt/pool`）
    - 原始挂载点配置得到保留
    - 适合临时访问或恢复场景

    **注意：** 默认行为是使用存储池的原始挂载点，以获得最大兼容性。

<!--- header STOP from tools/include/markdown/ZFS001-header.md --->


~~~ bash title="ZFS"
armbian-config --cmd ZFS001
~~~


<!--- footer START from tools/include/markdown/ZFS001-footer.md --->
##### 关键特性

###### 数据完整性
- **写时复制（CoW）：** 通过从不覆写活动数据来防止数据损坏。
- **校验和：** 检测并纠正静默数据损坏（bit rot）。

###### 存储管理
- **池化存储：** 免去传统分区的需要；所有存储都是动态管理的。
- **快照与克隆：** 无需额外存储空间即可创建即时备份。

###### 性能与可扩展性
- **高效的压缩与重删：** 在不损失性能的情况下减少存储占用。
- **动态条带化与缓存：** 把数据分布到多块磁盘上，优化读写速度。

###### 高级安全性
- **原生加密：** 支持数据集级加密，实现安全的数据存储。
- **RAID-Z：** 一种优于传统 RAID 的替代方案，可防止 write-hole 问题。


<!--- footer STOP from tools/include/markdown/ZFS001-footer.md --->


~~~ bash title="ZFS filesystem - remove support"
armbian-config --cmd ZFS002
~~~


~~~ bash title="Tune ZFS"
armbian-config --cmd ZFS003
~~~


~~~ bash title="Import ZFS Pool"
armbian-config --cmd ZFS004
~~~





## 内存


内存管理——启用特性


<!--- section image START from tools/include/images/MEM001.png --->
![内存](../../docs/images/MEM001.png)
<!--- section image STOP from tools/include/images/MEM001.png --->


<!--- header START from tools/include/markdown/MEM001-header.md --->
ZRAM 是一个 Linux 内核模块，用于创建基于内存的压缩块设备。它通过压缩页面并把它们存放在内存中来扩展可用内存，以少量 CPU 开销换取更多可用内存。在内存受限的设备上，ZRAM 能显著改善系统响应速度，并避免内存耗尽（out-of-memory）状况。

启用内存管理时，Armbian 会在 `zram-config` 软件包尚未安装时安装它，启用 `armbian-zram-config` 服务，并为基于 ZRAM 的 swap 配置最佳的 swappiness 设置。

*关键特性*

- **内存压缩**：透明的基于 ZRAM 的 swap，无需修改应用即可扩展可用内存
- **并行压缩**：多个 ZRAM 设备利用所有 CPU 核心，获得最大吞吐
- **算法选择**：为你的硬件选择最佳压缩算法（lzo、lz4、zstd、lzo-rle）
- **自适应换页**：针对 ZRAM 的纯内存特性调校 swappiness
- **内存超额分配**：支持大于物理内存的 swap 大小
- **安全的默认值**：根据系统内存大小给出合理的默认配置

---

非常适合物理内存有限、基于磁盘的 swap 会造成过多 I/O 的 **ARM 单板计算机**、**小型机**与**服务器**。

<!--- header STOP from tools/include/markdown/MEM001-header.md --->


~~~ bash title="Memory"
armbian-config --cmd MEM001
~~~


<!--- footer START from tools/include/markdown/MEM001-footer.md --->
=== "推荐设置"

    设置根据系统内存自动选择：

    | 系统 | ZRAM 大小 | 内存上限 | Swappiness |
    |--------|-----------|--------------|------------|
    | 内存 < 4 GB | 50% | 50% | 100 |
    | 内存 4 GB 及以上 | 25% | 25% | 80 |

    - **最大设备数**：设为 CPU 核心数（上限 8）
    - **算法**：lzo（ARM 上最佳）、lz4（x86 上快）、zstd（比率最佳、较慢）

=== "调校参数"

    - **ZRAM 百分比**（10-300%）：swap 空间相对物理内存的比例。在 2GB 系统上设为 50% 就得到 1GB swap，但压缩（2:1 到 3:1）实际能容纳 2-3GB
    - **内存上限**（10-100%）：防止 ZRAM 占用过多物理内存。一般应与 ZRAM 百分比保持一致
    - **Swappiness**（1-100）：内核向 ZRAM 换页的积极程度。ZRAM 用 80-100（磁盘 swap 默认是 60，两者不同）
    - **最大设备数**（1-8）：ZRAM 设备数量，通常每个 CPU 核心一个以并行压缩

=== "故障排除"

    - **ZRAM 不工作**：检查 `systemctl status armbian-zram-config` 与 `swapon --show`
    - **CPU 占用高**：内存压力大时属正常。调低 `ZRAM_PERCENTAGE` 或改用 `lzo` 算法
    - **仍然内存不足**：调高 `ZRAM_PERCENTAGE`（读密集负载可到 200-300%）
    - **算法不受支持**：运行 `cat /sys/block/zram0/comp_algorithm` 查看可用选项
    - **改动不生效**：运行 `systemctl restart armbian-zram-config` 或重启

=== "高级配置"

    直接编辑 `/etc/default/armbian-zram-config` 可获取高级选项：

    ```sh
    # Backup first
    cp /etc/default/armbian-zram-config /etc/default/armbian-zram-config.bak

    # Edit configuration
    nano /etc/default/armbian-zram-config

    # Restart to apply
    systemctl restart armbian-zram-config
    ```

    **ZRAM 后端设备**——适用于配备快速 NVMe 存储的系统：

    ```sh
    # Add to /etc/default/armbian-zram-config
    ZRAM_BACKING_DEV=/dev/nvme0n1p4
    ```

    **监控**：

    ```sh
    # Check compression ratio
    echo "scale=2; $(cat /sys/block/zram0/orig_data_size) / $(cat /sys/block/zram0/compr_data_size)" | bc

    # Monitor swap usage
    watch -n 1 'swapon --show && free -h'
    ```

=== "配置文件"

    - **`/etc/default/armbian-zram-config`**：ZRAM 主配置
    - **`/etc/sysctl.d/99-armbian-memory.conf`**：swappiness 与 VM 参数
    - **`zramctl`**：显示 ZRAM 设备的详细统计
    - **`swapon --show`**：显示活动 swap 设备（包括 ZRAM）

<!--- footer STOP from tools/include/markdown/MEM001-footer.md --->


~~~ bash title="Memory"
armbian-config --cmd MEM002
~~~


~~~ bash title="Tune Memory"
armbian-config --cmd MEM003
~~~




## 调校配置文件


调校配置文件——让内核与 CPU 调校匹配这台机器的角色


<!--- section image START from tools/include/images/TUNE01.png --->
![调校配置文件](../../docs/images/TUNE01.png)
<!--- section image STOP from tools/include/images/TUNE01.png --->


<!--- header START from tools/include/markdown/TUNE01-header.md --->
Armbian 的默认值是为大多数 Armbian 用户拥有的那种机器调校的：一台从存储卡启动的单板计算机，闪存写入寿命是稀缺资源，内存以百兆计。回写被推迟两分钟，让许多小写入合并成少数几个擦除块；换页宁可换进压缩内存，也不用任何真实的 swap 设备。对那台机器来说，这些默认值是正确的。

同一套用户空间也会跑在多核 NVMe 构建服务器、NAS 设备与台式机上。在那里，同样的配置就不只是次优了：当一台机器有几十 GB 的页缓存时，两分钟的延迟回写就是一个巨大的积压，任何要求数据落盘的操作都必须先把它全部清完——与此同时每个等待这次刷写的进程都处于阻塞且不可中断的状态，CPU 却无所事事。

调校配置文件告诉系统：它实际是那些机器中的哪一种。

*配置文件控制什么*

- **换页压力**——内核把匿名页移出内存的积极程度
- **脏页上限**——写入者被限流之前，未写入数据可以累积多少
- **回写间隔**——刷写线程多久运行一次，以及页面至少多旧才会被它们处理
- **日志提交间隔**——ext4 把元数据攒多久再提交到磁盘
- **CPU 能耗偏好**——要求处理器站在功耗/性能曲线的哪个位置

---

**无需重启。** 每项设置都会应用到正在运行的系统，并写入某处能在重启后幸存的地方：内核参数通过 `sysctl` 与 `/etc/sysctl.d/` 下的一个 drop-in 文件；文件系统提交间隔通过重新挂载并写入 `/etc/fstab`；CPU 偏好则直接设置并通过一个小的 systemd 单元持久化。没有任何东西被重启，没有服务被打断，`reset` 也能以同样的方式把机器恢复到发行版默认值。

<!--- header STOP from tools/include/markdown/TUNE01-header.md --->


~~~ bash title="Tuning profile"
armbian-config --cmd TUNE01
~~~


<!--- footer START from tools/include/markdown/TUNE01-footer.md --->
=== "配置文件"

    | 配置文件 | 用途 | Swappiness | 脏页上限 | 回写 | ext4 提交 | CPU 偏好 |
    |---------|-----|------------|-------------|-----------|-------------|----------|
    | `sbc` | SD 卡或 eMMC 启动 | 100 | 内存的 20% | 120 秒 | 120 秒 | 功耗 |
    | `balanced` | 无明显角色 | 60 | 内存的 20% | 5 秒 | 5 秒 | 默认 |
    | `desktop` | 交互式使用 | 10 | 10%，最大 2 GiB | 5 秒 | 15 秒 | balance_performance |
    | `builder` | 在 SSD/NVMe 上编译、跑 CI | 1 | 10%，最大 4 GiB | 5 秒 | 30 秒 | 性能 |
    | `nas` | 文件服务器 | 10 | 20%，最大 8 GiB | 15 秒 | 30 秒 | balance_power |

    `sbc` 与 Armbian 历史上的默认值最接近。如果你什么都没改过，
    而且是从存储卡启动的，那你现在用的大约就是这个配置。

    **脏页上限随机器的规模伸缩。** 单看一个百分比是行不通的：
    20% 在 1 GB 的板子上是 200 MB，在 128 GB 的服务器上却是 25 GB，而 25 GB
    未写入数据远超任何单次刷写应有的负担。百分比让大机器保持理智，
    上限让大机器上的积压保持小，而 32 MiB 的下限则避免很小的板子
    不停限流写入者。上限约束的是要写的数据量，而不是设备写它花多久
    ——在慢速存储上刷写仍可能慢，只是不会慢到没有边际。

=== "选择配置文件"

    - **从存储卡启动？** 用 `sbc`。存储卡磨损是一种真实的故障模式，
      这个配置就是保护它的。
    - **根文件系统在 SSD、NVMe 或机械盘上，通用用途？** `balanced` 是稳妥的
      默认；如果是你坐在面前的工作站，就用 `desktop`。
    - **编译、构建镜像或跑 CI？** 用 `builder`。这个配置让 `sync` 保持便宜，
      这一点比听上去更重要——见*为什么这很重要*。
    - **提供文件服务？** 用 `nas`。更大的缓冲区能吸收流式写入，
      不会让客户端的 `fsync` 排在巨大积压之后等待。

    一次只有一个配置文件生效，且切换不是累积的：每次应用都是重写配置，
    而不是在上一次的基础上叠加。

=== "这些设置的作用"

    - **`vm.swappiness`**（0–100）：内核换出匿名页的容易程度。
      高值适合 ZRAM，因为对 ZRAM 来说"换页"意味着压缩进内存。低值适合
      内存富余的机器，因为对它们来说换页代价大于收益。`builder` 用的是 1
      而不是 0，让 swap 保持可用作为后备，而不是被事实上禁用。它不是对
      OOM killer 的防护：swappiness 只设定换页的相对代价，如果没有配置
      swap，或触及了 cgroup 限制，取什么值都没用。
    - **脏页上限**（`vm.dirty_bytes` / `vm.dirty_ratio`）：多少已修改数据
      可以留在内存中不写。这个值越大，一次完整刷写花的时间越长。
      注意字节形式与比率形式互斥——设置一个会把另一个清零，
      所以每个配置文件只采用一种形式。
    - **`vm.dirty_writeback_centisecs`**：刷写线程多久醒来一次。SBC
      默认值 12000 下它们每两分钟醒一次；这期间任何请求刷写的操作
      几乎发现不到有什么已经写下去了。
    - **`vm.dirty_expire_centisecs`**：脏页至少要有多旧，回写才会处理它。
    - **ext4 `commit`**：日志攒元数据的时间。越长意味着写入次数越少、
      事务越大；强制提交的刷写要做的事就多得多，其他进程会在其期间阻塞在日志上。
    - **CPU 能耗/性能偏好**：只存在于 `intel_pstate` 与
      `amd-pstate-epp` 上。大多数 ARM cpufreq 驱动没有这个旋钮，
      在这些板子上配置文件就不做这项设置。

=== "为什么这很重要"

    延迟回写看起来是免费的，因为它的代价不是在数据写入时支付的。
    它是之后一次性支付的，由下一个要求数据落盘的操作支付——可能是一次
    `fsync`、一次 `sync`、一次卸载文件系统，或包管理器提交一次安装。

    这笔账随推迟时间增长。在大页缓存的机器上，两分钟累积的写入
    可能有好几 GB，而刷写必须先全部清完才能返回。

    有三件事让情况比单纯的慢刷写更糟：

    - **等待回写的进程无法被中断。** 它处于不可中断睡眠，信号送不进去
      ——`SIGKILL` 也一样。给操作套一个超时并不能约束它，因为超时
      实际上无法取消它。
    - **负载均值会把这些进程算进去。** 于是 CPU 大体空闲，负载数字却
      飙到几百，这是种令人困惑的诊断信号：机器看起来过载了，
      其实是在等待。
    - **`sync` 是全局的。** 它刷写所有文件系统，不只是调用者的。在
      一台跑着多个不相关任务的机器上，每个任务的刷写都要等其他所有
      任务的未写入数据，于是延迟被摊给大家，而不是被限制在一处。

    这个模式见过一次就容易认出来：负载均值远超核心数、`%wa` 与 `%id`
    同时很高，以及许多进程处于 `D` 状态。

    ```sh
    uptime                                    # load average
    vmstat 1 5                                # look at the wa and id columns
    ps -eo state,comm | awk '$1=="D"'         # processes blocked on I/O
    ```

    这就是为什么面向真实存储的配置文件选择限制未写入数据，而不是把它
    最大化。刷写花多久仍然取决于设备，但它被限制在几 GB 之内，而不是
    由累积总量决定——在能维持每秒数百 MB 的存储上通常只要几秒，
    无论如何都是一个你可以推理的数字。

    在存储卡上，这笔账确实反过来算，这正是 `sbc` 的用途：更少、更大的
    写入延长卡的寿命，偶尔的长刷写是为易磨损硬件付出的合理代价。

=== "命令行"

    ```sh
    # What is available, and what each is for
    armbian-config --api module_tuning_profile list

    # Apply one
    armbian-config --api module_tuning_profile apply builder

    # Active profile plus the values actually in effect
    armbian-config --api module_tuning_profile status

    # Back to distribution defaults
    armbian-config --api module_tuning_profile reset
    ```

    没有应用任何配置文件时 `status` 以非零码退出，因此可以在脚本中
    用作条件判断：

    ```sh
    if ! armbian-config --api module_tuning_profile status >/dev/null; then
        armbian-config --api module_tuning_profile apply nas
    fi
    ```

=== "故障排除"

    - **swappiness 与配置文件说的不符**：另一个 drop-in 覆盖了它。
      `systemd-sysctl` 按文件名顺序应用 `/etc/sysctl.d/`，最后设置某个
      键的文件获胜。这个配置文件命名为 `99-zz-armbian-tuning-profile.conf`，
      就是为了让它排在其他所有文件之后——包括 `99-sysctl.conf`，它是
      指向 `/etc/sysctl.conf` 的符号链接，发行版常在那里第二次设置
      `vm.swappiness`。排序更晚的文件仍然能赢过它，所以 `apply` 会检查
      结果并点名获胜的文件：

      ```text
      WARNING: vm.swappiness is 100, profile asked for 1
               overridden by /etc/sysctl.d/99-sysctl.conf
               (which is a link to /etc/sysctl.conf)
      ```

      从它点名的文件里删掉冲突的那一行，否则配置文件撑不过重启——
      注意在此之前它*看起来*是正确的，因为直接应用该文件是有效的，
      只有完整重载才会重演这场竞争。
    - **`vm.dirty_ratio` 读数为 0**：在 `desktop`、`builder` 与 `nas` 上
      属预期行为。它们使用基于字节的形式，设置 `vm.dirty_bytes` 会把
      比率清零。上限在 `vm.dirty_bytes` 里。
    - **`reset` 之后 CPU 偏好仍被设置**：应用它的单元已经没了，但它写入
      的值还在硬件里，也没有文件可以回退。它会在下次启动时回到平台
      默认值。`reset` 涉及的其他所有内容都会立即回退。
    - **`apply` 说提交间隔没有被更改**：fstab 编辑被拒绝了，因为根条目
      有地方与预期不符——最常见的是有多于一行挂载 `/`。没有任何东西被
      修改；`grep ' / ' /etc/fstab` 通常能说明原因。
    - **CPU 偏好没有被应用**：检查这个旋钮是否存在——
      `ls /sys/devices/system/cpu/cpu0/cpufreq/energy_performance_preference`。
      大多数 ARM 板子没有它，配置文件也不会假装它有。
    - **非 ext4 根文件系统上什么都没变**：提交间隔是 ext4 挂载选项。
      在 btrfs、f2fs 或 xfs 上这部分会跳过；sysctl 与 CPU
      设置仍然会应用。

=== "配置文件"

    - **`/etc/sysctl.d/99-zz-armbian-tuning-profile.conf`**：内核参数。
      每次应用都会重写——请编辑配置文件，而不是这个文件。
    - **`/etc/systemd/system/armbian-tuning-profile.service`**：在启动时
      应用 CPU 偏好。只在有该旋钮的硬件上安装——没有旋钮的板子上
      干脆没有这个单元，而不是放一个什么都不做的单元。
    - **`/etc/default/armbian-tuning-profile`**：记录当前活动的是哪个
      配置文件，以及何时应用的。
    - **`/etc/fstab`**：根条目上的 ext4 提交间隔。挂载选项就该放这里，
      这样 `findmnt` 与 `fstab` 对文件系统挂载方式的认知保持一致。

    fstab 编辑只触碰根条目上的 `commit=` 这一个 token。其他所有
    选项与所有其他行都逐字节保持原样，一份带时间戳的备份保存为
    `/etc/fstab.armbian-tuning.<date>`，结果在安装前会经过检查——恰好
    一条根条目，其设备、挂载点与文件系统类型不变，且选项处于被要求的
    状态。任何一条不满足，就会恢复备份，什么都不改。

<!--- footer STOP from tools/include/markdown/TUNE01-footer.md --->


~~~ bash title="Show tuning profile"
armbian-config --cmd TUNE02
~~~


~~~ bash title="CPU frequency"
armbian-config --cmd TUNE03
~~~