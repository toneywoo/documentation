---
seo_title: "在 Armbian 上安装桌面环境"
description: "用 armbian-config 工具在 Armbian 单板计算机上安装、卸载与配置 GNOME、KDE、XFCE 等桌面环境。"
comments: true
---

> 译自 [docs/config/desktops.md](../../docs/config/desktops.md)｜基线 commit `7cb0c8ff`（2026-12-26 随上游 main 重译）｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 桌面


安装、卸载与配置桌面环境


<!--- header START from tools/include/markdown/Desktops-header.md --->
> *线条干净、默认合理、毫无多余累赘——一个不碍事的桌面。*

Armbian 的桌面安装使用来自 Debian 与 Ubuntu 仓库的上游元软件包（meta-package），因此与发行版无关，也不依赖预构建的 Armbian 桌面软件包。

**分档安装**

每个桌面都按三种规模之一发布。你可以在任意档位安装，之后无需卸载即可在档位之间切换。

| 档位 | 内容 | 大致体积 |
|---|---|---|
| **最小（Minimal）** | 桌面环境 + 显示管理器 + 基础工具。不含浏览器、不含办公套件。 | ~500 MB |
| **中等（Mid）** | 最小档，外加浏览器、文本编辑器、计算器、图像与 PDF 查看器、媒体播放器、归档管理器与 torrent 客户端。 | ~1 GB |
| **完整（Full）** | 中等档，外加 LibreOffice、GIMP、Inkscape、Thunderbird 与 Audacity。 | ~2.5 GB |

中等与完整档附带的浏览器是自动选择的：Debian 上用 `chromium`，Debian riscv64 上用 `firefox-esr`，Ubuntu 上用 `epiphany-browser`（Ubuntu 的 `chromium` 与 `firefox` 软件包是 snap-shim 包装器，没有 `snapd` 就无法工作，而 Armbian 不提供 `snapd`）。

**工作原理**

- 安装桌面的元软件包（例如 `xfce4`、`gnome-session`），外加对应档位的附加包，以及你的发行版所需的版本特定软件包。
- 跟踪安装过程引入的每一个软件包。清单保存在 `/etc/armbian/desktop/<de>.packages`，所选档位保存在 `/etc/armbian/desktop/<de>.tier`。卸载与降档时使用这些文件，因此只会移除桌面安装所添加的软件包——你之后手动安装的软件包绝不会被动到。
- 应用 Armbian 品牌化：壁纸、图标、登录界面主题以及默认用户设置。
- 配置显示管理器（LightDM、GDM3 或 SDDM），默认启用自动登录。你可以在桌面菜单中禁用自动登录，而无需移除桌面。
- 配置 Profile Sync Daemon（psd）把浏览器配置文件保留在内存中，减少闪存介质磨损。
- 移除某些元软件包附带的不想要的小众附加包（例如 Ubuntu 的 `apport` 崩溃报告器、snap 相关存根）。

**安装后切换档位**

增删档位附加内容无需重新安装。桌面菜单为除当前已安装档位之外的每个档位都提供"将*桌面*更改为*档位*"条目。幕后机制如下：

- 向上切换（minimal → mid → full）只安装更高档位引入的新软件包。
- 向下切换（full → mid → minimal）只移除安装时添加、且不属于较低档位的软件包。你手动安装的软件包不会被动到。

**网络**

某些桌面（尤其是 GNOME）需要 NetworkManager。安装时，NetworkManager 会被配置为与 Armbian 现有的 `systemd-networkd` 共存：有线以太网仍由 `systemd-networkd` 管理，而 NetworkManager 负责处理 WiFi 与 VPN 连接。这避免了对现有网络配置的破坏。

**选择桌面**

Armbian 维护并测试**受支持（Supported）**的桌面。社区成员维护**社区（Community）**桌面。

| 桌面 | 状态 | 最适合 | 大致内存占用（最小档） |
|---|---|---|---|
| XFCE | 受支持 | 单板计算机、低端硬件 | ~300 MB |
| GNOME | 受支持 | 现代桌面、触屏设备 | ~800 MB |
| Cinnamon | 受支持 | 熟悉 Windows 布局的用户 | ~500 MB |
| KDE Plasma | 受支持 | 高级用户、深度定制 | ~600 MB |
| Hyprland | 受支持 | 键盘驱动的 Wayland 平铺、现代外观 | ~200 MB |
| COSMIC | 受支持 | 来自 System76 的现代 Wayland 平铺桌面 | ~1.4 GB |
| MATE | 社区 | 经典 GNOME 2 爱好者、低资源系统 | ~350 MB |
| i3-wm | 社区 | 开发者、键盘驱动的工作流 | ~150 MB |

在你的发行版/架构组合所提供的档位附加包不同，中等与完整档会在上述最小数字之上大约各增加 500 MB 与 2 GB。

!!! warning "桌面安装很耗资源"

    安装桌面环境会下载并安装大量软件包。在全新 Ubuntu 镜像上，完整档会拉入约 2.5 GB，视你的网络连接与设备性能而定，可能耗时不少。安装后需要重启。

    运行 `module_desktops remove` 可回收磁盘空间；作为移除流程的一部分，`apt-get clean` 会自动执行。

!!! note "切换桌面"

    一次只应安装一个桌面环境。安装别的桌面之前请先移除当前桌面，以避免软件包冲突与配置混杂。

<!--- header STOP from tools/include/markdown/Desktops-header.md --->

## 受支持


Armbian 维护并测试这些桌面。

### Cinnamon


安装 Cinnamon（最小档）


