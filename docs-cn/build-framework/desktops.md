---
seo_title: "Armbian 桌面：armbian-config 开发者指南"
description: "armbian-config 的 Armbian 桌面子模块参考：YAML 驱动的安装管线、分层的最小/中档/完整桌面、自动登录与软件包覆盖。"
---

> 译自 [docs/build-framework/desktops.md](../../docs/build-framework/desktops.md)｜基线 commit `b37ba3dd`（2026-12-30 随上游 main 重译）｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 桌面

`armbian-config`（[configng](https://github.com/armbian/configng) 仓库）桌面子模块
的技术参考，位于 `tools/modules/desktops/` 之下。本指南面向想要添加新桌面环境、
修改安装/移除管线，或从其他工具集成 YAML 驱动桌面 API 的开发者。

用 `armbian-config` 安装桌面的最终用户说明在 [Armbian Config](../config/index.md)
部分。

## 概览

桌面子模块用单一 YAML 驱动的管线取代了每发行版手写的安装脚本。每个桌面环境
由 `tools/modules/desktops/yaml/` 下的一个 YAML 文件描述。一个 Python 助手程序
解析 YAML，输出 bash 兼容的变量，模块的其余部分对其求值并据此行动。

子模块提供：

- **分层安装**——每个桌面以三种大小之一发布（`minimal`、`mid`、`full`），
  用户安装后可以通过 `upgrade`/`downgrade`/`set-tier` 在层级之间移动。
- **每次安装一份清单**——每次安装都准确记录它添加了哪些软件包，因此移除与
  降级只撤销它们自己做过的事。
- **自定义 APT 仓库**、品牌化、用户组成员身份与 skel 同步。
- `gdm3`、`sddm` 与 `lightdm` 的**自动登录**管理，对底层配置文件做非破坏性
  的就地编辑。
- **按发布版本/按架构的软件包覆盖**，使同一份 YAML 能在 Debian
  bookworm/trixie/forky/sid 与 Ubuntu jammy/noble/resolute 之间、在
  amd64/arm64/armhf/riscv64/loong64 上、在软件包可用性不同的情况下工作。
- **浏览器虚拟令牌**，按发布版本与架构解析（amd64 上是 google-chrome-stable，
  Debian/Ubuntu 的 arm 架构上是 chromium，Debian riscv64 上是 firefox-esr，
  Ubuntu riscv64 上是 epiphany-browser……）。
- **容器/CI 感知**，使同一条代码路径可以在 Docker 内使用，而不会试图启动
  显示管理器。

## 层级模型

每次桌面安装都在三个层级之一运行，按包含顺序：`minimal -> mid -> full`。
每个层级是它自身加上所有更低层级的并集，所以安装 `full` 蕴含 `mid`，
`mid` 蕴含 `minimal`。层级是强制的；没有平铺的"从这个 YAML 安装一切"模式。

| 层级 | 内容 | 大致大小 |
|---|---|---|
| `minimal` | 桌面环境本身 + 显示管理器 + 基础工具。无浏览器、无 office，除终端与文件管理器外没有面向用户的应用。 | ~500 MB |
| `mid` | `minimal` + 浏览器 + 日常用户应用（文本编辑器、计算器、图像/PDF 查看器、媒体播放器、压缩工具、torrent 客户端）。 | ~1 GB |
| `full` | `mid` + office 套件 + 创意工具（LibreOffice、GIMP、Inkscape、Thunderbird、Audacity）。 | ~2.5 GB |

`mid` 与 `full` 的按层级软件包列表住在 `common.yaml` 里，所以每个 DE 都
继承它们。各 DE 的 YAML 只覆盖自己需要的东西（例如 KDE Plasma 在 mid 层级
用 `kate` 换掉 `gnome-text-editor`）。

当前安装的层级记录在 `/etc/armbian/desktop/<de>.tier`。为某个 DE 安装的
完整软件包集合记录在 `/etc/armbian/desktop/<de>.packages`。

## 组件地图

```text
tools/modules/desktops/
├── module_desktops.sh              # main dispatcher: install/remove/auto/manual/upgrade/downgrade/...
├── module_desktop_yamlparse.sh     # bash wrapper around the YAML parser (now takes a tier arg)
├── module_desktop_supported.sh     # arch/release support check
├── module_desktop_repo.sh          # custom APT repo + GPG keyring setup
├── module_desktop_branding.sh      # wallpapers, greeters, skel, postinst hook
├── module_desktop_getuser.sh       # detects first regular user
├── module_update_skel.sh           # propagate /etc/skel into existing $HOME (with chown -R safety net)
├── module_appimage.sh              # AppImage helper (used for armbian-imager via the CLI)
│
├── scripts/
│   └── parse_desktop_yaml.py       # YAML → bash-eval variables (or TSV/JSON listings)
│
├── yaml/
│   ├── common.yaml                 # per-tier defaults installed for every DE; browser map; tier_overrides
│   └── <de_name>.yaml              # per-desktop definition
│
├── postinst/<de_name>.sh           # optional DE-specific post-install hook
├── greeters/{lightdm,sddm}/        # greeter configs and SDDM themes
├── branding/
│   ├── wallpapers/                 # /usr/share/backgrounds/armbian
│   ├── wallpapers-lightdm/         # /usr/share/backgrounds/armbian-lightdm
│   ├── icons/                      # /usr/share/icons/armbian
│   ├── pixmaps/                    # /usr/share/pixmaps/armbian
│   └── browsers/                   # browser & mail policy drop-ins -> /etc/
└── skel/                           # files copied into /etc/skel and propagated to existing $HOME
```

每个 shell 文件都由 configng 的模块加载器加载，它在运行中的 shell 里把它们
暴露为 bash 函数。`desktops_dir` 指向 desktops 目录，用于从任何模块函数解析
路径。

## 数据流

```text
       CLI:  armbian-config --api module_desktops install de=xfce tier=mid
              │
              ▼
   module_desktops install de=xfce tier=mid
              │
              │  1. validates tier= (mandatory; minimal|mid|full only)
              │  2. resolves user via module_desktop_getuser
              │  3. parses xfce.yaml at the requested tier via module_desktop_yamlparse
              │     → DESKTOP_PACKAGES, DESKTOP_TIER, DESKTOP_DM, DESKTOP_PRIMARY_PKG, ...
              │  4. sets up custom repo via module_desktop_repo
              │  5. apt update
              │  6. apt install $DESKTOP_PACKAGES         ← bail on failure (no state changes)
              │  7. apt install $DESKTOP_DM               ← bail on failure
              │  8. (Armbian, runtime only) install armbian-plymouth-theme (skipped when building an image)
              │  9. write /etc/armbian/desktop/<de>.packages and <de>.tier
              │ 10. apt remove --purge $DESKTOP_PACKAGES_UNINSTALL
              │ 11. installs branding via module_desktop_branding
              │ 12. adds user to sudo/audio/video/... groups
              │ 13. propagates /etc/skel via module_update_skel install (with recursive chown)
              │ 14. systemctl start display-manager      ← skipped in containers
              │ 15. systemctl set-default graphical.target ← only AFTER step 14 succeeds
              │ 16. enables auto-login via module_desktops auto
              ▼
         desktop ready, marker files in /etc/armbian/desktop/
```

Python 助手是"给定（桌面、发布版本、架构、层级）组合会安装哪些软件包"的
唯一真实来源。bash 侧从不直接读 YAML。

## YAML 模式

每个桌面由 `tools/modules/desktops/yaml/` 下的单个 YAML 文件定义。文件名
去掉 `.yaml` 后就是规范的桌面名（`de_name`）。

### 顶层字段

| 字段 | 类型 | 必填 | 说明 |
|---|---|---|---|
| `name` | string | informational | 人类可读的名称。 |
| `description` | string | informational | 一行摘要，通过 `DESKTOP_DESC` 暴露。 |
| `display_manager` | string | 是 | greeter 软件包：`gdm3`、`sddm`、`lightdm` 或 `none`。 |
| `status` | string | 是 | 编辑性标签——`supported`、`community`、`unsupported` 之一。通过 `DESKTOP_STATUS` 报告。只影响标记与目录过滤——不阻止安装。`community` 用于能工作但按尽力而为方式维护的 DE；`unsupported` 用于已知损坏或未经审查的 DE。 |
| `tiers` | mapping | 是 | 按层级的软件包列表，以 `minimal`、`mid`、`full` 为键。见[层级块](#层级块)。 |
| `tier_overrides` | mapping | 可选 | 按架构和/或按发布版本+按架构的软件包移除（及添加），用于层级空洞。见 [tier_overrides](#tier-overrides)。 |
| `releases` | mapping | 是 | 按发布版本的覆盖，以发布代号（`bookworm`、`trixie`、`forky`、`sid`、`jammy`、`noble`、`resolute` 等）为键。 |
| `repo` | mapping | 可选 | 自定义 APT 仓库，见下文。 |

### 层级块

| 字段 | 类型 | 说明 |
|---|---|---|
| `packages` | list | 该层级添加的软件包。与 `common.yaml` 的同层级软件包以及遍历中较早层级的软件包合并。 |
| `packages_remove` | list | 在该层级从累计列表中丢弃的软件包。用它移除不适合该 DE 的 `common.yaml` 条目（例如 KDE Plasma 在 mid 层级丢弃 `gnome-text-editor` 并插入 `kate`）。 |
| `packages_uninstall` | list | （仅 minimal 层级）安装后清除的软件包。用于元软件包顺带拉进来、但我们想删掉的正交垃圾（例如 `apport`、`python3-apport`）。**重要**：绝不要把安装所带的任何元软件的硬 `Depends:` 列进来，否则 apt 的 autoremove 会级联，扯掉一大块桌面。 |

第一个通过所有过滤的 DE 特定软件包成为 `DESKTOP_PRIMARY_PKG`，供
`module_desktops status` 做 `dpkg -l` 检查使用。它必须来自该 DE 自己的
`tiers.minimal.packages` 块，而不能来自 `common.yaml`，否则每个 DE 都会
共享同一个主软件包。

### 按发布版本块

release 块与层级遍历是**正交**的：它应用于正在安装的任何层级。用它处理
随发布版本而非用户选择而变化的东西（例如 trixie 的 pulseaudio→pipewire
交换、bookworm 的 `gnome-calculator` 添加）。

| 字段 | 类型 | 说明 |
|---|---|---|
| `architectures` | list | 该发布版本支持的架构。用于计算 `DESKTOP_AVAILABLE`（"该 YAML 是否声明了所请求的 release+arch 组合"的布尔值——与上面的编辑性 `status` 不同）。 |
| `packages` | list | 在层级解析出的集合之上额外添加的软件包。 |
| `packages_remove` | list | 从合并的安装列表中过滤掉的软件包。 |
| `packages_uninstall` | list | 仅在该发布版本上安装后清除的软件包。 |

### tier_overrides {#tier-overrides}

`tier_overrides` 用于**软件包可用性空洞**：某个层级软件包在大多数架构/
发布版本上存在，但在某一个特定组合上缺失。该模式有两层：

```yaml
tier_overrides:
  <tier>:
    architectures:
      <arch>:
        packages_remove: [...]    # apply on this arch in any release
    releases:
      <release>:
        architectures:
          <arch>:
            packages_remove: [...]    # apply only on this release+arch combo
```

按架构层用于永久性的全架构空洞（例如 `blender` 在 armhf 上始终缺失）。
按发布版本+按架构层用于暂时性空洞（例如 `loupe` 在 bookworm 上缺失，因为
GNOME 43 还没有它）。解析器在遍历的每个层级步骤都会走一遍 tier_overrides，
所以在 mid 层级声明的空洞对 `mid` 与 `full` 安装都生效。

`tier_overrides` 可以住在 `common.yaml`（适用于每个 DE）或某个 DE 的 YAML
（只适用于该 DE）里。解析器先合并 common，再合并按 DE 的。

### 自定义仓库块

| 字段 | 类型 | 说明 |
|---|---|---|
| `url` | string | `deb [signed-by=...] <url> <suite> <components>` 的基 URL。 |
| `key_url` | string | GPG 密钥（ASCII-armored）的 URL。 |
| `keyring` | string | 去 armor 后 keyring 文件的路径，例如 `/usr/share/keyrings/neon.gpg`。 |
| `suite` | string 或字符串列表（可选） | URL 之后跟随的 suite 路径。列表形式为每个条目发一行 `deb [...]`——全部共享 url/keyring/components——用于归档跨多个并行 suite（base、-security、-updates、-porting、-customization 等）的供应商。默认为发布代号。经正则校验为 `^[A-Za-z0-9._/-]+$`。按发布版本覆盖：`releases.<release>.repo_suite`。 |
| `components` | list（可选） | suite 之后跟随的 components。默认为 `[main]`。每个条目经正则校验为 `^[A-Za-z0-9._-]+$`；无效条目会被丢弃并告警。按发布版本覆盖：`releases.<release>.repo_components`。 |
| `preferences` | list（可选） | 写入 `/etc/apt/preferences.d/<de_name>` 的 APT pin 偏好。每个条目设置一个 `priority`（正整数），加上 **`origin` + `suite`** 或 **`origin_host`** 之一，还可加可选的 `packages` 列表来收窄 pin（默认 `Package: *`）。卸载时移除。 |

`suite` 和 `components` 的存在，是为了布局不符合默认 `<codename> main`
惯例的供应商归档。例如 SpacemiT 的 K1 RISC-V 归档按 Ubuntu 发布版本钉住
一个冻结快照（`noble/snapshots/v2.2`、`resolute/snapshots/v3.0`），并镜像
Ubuntu 的全部四个组件，所以 `bianbu.yaml` 在 `repo:` 层级设置
`components: [main, universe, restricted, multiverse]`，并在每个发布版本块
中覆盖 `repo_suite`。

`preferences` 很少需要——仅当供应商归档的优先级必须压过发行版时。每个
列表条目变成一个小节（stanza），为两种形式之一。`origin` + `suite` 形式：

```text
Package: *
Pin: release o=<origin>, n=<suite>
Pin-Priority: <priority>
```

或 `origin_host` 形式（按归档主机钉住，`bianbu.yaml` 即如此使用）：

```text
Package: *
Pin: origin <host>
Pin-Priority: <priority>
```

可选的 `packages` 列表会替换 `Package: *` 行，把小节收窄到特定软件包。

高于 1000 的优先级允许 apt 把软件包从发行版降级到被钉住归档的版本；
低于 1000 只允许升级。缺少任何必填字段的条目会被跳过，并由
`parse_desktop_yaml.py` 给出告警。

### 示例

```yaml title="yaml/xfce.yaml"
name: xfce
description: "XFCE - lightweight and fast desktop"
display_manager: lightdm
status: supported

tiers:
  minimal:
    packages:
      - xfce4
      - xfce4-goodies
      - lightdm
      - slick-greeter
      # ...
    packages_uninstall:
      - apport
      - python3-apport
      - python3-problem-report
      - libsnapd-glib-2-1

releases:
  trixie:
    architectures: [arm64, amd64, armhf, riscv64]
    packages:
      - pipewire-audio
      - pipewire-pulse
      - wireplumber
    packages_remove:
      - pulseaudio
      - pulseaudio-module-bluetooth
```

```yaml title="yaml/kde-plasma.yaml — per-DE tier overrides"
name: kde-plasma
description: "KDE Plasma - feature-rich customizable desktop"
display_manager: sddm
status: supported

tiers:
  minimal:
    packages:
      - kde-plasma-desktop
      - sddm
      - konsole
      - dolphin
      - ark
      - gwenview
      - okular
      # ...
  mid:
    # KDE already ships ark / gwenview / okular at minimal — drop the
    # GTK equivalents that common.yaml's mid tier adds.
    packages_remove:
      - gnome-text-editor
      - file-roller
      - loupe
    packages:
      - kate
  full:
    # libreoffice-gtk3 vs default LibreOffice integration: KDE picks
    # up the breeze style automatically when LibreOffice is installed
    # alongside Plasma, so just drop the GTK frontend.
    packages_remove:
      - libreoffice-gtk3
```

```yaml title="yaml/kde-neon.yaml — with custom repo"
name: kde-neon
description: "KDE Neon - latest Plasma from KDE repos (Ubuntu only)"
display_manager: sddm
status: supported
repo:
  url: "http://archive.neon.kde.org/testing"
  key_url: "https://archive.neon.kde.org/public.key"
  keyring: "/usr/share/keyrings/neon.gpg"

tiers:
  minimal:
    packages:
      - neon-desktop
      - sddm
      # ...

releases:
  noble:
    architectures: [arm64, amd64]
```

### common.yaml

`common.yaml` 承载适用于每个桌面的按层级默认值、浏览器替换表，以及任何
跨 DE 的 `tier_overrides`。各 DE 的 YAML 只有在想在 common 之上添加软件包
或覆盖 common 层级条目时，才声明 `tiers` 块。

```yaml title="yaml/common.yaml"
name: common
description: "Packages installed for every desktop, in tiers"

tiers:
  minimal:
    packages:
      - adwaita-icon-theme
      - cups
      - dconf-cli
      - profile-sync-daemon
      - terminator
      - upower
  mid:
    packages:
      - browser              # virtual — resolved per-arch from `browser:` below
      - gnome-text-editor
      - gnome-calculator
      - loupe
      - vlc
      - file-roller
      - transmission-gtk
  full:
    packages:
      - libreoffice
      - libreoffice-gtk3
      - gimp
      - inkscape
      - thunderbird
      - audacity

browser:
  bookworm:
    amd64:   google-chrome-stable
    arm64:   chromium
    armhf:   chromium
    # bookworm has no riscv64 port — no entry needed
  trixie:
    amd64:   google-chrome-stable
    arm64:   chromium
    armhf:   chromium
    riscv64: firefox-esr            # 'firefox' does not exist in Debian
  noble:
    amd64:   google-chrome-stable
    arm64:   chromium               # apt.armbian.com real .deb (Ubuntu's is snap-shim)
    armhf:   chromium
    riscv64: epiphany-browser       # firefox/chromium not built for Ubuntu riscv64
  resolute:
    amd64:   google-chrome-stable
    arm64:   chromium
    armhf:   chromium
    riscv64: epiphany-browser
  forky:
    amd64:   google-chrome-stable
    arm64:   chromium
    armhf:   chromium
    riscv64: firefox-esr
  sid:
    amd64:   google-chrome-stable
    arm64:   chromium
    armhf:   chromium
    riscv64: firefox-esr
    loong64: firefox-esr            # chromium not yet built for loong64

tier_overrides:
  mid:
    # armbian-imager ships only amd64/arm64 upstream — strip it on
    # every other arch, across every release.
    architectures:
      armhf:    { packages_remove: [armbian-imager] }
      riscv64:  { packages_remove: [armbian-imager] }
      loong64:  { packages_remove: [armbian-imager] }
    releases:
      bookworm:
        architectures:
          amd64:  { packages_remove: [loupe] }   # GNOME 43 era — no loupe
          arm64:  { packages_remove: [loupe] }
          armhf:  { packages_remove: [loupe] }
      jammy:
        architectures:
          amd64:    { packages_remove: [loupe] } # GNOME 42 — no loupe
          arm64:    { packages_remove: [loupe] }
          armhf:    { packages_remove: [loupe] }
          riscv64:  { packages_remove: [loupe] }
  full:
    # The 'code' (VSCode) .deb on apt.armbian.com links against the
    # pre-t64 library names, which don't exist on post-t64 releases
    # (trixie+, noble+). amd64/arm64 were rebuilt; armhf wasn't. No
    # riscv64 upstream build exists at all. Strip arch-wide on both
    # until/unless the armhf .deb is refreshed.
    architectures:
      armhf:    { packages_remove: [code] }
      riscv64:  { packages_remove: [code] }
    releases:
      bookworm:
        architectures:
          armhf:  { packages_remove: [thunderbird] }
      trixie:
        architectures:
          armhf:  { packages_remove: [thunderbird] }
      noble:
        # thunderbird on Ubuntu noble armhf/riscv64 is absent (no
        # upstream Ubuntu deb there), so strip on those two arches
        # only. amd64/arm64 get the real .deb from apt.armbian.com.
        architectures:
          armhf:    { packages_remove: [thunderbird] }
          riscv64:  { packages_remove: [thunderbird] }
      resolute:
        architectures:
          armhf:    { packages_remove: [thunderbird] }
          riscv64:  { packages_remove: [thunderbird] }
```

### 浏览器虚拟令牌

任何层级块内的字面字符串 `browser` 在解析时会从 `browser:` 映射解析为一个
真实软件包名。查找顺序：

1. `browser.<release>.<arch>`——最具体
2. `browser.<arch>`——没有按发布版本条目时的按架构回退
3. 完全丢弃该令牌（静默——安装继续但没有浏览器，而不是在一个字面 `browser`
   apt 名上失败）

需要按发布版本层，因为同一架构在不同发布版本上可能解析不同：

- Debian 有 `firefox-esr`，但**没有** `firefox` 软件包。
- Ubuntu 的 `chromium` / `firefox` deb 是需要 `snapd` 的 snap-shim 包装器。
  Armbian 不带 snapd，所以这些 shim 在运行时会坏掉——改用 apt.armbian.com
  托管的真实 `chromium` / `firefox` / `google-chrome-stable` deb。
- amd64 总是得到 `google-chrome-stable`（Google 不发布 arm/riscv 构建，
  所以此项仅限 amd64）。
- Debian 和 Ubuntu 都没有为 riscv64 构建 `chromium`。
- Ubuntu 不为 riscv64 发布 `firefox` 或 `firefox-esr`（Mozilla 没有 riscv64
  二进制，且 `firefox-esr` 是 Debian 独有的软件包名）。在那里回退到
  `epiphany-browser`（GNOME Web）——原生 GTK、小巧，且每个 Ubuntu 架构
  都可用。
- Debian riscv64 得到 `firefox-esr`，因为 Debian 归档确实为 riscv64 发布它。
- 清单中 `loong64` 只为 `sid` 声明；`chromium` 在那里也还没有构建，所以
  用 `firefox-esr`。

## Python 助手：parse_desktop_yaml.py

单一用途的 CLI，供 bash 模块通过 `python3` 调用。所有 YAML 解析与校验都在
这里发生，bash 侧因此不含 YAML 逻辑。

### 用法

```bash
# Parse one desktop at a tier and emit DESKTOP_* shell variables.
# --tier is mandatory.
parse_desktop_yaml.py <yaml_dir> <de_name> <release> <arch> --tier <minimal|mid|full>

# List all desktops as TSV (name<TAB>status<TAB>available<TAB>archs)
# The third column is "yes"/"no" for the computed DESKTOP_AVAILABLE.
parse_desktop_yaml.py <yaml_dir> --list <release> <arch> \
    [--filter <available|unavailable|all>]   \
    [--status <supported,community,unsupported>]

# Same as --list but JSON-formatted.
parse_desktop_yaml.py <yaml_dir> --list-json <release> <arch> \
    [--filter <available|unavailable|all>]   \
    [--status <supported,community,unsupported>]

# Print "<name>\t<primary_pkg>" for every desktop, used by `installed`
parse_desktop_yaml.py <yaml_dir> --primaries <release> <arch>
```

`--list` / `--list-json` 上的两个过滤标志在两个正交的轴上选择，两者默认都
宽松（与过滤功能出现前的调用方向后兼容）：

- `--filter` 在**计算得出的** `DESKTOP_AVAILABLE` 轴上选择（该 YAML 是否
  声明了这个 release+arch 组合？）。取值：`available`（默认——隐藏没有该
  组合条目的 DE）、`unavailable`（只要未声明的 DE），或 `all`（此轴不过滤）。
- `--status` 在**编辑性的** `DESKTOP_STATUS` 轴上选择。接受一个逗号分隔的、
  要保留的状态值*保留列表*。省略该标志则保留所有状态。例如：
  `--status supported,community` 会从输出中丢弃 `unsupported` 的 DE。

### 输出的变量（按桌面模式）

所有值都经 `shell_escape()`（转义 `\`、`"`、`$` 和 `` ` ``）做双引号包裹与
shell 转义，因此 bash 调用方可以安全地 `eval` 输出。

| 变量 | 来源 | 备注 |
|---|---|---|
| `DESKTOP_PACKAGES` | 完整层级遍历：common 的 minimal/mid/full + DE 的 minimal/mid/full + release 的 `packages` − 各层的 `packages_remove` 与 `tier_overrides` 移除。`browser` 虚拟令牌在此解析。 | 空格分隔，可直接喂给 `apt install`。 |
| `DESKTOP_PACKAGES_UNINSTALL` | common + DE + release 的 minimal 层级 `packages_uninstall` | 空格分隔。 |
| `DESKTOP_PRIMARY_PKG` | 通过所有过滤的第一个 DE 特定软件包（不来自 common） | 供 `module_desktops status` 做 `dpkg -l` 检查。 |
| `DESKTOP_DM` | `display_manager`，默认 `lightdm` | |
| `DESKTOP_STATUS` | YAML 中的编辑性 `status`，默认 `unsupported`。为 `supported` / `community` / `unsupported` 之一。 | 与 `DESKTOP_AVAILABLE` 正交——社区 DE 可能在某个组合上可用（其 YAML 声明了该 release+arch），也可能不可用。 |
| `DESKTOP_AVAILABLE` | 若 `arch` 在该 release 的 `architectures` 中且 `release` 是 `releases` 中的键则为 `yes`，否则 `no` | 计算轴——该 YAML 是否声明了这个 release+arch 组合。2026-04 之前名为 `DESKTOP_SUPPORTED`（改名是为了与编辑性 `status` 字段区分）。 |
| `DESKTOP_DESC` | `description`，默认 `de_name` | |
| `DESKTOP_TIER` | 所请求的层级名 | 从 `--tier` 参数原样设置。 |
| `DESKTOP_REPO_URL` | `repo.url` | 仅在存在 `repo:` 时输出。 |
| `DESKTOP_REPO_KEY_URL` | `repo.key_url` | 仅在存在 `repo:` 时输出。 |
| `DESKTOP_REPO_KEYRING` | `repo.keyring` | 仅在存在 `repo:` 时输出。 |
| `DESKTOP_REPO_SUITES_COUNT`、`DESKTOP_REPO_SUITE_<n>` | 每个 `repo.suite` 一个条目（默认为发布代号） | 仅在存在 `repo:` 时输出。 |
| `DESKTOP_REPO_COMPONENTS` | `repo.components`，默认 `main` | 仅在存在 `repo:` 时输出。 |
| `DESKTOP_REPO_PREFS_COUNT`、`DESKTOP_REPO_PREFS_<n>_{ORIGIN,SUITE,ORIGIN_HOST,PACKAGES,PRIORITY}` | 每个 `repo.preferences` pin 一个条目（无则为 0） | 仅在存在 `repo:` 时输出。 |

### 解析算法

对给定的 `(de_name, release, arch, tier)`：

1. 从空的 `packages` 与 `removes` 列表开始。
2. **遍历层级**：从 `minimal` 走到目标层级。每一步：
    - 合并 `common.tiers.<tier>.packages`，再合并 `de.tiers.<tier>.packages`，
      应用各层的 `packages_remove` 进行过滤。
    - 对该 (release, arch) 应用 `common.tier_overrides.<tier>`。
    - 对该 (release, arch) 应用 `de.tier_overrides.<tier>`。
3. **解析 `browser` 令牌**：通过 `common.browser.<release>.<arch>` 解析为
   真实软件包（回退到 `common.browser.<arch>`，或丢弃该令牌）。
4. **应用 release 块**：先按 `release.<release>.packages_remove` 过滤，
   再添加 `release.<release>.packages`。
5. **计算 `packages_uninstall`**：取 common、DE 和 release 块的 minimal
   层级 `packages_uninstall` 的并集。
6. **计算 `DESKTOP_PRIMARY_PKG`**：取在 release 与按架构移除之后仍存活的
   第一个 DE 特定层级遍历软件包。
7. 输出所有 `DESKTOP_*` 变量。

### 错误处理与校验

解析器对顶层结构严格，对畸形的子节点宽容：

- **`--tier` 参数必填。** 不带它调用会打印用法并以 1 退出。无效的层级值
  （`ultra` 等）会带着清晰的消息报错退出。
- **路径遍历防护**——`de_name` 通过 `os.path.realpath`/`commonpath` 针对
  `yaml_dir` 解析。目录之外的任何东西（`../...`、绝对路径、符号链接逃逸）
  都会被拒绝，报 `Error: invalid desktop name '<name>'` 并以 1 退出。
- **宽容的规范化**——`tiers`、`releases`、`architectures`、`tier_overrides`、
  `repo` 以及每个列表字段都经过 `_as_dict` / `_as_list` 助手。类型错误的
  节点被强制转为安全的空默认值（`{}` 或 `[]`），而不是抛出 `AttributeError`，
  也不会做像 `arch in "arm64"` 这样令人意外的子串匹配。

### 列表与 JSON 列表模式

遍历每个 `*.yaml`（`common.yaml` 除外），解析各自的 release 块，每个 DE
输出一行。默认只打印对所请求 `(release, arch)` 有 `DESKTOP_AVAILABLE=yes`
的条目——传 `--filter unavailable` 或 `--filter all` 可覆盖。传
`--status <csv>` 可再按编辑性 `status` 字段收窄。`module_desktops install`
出错时用它显示可用桌面，`module_desktops supported` 用它暴露机器可读的
目录。这些模式不需要 `--tier`。

每个 JSON 条目的形状如下（两个正交的状态轴）：

```json
{
  "name": "budgie",
  "description": "Budgie - elegant desktop from Solus project",
  "display_manager": "lightdm",
  "status": "community",
  "available": true,
  "architectures": ["arm64", "amd64"]
}
```

## Bash 模块 API

所有函数都由 configng 的模块加载器加载。它们共享全局状态（`DESKTOP_*`
变量、`desktops_dir`、`DISTROID`）——调用点必须遵循文档记录的顺序。

### module_desktops

```text
module_desktops <command> [de=<name>] [tier=<tier>] [arch=<arch>] [release=<release>] [mode=<mode>]
```

顶层调度器。`de=`、`tier=`、`arch=`、`release=`、`mode=` 参数从 `$@` 按
位置解析。

| 命令 | 行为 | 必需参数 |
|---|---|---|
| `install`   | 完整安装管线（见[生命周期](#lifecycle-install)）。`pkg_install` 失败时干净退出，不改变系统状态。带 `mode=build`：跳过用户检测、用户组成员身份、skel 传播以及 DM 启动/自动登录——面向镜像构建时点（不存在真实用户）。 | `de=`、`tier=`（可选：`mode=build`） |
| `remove`    | 禁用自动登录、停止显示管理器、清除 `<de>.packages` 中记录的每个软件包、运行 `pkg_clean`、把 `default.target` 切回 `multi-user`，并 isolate 到 multi-user.target，使运行中的会话也降到控制台。 | `de=` |
| `upgrade`   | 把已安装的桌面移到更高层级。若目标相同或更低则拒绝（用 `downgrade`）。 | `de=`、`tier=` |
| `downgrade` | 把已安装的桌面移到更低层级。可移除集合会与安装清单求交集，绝不碰用户在桌面安装路径之外安装的软件包。 | `de=`、`tier=` |
| `set-tier`  | 方向无关的层级变更——从当前标记自动检测是升级还是降级。参数形状与 `upgrade`/`downgrade` 相同。未安装或已在目标层级时带着友好消息拒绝。供对话框菜单的 "Change to <tier>" 条目使用。 | `de=`、`tier=` |
| `tier`      | 在 stdout 打印已安装的层级名（`minimal`/`mid`/`full`），或 `not installed`。已安装返回 0，未安装返回 1。想在 CLI 中拿到实际层级值时用它。 | `de=` |
| `at-tier`   | 静默门：如果该 DE 已安装、且其当前层级标记与给定目标匹配，则退出 0。供对话框菜单条件门使用。 | `de=`、`tier=` |
| `status`    | 静默退出码查询。若 `DESKTOP_PRIMARY_PKG` 已通过 `dpkg -l` 安装则返回 0，否则返回 1。**两条路径都不打印任何内容**，因此可安全地用于每次渲染会触发几十次的菜单条件门。 | `de=` |
| `disable`   | `systemctl stop && disable display-manager`。 | — |
| `enable`    | `systemctl enable && start display-manager`。 | — |
| `auto`      | 为 `DESKTOP_DM`（gdm3/sddm/lightdm）配置自动登录。就地编辑 gdm 配置——绝不覆盖文件——从而保留用户的定制。 | `de=` |
| `manual`    | 回退自动登录。幂等。 | `de=` |
| `login`     | 若当前已配置自动登录则返回 0。带锚定的正则；安全地忽略 noble 自带 `custom.conf` 中被注释的示例行。 | `de=` |
| `supported` | 带 `de=`：基于该 DE 在 `arch=`/`release=` 上的 `DESKTOP_AVAILABLE` 打印 `true`/`false`。不带 `de=`：打印 JSON 目录。两个可选过滤旋钮：`filter=available\|unavailable\|all`（计算可用性轴，默认 `available`）和 `status=<csv>`（编辑性状态保留列表——例如 `status=supported,community` 隐藏编辑性上 `unsupported` 的 DE）。 | 可选 `de=`、`arch=`、`release=`、`filter=`、`status=` |
| `installed` | 若安装了任何桌面则返回 0（使用缓存的 `--primaries` 查找）。 | — |
| `help`      | 显示帮助并退出。 | — |

#### 清单文件

每个已安装的桌面两个文件，都在 `/etc/armbian/desktop/` 下：

| 文件 | 格式 | 用途 |
|---|---|---|
| `<de>.packages` | 换行分隔的软件包名 | `module_desktops install` 新安装的软件包的确切集合（通过 `pkg_install` 的 `ACTUALLY_INSTALLED` 数组从 `apt-get -s install` 演练中捕获）。`remove` 路径把它传给 `pkg_remove`；`downgrade` 路径用它约束可移除范围。 |
| `<de>.tier` | 一行：`minimal`、`mid` 或 `full` | 当前已安装层级的真实来源。由 `status`、`tier`、`at-tier`、`upgrade`、`downgrade`、`set-tier` 读取。由 `install` 和层级变更命令写入。 |

#### 写入的自动登录文件

| 显示管理器 | 文件 |
|---|---|
| `gdm3`    | Ubuntu 上是 `/etc/gdm3/custom.conf`，Debian 上是 `/etc/gdm3/daemon.conf`。按 `/etc/os-release` 的 `ID=` 分支（不按发布代号——`bookworm` 和 `trixie` 都用 `daemon.conf`）。文件通过 sed 就地编辑，绝不覆盖——任何用户定制（`WaylandEnable=false` 等）都得以保留。 |
| `sddm`    | `/etc/sddm.conf.d/autologin.conf`（drop-in，非破坏性） |
| `lightdm` | `/etc/lightdm/lightdm.conf.d/22-armbian-autologin.conf`（drop-in，非破坏性） |

### module_desktop_yamlparse

```text
module_desktop_yamlparse <de_name> [arch] [release] [tier]
```

包装 `parse_desktop_yaml.py`。重置所有 `DESKTOP_*` 全局变量，运行助手程序，
并 `eval` 其 stdout。解析失败返回 1（同时透出解析器的 stderr）。

默认值：
- `arch` → `dpkg --print-architecture`
- `release` → `$DISTROID`
- `tier` → `minimal`——透传给解析器的 `--tier` 参数，因此只需要
  `DESKTOP_DM` / `DESKTOP_PRIMARY_PKG` 的调用方（状态检查、自动登录路径）
  无需知道实际安装的层级。

```bash
module_desktop_yamlparse xfce
echo "$DESKTOP_PRIMARY_PKG"   # → xfce4

module_desktop_yamlparse xfce arm64 trixie full
echo "$DESKTOP_TIER"          # → full
echo "$DESKTOP_PACKAGES"      # → minimal + mid + full set, with browser resolved
```

### module_desktop_yamlparse_list

```text
module_desktop_yamlparse_list [arch] [release]
```

用 `--list` 调用解析器，把 TSV 打印到 stdout。用于组装 `install` 在不带
`de=` 调用时显示的 "Available: ..." 提示。

### module_desktop_supported

```text
module_desktop_supported <de_name> [arch] [release]
```

`module_desktop_yamlparse` 的便利包装，基于 `DESKTOP_AVAILABLE`（计算可用性轴）
返回 0/1。抑制解析器的 stderr——为谓词与 CI 门设计。注意：此函数不考虑
编辑性的 `DESKTOP_STATUS` 轴——`status: unsupported` 的 DE 如果其 YAML
声明了所请求的 release+arch，在这里仍可能返回 0。如需排除 unsupported 的
DE，请另行按 `DESKTOP_STATUS` 过滤。

### module_desktop_repo

```text
module_desktop_repo <de_name>
```

设置自定义 APT 源。必须在 `module_desktop_yamlparse` **之后**调用，因为它
消费 `DESKTOP_REPO_URL`、`DESKTOP_REPO_KEY_URL`、`DESKTOP_REPO_KEYRING`。

行为：

1. 按 `^[a-zA-Z0-9._-]+$` 校验 `de_name`（纵深防御——YAML 解析器已经拦截
   遍历）。
2. `curl --retry 3 --connect-timeout 10 --max-time 30 ... | gpg --dearmor`
   写入 keyring。设置了 pipefail，因此 curl 失败会被透出。
3. 继续前验证 keyring 非空（抓住 HTML 错误页被去 armor 成零字节文件的
   情况）。
4. 写入 `/etc/apt/sources.list.d/<de_name>.list`——每个 suite 一行
   `deb [signed-by=<keyring>] <url> <suite> <components>`（共
   `DESKTOP_REPO_SUITES_COUNT` 行），使用 `DESKTOP_REPO_COMPONENTS`
   （默认 `main`），未设置时回退到 `$DISTROID main`。
5. 当 YAML 声明了 `preferences` 时，把匹配的 APT pin 写入
   `/etc/apt/preferences.d/<de_name>`（没有时移除该文件）。

如果 YAML 没有 `repo:` 块，则为空操作。

### module_desktop_branding

```text
module_desktop_branding <de_name>
```

拷贝品牌素材并运行可选的 postinst 钩子。幂等——每一步都用 `[[ -d ... ]]`
防护。

| 来源（位于 `tools/modules/desktops/` 下） | 目的地 |
|---|---|
| `greeters/lightdm/` | `/etc/armbian/lightdm/` 并镜像到 `/etc/lightdm/` |
| `skel/` | `/etc/skel/` |
| `branding/wallpapers/*.jpg` | `/usr/share/backgrounds/armbian/` |
| `branding/wallpapers-lightdm/*.jpg` | `/usr/share/backgrounds/armbian-lightdm/` |
| `branding/icons/*` | `/usr/share/icons/armbian/` |
| `branding/pixmaps/*` | `/usr/share/pixmaps/armbian/` |
| `branding/browsers/etc/` | `/etc/`（chromium/chrome/firefox/thunderbird 策略 drop-in + `chromium.d` VPU 标志） |
| `greeters/sddm/themes/*` | `/usr/share/sddm/themes/`（仅当 `DESKTOP_DM=sddm`） |
| `postinst/<de_name>.sh` | 通过 `bash` 执行（容器/CI 内跳过） |

GNOME 设置 → 关于 / KDE 信息中心等处的发行商 logo **不是**从这里安装的
——该文件随 `armbian-base-files` 发布，以便与 `/etc/os-release` 中的
`LOGO=` 行保持同步。

### module_desktop_getuser

```text
module_desktop_getuser
```

返回第一个非 root、非系统、带真实登录 shell 的用户。若设置了 `$SUDO_USER`
且不是 root 则优先用它，否则扫描 `/etc/passwd` 找第一个满足
`1000 ≤ uid < 65534` 且 shell 不匹配 `nologin|false` 的条目。找不到则以 1
退出。

### module_update_skel

```text
module_update_skel install
```

遍历 `getent passwd`，对每个普通用户（`1000 ≤ uid < 65534`、主目录存在、
非 root）：

1. 用 `find -mindepth 1` 遍历 `/etc/skel`。对每个条目：
    - 目录：目的地缺失时创建。
    - 文件：目的地不存在时拷贝；绝不覆盖。
2. 以 `chown -R "$uid:$gid" "$home/"` 作为安全网运行。

递归 `chown` 至关重要：其他软件包的 postinst 脚本（caja、nemo、
gnome-keyring 等）常在首次安装时把 root 所有的文件泄漏进用户的 `~/.config`
目录。没有递归 chown，这些工具在首次登录时会因为无法写入自己的配置目录
而拒绝启动。

### module_appimage

```text
module_appimage <install|remove|status> app=<name>
```

独立的 AppImage 助手。内部的 `APPIMAGE_REPO` 注册表把逻辑应用名（例如
`armbian-imager`）映射到 GitHub `owner/repo` slug，并从最新 release 下载
带相应架构后缀的 AppImage。`module_appimage install` 还会安装 `libfuse2`、
`fuse3` 以及 `libgles2`/`libegl1`/`libgl1`/`libgl1-mesa-dri` 运行时，使
AppImage 能够启动。

默认不从桌面安装路径调用。明确想要 `armbian-imager` AppImage 的用户可通过
`armbian-config --api module_appimage install app=armbian-imager` 获得。

## 生命周期：安装 {#lifecycle-install}

`module_desktops install` 中的安装管线刻意做成线性且对幂等友好。
**每个触碰系统状态的步骤都以前一步的成功为门控。**

标有 `[R]` 的步骤是**仅运行时**的——传入 `mode=build` 时跳过（镜像构建
时点，不存在真实用户）。标有 `[B]` 的步骤在**两种**模式下都运行。

```{ .text linenums="0" }
 1. [B] Validate args              de= and tier= both required; tier must be minimal|mid|full
 2. [R] Resolve target user        module_desktop_getuser (skipped in mode=build)
 3. [B] Parse YAML at target tier  module_desktop_yamlparse $de $arch $release $tier
 4. [B] Validate package list      exit if DESKTOP_PACKAGES / DESKTOP_PRIMARY_PKG empty
 5. [B] Warn on unavailable        DESKTOP_AVAILABLE != yes → stderr warning, continue
 6. [B] Suppress interactive       debconf-set-selections + DEBIAN_FRONTEND=noninteractive
 7. [B] Configure custom repo      module_desktop_repo $de  (no-op if no repo: block)
 8. [B] Write apt pin              _module_desktops_write_apt_pin  (force apt.armbian.com .debs)
 9. [B] apt update                 pkg_update
10. [B] Reset ACTUALLY_INSTALLED   array used by pkg_install to record new packages
11. [B] apt install desktop pkgs   pkg_install $DESKTOP_PACKAGES        ← bail on failure
12. [B] apt install + register DM  pkg_install $DESKTOP_DM              ← bail on failure
                                   /etc/X11/default-display-manager
13. [R] (Armbian) install plymouth if /etc/apt/sources.list.d/armbian.{list,sources} present   (runtime only; skipped when mode=build)
14. [B] Save install manifest      /etc/armbian/desktop/<de>.packages and <de>.tier
15. [B] Purge unwanted packages    apt-get remove --purge $DESKTOP_PACKAGES_UNINSTALL
16. [B] Install branding           module_desktop_branding $de (browser policies, VPU flags, etc.)
17. [R] Add user to groups         sudo netdev audio video dialout plugdev input bluetooth systemd-journal ssh
18. [R] Profile sync daemon (psd)  touch ~/.activate_psd, sudoers entry
19. [R] Sync skel to existing users module_update_skel install  (with chown -R safety net)
20. [R] Stop other DMs             gdm3/lightdm/sddm one by one
21. [R] Start display manager      systemctl start display-manager      ← container path also skips
22. [R] Switch default.target      systemctl set-default graphical.target  ONLY if step 21 succeeded
23. [R] Enable auto-login          module_desktops auto de=$de
```

**`mode=build`** 由 Armbian 构建框架在镜像创建时使用。此时 rootfs 还没有
普通用户（armbian-firstrun 在首次启动时创建第一个用户），且 DM/systemd
操作在 chroot 内没有意义。软件包、品牌、清单和 `/etc/skel` 都正确落位；
第一个用户在 `useradd` 时继承 skel，armbian-firstrun 管理
`graphical.target`。

如果步骤 11 或 12 失败，函数返回 1 且不再有状态变化——清单不写入、
`default.target` 保持在 `multi-user`、不启动任何 DM。系统状态与安装从未
运行过相同。

## 生命周期：移除

```{ .text linenums="0" }
 1. Validate args                 de= required
 2. Read installed tier marker    /etc/armbian/desktop/<de>.tier (default: minimal)
 3. Parse YAML at the installed   module_desktop_yamlparse $de $arch $release $installed_tier
    tier
 4. Disable auto-login            module_desktops manual de=$de
 5. Stop display manager          systemctl stop display-manager
 6. Switch default.target         systemctl set-default multi-user.target
 7. Isolate to multi-user         systemctl isolate multi-user.target  (drops running session
                                  to console immediately, no reboot needed)
 8. Compute removable set         from /etc/armbian/desktop/<de>.packages
                                  fallback: walk DESKTOP_PACKAGES through dpkg-query
 9. Filter out essentials         apt-get -s -y purge <list>  (simulation, stderr parsed)
                                  every package apt flags under "WARNING: The following
                                  essential packages will be removed" is dropped from
                                  the removable set — see note below
10. Purge remaining set           apt-get -y purge <filtered list>   ← bail on failure,
                                  manifest preserved for retry
11. Delete manifest files         rm /etc/armbian/desktop/<de>.{packages,tier}  (only after 10 succeeds)
12. pkg_clean                     apt-get clean — reclaim downloaded .deb cache
```

`set-default` 与 `isolate` 调用一起确保用户在卸载后立即在 tty1 得到控制台
登录，无需重启。没有它们，系统会停留在 `graphical.target` 上而其后没有
DM，本地控制台就是一片空白。

**为什么要有 essential 过滤（步骤 9）。** remove 路径直接调用
`apt-get -y purge`——**而不是** `pkg_remove`（它包装了 `apt-get autopurge`）。
`autopurge` 在移除之上追加孤儿清理级联，而在新的 post-t64 镜像（trixie+、
noble+）上，随 `e2fsprogs` 一起拉进来的几个共享库（`libext2fs2t64`、
`libss2`、`logsave`）被标记为自动安装。一旦 DE 没了，就没有手动安装的东西
依赖它们，autopurge 会提议把整条链作为孤儿移除，而 apt 2.9+ / solver 3.0
会用 `E: Essential packages were removed and -y was used without --allow-remove-essential`
否决该交易——什么都不会被真正移除。普通的 `apt-get purge` 避免了级联，
而且清单已经是完整列表，无需级联。

过滤器还抓住另一种情况：一些基础镜像（尤其是从 debian-slim 重建的
`armbian/repository-update:*-armhf` 标签）不带预安装的 `e2fsprogs`。当某个
DE 的安装间接拉进 `dracut-install` 或 `gnome-disk-utility` 时，它们会拉进
`e2fsprogs`，它落进清单，清除它就会碰到 Essential 软件包。步骤 9 模拟
清除，解析 apt 的 essential 警告块（剥去 `(due to X)` 注释），并在真正的
清除运行前把每个被标记的名字从列表中丢弃。

步骤 10 失败时函数返回 1，清单原地保留，因此下一次 `remove` 会针对同一份
列表重试，而不是落入精确度更低的 YAML 遍历路径。

## 生命周期：升级与降级

`upgrade` 与 `downgrade` 是 `_module_desktops_change_tier` 的两半：

```{ .text linenums="0" }
1.  Validate args                 de= and tier= required; tier must be minimal|mid|full
2.  Read current tier marker      /etc/armbian/desktop/<de>.tier (must exist)
3.  Validate direction            upgrade refuses target <= current
                                  downgrade refuses target >= current
                                  same tier → no-op message, exit 0
4.  Parse YAML twice              once at current tier, once at target tier
                                  store the package lists in two bash arrays
5.  Compute set difference        (awk on per-line printf input)
                                  upgrade:   to_install = target - current
                                  downgrade: removable  = current - target
6.  (downgrade only) intersect    removable ∩ <de>.packages — never touch
                                  packages the user installed manually
                                  outside the desktop install path
7.  Apply                         pkg_install (upgrade) or pkg_remove (downgrade)
8.  Update manifest               append new packages, or remove drained ones
9.  Update tier marker            /etc/armbian/desktop/<de>.tier
```

`set-tier` 是同一助手的薄前端，从当前层级与目标层级自动检测方向。它是
对话框菜单 "Change <DE> to <tier>" 按钮使用的入口点。

## 容器与 CI 感知

以下任一条件成立时 `_desktop_in_container` 返回 true：

- `/.dockerenv` 存在
- `/run/.containerenv` 存在
- `$CI` 已设置
- `$GITHUB_ACTIONS` 已设置

容器内安装管线仍做软件包、品牌与 skel 的工作，但**跳过**：

- 停止或启动任何显示管理器
- `set-default graphical.target` 切换
- 自动登录变更后重启显示管理器
- remove 时的 `systemctl isolate` 调用
- 运行各桌面的 `postinst/<de_name>.sh` 钩子

这使同一条代码路径可用于 Docker 内的镜像预置，而无需平行的"容器模式"
分支。

## 添加新桌面

1. **创建 YAML。** 在 `tools/modules/desktops/yaml/<de_name>.yaml` 放一个
   新文件，遵循[YAML 模式](#yaml-模式)。最低必填字段：`display_manager`、
   `status`、`tiers.minimal.packages`，以及 `releases.<codename>` 下至少
   一个带 `architectures` 列表的条目。
2. **（可选）按 DE 的层级覆盖。** 只有需要覆盖 common 默认值时才添加
   `tiers.mid` 和/或 `tiers.full` 块。大多数 DE 原样继承 common 的
   mid/full。
3. **（可选）`tier_overrides`。** 只有当存在该 DE 特有的已知软件包可用性
   空洞时，才添加按架构或按发布版本+按架构的移除。跨 DE 的空洞属于
   `common.yaml`。
4. **（可选）自定义仓库。** 如果该 DE 不在发行版默认仓库中，添加 `repo:`
   块。keyring 路径钉在 `/usr/share/keyrings/` 下。
5. **（可选）postinst 钩子。** 如有必须在 `apt install` 之后运行的按 DE
   配置，放 `tools/modules/desktops/postinst/<de_name>.sh`。容器/CI 运行
   会自动跳过。
6. **（可选）品牌覆盖。** 品牌住在共享目录里，所以大多数桌面不需要任何
   按 DE 的素材——只有当 DE 需要不同的东西时才添加文件。
7. **在每个层级对解析器做冒烟测试：**

    ```bash
    cd configng
    for tier in minimal mid full; do
        python3 tools/modules/desktops/scripts/parse_desktop_yaml.py \
            tools/modules/desktops/yaml <de_name> trixie arm64 --tier $tier
        echo "---"
    done
    ```

    所有 `DESKTOP_*` 变量都应该打印出来，对你在 YAML 中列出的任何
    (release, arch) 对都应有 `DESKTOP_AVAILABLE="yes"`，且 `DESKTOP_TIER`
    应与所请求的层级一致。

8. **列表模式合理性检查：**

    ```bash
    python3 tools/modules/desktops/scripts/parse_desktop_yaml.py \
        tools/modules/desktops/yaml --list trixie arm64
    ```

    你的新桌面应该出现在你所声明的 (release, arch) 组合的 TSV 输出中。

9. **在一次性虚拟机或容器中做端到端测试**：

    ```bash
    armbian-config --api module_desktops install de=<de_name> tier=minimal
    armbian-config --api module_desktops upgrade de=<de_name> tier=mid
    armbian-config --api module_desktops upgrade de=<de_name> tier=full
    armbian-config --api module_desktops downgrade de=<de_name> tier=minimal
    armbian-config --api module_desktops remove de=<de_name>
    ```

10. **如果想让该 DE 出现在对话框菜单中，在
    `tools/json/config.system.json` 里添加菜单条目。** 现有桌面按 DE 使用
    这样的槽位分配：

    | ID 槽 | 动作 |
    |---|---|
    | `*01` | 安装 minimal |
    | `*02` | 卸载 |
    | `*03` | 启用自动登录 |
    | `*04` | 禁用自动登录 |
    | `*05` | 安装 mid |
    | `*06` | 安装 full |
    | `*07` | 变更为 minimal |
    | `*08` | 变更为 mid |
    | `*09` | 变更为 full |

    `*07-*09` 变更层级条目使用 `module_desktops set-tier`，并用
    `module_desktops status de=<X> && ! module_desktops at-tier de=<X> tier=<target>`
    门控可见性。

    **`status: community` 的 DE**（`[CSC]` 层级）使用更短的分配——只有
    `*01`（安装 minimal）、`*02`（卸载）、`*03`（自动登录）、`*04`
    （手动登录）——与 `kde-neon` 的先例一致。没有三层安装，没有 set-tier。
    描述与 `short` 带尾随的 `[CSC]` 标记，以便 UI 区分社区 DE 与一等支持
    的 DE。不要为 `status: unsupported` 的 DE 添加菜单条目——它们被刻意
    排除在对话框之外，用户绝不会从菜单落到损坏的安装路径上。

## 矩阵审计自动化

桌面矩阵覆盖多个 DE × 多个发布版本 × 多个架构，两类漂移容易悄悄积累：

1. **缺失的发布版本**——`armbian/build` 向 `config/distributions/` 添加了
   新发布版本（例如 Ubuntu `resolute`），但没有任何 DE YAML 为它长出
   release 块，于是该桌面在该发布版本上根本无法安装。
2. **软件包空洞**——解析出的 `DESKTOP_PACKAGES` 集合中的某个条目对某些
   `(release, arch)` 组合不再发布（归档移除了它，或从未为该架构构建），
   于是 `apt` 在安装时报 `E: Unable to locate package` 失败。

每周一次的 GitHub Actions 工作流检测两者，把发现交给 Claude Code 提出
YAML 修改建议，并开一个 draft PR 供维护者评审。

### 组件

```text
tools/modules/desktops/github/
├── audit.py           # deterministic scanner — emits audit-report.json
├── audit_prompt.py    # renders the report into a Claude prompt
└── audit_apply.py     # legacy direct-API applier (unused by the workflow)

.github/workflows/
└── maintenance-desktop-audit.yml   # the scheduled workflow
```

只有扫描器与网络通信；LLM 从不自己抓取软件包元数据。这让"什么坏了"的信号
可复现、对缓存友好，并把所有非确定性都限制在"应该怎么修"这一步。

### `audit.py`

针对以下来源遍历 `tools/modules/desktops/yaml/`：

- `armbian/build` 的 `config/distributions/<release>.conf`（从经
  `--build-repo` 传入的兄弟检出处加载），以获取发布版本集合及其支持状态
  （`supported`、`csc`、`eos`……）。`eos` 的一律跳过。
- `packages.debian.org` 与 `packages.ubuntu.com`——每个
  `(release, arch, package)` 元组一次 `urllib` 请求，用 `ThreadPoolExecutor`
  并行化。响应在进程内为本次运行缓存。

报告形状（`audit-report.json`）：

```json
{
  "scanned_releases": ["bookworm", "noble", "resolute", "trixie"],
  "build_distributions": { "<release>": { "name": "...", "support": "supported|csc|eos", "architectures": [...] } },
  "missing_releases": [ { "release": "resolute", "support_status": "csc", "architectures": [...] } ],
  "package_holes":    [ { "de": "xfce", "release": "trixie", "arch": "riscv64", "tier": "full", "missing": ["libfoo"] } ],
  "skipped_desktops": ["bianbu"],
  "stats": { "desktops": 11, "scope": 4, "holes": 0, "package_lookups": 0 }
}
```

YAML 中 `status: unsupported` 的桌面列在 `skipped_desktops` 中、不被审计
——不支持的 DE 上的漂移无可行动性。`status: community` 的 DE **会**被审计
（社区层级 DE 的漂移仍值得报告，即使维护者可能选择不立即处理）。

标志：`--tier {minimal,mid,full}` 收窄范围；`--release <codename>` 只审计
单个发布版本；`--skip-network` 是只报告 `missing_releases` 的演练。

### `audit_prompt.py`

把 JSON 报告渲染成单条文本提示（不做 markdown 套 markdown 的花活；报告
JSON 嵌入在围栏块中）。提示把 Claude 钉在以下规则上：

- 只碰 `tools/modules/desktops/yaml/` 下的 YAML 文件
- 处理**每一个**发现，而不只是第一个
- 对软件包空洞，优先编辑 `common.yaml` 的 `tier_overrides` 块（一处修改，
  适用于每个 DE），而不是在各 DE YAML 中重复 `packages_remove` 条目
- 对缺失的发布版本，向每个 `status: supported` 的 DE YAML 添加 release 块，
  从现有块复制形状，仅在需要处调整按发布版本的差异
- 始终添加行内注释解释空洞**为什么**存在，让后来的读者能区分临时的归档
  缺口与永久的上游移植限制
- 保持现有的 2 空格缩进
- 如果报告为空，就直说且不做任何编辑

### `maintenance-desktop-audit.yml`

触发器：

- `schedule: '0 6 * * 1'`——周一 06:00 UTC。发布版本与软件包可用性变化
  缓慢，每周一次就够了，而且便宜。
- `workflow_dispatch`——带可选的 `tier`、`release` 与 `dry_run` 输入。
  `dry_run: true` 在确定性审计后停止，附上 `audit-report.json`，不调用
  Claude 也不开 PR。

并发：`group: desktop-audit`、`cancel-in-progress: false`——两次定时运行
永远不会竞争，手动 dispatch 会排在定时运行之后而不是杀掉它。

Job 步骤，按顺序：

1. **检出 configng** 到工作区根（不带 `path:`），使 `claude-code-action`
   能找到 `.git`。
2. **检出 `armbian/build`** 到 `armbian-build/`，`fetch-depth: 1`——审计
   只读 `config/distributions/`，浅克隆即可。
3. **设置 Python 3.12** 并 `pip install pyyaml`。
4. **运行 `audit.py`**——写入 `audit-report.json`，向 `$GITHUB_STEP_SUMMARY`
   追加 markdown 摘要表，并在 `missing_releases` 或 `package_holes` 非空时
   把 `steps.audit.outputs.actionable` 设为 `true`。
5. **准备 Claude 提示**（`audit_prompt.py`）——仅当 `actionable` 且非演练
   时。
6. **上传 `audit-report`** 构件（总是上传，保留 30 天）——即使零空洞的
   运行也有用，作为历史记录。
7. **`anthropics/claude-code-action@v1`**，参数：
    - `claude_code_oauth_token: secrets.CLAUDE_CODE_OAUTH_TOKEN`（Max
      订阅令牌——无按次 API 费用）。
    - `claude_args: --max-turns 30 --permission-mode acceptEdits --allowed-tools Edit,Write,Read,Glob,Grep,Bash(git:*)`。
      `acceptEdits` 加显式允许列表是必需的：没有它们，action 的默认工具门
      会拒绝 Edit/Write，分支保持为空。`Bash(git:*)` 只允许只读的 git
      检查；没有 shell 执行面。
8. **留存 Claude 执行日志**——把 `${RUNNER_TEMP}/claude-execution-output.json`
   拷贝进工作区；作为 `claude-execution-output` 构件以 `if: always()` 上传，
   这样失败或零编辑的运行也能从转录调试，无需重跑。
9. **清理临时文件**——从工作树移除 `armbian-build/`、`audit-report.json`、
   `claude-prompt.txt` 与 `claude-execution-output.json`，使
   `peter-evans/create-pull-request` 只看到 Claude 的 YAML 编辑。
10. **`peter-evans/create-pull-request@v6`**——分支
    `bot/desktop-matrix-audit`，基 `main`，`add-paths: tools/modules/desktops/yaml/*`、
    `delete-branch: true`、`draft: true`，标签 `bot`、`desktops`、
    `documentation`。PR 正文是 `steps.claude.outputs.structured_output`
    （Claude 对自己改了什么、为什么改的总结）。如果 Claude 没有产出 diff，
    分支不领先于 main，就不会开 PR——工作流以只有审计构件的绿色状态结束。

### 权限

```yaml
permissions:
  contents: write        # push to bot/desktop-matrix-audit
  pull-requests: write   # open the PR
  id-token: write        # claude-code-action OIDC
```

### 评审 bot 的 PR

bot 的 PR 刻意开为 **draft**。合并前的人工检查：

1. 读 Claude 的 PR 正文——它应该列出改过的每个文件及原因。
2. 确认 diff 局限于 `tools/modules/desktops/yaml/`。任何越界文件都是红旗
   （工作流的 `add-paths` 本应已阻止，但要验证）。
3. 对每个缺失发布版本的添加：抽查新 release 块是否是现有块的合理拷贝
   （例如 `xfce.yaml` 的 `resolute` 块应该长得像 `trixie` 或 `noble` 块，
   而不是写了一半的存根）。
4. 对每处软件包空洞编辑：确认它住在该住的 `common.yaml` 的
   `tier_overrides` 里，而不是按 DE 重复。
5. 对每条 WHY 注释：确认它准确。"not yet in trixie" 会过时；"no upstream
   riscv64 port" 不会。
6. 标记为 ready for review 并按常规合并。`delete-branch: true` 在合并时
   清理。

如果 Claude 判定报告无可行动性（例如唯一的发现是某个维护者想缓一缓的
`csc` 层级发布版本），运行以存在 `audit-report` 构件、无 PR 结束——检查
该构件与 `claude-execution-output` 日志以确认。

## 常见坑

### packages_uninstall 级联

在 `tiers.minimal.packages_uninstall` 中列出一个软件包，会在安装后对它运行
`apt-get remove --purge`。如果该软件包是 DE 安装拉进来的任何元软件的硬
`Depends:`，apt 的 autoremove 级联会连元软件一起扯掉——而且在设置了
`APT::Get::AutomaticRemove "true"` 的系统（Ubuntu noble/resolute）上，级联
会持续进行，扯掉一大块桌面。咬过我们的真实例子：

- 列出任何 `xfce4-goodies` 插件（例如 `xfce4-clipman-plugin`）会扯掉
  `xfce4-goodies` 本身，然后是半个桌面。
- 列出 `language-selector-gnome` 会扯掉 `gnome-control-center`（它在 Ubuntu
  上是硬 Depends），于是用户失去设置。
- 列出 `kdeconnect` 或 `khelpcenter` 会扯掉 `neon-desktop`。

**规则**：绝不把你所发布元软件的 `Depends:` 放进 `packages_uninstall`。
添加任何东西前先用 `apt-cache rdepends --installed <pkg>` 验证。

### Gnome daemon.conf 与 custom.conf 之别

Debian 和 Ubuntu 都发布 `gdm3` 软件包，但它们读不同的配置文件：

- Debian（任何发布版本）：`/etc/gdm3/daemon.conf`
- Ubuntu（任何发布版本）：`/etc/gdm3/custom.conf`

`module_desktops auto` 按 `/etc/os-release` 的 `ID=ubuntu` 分支，**而不是**
按发布代号。早期版本的代码按代号分支，在 Debian bookworm 上写错了文件。

`auto` 路径同样通过 sed 就地编辑文件（保留 `WaylandEnable=false` 等任何
用户定制），而不是用全新的 `cat > $file` 覆盖它。

### login 正则的锚定

Ubuntu noble 自带的 `/etc/gdm3/custom.conf` 模板带有一条被注释的示例行：

```ini
#  AutomaticLoginEnable = true
```

不带锚定的 `grep AutomaticLoginEnable\s*=\s*true` 会匹配这条注释，于是在
用户从未碰过自动登录的每次全新安装上，`module_desktops login` 都返回 0
（自动登录已启用）。修复是 `^AutomaticLoginEnable[[:space:]]*=[[:space:]]*true`
——锚定在行首，注释就不会匹配。

## 安全说明

- **路径遍历**：`de_name` 从 CLI 输入流入
  `os.path.join(yaml_dir, f"{de_name}.yaml")`。Python 助手通过
  `os.path.realpath` 解析两端，拒绝 `yaml_dir` 之外的任何东西（处理 `..`、
  绝对路径与符号链接逃逸）。`module_desktop_repo` 额外在写入
  `/etc/apt/sources.list.d/<de_name>.list` 前按 `^[a-zA-Z0-9._-]+$` 校验
  `de_name`。
- **shell 注入**：Python 助手输出的所有值都经过 `shell_escape()`（转义
  `\`、`"`、`$`、`` ` ``），因此即使 YAML 字符串包含 shell 元字符，bash
  调用方也能安全地 `eval` 输出。
- **GPG keyring 抓取**：`curl | gpg --dearmor` 管线在 `set -o pipefail` 下
  运行，带 `--retry 3 --connect-timeout 10 --max-time 30`，且去 armor 后
  检查文件非空。下载失败或 HTML 错误页不会静默地产出空 keyring。
- **APT 源**以 `[signed-by=<keyring>]` 写入，绝不经 `apt-key`。每个桌面的
  源列表住在自己的文件（`/etc/apt/sources.list.d/<de_name>.list`）里，
  移除只需一个 `rm`。

## 参见

- [扩展](extensions/index.md)——Armbian 构建框架的扩展系统，板卡配置
  用它注入构建时钩子。
- [Armbian Config](../config/index.md)——`armbian-config` 的最终用户文档。
- [configng 仓库](https://github.com/armbian/configng)——此处描述的一切的
  源码。