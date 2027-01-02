# Armbian 文档中文译本：索引与约定

本目录（`docs-cn/`）是 `armbian/documentation`（docs.armbian.com 站点源码）的中文翻译镜像，供中文读者快速上手与查阅。
译文基线：fork `toneywoo/documentation` 分支 `cn`，上游基线 commit `f9784730`（跟踪 armbian/documentation，2027-01-02 随上游 main 同步：5 个提交（均 CI 自动更新），重译 3 篇 status 快照——build-machinery.md 摘要计数行在线 runner 304→240（359 个 runner 不变）；download-images.md 来源行 453 板/2385 资产（2026-12-31 18:50 UTC）、Overview 行序与数值刷新（Community nightly 965/267 移首、Download 847/199 三版本 26.11.3, 26.11.11, 26.11.12、CI nightly 431/194、孤儿 26.11.13）、发布线 26.11.10/26.11.7/26.11.3→26.11.12/26.11.11/26.11.3、非标准板子 1→2（新增 radxa-dragonstation `wip`）、"缺少下载镜像的板子"节替换为"没有视频输出的板子的桌面镜像"节（7 块板子）；package-repository.md CI 全重建——生成时间 2026-12-30 13:24→2027-01-01 14:10 UTC、Suites 包数 2643→2687 且日期 Fri, 1 Jan 2027、plymouth-theme 26.11.13、内核表全刷（发布线 26.11.10→26.11.13、100 家族中 54 落后→105 家族中 56 落后、Current 46 行→49 行、Behind 54 行→56 行、edge-sm8450-negroni 与 edge-uefi-arm64-dt 移入 Behind），数据行逐字保留。此前 `7078ced2`，2026-12-31 随上游 main 同步：2 个提交（均 CI 自动更新），重译 2 篇 status 快照——build-machinery.md 摘要计数行在线 runner 240→304（359 个 runner 不变）；package-repository.md 生成时间 2026-12-29 14:14→2026-12-30 13:24 UTC；数据行逐字保留。此前 `54317b21`，2026-12-30 随上游 main 同步：1 个提交（CI 自动更新），重译 3 篇——均为代码围栏语言标签同步（```text 改 ```）：config/kernel.md、config/storage.md、software/proxmox-ve.md。此前 `b37ba3dd`，2026-12-30 随上游 main 同步：26 个提交，重译 17 篇——常规 12 篇（board-configuration 三节改写：BOOT_LOGO 默认 `desktop`、HAS_VIDEO_OUTPUT 节改 DESKTOP_SUPPORT、FULL_DESKTOP 节移除；adding-a-board/branding/automation 的 DESKTOP_SUPPORT token 与分类行；9 篇仅代码围栏语言标签同步）与 status 快照 5 篇（boards BOARDS 块重建 83 板/78 运行/5 故障；board-tests 85 板/17 失败并新增 DragonStation 01 节；build-machinery runner 359/在线 240；download-images 2495 资产/452 板并移除桌面镜像节；package-repository 生成时间刷新）。此前 `7cb0c8ff`，2026-12-26 随上游 main 同步：四篇重译——desktops 头部块新增 tagline 行、boards 84 板核对数据（运行 69/故障 15、新增 DragonStation 01）、build-machinery runner 总数 356→355/在线 231→225、package-repository 生成时间刷新。此前 `e0badc7f`，2026-12-24 随上游 main 同步：status 快照三篇重译——board-tests 84 板/68 通过/16 失败并新增 Dragon Q8B 01 节；boards 83 板核对数据（2026-12-24 14:27 UTC），运行表 5 进 2 改 4 出、故障表 4 进 3 出；package-repository 数据全刷（生成时间 2026-12-24 12:57 UTC、发布线 26.11.9→26.11.10、Suites 包数 2639→2643 且日期 Dec 20→Dec 22）。此前 `d7c0579f`，2026-12-22 随上游 main 同步：status 快照两篇重译——build-machinery 在线 runner 232→231；download-images 数据大刷新（镜像资产 2248→2607、生成时间 2026-12-15 03:37→2026-12-21 16:52 UTC、Overview 新增 CI nightly 渠道 405/181 板、Download 969→972 且 5 个版本（…26.11.9）、Appliance 319→277（26.11.8）、孤儿 8→1（26.11.10）、发布线 26.11.7/26.11.3→26.11.9/26.11.7/26.11.3、ztl-a568 支持状态 wip→csc、新增"缺少下载镜像的板子"节（bananapim1plus））。此前 `43c580cc`，2026-12-21 随上游 main 同步：status 快照四篇重译——board-tests 以脚本重建数据段（83 板子、67 通过、16 失败，五类译文行映射：表头、功耗、摘要、节标题），boards 同步 81 板核对数据（2026-12-19 17:56 UTC），build-machinery 在线 runner 296→232，package-repository 生成时间 2026-12-21 13:49 UTC 与五个套件日期 Dec 20；此前 `3f185bc1`，2026-12-19，`f7f0fc71`，2026-12-18，`778e54e8`，2026-12-17，`b2a2a90`，2026-12-16，`67bfae71`，2026-12-16，`ea700ac`，2026-12-15；首批译文基线为 `065b01c5`，2026-12-13）。

