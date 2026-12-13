---
seo_title: "Armbian 网络：静态 IP、Wi-Fi 与 Netplan"
description: "用 Netplan、systemd-networkd 与 NetworkManager 在单板计算机上配置 Armbian 网络，含静态 IP 地址与 DHCP 示例。"
---

> 译自 [docs/user-guide/networking.md](../../docs/user-guide/networking.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

## 网络

Armbian 使用 [**Netplan.io**](https://netplan.io/) 来描述网络配置。Netplan 是一个以声明式方式轻松配置 Linux 网络的工具。
如果你想手动配置网络，只需编辑和创建 Netplan yaml 文件那么简单（yaml 配置参考见 [Netplan 文档](https://netplan.readthedocs.io/en/stable/netplan-yaml/)）。

自 24.05 发布版本以来，**所有** Armbian 镜像都使用 _Netplan_ 配置网络，无论是 minimal、CLI 还是桌面，Debian 还是 Ubuntu。不过，网络后端会随你是否选择 _minimal_ 镜像而不同。 

## Minimal 镜像

!!! tip "Netplan 渲染器：networkd"

    _Minimal_ 镜像使用 `systemd-networkd` 后端，与所有非 minimal 镜像使用的 `Network-Manager` 相比**占用更小**。`systemd-networkd` 是一个管理网络配置的系统守护进程。它会在网络设备出现时检测并配置它们；它也能创建虚拟网络设备。这个服务很适合简单连接，也可用于搭建复杂的网络配置。

### Armbian 默认值

所有以太网接口都配置为 DHCP，会自动从你的路由器获取 IP 地址。

[`/etc/netplan/10-dhcp-all-interfaces.yaml`](https://github.com/armbian/build/blob/main/extensions/network/config-networkd/netplan/10-dhcp-all-interfaces.yaml)：

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    all-eth-interfaces:
      match:
        name: "e*"
      dhcp4: yes
      dhcp6: yes
      ipv6-privacy: yes
```

### 配置示例

####  设置固定 IP 地址

创建额外的 .yaml 文件时，务必删除默认文件（/etc/netplan/10-dhcp-all-interfaces.yaml），否则默认配置会覆盖你的设置。

下面的例子为 `eth0` 接口配置静态 IP `192.168.1.199`。请按需调整。


!!! question "如何找到设备的以太网接口？"

    使用命令：

    ```sh
    ip addr
    ```
    通常类似 `eth0`、`enp4s3` 或 `lan`。

`/etc/netplan/20-static-ip.yaml`：

```yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    eth0: # Change this to your ethernet interface
      addresses:
      - 192.168.1.199/24
      routes:
      - to: default
        via: 192.168.1.1
      nameservers:
       addresses:
         - 9.9.9.9
         - 1.1.1.1
```

参考也可见 [Netplan 文档](https://netplan.readthedocs.io/en/latest/using-static-ip-addresses/)。

#### 连接到 WiFI 网络


!!! tip "建议为无线网络单独建一个配置文件。"

创建以下文件：

`sudo nano /etc/netplan/30-wifis-dhcp.yaml`：

```yaml
network:
  version: 2
  renderer: networkd
  wifis:
    wlan0:
      dhcp4: true
      dhcp6: true
      access-points:
        "Your-SSID":
          password: "your-password"
```

把 `SSID` 替换为你要连接的网络名称，把 `wlan0` 替换为你系统上使用的 wifi 接口。

!!! question "如何找到设备的 WiFi 接口？"

    使用命令：

    ```sh
    iw dev | awk '$1=="Interface"{print $2}'
    ```
    通常类似 `wlan0`、`wlo1` 或 `wlx12334c47dec3`。如果返回为空，说明你的 WiFi 设备/dongle 不被内核支持。


参考也可见 [Netplan 文档](https://netplan.readthedocs.io/en/latest/examples/#how-to-configure-your-computer-to-connect-to-your-home-wi-fi-network)。

### 应用你的配置

网络配置完成后，就该测试语法并应用了。

#### 修正文件权限

根据 [Netplan 文档](https://netplan.readthedocs.io/en/stable/security/)，权限必须限制给 `root` 用户。

```bash
sudo chmod 600 /etc/netplan/*.yaml
```

#### 测试语法

这会校验语法，并测试你的设备能否连接

```bash
sudo netplan try
```
如果没有警告或错误，并按提示按下了 ENTER，更改就会生效，可以跳过随后的 netplan apply 步骤。

#### 应用配置

```bash
sudo netplan apply
```

# CLI 与桌面镜像

!!! tip "Netplan 渲染器：Network Manager"

服务器 CLI 与桌面镜像使用 `Network-Manager` 后端。你可以用与 minimal 镜像上 `networkd` 后端类似的方法来配置网络。

### 设置固定 IP 地址

下面的例子为 `eth0` 接口配置静态 IP `192.168.1.199`。请按你的喜好调整示例。

!!! question "如何找到设备的以太网接口？"

    使用命令：

    ```sh
    ip addr
    ```
    通常类似 `eth0`、`enp4s3` 或 `lan`。

`/etc/netplan/20-static-ip.yaml`：

```yaml
network:
  version: 2
  renderer: NetworkManager # Different than 'networkd'
  ethernets:
    eth0: # Change this to your ethernet interface
      addresses:
      - 192.168.1.199/24
      routes:
      - to: default
        via: 192.168.1.1
      nameservers:
       addresses:
         - 9.9.9.9
         - 1.1.1.1
```

参考也可见 [Netplan 文档](https://netplan.readthedocs.io/en/latest/using-static-ip-addresses/)。

另外，你也可以通过命令行或桌面上的 GUI 工具直接使用 Network-Manager：

```bash
nmtui-edit eth0
```
??? note "查看截图"
    ![在终端 UI 中编辑网络连接](../../docs/images/edit-connection.png)

把 `eth0` 替换为你的以太网接口名称。

### 连接到 WiFI 网络

连接无线网络时，你可以用上面提到的、适用于 `networkd` 的[同样的方法（minimal 镜像）](#minimal-镜像)。只要注意把 `renderer: networkd` 换成 `renderer: NetworkManager`。

另外，你也可以通过命令行或桌面上的 GUI 工具直接使用 Network-Manager：

```bash
nmtui-connect SSID
```

??? note "查看截图"
    ![选择要连接的 Wi-Fi 网络](../../docs/images/wifi-connect.png)

把 `SSID` 替换为你的无线网络名称。