---
seo_title: "Armbian 镜像品牌/厂商构建开关"
description: "为 Armbian 镜像换牌：VENDOR、VENDORURL、VENDORLOGO、MAINTAINER 及相关开关，写入 /etc/os-release、/etc/issue、登录 MOTD 与 .deb 软件包元数据。"
---

> 译自 [docs/build-framework/switches/branding.md](../../../docs/build-framework/switches/branding.md)｜基线 commit `b37ba3dd`（2026-12-30 随上游 main 重译）｜2026-12-13 译｜[索引与约定](../../INDEX.md)

# 品牌

重新定义所构建镜像的身份——操作系统名称、URL、logo、MOTD 颜色与软件包
维护者。设置这些可交付你自己的白牌镜像，而不是原装 Armbian。它们通常在
一个[构建配置文件](../getting-started.md#cli)里一起设置。

这些开关填充镜像的身份文件：`/etc/os-release`、`/etc/issue` 与
`/etc/issue.net`、`/etc/armbian-release`、`/etc/armbian-image-release`、
登录 MOTD，以及生成的 `.deb` 软件包的 `Maintainer` 字段。

!!! info "默认值是刻意的占位符"
    留空不设时，框架用占位的回退值填充这些（如下面默认值所示），因此未经
    品牌化的构建自报为 `Armbian-unofficial`，而不是冒充正式发布版本。品牌化
    的构建会覆盖整组——见末尾的[示例](#一次完整换牌)。

#### VENDOR

`string` · 默认：`Armbian-unofficial`

厂商/操作系统名称。写入 `/etc/os-release` 的 `PRETTY_NAME`（形式为
`<VENDOR> <version> <release>`）、`/etc/issue`、`/etc/issue.net` 与
`/etc/armbian-release`。未设置时变为 `Armbian-unofficial`，标记该镜像不是
官方构建。

#### VENDORPRETTYNAME

`string` · 可选

记录在 `/etc/armbian-image-release`（`VENDORPRETTYNAME=`）中的友好厂商名。
留空不设时默认取镜像中的 `VENDOR`。

#### VENDORCOLOR

`string`（ANSI 256 / `R;G;B`）· 默认：`247;16;0`

登录 MOTD 中厂商标 logo 使用的颜色。写入 `/etc/armbian-release`。

#### VENDORURL

`string`（URL）· 默认：`https://duckduckgo.com/`

操作系统的主页——os-release 的 `HOME_URL`。

#### VENDORDOCS

`string`（URL）· 默认：`https://docs.armbian.com/`

文档 URL，记录在 `/etc/armbian-release`。

#### VENDORSUPPORT

`string`（URL）· 默认：`https://community.armbian.com/`

支持 URL——os-release 的 `SUPPORT_URL`。

#### VENDORPRIVACY

`string`（URL）· 默认：`https://duckduckgo.com/`

隐私政策 URL——os-release 的 `PRIVACY_POLICY_URL`。

#### VENDORBUGS

`string`（URL）· 默认：`https://armbian.atlassian.net/`

Bug 报告 URL——os-release 的 `BUG_REPORT_URL`。

#### VENDORLOGO

`string` · 默认：`armbian-logo`

写入 os-release `LOGO=` 的 Freedesktop 图标名——桌面**关于**对话框或
`fastfetch` 等工具从图标主题解析的图标。框架只自带 `armbian-logo` 素材
（例如 `/usr/share/pixmaps/armbian-logo.svg`），所以自定义值（比如
`acme-logo`）解析不到东西，除非你还安装一个同名的匹配图标。它**不是**启动
画面；要更改 Plymouth 启动 logo，见下文
[启动画面（Plymouth）](#启动画面plymouth)。

#### MAINTAINER

`string` · 默认：`John Doe`

写入生成的 `.deb` 软件包 `Maintainer:` 字段（`DEBIAN/control` 与 changelog
尾部）并记录在 `/etc/armbian-release` 的维护者名称。它不会对软件包做密码学
签名。

#### MAINTAINERMAIL

`string` · 默认：`john.doe@somewhere.on.planet`

与 `MAINTAINER` 一起写入 `.deb` `Maintainer:` 字段的维护者电子邮件。

#### PLYMOUTH

`string` · 默认：`yes`

构建并安装 Plymouth 图形启动画面（`armbian-plymouth-theme` 软件包）。设
`no` 可跳过它，用于纯文本启动或更小的镜像。当板子没有桌面支持
（`DESKTOP_SUPPORT=no`）时强制为 `no`。自定义 logo 见
[启动画面（Plymouth）](#启动画面plymouth)。

## 一次完整换牌

品牌化的构建在一个构建配置里整组设置。例如官方 Armbian 镜像使用的值：

```bash
declare -g VENDOR="Armbian"
declare -g VENDORCOLOR="247;16;0"
declare -g VENDORURL="https://www.armbian.com"
declare -g VENDORDOCS="https://docs.armbian.com"
declare -g VENDORSUPPORT="https://forum.armbian.com"
declare -g VENDORPRIVACY="https://www.armbian.com"
declare -g VENDORBUGS="https://www.armbian.com/bugs"
declare -g VENDORLOGO="armbian-logo"
declare -g MAINTAINER="Armbian Linux"
declare -g MAINTAINERMAIL="info@armbian.com"
```

!!! note "官方构建"
    当 `VENDOR=Armbian` 时，框架还会拒绝在社区/不受支持组合上做厂商品牌化
    （它会重置其中几个字段），所以只有真正官方的镜像才携带完整的 Armbian
    身份。

## 启动画面（Plymouth）

图形启动画面是独立于上面品牌开关的素材——它**不受** `VENDORLOGO` 控制。
它随 `armbian-plymouth-theme` 软件包发布。

要使用你自己的启动 logo，替换构建框架中的源图片：

- **文件：** `packages/plymouth-theme-armbian/armbian-logo.png`
- **尺寸：** **方形 PNG**，构建时调整到 **256×256**——提供 256×256（或更大
  的方形；它会被缩小），透明背景（启动画面背景是黑色）。

构建把它安装为 `/usr/share/plymouth/themes/armbian/bgrt-fallback.png`。
`bgrt-fallback` 这个名字意味着它是固件不提供 BGRT 启动 logo 时使用的
logo——几乎所有 SBC 都是这种情况，所以这就是你实际看到的 logo。

同一文件夹中的配套素材：`watermark.png`（333×50，居中显示的字标）与
`spinner.gif`（调整为 52×52 的旋转指示图）。

!!! tip "不编辑框架树"
    从 `userpatches/customize-image.sh` 你可以覆盖 rootfs 中的
    `/usr/share/plymouth/themes/armbian/bgrt-fallback.png`（256×256）。
    Plymouth 的早期启动副本住在 initramfs 里，构建会在
    `customize-image.sh` 之后重新生成它，所以把文件放到那里就够了。