<!--- album START from tools/include/images/CINM01/ --->
<div class="gallery-row" markdown>
![LightDM 登录界面](../../docs/images/CINM01/00-greeter.webp){ data-gallery="CINM01" loading=lazy }
![带面板的桌面](../../docs/images/CINM01/01-desktop.webp){ data-gallery="CINM01" loading=lazy }
![主菜单](../../docs/images/CINM01/02-menu.webp){ data-gallery="CINM01" loading=lazy }
![日历弹窗](../../docs/images/CINM01/05-calendar.webp){ data-gallery="CINM01" loading=lazy }
![工作区概览（Expo）](../../docs/images/CINM01/08-expo.webp){ data-gallery="CINM01" loading=lazy }
![Nemo 文件管理器](../../docs/images/CINM01/10-file-manager.webp){ data-gallery="CINM01" loading=lazy }
![系统设置](../../docs/images/CINM01/13-settings.webp){ data-gallery="CINM01" loading=lazy }
![终端中的 armbian-config](../../docs/images/CINM01/18-armbian-config.webp){ data-gallery="CINM01" loading=lazy }
</div>
<!--- album STOP from tools/include/images/CINM01/ --->


<!--- header START from tools/include/markdown/CINM01-header.md --->
Cinnamon 是一个提供先进创新特性与传统用户体验的 Linux 桌面环境。其桌面布局类似于 GNOME 2，底层技术 fork 自 GNOME Shell。Cinnamon 以易用舒适的桌面体验让用户感到宾至如归。

<!--- header STOP from tools/include/markdown/CINM01-header.md --->


~~~ bash title="Cinnamon"
armbian-config --cmd CINM01
~~~


<!--- footer START from tools/include/markdown/CINM01-footer.md --->
=== "显示管理器"

    Cinnamon 默认使用 **LightDM** 作为显示管理器。

=== "会话文件"

    - `/usr/share/xsessions/cinnamon.desktop`
    - `/usr/share/xsessions/cinnamon2d.desktop`