## 组织约定

- **镜像树**：`docs-cn/` 下的子目录与文件路径和 `docs/` 一一对应
  （`docs/config/kernel.md` ↔ `docs-cn/config/kernel.md`），导航可预期，互链好改写。
- **不在镜像范围**：仓库根 `README.md`（仓库构建说明）、`tools/`（Python 工具）、
  `.github/`（CI 与模板）、`mkdocs.yml`（站点配置）、`overrides/`、`serve-docs-local.sh`。
  `docs/README.md`（占位存根）在范围内，照译。
- **图片不译**：正文引用的 `docs/images/…` 图片保持英文原样，译文内链接指回
  `../docs/images/…`（`docs-cn/` 与 `docs/` 同级，相对路径深度一致）。
- **原文不动**：`docs/` 保持上游原样。译文只增不改原文，将来 `cn` 分支合并上游时冲突面最小
  （上游永远不碰 `docs-cn/`）。
- **每篇译文头部**带一行元信息：原文路径、基线 commit、翻译日期，便于上游前进后判断是否过期。
- **互链规则**：文内链接若目标已有中文译本则指向译本（相对路径），锚点随译文标题改写；
  否则指回原文英文版。站外链接（armbian.com、论坛等）原样保留。
- **保留英文**：代码标识符、命令、包名、配置键、文件名、产品名（Armbian、armbian-config、
  MkDocs、Debian、Ubuntu）、硬件与 SoC 名（Rockchip、Sunxi、RK3588、Orange Pi）不译；
  术语对照见 `glossary.md`，全书统一。

## 上游生成页说明

上游 CI 会自动再生成部分内容，译文对这些页是**基线时点的快照**，同步时以 `git diff` 为准重译变动部分：

- `software/`（92 篇）：由 `tools/` 从相邻 `armbian/configng` 检出生成的每应用页面；
- `status/`（8 篇）：自动生成的状态页（镜像源、apt 仓库等）；
- `releases/index.md`：由 `tools/generate-release-index.py` 从旁边的 release 页再生成。

## 批次与进度

| 批次 | 范围 | 规模 | 状态 |
| --- | --- | --- | --- |
| B1 入门与用户 | docs/ 根 4 篇、getting-started 10、community 3、user-guide 5 | 22 篇 / 约 90KB | **完成**（2026-12-13） |
| B2 配置与贡献 | config 9、contribute 9 | 18 篇 / 约 146KB | **完成**（2026-12-13） |
| B3 构建框架 | build-framework 30 | 30 篇 / 约 294KB | **完成**（2026-12-13） |
| B4 软件页 | software 92 | 92 篇 / 约 238KB | **完成**（2026-12-13） |
| B5 版本与状态 | releases 11、status 8 | 19 篇 / 约 1033KB | **完成**（2026-12-13） |

## 翻译约定

- 语气：技术文档直译为主，不添油加醋；原文的警告/提醒句式保留强调语气。
- 长句可拆分为中文短句，但不得增删技术事实。
- 表格、代码块、命令行示例原样保留，仅译表头与说明文字。
- 版本号、日期、下载链接、硬件型号逐字保留。
- Armbian 特有的页面结构（标题 → 用途 → 步骤 → 参见）保持与原文一致，锚点改写后需全树校验。

