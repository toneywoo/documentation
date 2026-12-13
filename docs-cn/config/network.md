---
seo_title: "Armbian 网络配置：Wi-Fi 与静态 IP"
description: "在 Armbian 上配置有线与无线网络：用 armbian-config 在单板计算机上设置 Wi-Fi、静态 IP、DHCP 以及高级桥接配置。"
comments: true
---

> 译自 [docs/config/network.md](../../docs/config/network.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 固定与无线网络设置

## 基础设置


基础网络设置


<!--- section image START from tools/include/images/BNS001.png --->
![基础设置](../../docs/images/BNS001.png)
<!--- section image STOP from tools/include/images/BNS001.png --->


<!--- header START from tools/include/markdown/BNS001-header.md --->
``` mermaid
graph LR
  A{Select interface} --> B[Configure];
  A{Select interface} --> C[Drop];
  C ---->A;
  B -->F[DHCP];
  B ---->G[Static];
  G ------>| MAC, IP, route, GW, DNS|H[Configured];
  F -->| MAC | H[Configured];
```

<!--- header STOP from tools/include/markdown/BNS001-header.md --->


~~~ bash title="Basic setup"
armbian-config --cmd BNS001
~~~


<!--- footer START from tools/include/markdown/BNS001-footer.md --->
**选择接口：**  
选择想要的网络接口，例如：

- `eth0` 用于有线以太网
- `wlan0` 用于无线连接

如果选择的是**无线接口**：

- 系统会列出可用的接入点（AP）。
- 选择你偏好的 AP，并在提示时输入密码。
- 开放式网络则把密码字段留空。

**IP 地址配置：**  
在以下二者中选择：

- **DHCP（动态主机配置协议）：**  
  自动分配 IP 地址。

- **静态 IP：**  
  手动填写以下信息：
  - **MAC 地址（可选）：** 如果你想伪造 MAC 地址则填写。
  - **IP 地址：** 使用 CIDR 表示法（例如 `192.168.1.10/24`）。
  - **路由：** 默认为 `0.0.0.0/0`。
  - **网关：** 通常是路由器的 IP（例如 `192.168.1.1`）。
  - **DNS：** 默认为 `9.9.9.9`，也可以指定其他的。

**完成配置：**  

- 检查并确认你的设置。
- 系统将应用这些配置。
- 之后你的网络连接应该就完全建立起来了。

如果遇到任何问题，或你想要完全的控制权，请按照[手动网络配置指南](https://docs.armbian.com/user-guide/networking/)操作。

<!--- footer STOP from tools/include/markdown/BNS001-footer.md --->


~~~ bash title="Remove Fallback DHCP Configuration"
armbian-config --cmd BNS002
~~~



## 查看配置


查看网络配置


<!--- section image START from tools/include/images/VNS001.png --->
![查看配置](../../docs/images/VNS001.png)
<!--- section image STOP from tools/include/images/VNS001.png --->


<!--- header START from tools/include/markdown/VNS001-header.md --->
查看网络配置让你能以 Netplan YAML 配置的形式显示系统当前生效的网络设置。它以清晰、人类可读的格式展示接口、IP 地址、网关、DNS 服务器及其他网络细节。对于使用 Netplan 管理网络接口的系统，这在进行核实、故障排除或手动编辑网络设置时很有用。

<!--- header STOP from tools/include/markdown/VNS001-header.md --->


~~~ bash title="View configuration"
armbian-config --cmd VNS001
~~~


## 高级


高级桥接网络配置

#### 添加或更改


添加 / 更改接口


<!--- header START from tools/include/markdown/NEA002-header.md --->
``` mermaid
graph LR
  A[Network] --> B[Add / Change interface];
  A[Network] --> O[Revert to defaults];
  A[Network] --> P[Show configuration];
  B ---->E[Wired];
  B ---->F[Wireless];
  E -->R[DHCP];
  E -->T[Static];
  E -->S[Spoof MAC];
  F -->X[Station];
  F -->W[Access point]; 
```

<!--- header STOP from tools/include/markdown/NEA002-header.md --->


~~~ bash title="Add or Change"
armbian-config --cmd NEA002
~~~


<!--- footer START from tools/include/markdown/NEA002-footer.md --->
=== "有线设备检查"

    要配置你的网络设备，它们需要得到内核的支持。

    核实方法，运行命令：

    ```sh
    ip addr
    ```

    接口名通常类似 eth0、enp4s3 或 lan。

=== "无线设备检查"

    要配置你的无线网络设备，它们需要得到内核的支持。

    核实方法，运行命令：

    ```sh
    iw dev | awk '$1=="Interface"{print $2}'
    ```

    接口名通常类似 `wlan0`、`wlo1` 或 `wlx12334c47dec3`。如果返回空白，说明你的 Wi-Fi 设备 / dongle 未得到内核支持。

<!--- footer STOP from tools/include/markdown/NEA002-footer.md --->


~~~ bash title="Revert to Armbian defaults"
armbian-config --cmd NEA003
~~~


~~~ bash title="Show configuration"
armbian-config --cmd NEA004
~~~


~~~ bash title="Show active status"
armbian-config --cmd NEA005
~~~