=== "开发"

    想修改这个桌面，从这里开始。

    桌面文件：

    - [`yaml/cinnamon.yaml`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/yaml/cinnamon.yaml)：按档位与发行版划分的软件包
    - [`postinst/cinnamon.sh`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/postinst/cinnamon.sh)：安装后的设置

    共享文件：

    - [`yaml/common.yaml`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/yaml/common.yaml)：所有桌面共用的软件包
    - [`module_desktop_branding.sh`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/module_desktop_branding.sh)：安装壁纸、图标与登录界面主题
    - [`branding/wallpapers/`](https://github.com/armbian/configng/tree/main/tools/modules/desktops/branding/wallpapers)：壁纸
    - [`greeters/lightdm/`](https://github.com/armbian/configng/tree/main/tools/modules/desktops/greeters/lightdm)：LightDM 登录界面

=== "自动登录"

    自动登录配置存放在：

    - `/etc/lightdm/lightdm.conf.d/22-armbian-autologin.conf`

<!--- footer STOP from tools/include/markdown/CINM01-footer.md --->


~~~ bash title="Cinnamon mid"
armbian-config --cmd CINM05
~~~


~~~ bash title="Cinnamon full"
armbian-config --cmd CINM06
~~~


~~~ bash title="Uninstall Cinnamon"
armbian-config --cmd CINM02
~~~


~~~ bash title="Enable autologin (Cinnamon)"
armbian-config --cmd CINM03
~~~


~~~ bash title="Disable autologin (Cinnamon)"
armbian-config --cmd CINM04
~~~


~~~ bash title="Change Cinnamon to minimal"
armbian-config --cmd CINM07
~~~


~~~ bash title="Change Cinnamon to mid"
armbian-config --cmd CINM08
~~~


~~~ bash title="Change Cinnamon to full"
armbian-config --cmd CINM09
~~~






### GNOME


安装 GNOME（最小档）


<!--- album START from tools/include/images/GNME01/ --->
<div class="gallery-row" markdown>
![GDM 登录界面](../../docs/images/GNME01/00-greeter.webp){ data-gallery="GNME01" loading=lazy }
![带顶栏的桌面](../../docs/images/GNME01/02-desktop.webp){ data-gallery="GNME01" loading=lazy }
![带工作区与 dash 的活动概览](../../docs/images/GNME01/03-activities-overview.webp){ data-gallery="GNME01" loading=lazy }
![应用网格](../../docs/images/GNME01/04-app-grid.webp){ data-gallery="GNME01" loading=lazy }
![快捷设置菜单](../../docs/images/GNME01/06-quick-settings.webp){ data-gallery="GNME01" loading=lazy }
![文件](../../docs/images/GNME01/09-files.webp){ data-gallery="GNME01" loading=lazy }
![设置：外观](../../docs/images/GNME01/12-appearance.webp){ data-gallery="GNME01" loading=lazy }
![终端中的 armbian-config](../../docs/images/GNME01/17-armbian-config.webp){ data-gallery="GNME01" loading=lazy }
</div>
<!--- album STOP from tools/include/images/GNME01/ --->


<!--- header START from tools/include/markdown/GNME01-header.md --->
GNOME 是一个现代、易用的 Linux 桌面环境，提供简洁的界面、必备的应用，以及通过扩展实现的定制化。它优先考虑简单性、无障碍与效率。

<!--- header STOP from tools/include/markdown/GNME01-header.md --->


~~~ bash title="GNOME"
armbian-config --cmd GNME01
~~~


<!--- footer START from tools/include/markdown/GNME01-footer.md --->
=== "显示管理器"

    GNOME 默认使用 **GDM3** 作为显示管理器。

=== "会话文件"

    - `/usr/share/xsessions/gnome.desktop`

=== "开发"

    想修改这个桌面，从这里开始。

    桌面文件：

    - [`yaml/gnome.yaml`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/yaml/gnome.yaml)：按档位与发行版划分的软件包
    - [`postinst/gnome.sh`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/postinst/gnome.sh)：安装后的设置

    共享文件：

    - [`yaml/common.yaml`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/yaml/common.yaml)：所有桌面共用的软件包
    - [`module_desktop_branding.sh`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/module_desktop_branding.sh)：安装壁纸、图标与登录界面主题
    - [`branding/wallpapers/`](https://github.com/armbian/configng/tree/main/tools/modules/desktops/branding/wallpapers)：壁纸
    - [`branding/gdm/`](https://github.com/armbian/configng/tree/main/tools/modules/desktops/branding/gdm)：GDM 登录界面

=== "自动登录"

    自动登录配置存放在：

    - `/etc/gdm3/custom.conf`

<!--- footer STOP from tools/include/markdown/GNME01-footer.md --->


~~~ bash title="GNOME mid"
armbian-config --cmd GNME05
~~~


~~~ bash title="GNOME full"
armbian-config --cmd GNME06
~~~


~~~ bash title="Uninstall GNOME"
armbian-config --cmd GNME02
~~~


~~~ bash title="Enable autologin (GNOME)"
armbian-config --cmd GNME03
~~~


~~~ bash title="Disable autologin (GNOME)"
armbian-config --cmd GNME04
~~~


~~~ bash title="Change GNOME to minimal"
armbian-config --cmd GNME07
~~~


~~~ bash title="Change GNOME to mid"
armbian-config --cmd GNME08
~~~


~~~ bash title="Change GNOME to full"
armbian-config --cmd GNME09
~~~










### KDE Plasma


安装 KDE Plasma（最小档）


<!--- album START from tools/include/images/KDEP01/ --->
<div class="gallery-row" markdown>
![SDDM 登录界面](../../docs/images/KDEP01/00-greeter.webp){ data-gallery="KDEP01" loading=lazy }
![带面板的桌面](../../docs/images/KDEP01/01-desktop.webp){ data-gallery="KDEP01" loading=lazy }
![应用启动器](../../docs/images/KDEP01/02-launcher.webp){ data-gallery="KDEP01" loading=lazy }
![概览](../../docs/images/KDEP01/06-overview.webp){ data-gallery="KDEP01" loading=lazy }
![日历弹窗](../../docs/images/KDEP01/09-calendar.webp){ data-gallery="KDEP01" loading=lazy }
![系统设置](../../docs/images/KDEP01/13-system-settings.webp){ data-gallery="KDEP01" loading=lazy }
![Dolphin 文件管理器](../../docs/images/KDEP01/15-dolphin.webp){ data-gallery="KDEP01" loading=lazy }
![Konsole 中的 armbian-config](../../docs/images/KDEP01/16-armbian-config.webp){ data-gallery="KDEP01" loading=lazy }
</div>
<!--- album STOP from tools/include/images/KDEP01/ --->


<!--- header START from tools/include/markdown/KDEP01-header.md --->
KDE Plasma 是一个特性丰富、定制选项极多的桌面环境。它提供熟悉的任务栏与开始菜单布局，配上现代特效、小组件与强大的系统设置应用。

<!--- header STOP from tools/include/markdown/KDEP01-header.md --->


~~~ bash title="KDE Plasma"
armbian-config --cmd KDEP01
~~~


<!--- footer START from tools/include/markdown/KDEP01-footer.md --->
=== "显示管理器"

    KDE Plasma 默认使用 **SDDM** 作为显示管理器。

=== "会话文件"

    - `/usr/share/xsessions/plasma.desktop`

=== "开发"

    想修改这个桌面，从这里开始。

    桌面文件：

    - [`yaml/kde-plasma.yaml`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/yaml/kde-plasma.yaml)：按档位与发行版划分的软件包
    - [`postinst/kde-plasma.sh`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/postinst/kde-plasma.sh)：安装后的设置

    共享文件：

    - [`yaml/common.yaml`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/yaml/common.yaml)：所有桌面共用的软件包
    - [`module_desktop_branding.sh`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/module_desktop_branding.sh)：安装壁纸、图标与登录界面主题
    - [`branding/wallpapers/`](https://github.com/armbian/configng/tree/main/tools/modules/desktops/branding/wallpapers)：壁纸
    - [`greeters/sddm/`](https://github.com/armbian/configng/tree/main/tools/modules/desktops/greeters/sddm)：SDDM 登录界面主题

=== "自动登录"

    自动登录配置存放在：

    - `/etc/sddm.conf.d/autologin.conf`

<!--- footer STOP from tools/include/markdown/KDEP01-footer.md --->


~~~ bash title="KDE Plasma mid"
armbian-config --cmd KDEP05
~~~


~~~ bash title="KDE Plasma full"
armbian-config --cmd KDEP06
~~~


~~~ bash title="Uninstall KDE Plasma"
armbian-config --cmd KDEP02
~~~


~~~ bash title="Enable autologin (KDE Plasma)"
armbian-config --cmd KDEP03
~~~


~~~ bash title="Disable autologin (KDE Plasma)"
armbian-config --cmd KDEP04
~~~


~~~ bash title="Change KDE Plasma to minimal"
armbian-config --cmd KDEP07
~~~


~~~ bash title="Change KDE Plasma to mid"
armbian-config --cmd KDEP08
~~~


~~~ bash title="Change KDE Plasma to full"
armbian-config --cmd KDEP09
~~~










### Plasma Mobile


安装 Plasma Mobile


<!--- album START from tools/include/images/PLMO01/ --->
<div class="gallery-row" markdown>
![欢迎界面](../../docs/images/PLMO01/00-welcome.webp){ data-gallery="PLMO01" loading=lazy }
![带 dock 的主屏](../../docs/images/PLMO01/01-home.webp){ data-gallery="PLMO01" loading=lazy }
![应用抽屉](../../docs/images/PLMO01/02-app-drawer.webp){ data-gallery="PLMO01" loading=lazy }
![时区城市的天气](../../docs/images/PLMO01/04-weather.webp){ data-gallery="PLMO01" loading=lazy }
![日历](../../docs/images/PLMO01/05-calendar.webp){ data-gallery="PLMO01" loading=lazy }
![电话](../../docs/images/PLMO01/06-phone.webp){ data-gallery="PLMO01" loading=lazy }
![地图](../../docs/images/PLMO01/07-maps.webp){ data-gallery="PLMO01" loading=lazy }
![浏览器](../../docs/images/PLMO01/08-browser.webp){ data-gallery="PLMO01" loading=lazy }
![带 Flathub 的 Discover](../../docs/images/PLMO01/09-discover.webp){ data-gallery="PLMO01" loading=lazy }
![终端](../../docs/images/PLMO01/10-terminal.webp){ data-gallery="PLMO01" loading=lazy }
![锁屏](../../docs/images/PLMO01/11-lock-screen.webp){ data-gallery="PLMO01" loading=lazy }
</div>
<!--- album STOP from tools/include/images/PLMO01/ --->


<!--- header START from tools/include/markdown/PLMO01-header.md --->
Plasma Mobile 是 KDE 面向手机与平板的触控界面。Armbian 安装它时会带上手机应用、主屏幕与 Armbian 品牌化。仅限 Debian forky。

!!! info "触控手势"

    从底部上滑查看所有应用。从顶部下滑打开快捷设置。首次登录时会显示欢迎界面。

<!--- header STOP from tools/include/markdown/PLMO01-header.md --->


~~~ bash title="Plasma Mobile"
armbian-config --cmd PLMO01
~~~


<!--- footer START from tools/include/markdown/PLMO01-footer.md --->
=== "显示管理器"

    Plasma Mobile 默认使用 **SDDM** 作为显示管理器。

=== "会话文件"

    - `/usr/share/wayland-sessions/plasma-mobile.desktop`

=== "配置"

    - `/etc/profile.d/armbian-plasma-mobile.sh`：会话设置（隐藏应用、应用名称、24 小时制）
    - `/usr/share/armbian/plasma-mobile/`：欢迎界面与辅助脚本
    - `~/.config/applications-blacklistrc`：从主屏幕隐藏的应用

=== "自动登录"

    自动登录配置存放在：

    - `/etc/sddm.conf.d/autologin.conf`

<!--- footer STOP from tools/include/markdown/PLMO01-footer.md --->


~~~ bash title="Uninstall Plasma Mobile"
armbian-config --cmd PLMO02
~~~


~~~ bash title="Enable autologin (Plasma Mobile)"
armbian-config --cmd PLMO03
~~~


~~~ bash title="Disable autologin (Plasma Mobile)"
armbian-config --cmd PLMO04
~~~






### Hyprland


安装 Hyprland（最小档）


<!--- album START from tools/include/images/HYPR01/ --->
<div class="gallery-row" markdown>
![SDDM 登录界面](../../docs/images/HYPR01/00-greeter.webp){ data-gallery="HYPR01" loading=lazy }
![带顶栏的桌面](../../docs/images/HYPR01/01-desktop.webp){ data-gallery="HYPR01" loading=lazy }
![Armbian 菜单](../../docs/images/HYPR01/02-armbian-menu.webp){ data-gallery="HYPR01" loading=lazy }
![应用启动器](../../docs/images/HYPR01/03-app-launcher.webp){ data-gallery="HYPR01" loading=lazy }
![主题菜单](../../docs/images/HYPR01/06-theme-menu.webp){ data-gallery="HYPR01" loading=lazy }
![日历弹窗](../../docs/images/HYPR01/09-calendar.webp){ data-gallery="HYPR01" loading=lazy }
![终端中的 armbian-config](../../docs/images/HYPR01/15-armbian-config.webp){ data-gallery="HYPR01" loading=lazy }
![两个平铺的窗口](../../docs/images/HYPR01/16-tiling.webp){ data-gallery="HYPR01" loading=lazy }
</div>
<!--- album STOP from tools/include/images/HYPR01/ --->


<!--- header START from tools/include/markdown/HYPR01-header.md --->
Hyprland 是一个带有流畅动画的动态平铺 Wayland 合成器。Armbian 安装它时会带上 Armbian 风格的 Omarchy 桌面（`armbian-hyprland-shell`）。仅限 Debian forky。

!!! info "键盘快捷键"

    修饰键是 **Super**（Windows 键）。按 **Super+Enter** 打开终端，**Super+Alt+Space** 打开应用，**Super+Space** 打开 Armbian 菜单，**Super+Escape** 打开系统菜单，**Super+K** 查看全部快捷键。

<!--- header STOP from tools/include/markdown/HYPR01-header.md --->


~~~ bash title="Hyprland"
armbian-config --cmd HYPR01
~~~


<!--- footer START from tools/include/markdown/HYPR01-footer.md --->
=== "显示管理器"

    Hyprland 默认使用 **SDDM** 作为显示管理器。

=== "会话文件"

    - `/usr/share/wayland-sessions/omarchy.desktop`

=== "配置"

    - `/usr/share/omarchy/default/hypr/`：Omarchy 默认值，更新时会被替换
    - `~/.config/hypr/`：你的设置

=== "开发"

    想修改这个桌面，从这里开始。

    桌面文件：

    - [`yaml/hyprland.yaml`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/yaml/hyprland.yaml)：按档位与发行版划分的软件包

    共享文件：

    - [`yaml/common.yaml`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/yaml/common.yaml)：所有桌面共用的软件包
    - [`module_desktop_branding.sh`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/module_desktop_branding.sh)：安装壁纸、图标与登录界面主题
    - [`branding/wallpapers/`](https://github.com/armbian/configng/tree/main/tools/modules/desktops/branding/wallpapers)：壁纸
    - [`greeters/sddm/`](https://github.com/armbian/configng/tree/main/tools/modules/desktops/greeters/sddm)：SDDM 登录界面主题

    来自 [armbian/external](https://github.com/armbian/external) 的桌面软件包：

    - [`armbian-hyprland-shell`](https://github.com/armbian/external/blob/main/build/armbian-hyprland-shell.yaml)：桌面 shell
    - [`build/armbian-hyprland-shell/`](https://github.com/armbian/external/tree/main/build/armbian-hyprland-shell)：shell 打包、Armbian 改动与改动规则
    - [`aether`](https://github.com/armbian/external/blob/main/build/aether.yaml)：主题生成器
    - [`hyprland-preview-share-picker`](https://github.com/armbian/external/blob/main/build/hyprland-preview-share-picker.yaml)：屏幕分享选择器
    - [`omarchy-hyprland-titlebars`](https://github.com/armbian/external/blob/main/build/omarchy-hyprland-titlebars.yaml)：窗口标题栏

=== "自动登录"

    自动登录配置存放在：

    - `/etc/sddm.conf.d/autologin.conf`

<!--- footer STOP from tools/include/markdown/HYPR01-footer.md --->


~~~ bash title="Hyprland mid"
armbian-config --cmd HYPR05
~~~


~~~ bash title="Hyprland full"
armbian-config --cmd HYPR06
~~~


~~~ bash title="Uninstall Hyprland"
armbian-config --cmd HYPR02
~~~


~~~ bash title="Enable autologin (Hyprland)"
armbian-config --cmd HYPR03
~~~


~~~ bash title="Disable autologin (Hyprland)"
armbian-config --cmd HYPR04
~~~


~~~ bash title="Change Hyprland to minimal"
armbian-config --cmd HYPR07
~~~


~~~ bash title="Change Hyprland to mid"
armbian-config --cmd HYPR08
~~~


~~~ bash title="Change Hyprland to full"
armbian-config --cmd HYPR09
~~~










### COSMIC


安装 COSMIC（最小档）


<!--- album START from tools/include/images/COSM01/ --->
<div class="gallery-row" markdown>
![COSMIC 登录界面](../../docs/images/COSM01/00-greeter.webp){ data-gallery="COSM01" loading=lazy }
![带面板与 dock 的桌面](../../docs/images/COSM01/01-desktop.webp){ data-gallery="COSM01" loading=lazy }
![应用库](../../docs/images/COSM01/02-app-library.webp){ data-gallery="COSM01" loading=lazy }
![启动器](../../docs/images/COSM01/03-launcher.webp){ data-gallery="COSM01" loading=lazy }
![日历弹窗](../../docs/images/COSM01/04-calendar.webp){ data-gallery="COSM01" loading=lazy }
![带 Armbian 强调色的设置](../../docs/images/COSM01/05-settings.webp){ data-gallery="COSM01" loading=lazy }
![带 Flathub 与 apt 应用的 COSMIC Store](../../docs/images/COSM01/06-store.webp){ data-gallery="COSM01" loading=lazy }
![COSMIC Files](../../docs/images/COSM01/07-files.webp){ data-gallery="COSM01" loading=lazy }
![窗口平铺](../../docs/images/COSM01/08-tiling.webp){ data-gallery="COSM01" loading=lazy }
![COSMIC 终端中的 armbian-config](../../docs/images/COSM01/09-armbian-config.webp){ data-gallery="COSM01" loading=lazy }
</div>
<!--- album STOP from tools/include/images/COSM01/ --->


<!--- header START from tools/include/markdown/COSM01-header.md --->
COSMIC 是来自 System76、用 Rust 编写的现代 Wayland 桌面。它有面板、dock、应用库，以及可选的窗口平铺。Armbian 安装它时会带上 Armbian 强调色与壁纸。仅限 Ubuntu noble 与 resolute。

!!! info "键盘快捷键"

    修饰键是 **Super**（Windows 键）。按 **Super** 打开启动器，**Super+T** 打开终端，**Super+B** 打开浏览器，**Super+A** 打开应用库，**Super+W** 管理工作区，**Super+Y** 开启或关闭窗口平铺。

<!--- header STOP from tools/include/markdown/COSM01-header.md --->


~~~ bash title="COSMIC"
armbian-config --cmd COSM01
~~~


<!--- footer START from tools/include/markdown/COSM01-footer.md --->
=== "显示管理器"

    COSMIC 使用 greetd 上的 **cosmic-greeter** 作为显示管理器。

=== "会话文件"

    - `/usr/share/wayland-sessions/cosmic.desktop`

=== "配置"

    - `/usr/share/cosmic/`：COSMIC 默认值，更新时会被替换
    - `~/.config/cosmic/`：你的设置

=== "应用商店"

    COSMIC Store 从 Flathub 与 apt 仓库安装应用。

=== "开发"

    想修改这个桌面，从这里开始。

    桌面文件：

    - [`yaml/cosmic.yaml`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/yaml/cosmic.yaml)：按档位与发行版划分的软件包
    - [`postinst/cosmic.sh`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/postinst/cosmic.sh)：安装后的设置
    - [`branding/cosmic/`](https://github.com/armbian/configng/tree/main/tools/modules/desktops/branding/cosmic)：默认设置

    共享文件：

    - [`yaml/common.yaml`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/yaml/common.yaml)：所有桌面共用的软件包
    - [`module_desktop_branding.sh`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/module_desktop_branding.sh)：安装壁纸、图标与登录界面主题
    - [`branding/wallpapers/`](https://github.com/armbian/configng/tree/main/tools/modules/desktops/branding/wallpapers)：壁纸

    COSMIC 来自 Pop!_OS 存档。Armbian 在 armbian/external 中做了镜像：[`cosmic-noble`](https://github.com/armbian/external/blob/main/mirror/cosmic-noble.yaml) 与 [`cosmic-resolute`](https://github.com/armbian/external/blob/main/mirror/cosmic-resolute.yaml)。桌面软件包：

    - `cosmic-session`：会话，会拉入下面各部件
    - `cosmic-comp`：合成器
    - `cosmic-panel`：面板与 dock
    - `cosmic-applets`：面板小部件
    - `cosmic-app-library`：应用库
    - `cosmic-launcher`：启动器
    - `cosmic-workspaces`：工作区概览
    - `cosmic-bg`：壁纸服务
    - `cosmic-notifications`：通知
    - `cosmic-osd`：屏幕显示
    - `cosmic-osk`：屏幕键盘
    - `cosmic-idle`：空闲与锁屏
    - `cosmic-settings`：设置应用
    - `cosmic-settings-daemon`：设置守护进程
    - `cosmic-randr`：显示设置
    - `cosmic-files`：文件管理器
    - `cosmic-screenshot`：截图
    - `cosmic-icons`：图标主题
    - `cosmic-greeter`：登录界面
    - `xdg-desktop-portal-cosmic`：桌面门户

=== "自动登录"

    自动登录配置存放在：

    - `/etc/greetd/armbian-autologin.toml`
    - `/etc/systemd/system/cosmic-greeter.service.d/armbian-autologin.conf`

<!--- footer STOP from tools/include/markdown/COSM01-footer.md --->


~~~ bash title="COSMIC mid"
armbian-config --cmd COSM05
~~~


~~~ bash title="COSMIC full"
armbian-config --cmd COSM06
~~~


~~~ bash title="Uninstall COSMIC"
armbian-config --cmd COSM02
~~~


~~~ bash title="Enable autologin (COSMIC)"
armbian-config --cmd COSM03
~~~


~~~ bash title="Disable autologin (COSMIC)"
armbian-config --cmd COSM04
~~~


~~~ bash title="Change COSMIC to minimal"
armbian-config --cmd COSM07
~~~


~~~ bash title="Change COSMIC to mid"
armbian-config --cmd COSM08
~~~


~~~ bash title="Change COSMIC to full"
armbian-config --cmd COSM09
~~~










### XFCE


安装 XFCE（最小档）


<!--- album START from tools/include/images/XFCE01/ --->
<div class="gallery-row" markdown>
![LightDM 登录界面](../../docs/images/XFCE01/00-greeter.webp){ data-gallery="XFCE01" loading=lazy }
![带顶部面板的桌面](../../docs/images/XFCE01/01-desktop.webp){ data-gallery="XFCE01" loading=lazy }
![应用程序菜单](../../docs/images/XFCE01/02-applications-menu.webp){ data-gallery="XFCE01" loading=lazy }
![Application Finder](../../docs/images/XFCE01/05-appfinder.webp){ data-gallery="XFCE01" loading=lazy }
![日历弹窗](../../docs/images/XFCE01/06-calendar.webp){ data-gallery="XFCE01" loading=lazy }
![Settings Manager](../../docs/images/XFCE01/10-settings-manager.webp){ data-gallery="XFCE01" loading=lazy }
![Thunar 文件管理器](../../docs/images/XFCE01/15-thunar.webp){ data-gallery="XFCE01" loading=lazy }
![终端中的 armbian-config](../../docs/images/XFCE01/16-armbian-config.webp){ data-gallery="XFCE01" loading=lazy }
</div>
<!--- album STOP from tools/include/images/XFCE01/ --->


<!--- header START from tools/include/markdown/XFCE01-header.md --->
Xfce 是一个轻量、快速、易用的 Linux 桌面环境，提供经典界面、必备应用与定制化。它优先考虑性能、简单与效率，是资源受限设备的极佳选择。

<!--- header STOP from tools/include/markdown/XFCE01-header.md --->


~~~ bash title="XFCE"
armbian-config --cmd XFCE01
~~~


<!--- footer START from tools/include/markdown/XFCE01-footer.md --->
=== "显示管理器"

    Xfce 默认使用 **LightDM** 作为显示管理器。

=== "会话文件"

    - `/usr/share/xsessions/xfce.desktop`

=== "开发"

    想修改这个桌面，从这里开始。

    桌面文件：

    - [`yaml/xfce.yaml`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/yaml/xfce.yaml)：按档位与发行版划分的软件包
    - [`postinst/xfce.sh`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/postinst/xfce.sh)：安装后的设置

    共享文件：

    - [`yaml/common.yaml`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/yaml/common.yaml)：所有桌面共用的软件包
    - [`module_desktop_branding.sh`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/module_desktop_branding.sh)：安装壁纸、图标与登录界面主题
    - [`branding/wallpapers/`](https://github.com/armbian/configng/tree/main/tools/modules/desktops/branding/wallpapers)：壁纸
    - [`greeters/lightdm/`](https://github.com/armbian/configng/tree/main/tools/modules/desktops/greeters/lightdm)：LightDM 登录界面

=== "自动登录"

    自动登录配置存放在：

    - `/etc/lightdm/lightdm.conf.d/22-armbian-autologin.conf`

<!--- footer STOP from tools/include/markdown/XFCE01-footer.md --->


~~~ bash title="XFCE mid"
armbian-config --cmd XFCE05
~~~


~~~ bash title="XFCE full"
armbian-config --cmd XFCE06
~~~


~~~ bash title="Uninstall XFCE"
armbian-config --cmd XFCE02
~~~


~~~ bash title="Enable autologin (XFCE)"
armbian-config --cmd XFCE03
~~~


~~~ bash title="Disable autologin (XFCE)"
armbian-config --cmd XFCE04
~~~


~~~ bash title="Change XFCE to minimal"
armbian-config --cmd XFCE07
~~~


~~~ bash title="Change XFCE to mid"
armbian-config --cmd XFCE08
~~~


~~~ bash title="Change XFCE to full"
armbian-config --cmd XFCE09
~~~









## 社区


这些桌面由社区成员维护。Armbian 不测试它们。更新后可能会坏掉。

### MATE


安装 MATE（最小档）


<!--- section image START from tools/include/images/MATE01.png --->
![MATE](../../docs/images/MATE01.png)
<!--- section image STOP from tools/include/images/MATE01.png --->


<!--- header START from tools/include/markdown/MATE01-header.md --->
MATE 是 GNOME 2 的延续，提供经典的上面板加下面板布局的传统桌面体验。它轻量、稳定、完全可定制——对于喜欢熟悉桌面、又不想要现代合成特效开销的用户是个好选择。

<!--- header STOP from tools/include/markdown/MATE01-header.md --->


~~~ bash title="MATE"
armbian-config --cmd MATE01
~~~


<!--- footer START from tools/include/markdown/MATE01-footer.md --->
=== "显示管理器"

    MATE 默认使用 **LightDM** 作为显示管理器。

=== "会话文件"

    - `/usr/share/xsessions/mate.desktop`

=== "开发"

    想修改这个桌面，从这里开始。

    桌面文件：

    - [`yaml/mate.yaml`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/yaml/mate.yaml)：按档位与发行版划分的软件包
    - [`postinst/mate.sh`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/postinst/mate.sh)：安装后的设置

    共享文件：

    - [`yaml/common.yaml`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/yaml/common.yaml)：所有桌面共用的软件包
    - [`module_desktop_branding.sh`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/module_desktop_branding.sh)：安装壁纸、图标与登录界面主题
    - [`branding/wallpapers/`](https://github.com/armbian/configng/tree/main/tools/modules/desktops/branding/wallpapers)：壁纸
    - [`greeters/lightdm/`](https://github.com/armbian/configng/tree/main/tools/modules/desktops/greeters/lightdm)：LightDM 登录界面

=== "自动登录"

    自动登录配置存放在：

    - `/etc/lightdm/lightdm.conf.d/22-armbian-autologin.conf`

<!--- footer STOP from tools/include/markdown/MATE01-footer.md --->


~~~ bash title="MATE mid"
armbian-config --cmd MATE05
~~~


~~~ bash title="MATE full"
armbian-config --cmd MATE06
~~~


~~~ bash title="Uninstall MATE"
armbian-config --cmd MATE02
~~~


~~~ bash title="Enable autologin (MATE)"
armbian-config --cmd MATE03
~~~


~~~ bash title="Disable autologin (MATE)"
armbian-config --cmd MATE04
~~~


~~~ bash title="Change MATE to minimal"
armbian-config --cmd MATE07
~~~


~~~ bash title="Change MATE to mid"
armbian-config --cmd MATE08
~~~


~~~ bash title="Change MATE to full"
armbian-config --cmd MATE09
~~~










### i3


安装 i3（最小档）


<!--- section image START from tools/include/images/I3WM01.png --->
![i3](../../docs/images/I3WM01.png)
<!--- section image STOP from tools/include/images/I3WM01.png --->


<!--- header START from tools/include/markdown/I3WM01-header.md --->
i3 是一个为高级用户与开发者设计的平铺窗口管理器。它键盘驱动、高度可配置、极其轻量——非常适合单板计算机，以及从无头模式转为桌面的场景。

!!! info "键盘快捷键"

    i3 主要通过键盘控制。默认修饰键是 **$mod**（Super/Windows 键）。按 **$mod+Enter** 打开终端，**$mod+d** 通过 rofi 启动应用，**$mod+Shift+e** 退出。

<!--- header STOP from tools/include/markdown/I3WM01-header.md --->


~~~ bash title="i3"
armbian-config --cmd I3WM01
~~~


<!--- footer START from tools/include/markdown/I3WM01-footer.md --->
=== "显示管理器"

    i3 默认使用 **LightDM** 作为显示管理器。

=== "会话文件"

    - `/usr/share/xsessions/i3.desktop`

=== "开发"

    想修改这个桌面，从这里开始。

    桌面文件：

    - [`yaml/i3-wm.yaml`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/yaml/i3-wm.yaml)：按档位与发行版划分的软件包
    - [`postinst/i3-wm.sh`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/postinst/i3-wm.sh)：安装后的设置

    共享文件：

    - [`yaml/common.yaml`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/yaml/common.yaml)：所有桌面共用的软件包
    - [`module_desktop_branding.sh`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/module_desktop_branding.sh)：安装壁纸、图标与登录界面主题
    - [`branding/wallpapers/`](https://github.com/armbian/configng/tree/main/tools/modules/desktops/branding/wallpapers)：壁纸
    - [`greeters/lightdm/`](https://github.com/armbian/configng/tree/main/tools/modules/desktops/greeters/lightdm)：LightDM 登录界面

=== "自动登录"

    自动登录配置存放在：

    - `/etc/lightdm/lightdm.conf.d/22-armbian-autologin.conf`

<!--- footer STOP from tools/include/markdown/I3WM01-footer.md --->


~~~ bash title="i3 mid"
armbian-config --cmd I3WM05
~~~


~~~ bash title="i3 full"
armbian-config --cmd I3WM06
~~~


~~~ bash title="Uninstall i3"
armbian-config --cmd I3WM02
~~~


~~~ bash title="Enable autologin (i3)"
armbian-config --cmd I3WM03
~~~


~~~ bash title="Disable autologin (i3)"
armbian-config --cmd I3WM04
~~~


~~~ bash title="Change i3 to minimal"
armbian-config --cmd I3WM07
~~~


~~~ bash title="Change i3 to mid"
armbian-config --cmd I3WM08
~~~


~~~ bash title="Change i3 to full"
armbian-config --cmd I3WM09
~~~










### Budgie


安装 Budgie


~~~ bash title="Budgie"
armbian-config --cmd BDGE01
~~~


~~~ bash title="Uninstall Budgie"
armbian-config --cmd BDGE02
~~~


~~~ bash title="Enable autologin (Budgie)"
armbian-config --cmd BDGE03
~~~


~~~ bash title="Disable autologin (Budgie)"
armbian-config --cmd BDGE04
~~~







### Deepin


安装 Deepin


~~~ bash title="Deepin"
armbian-config --cmd DEEP01
~~~


~~~ bash title="Uninstall Deepin"
armbian-config --cmd DEEP02
~~~


~~~ bash title="Enable autologin (Deepin)"
armbian-config --cmd DEEP03
~~~


~~~ bash title="Disable autologin (Deepin)"
armbian-config --cmd DEEP04
~~~







### Cutefish


安装 Cutefish


<!--- album START from tools/include/images/CUTE01/ --->
<div class="gallery-row" markdown>
![Cutefish 登录界面](../../docs/images/CUTE01/00-greeter.webp){ data-gallery="CUTE01" loading=lazy }
![带菜单栏与 dock 的桌面](../../docs/images/CUTE01/01-desktop.webp){ data-gallery="CUTE01" loading=lazy }
![启动器](../../docs/images/CUTE01/02-launcher.webp){ data-gallery="CUTE01" loading=lazy }
![文件](../../docs/images/CUTE01/03-files.webp){ data-gallery="CUTE01" loading=lazy }
![设置](../../docs/images/CUTE01/04-settings.webp){ data-gallery="CUTE01" loading=lazy }
![Cutefish 终端中的 armbian-config](../../docs/images/CUTE01/05-armbian-config.webp){ data-gallery="CUTE01" loading=lazy }
![系统监视器](../../docs/images/CUTE01/06-system-monitor.webp){ data-gallery="CUTE01" loading=lazy }
</div>
<!--- album STOP from tools/include/images/CUTE01/ --->


<!--- header START from tools/include/markdown/CUTE01-header.md --->
Cutefish 是一个运行在自家 Wayland 合成器上的 Qt 桌面。它顶部有全局菜单栏，配有 dock 与全屏启动器。Cutefish 自带一批应用：Files、Terminal、Settings、Text Editor、Calculator、Calendar、System Monitor 与 Video Player。软件包来自 Cutefish 每夜构建仓库，每晚基于最新代码构建。仅限 Debian trixie，arm64 与 amd64 架构。

!!! warning "每夜构建"

    Cutefish 仓库还没有稳定发布版。一次更新就可能弄坏桌面。

<!--- header STOP from tools/include/markdown/CUTE01-header.md --->


~~~ bash title="Cutefish"
armbian-config --cmd CUTE01
~~~


<!--- footer START from tools/include/markdown/CUTE01-footer.md --->
=== "显示管理器"

    Cutefish 使用 **cutefish-dm** 作为显示管理器。

=== "会话文件"

    - `/usr/share/wayland-sessions/cutefish-wayland.desktop`

=== "仓库"

    - `/etc/apt/sources.list.d/cutefish.list`
    - `/usr/share/keyrings/cutefish.gpg`

=== "开发"

    想修改这个桌面，从这里开始。

    桌面文件：

    - [`yaml/cutefish.yaml`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/yaml/cutefish.yaml)：按档位与发行版划分的软件包
    - [`postinst/cutefish.sh`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/postinst/cutefish.sh)：安装后的设置

    共享文件：

    - [`yaml/common.yaml`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/yaml/common.yaml)：所有桌面共用的软件包
    - [`module_desktop_branding.sh`](https://github.com/armbian/configng/blob/main/tools/modules/desktops/module_desktop_branding.sh)：安装壁纸、图标与登录界面主题
    - [`branding/wallpapers/`](https://github.com/armbian/configng/tree/main/tools/modules/desktops/branding/wallpapers)：壁纸

=== "自动登录"

    自动登录配置存放在：

    - `/etc/cutefish-dm.conf`

<!--- footer STOP from tools/include/markdown/CUTE01-footer.md --->


~~~ bash title="Uninstall Cutefish"
armbian-config --cmd CUTE02
~~~


~~~ bash title="Enable autologin (Cutefish)"
armbian-config --cmd CUTE03
~~~


~~~ bash title="Disable autologin (Cutefish)"
armbian-config --cmd CUTE04
~~~









## 不受支持


没有人在维护这些桌面。它们可能安装失败或无法启动。

### Bianbu


安装 Bianbu（最小档）


~~~ bash title="Bianbu"
armbian-config --cmd BIAN01
~~~


~~~ bash title="Bianbu mid"
armbian-config --cmd BIAN05
~~~


~~~ bash title="Bianbu full"
armbian-config --cmd BIAN06
~~~


~~~ bash title="Uninstall Bianbu"
armbian-config --cmd BIAN02
~~~


~~~ bash title="Enable autologin (Bianbu)"
armbian-config --cmd BIAN03
~~~


~~~ bash title="Disable autologin (Bianbu)"
armbian-config --cmd BIAN04
~~~


~~~ bash title="Change Bianbu to minimal"
armbian-config --cmd BIAN07
~~~


~~~ bash title="Change Bianbu to mid"
armbian-config --cmd BIAN08
~~~


~~~ bash title="Change Bianbu to full"
armbian-config --cmd BIAN09
~~~