## 同步记录

- 2026-12-30：`7cb0c8ff` → `b37ba3dd`（26 个提交）。常规 12 篇重译：board-configuration.md——BOOT_LOGO 节改写（默认改 `desktop`、`yes`/`no` 三值说明、最小镜像无 Plymouth 除非 `PLYMOUTH=yes`）；HAS_VIDEO_OUTPUT 节改为 DESKTOP_SUPPORT（`yes` 默认得桌面与 CLI 镜像、`no` 仅 CLI、三个效果：构建列表跳过桌面目标且只在板子文件设置/桌面构建报错/Plymouth 关闭，HAS_VIDEO_OUTPUT 已移除）；FULL_DESKTOP 节整节移除。adding-a-board.md——常用附加项 `HAS_VIDEO_OUTPUT` 改 `DESKTOP_SUPPORT`。branding.md——Plymouth 强制关闭条件改"板子没有桌面支持（`DESKTOP_SUPPORT=no`）"。automation.md——桌面环境分类表 Headless 行改"板子设置 `DESKTOP_SUPPORT="no"`（清单：`BOARD_HAS_VIDEO` 为 false）"。desktops/ccache-remote/hooks/kernel/storage/armbian-config/release-model/proxmox-ve/automation 九篇的其余变动为代码围栏语言标签（```text/```bash/```ini/~~~bash），译文围栏同步。status 快照 5 篇：boards.md——BOARDS 块按上游重建（83 板/78 运行/5 故障、核对时间 2026-12-29 15:51 UTC，运行表新增 Banana Pi M64、Cubieboard 4、NanoPi M5、NanoPi R76S、Orange Pi 5、Orange Pi Prime、OrangePi 3 LTS、ROCK 2F、UNO Q、ZERO 3 等行、故障表移出 8 行，数据行逐字）；board-tests.md——85 板/68 通过/17 失败、失败组新增 DragonStation 01 节（image 27.02.0-trunk、1✅/1❌/6⏭️，数据行逐字）；build-machinery.md——runner 总数 355→359、在线 225→240、geekom 4→8；download-images.md——2495 资产/452 板/生成时间 2026-12-28 17:49 UTC、Overview 五行刷新（Download 981/…26.11.10、Community 965/267/trunk.181、CI 407/182/27.2.0-trunk.2、Appliance 141/116/26.11.10、孤儿 26.11.11）、发布线 26.11.10/26.11.7/26.11.3、bananapim1plus 存在于 CI、"无视频输出的板子却有桌面镜像"节整节移除；package-repository.md——生成时间 2026-12-29 14:14 UTC、五个 Suites 更新日期 Tue, 22 Dec→Sat, 26 Dec 2026。17 篇头注基线均更新至 `b37ba3dd`。

- 2026-12-26：`e0badc7f` → `7cb0c8ff`（5 个提交，均为 CI 自动生成：数据中心板子清单 ×2、build machinery 状态、package repository 状态、documentation 更新）。对应四篇译文已重译并改头注：config/desktops.md——头部块新增 tagline 行（"Clean lines, sensible defaults, and zero unnecessary bloat — a desktop that stays out of your way."，译作"线条干净、默认合理、毫无多余累赘——一个不碍事的桌面"），头注基线自 065b01c5 更新；status/boards.md——计数行 83 板/70 运行/13 故障→84 板/69 运行/15 故障、核对时间改 2026-12-26 08:41 UTC，运行表新增 DragonStation 01（10.0.50.107、Wi-Fi 6、Zyxel NWA130BE，板子总数 83→84）、Dragon Q8B 01 与 UNO Q 01 移入故障表、Rock 4D 01 行数据改（10.0.50.137/Wi-Fi 6/Zyxel NWA130BE→10.0.50.85/1 GbE/Netgear S3300 (19)）；整个 BOARDS 块按上游重建、数据行逐字保留（84 行经逐行比对一致）；status/build-machinery.md——runner 总数 356→355、在线 231→225（服务器 20 台、线程 802、内存 2497 GB 不变），stpete 行 runner 40→39（数据行逐字）；status/package-repository.md——生成时间 2026-12-24 12:57→2026-12-25 12:49 UTC（Suites 与包数不变）。

- 2026-12-24：`d7c0579f` → `e0badc7f`（11 个提交，均为 status CI 快照自动再生成）。对应三篇译文已重译并改头注：board-tests.md——板子 83→84、通过 67→68、失败 16 不变，通过组新增"### ✅ Dragon Q8B 01"一节（image 26.11.6、7✅/0❌/1⏭️、功耗行与 mermaid 图照译），数据行按五类译文行映射（表头、功耗、摘要、节标题）逐行与上游核对一致；boards.md——81→83 块（核对时间 2026-12-19 17:56→2026-12-24 14:27 UTC），运行表新增 5 行（Banana Pi R4、Dragon Q8B、Rock 4D、VIM1S、VIM3）、修改 2 行（Edge2 链路 Wi-Fi 5→100 MbE 交换机换 Aruba 2540 (44)、NanoPi Neo 3 链路 1 GbE→100 MbE）、移出 4 行，故障表新增 4 行（Cubieboard 4、NanoPi R76S、OrangePi 3 LTS、ROCK 2F）、移出 3 行（Banana Pi R4、VIM1S、VIM3 移入运行表），83 数据行与上游逐行一致；package-repository.md——生成时间 2026-12-21 13:49→2026-12-24 12:57 UTC、五个 Suites 包数 2639→2643（jammy 保持 2631）且日期 Sun, 20 Dec→Tue, 22 Dec 2026、armbian-plymouth-theme 26.11.9→26.11.10、当前发布线与"#### 落后于"标题 26.11.9→26.11.10，52 数据行按上游逐字替换。

- 2026-12-22：`43c580cc` → `d7c0579f`（2 个提交，均为 status CI 快照自动再生成）。build-machinery.md——在线 runner 数 232 → 231（服务器台数、线程、内存与 runner 总数不变）；download-images.md——镜像资产 2248 → 2607、生成时间戳 2026-12-15 03:37 → 2026-12-21 16:52 UTC、Overview 表新增 CI nightly 渠道行（405/181/26.11.0-trunk.176）、Download 行 969→972 且版本数 4→5（…26.11.9）、Appliance 行 319→277（板子 120→147、26.11.2→26.11.8）、孤儿行 8→1（2→1 板、26.8.14→26.11.10）、当前下载发布线改为 26.11.9/26.11.7/26.11.3、非标准板子表 ztl-a568 支持状态 wip→csc、新增"缺少下载镜像的板子"一节（bananapim1plus，存在于 CI 与 Community 渠道）。对应两篇译文已更新并改头注。

- 2026-12-19：`f7f0fc71` → `3f185bc1`（2 个提交，均为 status CI 快照自动再生成）。build-machinery.md——在线 runner 数 231 → 296（服务器台数、线程、内存与 runner 总数不变）；package-repository.md——生成时间 2026-12-17 12:04 → 2026-12-18 11:45 UTC（各 Suites 软件包数与日期不变）。对应两篇译文已更新并改头注。

- 2026-12-18：`778e54e8` → `f7f0fc71`（1 个提交，status CI 快照自动再生成）。build-machinery.md——在线 runner 数 310 → 231（服务器台数、线程、内存与 runner 总数不变）。对应译文已更新并改头注。

- 2026-12-17：`b2a2a90` → `778e54e8`（3 个提交，均为 status CI 快照自动再生成）。两篇变动并重译、改头注：build-machinery.md——服务器 19 → 20 台、线程 790 → 802、内存 2435 → 2497 GB、runner 340 → 356（在线 279 → 310），表格新增 minisforum-big 行（Imola、12 线程、62 GB、16 runner、active）；package-repository.md——生成时间 2026-12-16 01:44 → 2026-12-17 12:04 UTC、五个 Suites 的更新日期 Tue, 15 Dec → Wed, 16 Dec 2026（软件包数与 Armbian 版本不变）。

- 2026-12-16：`67bfae71` → `b2a2a90`（2 个提交，均为 status CI 快照自动再生成）。两篇变动并重译、改头注：build-machinery.md——在线 runner 数 280 → 279；package-repository.md——快照数据全刷（生成时间 2026-12-16 01:44 UTC；suite 软件包数 2631 → 2639、Armbian 版本 26.11.6 → 26.11.9，jammy 均保持旧值；armbian-plymouth-theme 升至 26.11.9；内核家族落后数 33/98 → 54/100，当前发布线 26.11.9；"当前"与"落后于"两表按新原文重生成，内核家族行数 100 与原文核对一致）。
- 2026-12-16：`ea700ac` → `67bfae71`（1 个提交："First-run wizard: desktop, kernel and encrypted install" #1861）。两篇变动并重译、改头注：first-boot-and-login.md——新增"桌面与内核"节（Desktop 软件包集合、Kernel 的 current/edge/legacy/vendor 四分支、文本向导 Left/Right 换分支、live ISO 的 Advanced）、"加密磁盘"节（口令/密钥文件/安全密钥解锁、恢复 U 盘、带连字符的恢复密钥）与"安全密钥"节（屏幕/锁屏/sudo/su/polkit 触碰登录，SSH、Cockpit、xrdp 与串口不响应，armbian-security-key 命令、Lock on removal、YubiKey OTP 的取舍）；description 加桌面与内核、FIDO2 解锁登录一句；设置步骤 Customize 条加 Desktop/Kernel、Install 条改为"另一个驱动器"并加 Advanced 全新安装与 live ISO 文本向导加密；GitHub 登录新增 FIDO2 推送密钥段（60 分钟免触碰）；图形向导加桌面/内核两截图、文本向导加内核步骤截图。install-to-internal-storage.md——"从首次运行向导复制"节改写（任意可启动驱动器含 USB、Install next to Windows、Erase all data、Advanced 全新安装含文件系统与加密、文本向导无 Advanced 但 live ISO 确认后提供加密、live ISO 文件系统改为 armbian-install 默认）；新增"加密自首次运行向导"节（四种解锁方式、三次触碰的含义、恢复密钥 8 组 5 位数字、U 盘写入 armbian-recovery-<id>.key、文本向导 w/p 键与 Enter 不关机的原因）与"在 Windows 旁边安装（自首次运行向导）"节；"加密 root（LUKS）"节加 key 解锁方式与两次触碰、恢复密钥、U 盘、命令行 --security-key/--autounlock/--recovery-key-file、enroll-disk 后加与 LUKS re-key 注意；新增"丢失的安全密钥、恢复密钥或恢复 U 盘"节（吊销步骤与 systemd-cryptenroll/cryptsetup/armbian-install 命令）。docs/images/ 新增 15 张截图，译文引用指向原仓库图片路径。glossary 补安全密钥/恢复密钥/口令三术语。

- 2026-12-15：`6195421a` → `ea700ac`（4 个提交，均为 CI 自动生成页的数字刷新）。status/build-machinery.md——在线 runner 数 216 → 280；status/download-images.md——镜像资产 2256 → 2248、生成时间戳 2026-12-07 → 2026-12-15、Download 通道 977 → 969 与发布线 26.11.5 → 26.11.7、非标准板子 2 → 1（移除 orangepi-cm5）、新增"无视频输出的板子却有桌面镜像"一节（radxa-e20c）；status/package-repository.md——生成时间戳 2026-12-13 → 2026-12-14、五个 Suites 的更新日期 Sun, 13 Dec → Mon, 14 Dec 2026。对应三篇译文已更新并改头注。

- 2026-12-14：`065b01c5` → `6195421a`（2 个提交，均为 CI 自动生成页的数字刷新）。status/build-machinery.md——在线 runner 数 286 → 216；status/package-repository.md——生成时间戳 2026-12-12 21:16 → 2026-12-13 20:37 UTC、五个 Suites 的更新日期 Fri, 11 Dec → Sun, 13 Dec 2026。对应两篇译文已更新并改头注。

## 同步约定

- 本地克隆为浅克隆（`--depth 1 --filter=blob:none`，非 cone 稀疏检出只含 `docs/` 的 md 与根文件）。
- 同步用移植法：拉最新 main → 对照上游 `docs/` 改动重译受影响篇目、更新各篇头注基线。
  浅历史先加深（如 `git fetch --depth 50`）即可正常 merge；找不到公共祖先时才退回纯移植。
- 上游文档较稳定（月级更新），但 software/ 与 status/ 为生成页，同步时先看 CI 是否再生成过。