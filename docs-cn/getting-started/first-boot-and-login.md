---
title: 首次启动与登录
seo_title: "Armbian 的首次启动与登录"
description: "第一次给板子上电并完成首次运行设置：用户账户、密码、网络、语言、可选的 GitHub 密钥、桌面与内核，图形向导与文本向导均可。用 FIDO2 安全密钥解锁并登录。"
---

> 译自 [docs/getting-started/first-boot-and-login.md](../../docs/getting-started/first-boot-and-login.md)｜基线 commit `67bfae71`（2026-12-16 随上游 main 重译）｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 首次启动与登录

## 首次启动

如果你用的是 SD 卡，把它插入卡槽并给板子上电。在较慢的板子上配 Class 10 SD 卡，首次启动（带 DHCP）可能长达两分钟。

## 首次运行设置

首次启动时，设置向导会问几个问题并创建你的用户账户。它有两种形式，步骤相同：

- **图形向导**：用于桌面镜像，以及带触摸屏没有键盘的板子。显示在屏幕上。
- **文本向导**：用于 CLI 镜像，出现在屏幕、串口控制台和 SSH 上。

要通过 SSH 访问板子，以 **root** 登录，密码 **1234**。要查找板子的 IP 地址，可以使用[这个工具](https://angryip.org/)。

设置过程会询问：

1. **网络。** 没有有线连接时，向导会列出它搜索到的 Wi-Fi 网络。这一步也可以跳过。
2. **用户名。** 输入一个新用户名，比如 `jane`，创建本地账户。或者输入 `@` 加上你的 GitHub 用户名，比如 `@jane-doe`：向导会查询该账户，并使用它的全名、用户名和公开 SSH 密钥。
3. **密码。** 新用户和 `root` 共用一个密码。新用户可以使用 `sudo`。
4. **Customize**（可选）。Shell、语言、时区、键盘、全名与用户名，以及 **Disable root password login over SSH**。使用 GitHub 账户时还有：导入它的 SSH 密钥，以及应用它的 dotfiles（该账户的公开 `armbian-dotfiles` 仓库：其中的文件会放到新用户的家目录；镜像需要在首次登录时支持 dotfiles）。有些镜像还有 **Desktop** 与 **Kernel**。见[桌面与内核](#桌面与内核)。
5. **Install**（仅 UEFI）。如果有另一个驱动器，向导随后会提议把系统复制过去。图形向导还能在 **Advanced** 下以新的文件系统与加密安装它。在 live ISO 上，文本向导也提供加密。见[安装到内置存储](install-to-internal-storage.md#从首次运行向导复制)。

**Disable root password login over SSH** 默认开启：此后 `root` 只能通过密钥经 SSH 登录。导入的 SSH 密钥对 `root` 同样有效。没有密钥时，`root` 保留密码登录。如果其他 sshd 设置允许 root 密码登录，首次登录会打印一条警告。可以用 `sudo sshd -T -C user=root,host=localhost,addr=127.0.0.1 | grep permitrootlogin` 检查（`-C` 会应用适用于 `root` 的 `Match` 块）。想为 `root` 保留密码登录，在 Customize 中取消该选项。

语言、时区和键盘根据板子所在位置选定。按 **F2** 可在向导的中英文界面之间切换。

### 桌面与内核

**Desktop** 在桌面镜像上显示。它列出 Armbian 在这个发行版中支持的桌面，以及软件包集合：minimal、mid 或 full。新桌面在设置期间下载，并替换已安装的桌面。

**Kernel** 在仓库有另一个内核分支、且板子有网络连接时显示。每个分支显示它的 Linux 版本：

* **current**：推荐的内核。
* **edge**：最新的内核，测试较少。
* **legacy**：更早的内核，面向需要它的硬件。
* **vendor**：板子制造商的内核。

新内核在设置期间安装，重启后生效。最后一页随后提供 **Restart now**。

* 图形向导：**Desktop** 与 **Kernel** 在 Customize 中。各打开自己的页面。
* 文本向导：**desktop** 在 Customize 中。内核是密码之后的一个单独步骤：**Left** 与 **Right** 更换分支。

在 live ISO 上，两个选择都在安装过程的 **Advanced** 部分。安装会下载软件包。已安装的系统在它首次启动时切换。

### 加密磁盘

在带口令的加密系统上，启动屏幕会询问口令。带密钥文件时，启动屏幕显示 **Unlocking encrypted disk**，磁盘不经询问就解锁。

带安全密钥时，启动屏幕显示 **Touch the security key to unlock the disk.**。触碰密钥。没有密钥时：

* 插上恢复 U 盘：磁盘不经询问就解锁。
* 或按 **Enter**，然后输入带连字符的恢复密钥。

图形向导能把安装加密到另一个驱动器。在 live ISO 上，文本向导也能。见[加密自首次运行向导](install-to-internal-storage.md#加密自首次运行向导)。

### 安全密钥

选了 **Also log in with a touch**，FIDO2 安全密钥就能登录你。密码仍然可用。

* 在板子屏幕上登录：在提示处触碰密钥。约 30 秒不触碰，随后出现密码提示。
* 登录屏幕、锁屏、`sudo`、`su` 与 polkit：在空密码上按 **Enter**，然后触碰密钥。
* SSH、Cockpit、xrdp 与串口控制台：密钥不响应。用密码或 SSH 密钥。来自另一台计算机的请求不能让密钥闪烁。

用 `armbian-security-key` 管理安全密钥：

    sudo armbian-security-key status                # the keys present and what they unlock
    sudo armbian-security-key enroll-login jane     # a touch logs jane in
    sudo armbian-security-key remove-login jane     # the password only
    sudo armbian-security-key lock-on-removal on    # removal of the key locks all sessions
    sudo armbian-security-key enroll-ssh jane       # an SSH key on the security key (ed25519-sk)
    sudo armbian-security-key enroll-disk --usb /dev/sdb1   # the key unlocks the disk, recovery key file on a USB stick

**Lock on removal** 对 `loginctl lock-sessions` 能锁定的桌面有效。已在 XFCE 上测试。

[YubiKey](https://link.amazon/B06zAnnZm) 也能用一次触碰敲出一个一次性密码。在登录屏幕，一次触碰会先敲出一个错误的密码。你可以用 `ykman config usb --disable OTP` 关掉经 USB 的 OTP 应用。这也会关掉 HMAC-SHA1 质询-响应，例如用于密码数据库或加密磁盘。先检查 OTP 与质询-响应的所有用途。要重新打开，运行 `ykman config usb --enable OTP`。

### GitHub 登录

如果有 GitHub 账户，向导会提供 **Sign in**。它显示一个代码和一个二维码。在手机或电脑上打开 [github.com/login/device](https://github.com/login/device) 并输入该代码。登录成功后，设置过程会为这台设备生成一个 SSH 密钥，并把它作为签名密钥添加到你的 GitHub 账户：来自这台设备的提交会显示为已验证。

默认情况下设备只能签名提交。**Push from this device** 还会为该密钥添加登录权限，并保持一个 GitHub CLI 登录：这样设备就能推送该账户的所有仓库。请在登录前选择它：登录时会按这个选择向 GitHub 请求相应权限。

选了 **Push from this device** 且插着 FIDO2 安全密钥时，设置过程会在安全密钥上生成第二个 SSH 密钥。设置过程询问时触碰密钥。GitHub 得到这个密钥用于登录：此后一次推送需要触碰一次密钥。触碰之后，连接保持打开 60 分钟：随后的推送不再需要触碰。设备密钥仍然签名提交，不需要触碰。

* 图形向导：该选项在 GitHub 卡片中，**Sign in** 旁边。仅在登录前显示。
* 文本向导：该选项在 Customize 中。登录后的更改会触发一次带新代码的新登录，设置过程会等到它完成或取消为止。

即使不登录，找到的账户仍会设置新用户的 `git` 姓名与邮箱。该账户的 SSH 密钥可用于新用户的账户和 `root`。

### 图形向导

![图形向导：账户](../../docs/images/firstrun-gui-account.png)

已找到 GitHub 账户。**Sign in** 是可选项：

![图形向导：找到 GitHub 账户](../../docs/images/firstrun-gui-github.png)

登录界面显示代码和页面的二维码：

![图形向导：GitHub 登录](../../docs/images/firstrun-gui-signin.png)

**Customize** 打开其他设置：

![图形向导：customize](../../docs/images/firstrun-gui-customize.png)

**Time zone**、**Language** 和 **Keyboard** 会打开带搜索框的列表：

![图形向导：区域与键盘](../../docs/images/firstrun-gui-region.png)

**Desktop** 与 **Kernel** 打开它们自己的页面：

![图形向导：桌面](../../docs/images/firstrun-gui-desktop.png)

![图形向导：内核](../../docs/images/firstrun-gui-kernel.png)

没有有线连接时，向导从 Wi-Fi 网络开始：

![图形向导：Wi-Fi](../../docs/images/firstrun-gui-wifi.png)

### 文本向导

文本向导显示相同的步骤，每屏一个问题。按键列在每屏底部：**Enter** 继续，**Tab** 打开 Customize，**F3** 开始 GitHub 登录。

![文本向导：用户名](../../docs/images/firstrun-text-username.png)

![文本向导：找到 GitHub 账户](../../docs/images/firstrun-text-account.png)

终端足够大（80x24 或以上）且字体包含半块字符时，二维码可以正常显示。否则页面和代码以文本形式显示：

![文本向导：GitHub 登录](../../docs/images/firstrun-text-signin.png)

![文本向导：Wi-Fi](../../docs/images/firstrun-text-wifi.png)

![文本向导：customize](../../docs/images/firstrun-text-customize.png)

有另一个内核分支可用时，会显示内核步骤：

![文本向导：内核](../../docs/images/firstrun-text-kernel.png)

设置完成后，出现登录提示符。如果是桌面镜像，则会启动桌面。

在文本向导中按 **Ctrl-C** 可改为回答纯文本提示。

??? note "文本提示（回退）"
    以下情况会出现纯文本提示：向导未安装时（例如 `armhf` 镜像）、在文本向导中按 **Ctrl-C** 之后，以及在没有类型的终端上（`TERM=dumb`，例如通过 SSH 的自动化）。

    在本地控制台上，提示还会先询问键盘布局。走 SSH 或在串口控制台上，则沿用你计算机的布局。

    ```text
    Welcome to Armbian!

    Documentation: https://docs.armbian.com | Community support: https://forum.armbian.com

    IP address: 192.168.1.42

    Create root password: ********
    Repeat root password: ********

    Shell: BASH

    Creating a new user account. Press <Ctrl-C> to abort

    Please provide a username (eg. your first name): jane
    Create user (jane) password: ********
    Repeat user (jane) password: ********

    Please provide your real name: Jane

    Dear Jane, your account jane has been created and is sudo enabled.
    Please use this account for your daily work from now on.

    Internet connection was not detected.

    Connect via wireless? [Y/n] y

    Detected wireless networks:

    1        NETWORK
    2        MY-WIFI

    Enter a number of SSID: 2

    Enter a password for MY-WIFI: ********

    Detected timezone: Europe/Ljubljana

    Set user language based on your location? [Y/n] y

    Generating locales: sl_SI.UTF-8
    root@bananapim2pro:~#
    ```

???+ tip "自动化配置"
    所有答案都可以预先设置，让首次启动无需提问。见[自动配置](../user-guide/autoconfig.md)。

---

**上一篇：**[把镜像写入介质](writing-the-image.md)

**下一篇：**[登录后的第一步](first-steps.md)

返回[入门指南](index.md)总览。