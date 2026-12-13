---
title: Armbian 发布历史
description: "25.x 之前所有版本的 Armbian 发布说明存档，从 2013 年的 v1.0 到 v24.11.1，保留自原始 Armbian 变更日志。"
---

> 译自 [docs/releases/history.md](../../docs/releases/history.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Armbian 发布历史

25.x 之前版本的 Armbian 发布说明，从原始变更日志归档而来。25.x 及之后版本的说明位于各自的页面，列于[发布版本索引](index.md)。

注意：如果发布了新的子版本，这并不一定意味着所有板子都会收到新的版本号，因为这些修复大多数时候只针对特定板子或板卡家族。

## v24.11.1 (2024-11-28)

* `6.1-rkr3`：从 vendor 同步 FriendlyElec 的 DT（common、R6S、R6C、T6、CM3588）+ 添加 T6-LTS DT，by @rpardini in https://github.com/armbian/linux-rockchip/pull/209
* Retro*CM5 设备的一批修复与新驱动，by @ginkage in https://github.com/armbian/linux-rockchip/pull/267
* 添加 "not armbian-config" bug 标签，by @igorpecovnik in https://github.com/armbian/configng/pull/245
* 工具以过期的 BSP 软件包运行时添加警告，by @igorpecovnik in https://github.com/armbian/configng/pull/254
* 添加 BananaPi `BPI-M4-Zero` 更新、修正与 rev2 支持，by @pyavitz in https://github.com/armbian/build/pull/7317
* 添加板子 mekotronics r57 rk3576，by @monkaBlyat in https://github.com/armbian/linux-rockchip/pull/257
* 为 Cyber Aib RK3588 添加社区支持，by @chainsx in https://github.com/armbian/build/pull/7404
* 为 Rock5B+ 添加社区支持，by @HeyMeco in https://github.com/armbian/build/pull/7445
* 在 About 应用中添加贡献信息并在退出时显示，by @igorpecovnik in https://github.com/armbian/configng/pull/189
* 添加专门的 CONTRIBUTION.md 并调整 README.md，by @igorpecovnik in https://github.com/armbian/configng/pull/220
* 为 armsom-sige7 板子添加设备树 overlay 文件：两个 OV13850 c…，by @itlhd in https://github.com/armbian/linux-rockchip/pull/244
* 添加 core3566 支持，by @btbxbob in https://github.com/armbian/build/pull/7018
* 为 xiaomi-elish 添加 hexagonrpc 服务，by @amazingfate in https://github.com/armbian/build/pull/7394
* 为 NanoPC T6 与 LTS 补充缺失的 udev 音频规则，by @SuperKali in https://github.com/armbian/build/pull/7323
* 为哈希计算机制添加 OVERLAYDIR 变量，by @igorpecovnik in https://github.com/armbian/build/pull/7256
* 为 Youyeetoo R1 v3 添加 USB 端口，by @SuperKali in https://github.com/armbian/linux-rockchip/pull/227
* 在 current 与 edge 内核上添加 Youyeetoo R1 v3，by @SuperKali in https://github.com/armbian/build/pull/7173
* 为 hdmirx 添加 itc 类型，by @benhoff in https://github.com/armbian/linux-rockchip/pull/262
* MOTD 的额外外观修复，by @igorpecovnik in https://github.com/armbian/build/pull/7306
* 为文档生成添加 JSON 生成，by @igorpecovnik in https://github.com/armbian/configng/pull/194
* 添加指向"添加新功能"的链接，by @igorpecovnik in https://github.com/armbian/configng/pull/257
* 为 current 内核上的 youyeetoo r1 添加缺失的节点，by @SuperKali in https://github.com/armbian/build/pull/7472
* 添加新板子 armsom-cm5-io，by @amazingfate in https://github.com/armbian/build/pull/7211
* 添加新板子 armsom-cm5-rpi-cm4-io，by @amazingfate in https://github.com/armbian/build/pull/7436
* 添加新板子 armsom-sige3，by @amazingfate in https://github.com/armbian/build/pull/7196
* 添加新板子 orangepi5 max，by @amazingfate in https://github.com/armbian/build/pull/7262
* 添加新设备 OnePlus 8T，by @amazingfate in https://github.com/armbian/build/pull/7386
* 添加 ok3568-c，by @amazingfate in https://github.com/armbian/linux-rockchip/pull/273
* 添加 Radxa E20C 板子，by @mattx433 in https://github.com/armbian/build/pull/7157
* 添加 Radxa Rock5B+ 设备树，by @HeyMeco in https://github.com/armbian/linux-rockchip/pull/277
* 为 Debian 软件包添加仓库列表，by @igorpecovnik in https://github.com/armbian/configng/pull/261
* 为 Youyeetoo R1 v3 的 hdmirx-controller 添加 reserved-memory 节点，by @SuperKali in https://github.com/armbian/linux-rockchip/pull/241
* 添加软件包：Pi-hole DNS 拦截器，by @igorpecovnik in https://github.com/armbian/configng/pull/238
* 为 6.10 添加 `sun50i-h616-light` dt overlay 修复，by @JohnTheCoolingFan in https://github.com/armbian/build/pull/7204
* 添加修改/伪装 MAC 地址的支持，by @igorpecovnik in https://github.com/armbian/configng/pull/191
* 为 orangepi zero 与 orangepi zero 3 添加 dln2 支持，by @MrSuicideParrot in https://github.com/armbian/build/pull/7336
* 添加 NanoPi M6 支持，by @efectn in https://github.com/armbian/build/pull/7341
* 添加 RPi CM4 IO 上的 Radxa CM5 支持，by @AaronDewes in https://github.com/armbian/build/pull/7470
* 添加 Retro Lite CM5 设备支持，by @ginkage in https://github.com/armbian/linux-rockchip/pull/211
* 添加 webp 镜像支持并修复其路径，by @igorpecovnik in https://github.com/armbian/configng/pull/197
* motd 上检查 wan 地址时添加超时，by @SuperKali in https://github.com/armbian/build/pull/7297
* add: json 组装添加 -t "test" 与 -p "production" 选项，by @Tearran in https://github.com/armbian/configng/pull/202
* 添加 TV Box Magicsee C400 Plus Linux 支持，by @jomadeto in https://github.com/armbian/build/pull/7469
* 因内核 bump 调整补丁，by @igorpecovnik in https://github.com/armbian/build/pull/7316
* 将 Youyeetoo R1 板子的 KERNEL_TARGET_TEST 从 edge 对齐到 vendor，by @SuperKali in https://github.com/armbian/build/pull/7222
* arch: arm64: 添加新板子 armsom-sige3，by @amazingfate in https://github.com/armbian/linux-rockchip/pull/236
* arch: arm64 board: armsom sige5 添加 Display 10 HD，by @itlhd in https://github.com/armbian/linux-rockchip/pull/233
* arch: arm64: dts: 添加板子 orangepi5 max，by @amazingfate in https://github.com/armbian/linux-rockchip/pull/240
* arch: arm64: dts: 从 armsom cm5-io 删除 ufs 节点，by @amazingfate in https://github.com/armbian/linux-rockchip/pull/278
* arch: arm64: dts: 修复 armsom sige1 SD 卡启动，by @amazingfate in https://github.com/armbian/linux-rockchip/pull/218
* arch: arm64: dts: 修复 armsom-sige1 的 sdio wifi clk，by @amazingfate in https://github.com/armbian/linux-rockchip/pull/239
* arch: arm64: dts: 重构 armsom-sige7 的设备树，by @amazingfate in https://github.com/armbian/linux-rockchip/pull/222
* arch: arm64: rockchip: rk3576 的 gpu 使用 panfrost 驱动，by @amazingfate in https://github.com/armbian/linux-rockchip/pull/249
* arm64: dts: 为 Cyber Aib RK3588 设备添加 DTS，by @chainsx in https://github.com/armbian/linux-rockchip/pull/268
* arm64: dts: Luckfox Core3566 的 DTS，by @buldo in https://github.com/armbian/linux-rockchip/pull/254
* arm64: dts: rk3566-orangepi-3b-v2.1: 重构 USB 修复，by @dust-7 in https://github.com/armbian/linux-rockchip/pull/256
* arm64: dts: rk3568-mixtile-edge2: 添加 Mixtile Edge 2，by @rpardini in https://github.com/armbian/linux-rockchip/pull/245
* arm64: dts: rk3588-blade3-v101-linux: 修复，by @rpardini in https://github.com/armbian/linux-rockchip/pull/251
* arm64: dts: rock-3a: 添加 overlay 以启用 m.2 e-key 插槽上的 sata，by @pykpkg47 in https://github.com/armbian/linux-rockchip/pull/237
* arm64: dts: rock 3a 添加 spi flash，禁用 rk809 rtc 并启用 rockchip crypto 设备，by @pykpkg47 in https://github.com/armbian/linux-rockchip/pull/235
* arm64: dts: rockchip: 添加 armsom-aim7-io，by @amazingfate in https://github.com/armbian/linux-rockchip/pull/214
* arm64: dts: rockchip: 添加 armsom-cm5-io，by @amazingfate in https://github.com/armbian/linux-rockchip/pull/215
* arm64: dts: rockchip: 添加 armsom-sige5，by @amazingfate in https://github.com/armbian/linux-rockchip/pull/212
* arm64: dts: rockchip: 添加 Orange Pi 3B v2.1，by @dust-7 in https://github.com/armbian/linux-rockchip/pull/234
* arm64: dts: rockchip: 添加 radxa-e20c，by @mattx433 in https://github.com/armbian/linux-rockchip/pull/231
* arm64: dts: rockchip: 添加 NanoPi M6 支持，by @efectn in https://github.com/armbian/linux-rockchip/pull/258
* arm64: dts: rockchip: 为 Friendlyelec CM3588 NAS 采用 mainline 命名，by @ColorfulRhino in https://github.com/armbian/linux-rockchip/pull/220
* arm64: dts: rockchip: 修复 ROCK Pi E 上的 gmac PHY attach 错误，by @RadxaNaoki in https://github.com/armbian/build/pull/7202
* arm64: rockchip: 为 NanoPi M6 添加 YX35 LCD overlays，by @efectn in https://github.com/armbian/linux-rockchip/pull/259
* armbian-bsp-cli-deb: 修复 shellcheck 中断；fixes #7303，by @rpardini in https://github.com/armbian/build/pull/7321
* armbian-firstrun: 可选择跳过 OpenSSH host key 重新生成，by @davidandreoletti in https://github.com/armbian/build/pull/7216
* armbian-led-state: 避免二进制参数，其他小清理，by @paolosabatino in https://github.com/armbian/build/pull/7337
* armbianmonitor: 调用 `curl` 时带 `--fail` 标志，使服务器 400/500 错误真正触发重试，by @rpardini in https://github.com/armbian/build/pull/7487
* Armsom cm5 rpi cm4 io，by @itlhd in https://github.com/armbian/linux-rockchip/pull/281
* armsom-sige5: 从最新 SDK 更新 uboot，by @amazingfate in https://github.com/armbian/build/pull/7132
* armsom-w3: 修复 m.2 usb 蓝牙，by @amazingfate in https://github.com/armbian/build/pull/7274
* avaota-a1: 移到 .csc 支持，by @chainsx in https://github.com/armbian/build/pull/7395
* BananaPi BPI-M4-Zero: `修正 U-Boot 与 Linux DTS/DTSI 并添加 WiFi / BT overlay`，by @pyavitz in https://github.com/armbian/build/pull/7332
* BananaPi BPI-M4-Zero: `改进支持`，by @pyavitz in https://github.com/armbian/build/pull/7355
* BananaPi CM4: `提升 SDIO WiFi 速度`，by @pyavitz in https://github.com/armbian/build/pull/7193
* Bananapi M2 pro: 移到最新的引导器，by @igorpecovnik in https://github.com/armbian/build/pull/7491
* 板子：NanoPC T6 与 LTS - uboot 从 2024.07 bump 到 2024.10 mainline，by @SuperKali in https://github.com/armbian/build/pull/7393
* board: NanoPi R6C 与 R6S: U-Boot 从 2024.07 bump 到 2024.10，by @ColorfulRhino in https://github.com/armbian/build/pull/7371
* board: orangepi3b: 修复 U-Boot `BOOTPATCHDIR` 并 bump 到 2024.10，by @ColorfulRhino in https://github.com/armbian/build/pull/7377
* boogie 的 vop2 rbga2101010 能力修复（6.1-rkr3 适配版），by @rpardini in https://github.com/armbian/linux-rockchip/pull/252
* bootscript: sunxi: 添加 dtb 文件路径分析器，by @The-going in https://github.com/armbian/build/pull/7484
* BSP: 扩展发行版状态，加入可能的升级信息，by @igorpecovnik in https://github.com/armbian/build/pull/7303
* BSP: 存储内核与内核测试目标定义，by @igorpecovnik in https://github.com/armbian/build/pull/7279
* BSP: 将 overlay 文件夹定义存入 /etc/armbian-release 供 armbian-config 使用，by @igorpecovnik in https://github.com/armbian/build/pull/7198
* Bug 修复：字符操作中缺少字符，by @igorpecovnik in https://github.com/armbian/configng/pull/227
* Bug 修复：BigTreeTech CB1 补丁与 edge dts，by @JohnTheCoolingFan in https://github.com/armbian/build/pull/7159
* Bug 修复：补丁写入方式导致损坏，by @igorpecovnik in https://github.com/armbian/build/pull/7417
* Bug 修复：将仓库列表放入正确的文件夹，by @igorpecovnik in https://github.com/armbian/configng/pull/262
* Bug 修复：解决 X96-mate 与 Orangepizero2 上引导器的编译问题，by @igorpecovnik in https://github.com/armbian/build/pull/7281
* Bug 修复：sunxi-6.6: 修复不适用与 Re-export 补丁，切换到 v6.6.54，by @The-going in https://github.com/armbian/build/pull/7358
* Bug 修复：x96q 的 u-boot 变更破坏了大多数其他 Allwinner uboot 编译，by @igorpecovnik in https://github.com/armbian/build/pull/7280
* Bug 修复：由于自动化我们无法完全禁用桌面，by @igorpecovnik in https://github.com/armbian/configng/pull/232
* Bug 修复：这些文件被移除后 xradio 无线停止工作。，by @igorpecovnik in https://github.com/armbian/build/pull/7292
* [bug] 至少需要一个启用的子项，by @Tearran in https://github.com/armbian/configng/pull/260
* 在 `lib/tools/shellfmt.sh` 中将 mvdan/sh 从 3.8.0 bump 到 3.9.0，by @github-actions in https://github.com/armbian/build/pull/7255
* 在 `lib/tools/shellfmt.sh` 中将 mvdan/sh 从 3.9.0 bump 到 3.10.0，by @github-actions in https://github.com/armbian/build/pull/7433
* 将 pascalgn/size-label-action 从 0.5.4 bump 到 0.5.5，by @dependabot in https://github.com/armbian/configng/pull/209
* Rockchip 32 位 edge 内核 bump 到 6.11，by @paolosabatino in https://github.com/armbian/build/pull/7273
* rockchip64 edge 内核 bump 到 v6.11，by @paolosabatino in https://github.com/armbian/build/pull/7278
* 将开发仓库域名改为 github.armbian.com，by @igorpecovnik in https://github.com/armbian/build/pull/7477
* 将开发仓库域名改为 github.armbian.com，by @igorpecovnik in https://github.com/armbian/configng/pull/258
* 更改 pull request 触发器以恢复权限顺序，by @igorpecovnik in https://github.com/armbian/build/pull/7421
* 单元测试 CI 中也改用 armbian-config，by @igorpecovnik in https://github.com/armbian/configng/pull/186
* Cherryba M1: legacy 分支切换到 EDGE 以修复编译中断，by @igorpecovnik in https://github.com/armbian/build/pull/7236
* CI: 改进 pull request 的自动标签系统，by @igorpecovnik in https://github.com/armbian/build/pull/7409
* CM3588-NAS: 采用内核 6.11 与 U-Boot v2024.10 的最新 mainline 变更，全面走向 mainline，by @ColorfulRhino in https://github.com/armbian/build/pull/7082
* compilation: armbian-kernel: 为 >=v6.12 内核更改强制未压缩模块选项，by @ColorfulRhino in https://github.com/armbian/build/pull/7389
* 外观 bug 修复 - 需要限制 grep 只匹配首字符，by @igorpecovnik in https://github.com/armbian/build/pull/7444
* 外观：修复 bug issue 模板中的链接，by @igorpecovnik in https://github.com/armbian/configng/pull/223
* 外观 / UX: 显示 VENDORPRETTYNAME 而非 VENDOR，by @igorpecovnik in https://github.com/armbian/build/pull/7261
* cyber-aib-rk3588: 添加 edge 内核支持，by @chainsx in https://github.com/armbian/build/pull/7446
* Debian 桌面：禁用 Pidgin，因为它坏了。就这么留着吧。，by @igorpecovnik in https://github.com/armbian/build/pull/7384
* debsums: 更改默认检查方式，因为它会在 base-files 上失败，by @igorpecovnik in https://github.com/armbian/build/pull/7301
* 彻底弃用 `WIREGUARD`，by @EvilOlaf in https://github.com/armbian/build/pull/7452
* desktop: amd64: 丢弃 nvidia-drivers 强制 ppa（focal 的东西？免了），by @rpardini in https://github.com/armbian/build/pull/7168
* Desktop: Trixie 缺了两个软件包，by @igorpecovnik in https://github.com/armbian/build/pull/7305
* 由于构建侧缺乏一致性而禁用桌面，by @igorpecovnik in https://github.com/armbian/configng/pull/228
* 禁用发行版升级，因为它仍然相当脆弱，by @igorpecovnik in https://github.com/armbian/configng/pull/234
* distro-specific: systemd-resolved: 不要强加 1.0.0.1 DNS 服务器给用户，by @rpardini in https://github.com/armbian/build/pull/7166
* 文档 CI: 制作前先组装各部分，by @igorpecovnik in https://github.com/armbian/configng/pull/211
* drm/panthor: 限制 group_create 上的高优先级，by @amazingfate in https://github.com/armbian/linux-rockchip/pull/260
* dt_makefile_patcher: 修复文件名带点的 dtbs，by @amazingfate in https://github.com/armbian/build/pull/7194
* dts: fxblox 移除 sd pwr gpio 并修正 bt wake gpio，by @mahdichi in https://github.com/armbian/linux-rockchip/pull/286
* 动态文档（软件）最终稿，by @Tearran in https://github.com/armbian/configng/pull/188
* 在 armsom sige1 与 sige3 上启用 ap6275s 蓝牙，by @amazingfate in https://github.com/armbian/linux-rockchip/pull/271
* 为 h96-tvbox-3566 电视盒子启用 edge 内核，by @hqnicolas in https://github.com/armbian/build/pull/7310
* 为 RockPi S 启用 hs200 模式，CMA 设为 16M，by @paolosabatino in https://github.com/armbian/build/pull/7463
* 在各配置中一致地启用 ksmbd，by @lpapadakos in https://github.com/armbian/build/pull/7171
* 启用 oras pull 以使用系统代理，by @IsMrX in https://github.com/armbian/build/pull/7227
* 为 rk3576 板子启用 panfrost 驱动，by @amazingfate in https://github.com/armbian/build/pull/7307
* 为 bananapim7 启用 pd 协商支持，by @amazingfate in https://github.com/armbian/build/pull/7483
* 为 6.11 内核上的 opi3b v1.1 启用 wifi，by @amazingfate in https://github.com/armbian/build/pull/7406
* 添加软件条目的示例：Portainer，by @igorpecovnik in https://github.com/armbian/configng/pull/210
* 扩展动态文档生成：头部、页脚与图片，by @igorpecovnik in https://github.com/armbian/configng/pull/196
* 首次登录自动化 - 添加 SSH 密钥下载支持，by @igorpecovnik in https://github.com/armbian/build/pull/7396
* 修复并更新 PR 上构建内核的 GitHub Actions 工作流，by @ColorfulRhino in https://github.com/armbian/linux-rockchip/pull/225
* fix: armsom-w3 屏幕与摄像头加载方式，by @as-jackson in https://github.com/armbian/linux-rockchip/pull/285
* 修复连接 SSID 含空格或逗号的 wifi 网络，by @viraniac in https://github.com/armbian/build/pull/7293
* 修复 NanoPC T6 上加载耳机时的错误，by @SuperKali in https://github.com/armbian/linux-rockchip/pull/253
* fix: export memblock_free，by @AaronDewes in https://github.com/armbian/linux-rockchip/pull/287
* fix: 修复 rk3588-cyber-aib 的 hdmi 输出，by @chainsx in https://github.com/armbian/linux-rockchip/pull/275
* 修复 HDMI 分辨率，by @efectn in https://github.com/armbian/linux-rockchip/pull/232
* 修复单元测试执行，by @igorpecovnik in https://github.com/armbian/configng/pull/187
* 修复 portainer 的错误 ID 及一些外观修复，by @igorpecovnik in https://github.com/armbian/configng/pull/216
* 修复 JSON 结构中错误的编号，by @igorpecovnik in https://github.com/armbian/configng/pull/251
* 修复 `MINIMAL` 上的 `iostat` 错误，by @EvilOlaf in https://github.com/armbian/build/pull/7454
* 修复 issue 7210，rootdevice 干扰扩展，by @rvalle in https://github.com/armbian/build/pull/7217
* 修复 markdown 文档生成，by @igorpecovnik in https://github.com/armbian/configng/pull/215
* fix: install_portainer.sh 的 module_option，by @Tearran in https://github.com/armbian/configng/pull/218
* 修复 /etc/crypttab 中分区根 UUID 的 bug。新选项：CRYPTROOT_MAPPER。，by @siis2992 in https://github.com/armbian/build/pull/7443
* 修复 current 与 edge rk3588 内核配置上的 PS4 手柄 LED，by @monkaBlyat in https://github.com/armbian/build/pull/7138
* 修复轻微损坏的网络配置，by @igorpecovnik in https://github.com/armbian/configng/pull/249
* 修复单元测试的小麻烦，by @igorpecovnik in https://github.com/armbian/configng/pull/204
* 修复 `sun50i-h616-light` 设备树 overlay，by @JohnTheCoolingFan in https://github.com/armbian/build/pull/7183
* 修复拼写：catagory => category，by @dimitry-ishenko in https://github.com/armbian/configng/pull/246
* 框架：撤销 ORAS 与 setuptools 升级，by @igorpecovnik in https://github.com/armbian/build/pull/7213
* fxblox-rk1: 更新 vendor 版本，by @igorpecovnik in https://github.com/armbian/build/pull/7480
* Gateway GZ80x: 添加 dtsi 与经电源按钮关机的支持，by @pyavitz in https://github.com/armbian/build/pull/7251
* Gateway GZ80x: `更新到 u-boot-v2024.07`，by @pyavitz in https://github.com/armbian/build/pull/7328
* GHA 条件语法修复，by @igorpecovnik in https://github.com/armbian/build/pull/7423
* GitHub Actions: 添加日志清理器、调整名称、修复批准时的标签，by @igorpecovnik in https://github.com/armbian/build/pull/7434
* Git hub actions: 添加看门狗以重跑一次单元测试并自动欢迎，by @igorpecovnik in https://github.com/armbian/configng/pull/229
* 抽奖：移除否则没有意义的附加标签，by @igorpecovnik in https://github.com/armbian/build/pull/7387
* Gnome 桌面：添加 gvfs-backends 软件包，因为只在这里缺失，by @igorpecovnik in https://github.com/armbian/build/pull/7373
* hack: trixie 丢掉了 software-properties-common 软件包，所以在所有 Debian 发行版中去除它，by @rpardini in https://github.com/armbian/build/pull/7464
* 改进 Armbian 欢迎 MOTD，by @igorpecovnik in https://github.com/armbian/build/pull/7155
* 改进 Armbian 用户态服务并修复 bug，by @igorpecovnik in https://github.com/armbian/build/pull/6840
* 改进：MOTD 更新以包含 IPv6 本地地址，by @SuperKali in https://github.com/armbian/build/pull/7315
* 改进打包流程并将名称改为 armbian-config，by @igorpecovnik in https://github.com/armbian/configng/pull/182
* 在单元测试环境中安装 nc 用于端口测试，by @igorpecovnik in https://github.com/armbian/configng/pull/200
* 安装 netcat-traditional 而非 netcat，by @igorpecovnik in https://github.com/armbian/configng/pull/201
* 引入设备树属性 rockchip,default-link-up 以修复 opi5plus 上的 rtl8125，by @amazingfate in https://github.com/armbian/linux-rockchip/pull/283
* 引入新参数，可在打包前执行脚本，by @igorpecovnik in https://github.com/armbian/configng/pull/214
* 引入 Turing RK1，by @Joshua-Riek in https://github.com/armbian/build/pull/7228
* JetHome: 更新 JetHub D2 支持，by @adeepn in https://github.com/armbian/build/pull/6928
* JSON 清理并调整单元测试，by @igorpecovnik in https://github.com/armbian/configng/pull/207
* KDE wallet: 随 KDE 发行版附带默认禁用的 KDE Wallet，by @igorpecovnik in https://github.com/armbian/build/pull/7302
* 内核 bump：调整损坏的补丁，by @igorpecovnik in https://github.com/armbian/build/pull/7335
* 内核配置维护：用 ./compile rewrite-kernel-config 重写内核配置，by @igorpecovnik in https://github.com/armbian/build/pull/7249
* kernel-debs: kernel-dtb 的 tree 输出显示 3 级目录，这样 overlay 可见，by @rpardini in https://github.com/armbian/build/pull/7238
* kernel-dtb: 同时将板子的 dtb 二进制拷贝到输出，by @rpardini in https://github.com/armbian/build/pull/7163
* kernel: mainline: v6.12-rc4 bump 到 v6.12-rc7，by @rpardini in https://github.com/armbian/build/pull/7466
* 让 rk35xx 与 rockchip-rk3588 家族在 legacy/vendor 分支使用同一启动脚本，by @amazingfate in https://github.com/armbian/build/pull/7288
* 将默认标签限制为 opened、reopened 与 synchronise PR，by @igorpecovnik in https://github.com/armbian/build/pull/7410
* linux-rk35xx-vendor: 启用 `CONFIG_KPROBES`，by @rpardini in https://github.com/armbian/build/pull/7162
* linux-rockchip-rk3588-6.11.config: 启用 `CONFIG_INPUT_PWM_BEEPER=m`，by @rpardini in https://github.com/armbian/build/pull/7167
* main-config: 更新中国镜像地址，by @aiamadeus in https://github.com/armbian/build/pull/7420
* mainline-kernel: 从 v6.11-rc4 bump 到 v6.11-rc7，by @rpardini in https://github.com/armbian/build/pull/7239
* mainline-kernel: bump 到 6.12-rc2，by @rpardini in https://github.com/armbian/build/pull/7366
* mainline-kernel: v6.11 已发布，by @rpardini in https://github.com/armbian/build/pull/7259
* MBa8MPxL: current 内核从 6.6.43 bump 到 6.11.x，by @schmiedelm in https://github.com/armbian/build/pull/7400
* MBa8MPxL: atf 更新到 v2.10，by @schmiedelm in https://github.com/armbian/build/pull/7147
* MBa8MPxL: 使用 nxp WLAN/BT 固件，清理板卡文件，留作 WIP，by @schmiedelm in https://github.com/armbian/build/pull/7324
* media: rockchip: hdmirx: 添加 VIDIOC_G_PARM，by @amazingfate in https://github.com/armbian/linux-rockchip/pull/242
* mesa-vpu: minimal 镜像上不安装 mesa-vpu，by @igorpecovnik in https://github.com/armbian/build/pull/7331
* mesa-vpu: 上游发布新配置文件时修复 dist-upgrade，by @amazingfate in https://github.com/armbian/build/pull/7284
* mesa-vpu: 支持 CLI 构建及桌面，by @rpardini in https://github.com/armbian/build/pull/7318
* mesa-vpu: 使用 debian bookworm-backports 的 mesa，by @amazingfate in https://github.com/armbian/build/pull/7356
* Mesa-vpu: 安装部分我们也需要条件，by @igorpecovnik in https://github.com/armbian/build/pull/7339
* meson64: edge bump 到 6.11（当前为 v6.11-rc7），by @rpardini in https://github.com/armbian/build/pull/7241
* mixtile-edge2: 添加 rk3568 板子（current/edge/vendor），by @rpardini in https://github.com/armbian/build/pull/7285
* 模块组装，by @Tearran in https://github.com/armbian/configng/pull/203
* 模块模板示例 - webmin 的实用场景，by @Tearran in https://github.com/armbian/configng/pull/240
* MOTD: 清理 motd 中的命令列表。一切从 armbian-config 开始，by @igorpecovnik in https://github.com/armbian/build/pull/7449
* MOTD: AP 在运行时显示 hostapd 参数，by @igorpecovnik in https://github.com/armbian/build/pull/7353
* MOTD: 修复启用流量信息时的错误，by @igorpecovnik in https://github.com/armbian/build/pull/7247
* 将板子 Youyeetoo R1 v3 从 WIP 移到 CSC，by @SuperKali in https://github.com/armbian/build/pull/7149
* 将 LicheePi-4A 移到 eos，因为其芯片设计存在安全漏洞。，by @chainsx in https://github.com/armbian/build/pull/7179
* 将维护者更新功能移到 https://github.com/armbian/scripts，by @igorpecovnik in https://github.com/armbian/build/pull/7407
* 将 nanopc t6 与 lts 的支持从 edge 移到 current，by @SuperKali in https://github.com/armbian/build/pull/7476
* nanopi-m6: 默认添加 LCD overlay，by @efectn in https://github.com/armbian/build/pull/7344
* nanopi-m6: 使其成为标准支持，by @efectn in https://github.com/armbian/build/pull/7380
* Nanopi R6: 调整内核构建目标以构建出正确的镜像，by @igorpecovnik in https://github.com/armbian/build/pull/7246
* nanopi-r6s: 标记为受支持，by @igorpecovnik in https://github.com/armbian/build/pull/7244
* 新软件条目：OpenHab，by @igorpecovnik in https://github.com/armbian/configng/pull/230
* Odroid M1: 解决网络速度降低的问题，by @igorpecovnik in https://github.com/armbian/build/pull/7245
* Odroid XU4 内核：移除已弃用的补丁，by @igorpecovnik in https://github.com/armbian/build/pull/7349
* Odroid XU4: 移除已弃用的补丁，by @igorpecovnik in https://github.com/armbian/build/pull/7208
* oneplus-kebab: 禁用 edge 构建，by @amazingfate in https://github.com/armbian/build/pull/7427
* Op5+/HDMI-RX: 在 synopsys hdmir rx 中向 v4l2 暴露 ITC 类型，by @benhoff in https://github.com/armbian/build/pull/7224
* Op5+/HDMI-RX: 修复拔出代码运行时 irq 5v 的误触发，by @benhoff in https://github.com/armbian/build/pull/7212
* opi3b: 修复 vendor 内核下的 mainline uboot，并修复 rk35xx 的 uwe5622 蓝牙，by @amazingfate in https://github.com/armbian/build/pull/7025
* opi5pro: dr_mode 改为 host，by @EvilOlaf in https://github.com/armbian/linux-rockchip/pull/217
* Orange Pi 3B: Edge: 切换到 mainline dts，by @dust-7 in https://github.com/armbian/build/pull/7290
* Orange Pi 3B: 更新板卡配置以支持 v2.1 板子，by @dust-7 in https://github.com/armbian/build/pull/7233
* Orange Pi 3B: Vendor: 通过耳机插孔启用音频，by @dust-7 in https://github.com/armbian/build/pull/7330
* Overlay 管理 - 恢复之前的逻辑，by @igorpecovnik in https://github.com/armbian/configng/pull/256
* Overlay 管理：某处是 OVERLAY_DIR，某处是 OVERLAYDIR，by @igorpecovnik in https://github.com/armbian/build/pull/7351
* patching: `dt` 文件夹中的文件覆盖已存在文件时发出警告（已上游化的 DT），by @rpardini in https://github.com/armbian/build/pull/7271
* 补丁：重构因上游变更而损坏的补丁，by @igorpecovnik in https://github.com/armbian/build/pull/7190
* Phytiumpi: 镜像与测试的默认分支切换到 CURRENT，by @igorpecovnik in https://github.com/armbian/build/pull/7206
* power: supply: 为 NanoPi 板子添加 Simple ADC 电源驱动，by @efectn in https://github.com/armbian/linux-rockchip/pull/261
* prepare-host: trixie 与 sid 不再携带 python3-distutils，by @rpardini in https://github.com/armbian/build/pull/7165
* radxa-aic8800: 移除内核版本检查，by @amazingfate in https://github.com/armbian/build/pull/7283
* Radxa Rock-3a - edge - 添加 GPIO 名称，by @mr-toolcraft in https://github.com/armbian/build/pull/7403
* Radxa rock-3a - edge - 添加禁用调试控制台的 overlay，by @mr-toolcraft in https://github.com/armbian/build/pull/7402
* Radxa Rock-3a - edge - 使用 mainline uboot，by @mr-toolcraft in https://github.com/armbian/build/pull/7401
* radxa-zero2: bump 到 u-boot 2024.07（从 2023.10），by @rpardini in https://github.com/armbian/build/pull/7258
* Radxa Zero 3W/E - edge - 切换到 mainline uboot 2024.10，by @mr-toolcraft in https://github.com/armbian/build/pull/7411
* ramlog: 移除过时的 nocache；fixes #6890，by @alex3d in https://github.com/armbian/build/pull/7378
* Readme: 修复因结构变更而失效的文档链接，by @igorpecovnik in https://github.com/armbian/build/pull/7467
* 将 rk-6.1-rk1 的提交 rebase 到 rk-6.1-rkr3，by @amazingfate in https://github.com/armbian/linux-rockchip/pull/200
* 重构 see_full_list，by @Tearran in https://github.com/armbian/configng/pull/184
* 恢复 tinker edge r dts，by @Tonymac32 in https://github.com/armbian/build/pull/7311
* MBa8MPxL 发布准备，by @schmiedelm in https://github.com/armbian/build/pull/7450
* 移除已弃用的补丁，by @igorpecovnik in https://github.com/armbian/build/pull/7425
* 移除 youyeetoo r1 dts 文件中重复的条目，by @SuperKali in https://github.com/armbian/linux-rockchip/pull/255
* 移除 youyeetoo r1 上的 edge 内核，by @SuperKali in https://github.com/armbian/build/pull/7475
* 移除冗余的 "add Xiaobao-nas" 补丁，by @Tonymac32 in https://github.com/armbian/build/pull/7312
* 从所有用户态变体中移除 wireless tools 依赖，by @igorpecovnik in https://github.com/armbian/build/pull/7314
* RetrOLED CM5: 补充缺失的 Makefile 条目，by @ginkage in https://github.com/armbian/linux-rockchip/pull/280
* RetrOLED CM5: 修复 PWM 风扇频率与显示旋转，by @ginkage in https://github.com/armbian/linux-rockchip/pull/274
* Revert "Move support of nanopc t6 & lts from edge to current"，by @SuperKali in https://github.com/armbian/build/pull/7481
* Revert "PCI: rockchip: dw: remove .link_up() hook from struct dw_pcie…，by @RadxaStephen in https://github.com/armbian/linux-rockchip/pull/221
* Revert "Update odroidxu4-current to 6.6.54"，by @igorpecovnik in https://github.com/armbian/build/pull/7348
* Revert "Update odroidxu4-current to 6.6.59"，by @igorpecovnik in https://github.com/armbian/build/pull/7438
* 审查并重构 Youyeetoo R1 V3 的 DTS 代码，by @SuperKali in https://github.com/armbian/linux-rockchip/pull/238
* RFC: Rock 5B+ edge 内核的初始支持，by @fridtjof in https://github.com/armbian/build/pull/7457
* rk3318-box: 在 uboot 中启用 usb3 端口，by @alex3d in https://github.com/armbian/build/pull/7253
* rk3318-box: 修复 u-boot 中自更新到 v2024.07 以来损坏的 usb2 功能，by @alex3d in https://github.com/armbian/build/pull/7235
* rk3318: 在 u-boot 中启用 rng-seed 填充，by @alex3d in https://github.com/armbian/build/pull/7364
* rk3576: 使用 boot.scr 而非 extlinux，by @amazingfate in https://github.com/armbian/build/pull/7426
* RK3588: 添加 580 编码，by @benhoff in https://github.com/armbian/build/pull/7298
* Rk3588: edge 与 current bump 到 6.12，by @amazingfate in https://github.com/armbian/build/pull/7455
* Rock-5c 添加 asound.state 文件以修复麦克风与声音问题，by @schwar3kat in https://github.com/armbian/build/pull/7361
* rockchip64-6.10: 将所有补丁 rebase/重写到 v6.10.10，by @rpardini in https://github.com/armbian/build/pull/7237
* [rockchip64] 为显示面板添加 tm16xx led 驱动，by @paolosabatino in https://github.com/armbian/build/pull/7338
* rockchip64-edge: bump 到 6.12，by @amazingfate in https://github.com/armbian/build/pull/7447
* rockchip64: 启用 i2c-gpio bitbang 驱动，by @paolosabatino in https://github.com/armbian/build/pull/7334
* rockchip64: 修复 tm16xx led 驱动 eager led 设置时的崩溃转储，by @paolosabatino in https://github.com/armbian/build/pull/7462
* rockchip64: 让 rockchip64 可在 VM 中启动，by @alex3d in https://github.com/armbian/build/pull/7392
* Rockchip64: 移除破坏编译的已弃用补丁，by @igorpecovnik in https://github.com/armbian/build/pull/7180
* [rockchip64] 从补丁中移除已 mainline 的 hunk，by @paolosabatino in https://github.com/armbian/build/pull/7333
* rockchip64/uboot: 增大 rng-seed 尺寸以满足现代 linux 的需要，by @alex3d in https://github.com/armbian/build/pull/7365
* Rockchip armhf: 从补丁中移除已上游化的代码部分，by @igorpecovnik in https://github.com/armbian/build/pull/7478
* [rockchip] 提供 dtb overlay 以启用 rk3288 的 pwm 节点，by @paolosabatino in https://github.com/armbian/build/pull/7369
* rockchip: 移除在 Tinkerboard 上破坏 7 英寸 HDMI 显示器的补丁，by @paolosabatino in https://github.com/armbian/build/pull/7479
* rockchip-rk3588/6.11: 回溯 Marcin Juszkiewicz 的 "FriendlyELEC NanoPC-T6 improvements" v6 系列，以修复 NanoPC T6 的非 LTS 与拆分 LTS 版本，by @rpardini in https://github.com/armbian/build/pull/7272
* rockchip-rk3588-6.11: bump 到 v6.11-rc7；手动 rebase `0001-general-add-overlay-support.patch`，by @rpardini in https://github.com/armbian/build/pull/7240
* rockchip-rk3588: current edge: 添加 pwm 风扇控制 overlay，by @alexl83 in https://github.com/armbian/build/pull/7137
* rockchip-rk3588-current: 内核更新到 6.11，by @efectn in https://github.com/armbian/build/pull/7326
* rockchip-rk3588: 启用 CONFIG_NETKIT 内核选项，by @mschirrmeister in https://github.com/armbian/build/pull/7385
* rockchip-rk3588: fanctrl overlay: 修复设备树的 `<&fan>` 别名，by @alexl83 in https://github.com/armbian/build/pull/7151
* rockchip-rk3588: 修复 edge 与 current 上 armsom-sige7 的 hdmi 显示，by @amazingfate in https://github.com/armbian/build/pull/7243
* rockchip-rk3588 / legacy: bump 到 5.10-rkr8（5.10.209），by @rpardini in https://github.com/armbian/build/pull/7319
* rockchip-rk3588: orangepi5-plus current、edge: u-boot: bump 到 mainline 2024.10-rc3，by @alexl83 in https://github.com/armbian/build/pull/7136
* rockchip-rk3588: 使用来自 rockchip64 的 rkvdec2 补丁，by @amazingfate in https://github.com/armbian/build/pull/7429
* rockchip-rk3588 / vendor: 添加 CONFIG_RC_CORE 与所有 IR 遥控模块，by @rpardini in https://github.com/armbian/build/pull/7320
* rockchip-rk3588-vendor: 启用 CONFIG_NANOPI_ADC_POWER，by @efectn in https://github.com/armbian/build/pull/7357
* Rockchip vendor: 在 Rockchip 内核中启用若干选项，by @igorpecovnik in https://github.com/armbian/build/pull/7300
* Rockpis 家族，by @brentr in https://github.com/armbian/build/pull/7382
* rockpro64: u-boot bump 到 2024.07；制作花哨配置；修复已上游化，去掉二进制大小限制，by @rpardini in https://github.com/armbian/build/pull/7161
* rockpro64: u-boot: 修补 u-boot 的 dtsi 以启用 otg 端口的 UMS/Gadget 能力，by @rpardini in https://github.com/armbian/build/pull/7231
* rootfs 缓存：更新 github cli 密钥后需要重建 rootfs 缓存，by @igorpecovnik in https://github.com/armbian/build/pull/7215
* rootfs: 从 GHA 流水线与 CLI 构建 rootfs 时都不使用 Armbian 仓库；fixes #7123，by @rpardini in https://github.com/armbian/build/pull/7313
* rtc: rockchip: dts disable 检查添加其他变体，by @pykpkg47 in https://github.com/armbian/linux-rockchip/pull/230
* s4t7: 添加 panfrost 驱动，by @viraniac in https://github.com/armbian/build/pull/7248
* 简化 sudo 检查，要求始终提供。，by @Tearran in https://github.com/armbian/configng/pull/183
* sm8250-current: 更新到 6.11，by @amazingfate in https://github.com/armbian/build/pull/7277
* sm8250: 因上游变更禁用损坏的补丁，by @igorpecovnik in https://github.com/armbian/build/pull/7424
* 软件条目：添加 Uptime Kuma，自托管监控工具，by @igorpecovnik in https://github.com/armbian/configng/pull/237
* 更多 Panthor 修复，by @ginkage in https://github.com/armbian/linux-rockchip/pull/210
* spacemit: opensbi、u-boot、内核 legacy: 为 v1.0.15 更新，by @The-going in https://github.com/armbian/build/pull/7350
* 将已安装扩展与镜像厂商列表存入镜像而非 BSP，by @igorpecovnik in https://github.com/armbian/build/pull/7182
* 向 /etc/armbian-release 存储两个额外变量，by @igorpecovnik in https://github.com/armbian/build/pull/7156
* sunxi-6.10: 添加 armbian 补丁，by @The-going in https://github.com/armbian/build/pull/7127
* Sunxi-6.11: 修复 EDGE 的一个损坏软件包，by @The-going in https://github.com/armbian/build/pull/7474
* sunxi-6.11 EDGE 切换到 v6.11，by @The-going in https://github.com/armbian/build/pull/7289
* sunxi 6.11: 内核版本切换到 v6.11.2，重新提取补丁，by @The-going in https://github.com/armbian/build/pull/7352
* sunxi 6.11: 切换到 v6.11.6，修复 h616、h618 的温度接口 bug，by @The-going in https://github.com/armbian/build/pull/7442
* 支持 CherryBa M1 板子，by @IsMrX in https://github.com/armbian/build/pull/7226
* Luckfox Core3566 支持，by @buldo in https://github.com/armbian/build/pull/7354
* 与 6.12-rc2 同步 drm/panthor 与 drm/sched，by @ginkage in https://github.com/armbian/linux-rockchip/pull/264
* systemd-networkd: ipv6 默认 DUIDType=link-layer；经 networkd.conf.d，by @rpardini in https://github.com/armbian/build/pull/7232
* thinkpad-x13s: 从 -rc5 bump 到 jhovold 的 `wip/sc8280xp-6.11`（最终版），by @rpardini in https://github.com/armbian/build/pull/7260
* thinkpad-x13s: bump 到 jhovold 的 wip/sc8280xp-6.11-rc5；用户态修复，by @rpardini in https://github.com/armbian/build/pull/7164
* thinkpad-x13s: bump 到 jhovold 的 wip/sc8280xp-6.12-rc2，by @rpardini in https://github.com/armbian/build/pull/7367
* thinkpad-x13s: bump 到 jhovold 的 wip/sc8280xp-6.12-rc4，by @rpardini in https://github.com/armbian/build/pull/7465
* tqma-current 与 xfce：修复，by @schmiedelm in https://github.com/armbian/build/pull/7405
* u-boot-sunxi: 修复 bananapim3 板子从 eMMC 加载，by @The-going in https://github.com/armbian/build/pull/7252
* Ubuntu Focal: 从 EOS 改为 CSC 以生成 base-files，by @igorpecovnik in https://github.com/armbian/build/pull/7309
* uefi-* / edge: bump 到 6.12；重构 arm64 Phytium stmmac acpi 补丁，by @rpardini in https://github.com/armbian/build/pull/7368
* 单元测试 bug 修复 - PR 上逐个检查测试时会损坏，by @igorpecovnik in https://github.com/armbian/configng/pull/199
* 更新 docs.yml 以纠正 json 名称，by @Tearran in https://github.com/armbian/configng/pull/213
* 更新 GitHub CLI GPG 密钥，by @williammartin in https://github.com/armbian/build/pull/7192
* 更新 linux-uefi-arm64-edge.config，by @bmilde in https://github.com/armbian/build/pull/7419
* 将 odroidxu4-current 更新到 6.6.51，by @belegdol in https://github.com/armbian/build/pull/7230
* 将 odroidxu4-current 更新到 6.6.54，by @belegdol in https://github.com/armbian/build/pull/7340
* 将 odroidxu4-current 更新到 6.6.59，by @belegdol in https://github.com/armbian/build/pull/7435
* 从上游更新 radxa 5 itx，by @SuperKali in https://github.com/armbian/linux-rockchip/pull/263
* 用户态：添加关于只读 rootfs 特性的信息，by @igorpecovnik in https://github.com/armbian/build/pull/7218
* 用户态：从 server 软件包基础中移除 System Activity Reporter（SAR），by @igorpecovnik in https://github.com/armbian/build/pull/7203
* `用户态` 将 armbian-config 切换到新一代。，by @igorpecovnik in https://github.com/armbian/build/pull/7189
* `用户态`：MOTD 与首次登录的 UX 变更，by @igorpecovnik in https://github.com/armbian/build/pull/7174
* UX bug 修复：首次运行时若用户态不受支持则显示一些警告，by @igorpecovnik in https://github.com/armbian/build/pull/7431
* UX: motd 与 armbian-install 的外观改进，by @igorpecovnik in https://github.com/armbian/build/pull/7264
* VIM1S: 默认使用 panfrost，by @viraniac in https://github.com/armbian/build/pull/7329
* WIP: 驱动中的一些修复，by @SuperKali in https://github.com/armbian/linux-rockchip/pull/248
* WIP: arch: arm64 board: youyeetoo r1 v3 添加重写的 dts 代码。，by @SuperKali in https://github.com/armbian/linux-rockchip/pull/223
* 无线驱动：移除适用于旧内核的 8822BS 驱动，by @igorpecovnik in https://github.com/armbian/build/pull/7390
* 无线驱动：rtw88: 移除补丁中已弃用的部分，by @igorpecovnik in https://github.com/armbian/build/pull/7219
* X96Q LPDDR3 改进，by @sicXnull in https://github.com/armbian/build/pull/7276
* xiaomi-elish 6.11 修复，by @amazingfate in https://github.com/armbian/build/pull/7359
* ZSH: 将函数从 JSON 移到独立模块，by @igorpecovnik in https://github.com/armbian/configng/pull/224

## v24.8.4 (2024-10-12)

* 为 Radxa Rock 5C、Nanopi M6 重新制作镜像

## v24.8.3 (2024-09-13)

* 为 Radxa Rock 5 ITX、Rockpi E、Odroid M1、Nanopi R6S 重新制作镜像

## v24.8.1 (2024-08-31)

* [为 hdmi 输出添加音频支持（meson），by @kernelzru](https://github.com/armbian/build/pull/6730)
* [临时禁用损坏的构建配置，by @igorpecovnik](https://github.com/armbian/build/pull/6733)
* [Odroid XU4: 移除已弃用的补丁，by @igorpecovnik](https://github.com/armbian/build/pull/6732)
* [RK3588 edge 内核：添加 Linux 6.10 支持 + 引入稳定的 `current` 分支（6.8），by @ColorfulRhino](https://github.com/armbian/build/pull/6699)
* [rk3588: 添加板子 NanoPi R6C，by @ColorfulRhino](https://github.com/armbian/build/pull/6738)
* [为 edge 内核重新添加一些 Khadas Edge 2 补丁，by @efectn](https://github.com/armbian/build/pull/6737)
* [更新 JetHome JetHub D2 支持，by @adeepn](https://github.com/armbian/build/pull/6736)
* [rockchip-rk3588 6.8.y: nanopct6: 添加 NanoPC T6 SPI Flash（v6.8.y 版本），by @rpardini](https://github.com/armbian/build/pull/6735)
* [rockchip64/rk3318-box: 将栈从基址进一步上移以容纳更大的 uboot 镜像，by @alex3d](https://github.com/armbian/build/pull/6731)
* [RK3588 edge: 添加 H.264 解码器支持，by @ColorfulRhino](https://github.com/armbian/build/pull/6734)
* [GH Actions: 修复 "Desktop" 类别的自动标签器，并添加 "Patches" 与 "Documentation" 类别，by @ColorfulRhino](https://github.com/armbian/build/pull/67)
* [extlinux: 添加 DEFAULT_OVERLAYS 支持，by @efectn](https://github.com/armbian/build/pull/6744)
* [在基于 Gnome 的桌面上禁用 autosuspend，by @igorpecovnik](https://github.com/armbian/build/pull/6742)
* [actions: 修复 actions/labeler labeler.yml 中的拼写错误，by @ColorfulRhino](https://github.com/armbian/build/pull/6745)
* [cli: 修复 DEFAULT_OVERLAYS 数组，by @ColorfulRhino](https://github.com/armbian/build/pull/6746)
* [khadas-edge2: 重命名 audios，by @efectn](https://github.com/armbian/build/pull/6750)
* [修复 uboot 2024.01/2024.04 从 btrfs 文件系统启动，by @alex3d](https://github.com/armbian/build/pull/6748)
* [rockchip-rk3588-edge: 修复 rk3588 的 vepu，by @amazingfate](https://github.com/armbian/build/pull/6752)
* [board: orangepi-5-plus: 为 edge 内核添加 mainline U-Boot，by @ColorfulRhino](https://github.com/armbian/build/pull/6719)
* [khadas-edge2: 镜像中加入 vendor uboot，by @igorpecovnik](https://github.com/armbian/build/pull/6754)
* [board: nanopi-r6s: 为 pmic 添加 system-power-controller，by @ColorfulRhino](https://github.com/armbian/build/pull/6755)
* [kernel: mainline: 6.10-rc3 bump 到 6.10-rc4，by @ColorfulRhino](https://github.com/armbian/build/pull/6753)
* [Sm8250 6.9，by @amazingfate](https://github.com/armbian/build/pull/6727)
* [添加基于 rk3399 的 SBC Leez P710 支持，by @andyshrk](https://github.com/armbian/build/pull/6749)
* [Debian buster: 禁用不存在的 backports 仓库，by @igorpecovnik](https://github.com/armbian/build/pull/6758)
* [packages: 在所有镜像上启用 bash-completion，by @ColorfulRhino](https://github.com/armbian/build/pull/6759)
* [station-m2: 使用 Raxda u-boot 2024.01，by @chainsx](https://github.com/armbian/build/pull/6760)
* [actions: 通过检查子目录修复自动标签器，by @ColorfulRhino](https://github.com/armbian/build/pull/6764)
* [aic8800: 更新固件包 URL，by @RadxaYuntian](https://github.com/armbian/build/pull/6768)
* [将 Network Manager 相关内容移入扩展，by @igorpecovnik](https://github.com/armbian/build/pull/6756)
* [fix armbian-leds-state-save.sh:，by @alexl83](https://github.com/armbian/build/pull/6765)
* [为 lckfb taishanpi 添加社区支持，by @chainsx](https://github.com/armbian/build/pull/6767)
* [Deboostrap: 切换到最后一个已知可用的标签，by @igorpecovnik](https://github.com/armbian/build/pull/6775)
* [i3-wm: 移除冲突的用户态软件包，by @igorpecovnik](https://github.com/armbian/build/pull/6776)
* [partitioning: 修复 loop 设备分配上的竞争条件，by @alex3d](https://github.com/armbian/build/pull/6729)
* [rockchip-rk3588: edge: 添加 rkvdec2 支持，by @amazingfate](https://github.com/armbian/build/pull/6777)
* [Rootfs 缓存一遍又一遍地重复生成，by @igorpecovnik](https://github.com/armbian/build/pull/6778)
* [将 device-tree-compiler 加入 bsp-cli 的 debian 依赖，by @alexl83](https://github.com/armbian/build/pull/6779)
* [运行 shellfmt 补全代码，by @igorpecovnik](https://github.com/armbian/build/pull/6782)
* [Networking: 为扩展设置正确的钩子位置，by @igorpecovnik](https://github.com/armbian/build/pull/6780)
* [ext: fs-cryptroot-support: 不要滥用 `add_host_dependencies`，by @rpardini](https://github.com/armbian/build/pull/6785)
* [rockchip-rk3588 6.8/610: 添加 `i2c8-m2` overlay，by @rpardini](https://github.com/armbian/build/pull/6784)
* [rk3588: 为部分板子启用 `current` 内核分支，by @ColorfulRhino](https://github.com/armbian/build/pull/6740)
* [添加 orangepi5-plus UART overlays，by @alexl83](https://github.com/armbian/build/pull/6787)
* [networking: main-config: 引入 `NETWORKING_STACK` 以控制网络扩展；允许 "none"；修复拼写，by @rpardini](https://github.com/armbian/build/pull/6786)
* [Helios64: 移到受支持章节，by @igorpecovnik](https://github.com/armbian/build/pull/6789)
* [phytium-embedded: 添加 bpf_syscall 支持，by @chainsx](https://github.com/armbian/build/pull/6788)
* [仅在 systemd-networkd（minimal 镜像）上使用 random-mac，by @igorpecovnik](https://github.com/armbian/build/pull/6783)
* [Rockcchip RK3588: 重命名 overlay 后缀以匹配实际，by @igorpecovnik](https://github.com/armbian/build/pull/6791)
* [distro: trixie: 将 riscv64 加入受支持架构，by @ColorfulRhino](https://github.com/armbian/build/pull/6793)
* [Revert "distro: trixie: Add riscv64 to supported architectures"，by @ColorfulRhino](https://github.com/armbian/build/pull/6794)
* [kernel: mainline: 6.10-rc4 bump 到 6.10-rc5，by @ColorfulRhino](https://github.com/armbian/build/pull/6792)
* [cli: 添加命令 "dts-check" 以校验 dts 文件并整体改进板卡与补丁开发（重新提交），by @ColorfulRhino](https://github.com/armbian/bu)
* [tools: shellfmt 从 3.6.0 更新到 3.8.0，by @ColorfulRhino](https://github.com/armbian/build/pull/6795)
* [actions: 否定检查使用 "all-globs" 而非 "any-glob"，by @ColorfulRhino](https://github.com/armbian/build/pull/6796)
* [修复 aml-s9xx-box bsp-cli 软件包升级，by @SteeManMI](https://github.com/armbian/build/pull/6797)
* [DTS-check: Python 库构建有问题，暂时禁用，by @igorpecovnik](https://github.com/armbian/build/pull/6798)
* [修复 `dts-check` 命令，部分 Python 软件包改用 Pip 而非 APT，by @ColorfulRhino](https://github.com/armbian/build/pull/6799)
* [bootscript: 移除已弃用的启动参数 "swapaccount=1"，by @ColorfulRhino](https://github.com/armbian/build/pull/6705)
* [Odroid M1: 添加网络规则以重命名默认名称，by @igorpecovnik](https://github.com/armbian/build/pull/6757)
* [为自动标签器添加新的 "BSP" 与 "GitHub" 标签，by @ColorfulRhino](https://github.com/armbian/build/pull/6805)
* [rk3588: bump 默认 blobs（DDR:1.16、BL31:1.45）；从使用这些版本的板子移除板卡专属 blobs，by @rpardini](https://github.com/armbian/build/pull/6810)
* [fix: partitioning: 在 1.47+ e2fsprogs 主机上为 ext4 文件系统禁用 `orphan_file`（`FEATURE_C12`），by @rpardini](https://github.com/armbian/build/pull/6809)
* [aml-s9xx-box: 移除 u-boot 并更新生成的 extlinux.conf，by @SteeManMI](https://github.com/armbian/build/pull/6803)
* [GitHub: 改进 issue 模板，添加用于项目管理的 `Task` 模板，by @ColorfulRhino](https://github.com/armbian/build/pull/6813)
* [station-m2: 更新 u-boot 补丁，by @chainsx](https://github.com/armbian/build/pull/6812)
* [kde-neon: Jammy 使用 Neon 的 "user" 仓库，并恢复其 `csc` 状态，by @rpardini](https://github.com/armbian/build/pull/6808)
* [actions: labeler: 移除 `#` 前缀以修复标签颜色，by @ColorfulRhino](https://github.com/armbian/build/pull/6807)
* [将板卡专属配置（Odroid C1）移出家族配置，by @ColorfulRhino](https://github.com/armbian/build/pull/6801)
* [移除 haveged 以节省空间与资源，by @alexl83](https://github.com/armbian/build/pull/6781)
* [别让全新 checkout 时的错误信息刷屏用户，by @viraniac](https://github.com/armbian/build/pull/6814)
* [BPI-CM4: bluetooth: `fw version 0xb5d66dcb`，by @pyavitz](https://github.com/armbian/build/pull/6816)
* [将 odroidxu4-current 更新到 6.6.36，by @belegdol](https://github.com/armbian/build/pull/6815)
* [Odroid XU4: 移除已弃用的补丁，by @igorpecovnik](https://github.com/armbian/build/pull/6825)
* [在 README 中添加 Matrix，by @EvilOlaf](https://github.com/armbian/build/pull/6826)
* [extensions/radxa-aic8800: 修复 sdio 的 aic8800_dkms_file_name，by @andyshrk](https://github.com/armbian/build/pull/6827)
* [Bump RK3528、RK3566 与 RK3568 的默认启动 blobs，并在 NanoPi R5C 上使用，by @ColorfulRhino](https://github.com/armbian/build/pull/6822)
* [armbianmonitor `-u`：合理化 paste 服务器重试，使用 ANSI dmesg，by @rpardini](https://github.com/armbian/build/pull/6836)
* [cli: uboot: 编译 U-Boot 的环境中加入 PYTHONPATH，by @ColorfulRhino](https://github.com/armbian/build/pull/6819)
* [将 `media` 板子并入 `rockchip64` 家族，by @ColorfulRhino](https://github.com/armbian/build/pull/6834)
* [清理：移除旧的 torrents，by @ColorfulRhino](https://github.com/armbian/build/pull/6829)
* [清理：移除原 `BOARDFAMILY` `rk322x`（现已并入 `rockchip` 家族）的残留，by @ColorfulRhino](https://github.com/armbian/build/pull/6832)
* [odroidm1/orangepi3b: 使用默认（更新的）blobs；重写补丁；-rc u-boot bump 到正式版，by @rpardini](https://github.com/armbian/build/pull/6837)
* [清理：清理 `packages/extras-buildpkgs` 中的残留，by @ColorfulRhino](https://github.com/armbian/build/pull/6830)
* [清理：移除一些残留的内核补丁文件夹，by @ColorfulRhino](https://github.com/armbian/build/pull/6831)
* [radxa-zero3: 从 linux-rockchip#for-next 选取 DT 并使用 Kwiboo 的 24.07 u-boot 添加 `edge` 分支（6.9.y），by @rpardini](https://github.com/armbian/build/pull/6842)
* [u-boot: 为 make 调用添加 HOME 环境变量，避免旧版 u-boot 的 binman/Python 问题，by @rpardini](https://github.com/armbian/build/pull/6845)
* [rockchip: 修复 rk322x-box uboot 启动顺序，by @paolosabatino](https://github.com/armbian/build/pull/6844)
* [处理与 `firstlogin 脚本中的无线` 相关的两个问题，by @igorpecovnik](https://github.com/armbian/build/pull/6823)
* [移除严重过时的 OrangepiZero2 legacy 内核，by @igorpecovnik](https://github.com/armbian/build/pull/6854)
* [v3: 添加新 RISCV 家族 "SpacemiT" 与板子 BananaPi F3，by @ColorfulRhino](https://github.com/armbian/build/pull/6850)
* [修复 btrfs 与 xfs 扩容，by @Ratio2](https://github.com/armbian/build/pull/6846)
* [aml-s9xx-box: bsp-cli 哈希修复，by @rpardini](https://github.com/armbian/build/pull/6839)
* [sunxi-current 与 sunxi64 bump 到最新标签，by @EvilOlaf](https://github.com/armbian/build/pull/6861)
* [改进 fs-cryptroot-support.sh，by @alexl83](https://github.com/armbian/build/pull/6858)
* [build(deps): setuptools 从 70.1.1 bump 到 70.2.0，by @dependabot](https://github.com/armbian/build/pull/6856)
* [nanopi-r5s: bump blobs 并增强 UMS/otg/bootorder 的 u-boot，by @rpardini](https://github.com/armbian/build/pull/6833)
* [更新 recore 板子的支持，by @eliasbakken](https://github.com/armbian/build/pull/6859)
* [修复 Recore 的语法并补充缺失的板级变量，by @igorpecovnik](https://github.com/armbian/build/pull/6863)
* [rootfs: 添加注释以强制重建 rootfs，by @rpardini](https://github.com/armbian/build/pull/6864)
* [测试自动化 - 调整内核测试目标。，by @igorpecovnik](https://github.com/armbian/build/pull/6865)
* [修复 Khadas Edge 2 uboot 构建，by @efectn](https://github.com/armbian/build/pull/6868)
* [将 recore dts 补丁加入 series.conf 以便应用，by @eliasbakken](https://github.com/armbian/build/pull/6866)
* [bsp-cli/bsp-desktop: 哈希修复，by @rpardini](https://github.com/armbian/build/pull/6838)
* [修复与构建 U-Boot 相关的若干问题，by @ColorfulRhino](https://github.com/armbian/build/pull/6867)
* [rk322x-box 与 rk3318-box bump 到 u-boot v2024.07-rc5，by @paolosabatino](https://github.com/armbian/build/pull/6855)
* [fix: firefly-itx-3588j 启动失败，以及音频输出，by @SeeleVolleri](https://github.com/armbian/build/pull/6849)
* [u-boot: 用 `pipetty` 替代 `unbuffer`，by @rpardini](https://github.com/armbian/build/pull/6873)
* [清除 `s5p6818` 板卡家族，by @ColorfulRhino](https://github.com/armbian/build/pull/6869)
* [git: git_ensure_safe_directory(): 使用环境变量而非修改配置，by @rpardini](https://github.com/armbian/build/pull/6870)
* [Spacemit: 使用与已知可用镜像相同的内核配置，by @igorpecovnik](https://github.com/armbian/build/pull/6875)
* [更新 JetHub 板子支持，by @adeepn](https://github.com/armbian/build/pull/6876)
* [下一批 U-Boot 编译修复，by @ColorfulRhino](https://github.com/armbian/build/pull/6877)
* [修复 Orange Pi 5/5 Plus 上的 uboot 编译问题，by @efectn](https://github.com/armbian/build/pull/6878)
* [撤销对 git-safe 文件夹问题的尝试，by @igorpecovnik](https://github.com/armbian/build/pull/6882)
* [测试自动化 - 优化目标上的测试，by @igorpecovnik](https://github.com/armbian/build/pull/6883)
* [mixtile-blade3: 使用默认 blobs 并将 vendor u-boot bump 到 `next-dev-v2024.03`，by @rpardini](https://github.com/armbian/build/pull/6872)
* [mekotronics: rk3588: u-boot: 借用补丁修复较新 gcc 上的构建，by @rpardini](https://github.com/armbian/build/pull/6871)
* [将 OPi5/5B/5 Plus 的 uboot 移到 Radxa git 树，by @efectn](https://github.com/armbian/build/pull/6884)
* [rk35xx: 从板卡配置中移除 `legacy` 内核目标，by @ColorfulRhino](https://github.com/armbian/build/pull/6881)
* [rockpi-s: 移除 `legacy` 内核 4.4 支持，by @ColorfulRhino](https://github.com/armbian/build/pull/6879)
* [Armbian-install: 添加擦除目标位置的选项，by @igorpecovnik](https://github.com/armbian/build/pull/6828)
* [允许在 CI 中但不在 GitHub actions 中传入 docker login，by @adeepn](https://github.com/armbian/build/pull/6702)
* [调整 Rockpi S 补丁以对齐上游变更，by @igorpecovnik](https://github.com/armbian/build/pull/6886)
* [RTW88: 6.6: upstream wireless: `fixups`，by @pyavitz](https://github.com/armbian/build/pull/6888)
* [Allwinner: legacy 6.1.y 设为最后已知的构建标签，by @igorpecovnik](https://github.com/armbian/build/pull/6889)
* [添加新板子 radxa-e52c，by @amazingfate](https://github.com/armbian/build/pull/6891)
* [Bananapi M5: u-boot bump 到 v2024.07 正式版，by @igorpecovnik](https://github.com/armbian/build/pull/6900)
* [u-boot: 在 CONFIG_LOCALVERSION 中嵌入 armbian 产物版本，by @rpardini](https://github.com/armbian/build/pull/6898)
* [odroidm1: bump 到 u-boot v2024.07；用钩子替换 defconfig 补丁，by @rpardini](https://github.com/armbian/build/pull/6897)
* [rk3288 tinkerboard bump 到 uboot v2024.07，by @paolosabatino](https://github.com/armbian/build/pull/6895)
* [将 `NETWORKING_STACK` 移入主配置，并为 Trixie 添加 armhf 支持，by @ColorfulRhino](https://github.com/armbian/build/pull/6911)
* [多块板子：u-boot 从 v2024.07-rcX bump 到 v2024.07 正式版，by @rpardini](https://github.com/armbian/build/pull/6899)
* [美化 `shellfmt` 并将板卡配置加入格式化列表，by @ColorfulRhino](https://github.com/armbian/build/pull/6910)
* [thinkpad-x13s: bump 到 jhovold 的 `wip/sc8280xp-6.10-rc6`；将 fprintd 加回 Trixie；修复，by @rpardini](https://github.com/armbian/build/pull/6913)
* [mixtile-blade3: u-boot: 加入 rockchip-rk3588 的默认 `u-boot-radxa-rk35xx` 方案，by @rpardini](https://github.com/armbian/build/pull/6915)
* [nanopi-r6s: 使用 mainline U-Boot，by @ColorfulRhino](https://github.com/armbian/build/pull/6908)
* [mekotronics: u-boot: 加入 rockchip-rk3588 的默认 `u-boot-radxa-rk35xx` 方案，by @rpardini](https://github.com/armbian/build/pull/6916)
* [Trixie: 移除/替换缺失的软件包，by @igorpecovnik](https://github.com/armbian/build/pull/6917)
* [build(deps): actions/upload-artifact 从 4.3.3 bump 到 4.3.4，by @dependabot](https://github.com/armbian/build/pull/6918)
* [partitioning: 将 btrfs 与 ext4 的 `commit` 挂载选项降到 120，by @ColorfulRhino](https://github.com/armbian/build/pull/6919)
* [sunxi-6.1: 切换到 tag:v6.1.97，重新提取修正过的补丁，by @The-going](https://github.com/armbian/build/pull/6893)
* [修改 fine3399 的 PWM 风扇温度控制策略，将风扇转速调低，by @Lemon1151](https://github.com/armbian/build/pull/6843)
* [mt7623: `legacy` 4.19 bump 到 `current` 6.6 内核，by @ColorfulRhino](https://github.com/armbian/build/pull/6902)
* [nanopi-r5s: u-boot: preboot 中 pci 枚举；禁用 armbian-led-state，by @rpardini](https://github.com/armbian/build/pull/6896)
* [wifi: rtl8852bs: 修复 rockchip 上的构建，by @amazingfate](https://github.com/armbian/build/pull/6926)
* [修复 armbian-firstrun 服务启动时未被禁用。，by @adeepn](https://github.com/armbian/build/pull/6930)
* [为 dockershell 容器添加 MKNOD 能力，by @JohnTheCoolingFan](https://github.com/armbian/build/pull/6927)
* [改进 Actions UI，为所有工作流引入 Actions 运行名称，by @ColorfulRhino](https://github.com/armbian/build/pull/6925)
* [Inovato Quadra: 启用正确的 PIN 以让 wifi 工作，by @igorpecovnik](https://github.com/armbian/build/pull/6892)
* [Spacemit-k1 / Banananpi F3: 调整 u-boot 补丁，by @igorpecovnik](https://github.com/armbian/build/pull/6931)
* [thinkpad-x13s: bump 到 jhovold 的 `wip/sc8280xp-6.10-rc7`，by @rpardini](https://github.com/armbian/build/pull/6934)
* [mainline-kernel: bump 到 `6.10-rc7`，by @rpardini](https://github.com/armbian/build/pull/6935)
* [wifi: rtl8852bs: 按家族而非按板子添加驱动，by @amazingfate](https://github.com/armbian/build/pull/6932)
* [桌面：用正确的软件包替换缺失的软件包，by @igorpecovnik](https://github.com/armbian/build/pull/6939)
* [firstlogin: 空格合法时对值加引号，by @jkt628](https://github.com/armbian/build/pull/6942)
* [rockchip-rk35xx-vendor 将 rtw89_8852be 启用为模块，by @alexl83](https://github.com/armbian/build/pull/6947)
* [sunxi-6.1: 反转提交 75317a0，修复无法加载内核的真实原因，by @The-going](https://github.com/armbian/build/pull/6945)
* [BananaPi CM4/M2S: `Bump u-boot to v2024.07`，by @pyavitz](https://github.com/armbian/build/pull/6943)
* [u-boot: 2024.07: 修复从 btrfs 启动，by @alex3d](https://github.com/armbian/build/pull/6946)
* [将 teres-i 移入受支持，by @Kreyren](https://github.com/armbian/build/pull/6948)
* [添加 Libre Computer Alta 与 Solitude，by @Tonymac32](https://github.com/armbian/build/pull/6952)
* [SpacemiT: BananaPi F3: U-Boot: 使用 TAG 并添加 SCRIPT 支持。，by @pyavitz](https://github.com/armbian/build/pull/6953)
* [SpacemiT: BananaPi F3: `update to BL v1.0.8`，by @pyavitz](https://github.com/armbian/build/pull/6954)
* [cli: uboot: 将 `uboot_cflags` 变量移到首次使用之前，by @ColorfulRhino](https://github.com/armbian/build/pull/6960)
* [actions: forked-helper: 不要转义多行字符串，by @ColorfulRhino](https://github.com/armbian/build/pull/6961)
* [Trixie: 从 Budgie 桌面移除不存在的软件包，by @igorpecovnik](https://github.com/armbian/build/pull/6959)
* [SpacemiT: Legacy: 无线 RTL8852BS: `Fixups`，by @pyavitz](https://github.com/armbian/build/pull/6957)
* [VIM1S/4: u-boot 跟随 Khadas 的分支，by @viraniac](https://github.com/armbian/build/pull/6955)
* [添加定制的 GHCR_MIRROR_ADDRESS 支持，by @amazingfate](https://github.com/armbian/build/pull/6951)
* [actions: 创建工作流经自动 PR 更新 shell 工具，by @ColorfulRhino](https://github.com/armbian/build/pull/6922)
* [extensions: 在扩展日志方面建立一些一致性，by @ColorfulRhino](https://github.com/armbian/build/pull/6920)
* [rk35xx-vendor: bump 到最新 sdk 发布 rkr3，by @amazingfate](https://github.com/armbian/build/pull/6853)
* [JetHome: 更新 bsp: 修复 jethub-init 以支持 /etc/defaults，by @adeepn](https://github.com/armbian/build/pull/6970)
* [为 rk35xx 与 armsom sige5 添加 rk3576 支持，by @amazingfate](https://github.com/armbian/build/pull/6554)
* [为 Retro Lite CM5 启用声音与电池，by @ginkage](https://github.com/armbian/build/pull/6971)
* [在 `lib/functions/general/shellcheck.sh` 中将 koalaman/shellcheck 从 0.9.0 bump 到 0.10.0，by @github-actions](https://github.com/armbian/build/pull/6963)
* [build(deps): setuptools 从 70.2.0 bump 到 70.3.0，by @dependabot](https://github.com/armbian/build/pull/6950)
* [在 `lib/functions/general/oci-oras.sh` 中将 oras-project/oras 从 0.16.0 bump 到 1.2.0，by @github-actions](https://github.com/armbian/build/pull/6964)
* [在 `lib/functions/general/bat-cat.sh` 中将 sharkdp/bat 从 0.23.0 bump 到 0.24.0，by @github-actions](https://github.com/armbian/build/pull/6965)
* [为 Retro Lite CM5 添加板卡配置，by @ginkage](https://github.com/armbian/build/pull/6972)
* [oci-oras: 修复 ORAS > 1.x，因为它现在要求设置 `HOME`（修复 `download-artifact`），by @rpardini](https://github.com/armbian/build/pull/6976)
* [mesa-vpu: 使用 kisak mesa ppa 而非 oibaf，by @amazingfate](https://github.com/armbian/build/pull/6979)
* [utils-dpkgdeb: 由于 https://github.com/armbian/build/pull/6964（ORAS 变更）强制重建所有产物，by @rpardini](https://github.com/armbian/build/pull/6977)
* [由于 Git 无法访问，临时将 TI 构建目标移到 EOS，by @igorpecovnik](https://github.com/armbian/build/pull/6981)
* [紧急：rk3399 启动的热修复，by @paolosabatino](https://github.com/armbian/build/pull/6982)
* [rockchip64 edge 内核 bump 到 6.10，by @paolosabatino](https://github.com/armbian/build/pull/6980)
* [rockchip: edge 内核 bump 到 6.10，by @paolosabatino](https://github.com/armbian/build/pull/6975)
* [修复 rtl8189fs WiFi 驱动，by @schwar3kat](https://github.com/armbian/build/pull/6984)
* [将 odroidxu4-current 更新到 6.6.41，by @belegdol](https://github.com/armbian/build/pull/6985)
* [build(deps): setuptools 从 70.3.0 bump 到 71.1.0，by @dependabot](https://github.com/armbian/build/pull/6983)
* [为 rk3588 添加 linux 6-10 的 HDMI-rx，by @benhoff](https://github.com/armbian/build/pull/6986)
* [SpacemiT: `write_uboot_platform`: eMMC 支持，by @pyavitz](https://github.com/armbian/build/pull/6958)
* [修复 rk3568-roc-pc，by @chainsx](https://github.com/armbian/build/pull/6992)
* [修复 Tinker-edge-r 的 HDMI 4K bug，by @ARC-MX](https://github.com/armbian/build/pull/6991)
* [修复 Docker 容器内无网络，by @igorpecovnik](https://github.com/armbian/build/pull/6990)
* [添加新板子 armsom-aim7-io，by @amazingfate](https://github.com/armbian/build/pull/6987)
* [仓库管理：重构以提高可靠性与速度，by @igorpecovnik](https://github.com/armbian/build/pull/6924)
* [添加新板子 RK3328 Heltec HT-M2808，by @sicXnull](https://github.com/armbian/build/pull/6989)
* [mesa-vpu: 为 bookworm panthor 驱动从 obs 安装回溯的 mesa，by @amazingfate](https://github.com/armbian/build/pull/6994)
* [表彰常规贡献者 - 添加特殊 PR 标签，by @igorpecovnik](https://github.com/armbian/build/pull/6997)
* [UEFI x86 与 arm64: EDGE 内核 bump 到 6.10.y，by @igorpecovnik](https://github.com/armbian/build/pull/6996)
* [Debian: 在 Trixe / Bookworm 上放弃 Budgie 支持。，by @igorpecovnik](https://github.com/armbian/build/pull/7001)
* [rockchip64-edge: 为 rk356x 添加 rkvdec2，by @amazingfate](https://github.com/armbian/build/pull/6804)
* [将 Retro Lite CM5 切回 legacy U-Boot，by @ginkage](https://github.com/armbian/build/pull/7004)
* [mesa-vpu: 安装 chromium 软件包而非 chromium-browser，by @efectn](https://github.com/armbian/build/pull/7005)
* [扩展 mesa-vpu 以默认加载未打补丁的 Chromium，by @igorpecovnik](https://github.com/armbian/build/pull/6657)
* [sun55iw3-syterkit: 更新内核配置，by @chainsx](https://github.com/armbian/build/pull/7003)
* [Meson64 edge 到 6.10，by @SteeManMI](https://github.com/armbian/build/pull/7000)
* [kernel: meson-s4t7: 更新配置以匹配最新 fenix 变更，by @viraniac](https://github.com/armbian/build/pull/7013)
* [将 odroidxu4-current 更新到 6.6.43，by @belegdol](https://github.com/armbian/build/pull/7014)
* [thinkpad-x13s: bump 到 jhovold 的 6.10（从 -rc7），by @rpardini](https://github.com/armbian/build/pull/7016)
* [更新 sunxi-6.6，切换到 v6.6.43，by @The-going](https://github.com/armbian/build/pull/6887)
* [build(deps): setuptools 从 71.1.0 bump 到 72.1.0，by @dependabot](https://github.com/armbian/build/pull/7009)
* [build(deps): ossf/scorecard-action 从 2.3.3 bump 到 2.4.0，by @dependabot](https://github.com/armbian/build/pull/7008)
* [调整损坏或已被上游采用的补丁，by @igorpecovnik](https://github.com/armbian/build/pull/7022)
* [将板卡配置 h96-max 更新到 mainline u-boot，by @hqnicolas](https://github.com/armbian/build/pull/7021)
* [仓库管理：base-files 被放到了错误的仓库键下，by @igorpecovnik](https://github.com/armbian/build/pull/7019)
* [config: rk35xx: vendor: 启用 CONFIG_NVMEM_ROCKCHIP_OTP，by @amazingfate](https://github.com/armbian/build/pull/7024)
* [外观修复：不显示不存在的仓库键，by @igorpecovnik](https://github.com/armbian/build/pull/7023)
* [为 Nanaopi R6S 系列设置固定 MAC 地址，by @igorpecovnik](https://github.com/armbian/build/pull/7028)
* [bsp: armbian-install: 修复 eMMC 与 SD 卡设备的搜索，by @The-going](https://github.com/armbian/build/pull/7017)
* [移动 meson edge 6.10，by @SteeManMI](https://github.com/armbian/build/pull/7010)
* [Armsom5 - 切换到 vendor 分支并添加 BOARD_MAINTAINER 字段以抑制警告，by @igorpecovnik](https://github.com/armbian/build/pull/7026)
* [重新启用 KDE Neon Jammy 构建，by @igorpecovnik](https://github.com/armbian/build/pull/7031)
* [Meson 6.10: 调整补丁以对齐上游变更，by @igorpecovnik](https://github.com/armbian/build/pull/7034)
* [Marvell mvebu EDGE 家族 bump 到 6.10.y，by @igorpecovnik](https://github.com/armbian/build/pull/7029)
* [将最新的 Linux Mint 版本 Virginia 与 Wilma 加入受支持主机。，by @schwar3kat](https://github.com/armbian/build/pull/7033)
* [MBa8MPxL 修复与更新，by @tq-schmiedel](https://github.com/armbian/build/pull/7036)
* [build(deps): actions/upload-artifact 从 4.3.4 bump 到 4.3.5，by @dependabot](https://github.com/armbian/build/pull/7040)
* [Odroid XU4: EDGE 内核 bump 到 6.10.y，by @igorpecovnik](https://github.com/armbian/build/pull/7039)
* [Udoo 与 Cubox: imx6: EDGE 内核 bump 到 6.10.y，by @igorpecovnik](https://github.com/armbian/build/pull/7038)
* [RaspberryPi: EDGE 内核 bump 到 6.10.y，by @igorpecovnik](https://github.com/armbian/build/pull/7037)
* [改进分区，为根文件系统设置正确的分区类型 UUID，by @ColorfulRhino](https://github.com/armbian/build/pull/6923)
* [MBa8MPxL: 重构 uboot 补丁，by @tq-schmiedel](https://github.com/armbian/build/pull/7044)
* [澄清参与抽奖的标签 - 代码补全，所有作者都算，by @igorpecovnik](https://github.com/armbian/build/pull/7035)
* [Odroid XU4: 移除 CURRENT 分支上已弃用的补丁，by @igorpecovnik](https://github.com/armbian/build/pull/7050)
* [uboot: rk3576: 添加补丁以启用 tf 卡启动，by @amazingfate](https://github.com/armbian/build/pull/7049)
* [nanopi-r5c: 启用 KASLR（current|edge），by @alexl83](https://github.com/armbian/build/pull/7047)
* [orangepi5-plus: 修补 u-boot 2024.07 以支持 KASLR，by @alexl83](https://github.com/armbian/build/pull/7046)
* [orangepi5: 修复 SPI flash 启动，by @efectn](https://github.com/armbian/build/pull/7053)
* [sunxi-6.9: 添加 megous 补丁并将 EDGE 切换到 tag:v6.9.12，by @The-going](https://github.com/armbian/build/pull/6941)
* [为 orangepi5-plus u-boot 添加通用 2024.07 补丁，by @alexl83](https://github.com/armbian/build/pull/7057)
* [nanopi-r5c: 添加通用 u-boot 2024.07 补丁，by @alexl83](https://github.com/armbian/build/pull/7056)
* [将 PR 与合并摘要发送到主聊天，by @EvilOlaf](https://github.com/armbian/build/pull/7060)
* [BigTreeTech CB1 上游化，by @JohnTheCoolingFan](https://github.com/armbian/build/pull/6656)
* [对最新内核中拉起的无效 led 禁用状态保存，by @alexl83](https://github.com/armbian/build/pull/7062)
* [修复 armbian-firmware-full 软件包构建。，by @h-s-c](https://github.com/armbian/build/pull/7045)
* [BigTreeTech CB1: current: 启用 IR 接收器，by @JohnTheCoolingFan](https://github.com/armbian/build/pull/7066)
* [Allwinner legacy 与 current - bump 到最新版本，by @igorpecovnik](https://github.com/armbian/build/pull/7027)
* [修复 tinker-edgr-r 板子 GPU bug，drivers:regulator:fan53555:添加新芯片 id，by @ARC-MX](https://github.com/armbian/build/pull/6998)
* [链接到实际的 pr 而非无引用的提交，by @EvilOlaf](https://github.com/armbian/build/pull/7067)
* [Discord: 修复 pr 被多次公告，by @EvilOlaf](https://github.com/armbian/build/pull/7070)
* [RaspberryPi: 为 legacy 与 current 重写内核配置，by @igorpecovnik](https://github.com/armbian/build/pull/7068)
* [UEFI 内核：为 legacy - current - edge 重写内核配置，by @igorpecovnik](https://github.com/armbian/build/pull/7069)
* [为 Rock 3C 变体添加 aic8800 驱动，by @Zokhoi](https://github.com/armbian/build/pull/6672)
* [防止在 fork 中运行公告脚本，by @igorpecovnik](https://github.com/armbian/build/pull/7073)
* [fix firefly itx3588j u-boot 补丁未应用，by @SeeleVolleri](https://github.com/armbian/build/pull/7063)
* [aic8800 DKMS 驱动：修复使用扩展时的逻辑，by @igorpecovnik](https://github.com/armbian/build/pull/7074)
* [build(deps): actions/upload-artifact 从 4.3.5 bump 到 4.3.6，by @dependabot](https://github.com/armbian/build/pull/7072)
* [build(deps): pyyaml 从 6.0.1 bump 到 6.0.2，by @dependabot](https://github.com/armbian/build/pull/7071)
* [尝试修复面向所有贡献者的 pr 公告，by @EvilOlaf](https://github.com/armbian/build/pull/7081)
* [添加板子 Alfred Smart Gateway GZ80X，by @pyavitz](https://github.com/armbian/build/pull/7058)
* [JetHome: 将模块黑名单放入相应板子的板卡配置，by @adeepn](https://github.com/armbian/build/pull/7076)
* [Gateway GZ80X: `use actual u-boot.bin`，by @pyavitz](https://github.com/armbian/build/pull/7085)
* [JetHome: 修复 JetHub D2 的 uboot 补丁集，by @adeepn](https://github.com/armbian/build/pull/7084)
* [meson64: 刷新 `drv-spi-spidev-remove-warnings.patch`，by @alexl83](https://github.com/armbian/build/pull/7089)
* [JetHome: 更新 JetHub D2 dts，by @adeepn](https://github.com/armbian/build/pull/7092)
* [rockchip64: 刷新 `drv-spi-spidev-remove-warnings.patch`，by @alexl83](https://github.com/armbian/build/pull/7088)
* [支持用 Clang/LLVM 编译内核，by @Randl](https://github.com/armbian/build/pull/7086)
* [rockchip64: 启用 `CONFIG_SECURITY_DMESG_RESTRICT` 内核选项，by @alexl83](https://github.com/armbian/build/pull/7080)
* [JetHome: 更新 JetHub 设备预装软件包列表，by @adeepn](https://github.com/armbian/build/pull/7093)
* [RFC: 为 u-boot v2024.07 正式版提供 KASLR 支持，by @alexl83](https://github.com/armbian/build/pull/7078)
* [内核构建将 KBUILD 改为 `build@armbian`，by @ColorfulRhino](https://github.com/armbian/build/pull/6909)
* [rootfs: 添加注释以强制重建 rootfs，by @igorpecovnik](https://github.com/armbian/build/pull/7097)
* [Mesa 扩展：调整软件包降级引起的 KDE 相关问题，by @igorpecovnik](https://github.com/armbian/build/pull/7098)
* [sunxi 6.10: 添加 megous 补丁，by @The-going](https://github.com/armbian/build/pull/7095)
* [rockchip-rk3588: `edge` 内核从 6.10 bump 到 6.11-rc，`current` 从 6.8 bump 到 6.10，by @efectn](https://github.com/armbian/build/pull/7015)
* [修复 rk3588 vendor 与 legacy 内核上的 ps4 手柄及克隆产品，by @monkaBlyat](https://github.com/armbian/build/pull/7096)
* [actions: forked-helper: 仅在设置了 secret 时运行并简化工作流，by @ColorfulRhino](https://github.com/armbian/build/pull/7094)
* [修复容器启动前无 loop 设备时 docker 中的 loop 设备搜索，by @JohnTheCoolingFan](https://github.com/armbian/build/pull/7090)
* [build-framework: 切换到下一个 VERSION 并更新主 README，by @igorpecovnik](https://github.com/armbian/build/pull/7083)
* [rockchip-rk3588: 启用 `CONFIG_SECURITY_DMESG_RESTRICT` 内核选项，by @alexl83](https://github.com/armbian/build/pull/7079)
* [KDE Neon: hack 只需在 Ubuntu Noble / Oracular 上实现，by @igorpecovnik](https://github.com/armbian/build/pull/7104)
* [Revert "Temporally move TI build targets to EOS as Git is out of reach"，by @igorpecovnik](https://github.com/armbian/build/pull/7105)
* [Release: 板卡状态检查与调整，by @igorpecovnik](https://github.com/armbian/build/pull/7103)
* [添加板子 X96Q TV Box LPDDR3 H313，by @sicXnull](https://github.com/armbian/build/pull/7101)
* [Discord 公告：仅在设置了 "Needs review" 标签时推送，by @igorpecovnik](https://github.com/armbian/build/pull/7075)
* [WIP: 为 Youyeetoo R1 V3 添加初始支持，by @SuperKali](https://github.com/armbian/build/pull/7108)
* [构建自动化：更新许多板子的内核测试目标，by @igorpecovnik](https://github.com/armbian/build/pull/7116)
* [构建自动化：调整其余板子的测试目标，by @igorpecovnik](https://github.com/armbian/build/pull/7117)
* [cli: packages: 使用 iputils-ping 而非 inetutils-ping，by @amazingfate](https://github.com/armbian/build/pull/7118)
* [rockchip-rk3588: current: 为 Radxa Rock-5B 添加 `rfkill-bt` 设备节点，by @alexl83](https://github.com/armbian/build/pull/7114)
* [BananaPi M2S: `remove fan control`，by @pyavitz](https://github.com/armbian/build/pull/7119)
* [Gateway AM-GZ80x: `Re-brand as Amper & update u-boot to v2024.04`，by @pyavitz](https://github.com/armbian/build/pull/7113)
* [将 odroidxu4-current 更新到 6.6.47，by @belegdol](https://github.com/armbian/build/pull/7111)
* [rk3588: 内核从 6.11-rc3 bump 到 6.11-rc4，by @ColorfulRhino](https://github.com/armbian/build/pull/7109)
* [为 D1 添加 OpenSBI 编译，by @Randl](https://github.com/armbian/build/pull/7077)
* [Debian Trixie Cinnamon: 移除已弃用的软件包，by @igorpecovnik](https://github.com/armbian/build/pull/7120)
* [框架：生成 rootfs 缓存期间禁用 armbian 仓库，by @igorpecovnik](https://github.com/armbian/build/pull/7123)
* [build(deps): setuptools 从 72.1.0 bump 到 72.2.0，by @dependabot](https://github.com/armbian/build/pull/7107)
* [框架：用自定义参数扩展软件包安装函数，by @igorpecovnik](https://github.com/armbian/build/pull/7124)
* [将 MESA 扩展修复扩展到 Jammy 用户态，by @igorpecovnik](https://github.com/armbian/build/pull/7125)
* [框架：bump tmpfs 大小，因为我们要超了，by @igorpecovnik](https://github.com/armbian/build/pull/7126)
* [Mesa 修复仅适用于 armhf 与 arm64。调整中，by @igorpecovnik](https://github.com/armbian/build/pull/7128)
* [仓库管理：添加配置驱动的 BSP 软件包修改，by @igorpecovnik](https://github.com/armbian/build/pull/7129)
* [板卡配置 ayn-odin2 临时禁用损坏的构建，by @igorpecovnik](https://github.com/armbian/build/pull/7134)
* [改进冻结机制与 README，by @igorpecovnik](https://github.com/armbian/build/pull/7133)

## v24.5.5 (2024-25-7)

* 重新制作 Bananapi M7、Khadas Edge 2、Orangepi 5、Orangepi 5 Plus 镜像
* 将 rk35xx-vendor（6.1.75）与 rk35xx-edge（6.10.y）内核送入 stable 仓库

## v24.5.4 (2024-21-7)

* 重新制作 Radxa ROCK5 ITX 镜像
* 重新制作 Olimex Teres 镜像，因为原先的已损坏
* 将 sunxi64-current 内核送入 stable 仓库
* 将 rk35xx-vendor 内核送入 stable 仓库

## v24.5.3 (2024-01-7)

* 重新制作 Helios64，因为板子已移入受支持
* 将 rockchip64-current 内核送入 stable 仓库

## v24.5.2 (2024-18-6)

* 重新制作 [Khadas Edge 2 镜像](https://www.armbian.com/khadas-edge-2/)，因为 6.1.y 缺少 3D / 视频加速支持
* 重新制作 Orangepi 5 plus 镜像，因为缺少对 32GB 变体的支持
* 用新的 minimal 镜像与 KDE Neon 桌面重新制作 Odroid M1 镜像
* 添加 Orangepi 5 Pro 镜像

## v24.5.1 (2024-25-5)

### 关闭的项目

* [AR-1759](https://armbian.atlassian.net/browse/AR-1759) 改进 Khadas 支持
* [AR-1988](https://armbian.atlassian.net/browse/AR-1988) 解决 Rockchip 补丁维护噩梦
* [AR-2087](https://armbian.atlassian.net/browse/AR-2087) 添加冻结 git 资源的功能
* [AR-2095](https://armbian.atlassian.net/browse/AR-2095) 改进 Radxa Rock S 0 的支持并测试 USB 与以太网
* [AR-2100](https://armbian.atlassian.net/browse/AR-2100) 为 Armbian Jammy 添加 KDE Neon 桌面
* [AR-2144](https://armbian.atlassian.net/browse/AR-2144) 添加 Orange Pi 5 Pro 支持
* [AR-2145](https://armbian.atlassian.net/browse/AR-2145) 为 6.1 添加 mainline Panthor 驱动
* [AR-2148](https://armbian.atlassian.net/browse/AR-2148) 为 vendor 内核 5.10 与 6.1 添加板子 Bananapi M7
* [AR-2153](https://armbian.atlassian.net/browse/AR-2153) 添加板子 FriendlyElec CM3588 NAS
* [AR-2156](https://armbian.atlassian.net/browse/AR-2156) 添加 Radxa ROCK 5 ITX 支持
* [AR-2158](https://armbian.atlassian.net/browse/AR-2158) 添加板子 Radxa Zero 3 并带 overlays
* [AR-2171](https://armbian.atlassian.net/browse/AR-2171) 丢弃 DEBUG\_KERNEL/DEBUG\_INFO 禁用项；为所有内核强制 EXPERT=y 并恢复 CONFIG\_GPIO\_SYSFS=y
* [AR-2172](https://armbian.atlassian.net/browse/AR-2172) meson edge 更新到 6.8 内核
* [AR-2173](https://armbian.atlassian.net/browse/AR-2173) 更改 APT 仓库的更新方式
* [AR-2174](https://armbian.atlassian.net/browse/AR-2174) Thinkpad-x13s: 丢弃 steev 的内核，切换到 jhovold 的 wip/sc8280xp-6.9
* [AR-2178](https://armbian.atlassian.net/browse/AR-2178) 修复 Odroid C1 的 u-boot 构建 \+ 修复 Odroid C1 上的板载 usb hub
* [AR-2179](https://armbian.atlassian.net/browse/AR-2179) Phytium\_embedded: 从 phytium 仓库更新内核配置
* [AR-2180](https://armbian.atlassian.net/browse/AR-2180) Rockchip-rk3308-current: sakura pi rk3308b 添加内核 6.6 与 6.8 支持
* [AR-2185](https://armbian.atlassian.net/browse/AR-2185) odroidxu4-current 内核切换到 6.6
* [AR-2186](https://armbian.atlassian.net/browse/AR-2186) VIM1S/VIM4: 允许在 arm64 平台上构建
* [AR-2187](https://armbian.atlassian.net/browse/AR-2187) VIM1S/VIM4: 添加 emmc \+ NVME/USB 启动支持
* [AR-2196](https://armbian.atlassian.net/browse/AR-2196) CLI: 添加命令 "dts-check" 以校验 dts 文件并整体改进板卡与补丁开发
* [AR-2197](https://armbian.atlassian.net/browse/AR-2197) 添加 allwinner T527 Avaota-A1 支持
* [AR-2203](https://armbian.atlassian.net/browse/AR-2203) Rockchip-rk3308-current: 添加 sakura pi rk3308b 支持
* [AR-2208](https://armbian.atlassian.net/browse/AR-2208) 更新 sm8250: 内核添加 current 与 edge 分支，并更新 Odin2: 添加内核更新钩子脚本
* [AR-2212](https://armbian.atlassian.net/browse/AR-2212) H96-TVbox-rk3566 板卡点亮
* [AR-2215](https://armbian.atlassian.net/browse/AR-2215) 在 Khadas Edge 2 上启用 vendor 内核分支
* [AR-2216](https://armbian.atlassian.net/browse/AR-2216) arm64: swiotlb: 若不需要 ZONE\_DMA 弹跳则减小默认大小
* [AR-2218](https://armbian.atlassian.net/browse/AR-2218) FriendlyElec CM3588-NAS: 设备树修复与改进
* [AR-2222](https://armbian.atlassian.net/browse/AR-2222) Rock-5b: 将 edge \(仅\) 移到 mainline/Kwiboo u-boot 2024.04
* [AR-2226](https://armbian.atlassian.net/browse/AR-2226) FriendlyElec CM3588 NAS: 添加 mainline 内核支持
* [AR-2227](https://armbian.atlassian.net/browse/AR-2227) mekotronics: mainline u-boot \(next/Kwiboo rk3xxx-2024.04、generic-rk3588\_defconfig\)
* [AR-2229](https://armbian.atlassian.net/browse/AR-2229) rk3588: vendor-boogie-panthor
* [AR-2230](https://armbian.atlassian.net/browse/AR-2230) rockchip-rk3588: 现在是 vendor boogie panthor 时间 \(实验性\)
* [AR-2235](https://armbian.atlassian.net/browse/AR-2235) meson64 edge 从 6.7 bump 到 6.8
* [AR-2246](https://armbian.atlassian.net/browse/AR-2246) 添加 Radxa ZERO 3E/3W 支持
* [AR-2250](https://armbian.atlassian.net/browse/AR-2250) Rock 4C\+: 更新并清理启动配置
* [AR-2265](https://armbian.atlassian.net/browse/AR-2265) cli: rewrite-<uboot,kernel>-patches: 只重写需要 rebase 的补丁
* [AR-2267](https://armbian.atlassian.net/browse/AR-2267) 添加 SK-AM68 板子支持
* [AR-2270](https://armbian.atlassian.net/browse/AR-2270) rk35xx/rockchip-rk3588: vendor: 切换到 armbian/linux-rockchip#rk-6.1-rkr1
* [AR-2274](https://armbian.atlassian.net/browse/AR-2274) 添加 tqma8mpxl 板子支持
* [AR-2276](https://armbian.atlassian.net/browse/AR-2276) cli: 引入 rewrite-uboot-patches cli 命令，用法与内核的类似
* [AR-2281](https://armbian.atlassian.net/browse/AR-2281) 添加 csc hinlink h6xk 板子
* [AR-2282](https://armbian.atlassian.net/browse/AR-2282) 内核：为 rk35xx/rk3588/rockchip64/uefi/wsl 启用 \*NVMe-over-TCP\*
* [AR-2289](https://armbian.atlassian.net/browse/AR-2289) qemu-uefi-x86: 面向虚拟化环境的新板子，支持串口控制台、内核启动消息
* [AR-2290](https://armbian.atlassian.net/browse/AR-2290) cli: 引入 kernel-dtb cli 命令，仅构建 DTB，并输出完整预处理后的 dts 源码
* [AR-2291](https://armbian.atlassian.net/browse/AR-2291) cli: 引入 inventory-boards cli 命令，希望实现无痛且有用的每板一行 CSV 输出
* [AR-2292](https://armbian.atlassian.net/browse/AR-2292) 添加板子：FriendlyElec CM3588 NAS
* [AR-2293](https://armbian.atlassian.net/browse/AR-2293) 为新 6.1-rkr1 BSP vendor 内核添加 vendor 分支，5.10-rkr6 BSP vendor 内核保留 legacy
* [AR-2294](https://armbian.atlassian.net/browse/AR-2294) Phytium-embedded: 添加 4Gb Phytium Pi 支持
* [AR-2295](https://armbian.atlassian.net/browse/AR-2295) Rockchip RK3588-edge: 针对 v6.8-rc6 重写内核补丁与配置
* [AR-2297](https://armbian.atlassian.net/browse/AR-2297) 重构自动 armbian-firstlogin
* [AR-2299](https://armbian.atlassian.net/browse/AR-2299) 为板子 BananaPi M4 Zero 开发构建配置
* [AR-2301](https://armbian.atlassian.net/browse/AR-2301) 开发并添加 Ayn Odin2 构建配置
* [AR-2307](https://armbian.atlassian.net/browse/AR-2307) Thinkpad-x13s: bump 到 steev 的 6.7.y；启用 noble 用户态；alsa-ucm-conf hack bump 到 master
* [AR-2308](https://armbian.atlassian.net/browse/AR-2308) Debootstrap: Ubuntu/Debian debootstrap 使用最新 git 而非主机安装的
* [AR-2322](https://armbian.atlassian.net/browse/AR-2322) 为 \(patched\) aarch64 Chromium 开发 PPA
* [AR-2327](https://armbian.atlassian.net/browse/AR-2327) 添加基于 RK3588 的 Cool PI CM5 EVB 支持

### 关闭的任务

* [AR-2043](https://armbian.atlassian.net/browse/AR-2043) armbian-install 应执行 rsync --one-file-system
* [AR-2057](https://armbian.atlassian.net/browse/AR-2057) 在 mvebu 的内核配置中启用 DRBD
* [AR-2077](https://armbian.atlassian.net/browse/AR-2077) Orangepi 5: 更新内存 blobs
* [AR-2079](https://armbian.atlassian.net/browse/AR-2079) 启用 ssdm 自动登录并应用主题
* [AR-2092](https://armbian.atlassian.net/browse/AR-2092) 移除不受支持发布版本的仓库
* [AR-2096](https://armbian.atlassian.net/browse/AR-2096) rockchip 32 位的 USB Gadget 模式
* [AR-2101](https://armbian.atlassian.net/browse/AR-2101) 清理桌面软件包
* [AR-2102](https://armbian.atlassian.net/browse/AR-2102) 调整文档的 pull request 模板
* [AR-2103](https://armbian.atlassian.net/browse/AR-2103) 在 x86 上禁用自动启用 Nvidia 专有驱动
* [AR-2105](https://armbian.atlassian.net/browse/AR-2105) Rockchip 启动脚本：\`Failed to load '...-fixup.scr'\` 与 \`Unknown command 'kaslrseed'\`
* [AR-2110](https://armbian.atlassian.net/browse/AR-2110) 为内核 6.8 修复 rtl8723cs
* [AR-2111](https://armbian.atlassian.net/browse/AR-2111) rockchip edge 内核 bump 到 6.8
* [AR-2112](https://armbian.atlassian.net/browse/AR-2112) rockchip64 edge 内核 bump 到 6.8
* [AR-2131](https://armbian.atlassian.net/browse/AR-2131) EOS 发行版 \(例如 focal\) 构建失败
* [AR-2132](https://armbian.atlassian.net/browse/AR-2132) 在 check\_loop\_device 处失败：设备节点不存在且 \`$LOOP=\`
* [AR-2135](https://armbian.atlassian.net/browse/AR-2135) 将 Firefly station M2 移到 RK35xx 家族
* [AR-2136](https://armbian.atlassian.net/browse/AR-2136) 从 Radxa 仓库同步 Rock 5 ITX
* [AR-2137](https://armbian.atlassian.net/browse/AR-2137) 清理并合并 OPi5 Plus 设备树 
* [AR-2138](https://armbian.atlassian.net/browse/AR-2138) 为 6.1 添加 Orange Pi 5 Pro 支持 
* [AR-2139](https://armbian.atlassian.net/browse/AR-2139) 为 6.1 添加 armsom sige1 支持
* [AR-2140](https://armbian.atlassian.net/browse/AR-2140) 为 6.1 添加 Radxa Rock 5c 支持
* [AR-2141](https://armbian.atlassian.net/browse/AR-2141) 为所有核心添加 dynamic-power-coefficient 属性
* [AR-2142](https://armbian.atlassian.net/browse/AR-2142) 通过添加缺失的提交将 Panthor 与 drm-misc-next 同步
* [AR-2146](https://armbian.atlassian.net/browse/AR-2146) RKNPU 驱动升级到 0.9.6
* [AR-2147](https://armbian.atlassian.net/browse/AR-2147) 清理 Khadas edge 2 设备树
* [AR-2149](https://armbian.atlassian.net/browse/AR-2149) rk3528 的 HDMI 声音使用 simple-audio-card
* [AR-2151](https://armbian.atlassian.net/browse/AR-2151) 从 Radxa 3.4 分支携带一些 CM5 相关提交
* [AR-2152](https://armbian.atlassian.net/browse/AR-2152) 为 hinlink h66k 补充缺失的 led gpio
* [AR-2155](https://armbian.atlassian.net/browse/AR-2155) 为 Station M3 添加 cooling-maps 与 pwm-fan 支持
* [AR-2159](https://armbian.atlassian.net/browse/AR-2159) 允许 FFmpeg 从 HDMI 输入捕获
* [AR-2160](https://armbian.atlassian.net/browse/AR-2160) 为 Rockchip 多媒体扩展添加 Ubuntu Noble 支持
* [AR-2161](https://armbian.atlassian.net/browse/AR-2161) CM3588 NAS 切换到 kwiboo uboot
* [AR-2162](https://armbian.atlassian.net/browse/AR-2162) 将 Ubuntu Noble 声明为受支持的构建目标
* [AR-2164](https://armbian.atlassian.net/browse/AR-2164) Rockchip rk3588 edge: 添加 Hantro G1 VDPU 与 RGA2
* [AR-2165](https://armbian.atlassian.net/browse/AR-2165) Rockchip RK3588 EDGE: 从 vendor 内核添加通用 pwm overlays
* [AR-2166](https://armbian.atlassian.net/browse/AR-2166) rk35xx: 丢弃 vendor-boogie-panthor BRANCH；它已并入 vendor
* [AR-2167](https://armbian.atlassian.net/browse/AR-2167) 多块板子：板卡文件语法/缺失变量的修复 \(修复 JSON matrix prepare
* [AR-2168](https://armbian.atlassian.net/browse/AR-2168) VIM1S/VIM4: 初始化视频固件符号链接
* [AR-2169](https://armbian.atlassian.net/browse/AR-2169) oibaf 与 v4l2 扩展仅在桌面使用
* [AR-2170](https://armbian.atlassian.net/browse/AR-2170) 在 distro-specific.sh 中将 sid 与 unstable 视为同义词
* [AR-2175](https://armbian.atlassian.net/browse/AR-2175) 添加最新的 Ubuntu 开发分支 Oracular
* [AR-2176](https://armbian.atlassian.net/browse/AR-2176) Armsom rk3588 板子：使用 radxa 的新 uboot
* [AR-2177](https://armbian.atlassian.net/browse/AR-2177) Phytium\_embedded: 更新 phytium u-boot 二进制
* [AR-2182](https://armbian.atlassian.net/browse/AR-2182) 在 rk3588 edge 内核构建中启用 android binder，以支持 anbox 或 waydroid 等 android 容器
* [AR-2190](https://armbian.atlassian.net/browse/AR-2190) Rockchip: rk322x u-boot bump 到 v2024.01 并支持 HDMI
* [AR-2191](https://armbian.atlassian.net/browse/AR-2191) Radxa u-boot 切换到更新的分支
* [AR-2192](https://armbian.atlassian.net/browse/AR-2192) Odroidn2: u-boot: 修复 eMMC 稳定性
* [AR-2198](https://armbian.atlassian.net/browse/AR-2198) Rockchip64: 清理 rk3318-box hdmi 补丁
* [AR-2199](https://armbian.atlassian.net/browse/AR-2199) 为 phytium-embedded 添加 current 内核支持
* [AR-2201](https://armbian.atlassian.net/browse/AR-2201) 板子：h96 rk3566 HDMI 声音与音频修复
* [AR-2202](https://armbian.atlassian.net/browse/AR-2202) Odin2 使用定制 ABL，从 TF 卡启动
* [AR-2204](https://armbian.atlassian.net/browse/AR-2204) H96-tvbox-3566 设备树修复与改进：wifi 修复、Led 与 IR 启用
* [AR-2206](https://armbian.atlassian.net/browse/AR-2206) rk35xx-vendor: 启用 panthor gpu 驱动
* [AR-2207](https://armbian.atlassian.net/browse/AR-2207) Rockchip64: rk3318-box uboot bump 到 v2024.01
* [AR-2209](https://armbian.atlassian.net/browse/AR-2209) 拼写：Fosstodon 是实例，Mastodon 是所用软件。
* [AR-2210](https://armbian.atlassian.net/browse/AR-2210) Rockchip64-edge: 为 orangepi rk3399 添加 pcie 支持
* [AR-2214](https://armbian.atlassian.net/browse/AR-2214) Rockchip-rk3588-edge: opi5b: 添加 pcie wifi 支持 
* [AR-2217](https://armbian.atlassian.net/browse/AR-2217) rockchip-rk3588-edge: opi5: 修复 typec 并添加 GPU 支持
* [AR-2219](https://armbian.atlassian.net/browse/AR-2219) 从所有发行版解锁 Code 与 Thunderbird
* [AR-2223](https://armbian.atlassian.net/browse/AR-2223) 添加 bluedevil 以支持蓝牙
* [AR-2231](https://armbian.atlassian.net/browse/AR-2231) rockchip: 为 rock3c 重写 dts
* [AR-2233](https://armbian.atlassian.net/browse/AR-2233) DE: KDE: 添加软件包 kscreen
* [AR-2236](https://armbian.atlassian.net/browse/AR-2236) Rockpro64: u-boot bump 到 v2024.04-rc4；使用 binman 生成的二进制
* [AR-2237](https://armbian.atlassian.net/browse/AR-2237) 修复 meson-s4t7 的内核编译，因 Khadas vendor common\_drivers 在未启用 DEBUG 时无法工作
* [AR-2238](https://armbian.atlassian.net/browse/AR-2238) 修复强制内核选项并使 kernel-config 与 rewrite-kernel-config 一致
* [AR-2239](https://armbian.atlassian.net/browse/AR-2239) Rockchip RK3588 edge: 为 armsom-sige7、rock 5a 与 h88k 启用节点
* [AR-2240](https://armbian.atlassian.net/browse/AR-2240) armsom-sige7: 添加 ap6275p wifi 支持
* [AR-2241](https://armbian.atlassian.net/browse/AR-2241) Rockchip-rk3588-edge: 刷新 cpufreq 补丁并为 Edge2 添加自动风扇控制
* [AR-2242](https://armbian.atlassian.net/browse/AR-2242) GH Actions: 美化内核加固分析
* [AR-2243](https://armbian.atlassian.net/browse/AR-2243) Khadas-vim3l/khadas-vim3: 在 u-boot 中启用网络命令
* [AR-2244](https://armbian.atlassian.net/browse/AR-2244) Rockchip-rk3588-edge: khadas-edge2: 添加 GPU 支持并改进显示模式
* [AR-2245](https://armbian.atlassian.net/browse/AR-2245) 构建脚本：配置：检查 ROOTFS\_TYPE 是否被构建主机支持
* [AR-2247](https://armbian.atlassian.net/browse/AR-2247) 构建内核软件包时创建 linux-libc-dev
* [AR-2248](https://armbian.atlassian.net/browse/AR-2248) bsp-cli: 将 BOOT\_SOC 纳入 /etc/armbian-release 与 bsp-cli 哈希
* [AR-2255](https://armbian.atlassian.net/browse/AR-2255) 为 linux-rk35xx legacy 与 vendor 启用模块 snd\_aloop
* [AR-2260](https://armbian.atlassian.net/browse/AR-2260) BananaPi M4 Zero: 添加 gpu 与 uart 节点
* [AR-2262](https://armbian.atlassian.net/browse/AR-2262) GH Actions: 内核加固分析：排除 RISC-V 配置
* [AR-2266](https://armbian.atlassian.net/browse/AR-2266) 为 abl 类型镜像扩大 rootfs 预测大小
* [AR-2269](https://armbian.atlassian.net/browse/AR-2269) 扩展要求提供文档时的 PR 模板
* [AR-2271](https://armbian.atlassian.net/browse/AR-2271) rk35xx-vendor: 添加内核打补丁配置
* [AR-2272](https://armbian.atlassian.net/browse/AR-2272) rk35xx-vendor: 添加 rk3528 与 lima 驱动支持 
* [AR-2275](https://armbian.atlassian.net/browse/AR-2275) GH Actions: 更新 forked-helper 并在 workflow 的 README.md 中补充 secrets 文档
* [AR-2277](https://armbian.atlassian.net/browse/AR-2277) u-boot: 为少数板子重写/rebase u-boot 补丁；bump odroidm1 与 orangepi3b
* [AR-2280](https://armbian.atlassian.net/browse/AR-2280) 设置了 FORCE\_USE\_RAMDISK 时显示不使用 tmpfs 的正确原因
* [AR-2286](https://armbian.atlassian.net/browse/AR-2286) BananaPi M4 Zero: 启用 8821cu 并将 rtw88\_8821cu 加入黑名单
* [AR-2287](https://armbian.atlassian.net/browse/AR-2287) lib: 丢弃旧的 boot\_logo 代码；保留 png/gif，因为 plymouth 在用
* [AR-2288](https://armbian.atlassian.net/browse/AR-2288) Rk35xx vendor 内核：添加一些网络驱动
* [AR-2296](https://armbian.atlassian.net/browse/AR-2296) meson-6.7: 从 6.6 复制补丁
* [AR-2298](https://armbian.atlassian.net/browse/AR-2298) Prepare-host/host-release: 启用 noble 用于构建
* [AR-2303](https://armbian.atlassian.net/browse/AR-2303) kernel: 调用 make 时带 INSTALL\_MOD\_STRIP=1 以剥离模块
* [AR-2304](https://armbian.atlassian.net/browse/AR-2304) wsl2: arm64: current: DRM/FB 相关内容，使 wsl2-arm64 可在 HyperV 中用于视频与键盘
* [AR-2305](https://armbian.atlassian.net/browse/AR-2305) mekotronics 3588: 添加 SRC\_CMDLINE，供 u-boot-menu 扩展使用
* [AR-2306](https://armbian.atlassian.net/browse/AR-2306) khadas-vim3/khadas-vim3l: u-boot v2024.01: 经钩子启用更多压缩、kaslr 与 led 配置选项
* [AR-2324](https://armbian.atlassian.net/browse/AR-2324) 优化 rk3399-firefly 的内核设备树补丁
* [AR-2325](https://armbian.atlassian.net/browse/AR-2325) 为所有 sourced 引用给出 shellcheck 指向 \(动态的指向 /dev/null，静态的指向仓库相对路径\)
* [AR-2328](https://armbian.atlassian.net/browse/AR-2328) 扩展：rk-panthor: mesa-oibaf \+ DEFAULT\_OVERLAYS="panthor-gpu"
* [AR-2333](https://armbian.atlassian.net/browse/AR-2333) 将 linux-image 软件包设为 provide wireguard-modules
* [AR-2335](https://armbian.atlassian.net/browse/AR-2335) 为所有板子添加 chromium v4l2 编码器/解码器 udev 规则

### 已解决的 Bug

* [AR-650](https://armbian.atlassian.net/browse/AR-650) Odroid N2\+ 在 eMMC 上可能的启动问题
* [AR-1582](https://armbian.atlassian.net/browse/AR-1582) 我们 runner 上的 CI 有时抛出关于 loop 设备的错误
* [AR-2034](https://armbian.atlassian.net/browse/AR-2034) RockPI-S 在 >6.5 内核上 WiFi 损坏
* [AR-2045](https://armbian.atlassian.net/browse/AR-2045) 解决扩展与 rootfs 加密的冲突
* [AR-2070](https://armbian.atlassian.net/browse/AR-2070) VIM1S/VIM4: 从 UHS sdcard 启动只是间歇性工作
* [AR-2076](https://armbian.atlassian.net/browse/AR-2076) 修复 Orangepi 5 系列上的随机 MAC 地址
* [AR-2080](https://armbian.atlassian.net/browse/AR-2080) Lightdm greeter 没有壁纸 - 黑色背景
* [AR-2086](https://armbian.atlassian.net/browse/AR-2086) Home assistant supervised 在 Khadas VIM1S 上安装失败
* [AR-2090](https://armbian.atlassian.net/browse/AR-2090) Debootstrap 对最新发布版本又太旧了
* [AR-2094](https://armbian.atlassian.net/browse/AR-2094) 构建在探测 /dev/loop 设备期间失败。
* [AR-2097](https://armbian.atlassian.net/browse/AR-2097) GH Actions: "Kernel hardening analysis \(pull request\)" kconfig-hardened-check: No such file or directory
* [AR-2098](https://armbian.atlassian.net/browse/AR-2098) Torrent 生成静默失败
* [AR-2121](https://armbian.atlassian.net/browse/AR-2121) RockPi-S 在 >6.7 内核上 WiFi 又坏了
* [AR-2125](https://armbian.atlassian.net/browse/AR-2125) Deboostrap trixie 在第 2 阶段失败 
* [AR-2143](https://armbian.atlassian.net/browse/AR-2143) 修复 Orange Pi 5 Plus 的 load average >= 1
* [AR-2150](https://armbian.atlassian.net/browse/AR-2150) 修复中断处理中 spin\_lock 的死锁问题
* [AR-2154](https://armbian.atlassian.net/browse/AR-2154) 修复 tv 重启时 rk356X 上的 CEC
* [AR-2157](https://armbian.atlassian.net/browse/AR-2157) Rock-5a: 将 data-strobe 拉低以修复 emmc 兼容性
* [AR-2163](https://armbian.atlassian.net/browse/AR-2163) 恢复 armbian-config 桌面图标
* [AR-2181](https://armbian.atlassian.net/browse/AR-2181) Rockchip Rock 5C: 修复禁用 rkvdec 节点的 RK3582
* [AR-2183](https://armbian.atlassian.net/browse/AR-2183) 修复 v2024.01 u-boot 版本上 1.5GB Orange Pi Zero 3 板子的内存大小检测
* [AR-2184](https://armbian.atlassian.net/browse/AR-2184) rockchip64: 因 mainlined 补丁重构 drm hunk
* [AR-2188](https://armbian.atlassian.net/browse/AR-2188) 让 debian/trixie 重新可 debootstrap
* [AR-2189](https://armbian.atlassian.net/browse/AR-2189) 修复 RK35xx 的 PCIe \+ 修复 ROCK5A PCIe 设备树
* [AR-2193](https://armbian.atlassian.net/browse/AR-2193) Noble 的 distutils 与 pyelftools 移除钩子的 hostdep 修复
* [AR-2200](https://armbian.atlassian.net/browse/AR-2200) 修复 H96 tvbox 3566 损坏的设备树
* [AR-2205](https://armbian.atlassian.net/browse/AR-2205) 修复 Udoo quad 上无法工作的 USB 端口
* [AR-2211](https://armbian.atlassian.net/browse/AR-2211) Ramlog: 加固 zram 挂载
* [AR-2213](https://armbian.atlassian.net/browse/AR-2213) 恢复 Rock Pi S 上的无线功能
* [AR-2220](https://armbian.atlassian.net/browse/AR-2220) Rockchip: 更新 Orangepi R1 Plus 的 DTS 补丁
* [AR-2221](https://armbian.atlassian.net/browse/AR-2221) riscv64: 在 riscv64 上构建 \(无 Docker\) 的修复/跳过
* [AR-2224](https://armbian.atlassian.net/browse/AR-2224) 在 armhf 架构的 Armbian Noble 上禁用 mtd-tools
* [AR-2225](https://armbian.atlassian.net/browse/AR-2225) 修复损坏的用户态软件包依赖并做小优化
* [AR-2228](https://armbian.atlassian.net/browse/AR-2228) RTW88: 因上游变更调整 6.x.y 补丁
* [AR-2232](https://armbian.atlassian.net/browse/AR-2232) 启用快速内存访问时 Raspberry 5 启动有问题
* [AR-2234](https://armbian.atlassian.net/browse/AR-2234) BananaPi CM4/M2S: 设备上的风扇一直在转。那就设置 thermal trip points
* [AR-2252](https://armbian.atlassian.net/browse/AR-2252) Rockchip RK3588 edge: 修复错误的 gpu 节点补丁
* [AR-2253](https://armbian.atlassian.net/browse/AR-2253) Rockchip RK3588 edge: 改进显示模式支持
* [AR-2273](https://armbian.atlassian.net/browse/AR-2273) Xiaomi elish 6.7 修复：修复损坏的 dsi 面板
* [AR-2283](https://armbian.atlassian.net/browse/AR-2283) 从仓库管理工具移除硬编码默认值
* [AR-2285](https://armbian.atlassian.net/browse/AR-2285) Banana Pi M4 Zero 的若干小修复
* [AR-2300](https://armbian.atlassian.net/browse/AR-2300) Rockchip RK3588 edge: Orangepi 5 pluse: 修复 USB3 Host
* [AR-2309](https://armbian.atlassian.net/browse/AR-2309) 修复无线驱动 RTW88 中 RTL8822/21CU 代码的小问题
* [AR-2311](https://armbian.atlassian.net/browse/AR-2311) Meson64: 修复 Librecomputer Lafrite 启动失败
* [AR-2323](https://armbian.atlassian.net/browse/AR-2323) 解决 Armbian Noble 与 Rockchip VPU 扩展的不兼容
* [AR-2326](https://armbian.atlassian.net/browse/AR-2326) Radxa rock-5c: 将无线接口名改为静态名
* [AR-2329](https://armbian.atlassian.net/browse/AR-2329) 将新用户加入 render 组，否则 RK3399 上非 root 用户无法访问 /dev/dri/renderD128
* [AR-2334](https://armbian.atlassian.net/browse/AR-2334) 解决 armbian-config 的依赖问题

### 关闭的子任务

* [AR-2082](https://armbian.atlassian.net/browse/AR-2082) 制作初始设备树让大部分部件工作 \(USB2、USB3、SD 等\)
* [AR-2083](https://armbian.atlassian.net/browse/AR-2083) 添加 Type-C 支持
* [AR-2084](https://armbian.atlassian.net/browse/AR-2084) 让 AP6275P 在上游内核上工作
* [AR-2085](https://armbian.atlassian.net/browse/AR-2085) 为上游 Khadas MCU 驱动添加 Khadas Edge2 支持

## v24.2.6 (2024-6-5)

* 重新制作 [Bananapi CM40IO](https://www.armbian.com/bananapicm4io/)、[Bananapi M7](https://www.armbian.com/bananapi-m7/) 的镜像

## v24.2.5 (2024-4-2)

* 因一个 [bug](https://github.com/armbian/build/pull/6461) 重新制作 [Rpi5](https://www.armbian.com/rpi5b/) 镜像

## v24.2.4 (2024-3-12)

* 为通用 UEFI 目标、Orangepi 5 / 5+（带新 vendor 内核 6.1.y）与 Odroid M1 添加 KDE Neon 6 桌面镜像

## v24.2.3 (2024-2-26)

* 重新制作 [Bigtreetech CB1](https://www.armbian.com/bigtreetech-cb1/) 镜像

## v24.2.1 (2024-02-18)

### 关闭的项目

* [AR-1657](https://armbian.atlassian.net/browse/AR-1657) 处理 Debian Bookworm 的 DNS 解析
* [AR-1797](https://armbian.atlassian.net/browse/AR-1797) 自动测试：安装所有已定义的内核
* [AR-1888](https://armbian.atlassian.net/browse/AR-1888) 修复 vim1s 与 vim4 迟缓的 hdmi 控制台
* [AR-1988](https://armbian.atlassian.net/browse/AR-1988) 解决 Rockchip 补丁维护噩梦
* [AR-2061](https://armbian.atlassian.net/browse/AR-2061) 添加 Orangepi Zero3
* [AR-2062](https://armbian.atlassian.net/browse/AR-2062) Mixtile Blade 3 重构 / rockchip-rk3588 edge 6.7
* [AR-2063](https://armbian.atlassian.net/browse/AR-2063) 添加新板子 ASUS Tinker-Edge-R
* [AR-2064](https://armbian.atlassian.net/browse/AR-2064) Khadas VIM1S 与 VIM4 - 5.15 内核 bump
* [AR-2065](https://armbian.atlassian.net/browse/AR-2065) 添加 Xiaomi Mi10\(umi\) 支持
* [AR-2066](https://armbian.atlassian.net/browse/AR-2066) aml-s9xx-box: u-boot-s905x2-s922 更新到 u-boot 2024.01 版本

### 关闭的任务
* [AR-1879](https://armbian.atlassian.net/browse/AR-1879) JetHome: u-boot 更新到 2023.10
* [AR-1985](https://armbian.atlassian.net/browse/AR-1985) 生成显示下载链接的新函数
* [AR-1990](https://armbian.atlassian.net/browse/AR-1990) 移走 Odroid M1 上被遗忘的 overlays
* [AR-2033](https://armbian.atlassian.net/browse/AR-2033) 将 JetHub H1/D1 wifi 驱动从 rtw88 回退到 vendor
* [AR-1552](https://armbian.atlassian.net/browse/AR-1552) 重构 jethub 设备的支持
* [AR-1696](https://armbian.atlassian.net/browse/AR-1696) Khadas Edge \(RK3399\) 名称与图片错误
* [AR-1737](https://armbian.atlassian.net/browse/AR-1737) 将 Odroid M1 并入 rockchip64 家族
* [AR-1870](https://armbian.atlassian.net/browse/AR-1870) Git workaround 失败
* [AR-1925](https://armbian.atlassian.net/browse/AR-1925) 将 wifi-4003-uwe5622-adjust-for-rockchip 移到 wireless 章节
* [AR-1984](https://armbian.atlassian.net/browse/AR-1984) 将 live patch 移到扩展
* [AR-2000](https://armbian.atlassian.net/browse/AR-2000) 若干小的维护任务
* [AR-2004](https://armbian.atlassian.net/browse/AR-2004) 将 Ubuntu Noble 加入构建框架
* [AR-2005](https://armbian.atlassian.net/browse/AR-2005) 所有 current 内核 bump 到 6.6 LTS
* [AR-2012](https://armbian.atlassian.net/browse/AR-2012) 请在所有镜像中将 dpkg vendor 设为 Armbian
* [AR-2016](https://armbian.atlassian.net/browse/AR-2016) Rockchip \(32b\) 的补丁集需要移植到 6.7
* [AR-2017](https://armbian.atlassian.net/browse/AR-2017) Rockchip 64b 的补丁集需要移植到 6.7
* [AR-2021](https://armbian.atlassian.net/browse/AR-2021) 添加 Home assistant 扩展
* [AR-2032](https://armbian.atlassian.net/browse/AR-2032) LVM 支持、CRYPTROOT 与当前实现。
* [AR-2035](https://armbian.atlassian.net/browse/AR-2035) Cloud-Init 支持与 Armbian First
* [AR-2050](https://armbian.atlassian.net/browse/AR-2050) 添加 Radxa Rock S 0 支持

### 已解决的 Bug

* [AR-1704](https://armbian.atlassian.net/browse/AR-1704) Bookworm Gnome 在 lightdm 中缺少壁纸
* [AR-1735](https://armbian.atlassian.net/browse/AR-1735) docker-shell 命令似乎坏了
* [AR-1813](https://armbian.atlassian.net/browse/AR-1813) Orangepi One \+ 无法拉起 NIC
* [AR-1861](https://armbian.atlassian.net/browse/AR-1861) 无线补丁上的哈希似乎不工作
* [AR-1908](https://armbian.atlassian.net/browse/AR-1908) Khadas VIM3 高分辨率显示器的问题
* [AR-1915](https://armbian.atlassian.net/browse/AR-1915) Extlinux / Khadas Edge 2 安装到 eMMC 失败
* [AR-1933](https://armbian.atlassian.net/browse/AR-1933) 修复 GitHub 标签异常 
* [AR-1981](https://armbian.atlassian.net/browse/AR-1981) Edge 内核 \(6.6.x\) 破坏 RockPI-S 的 WiFi 与蓝牙支持
* [AR-1987](https://armbian.atlassian.net/browse/AR-1987) 移除 BSP 软件包时报错
* [AR-2003](https://armbian.atlassian.net/browse/AR-2003) Raspberry Pi 5 的构建没有一个能进桌面
* [AR-2007](https://armbian.atlassian.net/browse/AR-2007) 修复 armbian.list.disabled exists
* [AR-2009](https://armbian.atlassian.net/browse/AR-2009) USERPATCHES\_PATH 中的扩展不受支持
* [AR-2010](https://armbian.atlassian.net/browse/AR-2010) 移除损坏的符号链接
* [AR-2020](https://armbian.atlassian.net/browse/AR-2020) RK35xx 在寻找 rk35xx 配置
* [AR-2027](https://armbian.atlassian.net/browse/AR-2027) 压缩镜像上传到 GitHub releases 失败
* [AR-2034](https://armbian.atlassian.net/browse/AR-2034) RockPI-S 在 >6.5 内核上 WiFi 损坏
* [AR-2038](https://armbian.atlassian.net/browse/AR-2038) KHADAS\_OOWOW\_BOARD\_ID 未设置，无法使用 image-output-oowow
* [AR-2051](https://armbian.atlassian.net/browse/AR-2051) 所有已安装的 systemd 单元在首次启动时被强制启用
* [AR-2052](https://armbian.atlassian.net/browse/AR-2052) Cinnamon 桌面在 vim4 上无法工作
* [AR-2053](https://armbian.atlassian.net/browse/AR-2053) 桌面环境在 vim4 上加载时间过长
* [AR-2054](https://armbian.atlassian.net/browse/AR-2054) vim1s/vim4 bookworm 镜像加载时间过长

## v23.11.3 (2023-12-20)

* [Bug 修复：Raspberry Pi 5 上一些桌面镜像未加载桌面](https://github.com/armbian/build/commit/a82589e683471911cad04f4d4615bb6a3656eb85)。

## v23.11.2 (2023-12-18)

* 由于板卡支持状态变更，为 Raspberry Pi 5、Odroid N2/N2+、Odroid M1 添加标准支持镜像
* 由于若干 Bug 修复，重新制作 Raspberry Pi 4、Nanopi R4S、Orangepi Zero2 镜像（详情见 commit 日志 / 简报）

## v23.11.1 (2023-11-30)

### 关闭的项目

* [AR-1702](https://armbian.atlassian.net/browse/AR-1702) 切换默认登录管理器
* [AR-1886](https://armbian.atlassian.net/browse/AR-1886) 在 pull request 时启用构件（artifacts）创建
* [AR-1924](https://armbian.atlassian.net/browse/AR-1924) 添加 Hikey 960 支持
* [AR-1928](https://armbian.atlassian.net/browse/AR-1928) K3：将 edge 内核更新到 v6.5
* [AR-1929](https://armbian.atlassian.net/browse/AR-1929) 新的 Armbian 壁纸
* [AR-1930](https://armbian.atlassian.net/browse/AR-1930) 添加 orangepi3b 构建配置
* [AR-1940](https://armbian.atlassian.net/browse/AR-1940) 为 NanoPi R6S/R6C 添加 edge 内核支持
* [AR-1941](https://armbian.atlassian.net/browse/AR-1941) 针对当前内核和 edge 内核重做 ac200 补丁与配置
* [AR-1943](https://armbian.atlassian.net/browse/AR-1943) 添加 TI SK-TDA4VM 板子的初步支持
* [AR-1951](https://armbian.atlassian.net/browse/AR-1951) 添加新设备 xiaomi-elish
* [AR-1957](https://armbian.atlassian.net/browse/AR-1957) 改进标签系统——重构标签逻辑
* [AR-1958](https://armbian.atlassian.net/browse/AR-1958) rk3588：为所有支持 UEFI 的板子配置 UEFI\_EDK2\_BOARD\_ID
* [AR-1959](https://armbian.atlassian.net/browse/AR-1959) 使用 GHPROXY\_ADDRESS 自定义 ghproxy url

### 关闭的任务

* [AR-1784](https://armbian.atlassian.net/browse/AR-1784) 在主线中移除 FriendlyElec 厂商“驱动”补丁
* [AR-1907](https://armbian.atlassian.net/browse/AR-1907) 为 JetHub D1\+ 的 eeprom 支持添加最新补丁
* [AR-1811](https://armbian.atlassian.net/browse/AR-1811) 移除无法编译 Crust 的宿主操作系统
* [AR-1882](https://armbian.atlassian.net/browse/AR-1882) 清理遗留的 Rockchip 内核
* [AR-1897](https://armbian.atlassian.net/browse/AR-1897) KDE 构建似乎缺少部分特性
* [AR-1913](https://armbian.atlassian.net/browse/AR-1913) 移除 midstream 内核
* [AR-1919](https://armbian.atlassian.net/browse/AR-1919) 将支持状态改为多选
* [AR-1942](https://armbian.atlassian.net/browse/AR-1942) 为 Tanix TX6 电视盒子添加板卡配置
* [AR-1944](https://armbian.atlassian.net/browse/AR-1944) 添加 Inovato Quadra 支持
* [AR-1945](https://armbian.atlassian.net/browse/AR-1945) hinlink-h28k \[新板子\]：支持新 SoC Rockchip rk3528
* [AR-1946](https://armbian.atlassian.net/browse/AR-1946) rockchip64/edge 6.6.y：从 rpi 更新 overlay configfs 补丁
* [AR-1947](https://armbian.atlassian.net/browse/AR-1947) meson-s4t7：添加强制 16x9 显示分辨率的选项
* [AR-1948](https://armbian.atlassian.net/browse/AR-1948) meson-s4t7：添加以自动模式启用风扇的 systemd 服务
* [AR-1949](https://armbian.atlassian.net/browse/AR-1949) mekotronics-r58x-pro.wip：添加新板子 Mekotronics R58X-Pro
* [AR-1950](https://armbian.atlassian.net/browse/AR-1950) mixtile-blade3：启用 pci3x4 nvme 启动 \(需要 blade3 机箱套件中的 u.2 -> m.2 转接卡\)
* [AR-1952](https://armbian.atlassian.net/browse/AR-1952) 更新 Rock CM5 I/O 板配置 \(#5866\)
* [AR-1953](https://armbian.atlassian.net/browse/AR-1953) 为 KDE 添加设置与更新器
* [AR-1954](https://armbian.atlassian.net/browse/AR-1954) 添加板子 ArmSoM-w3；带 uboot 补丁和更新的 blobs
* [AR-1956](https://armbian.atlassian.net/browse/AR-1956) Rockchip64：清理所有 EOL 内核的归档
* [AR-1960](https://armbian.atlassian.net/browse/AR-1960) VIM1S/VIM4：添加蓝牙支持
* [AR-1969](https://armbian.atlassian.net/browse/AR-1969) BPI-CM4：添加 waveshare cm4-io-base-b 支持
* [AR-1970](https://armbian.atlassian.net/browse/AR-1970) BPI-CM4：通过 overlay 在 waveshare 底板上启用 usb 支持
* [AR-1971](https://armbian.atlassian.net/browse/AR-1971) BPI-SM1：移除 UART\_B overlay
* [AR-1972](https://armbian.atlassian.net/browse/AR-1972) BPI-SM1：添加 UART\_A "pin-ctrl: cts rts"
* [AR-1973](https://armbian.atlassian.net/browse/AR-1973)  对齐显示管理器与各桌面
* [AR-1974](https://armbian.atlassian.net/browse/AR-1974) 添加 Ubuntu Mantic 构建目标
* [AR-1979](https://armbian.atlassian.net/browse/AR-1979) 更新内核配置以支持 Waydroid 和 Redroid
* [AR-1980](https://armbian.atlassian.net/browse/AR-1980) xiaomi-elish：升级到内核 6.7-rc2
* [AR-1983](https://armbian.atlassian.net/browse/AR-1983) xiaomi-elish：添加 typec pd 支持

### 已解决的 Bug

* [AR-1641](https://armbian.atlassian.net/browse/AR-1641) simpledrm 模块阻碍 Mali G-31 硬件加速
* [AR-1832](https://armbian.atlassian.net/browse/AR-1832) x13s 报错：bash: line 1: add-apt-repository: command not found
* [AR-1866](https://armbian.atlassian.net/browse/AR-1866) UWE5622 驱动在 6.5.y 上已损坏
* [AR-1876](https://armbian.atlassian.net/browse/AR-1876) 浅克隆 CI 因不活跃被禁用
* [AR-1911](https://armbian.atlassian.net/browse/AR-1911) Raspberry Pi 升级失败
* [AR-1923](https://armbian.atlassian.net/browse/AR-1923) Rockchip 内核编译中断
* [AR-1932](https://armbian.atlassian.net/browse/AR-1932) 更新 Orangepi R1\+ LTS 固件
* [AR-1936](https://armbian.atlassian.net/browse/AR-1936) Khadas Vim1s：修复显示输出
* [AR-1938](https://armbian.atlassian.net/browse/AR-1938) xradio：修复 6.1\+ 上的编译
* [AR-1961](https://armbian.atlassian.net/browse/AR-1961) rangepi3lts：通过 systemd 服务加载 wifi 模块，否则会崩溃
* [AR-1962](https://armbian.atlassian.net/browse/AR-1962) 在 mvebu-edge 中恢复每个 ATA 端口指示磁盘活动的 LED 触发器
* [AR-1963](https://armbian.atlassian.net/browse/AR-1963) 修复 rk3328 上损坏的 HDMI 输出
* [AR-1964](https://armbian.atlassian.net/browse/AR-1964) Orange Pi 3 LTS：修复部分用户在 6.x 内核上以太网损坏的问题
* [AR-1965](https://armbian.atlassian.net/browse/AR-1965) 修复 LicheePi 4A 音频问题
* [AR-1966](https://armbian.atlassian.net/browse/AR-1966) Khadas Vim1s：修复显示器关闭再打开后无法被检测到的问题
* [AR-1967](https://armbian.atlassian.net/browse/AR-1967) xiaomi-elish：为 6.6 更新配置，并修复一个蓝牙配对问题
* [AR-1968](https://armbian.atlassian.net/browse/AR-1968) bootscript：meson-s4t7：修复在 ubuntu 上的启动
* [AR-1976](https://armbian.atlassian.net/browse/AR-1976) VIM1S：使用 beta 仓库执行升级后，23.8.4 镜像安装到 emmc 后无法启动
* [AR-1977](https://armbian.atlassian.net/browse/AR-1977) Debian 变体上未设置 NetPlan 的默认渲染器
* [AR-1982](https://armbian.atlassian.net/browse/AR-1982) rockpi-s 仍在使用 ifconfig 设置 wlan MAC 地址

## v23.08.5 (2023-10-11)

* 重新制作 Khadas VIM4 镜像

### 已解决的 Bug

* [AR-1887](https://armbian.atlassian.net/browse/AR-1887) 为 VIM4 添加风扇支持（fan.service）
* [AR-1893](https://armbian.atlassian.net/browse/AR-1893) 修复 VIM4N 上 wifi 不工作的问题

## v23.08.4 (2023-10-09)

* 重新制作 Khadas VIM1S、Khadas VIM4 镜像

### 已解决的 Bug

* [AR-1894](https://armbian.atlassian.net/browse/AR-1894) Armbian 镜像在 VIM1S 和 VIM4 上 HDMI 不工作。现已修复，Debian 镜像在大多数显示器上已可正常工作，Ubuntu 镜像也将很快修复
* [AR-1895](https://armbian.atlassian.net/browse/AR-1895) 修复 VIM1S 上 HDMI 显示器关闭再打开后不工作的问题

## v23.08.3 (2023-09-20)

* 重新制作 NanoPi Duo、Orange Pi Zero、Orange Pi Zero 2、Orange Pi 3 LTS 镜像

### 关闭的任务

* [AR-1506](https://armbian.atlassian.net/browse/AR-1506) 针对 Allwinner 当前内核和 edge 内核重做 AC200 支持

### 已解决的 Bug

* [AR-1280](https://armbian.atlassian.net/browse/AR-1280) Allwinner 当前内核和 edge 内核中缺少 Xradio xr819 无线驱动
* [AR-1833](https://armbian.atlassian.net/browse/AR-1833) 配有千兆网卡的 Allwinner 板子上 iperf3 和 nuttcp 报告网速缓慢
* [AR-1866](https://armbian.atlassian.net/browse/AR-1866) Allwinner legacy、current 和 edge 内核中缺少 Unisoc UWE5622 无线驱动

## v23.08.2 (2023-09-11)

* 重新制作 Orangepi 5 Plus、Bananapi M1 镜像

## v23.08.1 (2023-09-01)

### 关闭的项目

* [AR-1690](https://armbian.atlassian.net/browse/AR-1690) 为 Allwinner 板子添加 Crust 以启用电源管理功能
* [AR-1700](https://armbian.atlassian.net/browse/AR-1700) 为 BPi M5 添加最新内存芯片支持
* [AR-1723](https://armbian.atlassian.net/browse/AR-1723) 将 Bananapi CM4 反向移植到内核 6.1 LTS
* [AR-1744](https://armbian.atlassian.net/browse/AR-1744) 提供官方发行版升级
* [AR-1838](https://armbian.atlassian.net/browse/AR-1838) 添加 armbian-gaming 扩展
* [AR-1841](https://armbian.atlassian.net/browse/AR-1841) 引入 grub-with-dtb 扩展
* [AR-1842](https://armbian.atlassian.net/browse/AR-1842) 将 Lenovo X13S 添加为 WIP 板子
* [AR-1843](https://armbian.atlassian.net/browse/AR-1843) Khadas VIM3/VIM3L u-boot 23.07-rc4 \+ SPI-NOR/MTD 启动支持
* [AR-1850](https://armbian.atlassian.net/browse/AR-1850) Odroid M1 移除 Petitboot 并使用 Kwiboo 的 2023.10-rc2\+gmac u-boot

### 关闭的任务

* [AR-1647](https://armbian.atlassian.net/browse/AR-1647) 在 sunxi64 中启用缺失的模块
* [AR-1718](https://armbian.atlassian.net/browse/AR-1718) 优化镜像下载构建列表
* [AR-1719](https://armbian.atlassian.net/browse/AR-1719) 在 Bananapi CM4 上添加并测试 4G PCI 调制解调器
* [AR-1722](https://armbian.atlassian.net/browse/AR-1722) 调整 Bananapi WiKi 页面
* [AR-1725](https://armbian.atlassian.net/browse/AR-1725) 更新 CM4 下载页面
* [AR-1726](https://armbian.atlassian.net/browse/AR-1726) 将 CM4 加入自动化测试设施
* [AR-1728](https://armbian.atlassian.net/browse/AR-1728) 检查合适的构建目标是否已生成
* [AR-1730](https://armbian.atlassian.net/browse/AR-1730) 为装好模块的 CM4 拍摄一张高清照片
* [AR-1780](https://armbian.atlassian.net/browse/AR-1780) 调整 u-boot 补丁使其能正确应用
* [AR-1803](https://armbian.atlassian.net/browse/AR-1803) 在所有内核上启用 MT7921U 无线驱动
* [AR-1806](https://armbian.atlassian.net/browse/AR-1806) 为单一设备生成 targets.yaml 中声明的所有镜像
* [AR-1807](https://armbian.atlassian.net/browse/AR-1807) 测试数据可视化 JSON / PHP / HTML
* [AR-1824](https://armbian.atlassian.net/browse/AR-1824) 将 Debian riscv64 移出 ports，因为它不是一等公民
* [AR-1826](https://armbian.atlassian.net/browse/AR-1826) 时区选择中各国状态收得太拢
* [AR-1834](https://armbian.atlassian.net/browse/AR-1834) 将 gnome-calculator 加回默认软件包基础集
* [AR-1836](https://armbian.atlassian.net/browse/AR-1836) 为 Rock5A 添加 SPI 启动支持
* [AR-1837](https://armbian.atlassian.net/browse/AR-1837) 添加 Orange Pi Plus
* [AR-1839](https://armbian.atlassian.net/browse/AR-1839) 引入 PASTE\_URL 以便轻松更换所用的粘贴服务
* [AR-1840](https://armbian.atlassian.net/browse/AR-1840) 为 Nanopi R4S 添加 pwm-fan 支持
* [AR-1844](https://armbian.atlassian.net/browse/AR-1844) NanoPi Duo2：启用电源按钮和以太网
* [AR-1845](https://armbian.atlassian.net/browse/AR-1845) 为 Orange Pi 5 添加 bluetooth-hciattach 扩展
* [AR-1846](https://armbian.atlassian.net/browse/AR-1846) 添加 Collabora rockchip-rk3588 主线分支
* [AR-1847](https://armbian.atlassian.net/browse/AR-1847) 添加 Radxa CM5 及 I/O 板
* [AR-1848](https://armbian.atlassian.net/browse/AR-1848) 修复 6.1 内核中的热敏监控
* [AR-1849](https://armbian.atlassian.net/browse/AR-1849) NanoPC-T6 Collabora：添加 PCIe 3
* [AR-1851](https://armbian.atlassian.net/browse/AR-1851) 添加 Debian Trixie 宿主和目标支持

### 已解决的 Bug

* [AR-1539](https://armbian.atlassian.net/browse/AR-1539) 网页下载中缺少 XFCE 镜像 Rpi
* [AR-1570](https://armbian.atlassian.net/browse/AR-1570) /etc/armbian-\(image\)-release 中的信息不完整
* [AR-1684](https://armbian.atlassian.net/browse/AR-1684) Synaptic 搜索极慢
* [AR-1707](https://armbian.atlassian.net/browse/AR-1707) 每日镜像未使用 beta 仓库构建
* [AR-1724](https://armbian.atlassian.net/browse/AR-1724) CM4：板载 WiFi 和蓝牙不工作
* [AR-1729](https://armbian.atlassian.net/browse/AR-1729) series.conf 的 userpatches 支持似乎已损坏
* [AR-1764](https://armbian.atlassian.net/browse/AR-1764) 部分 Allwinner 32 位板子在启动时挂起
* [AR-1765](https://armbian.atlassian.net/browse/AR-1765) 重新制作 23.05 版本中缺失的镜像
* [AR-1771](https://armbian.atlassian.net/browse/AR-1771) 下载页面上的 Rockpi4c\+ 链接损坏
* [AR-1772](https://armbian.atlassian.net/browse/AR-1772) RockPI-S 串口控制台丢键
* [AR-1787](https://armbian.atlassian.net/browse/AR-1787) 将 Khadas Vim3 镜像直接安装到 eMMC 失败
* [AR-1798](https://armbian.atlassian.net/browse/AR-1798) Orangepi 3 / LTS 和 Nanopi Black 5 无法启动
* [AR-1802](https://armbian.atlassian.net/browse/AR-1802) 镜像组装过程中可能存在 Bug
* [AR-1814](https://armbian.atlassian.net/browse/AR-1814) M2PRO 安装到 eMMC 后无法从 eMMC 启动
* [AR-1817](https://armbian.atlassian.net/browse/AR-1817) 在所有内核上启用 MT7915E 无线驱动
* [AR-1835](https://armbian.atlassian.net/browse/AR-1835) 最小化镜像中缺少 mkfs.vfat 命令

## v23.05.24 (2023-08-02)

* 重新制作以下板子的镜像：Banana M2S、Odroid C2、Khadas VIM3

## v23.05.2 (2023-06-06)

* [AR-1765](https://armbian.atlassian.net/browse/AR-1765) 重新制作 23.05 版本中损坏/缺失的镜像

## v23.05.1 (2023-05-31)

## 关闭的项目

* [AR-1516](https://armbian.atlassian.net/browse/AR-1516) 清理基础桌面
* [AR-1536](https://armbian.atlassian.net/browse/AR-1536) 清理 CLI 软件包列表
* [AR-1543](https://armbian.atlassian.net/browse/AR-1543) 将 RK35xx legacy 内核更新到 5.10
* [AR-1546](https://armbian.atlassian.net/browse/AR-1546) 将所有 RK3588 合并到一个内核下
* [AR-1549](https://armbian.atlassian.net/browse/AR-1549) 统一架构定义
* [AR-1557](https://armbian.atlassian.net/browse/AR-1557) 清理并调整 CLI 软件包基础集
* [AR-1567](https://armbian.atlassian.net/browse/AR-1567) 生成 JSON 矩阵
* [AR-1625](https://armbian.atlassian.net/browse/AR-1625) 扩展 JSON 生成以支持构建矩阵\(es\)
* [AR-1639](https://armbian.atlassian.net/browse/AR-1639) 启用 armbian-config ORAS 缓存
* [AR-1693](https://armbian.atlassian.net/browse/AR-1693) 为即将到来的 23.05 版本尽可能多地测试镜像
* [AR-1700](https://armbian.atlassian.net/browse/AR-1700) 为 BPi M5 添加最新内存芯片支持
* [AR-1748](https://armbian.atlassian.net/browse/AR-1748) 生成一个置顶主题，说明如何升级到 Bookworm

## 关闭的任务

* [AR-241](https://armbian.atlassian.net/browse/AR-241) 从打包中移除 NAND 变通方案
* [AR-345](https://armbian.atlassian.net/browse/AR-345) 将触发器/workflow issue 标记到 jira
* [AR-773](https://armbian.atlassian.net/browse/AR-773) 在 /etc/os-release 中添加支持渠道和 bug 报告 URL
* [AR-1512](https://armbian.atlassian.net/browse/AR-1512) 将 Docker pull 切换到 armbian/cache 仓库
* [AR-1526](https://armbian.atlassian.net/browse/AR-1526) 整合 rockchip64 的 UWE5622 驱动
* [AR-1542](https://armbian.atlassian.net/browse/AR-1542) 为发行版添加架构属性
* [AR-1573](https://armbian.atlassian.net/browse/AR-1573) 将 UEFI 内核移到 6.2，将 current 移到 legacy
* [AR-1574](https://armbian.atlassian.net/browse/AR-1574) 将 Rpi 内核移到 6.2，将 current 移到 legacy
* [AR-1575](https://armbian.atlassian.net/browse/AR-1575) 将 Odroid M1 移到 6.2.y
* [AR-1577](https://armbian.atlassian.net/browse/AR-1577) 将 mvebu edge 内核移到 6.2，current 移到 6.1，current 移到 legacy
* [AR-1590](https://armbian.atlassian.net/browse/AR-1590) 为最小化镜像再添加一个软件包
* [AR-1591](https://armbian.atlassian.net/browse/AR-1591) Armbian buster xfce 镜像构建在安装软件包 numix-icon-theme-circle 时失败
* [AR-1593](https://armbian.atlassian.net/browse/AR-1593) 在文件中添加并调整 \(c\)
* [AR-1598](https://armbian.atlassian.net/browse/AR-1598) 最小化构建缺少 apt-utils 软件包
* [AR-1601](https://armbian.atlassian.net/browse/AR-1601) 向最小化软件包添加 sudo、wget 和 htop
* [AR-1602](https://armbian.atlassian.net/browse/AR-1602) 添加 \`fonts-noto-color-emoji\` 以支持终端 Emoji
* [AR-1620](https://armbian.atlassian.net/browse/AR-1620) 有效移除 Ubuntu PRO 广告
* [AR-1627](https://armbian.atlassian.net/browse/AR-1627) 自动清理 docker 镜像
* [AR-1642](https://armbian.atlassian.net/browse/AR-1642) 无法创建包含数字的用户名
* [AR-1645](https://armbian.atlassian.net/browse/AR-1645) 安装器应在所有地方以相同方式处理输入
* [AR-1651](https://armbian.atlassian.net/browse/AR-1651) 将 Debian Bookworm 改为受支持的目标
* [AR-1655](https://armbian.atlassian.net/browse/AR-1655) 在其余内核上启用 CONFIG\_EXFAT\_FS
* [AR-1656](https://armbian.atlassian.net/browse/AR-1656) 内核配置变更时执行构建列车（build train）
* [AR-1660](https://armbian.atlassian.net/browse/AR-1660) 启用 OrangePi Zero \(LTS\) 的 TV 输出
* [AR-1663](https://armbian.atlassian.net/browse/AR-1663) 添加 NanoPi R6S / R6C
* [AR-1664](https://armbian.atlassian.net/browse/AR-1664) 为生成官方镜像重建板子选择
* [AR-1669](https://armbian.atlassian.net/browse/AR-1669) 优化我们使用的 PNG 图片
* [AR-1674](https://armbian.atlassian.net/browse/AR-1674) 将 rockchip 32 位 edge 升级到内核 6.3
* [AR-1679](https://armbian.atlassian.net/browse/AR-1679) 移除 kernel-jetson-nano-legacy
* [AR-1680](https://armbian.atlassian.net/browse/AR-1680) 移除 kernel-rockchip-legacy
* [AR-1681](https://armbian.atlassian.net/browse/AR-1681) 移除 kernel-rk3399-legacy
* [AR-1682](https://armbian.atlassian.net/browse/AR-1682) 移除 kernel-rockchip64-legacy
* [AR-1683](https://armbian.atlassian.net/browse/AR-1683) 启用 H616 CPU 调频
* [AR-1695](https://armbian.atlassian.net/browse/AR-1695) 将 rockchip64 current 升级到 6.1.y
* [AR-1697](https://armbian.atlassian.net/browse/AR-1697) 添加 FriendlyElec NanoPi R4SE 支持
* [AR-1698](https://armbian.atlassian.net/browse/AR-1698) 添加 NILFS2 文件系统支持
* [AR-1699](https://armbian.atlassian.net/browse/AR-1699) 改进 Radxa E25 上的 SD 卡兼容性
* [AR-1706](https://armbian.atlassian.net/browse/AR-1706) 从 postinst 中禁用 SKEL 更新机制
* [AR-1708](https://armbian.atlassian.net/browse/AR-1708) 改进 i3-wm 支持
* [AR-1713](https://armbian.atlassian.net/browse/AR-1713) 引入 armbian-base-files 构件
* [AR-1717](https://armbian.atlassian.net/browse/AR-1717) 为 postinst 禁用调试
* [AR-1747](https://armbian.atlassian.net/browse/AR-1747) Orangepi-r1plus-lts 网络接口逻辑名称发生变化，导致网络损坏
* [AR-1760](https://armbian.atlassian.net/browse/AR-1760) 将 Khadas Edge 2 移入受支持的构建目标
* [AR-1586](https://armbian.atlassian.net/browse/AR-1586) 为所有系列整合 RTL8723CS 驱动

## 已解决的 Bug

* [AR-1443](https://armbian.atlassian.net/browse/AR-1443) NanoPi R4S 补丁覆盖主线基础 DTS，需要重构
* [AR-1474](https://armbian.atlassian.net/browse/AR-1474) Emoji 未显示
* [AR-1523](https://armbian.atlassian.net/browse/AR-1523) UEFI 安装似乎在某种程度上已损坏
* [AR-1528](https://armbian.atlassian.net/browse/AR-1528) Nanopi Neo 陷入启动循环
* [AR-1537](https://armbian.atlassian.net/browse/AR-1537) 镜像中缺少 man-db
* [AR-1541](https://armbian.atlassian.net/browse/AR-1541) UEFI swap 问题以及 EFI 分区缺少 UUID
* [AR-1545](https://armbian.atlassian.net/browse/AR-1545) 更新 jethub 预打包的 python 模块以便通过 apt 安装
* [AR-1547](https://armbian.atlassian.net/browse/AR-1547) Jetson Nano legacy 构建内核失败
* [AR-1548](https://armbian.atlassian.net/browse/AR-1548) Odroid XU4 内核编译在 current / edge 上失败
* [AR-1556](https://armbian.atlassian.net/browse/AR-1556) rsync 根文件到镜像时报 "No space left on device"
* [AR-1569](https://armbian.atlassian.net/browse/AR-1569) 关闭镜像前需要清理 APT 缓存
* [AR-1578](https://armbian.atlassian.net/browse/AR-1578) 缺少 Riscv 的 blobs
* [AR-1588](https://armbian.atlassian.net/browse/AR-1588) Linter 检查 bash shebang 的方式不正确
* [AR-1589](https://armbian.atlassian.net/browse/AR-1589) 内核分析检查了过多文件
* [AR-1603](https://armbian.atlassian.net/browse/AR-1603) 无线驱动 8821cu-20210118 已损坏
* [AR-1611](https://armbian.atlassian.net/browse/AR-1611) 安装到 USB 时 Armbian 安装损坏
* [AR-1615](https://armbian.atlassian.net/browse/AR-1615) Orangepizero2 链接有误
* [AR-1621](https://armbian.atlassian.net/browse/AR-1621) Raspberry Pi 无法构建
* [AR-1623](https://armbian.atlassian.net/browse/AR-1623) 最小化镜像上 armbian-install 无法启动
* [AR-1628](https://armbian.atlassian.net/browse/AR-1628) Orange Pi Zero 2 不工作
* [AR-1644](https://armbian.atlassian.net/browse/AR-1644) armbian-audio-config 在最小化镜像中失败；缺少 alsa-utils
* [AR-1648](https://armbian.atlassian.net/browse/AR-1648) Debian SID 也拆分了 non-free 固件软件包
* [AR-1650](https://armbian.atlassian.net/browse/AR-1650) 桌面镜像上远程桌面不工作
* [AR-1653](https://armbian.atlassian.net/browse/AR-1653) Firefox 和 Chromium 都无法从我们的仓库安装
* [AR-1658](https://armbian.atlassian.net/browse/AR-1658) 构件创建有误
* [AR-1666](https://armbian.atlassian.net/browse/AR-1666) 文件带有意外执行权限
* [AR-1667](https://armbian.atlassian.net/browse/AR-1667) RockPI-S 音频支持消失了
* [AR-1671](https://armbian.atlassian.net/browse/AR-1671) 软件包被降级到仓库版本
* [AR-1673](https://armbian.atlassian.net/browse/AR-1673) uboot v2018.05-sun50iw9 编译错误
* [AR-1675](https://armbian.atlassian.net/browse/AR-1675) Nezha 附带了错误的制造商
* [AR-1676](https://armbian.atlassian.net/browse/AR-1676) 无法构建 linux-u-boot-radxa-e25-legacy 和 edge
* [AR-1677](https://armbian.atlassian.net/browse/AR-1677) 修复使用厂商 4.4 内核构建 rk322x
* [AR-1678](https://armbian.atlassian.net/browse/AR-1678) 无法构建 Macchiatobin-doubleshot
* [AR-1685](https://armbian.atlassian.net/browse/AR-1685) Rock 3A 缺少 current 内核 def
* [AR-1692](https://armbian.atlassian.net/browse/AR-1692) Raspberry Pi 无法启动
* [AR-1705](https://armbian.atlassian.net/browse/AR-1705) Jethome 仓库缺少 Lunar 和 Bookworm 索引
* [AR-1714](https://armbian.atlassian.net/browse/AR-1714) 我们的软件包 md hash 文件包含临时路径
* [AR-1715](https://armbian.atlassian.net/browse/AR-1715) 使用 GHA 构建时出现权限问题
* [AR-1733](https://armbian.atlassian.net/browse/AR-1733) 基础文件因异常在 riscv64 上不工作
* [AR-1750](https://armbian.atlassian.net/browse/AR-1750) BSP 中缺少仓库和构建 FW commit 的信息
* [AR-1751](https://armbian.atlassian.net/browse/AR-1751) Ubuntu Advantage 未被完全移除

## v23.02.1 (2023-02-25)

## 关闭的项目

* [AR-1281](https://armbian.atlassian.net/browse/AR-1281) Armbian 社区自动化构建
* [AR-1360](https://armbian.atlassian.net/browse/AR-1360) 将 Rockchip64 u-boot 升级到 2022.07
* [AR-1408](https://armbian.atlassian.net/browse/AR-1408) 在 RK3588 上启用 EDGE 分支
* [AR-1424](https://armbian.atlassian.net/browse/AR-1424) 重构发布索引生成
* [AR-1432](https://armbian.atlassian.net/browse/AR-1432) 为内核 6.1 调整第三方驱动
* [AR-1435](https://armbian.atlassian.net/browse/AR-1435) 在 GitHub 上生成 CODEOWNER
* [AR-1444](https://armbian.atlassian.net/browse/AR-1444) 将仓库管理从构建系统中移出
* [AR-1449](https://armbian.atlassian.net/browse/AR-1449) 按调整后的逻辑调整 action 脚本
* [AR-1457](https://armbian.atlassian.net/browse/AR-1457) 创建内核配置安全分析
* [AR-1458](https://armbian.atlassian.net/browse/AR-1458) 在 6.1.y 上启用 AUFS
* [AR-1460](https://armbian.atlassian.net/browse/AR-1460) 处理查找默认路由时的边界情况
* [AR-1461](https://armbian.atlassian.net/browse/AR-1461) 将 hostapd 从软件包列表移出
* [AR-1470](https://armbian.atlassian.net/browse/AR-1470) 改进新 issue / 请求的处理
* [AR-1484](https://armbian.atlassian.net/browse/AR-1484) 将 meson64 CURRENT 移到 6.1.y
* [AR-1531](https://armbian.atlassian.net/browse/AR-1531) 添加对各种 HID 游戏手柄和 Waydroid 的支持
* [AR-1532](https://armbian.atlassian.net/browse/AR-1532) 将 Bananapi M2PRO 从 M5 中拆分出来

## 关闭的任务

* [AR-1313](https://armbian.atlassian.net/browse/AR-1313) Mvebu EDGE 需要升级到 6.1.y
* [AR-1507](https://armbian.atlassian.net/browse/AR-1507) 将 UWE5622 从内核补丁移到 misc
* [AR-1379](https://armbian.atlassian.net/browse/AR-1379) 添加 CI 中构建最小化镜像的支持
* [AR-1412](https://armbian.atlassian.net/browse/AR-1412) 将 btrfs-progs 移入最小化镜像
* [AR-1413](https://armbian.atlassian.net/browse/AR-1413) 将 meson sm1 emmc 相关补丁从 edge 移植到 current
* [AR-1414](https://armbian.atlassian.net/browse/AR-1414) 将 Bananapi M5 移到之前的 u-boot 版本
* [AR-1417](https://armbian.atlassian.net/browse/AR-1417) 为桌面添加 gnome-disk-utility
* [AR-1418](https://armbian.atlassian.net/browse/AR-1418) 用指向 armbian-install 的符号链接替换 nand-sata-install
* [AR-1419](https://armbian.atlassian.net/browse/AR-1419) 将自动创建 swap 限制为 16Gb
* [AR-1421](https://armbian.atlassian.net/browse/AR-1421) 为除最小化外的所有镜像添加 nfs-common 软件包
* [AR-1429](https://armbian.atlassian.net/browse/AR-1429) 切换到更好的 882xbu 无线驱动
* [AR-1431](https://armbian.atlassian.net/browse/AR-1431) 改进音频配置脚本
* [AR-1433](https://armbian.atlassian.net/browse/AR-1433) 更改脚本 lint 时的错误报告方式
* [AR-1434](https://armbian.atlassian.net/browse/AR-1434) 将 EDGE 内核升级到 6.1.y
* [AR-1448](https://armbian.atlassian.net/browse/AR-1448) 更新 JetHub D1/D1\+ 的 u-boot 补丁
* [AR-1495](https://armbian.atlassian.net/browse/AR-1495) 将不再受支持的旧发布版本改为 EOS
* [AR-1509](https://armbian.atlassian.net/browse/AR-1509) Orange Pi R1 Plus LTS 为 rk3328 的 uart1 和 i2C0 添加 2 个设备树 overlay。网络和 LED 的增强
* [AR-1521](https://armbian.atlassian.net/browse/AR-1521) 添加下一个版本 Debian Bookworm
* [AR-1533](https://armbian.atlassian.net/browse/AR-1533) 禁用事件调试
* [AR-1534](https://armbian.atlassian.net/browse/AR-1534) 为 bookworm 添加 wpasupplicant

## 已解决的 Bug

* [AR-1367](https://armbian.atlassian.net/browse/AR-1367) 即使指定了 overlay pcie-gen2，PCIe 仍卡在 Gen1 速度
* [AR-1416](https://armbian.atlassian.net/browse/AR-1416) Bullseye 桌面缺少字体，导致 Terminator 中字体奇怪
* [AR-1437](https://armbian.atlassian.net/browse/AR-1437) 更改 GitHub workflow 徽章路由
* [AR-1438](https://armbian.atlassian.net/browse/AR-1438) rockPi-S 补丁集覆盖主线设备树
* [AR-1439](https://armbian.atlassian.net/browse/AR-1439) Rockchip64 NanoPi 补丁覆盖主线 DTS
* [AR-1450](https://armbian.atlassian.net/browse/AR-1450) 某些设备上 MOTD 显示错误
* [AR-1463](https://armbian.atlassian.net/browse/AR-1463) 移除被添加到源代码中的代码，其在 rk3399-rock-pi-4.dts 中造成了混乱
* [AR-1467](https://armbian.atlassian.net/browse/AR-1467) Raspberry Pi 3 无法启动，4 可以启动
* [AR-1476](https://armbian.atlassian.net/browse/AR-1476) Nanopi R2S 缺少固件
* [AR-1482](https://armbian.atlassian.net/browse/AR-1482) 不要生成大于 16Gb 的 swap
* [AR-1522](https://armbian.atlassian.net/browse/AR-1522) 修复 6.0\+ 内核中发现的 SDIO 端口 irq 级别 Bug
* [AR-1524](https://armbian.atlassian.net/browse/AR-1524) 所有镜像都必须包含 cracklib 检查库
* [AR-1527](https://armbian.atlassian.net/browse/AR-1527) 更新 RTL8822CS 的补丁

## v22.11.4 (2023-01-23)

* [添加了 Bananapi R2 PRO 镜像](https://www.armbian.com/bananapi-r2-pro/)
* 内核更新

## v22.11.3 (2022-12-31)

* [添加了 Orange Pi 5 镜像](https://www.armbian.com/orangepi-5/)（WIP）
* [更新了 Bananapi M5/M2P 镜像](https://www.armbian.com/bananapi-m5/)
* [更新了 Orangepi Zero 2 镜像](https://www.armbian.com/orange-pi-zero-2/)

## v22.11.2 (2022-12-09)

* 重新添加 Nanopi Duo 镜像
* 重新生成 Rock 5b 镜像（更新内核）

## v22.11.1 (2022-12-03)

## 关闭的项目
* [AR-1278](https://armbian.atlassian.net/browse/AR-1278) 为内核 > 5.19.y 实现 plymouth
* [AR-1319](https://armbian.atlassian.net/browse/AR-1319) 将 Allwinner 引导加载器升级到 2022.08
* [AR-1335](https://armbian.atlassian.net/browse/AR-1335) 为 armhf 和 arm64 服务器 \+ 桌面镜像添加 gpiod 库
* [AR-1346](https://armbian.atlassian.net/browse/AR-1346) Grub 优化
* [AR-1355](https://armbian.atlassian.net/browse/AR-1355) 为 nand-sata-install 添加 UEFI 安装支持
* [AR-1362](https://armbian.atlassian.net/browse/AR-1362) 将 Bananapi M5 加入构建系统
* [AR-1389](https://armbian.atlassian.net/browse/AR-1389) 重构 u-boot 补丁
* [AR-1390](https://armbian.atlassian.net/browse/AR-1390) 添加 Riscv64 支持
* [AR-1399](https://armbian.atlassian.net/browse/AR-1399) 在 PR 中对变更文件启用 BASH linter
* [AR-1402](https://armbian.atlassian.net/browse/AR-1402) 在 Radxa Rock Pi 4 上正确启用 ES8316 音频

## 关闭的任务
* [AR-668](https://armbian.atlassian.net/browse/AR-668) 使用 extlinux.conf 替代传统的 boot.scr \+ 文本文件组合
* [AR-949](https://armbian.atlassian.net/browse/AR-949) 初始板卡配置
* [AR-977](https://armbian.atlassian.net/browse/AR-977) 为 rootfs 缓存添加软件包版本号
* [AR-1034](https://armbian.atlassian.net/browse/AR-1034) 添加缺失的 Docker 依赖
* [AR-1112](https://armbian.atlassian.net/browse/AR-1112) 添加 ZFS 仓库
* [AR-1301](https://armbian.atlassian.net/browse/AR-1301) 添加 Rockpi 4C plus
* [AR-1312](https://armbian.atlassian.net/browse/AR-1312) 清理 bootlogo 补丁
* [AR-1317](https://armbian.atlassian.net/browse/AR-1317) 从默认安装中移除 nfs-kernel-server
* [AR-1325](https://armbian.atlassian.net/browse/AR-1325) 将 Chromium 仓库和密钥也部署到 CLI 镜像
* [AR-1326](https://armbian.atlassian.net/browse/AR-1326) 在 postinst 脚本中为所有现有用户添加 SKEL 发行版
* [AR-1336](https://armbian.atlassian.net/browse/AR-1336) 修复壁纸在虚拟桌面中显示不正确的问题
* [AR-1337](https://armbian.atlassian.net/browse/AR-1337) 为 Debian Sid 重新启用 Thunderbird 邮件客户端
* [AR-1338](https://armbian.atlassian.net/browse/AR-1338) 为 Debian 构建添加 Codium
* [AR-1342](https://armbian.atlassian.net/browse/AR-1342) 在 x86 上用 Code 替换 Codium
* [AR-1343](https://armbian.atlassian.net/browse/AR-1343) 使用最新的 Ubuntu desktop 22.04 更新 UEFI 配置
* [AR-1349](https://armbian.atlassian.net/browse/AR-1349) 为桌面添加 Intel 声音固件
* [AR-1350](https://armbian.atlassian.net/browse/AR-1350) 弃用 Buster 和 Focal
* [AR-1351](https://armbian.atlassian.net/browse/AR-1351) 调整桌面支持状态
* [AR-1352](https://armbian.atlassian.net/browse/AR-1352) 为 Terminator 添加初始配置
* [AR-1353](https://armbian.atlassian.net/browse/AR-1353) 按应用分组为 Gnome x64 定义面板快捷键
* [AR-1373](https://armbian.atlassian.net/browse/AR-1373) 将 legacy 内核的 Rockchip 硬件随机数生成器移植到 Edge
* [AR-1376](https://armbian.atlassian.net/browse/AR-1376) 替换 Ubuntu PRO 广告
* [AR-1377](https://armbian.atlassian.net/browse/AR-1377) 为除最小化外的所有基础镜像添加 plymouth 软件包
* [AR-1388](https://armbian.atlassian.net/browse/AR-1388) 更改清理发布版本（purge releases）的 action
* [AR-1404](https://armbian.atlassian.net/browse/AR-1404) 更新 box86 和 box64

## 已解决的 Bug
* [AR-577](https://armbian.atlassian.net/browse/AR-577) 修复 Rockpi S 上的 USB 端口
* [AR-1060](https://armbian.atlassian.net/browse/AR-1060) 全新构建的镜像在 /etc/armbian-release 中没有 BRANCH 信息
* [AR-1186](https://armbian.atlassian.net/browse/AR-1186) 屏幕省电不工作
* [AR-1265](https://armbian.atlassian.net/browse/AR-1265) Rock PI-S 镜像无法从内置 EMMC \(SDNAND\) 启动
* [AR-1268](https://armbian.atlassian.net/browse/AR-1268) RockPI-S 的 WiFi 吞吐量只有 300K 字节/秒
* [AR-1269](https://armbian.atlassian.net/browse/AR-1269) RockPI 的 WiFi 每次启动被分配不同的 MAC 地址
* [AR-1305](https://armbian.atlassian.net/browse/AR-1305) CI 在 cron 中构建了错误的镜像
* [AR-1309](https://armbian.atlassian.net/browse/AR-1309) 一些镜像拒绝被构建，一些则损坏
* [AR-1310](https://armbian.atlassian.net/browse/AR-1310) 更新 JetHub D1 \(j100\) u-boot 补丁集
* [AR-1318](https://armbian.atlassian.net/browse/AR-1318) 替换 Github CLI 过期的 GPG 密钥
* [AR-1330](https://armbian.atlassian.net/browse/AR-1330) CLI 镜像可能空间耗尽
* [AR-1332](https://armbian.atlassian.net/browse/AR-1332) Docker 镜像中缺少依赖
* [AR-1334](https://armbian.atlassian.net/browse/AR-1334) Nanopi Neo3 在 EDGE 中没有 DT 文件
* [AR-1340](https://armbian.atlassian.net/browse/AR-1340) 在 UEFI 构建中禁用事件调试
* [AR-1341](https://armbian.atlassian.net/browse/AR-1341) Armbian Sid 的 XFCE 登录界面缺少壁纸
* [AR-1344](https://armbian.atlassian.net/browse/AR-1344) 软件包卸载位置错误
* [AR-1345](https://armbian.atlassian.net/browse/AR-1345) Thunderbird 32 位不复存在，重构——仅为 64 位提供
* [AR-1348](https://armbian.atlassian.net/browse/AR-1348) Pine64H b 和 NPI R1 无法构建 u-boot
* [AR-1363](https://armbian.atlassian.net/browse/AR-1363) armbian-kernel 中的内核冻结可能无法正常工作
* [AR-1374](https://armbian.atlassian.net/browse/AR-1374) Hostapd 需要变通处理
* [AR-1381](https://armbian.atlassian.net/browse/AR-1381) XU4：全新安装后，将根文件系统移到 f2fs eMMC 后无法启动
* [AR-1384](https://armbian.atlassian.net/browse/AR-1384) 修复 RTL8822CS 驱动。更新构建配置
* [AR-1385](https://armbian.atlassian.net/browse/AR-1385) Armbian 的密码规则令人烦恼
* [AR-1391](https://armbian.atlassian.net/browse/AR-1391) MOTD 未能正确显示消息
* [AR-1392](https://armbian.atlassian.net/browse/AR-1392) 更改 BSP 软件包时触发错误
* [AR-1393](https://armbian.atlassian.net/browse/AR-1393) 转换为 u-boot 在 riscv 上失败
* [AR-1394](https://armbian.atlassian.net/browse/AR-1394) 更新内核 meson mmc 驱动以从 dts 设置相位时钟
* [AR-1395](https://armbian.atlassian.net/browse/AR-1395) 不要向 CLI 镜像添加 PPA
* [AR-1398](https://armbian.atlassian.net/browse/AR-1398) 如果所选的 mkfs.xyz 未安装，nand-sata-install 必须以适当的错误信息失败
* [AR-1400](https://armbian.atlassian.net/browse/AR-1400) Raspberry Pi 无法启动
* [AR-1403](https://armbian.atlassian.net/browse/AR-1403) 安装时安装后处理有误
* [AR-1405](https://armbian.atlassian.net/browse/AR-1405) 使用 PPA 源时需要运行 install\_ppa\_prerequisites

## v22.08.8 (2022-10-29)

* 为 Odroid M1 添加测试镜像
* 更新 rockchip64 内核
* 重新生成 Rockpro64、Rock64、Nanopi M4、Nanopi M4V2、Bananapi、Bananapi PRO、Bananapi M2Plus 镜像

## v22.08.7 (2022-10-20)

* 重新生成 Rockpi S、Bananapi M1、PRO、M2+、M5、M64、UEFI、RPi4、ClockworkPi、Nanopi Neo3、Pinebook PRO、Renegade、Tinkerboard、OrangePi Zero、OrangePi Zero 2、OrangePi Zero plus 镜像
* [AR-1269](https://armbian.atlassian.net/browse/AR-1269) RockPI 的 WiFi 每次启动被分配不同的 MAC 地址
* [AR-1268](https://armbian.atlassian.net/browse/AR-1268) RockPI-S 的 WiFi 吞吐量只有 300K 字节/秒
* [AR-1265](https://armbian.atlassian.net/browse/AR-1265) Rock PI-S 镜像无法从内置 EMMC (SDNAND) 启动

## v22.08.5 (2022-10-14)

* 重新生成 arm64 和 x86 UEFI 镜像，改进了安装器

## v22.08 (2022-08-30)

### 已解决的 Bug

* [AR-1304](https://armbian.atlassian.net/browse/AR-1304) 内核源码变更导致启动画面损坏
* [AR-1299](https://armbian.atlassian.net/browse/AR-1299) Debian 首次登录时抛出 locale 垃圾信息
* [AR-1296](https://armbian.atlassian.net/browse/AR-1296) JetHub D1 u-boot 2022.07\+ Bug
* [AR-1295](https://armbian.atlassian.net/browse/AR-1295) 将 KDE plasma 切换到 Wayland
* [AR-1294](https://armbian.atlassian.net/browse/AR-1294) 从 Debian SID 中移除损坏的软件包
* [AR-1291](https://armbian.atlassian.net/browse/AR-1291) 多个无线驱动从 5.19.2 开始故障
* [AR-1287](https://armbian.atlassian.net/browse/AR-1287) Debian SID 软件包弃用
* [AR-1285](https://armbian.atlassian.net/browse/AR-1285) 主接口问题
* [AR-1282](https://armbian.atlassian.net/browse/AR-1282) 上游无线驱动已损坏
* [AR-1270](https://armbian.atlassian.net/browse/AR-1270) RockPi 无法承载桌面，因为它不输出视频
* [AR-1266](https://armbian.atlassian.net/browse/AR-1266) Media EDGE 和 media CURRENT 无法编译
* [AR-1263](https://armbian.atlassian.net/browse/AR-1263) 修复 armbian-led-state-save.sh 在没有 gpio led 的板子上的错误行为
* [AR-1235](https://armbian.atlassian.net/browse/AR-1235) 修复 NanoPi \(rk3399\) 板子在 rk3399-legacy 中缺少正确设备树文件的问题
* [AR-1224](https://armbian.atlassian.net/browse/AR-1224) AUFS 在 5.15.y 上损坏
* [AR-1206](https://armbian.atlassian.net/browse/AR-1206) Mozilla 团队的 Firefox 在 Focal 上不可用
* [AR-1203](https://armbian.atlassian.net/browse/AR-1203) Rock3a 只有一个推荐目标
* [AR-1202](https://armbian.atlassian.net/browse/AR-1202) Tinkerboard 在下载页面上只有一个推荐镜像
* [AR-1092](https://armbian.atlassian.net/browse/AR-1092) 某些 5.15.y / 5.16.y 上 Docker 不工作
* [AR-1037](https://armbian.atlassian.net/browse/AR-1037) 缺少一些仓库安装选项
* [AR-1025](https://armbian.atlassian.net/browse/AR-1025) Samba 超时并抛出错误
* [AR-982](https://armbian.atlassian.net/browse/AR-982) KDE plasma 上字体损坏 / 不可见
* [AR-932](https://armbian.atlassian.net/browse/AR-932) HDMI 规则在某些板子上可能造成麻烦

### Story

* [AR-1303](https://armbian.atlassian.net/browse/AR-1303) 合并下载目标
* [AR-1288](https://armbian.atlassian.net/browse/AR-1288) 将 DUT ip 地址移到数据库
* [AR-1284](https://armbian.atlassian.net/browse/AR-1284) 改进 GitHub 用户体验
* [AR-1277](https://armbian.atlassian.net/browse/AR-1277) 重构 rootfs 缓存系统
* [AR-1248](https://armbian.atlassian.net/browse/AR-1248) 添加创建缓存时的月份偏移支持
* [AR-1239](https://armbian.atlassian.net/browse/AR-1239) 首次登录时板子状态报告有误
* [AR-1238](https://armbian.atlassian.net/browse/AR-1238) Github Actions 微调
* [AR-1236](https://armbian.atlassian.net/browse/AR-1236) 添加镜像完整性检查脚本
* [AR-1230](https://armbian.atlassian.net/browse/AR-1230) 重构 rootfs 缓存系统
* [AR-1229](https://armbian.atlassian.net/browse/AR-1229) 启用代码安全分析
* [AR-1220](https://armbian.atlassian.net/browse/AR-1220) 直接在 Github 上创建每日镜像
* [AR-1130](https://armbian.atlassian.net/browse/AR-1130) 改进 Pull request 评审文化和参与度
* [AR-1081](https://armbian.atlassian.net/browse/AR-1081) 为 kernel.org git 搭建自有镜像
* [AR-580](https://armbian.atlassian.net/browse/AR-580) 在构建脚本仓库生成 CONTRIBUTION.md

### 关闭的子任务

* [AR-1231](https://armbian.atlassian.net/browse/AR-1231) 将 meson64 edge 内核更新到 5.19
* [AR-686](https://armbian.atlassian.net/browse/AR-686) 将 beta.armiban.com 迁移为重定向

### 关闭的任务

* [AR-1300](https://armbian.atlassian.net/browse/AR-1300) 添加补丁以支持 PiKVM
* [AR-1292](https://armbian.atlassian.net/browse/AR-1292) 执行论坛升级到最新版本
* [AR-1279](https://armbian.atlassian.net/browse/AR-1279) 将 Rockchip \(32 位\) edge 内核升级到 v5.19
* [AR-1272](https://armbian.atlassian.net/browse/AR-1272) 将不构建的 CSC 目标移到 EOS
* [AR-1251](https://armbian.atlassian.net/browse/AR-1251) 生成 rootfs 缓存时同时存储软件包版本
* [AR-1249](https://armbian.atlassian.net/browse/AR-1249) 为一些高性能板子启用 Debian Sid Gnome、Budgie 和 Cinnamon
* [AR-1237](https://armbian.atlassian.net/browse/AR-1237) 添加一个小工具帮助统一内核配置
* [AR-1232](https://armbian.atlassian.net/browse/AR-1232) JetHome：添加 JetHub D1p 支持
* [AR-1223](https://armbian.atlassian.net/browse/AR-1223) 桌面缺少计算器
* [AR-1211](https://armbian.atlassian.net/browse/AR-1211) 添加 rock-3a emmc 支持
* [AR-1210](https://armbian.atlassian.net/browse/AR-1210) 为 rock-3a 添加 spi 启动支持
* [AR-1182](https://armbian.atlassian.net/browse/AR-1182) Orange Pi 4 LTS 支持
* [AR-1132](https://armbian.atlassian.net/browse/AR-1132) 更新 meson64 edge&current 内核
* [AR-1127](https://armbian.atlassian.net/browse/AR-1127) 将构建列车 runner 更改为使用我们的 runner
* [AR-1073](https://armbian.atlassian.net/browse/AR-1073) 移除 /lib/build-all.sh
* [AR-1042](https://armbian.atlassian.net/browse/AR-1042) 在 CONTRIBUTION.md 中总结重要信息
* [AR-1028](https://armbian.atlassian.net/browse/AR-1028) 添加 rootfs / 工具链 bind mount 支持
* [AR-984](https://armbian.atlassian.net/browse/AR-984) 集成 Khadas 板子相关修复
* [AR-668](https://armbian.atlassian.net/browse/AR-668) 使用 extlinux.conf 替代传统的 boot.scr \+ 文本文件组合

## v22.05.4 (2022-07-14)

* 为具备能力的板子添加更多桌面风格（Budgie、Gnome、KDE Plasma、Xfce 和 Cinnamon）

## v22.05.3 (2022-06-23)

* 由于某些镜像中发现损坏，所有板子镜像均已重新构建
* 修复 Orange Pi 3 LTS 蓝牙支持
* [AR-1182](https://armbian.atlassian.net/browse/AR-1182) - 添加了 Orange Pi 4 LTS 板子镜像
* [AR-1228](https://armbian.atlassian.net/browse/AR-1228) - 将 Rockchip 系列板子的引导加载器升级到 22.04

## v22.05 (2022-05-28)

### 已解决的 Bug

* [AR-1204](https://armbian.atlassian.net/browse/AR-1204) - Orangepi R1plus-lts - USB3 以太网不工作
* [AR-1202](https://armbian.atlassian.net/browse/AR-1202) - Tinkerboard 在下载页面上只有一个推荐镜像
* [AR-1199](https://armbian.atlassian.net/browse/AR-1199) - Orangepizero2 legacy 镜像无法启动
* [AR-1197](https://armbian.atlassian.net/browse/AR-1197) - 即使发行版变体受支持，支持状态仍显示为不受支持（随机的 Focal 镜像）
* [AR-1196](https://armbian.atlassian.net/browse/AR-1196) - 主线内核补丁破坏了 5.15\+ 中的 spidev
* [AR-1195](https://armbian.atlassian.net/browse/AR-1195) - Odroid N2 legacy 内核镜像在 Jammy 上无法构建
* [AR-1194](https://armbian.atlassian.net/browse/AR-1194) - legacy 内核拒绝被添加到仓库
* [AR-1193](https://armbian.atlassian.net/browse/AR-1193) - 没有设备树 blobs 的镜像通过 CI 构建失败
* [AR-1192](https://armbian.atlassian.net/browse/AR-1192) - Allwinner H5 板子在 ATF 编译上失败
* [AR-1190](https://armbian.atlassian.net/browse/AR-1190) - Docker 镜像创建在 Jammy 宿主上失败
* [AR-1189](https://armbian.atlassian.net/browse/AR-1189) - U-boot xt-q8l-v10 legacy 在 CI 上构建失败
* [AR-1185](https://armbian.atlassian.net/browse/AR-1185) - Remmina 缺少 RDP 和 VNC 选项
* [AR-1178](https://armbian.atlassian.net/browse/AR-1178) - Docker 镜像创建已损坏
* [AR-1173](https://armbian.atlassian.net/browse/AR-1173) - 用于生成桌面的 Github action 未启动
* [AR-1172](https://armbian.atlassian.net/browse/AR-1172) - r8152 驱动在 5.15 和 5.17 上存在负载诱发 RX Bug
* [AR-1171](https://armbian.atlassian.net/browse/AR-1171) - Budgie 桌面在 Jammy 上构建失败
* [AR-1170](https://armbian.atlassian.net/browse/AR-1170) - 镜像切换到 beta 仓库有时失败
* [AR-1169](https://armbian.atlassian.net/browse/AR-1169) - Chromium 在 Jammy 桌面上无法安装
* [AR-1167](https://armbian.atlassian.net/browse/AR-1167) - 更新配置以支持 Linux 5.15.36
* [AR-1160](https://armbian.atlassian.net/browse/AR-1160) - 查找变更内核时总是有两个被标记为已变更
* [AR-1151](https://armbian.atlassian.net/browse/AR-1151) - 内核 5.10.y 需要调整补丁以支持启动画面
* [AR-1149](https://armbian.atlassian.net/browse/AR-1149) - Current 因软件包构建失败
* [AR-1148](https://armbian.atlassian.net/browse/AR-1148) - radxa zero 512MB \(无 eMMC\) 无法从 SD 加载 img
* [AR-1141](https://armbian.atlassian.net/browse/AR-1141) - Ubuntu Budgie 在 Focal Jammy / Focal 上失败
* [AR-1135](https://armbian.atlassian.net/browse/AR-1135) - 修复 armbian ramlog 不稳定问题
* [AR-1129](https://armbian.atlassian.net/browse/AR-1129) - Jammy 上的 Gnome 桌面无法启动
* [AR-1115](https://armbian.atlassian.net/browse/AR-1115) - Jammy 中的软件包差异
* [AR-1102](https://armbian.atlassian.net/browse/AR-1102) - 桌面软件包中缺少壁纸
* [AR-1097](https://armbian.atlassian.net/browse/AR-1097) - net: stmmac: dwmac-meson8b: 接口有时在启动时无法起来
* [AR-1091](https://armbian.atlassian.net/browse/AR-1091) - 8822bs 的无线驱动与 5.15.y 及以上版本不兼容
* [AR-1061](https://armbian.atlassian.net/browse/AR-1061) - udev HDMI 规则导致闪烁
* [AR-1033](https://armbian.atlassian.net/browse/AR-1033) - U-boot 软件包拒绝用 Docker 组装
* [AR-1015](https://armbian.atlassian.net/browse/AR-1015) - 工具链只能从单一源下载
* [AR-712](https://armbian.atlassian.net/browse/AR-712) - A20 上 framebuffer 损坏
* [AR-583](https://armbian.atlassian.net/browse/AR-583) - RK3328 DMC 驱动需要为内核 5.10 做小幅（希望如此）更新
* [AR-191](https://armbian.atlassian.net/browse/AR-191) - SATA 在 Banana 上不显示

### Story

* [AR-988](https://armbian.atlassian.net/browse/AR-988) - 添加运行 x86\_64 应用程序的支持
* [AR-775](https://armbian.atlassian.net/browse/AR-775) - 跟进上游，更新 Marvell A3700-utils-marvell 和 mv-ddr-marvell.git
* [AR-273](https://armbian.atlassian.net/browse/AR-273) - 改进 CI 自动化测试设施

### 关闭的任务

* [AR-1180](https://armbian.atlassian.net/browse/AR-1180) - 将 rk35xx-edge 合并到 rockchip64-edge
* [AR-1177](https://armbian.atlassian.net/browse/AR-1177) - 仅更新受支持的仓库
* [AR-1175](https://armbian.atlassian.net/browse/AR-1175) - Jetson nano 的温度监控
* [AR-1166](https://armbian.atlassian.net/browse/AR-1166) - 从第三方仓库添加 box86 软件包
* [AR-1165](https://armbian.atlassian.net/browse/AR-1165) - 更新 JetHub D1 u-boot 补丁
* [AR-1164](https://armbian.atlassian.net/browse/AR-1164) - 将 mvebu64 内核升级到 5.17.y
* [AR-1159](https://armbian.atlassian.net/browse/AR-1159) - 将 UEFI EDGE 内核升级到 5.17.y
* [AR-1150](https://armbian.atlassian.net/browse/AR-1150) - 调整哈希计算方法
* [AR-1132](https://armbian.atlassian.net/browse/AR-1132) - 更新 meson64 edge&current 内核
* [AR-1128](https://armbian.atlassian.net/browse/AR-1128) - 为 x86 桌面镜像添加 Nvidia 驱动
* [AR-1126](https://armbian.atlassian.net/browse/AR-1126) - 在合并请求时启用桌面编译
* [AR-1120](https://armbian.atlassian.net/browse/AR-1120) - 在 CI 流程中同步 beta 仓库
* [AR-1108](https://armbian.atlassian.net/browse/AR-1108) - 下载部分缺少以下板子的镜像
* [AR-1076](https://armbian.atlassian.net/browse/AR-1076) - 添加 Orangepi 3 LTS 支持
* [AR-1057](https://armbian.atlassian.net/browse/AR-1057) - 在下载页面宣传推荐目标
* [AR-1008](https://armbian.atlassian.net/browse/AR-1008) - 更新 amlogic u-boot 脚本中的变量以匹配默认 u-boot 变量名
* [AR-959](https://armbian.atlassian.net/browse/AR-959) - 尽可能统一 TAGS——尽量通用
* [AR-628](https://armbian.atlassian.net/browse/AR-628) - 升级 Meson64 u-boot
* [AR-296](https://armbian.atlassian.net/browse/AR-296) - 移除 apt 的压缩索引？

## v22.02 (2022-02-28)

### 已解决的 Bug

* [AR-1101](https://armbian.atlassian.net/browse/AR-1101) - DRM 补丁在 Rockchip 上失败
* [AR-1079](https://armbian.atlassian.net/browse/AR-1079) - Ubuntu archive redirector 未提供最佳服务
* [AR-1077](https://armbian.atlassian.net/browse/AR-1077) - 修复 RPi4 userland 音频
* [AR-1069](https://armbian.atlassian.net/browse/AR-1069) - 首次登录未选取正确的 shell
* [AR-1065](https://armbian.atlassian.net/browse/AR-1065) - Twitter 论坛注册不工作
* [AR-1063](https://armbian.atlassian.net/browse/AR-1063) - X86 桌面镜像未在 CI 中启用
* [AR-1062](https://armbian.atlassian.net/browse/AR-1062) - 选择仓库安装时可能未刷写 u-boot
* [AR-1055](https://armbian.atlassian.net/browse/AR-1055) - Aptly 仓库似乎已停止运营
* [AR-1048](https://armbian.atlassian.net/browse/AR-1048) - 升级时 Rpi 内核镜像未更新
* [AR-1043](https://armbian.atlassian.net/browse/AR-1043) - linux-firmware 仓库分支从 "master" 改为 "main"
* [AR-973](https://armbian.atlassian.net/browse/AR-973) - 更新到 2021.10 后 boot 构建失败
* [AR-871](https://armbian.atlassian.net/browse/AR-871) - Debian SID 壁纸损坏

### 故事

* [AR-1074](https://armbian.atlassian.net/browse/AR-1074) - 将所有 CURRENT 切换到 5.15.y，EDGE 切换到 5.16.y
* [AR-1009](https://armbian.atlassian.net/browse/AR-1009) - Armbian Framework 扩展和 UEFI 支持

### 关闭的任务

* [AR-1100](https://armbian.atlassian.net/browse/AR-1100) - 支持 Orange Pi R1 Plus LTS
* [AR-1084](https://armbian.atlassian.net/browse/AR-1084) - Debian 桌面上的 3D 支持
* [AR-1078](https://armbian.atlassian.net/browse/AR-1078) - 添加额外的论坛插件并调整设置
* [AR-1068](https://armbian.atlassian.net/browse/AR-1068) - 为 Focal 和 Jammy 添加 gnome-system-monitor
* [AR-1049](https://armbian.atlassian.net/browse/AR-1049) - 添加支持内核 5.15.y 的 ZFS
* [AR-1044](https://armbian.atlassian.net/browse/AR-1044) - 改进 Raspberry Pi 支持
* [AR-1041](https://armbian.atlassian.net/browse/AR-1041) - JetHome：修复 brcm \(AP6255\) 固件链接
* [AR-1040](https://armbian.atlassian.net/browse/AR-1040) - 重构 armbian-bsp-cli 软件包创建
* [AR-931](https://armbian.atlassian.net/browse/AR-931) - 使用 Docker 镜像构建内核
* [AR-893](https://armbian.atlassian.net/browse/AR-893) - 清理 rockchip64 u-boot 场景
* [AR-757](https://armbian.atlassian.net/browse/AR-757) - 添加 Raspberry Pi
* [AR-586](https://armbian.atlassian.net/browse/AR-586) - 为 Nanopi M4V2 实现风扇控制器

## v21.08 (2021-08-31)

### 已解决的 Bug

* [AR-886](https://armbian.atlassian.net/browse/AR-886) - u-boot 软件包命名
* [AR-885](https://armbian.atlassian.net/browse/AR-885) - Odroid C4 / HC4 启动失败
* [AR-881](https://armbian.atlassian.net/browse/AR-881) - 首次登录显示 "degraded"
* [AR-879](https://armbian.atlassian.net/browse/AR-879) - RK3328 5.10 \+ GPU 故障
* [AR-875](https://armbian.atlassian.net/browse/AR-875) - 主页修复
* [AR-874](https://armbian.atlassian.net/browse/AR-874) - 为 eBin 添加 SATA 修复
* [AR-873](https://armbian.atlassian.net/browse/AR-873) - khadas vim3 没有声音
* [AR-872](https://armbian.atlassian.net/browse/AR-872) - 将 u-boot 回退到上一个已知版本时，一些板子损坏
* [AR-867](https://armbian.atlassian.net/browse/AR-867) - H6 冻结
* [AR-863](https://armbian.atlassian.net/browse/AR-863) - 基于 H3 的板子也注意到 u-boot 不稳定
* [AR-862](https://armbian.atlassian.net/browse/AR-862) - 规范化 RK3399 xorg 配置
* [AR-857](https://armbian.atlassian.net/browse/AR-857) - Qemu 自定义钩子在非目标镜像上执行
* [AR-854](https://armbian.atlassian.net/browse/AR-854) - Pinebook PRO 桌面在 CI 中无法构建
* [AR-853](https://armbian.atlassian.net/browse/AR-853) - 制作 BSP 文件时缺少文件夹
* [AR-852](https://armbian.atlassian.net/browse/AR-852) - 放置壁纸时报错
* [AR-850](https://armbian.atlassian.net/browse/AR-850) - 在 XFCE4 桌面上禁用 XFWM 合成器以使其运行更流畅
* [AR-844](https://armbian.atlassian.net/browse/AR-844) - CI 选取了错误的内核
* [AR-835](https://armbian.atlassian.net/browse/AR-835) - Amlogic GLX 桌面失败
* [AR-834](https://armbian.atlassian.net/browse/AR-834) - edge v 网络异常
* [AR-833](https://armbian.atlassian.net/browse/AR-833) - Khadas Edge V 没有 HDMI 音频
* [AR-830](https://armbian.atlassian.net/browse/AR-830) - CI 需要在开始构建新镜像之前 rsync 缓存
* [AR-829](https://armbian.atlassian.net/browse/AR-829) - CI 流水线在签名 rootfs 缓存时找不到某些文件
* [AR-825](https://armbian.atlassian.net/browse/AR-825) - 修复 RK3399 上与 I2S 相关的错误
* [AR-824](https://armbian.atlassian.net/browse/AR-824) - Station 板子在内核 5.12.y 上 wifi 损坏
* [AR-823](https://armbian.atlassian.net/browse/AR-823) - Pine H64 无法启动内核 5.12.y
* [AR-822](https://armbian.atlassian.net/browse/AR-822) - Motd 错误报告不支持
* [AR-821](https://armbian.atlassian.net/browse/AR-821) - Docker 创建未能加载仓库密钥
* [AR-820](https://armbian.atlassian.net/browse/AR-820) - Odroid C2 音频补丁损坏
* [AR-819](https://armbian.atlassian.net/browse/AR-819) - Wireguard 仓库错误
* [AR-818](https://armbian.atlassian.net/browse/AR-818) - 通过 CI 构建选定镜像时，状态被改为 user-built
* [AR-816](https://armbian.atlassian.net/browse/AR-816) - Jeston Nano legacy 中缺少 ZRAM
* [AR-780](https://armbian.atlassian.net/browse/AR-780) - Nanopi R4S USB 损坏
* [AR-779](https://armbian.atlassian.net/browse/AR-779) - 新的 bsp 软件包是通用的。按分支变更不再起作用
* [AR-777](https://armbian.atlassian.net/browse/AR-777) - Docker 在 Hirsute 宿主上无法安装
* [AR-776](https://armbian.atlassian.net/browse/AR-776) - Tinkerboard legacy 启动有些麻烦
* [AR-774](https://armbian.atlassian.net/browse/AR-774) - Orangepi Lite 2 EDGE 失败
* [AR-770](https://armbian.atlassian.net/browse/AR-770) - 切换内核到 EDGE 时 U-boot 安装失败
* [AR-764](https://armbian.atlassian.net/browse/AR-764) - Htop 配置漏洞 / 安全风险
* [AR-749](https://armbian.atlassian.net/browse/AR-749) - Allwinner A20 在 5.12.y / 2021.04 上启动循环
* [AR-748](https://armbian.atlassian.net/browse/AR-748) - Headers 安装损坏
* [AR-747](https://armbian.atlassian.net/browse/AR-747) - Deeping Desktop 拒绝重启 / 关机
* [AR-744](https://armbian.atlassian.net/browse/AR-744) - Nanopi K2 S905 网络损坏
* [AR-741](https://armbian.atlassian.net/browse/AR-741) - Pinebook pro 桌面缺少调整
* [AR-740](https://armbian.atlassian.net/browse/AR-740) - Vnstat 抛出垃圾信息
* [AR-737](https://armbian.atlassian.net/browse/AR-737) - Jetson nano 在引导加载器编译时抛出一些错误
* [AR-736](https://armbian.atlassian.net/browse/AR-736) - Rockpi S u-boot 在 GCC-10 上无法构建
* [AR-713](https://armbian.atlassian.net/browse/AR-713) - 板子特定的桌面内容进入了通用桌面软件包
* [AR-593](https://armbian.atlassian.net/browse/AR-593) - Rockpi S 无法启动基于主线的内核

### 史诗

* [AR-788](https://armbian.atlassian.net/browse/AR-788) - 为部分 Khadas 设备添加官方支持

### 故事

* [AR-877](https://armbian.atlassian.net/browse/AR-877) - build\_all 需要按镜像分开的日志
* [AR-847](https://armbian.atlassian.net/browse/AR-847) - Tinkerboard 2 支持
* [AR-746](https://armbian.atlassian.net/browse/AR-746) - 将 EDGE 升级到 5.12.y
* [AR-734](https://armbian.atlassian.net/browse/AR-734) - Avnet MicroZed 的 CSC 支持
* [AR-214](https://armbian.atlassian.net/browse/AR-214) - CI 改进
* [AR-202](https://armbian.atlassian.net/browse/AR-202) - 移除打包补丁并引入自有打包方式
* [AR-42](https://armbian.atlassian.net/browse/AR-42) - 合并打包补丁

### 关闭的任务

* [AR-892](https://armbian.atlassian.net/browse/AR-892) - 将 Bullseye 提升为受支持
* [AR-890](https://armbian.atlassian.net/browse/AR-890) - 启用 3D 的桌面分析
* [AR-887](https://armbian.atlassian.net/browse/AR-887) - 重新启用 Debian Stretch 仓库更新
* [AR-882](https://armbian.atlassian.net/browse/AR-882) - 优化镜像压缩
* [AR-876](https://armbian.atlassian.net/browse/AR-876) - 将软件包列表排成一行
* [AR-869](https://armbian.atlassian.net/browse/AR-869) - 将 ZFS on Linux 升级到 v2.1.0 \(仅 Focal / Bionic\)
* [AR-865](https://armbian.atlassian.net/browse/AR-865) - 更新 Helios64 上 2.5G 网卡的驱动
* [AR-864](https://armbian.atlassian.net/browse/AR-864) - 将 EDGE 升级到 K5.13.y
* [AR-859](https://armbian.atlassian.net/browse/AR-859) - set - [apt.armbian.com](http://apt.armbian.com) - 将默认重定向改为 http 而非 https
* [AR-856](https://armbian.atlassian.net/browse/AR-856) - 基础 RC 分支构建支持
* [AR-846](https://armbian.atlassian.net/browse/AR-846) - 添加 Ubuntu 21.10 Impish
* [AR-794](https://armbian.atlassian.net/browse/AR-794) - Khadas Edge-V 支持
* [AR-793](https://armbian.atlassian.net/browse/AR-793) - Khadas VIM3L 支持
* [AR-792](https://armbian.atlassian.net/browse/AR-792) - Khadas VIM3 初步支持
* [AR-791](https://armbian.atlassian.net/browse/AR-791) - Khadas VIM2 支持
* [AR-790](https://armbian.atlassian.net/browse/AR-790) - Khadas VIM1 初步支持
* [AR-785](https://armbian.atlassian.net/browse/AR-785) - 将 Rockpi S 上的主线启动控制台移到 UART0
* [AR-784](https://armbian.atlassian.net/browse/AR-784) - 添加 Nvidia Jetson Nano legacy 内核
* [AR-782](https://armbian.atlassian.net/browse/AR-782) - 在 CLI 镜像上开箱即用提供 NFS 挂载功能
* [AR-778](https://armbian.atlassian.net/browse/AR-778) - 不要预装已淘汰的 apt-transport-https
* [AR-768](https://armbian.atlassian.net/browse/AR-768) - 将 Odroid XU4 EDGE 移到主线源码
* [AR-745](https://armbian.atlassian.net/browse/AR-745) - chroot 打包：将构建脚本作为独立函数
* [AR-743](https://armbian.atlassian.net/browse/AR-743) - 延迟首次运行自动登录
* [AR-732](https://armbian.atlassian.net/browse/AR-732) - 解锁 Ubuntu Hirsute 作为受支持目标
* [AR-714](https://armbian.atlassian.net/browse/AR-714) - 调整支持状态
* [AR-665](https://armbian.atlassian.net/browse/AR-665) - rk3399 补丁失败
* [AR-649](https://armbian.atlassian.net/browse/AR-649) - 为 5.11.y 添加 Rockchip VPU 支持
* [AR-635](https://armbian.atlassian.net/browse/AR-635) - 为 Zero2 添加 legacy 内核
* [AR-537](https://armbian.atlassian.net/browse/AR-537) - 创建 Armbian“虚拟”构建目标以在 VM 中运行
* [AR-519](https://armbian.atlassian.net/browse/AR-519) - Odroid N2 用于 edge 内核的主线 u-boot
* [AR-315](https://armbian.atlassian.net/browse/AR-315) - 在 armbian-install 中添加对 GPT 表的支持

## v21.05.6 (2021-06-21)

已解决的 Bug

更新了 Orangepi Zero 镜像

* [AR-593](https://armbian.atlassian.net/browse/AR-593) - Rockpi S 无法启动主线内核

## v21.05.3 (2021-05-24)

已解决的 Bug

* [AR-780](https://armbian.atlassian.net/browse/AR-780) - Nanopi R4S USB 损坏
* [AR-816](https://armbian.atlassian.net/browse/AR-780) - Jeston Nano legacy 中缺少 ZRAM

## v21.05.2 (2021-05-24)

已解决的 Bug

* [AR-748](https://armbian.atlassian.net/browse/AR-748) - Headers 安装损坏
* [AR-740](https://armbian.atlassian.net/browse/AR-740) - Vnstat 抛出垃圾信息
* [AR-764](https://armbian.atlassian.net/browse/AR-764) - 修复 Htop 安全问题

关闭的任务

ZFS 更新到 v2.0.4（在 32 位 Odroid HC1 和 64 位 N2、Focal 和 Bionic userland 上测试）
为大多数板子添加了带 EDGE Linux 5.12.y 的 Hirsute CLI 镜像

## v21.05 (2021-05-09)

已解决的 Bug

* [AR-730](https://armbian.atlassian.net/browse/AR-730) -          更新仓库时出现重复软件包错误

* [AR-729](https://armbian.atlassian.net/browse/AR-729) -          修复调整和 armbian-install 的分区对齐

* [AR-711](https://armbian.atlassian.net/browse/AR-711) -          Nanopi K2 / Odroids 上的网络问题

* [AR-709](https://armbian.atlassian.net/browse/AR-709) -          Tinkerboard 客户端连接时 AP 崩溃

* [AR-708](https://armbian.atlassian.net/browse/AR-708) -          编译 u-boot 缺少库

* [AR-707](https://armbian.atlassian.net/browse/AR-707) -          检测到错误的键盘码

* [AR-705](https://armbian.atlassian.net/browse/AR-705) -          构建旧 u-boot 时的编译问题

* [AR-698](https://armbian.atlassian.net/browse/AR-698) -          XU4 - current 内核与 docker 的异常

* [AR-697](https://armbian.atlassian.net/browse/AR-697) -          修复 Meson64 默认调频策略

* [AR-688](https://armbian.atlassian.net/browse/AR-688) -          Firefly 启动损坏

* [AR-674](https://armbian.atlassian.net/browse/AR-674) -          用户无法在 Gnome 上更改桌面壁纸

* [AR-666](https://armbian.atlassian.net/browse/AR-666) -          升级时 ZSH 被禁用

* [AR-662](https://armbian.atlassian.net/browse/AR-662) -          发行版支持状态未写入 /etc/armbian-release

* [AR-659](https://armbian.atlassian.net/browse/AR-659) -          Rootfs 镜像在构建期间 inode 耗尽

* [AR-653](https://armbian.atlassian.net/browse/AR-653) -          builder 与 gnome 的问题

* [AR-647](https://armbian.atlassian.net/browse/AR-647) -          无线驱动 8811CU 在 5.11.y 上损坏

* [AR-646](https://armbian.atlassian.net/browse/AR-646) -          Bootsplash 破坏 5.11.y 上的编译

* [AR-644](https://armbian.atlassian.net/browse/AR-644) -          无线驱动 8188 EU 自 5.9.y 起损坏并被禁用

* [AR-636](https://armbian.atlassian.net/browse/AR-636) -          Odroid N2+ 丢失了额外频率值

* [AR-585](https://armbian.atlassian.net/browse/AR-585) -          HDMI-CEC 在 rockchip64 Legacy 上不工作

* [AR-88](https://armbian.atlassian.net/browse/AR-88) -          Banana Pi M3 无法启动

已完成的项目

* [AR-694](https://armbian.atlassian.net/browse/AR-694) -          为桌面测试创建基于 Jira 的检查清单

* [AR-457](https://armbian.atlassian.net/browse/AR-457) -          启用原生 arm/arm64 构建

* [AR-454](https://armbian.atlassian.net/browse/AR-454) -          配合新框架使用的额外桌面配置

* [AR-444](https://armbian.atlassian.net/browse/AR-444) -          改进下载基础设施 第 2 阶段

* [AR-200](https://armbian.atlassian.net/browse/AR-200) -          改进桌面镜像

关闭的任务

* [AR-714](https://armbian.atlassian.net/browse/AR-714) -          调整支持状态

* [AR-710](https://armbian.atlassian.net/browse/AR-710) -          创建 imx edge 分支

* [AR-706](https://armbian.atlassian.net/browse/AR-706) -          将 Allwinner u-boot 升级到 2021.04

* [AR-704](https://armbian.atlassian.net/browse/AR-704) -          在 motd 中区分 edge 和普通镜像

* [AR-696](https://armbian.atlassian.net/browse/AR-696) -          改进 Nvidia Jetson Nano 支持

* [AR-673](https://armbian.atlassian.net/browse/AR-673) -          添加一些缺失的软件包

* [AR-670](https://armbian.atlassian.net/browse/AR-670) -          在内核源码之外为 linux-firmware 添加额外镜像

* [AR-667](https://armbian.atlassian.net/browse/AR-667) -          将 Meson64 DEV 移到 5.10.y

* [AR-657](https://armbian.atlassian.net/browse/AR-657) -          添加如何手动刷写引导加载器的说明

* [AR-656](https://armbian.atlassian.net/browse/AR-656) -          为缓存下载实现超时

* [AR-654](https://armbian.atlassian.net/browse/AR-654) -          修复 NanoPi M4V2 在 current 和 dev 上的稳定性问题

* [AR-651](https://armbian.atlassian.net/browse/AR-651) -          NanoPC-T4 legacy：启用 USB-C DisplayPort 和 eDP 输出

* [AR-648](https://armbian.atlassian.net/browse/AR-648) -          解决 mvebu 上的 GPIO 和 PWM 补丁

* [AR-645](https://armbian.atlassian.net/browse/AR-645) -          如果 rtl8812au 能从 master 构建，则将其从固定 commit ID 解绑

* [AR-643](https://armbian.atlassian.net/browse/AR-643) -          将 DEV 内核升级到 5.11.y

* [AR-634](https://armbian.atlassian.net/browse/AR-634) -          添加 Orangepi R1 Plus

* [AR-633](https://armbian.atlassian.net/browse/AR-633) -          在 sun8i-ce 平台上启用硬件 PRNG/TRNG/SHA

* [AR-613](https://armbian.atlassian.net/browse/AR-613) -          test/beta 镜像自动构建器

* [AR-612](https://armbian.atlassian.net/browse/AR-612) -          更新 pine64 安装说明

* [AR-600](https://armbian.atlassian.net/browse/AR-600) -          RK3399：添加多媒体和 OC overlay

* [AR-599](https://armbian.atlassian.net/browse/AR-599) -          为 rk3399 和 rockchip64 legacy 启用 HDMI-CEC 和 ISP1 摄像头支持

* [AR-369](https://armbian.atlassian.net/browse/AR-369) -          检查内核配置变更

## v21.02.4 (2021-04-04)

 添加 Nvidia Jetson Nano（社区支持目标）

重新构建 Odroid N2、H4、HC4 镜像

## v21.02.3 (2021-03-09)

 所有内核收到上游更新

 所有镜像均已重新构建

修复 meson64 系列（Odroid N2、C2、H4、HC4）上的重启问题

修复 ZSH 升级

NanoPC T4 的 Type-C DP 支持

* [AR-654](https://armbian.atlassian.net/browse/AR-654) -         current 和 dev 的 NanoPi M4V2 稳定性修复

Allwinner a20 在许多情况下无法初始化 hdmi / 已修复（所有镜像需要重新构建）

* [AR-660](https://armbian.atlassian.net/browse/AR-660) -         尝试提高 Helios64 上的稳定性

## v21.02.2 (2021-02-16)

 所有内核收到上游更新

* [AR-633](https://armbian.atlassian.net/browse/AR-633) -         在 sun8i-ce 平台上启用硬件 PRNG/TRNG/SHA

* [AR-636](https://armbian.atlassian.net/browse/AR-636) -         Odroid N2+ 丢失了额外频率值

## v21.02.1 (2021-02-03)

已完成的项目

* [AR-235](https://armbian.atlassian.net/browse/AR-235) -         实现设备树编辑器

* [AR-476](https://armbian.atlassian.net/browse/AR-476) -         为 Odroid N2 添加声音

* [AR-485](https://armbian.atlassian.net/browse/AR-485) -         改进多核编译

* [AR-487](https://armbian.atlassian.net/browse/AR-487) -         重做下载页面

* [AR-508](https://armbian.atlassian.net/browse/AR-508) -         添加 Odroid HC4

* [AR-546](https://armbian.atlassian.net/browse/AR-546) -         添加了 Pine64 Pinecube

* [AR-566](https://armbian.atlassian.net/browse/AR-566) -         添加 Nanopi R4S

* [AR-568](https://armbian.atlassian.net/browse/AR-568) -         添加 Orangepizero 2 WIP 目标

* [AR-571](https://armbian.atlassian.net/browse/AR-571) -         将 Meson64 DEV 移到 5.10.y

* [AR-589](https://armbian.atlassian.net/browse/AR-589) -         通过 armbian-zsh 软件包添加 ZShell

* [AR-590](https://armbian.atlassian.net/browse/AR-590) -         ZRAM 增强——将 swap 配置与 tmp 解耦

已解决的 Bug

* [AR-365](https://armbian.atlassian.net/browse/AR-365) -         Amlogic、Rockchip 设备上 4k 未被正确检测

* [AR-440](https://armbian.atlassian.net/browse/AR-440) -         特定条件下首次登录时显示错误

* [AR-512](https://armbian.atlassian.net/browse/AR-512) -         修复内核 5.10 上 Opi3 及其他带 phymode 设备的以太网

* [AR-514](https://armbian.atlassian.net/browse/AR-514) -         下载和校验不完全可靠

* [AR-547](https://armbian.atlassian.net/browse/AR-547) -         首次登录：添加了不存在的键盘变体

* [AR-548](https://armbian.atlassian.net/browse/AR-548) -         mvebu DFS 似乎导致高 I/O 下系统挂起

* [AR-557](https://armbian.atlassian.net/browse/AR-557) -         GCC 兼容性问题

* [AR-559](https://armbian.atlassian.net/browse/AR-559) -         首次登录脚本——并非所有 locale 都有 UTF8 编码

* [AR-565](https://armbian.atlassian.net/browse/AR-565) -         HC4 上的 SATA 未被识别

* [AR-570](https://armbian.atlassian.net/browse/AR-570) -         getty override.conf 中顺序不当

* [AR-584](https://armbian.atlassian.net/browse/AR-584) -         Nanopi M4V2 在加载蓝牙时挂起

* [AR-595](https://armbian.atlassian.net/browse/AR-595) -         Rockpi 4B 1GB 无法启动

* [AR-605](https://armbian.atlassian.net/browse/AR-605) -         Odroid C4 / HC4 启动问题

* [AR-606](https://armbian.atlassian.net/browse/AR-606) -         强制启动脚本更新抛出一些错误

* [AR-608](https://armbian.atlassian.net/browse/AR-608) -         构建外部（out-of-tree）模块损坏

* [AR-610](https://armbian.atlassian.net/browse/AR-610) -         Nanopi Neo2 black 有时 nic 不&#39;初始化

* [AR-615](https://armbian.atlassian.net/browse/AR-615) -         Helios64 在 LK5.x 上 2.5Gbps 接口不稳定

* [AR-616](https://armbian.atlassian.net/browse/AR-616) -         Ubuntu Bionic ZSH / BASH 切换问题

* [AR-617](https://armbian.atlassian.net/browse/AR-617) -         某些情况下 locale 检测无法正常工作

* [AR-627](https://armbian.atlassian.net/browse/AR-627) -         Ubuntu 更新覆盖了我们的欢迎界面

* [AR-629](https://armbian.atlassian.net/browse/AR-629) -         Odroid HC4 SATA 故障

* [AR-631](https://armbian.atlassian.net/browse/AR-631) -         Orangepi Zero2 网络损坏

* [AR-632](https://armbian.atlassian.net/browse/AR-632) -         桌面在第二次运行时加载失败

关闭的任务

* [AR-163](https://armbian.atlassian.net/browse/AR-163) -         系统性地清理发行版默认设置

* [AR-206](https://armbian.atlassian.net/browse/AR-206) -         改进 current 上 Renegade (roc-rk3328-cc) 的内存性能

* [AR-399](https://armbian.atlassian.net/browse/AR-399) -         改进 Pinebook PRO 支持

* [AR-467](https://armbian.atlassian.net/browse/AR-467) -         重新启用 AUFS 支持

* [AR-472](https://armbian.atlassian.net/browse/AR-472) -         添加 Ubuntu 20.10 Groovy 支持

* [AR-517](https://armbian.atlassian.net/browse/AR-517) -         将 Bionic 构建宿主标记为已弃用

* [AR-520](https://armbian.atlassian.net/browse/AR-520) -         在构建脚本中将 Rock64 移到 CSC

* [AR-525](https://armbian.atlassian.net/browse/AR-525) -         将 Rockchip 32 位升级到 5.9.y

* [AR-526](https://armbian.atlassian.net/browse/AR-526) -         将 mvebu-dev 内核移到 5.9+

* [AR-551](https://armbian.atlassian.net/browse/AR-551) -         更新风扇配置，启用网络 LED 并启用 UPS 定时器

* [AR-552](https://armbian.atlassian.net/browse/AR-552) -         为 Helios64 和 roc-rk3399-pc 重新启用 UHS SDR104 模式

* [AR-553](https://armbian.atlassian.net/browse/AR-553) -         更新 builder 以从 mirrors api 获取 web seeds

* [AR-554](https://armbian.atlassian.net/browse/AR-554) -         OdroidN2 以太网故障 第 2 部分

* [AR-556](https://armbian.atlassian.net/browse/AR-556) -         为 MOTD 添加 vnstat 和 ZFS 支持

* [AR-558](https://armbian.atlassian.net/browse/AR-558) -         将 mvebu current 切换到 K5.9

* [AR-563](https://armbian.atlassian.net/browse/AR-563) -         改进 headers 编译

* [AR-576](https://armbian.atlassian.net/browse/AR-576) -         在 RockpiS 上启用调试

* [AR-579](https://armbian.atlassian.net/browse/AR-579) -         提高 (oh-my)ZSH 加载速度

* [AR-587](https://armbian.atlassian.net/browse/AR-587) -         修复 rk3399 系列的内核切换

* [AR-594](https://armbian.atlassian.net/browse/AR-594) -         将 Meson64 u-boot 升级到 2020.10

* [AR-598](https://armbian.atlassian.net/browse/AR-598) -         将 rockchip64 u-boot 切换到 2020.10

* [AR-601](https://armbian.atlassian.net/browse/AR-601) -         将 sunxi-current 移到 5.10.y

* [AR-603](https://armbian.atlassian.net/browse/AR-603) -         为 roc-rk3399-pc 启用 SPI 启动选项

* [AR-607](https://armbian.atlassian.net/browse/AR-607) -         将 Meson64 Current 移到 5.10.y

* [AR-609](https://armbian.atlassian.net/browse/AR-609) -         将 Mvebu Current 移到 5.10.y

* [AR-611](https://armbian.atlassian.net/browse/AR-611) -         将 rockchip64-current 切换到 5.10.y

* [AR-614](https://armbian.atlassian.net/browse/AR-614) -         升级 ZFS 软件包

* [AR-618](https://armbian.atlassian.net/browse/AR-618) -         将 mvebu64 current 升级到 5.10.y

* [AR-619](https://armbian.atlassian.net/browse/AR-619) -         将 rockchip current 升级到 5.10.y

* [AR-620](https://armbian.atlassian.net/browse/AR-620) -         默认为 NanoPi R4S 启用网络链路 led

* [AR-622](https://armbian.atlassian.net/browse/AR-622) -         在 current 和 dev 中为 Station-M1 启用 DMC

* [AR-623](https://armbian.atlassian.net/browse/AR-623) -         在 dev 和 current 中为 Station P1 启用 RTC (hym8563)

* [AR-624](https://armbian.atlassian.net/browse/AR-624) -         提供一个选项以在首次登录时跳过自动检测

* [AR-628](https://armbian.atlassian.net/browse/AR-628) -         将 Meson64 u-boot 升级到 2021.01

* [AR-630](https://armbian.atlassian.net/browse/AR-630) -         将 Odroid XU4 DEV 升级到 5.10.y

## v20.11.10 (2021-01-25)

由于 torrent 系统损坏，所有镜像重新构建

## v20.11.9 (2021-01-23)

重建损坏的 Nanopi Neo buster 镜像，添加 Station M1 和 P1 legacy 镜像，Odroid XU4 更新

## v20.11.8 (2021-01-17)

* [AR-614](https://armbian.atlassian.net/browse/AR-614) -         将 Focal 和 Buster（仅 64 位）上的 ZFS 升级到 v2.0.1

## v20.11.7 (2021-01-06)

* [AR-605](https://armbian.atlassian.net/browse/AR-605) -         Odroid C4 / HC4 启动问题

所有镜像均已重新构建——上一次构建中有几个镜像损坏

## v20.11.6 (2021-01-03)

* [AR-601](https://armbian.atlassian.net/browse/AR-601) -         将 sunxi-current 移到 5.10.y

* [AR-235](https://armbian.atlassian.net/browse/AR-235) -         在 armbian-config 中实现设备树编辑器

* [AR-589](https://armbian.atlassian.net/browse/AR-589) -         添加 armbian-zsh 软件包

* [AR-590](https://armbian.atlassian.net/browse/AR-590) -         ZRAM 增强——将 swap 配置与 tmp 解耦

* [AR-554](https://armbian.atlassian.net/browse/AR-554) -         修复 Odroid N2 以太网故障

* [AR-556](https://armbian.atlassian.net/browse/AR-556) -         为 MOTD 添加 vnstat 和 ZFS 支持

* [AR-579](https://armbian.atlassian.net/browse/AR-579) -         提高 (oh-my)ZSH 加载速度

* [AR-512](https://armbian.atlassian.net/browse/AR-512) -         修复内核 5.10 上 Opi3 及其他带 phymode 设备的以太网

* [AR-547](https://armbian.atlassian.net/browse/AR-547) -         首次登录：添加了不存在的键盘变体

* [AR-565](https://armbian.atlassian.net/browse/AR-565) -         修复 HC4 上 SATA 未被识别的问题

* [AR-595](https://armbian.atlassian.net/browse/AR-595) -         修复 Rockpi 4B 1GB 无法启动的问题

## v20.11.5 (2020-12-31)

 [AR-566](https://armbian.atlassian.net/browse/AR-566) - 添加 Nanopi R4S 预览镜像

## v20.11.4 (2020-12-15)

* [重新添加 Helios64 上被误删的网络驱动](https://forum.armbian.com/topic/16476-eth1-25-vanished-upgrade-to-20113-5914-rockchip64/)
将 OpenHab 3 添加到 armbian-config 软件安装器

* [AR-587](https://armbian.atlassian.net/browse/AR-587) - 修复 rk3399 系列的内核切换

## v20.11.3 (2020-12-12)

Bug 修复版本

* [AR-559](https://armbian.atlassian.net/browse/AR-559) - 首次登录脚本——并非所有 locale 都有 UTF8 编码
* [AR-163](https://armbian.atlassian.net/browse/AR-163) - 系统性地清理发行版默认设置
* [AR-206](https://armbian.atlassian.net/browse/AR-206) - 改进 current 上 Renegade (roc-rk3328-cc) 的内存性能
* [AR-472](https://armbian.atlassian.net/browse/AR-472) - 添加 Ubuntu 20.10 Groovy 支持
* [AR-476](https://armbian.atlassian.net/browse/AR-476) - 为 Odroid N2 添加声音
* [AR-485](https://armbian.atlassian.net/browse/AR-485) - 改进多核编译
* [AR-487](https://armbian.atlassian.net/browse/AR-487) - 重做下载页面
* [AR-508](https://armbian.atlassian.net/browse/AR-508) - 添加 Odroid HC4
* [AR-514](https://armbian.atlassian.net/browse/AR-514) - 下载和校验不完全可靠
* [AR-517](https://armbian.atlassian.net/browse/AR-517) - 将 Bionic 构建宿主标记为已弃用
* [AR-525](https://armbian.atlassian.net/browse/AR-525) - 将 Rockchip 32 位升级到 5.9.y
* [AR-526](https://armbian.atlassian.net/browse/AR-526) - 将 mvebu-dev 内核移到 5.9+
* [AR-546](https://armbian.atlassian.net/browse/AR-546) - 添加了 Pine64 Pinecube
* [AR-547](https://armbian.atlassian.net/browse/AR-547) - 首次登录：添加了不存在的键盘变体
* [AR-548](https://armbian.atlassian.net/browse/AR-548) - mvebu DFS 似乎导致高 I/O 下系统挂起
* [AR-551](https://armbian.atlassian.net/browse/AR-551) - 更新风扇配置，启用网络 LED 并启用 UPS 定时器
* [AR-552](https://armbian.atlassian.net/browse/AR-552) - 为 Helios64 和 roc-rk3399-pc 重新启用 UHS SDR104 模式
* [AR-553](https://armbian.atlassian.net/browse/AR-553) - 更新 builder 以从 mirrors api 获取 web seeds
* [AR-556](https://armbian.atlassian.net/browse/AR-556) - 为 MOTD 添加 vnstat 和 ZFS 支持
* [AR-557](https://armbian.atlassian.net/browse/AR-557) - GCC 兼容性问题
* [AR-558](https://armbian.atlassian.net/browse/AR-558) - 将 mvebu current 切换到 K5.9
* [AR-563](https://armbian.atlassian.net/browse/AR-563) - 改进 headers 编译
* [AR-565](https://armbian.atlassian.net/browse/AR-565) - HC4 上的 SATA 未被识别
* [AR-568](https://armbian.atlassian.net/browse/AR-568) - 添加 Orangepizero 2 WIP 目标
* [AR-570](https://armbian.atlassian.net/browse/AR-570) - getty override.conf 中顺序不当
* [AR-571](https://armbian.atlassian.net/browse/AR-571) - 将 Meson64 DEV 移到 5.10.y

## v20.11.1 (2020-12-04)

* [AR-551](https://armbian.atlassian.net/browse/AR-551) - 更新风扇配置，启用网络 LED 并启用 UPS 定时器
* [AR-565](https://armbian.atlassian.net/browse/AR-565) - HC4 上的 SATA 未被识别
更新 Odroid C4/HC4、Helios64、Rockpi 4* 镜像和 rockchip64 内核

## v20.11 (2020-11-24)

已完成的项目

* [AR-2](https://armbian.atlassian.net/browse/AR-2) - 改进下载基础设施 第 1 阶段
* [AR-151](https://armbian.atlassian.net/browse/AR-151) - 集成 JMCC 多媒体脚本
* [AR-230](https://armbian.atlassian.net/browse/AR-230) - 决定如何处置电视盒子
* [AR-412](https://armbian.atlassian.net/browse/AR-412) - 更新 Odroid XU4 内核
* [AR-424](https://armbian.atlassian.net/browse/AR-424) - 改进 HTOP 配置
* [AR-456](https://armbian.atlassian.net/browse/AR-456) - 将 Allwinner u-boot 升级到 2020.10
* [AR-476](https://armbian.atlassian.net/browse/AR-476) - 为 Odroid N2 添加声音
* [AR-485](https://armbian.atlassian.net/browse/AR-485) - 改进多核编译
* [AR-508](https://armbian.atlassian.net/browse/AR-508) - 添加 Odroid HC4
* [AR-509](https://armbian.atlassian.net/browse/AR-509) - 将 meson64 升级到 5.9.y
* [AR-510](https://armbian.atlassian.net/browse/AR-510) - 将 meson（Odroid C1）移到 5.9.y
* [AR-532](https://armbian.atlassian.net/browse/AR-532) - 将 Odroid C4 从 legacy u-boot 转向主线

已解决的 Bug

* [AR-314](https://armbian.atlassian.net/browse/AR-314) - 下载页面上指向 SHA 文件的链接有误
* [AR-372](https://armbian.atlassian.net/browse/AR-372) - Meson64 内核 5.7 重启失败
* [AR-373](https://armbian.atlassian.net/browse/AR-373) - Rock64 没有 HDMI（必须拔掉）
* [AR-382](https://armbian.atlassian.net/browse/AR-382) - 修复更大内存设备上 zram 的创建
* [AR-391](https://armbian.atlassian.net/browse/AR-391) - 重启后“需要重启”的警告不消失
* [AR-407](https://armbian.atlassian.net/browse/AR-407) - 首次登录脚本中的 Bug
* [AR-417](https://armbian.atlassian.net/browse/AR-417) - Bullseye 中的 HTOP 需要更高的软件包版本
* [AR-420](https://armbian.atlassian.net/browse/AR-420) - GPIO SPI 补丁在 Rockchip64 上失败
* [AR-422](https://armbian.atlassian.net/browse/AR-422) - 升级时显示的版本不正确
* [AR-425](https://armbian.atlassian.net/browse/AR-425) - 调整已完成但消息不消失
* [AR-428](https://armbian.atlassian.net/browse/AR-428) - Firefox 初始配置位置与 ESR 变体不同
* [AR-436](https://armbian.atlassian.net/browse/AR-436) - Rockpi S 在 postinst 脚本中报告一些错误
* [AR-437](https://armbian.atlassian.net/browse/AR-437) - MOTD 外观问题
* [AR-439](https://armbian.atlassian.net/browse/AR-439) - 自动重建将镜像状态设为 USER_BUILT
* [AR-441](https://armbian.atlassian.net/browse/AR-441) - Odroid C4 legacy 启动脚本问题
* [AR-452](https://armbian.atlassian.net/browse/AR-452) - 修复首次启动的 locale 选择并添加桌面语言切换
* [AR-459](https://armbian.atlassian.net/browse/AR-459) - Bullseye 桌面缺少软件包 libreoffice-style-tango
* [AR-471](https://armbian.atlassian.net/browse/AR-471) - 缓解 Git 服务器故障
* [AR-482](https://armbian.atlassian.net/browse/AR-482) - Htop 对普通用户不显示 CPU 速度，但对 root 显示正常
* [AR-484](https://armbian.atlassian.net/browse/AR-484) - Odroid C4 拒绝启动
* [AR-491](https://armbian.atlassian.net/browse/AR-491) - Helios4 上的 LED 不工作
* [AR-493](https://armbian.atlassian.net/browse/AR-493) - 补丁未被创建
* [AR-494](https://armbian.atlassian.net/browse/AR-494) - 修复 armbian-hardware-opitimization 未被运行
* [AR-505](https://armbian.atlassian.net/browse/AR-505) - armbian-hardware-optimization：eth0 调整在 eth0 出现在 /proc/interrupts 之前就已应用
* [AR-527](https://armbian.atlassian.net/browse/AR-527) - Rockchip 32 位源码被移除了
* [AR-528](https://armbian.atlassian.net/browse/AR-528) - 改进从仓库创建镜像
* [AR-529](https://armbian.atlassian.net/browse/AR-529) - Z28 PRO 设备树在主线中不存在

关闭的任务

* [AR-284](https://armbian.atlassian.net/browse/AR-284) - 讨论是否有更干净的方式安装 Chromium
* [AR-350](https://armbian.atlassian.net/browse/AR-350) - 将 rock64 切换到主线 u-boot
* [AR-351](https://armbian.atlassian.net/browse/AR-351) - 将 rockpro64 切换到主线 u-boot
* [AR-363](https://armbian.atlassian.net/browse/AR-363) - 将 mvebu current 切换到 K5.8.y
* [AR-380](https://armbian.atlassian.net/browse/AR-380) - 重新审视 RTL8812AU 驱动
* [AR-387](https://armbian.atlassian.net/browse/AR-387) - 在 dev/current 中将 rk3399-bluetooth 服务切换为 btbcm 以加载固件/patchram
* [AR-388](https://armbian.atlassian.net/browse/AR-388) - XU4 - 引入新的内存调频补丁并重新启用
* [AR-390](https://armbian.atlassian.net/browse/AR-390) - 添加 Radxa Rockpi 4C
* [AR-400](https://armbian.atlassian.net/browse/AR-400) - 在 rockchip64-legacy 中启用 overlays
* [AR-401](https://armbian.atlassian.net/browse/AR-401) - 为 ROCK Pi 4 启用创建 SPI flash u-boot 镜像
* [AR-403](https://armbian.atlassian.net/browse/AR-403) - 在 rk3399-legacy 中启用 overlays
* [AR-404](https://armbian.atlassian.net/browse/AR-404) - 将 renegade 切换到主线 u-boot
* [AR-409](https://armbian.atlassian.net/browse/AR-409) - 将 imx6 current 内核移到 5.8.y
* [AR-413](https://armbian.atlassian.net/browse/AR-413) - 提高 Helios64 eMMC 模块的可靠性
* [AR-415](https://armbian.atlassian.net/browse/AR-415) - 提高 Helios64 的重启可靠性
* [AR-416](https://armbian.atlassian.net/browse/AR-416) - 将 Rockchip 32 位移到 5.8.y
* [AR-419](https://armbian.atlassian.net/browse/AR-419) - 为 Nanopi Neo3 添加专用 DT
* [AR-445](https://armbian.atlassian.net/browse/AR-445) - systemd-journal 未随 armbian-ramlog 轮转
* [AR-458](https://armbian.atlassian.net/browse/AR-458) - 更新板子支持状态
* [AR-461](https://armbian.atlassian.net/browse/AR-461) - 将 Armbian 添加到 Neofetch
* [AR-462](https://armbian.atlassian.net/browse/AR-462) - 调整 helios64 设备树名称以匹配上游 Linux
* [AR-464](https://armbian.atlassian.net/browse/AR-464) - 将 Libre Computer Renegade 移到主线 u-boot
* [AR-472](https://armbian.atlassian.net/browse/AR-472) - 添加 Ubuntu 20.10 Groovy 支持
* [AR-473](https://armbian.atlassian.net/browse/AR-473) - 添加交互式选项以使用 Armbian 仓库中预编译的软件包
* [AR-477](https://armbian.atlassian.net/browse/AR-477) - rockchip64 板子的高级恢复选项
* [AR-483](https://armbian.atlassian.net/browse/AR-483) - 修复 ROCK Pi 4C 上的模拟（3.5 jack）音频
* [AR-490](https://armbian.atlassian.net/browse/AR-490) - 在 Odroid N2 上启用 RTC
* [AR-495](https://armbian.atlassian.net/browse/AR-495) - 允许使用内核 5.8.17+ 和 5.9.2+ 构建镜像
* [AR-499](https://armbian.atlassian.net/browse/AR-499) - 为 G12/Odroidn2 启用 Watchdog
* [AR-504](https://armbian.atlassian.net/browse/AR-504) - Helios64：将 fusb302 驱动切换到主线并启用 TypeC 上的 DP
* [AR-511](https://armbian.atlassian.net/browse/AR-511) - 将 rockchip64-current 切换到 linux 5.9.y
* [AR-513](https://armbian.atlassian.net/browse/AR-513) - 提升 Odroid XU4 内核
* [AR-515](https://armbian.atlassian.net/browse/AR-515) - 将 imx6 升级到 5.9.y
* [AR-521](https://armbian.atlassian.net/browse/AR-521) - 用 rsync 替换 mv
* [AR-522](https://armbian.atlassian.net/browse/AR-522) - 允许为 Rockchip64 的 dwmac 接口设置 MTU
* [AR-523](https://armbian.atlassian.net/browse/AR-523) - 启用 CONFIG_TARGET_CORE 以支持 iSCSI target
* [AR-524](https://armbian.atlassian.net/browse/AR-524) - 升级 rockpis legacy 内核
* [AR-531](https://armbian.atlassian.net/browse/AR-531) - 检查为何禁用一个 update-initramfs 会破坏更新时 Ubuntu initrd 的生成

## v20.08.22 (2020-11-8)

添加了 Odroid HC4 的 WIP 镜像
更新了 Odroid C4、N2、C2、Lafrite、Lepotato、KVIM1 镜像

## v20.08.13 (2020-10-19)

* [AR-363](https://armbian.atlassian.net/browse/AR-363) - 将 mvebu current 切换到 K5.8.y
* [AR-466](https://armbian.atlassian.net/browse/AR-466) - 在 Helios64 上启用 Recovery 按钮
* [AR-416](https://armbian.atlassian.net/browse/AR-416) - 将 Rockchip 32 位移到 5.8.y
* [AR-476](https://armbian.atlassian.net/browse/AR-476) - 为 Odroid N2 添加声音
更新所有内核
重新构建 Helios4、Helios64 和 Odroid N2 镜像

## v20.08.11 (2020-10-16)

* [AR-465](https://armbian.atlassian.net/browse/AR-465) - Helios64 无法从 eMMC 启动
启用 Ubuntu 20.10 Groovy 作为 CSC 构建选项（需要构建参数 EXPERT="yes"）
将 Allwinner 平台上的 u-boot 加载器更新到 2020.10
更新所有内核
更新 Helios 64 镜像
添加从仓库中预构建软件包构建镜像的选项，在无需重建内核的情况下可大幅缩短构建时间

## v20.08.8 (2020-10-05)

* [AR-463](https://armbian.atlassian.net/browse/AR-463) - 提高 Helios64 稳定性，更新镜像
调整 Helios64 设备树名称以匹配上游 Linux

## v20.08.4 (2020-09-23)

* [AR-399](https://armbian.atlassian.net/browse/AR-399) - 改进 Pinebook PRO 支持，更新镜像
更新 Helios64 镜像

## v20.08.3 (2020-09-21)

* 将基于主线内核的镜像更新到 Linux 5.8.10
* 所有其他内核更新到各自的最新版本
* 改进 htop，动态显示网络状态、GPU 温度，改进 CPU 速度显示
* 修复 usbip 以通过网络共享 usb
* 修复 Odroid C4 启动脚本 Bug；添加正常和更高的 CPU 速度
* 为 Helios64 添加许多改进
* 在 XU4、meson64 (Odroid N2/N2+) 和 rockchip64/32 的 htop 中启用 GPU 温度
* 修复 Firefox 初始配置
* 修复 Rockchip64 网卡的 tx offloading
* 将 rockchip 32 位移到 5.8.y（Tinkerboard / MiQi）
* 通过混合 OPP 提高 RK3399 稳定性
* 修复一批与加密根文件系统相关的 Bug
* 为 mvebu64 / Espressobin 启用硬件看门狗支持
* motd 的外观修复
* 默认为 Nanopi Neo3 启用 I2S 和 spdif
* 修复 ZRAM 显示上的内存计算错误
* 修复阻止运行 xrdp 的 firstlogin Bug
* 将 Espressobin 内核移到 5.8.y
* 调整 / 修复 Kali Linux wifi 注入补丁

已知 Bug：

* 一些 Rockpro64 板子在升级时有麻烦
* Bananapi M3 eMMC 无法从 eMMC 启动（已有解决方案）
* 一些板子上 H6 稳定性问题
* RockpiS 升级时显示一些错误但升级成功
* 基于主线的 meson64 板子上的 4K 和音频

## v20.08 (2020-08-20)

已完成的项目

* [AR-45](https://armbian.atlassian.net/browse/AR-45) - 让首次登录更加用户友好
* [AR-71](https://armbian.atlassian.net/browse/AR-71) - 创建文档：我们将如何使用 Jira
* [AR-182](https://armbian.atlassian.net/browse/AR-182) - 统一 / 合并内核配置
* [AR-201](https://armbian.atlassian.net/browse/AR-201) - 引入 CI 自动化测试设施
* [AR-227](https://armbian.atlassian.net/browse/AR-227) - 将 Espressobin current 移到 K5.6
* [AR-313](https://armbian.atlassian.net/browse/AR-313) - 离线模式工作能力
* [AR-320](https://armbian.atlassian.net/browse/AR-320) - Rockpi E 的初步支持
* [AR-324](https://armbian.atlassian.net/browse/AR-324) - 添加 Rockchip RK322X SoC 支持
* [AR-328](https://armbian.atlassian.net/browse/AR-328) - Meson64 将 current 移到 5.7.y
* [AR-329](https://armbian.atlassian.net/browse/AR-329) - 将 sunxi dev 目标切换到内核 5.7
* [AR-331](https://armbian.atlassian.net/browse/AR-331) - 启用内核启动画面作为选项
* [AR-335](https://armbian.atlassian.net/browse/AR-335) - 改进补丁制作
* [AR-392](https://armbian.atlassian.net/browse/AR-392) - 添加 Odroid N2+
* [AR-402](https://armbian.atlassian.net/browse/AR-402) - 添加 Helios64

已解决的 Bug

* [AR-282](https://armbian.atlassian.net/browse/AR-282) - Rockpi 4B 1Gb 无法启动现代内核 / u-boot
* [AR-295](https://armbian.atlassian.net/browse/AR-295) - Odroid C2：升级后没有 USB 设备
* [AR-298](https://armbian.atlassian.net/browse/AR-298) - 缺少默认 SElinux 策略
* [AR-303](https://armbian.atlassian.net/browse/AR-303) - 为 BPI M2 zero 创建下载页面
* [AR-305](https://armbian.atlassian.net/browse/AR-305) - K-worker 在 Allwinner 设备上产生负载
* [AR-319](https://armbian.atlassian.net/browse/AR-319) - Armbian config 切换内核失败
* [AR-330](https://armbian.atlassian.net/browse/AR-330) - Shell 检查 Bug
* [AR-332](https://armbian.atlassian.net/browse/AR-332) - 构建所有内核时有时构建失败
* [AR-337](https://armbian.atlassian.net/browse/AR-337) - Odroid XU4 在所有内核 5.x 上 Memcopy 慢，80MB/sec 而非 370+MB/sec
* [AR-338](https://armbian.atlassian.net/browse/AR-338) - Bananapi R2 完全无法启动
* [AR-340](https://armbian.atlassian.net/browse/AR-340) - 修复 Nanopi M4V2 上的 WiFi
* [AR-348](https://armbian.atlassian.net/browse/AR-348) - 确认 RK3399 TcpOffloading Bug
* [AR-352](https://armbian.atlassian.net/browse/AR-352) - 修复 H3 板子上的随机 MAC
* [AR-354](https://armbian.atlassian.net/browse/AR-354) - 支持用户提供的 EDID 固件
* [AR-355](https://armbian.atlassian.net/browse/AR-355) - 反向移植 Linux v5.8 fbtft/fb_st7789v 反色、正确的 gamma
* [AR-356](https://armbian.atlassian.net/browse/AR-356) - 构建多个 u-boot 目标会中断
* [AR-371](https://armbian.atlassian.net/browse/AR-371) - H6 上 CPU 调频损坏
* [AR-378](https://armbian.atlassian.net/browse/AR-378) - 为初始内存盘增加地址空间
* [AR-381](https://armbian.atlassian.net/browse/AR-381) - Debian Bullseye 上缺少 selinux-policy-default
* [AR-393](https://armbian.atlassian.net/browse/AR-393) - 首次运行时询问设置 locale

关闭的任务

* [AR-28](https://armbian.atlassian.net/browse/AR-28) - 添加了新的 GCC 编译器
* [AR-225](https://armbian.atlassian.net/browse/AR-225) - 为 BOARD 和 FAMILY 引入 PACKAGE_LIST
* [AR-300](https://armbian.atlassian.net/browse/AR-300) - 为 OrangePi 4 启用 HDMI 音频
* [AR-317](https://armbian.atlassian.net/browse/AR-317) - 将 Odroid XU4 dev 移到主线 + 补丁
* [AR-318](https://armbian.atlassian.net/browse/AR-318) - 升级 Odroid XU4 legacy 内核
* [AR-321](https://armbian.atlassian.net/browse/AR-321) - 将 Meson（C1）current 升级到 5.7.y
* [AR-323](https://armbian.atlassian.net/browse/AR-323) - 允许 Rockpi S 安装到 SD NAND
* [AR-326](https://armbian.atlassian.net/browse/AR-326) - 使 ROCK Pi E 的 USB3 支持与其他 rk3328 板子看齐
* [AR-327](https://armbian.atlassian.net/browse/AR-327) - 将 imx6 current 内核升级到 5.7.y
* [AR-333](https://armbian.atlassian.net/browse/AR-333) - 更新 Odroid XU4 内核
* [AR-334](https://armbian.atlassian.net/browse/AR-334) - 清理启动环境文件
* [AR-336](https://armbian.atlassian.net/browse/AR-336) - 添加对廉价 2.5GB USB 网络接口的支持
* [AR-341](https://armbian.atlassian.net/browse/AR-341) - N2 CPU 亲和性后续跟进
* [AR-349](https://armbian.atlassian.net/browse/AR-349) - 为 rockchip64 和 rk3399 将主线 u-boot 更新到 v2020.07
* [AR-357](https://armbian.atlassian.net/browse/AR-357) - G12B 的 IRQ 亲和性改进
* [AR-358](https://armbian.atlassian.net/browse/AR-358) - 添加 Neo 3 的初步支持
* [AR-361](https://armbian.atlassian.net/browse/AR-361) - 更新 Odroid XU4 boot.ini
* [AR-362](https://armbian.atlassian.net/browse/AR-362) - Allwinner A10、A20、A31 的 HDMI 声音支持
* [AR-364](https://armbian.atlassian.net/browse/AR-364) - 将 sunxi legacy 改为 5.4.y，current 改为 5.7.y
* [AR-366](https://armbian.atlassian.net/browse/AR-366) - 将 rockchip/64 current 移到 5.7.y
* [AR-383](https://armbian.atlassian.net/browse/AR-383) - Tapatalk 插件升级
* [AR-389](https://armbian.atlassian.net/browse/AR-389) - 添加 PACKAGE_LIST_BOARD_REMOVE 选项

## v20.05.7 (2020-07-02)

* [AR-308](https://armbian.atlassian.net/browse/AR-308) - 在 rk3399 板子的 u-boot 中禁用 HDMI
* [AR-338](https://armbian.atlassian.net/browse/AR-338) - Bananapi R2 完全无法启动
* [AR-337](https://armbian.atlassian.net/browse/AR-337) - Odroid XU4 在所有内核 5.x 上 Memcopy 慢，80MB/sec 而非 370+MB/sec
更新以下镜像：NanoPC T4、Nanopi M4、Nanopi M4v2、Nanopi Neo4、Orangepi 4、Firefly RK3399、Bananapi R2、Odroid XU4

## v20.05.6 (2020-06-19)

* [AR-324](https://armbian.atlassian.net/browse/AR-324) - 添加 Rockchip RK322X SoC 支持
* [AR-320](https://armbian.atlassian.net/browse/AR-320) - Rockpi E 的初步支持
* [AR-323](https://armbian.atlassian.net/browse/AR-323) - 允许 Rockpi S 安装到 SD NAND

## v20.05.5

从未发布/已跳过

## v20.05.4 (2020-06-16)

* [AR-311](https://armbian.atlassian.net/browse/AR-311) - Focal 上 Initrd 可能损坏的后续修复

## v20.05.3 (2020-06-10)

* [AR-300](https://armbian.atlassian.net/browse/AR-300) - 为 OrangePi 4 启用 HDMI 音频
* [AR-305](https://armbian.atlassian.net/browse/AR-305) - K-worker 在 Allwinner 设备上产生负载
* [AR-282](https://armbian.atlassian.net/browse/AR-282) - Rockpi 4B 1Gb 无法启动现代内核 / u-boot

## v20.05.2 (2020-06-05)

* [AR-294](https://armbian.atlassian.net/browse/AR-294) - Focal 上 Initrd 可能损坏

## v20.05.1 (2020-05-31)

Kagu

已完成的项目

* [AR-108](https://armbian.atlassian.net/browse/AR-108) - 将剩余内核升级到 5.4.y
* [AR-158](https://armbian.atlassian.net/browse/AR-158) - 更新第三方无线驱动
* [AR-159](https://armbian.atlassian.net/browse/AR-159) - 在 mvebu 系列上将 fake-hwclock 切换为硬件 RTC
* [AR-168](https://armbian.atlassian.net/browse/AR-168) - 添加 NanoPi R2S 板子支持
* [AR-180](https://armbian.atlassian.net/browse/AR-180) - 更新 5.4.y 以下内核上的 Wireguard 驱动
* [AR-184](https://armbian.atlassian.net/browse/AR-184) - 改进 Rockchip RK3399 设备上的缓慢启动
* [AR-185](https://armbian.atlassian.net/browse/AR-185) - 更改下载镜像的压缩格式
* [AR-190](https://armbian.atlassian.net/browse/AR-190) - 更新 RTL88x2BU 的无线驱动
* [AR-196](https://armbian.atlassian.net/browse/AR-196) - 在可能的情况下将 u-boot 升级到 2020.04
* [AR-201](https://armbian.atlassian.net/browse/AR-201) - 引入 CI 自动化测试设施
* [AR-207](https://armbian.atlassian.net/browse/AR-207) - 将 rockpis-dev 合并到 rockchip64
* [AR-208](https://armbian.atlassian.net/browse/AR-208) - 整合 mvebu 系列的 u-boot 变体
* [AR-210](https://armbian.atlassian.net/browse/AR-210) - 为 Rockchip RK3288 设备添加更多 HDMI 分辨率支持
* [AR-215](https://armbian.atlassian.net/browse/AR-215) - 将 meson64 dev 分支移到 5.6.y
* [AR-221](https://armbian.atlassian.net/browse/AR-221) - 将 imx6 current 升级到 5.6.y
* [AR-222](https://armbian.atlassian.net/browse/AR-222) - 将 Docker 镜像构建移植到 Ubuntu 20.04
* [AR-226](https://armbian.atlassian.net/browse/AR-226) - 添加 Hardkernel Odroid C4 主线 u-boot / 内核
* [AR-236](https://armbian.atlassian.net/browse/AR-236) - 将 Meson64 CURRENT 挂接到 5.6.y
* [AR-238](https://armbian.atlassian.net/browse/AR-238) - 更新仓库中的 hostapd、PSD 和主题软件包
* [AR-247](https://armbian.atlassian.net/browse/AR-247) - 重振 Udoo 板子
* [AR-250](https://armbian.atlassian.net/browse/AR-250) - 改进外部补丁的使用
* [AR-253](https://armbian.atlassian.net/browse/AR-253) - 为 headers 添加 prerm 脚本
* [AR-254](https://armbian.atlassian.net/browse/AR-254) - 添加 Banana Pi M2 Zero
* [AR-257](https://armbian.atlassian.net/browse/AR-257) - 用最新的上游内核让 Odroid C1 从 EOL 回归
* [AR-260](https://armbian.atlassian.net/browse/AR-260) - 添加 Nanopi A64 板子支持
* [AR-261](https://armbian.atlassian.net/browse/AR-261) - 添加 Rockpi S 主线板子支持
* [AR-262](https://armbian.atlassian.net/browse/AR-262) - 将 Allwinner 开发分支移到 5.6.y
* [AR-278](https://armbian.atlassian.net/browse/AR-278) - 为 Ubuntu Focal 添加非 snap 版 Chromium
* [AR-279](https://armbian.atlassian.net/browse/AR-279) - 添加 Hardkernel Odroid C4 原生内核

已解决的 Bug

* [AR-109](https://armbian.atlassian.net/browse/AR-109) - 一些板子上升级未正确完成
* [AR-165](https://armbian.atlassian.net/browse/AR-165) - Rock64 和 Rock PRO 上的不稳定
* [AR-177](https://armbian.atlassian.net/browse/AR-177) - Nanopi Neo2 black 上没有串口 gadget 控制台
* [AR-181](https://armbian.atlassian.net/browse/AR-181) - Odroid N2 在 USB rsync 备份期间崩溃
* [AR-198](https://armbian.atlassian.net/browse/AR-198) - Olimex Lime 2 无法从 eMMC 启动
* [AR-204](https://armbian.atlassian.net/browse/AR-204) - 更新时缺少 CPUfreq 默认值
* [AR-205](https://armbian.atlassian.net/browse/AR-205) - OrangePi 4 在 dev 和 current 上没有声音输出
* [AR-211](https://armbian.atlassian.net/browse/AR-211) - Chrony 在 Ubuntu Focal 上无法启动
* [AR-212](https://armbian.atlassian.net/browse/AR-212) - Nanopi R2S 上的随机 MAC
* [AR-220](https://armbian.atlassian.net/browse/AR-220) - 由于 mesa 软件包损坏，在 Bionic 中禁用 3D 支持
* [AR-231](https://armbian.atlassian.net/browse/AR-231) - Meson64 上 stmmac 网络驱动不稳定
* [AR-237](https://armbian.atlassian.net/browse/AR-237) - Ubuntu Focal 上的桌面安装安装了 Gnome3 桌面
* [AR-239](https://armbian.atlassian.net/browse/AR-239) - Chrony 在 Focal 上无法启动
* [AR-240](https://armbian.atlassian.net/browse/AR-240) - VFAT 内核升级损坏
* [AR-244](https://armbian.atlassian.net/browse/AR-244) - H5 上的热降频无法正常工作
* [AR-245](https://armbian.atlassian.net/browse/AR-245) - Hostapd 起不来
* [AR-248](https://armbian.atlassian.net/browse/AR-248) - Odroid C4 CPU 速度被限制在 1.5Ghz
* [AR-249](https://armbian.atlassian.net/browse/AR-249) - CI 测试的问题
* [AR-251](https://armbian.atlassian.net/browse/AR-251) - 修复内核 5.7.y 软件包补丁
* [AR-255](https://armbian.atlassian.net/browse/AR-255) - 修复 Debian 镜像 URL
* [AR-263](https://armbian.atlassian.net/browse/AR-263) - 修复 Renegade 上的音频
* [AR-269](https://armbian.atlassian.net/browse/AR-269) - 为 NanoPI R1 添加正确的 CPU 调压器配置
* [AR-274](https://armbian.atlassian.net/browse/AR-274) - 为最小化镜像添加缺失的 iozone3 软件包
* [AR-277](https://armbian.atlassian.net/browse/AR-277) - 在下载页面区分每日镜像和稳定镜像
* [AR-286](https://armbian.atlassian.net/browse/AR-286) - 由于 Bullseye 中缺少 fdisk，Armbian-resize-filesystem 首次运行失败
* [AR-287](https://armbian.atlassian.net/browse/AR-287) - 确保无论如何都安装 cryptsetup-initramfs

关闭的任务

* [AR-150](https://armbian.atlassian.net/browse/AR-150) - 为 Helios4 和 Clearfog 禁用 Stretch 镜像创建
* [AR-157](https://armbian.atlassian.net/browse/AR-157) - 添加 Ubuntu Focal 20.04 作为受支持的构建宿主
* [AR-186](https://armbian.atlassian.net/browse/AR-186) - 在无头镜像中列入 3D 引擎黑名单
* [AR-189](https://armbian.atlassian.net/browse/AR-189) - 将 8189ES 的无线驱动从补丁移到 git
* [AR-195](https://armbian.atlassian.net/browse/AR-195) - 为所有构建添加 Ubuntu 20.04
* [AR-209](https://armbian.atlassian.net/browse/AR-209) - 在 Allwinner 设备的 u-boot 中禁用 CONFIG_VIDEO_DE2
* [AR-213](https://armbian.atlassian.net/browse/AR-213) - 为 .xz 镜像制作手册并检查其认证
* [AR-228](https://armbian.atlassian.net/browse/AR-228) - 在 Nanopi A64 上启用音频和 USB
* [AR-229](https://armbian.atlassian.net/browse/AR-229) - 为 DEV 内核升级 AUFS
* [AR-232](https://armbian.atlassian.net/browse/AR-232) - 将 Odroid XU4 DEV 分支切换到 Libreelec 分支
* [AR-234](https://armbian.atlassian.net/browse/AR-234) - 禁用每两周一次的 ZSH 更新提示
* [AR-242](https://armbian.atlassian.net/browse/AR-242) - 启用 SELinux
* [AR-252](https://armbian.atlassian.net/browse/AR-252) - 改进源代码清理
* [AR-258](https://armbian.atlassian.net/browse/AR-258) - 启用带 Mezzanine NVME 的 PCIE PHY
* [AR-259](https://armbian.atlassian.net/browse/AR-259) - 为 RK3399-ROC-PC 的 current 添加 mp8859 调压器
* [AR-264](https://armbian.atlassian.net/browse/AR-264) - 启用 RTL8723DS WiFI 驱动
* [AR-265](https://armbian.atlassian.net/browse/AR-265) - 从受支持宿主操作系统中移除 Xenial
* [AR-266](https://armbian.atlassian.net/browse/AR-266) - 修复 Linux Mint 和 Debian Buster 上原生构建的依赖
* [AR-267](https://armbian.atlassian.net/browse/AR-267) - 在 Allwinner 内核上启用 Cedrus 视频加速
* [AR-268](https://armbian.atlassian.net/browse/AR-268) - 为 Allwinner H6 添加更高的时钟
* [AR-270](https://armbian.atlassian.net/browse/AR-270) - 在 Allwinner H3 u-boot 中添加对备用控制台 UART 的支持
* [AR-271](https://armbian.atlassian.net/browse/AR-271) - 将 H5 板子的 DDR 时钟频率降至 504MHz
* [AR-280](https://armbian.atlassian.net/browse/AR-280) - 根据支持级别更新 CONF、CSC 和 WIP 状态
* [AR-285](https://armbian.atlassian.net/browse/AR-285) - 改进 Allwinner H6 上的热降频
* [AR-288](https://armbian.atlassian.net/browse/AR-288) - 为板子配置文件添加厂商名称

## v20.02.12 (2020-04-27)

* 添加了 Odroid C4 的预览镜像

## v20.02.8 (2020-03-26)

* 用上游版本更新内核，同步并测试内核源码下载

## v20.02.7 (2020-03-26)

* 更新了 Rockpi S、Odroid XU4 和 FriendlyARM Nanopc T3、T3+、M3、Fire3 的镜像

## v20.02.6 (2020-03-23)

* 更新了 Rockpi S 和 Orangepi 4 的镜像
* 更新了 armbian-config（修复 OMV 安装器）

## v20.02.5 (2020-03-19)

* 更新了 Orangepi 4、Bananapi 和 Rockpi S 的镜像

## v20.02.4 (2020-03-18)

* 添加了 Nanopi R2S 和 Bananapi M2 Zero 的镜像
* Odroud XU4 内核更新

## v20.02.3 (2020-02-21)

* 更新 Le potato、Khadas Vim1、La Frite、Nanopik2 S905、Odroid N2/C2 的镜像——修复音频
* 更新 Orangepi 4 的镜像——引导加载器问题

## v20.02.2 (2020-02-18)

Chiru

任务

* [AR-46](https://armbian.atlassian.net/browse/AR-46) - 支持单一功能运行
* [AR-47](https://armbian.atlassian.net/browse/AR-47) - 添加 Docker shell 支持
* [AR-49](https://armbian.atlassian.net/browse/AR-49) - 将 sunxi 内核移到 5.4.y
* [AR-79](https://armbian.atlassian.net/browse/AR-79) - 检查并调整 5.4.y 的 AUFS 补丁
* [AR-80](https://armbian.atlassian.net/browse/AR-80) - 将 imx6 移到 5.4.y
* [AR-81](https://armbian.atlassian.net/browse/AR-81) - 在 5.4.y 上启用 Meson64 DEV
* [AR-82](https://armbian.atlassian.net/browse/AR-82) - 将 Mvebu64 / Espressobin dev 内核移到 5.4.y
* [AR-84](https://armbian.atlassian.net/browse/AR-84) - 将 rockchip64 current 移到 5.4.y
* [AR-85](https://armbian.atlassian.net/browse/AR-85) - 调整 Sunvell R69
* [AR-90](https://armbian.atlassian.net/browse/AR-90) - 添加 Nanopi M4 v2 支持
* [AR-92](https://armbian.atlassian.net/browse/AR-92) - 在 rk3399 上启用基于 cpuid 的稳定 MAC 地址
* [AR-96](https://armbian.atlassian.net/browse/AR-96) - 更新 Xradio 无线驱动
* [AR-97](https://armbian.atlassian.net/browse/AR-97) - 在下载页面正确标记受支持的构建
* [AR-98](https://armbian.atlassian.net/browse/AR-98) - 启用缺失的 Kuberenetes 内核依赖
* [AR-100](https://armbian.atlassian.net/browse/AR-100) - 添加 Debian Bullseye 和 Ubuntu Focal
* [AR-112](https://armbian.atlassian.net/browse/AR-112) - 在 RockPi S 上启用内置 WLAN
* [AR-113](https://armbian.atlassian.net/browse/AR-113) - 仅在选择时安装 wireguard 工具
* [AR-114](https://armbian.atlassian.net/browse/AR-114) - 在 Orangepi Win 上启用音频编解码器
* [AR-115](https://armbian.atlassian.net/browse/AR-115) - 添加 Realtek RTL8811CU 和 RTL8821C 芯片组的驱动
* [AR-116](https://armbian.atlassian.net/browse/AR-116) - 移除 8189es 上刷屏日志的烦人调试消息
* [AR-117](https://armbian.atlassian.net/browse/AR-117) - 添加 Pine H64 model B
* [AR-124](https://armbian.atlassian.net/browse/AR-124) - 在 Rockpi-S 上启用无线
* [AR-127](https://armbian.atlassian.net/browse/AR-127) - 重构 wifi 补丁
* [AR-128](https://armbian.atlassian.net/browse/AR-128) - 添加 Pinebook PRO 的 WIP 支持
* [AR-129](https://armbian.atlassian.net/browse/AR-129) - 将 NanopiM4 V2 和 Pine H64 移入受支持
* [AR-134](https://armbian.atlassian.net/browse/AR-134) - 更新 Odroid XU4 和 Nanopi Fire3/T3/T3+ 上的 AUFS 版本
* [AR-138](https://armbian.atlassian.net/browse/AR-138) - 将 RK3399 legacy 内核（Nanopi M4、T4、Neo4）更新到最新上游版本
* [AR-139](https://armbian.atlassian.net/browse/AR-139) - Nanpi R1 - 将主串口控制台移到机箱上的 ttyS1
* [AR-143](https://armbian.atlassian.net/browse/AR-143) - 为其官方文档创建 OpenHab 安装说明
* [AR-146](https://armbian.atlassian.net/browse/AR-146) - 将 rockchip-legacy 更新到最新上游内核版本
* [AR-147](https://armbian.atlassian.net/browse/AR-147) - 在 Allwinner H6 上启用模拟音频
* [AR-148](https://armbian.atlassian.net/browse/AR-148) - [ mvebu-current ] 修复 cpufreq（动态调频）
* [AR-149](https://armbian.atlassian.net/browse/AR-149) - [ mvebu-current ] 修复 pcie 问题
* [AR-153](https://armbian.atlassian.net/browse/AR-153) - 为主线内核上带 RK3328 的 Rock64/Renegade 启用 USB3
* [AR-154](https://armbian.atlassian.net/browse/AR-154) - 为 Allwinner H6 添加模拟音频驱动
* [AR-155](https://armbian.atlassian.net/browse/AR-155) - 在 Allwinner 板子上启用 Cedrus 视频加速支持
* [AR-167](https://armbian.atlassian.net/browse/AR-167) - 为 Odroid XU4 添加上游补丁
* [AR-172](https://armbian.atlassian.net/browse/AR-172) - Rockchip 的 USB3 支持

Bug

* [AR-74](https://armbian.atlassian.net/browse/AR-74) - 用户补丁目录未被创建
* [AR-76](https://armbian.atlassian.net/browse/AR-76) - Rockchip64 缺少 CPU_MIN 变量
* [AR-77](https://armbian.atlassian.net/browse/AR-77) - Orangepi RK 3399 的板子名称变量有误
* [AR-83](https://armbian.atlassian.net/browse/AR-83) - 内核 5.4.y 的打包补丁损坏
* [AR-86](https://armbian.atlassian.net/browse/AR-86) - H6 的 CPU 调频在 K5.4 中不&#39;工作
* [AR-88](https://armbian.atlassian.net/browse/AR-88) - Banana Pi M3 无法启动
* [AR-89](https://armbian.atlassian.net/browse/AR-89) - Tinkerboard S 无法从 eMMC 启动
* [AR-91](https://armbian.atlassian.net/browse/AR-91) - Allwinner overlays 损坏
* [AR-94](https://armbian.atlassian.net/browse/AR-94) - 2gb 内存的 Espressobin v7 无法启动
* [AR-102](https://armbian.atlassian.net/browse/AR-102) - Rockpis legacy 内核缺少打包补丁
* [AR-103](https://armbian.atlassian.net/browse/AR-103) - 在 Ubuntu 上以 PPA 方式添加源失败
* [AR-104](https://armbian.atlassian.net/browse/AR-104) - 32 位 rust 编译器无法运行新内核
* [AR-105](https://armbian.atlassian.net/browse/AR-105) - Orangepi Zero Plus 2 无法启动
* [AR-106](https://armbian.atlassian.net/browse/AR-106) - Wireguard 破坏 5.4.y 上的构建
* [AR-107](https://armbian.atlassian.net/browse/AR-107) - 改进编译器和 rootfs 下载过程
* [AR-110](https://armbian.atlassian.net/browse/AR-110) - Nanopi Neo Plus2 缺少 Bionic 镜像
* [AR-111](https://armbian.atlassian.net/browse/AR-111) - 一些版本的 Orangepi Win 无法启动现代内核
* [AR-118](https://armbian.atlassian.net/browse/AR-118) - NanoPi M4V2 以太网一侧部分损坏
* [AR-123](https://armbian.atlassian.net/browse/AR-123) - OpenHAB2 安装失败
* [AR-125](https://armbian.atlassian.net/browse/AR-125) - 8188EUS 的无线驱动在 K4.14 上损坏
* [AR-126](https://armbian.atlassian.net/browse/AR-126) - Nanopi M3/Fire3/PC3 编译中断
* [AR-130](https://armbian.atlassian.net/browse/AR-130) - 各种 A64 板子上的不稳定
* [AR-131](https://armbian.atlassian.net/browse/AR-131) - 添加对第 3 版 Pinebook A64 面板的支持
* [AR-133](https://armbian.atlassian.net/browse/AR-133) - Odroid XU4 legacy 内核镜像不稳定
* [AR-141](https://armbian.atlassian.net/browse/AR-141) - 内核 5.4.y 的 Odroid XU4 current 似乎不稳定
* [AR-142](https://armbian.atlassian.net/browse/AR-142) - Cryptsetup 磁盘加密构建特性损坏
* [AR-144](https://armbian.atlassian.net/browse/AR-144) - Tinkerboard 破坏启动
* [AR-145](https://armbian.atlassian.net/browse/AR-145) - H3 板子缺少 HDMI 音频
* [AR-152](https://armbian.atlassian.net/browse/AR-152) - Bionic Mesa 更新导致的显示问题
* [AR-164](https://armbian.atlassian.net/browse/AR-164) - Htop 软件包在 Ubuntu Focal 20.04 的 qemu 中无法构建
* [AR-166](https://armbian.atlassian.net/browse/AR-166) - Rootfs 缓存编号造成 12 小时的窗口，用户被迫重建缓存
* [AR-170](https://armbian.atlassian.net/browse/AR-170) - SBC 的无线无法连接
* [AR-171](https://armbian.atlassian.net/browse/AR-171) - 修复 MiQi 上损坏的加载过程
* [AR-173](https://armbian.atlassian.net/browse/AR-173) - 修复 rk3399 内核 headers 4.4.210 的 makefile
* [AR-174](https://armbian.atlassian.net/browse/AR-174) - Teres 键盘不工作

故事

* [AR-48](https://armbian.atlassian.net/browse/AR-48) - 在 RK3399 板子上将 u-boot 升级到 2020.01
* [AR-156](https://armbian.atlassian.net/browse/AR-156) - WIP orangepi 4 初步支持

## v19.11.3 (2019-11-20)

任务

* [AR-1](https://armbian.atlassian.net/browse/AR-1) - 为发行版添加支持类别
* [AR-4](https://armbian.atlassian.net/browse/AR-4) - 移除 Allwinner legacy
* [AR-5](https://armbian.atlassian.net/browse/AR-5) - 移除 Udoo 系列并将 Udoo 板子移入新创建的 imx6 系列
* [AR-9](https://armbian.atlassian.net/browse/AR-9) - 将 sunxi-next 重命名为 sunxi-legacy
* [AR-10](https://armbian.atlassian.net/browse/AR-10) - 将 sunxi-dev 重命名为 sunxi-current
* [AR-11](https://armbian.atlassian.net/browse/AR-11) - 添加 Radxa Rockpi S 支持
* [AR-13](https://armbian.atlassian.net/browse/AR-13) - 将 rockchip64-default 重命名为 rockchip64-legacy
* [AR-14](https://armbian.atlassian.net/browse/AR-14) - 添加 rockchip64-current 作为主线源码
* [AR-15](https://armbian.atlassian.net/browse/AR-15) - 移除 Rockchip 4.19.y NEXT，current 变为 5.3.y
* [AR-16](https://armbian.atlassian.net/browse/AR-16) - 将 RK3399 default 重命名为 legacy
* [AR-17](https://armbian.atlassian.net/browse/AR-17) - 将 Odroid XU4 next 和 default 重命名为 legacy 4.14.y，添加 DEV 5.4.y
* [AR-18](https://armbian.atlassian.net/browse/AR-18) - 添加 Odroid N2 current 主线
* [AR-19](https://armbian.atlassian.net/browse/AR-19) - 将 Odroid C1 移到 meson 系列
* [AR-20](https://armbian.atlassian.net/browse/AR-20) - 将 mvebu64-default 重命名为 mvebu64-legacy
* [AR-21](https://armbian.atlassian.net/browse/AR-21) - 将 mvebu-default 重命名为 mvebu-legacy
* [AR-22](https://armbian.atlassian.net/browse/AR-22) - 将 mvebu-next 重命名为 mvebu-current
* [AR-23](https://armbian.atlassian.net/browse/AR-23) - 移除 meson64 default 和 next，current 成为原来的 DEV 5.3.y
* [AR-24](https://armbian.atlassian.net/browse/AR-24) - 移除 cubox 系列并将 Cubox/Hummingboard 板子移到 imx6 下
* [AR-26](https://armbian.atlassian.net/browse/AR-26) - 调整 motd
* [AR-27](https://armbian.atlassian.net/browse/AR-27) - 启用发行版发布状态
* [AR-28](https://armbian.atlassian.net/browse/AR-28) - 添加了新的 GCC 编译器
* [AR-29](https://armbian.atlassian.net/browse/AR-29) - 实现 Ubuntu Eoan
* [AR-30](https://armbian.atlassian.net/browse/AR-30) - 按板子或系列添加桌面软件包
* [AR-31](https://armbian.atlassian.net/browse/AR-31) - 从镜像文件名中移除 (Ubuntu/Debian) 发行版名称
* [AR-32](https://armbian.atlassian.net/browse/AR-32) - 将架构配置从 configuration.sh 移到独立的 arm64 和 armhf 配置文件
* [AR-33](https://armbian.atlassian.net/browse/AR-33) - beta 构建的修订号改为 day_in_the_year
* [AR-34](https://armbian.atlassian.net/browse/AR-34) - 补丁支持关联补丁
* [AR-35](https://armbian.atlassian.net/browse/AR-35) - 将 meson64 系列拆分为 gxbb 和 gxl
* [AR-36](https://armbian.atlassian.net/browse/AR-36) - 添加 Nanopineo2 Black
* [AR-38](https://armbian.atlassian.net/browse/AR-38) - 通过 armbian-config 提供从旧分支升级到新分支的选项
* [AR-41](https://armbian.atlassian.net/browse/AR-41) - 显示完整时区信息
* [AR-43](https://armbian.atlassian.net/browse/AR-43) - 将 Odroid N2 合并到 meson64
* [AR-44](https://armbian.atlassian.net/browse/AR-44) - 为所有构建启用 FORCE_BOOTSCRIPT_UPDATE
* [AR-57](https://armbian.atlassian.net/browse/AR-57) - 请求新的内核特性 CONFIG_BLK_DEV_DRBD
* [AR-60](https://armbian.atlassian.net/browse/AR-60) - 修改 logrotate.service
* [AR-63](https://armbian.atlassian.net/browse/AR-63) - Docker 维护特性

Bug

* [AR-25](https://armbian.atlassian.net/browse/AR-25) - Armbian resize 在 Ubuntu 19.10 及更高版本中停止工作
* [AR-40](https://armbian.atlassian.net/browse/AR-40) - 更改控制台布局时不会更改
* [AR-51](https://armbian.atlassian.net/browse/AR-51) - 阻止配置 locale
* [AR-52](https://armbian.atlassian.net/browse/AR-52) - 桌面安装损坏
* [AR-54](https://armbian.atlassian.net/browse/AR-54) - 上游软件包名称已更改
* [AR-55](https://armbian.atlassian.net/browse/AR-55) - Odroid XU4 的无线驱动移除补丁故障
* [AR-56](https://armbian.atlassian.net/browse/AR-56) - 缺少 CPU 调压器
* [AR-58](https://armbian.atlassian.net/browse/AR-58) - Nanopi DUO 和 Opi Zero 上的无线问题 &amp;
* [AR-59](https://armbian.atlassian.net/browse/AR-59) - 压缩文件又回到了 /var/log
* [AR-62](https://armbian.atlassian.net/browse/AR-62) - 各种 meson64 板子上没有 HDMI 声音
* [AR-64](https://armbian.atlassian.net/browse/AR-64) - Docker 需要 root
* [AR-68](https://armbian.atlassian.net/browse/AR-68) - Pine64+ 以太网损坏

故事

* [AR-61](https://armbian.atlassian.net/browse/AR-61) - 添加对 LOCAL_MIRROR 的支持
* [AR-65](https://armbian.atlassian.net/browse/AR-65) - 将配置移到 userpatches 下
* [AR-66](https://armbian.atlassian.net/browse/AR-66) - 默认启用构建系统 torrent 下载
* [AR-67](https://armbian.atlassian.net/browse/AR-67) - 在想在 Docker 下构建时安装 Docker
* [AR-69](https://armbian.atlassian.net/browse/AR-69) - 使用内核命令行而非补丁
* [AR-70](https://armbian.atlassian.net/browse/AR-70) - 在 meson64 上启用 Lima 内核驱动
* [AR-73](https://armbian.atlassian.net/browse/AR-73) - 在 Rockpi 4 上启用 PCI 及 GEN2 速度的 overlay

## v5.98 (2019-10-09)

* 将 ntptime 改为 chrony
* 修复多个宿主上的串口控制台
* 添加 FriendlyARM ZeroPi
* 在 rockchip64 上启用 gadgets
* 将 RK3399 板子升级到最新内核，重新制作镜像和仓库
* 由于我们只有一个内核，将 odroidxu4 合并到 default
* 修复 Cubox 镜像，将它们移到原生内核
* 修复 Synaptic 搜索速度过慢的问题

构建脚本：

* 脚本配置已迁移到 userpatches
* 添加选项以创建约 500Mb 大小的最小化镜像 BUILD_MINIMAL="yes"
* 添加 MCIMX7SABRE 板子的初步支持（CSC）
* xt-q8l-v10 的更新（CSC）
* 如果想使用 Docker 则自动安装（仅限 Debian 系构建宿主）
* 重构构建所有镜像的脚本，使镜像可以完全并行构建
* 添加一个文件用于存储每块板子应制作的组合
* 用 dd + 校验替换 Etcher，用于完成后直接烧写镜像
* 清理初始配置并移除令人困惑的高级选项

## v5.92 (2019-08-02)

* 更新 sunxi NEXT (4.19.63) 和 DEV (5.2.5) 内核
* 更新 htop 应用以显示 cpu 速度和温度（buster / disco）

## v5.91 (2019-07-31)

* 为 Helios4 和 Clearfog Pro/Base 创建新镜像
* 将 mvebu DEFAULT、NEXT 和 DEV 分支移到下一个内核（LTS）和 U-boot 版本
* 修复 armada_thermal 传感器读取，调整 Helios4 fancontrol 配置
* 修复 Armada A388 SOM 的 DDR RAM 数据信号上的 ODT
* 由于 Network manager 中的某个 Bug 在某些情况下无法发起网络连接，重新制作 Armbian Buster 镜像

Armbian-config：

* 添加 Emby 安装
* 更新 Plex 安装以使用官方仓库
* 为手动 IP 配置添加 netmask-to-CIDR 功能

## v5.90 (2019-07-07)

* 为所有板子添加 Armbian Buster 镜像
* 添加 [Macchiatobin Doubleshot](https://www.armbian.com/macchiatobin-double-shot/) CSS 目标和镜像
* 为以下设备添加测试内核 v5.1.y 镜像：Orangepi3、Lite2、One+、PineH64、Odroid C1、Teres、Pinebook
* 添加 88x2bu 的无线[驱动](https://forum.armbian.com/topic/10549-rtl88x2bu-support-in-armbian/)
* 为 Nanopi K2 添加 eMMC 支持（尚不能从 eMMC 启动）
* 为 meson64 系列添加双 w1 overlay
* 更新 Realtek 8811、8812、8814 和 8821 的无线[驱动](https://github.com/aircrack-ng/rtl8812au)
* 更新 rtl8188eus、rtl8188eu 和 rtl8188etv 的无线[驱动](https://github.com/aircrack-ng/rtl8188eus)
* 添加最新的 [Wireguard 驱动](https://www.wireguard.com/)
* 在 Orangepi Win Plus 上启用 eMMC
* 在 Tinkerboard、Nanopi4、Rockpi 4 CLI 镜像上启用蓝牙
* 改进 Tinkerboard 上的 ALSA 配置
* 修复 Nanopi M4/Neo4/T4 和 Rockpi4 上的蓝牙
* 修复 OPi3 和 Lite2 上的无线驱动
* 修复 Allwinner H5 板子上的温度读取
* 修复 Allwinner 5.1.y 内核上与 SPI 相关的 Bug
* 修复 imx6 板子上的 HDMI 输出并将内核升级到 5.1.y
* 修复 eMMC 安装，如果缺失则向 armbianEnv 添加 rootdev=
* 修复 A10/A20 [SATA 写入速度](https://twitter.com/armbian/status/1127638533630459904)
* 将所有板子的默认构建目标从 Debian Stretch 改为 Buster
* 将带 RK3399 的板子的 CPU 时钟改回 1.5/1.8Ghz 默认值，以最小化热降频
* 将 motd 控制台欢迎文本改为: "Welcome to Debian Stretch with Armbian Linux 5.1.6-sunxi"
* 将显示管理器默认改为 lightdm 并彻底移除 nodm
* 将 A64 的 u-boot 改为上游源码
* 将 RK3399 改为 U-boot 2019.04
* 在 /etc/armbian-release 文件中添加构建脚本 URL 和 commit 哈希
* 向桌面基础集添加 synaptic 包管理器和本机键盘
* 在面板/菜单中添加“注销”
* 将普通用户添加到附加组：disk tty users games
* 用上游更新所有内核
* 更新 Espressobin 上的 ATF 和引导加载器，支持所有版本

构建脚本：

* 添加镜像以加速中国大陆的构建
* 添加通过 torrent 网络下载编译器和 rootfs 缓存的支持
* 添加新的输出镜像压缩选项（xz）
* 启用 Debian Buster 和 Ubuntu Disco（不受支持）目标
* 多项 Docker 构建改进，缓存镜像
* 用 aria2 替换 curl
* Linaro 编译器更新到 2019.02

Armbian-config：

* 添加 Gimp 安装
* 添加启用/禁用 Avahi
* 更新 OMV 安装器，OMV5 准备
* 为 Odroid N2 启用屏幕分辨率更改器
* 启用 CPU 速度和调频策略调整

## v5.87 (2019-05-26)

* 添加 [Odroid N2](https://www.armbian.com/odroid-n2/)、[Nanopi R1](https://www.armbian.com/nanopi-r1/)、[Nanopi Duo2](https://www.armbian.com/nanopi-duo-2/) 支持
* 为 Orangepi3、One+、Lite2、PineH64、Rock64pro、RockPi4b 启用每日镜像
* 为 Le Potato 启用每日 Buster 和 Disco 镜像
* 重新编译所有镜像并推送已知可用的更新（sunxi、sunxi64、meson64、...）
* 提高 [A20 芯片上的 SATA 写入速度，最高提升 300%](https://forum.armbian.com/topic/10352-a20-sata-write-speed-improvement/)
* 修复 H5 设备的热降频
* 主线 u-boot 移到 2019.04
* 大多数开发内核移到 5.1.y
* 为 espressobinv7 添加独立 DT，更新引导加载器
* 为 Helios4 的 eth0 启用 WoL

构建脚本：

* 添加 Debian Buster 和 Ubuntu Disco（WIP）
* 改进 Docker 下的构建。源码不再复制到 docker 镜像，缓存镜像
* Linaro 编译器更新到 2019.02
* 修复源代码清理不完整的问题

Armbian-config：

* 修复内核切换
* 修复源码下载
* 修复 Hass.IO 和 TVheadend 安装
* 添加菜单驱动的 CPU 频率/调频策略调整
* 改进双因素认证
* 将 meson64 和 rockchip 添加到 overlay/硬件配置
* 改进 hostapd 管理

基础设施：

* 主下载服务器已接入 10GbE 连接
* 为 torrent 下载添加 [web/http seeds](https://forum.armbian.com/topic/4198-seed-our-torrents)。torrent 下载能够/应该充分利用你的下载带宽
* 论坛重大升级（[v4.4.3](https://invisioncommunity.com/release-notes/)）
* 添加另一个支持 IPV6 的欧盟镜像 <https://mirrors.dotsrc.org>

## v5.76 (2019-02-11)

* 移除 Exagear Desktop

## v5.75 (2019-02-10)

* 添加 Realtek 8811、8812、8814 和 8821 芯片组的更新驱动
* 为剩余内核添加 Wireguard 支持（3.10 以下除外）
* 用最新上游源码重建镜像，主线 u-boot 升级到 2018.11

## v5.74 (2019-01-31)

* 修复 sunxi legacy 3.4.y 内核中与 systemd 相关的[已发现 Bug](https://forum.armbian.com/topic/9289-ssh-not-working-after-upgrade-orange-pi-lite-armbian_ubuntu_xenial/)

## v5.73 (2019-01-29)

* armbian-install 操作大幅提速。感谢 @dedalodaelus
* 为所有高于 3.10.y 的内核添加 @wireguard 支持
* 修复热门 DVB 调谐器 S960 的驱动（所有内核）
* 修复 Cubietruck、BananpiPRO、Bananapi+ 上无线驱动的 Bug
* 修复使用内核 4.19.y 时 Orangepi PC+、Prime、One 等上的 AP 模式
* 在 mvebu-next/dev 中添加 prolific USB-to-USB 桥接
* 在 mvebu64-next 中添加 nftables masquerade
* 为 SUNXI64 添加 MD raid 支持
* Helios4 的升级 Bug 修复
* 将 hostapd 更新到 2.7
* 修复 Renegade 上的 1512MHz OPP
* 修复 rockchip64 的 DRM 崩溃
* 主线 u-boot 升级到 2018.11（更新通过 armbian-install 工具手动进行）
* 添加 Orangepi RK3399 和 Radxa Rockpi 4B 的测试镜像

## v5.72 (2019-01-16)

* 添加额外的仓库镜像（更新了 armbian-config）
* [修复仓库和镜像中的 Tinkerboard DTB](https://forum.armbian.com/topic/9312-tinkerboard-ss-bricked-after-570-upgrade/?tab=comments#comment-69964) 并重建镜像

## v5.71 (2019-01-16)

* 由于[这个 Bug](https://github.com/armbian/build/commit/01571c0a4c6c3e7cdb1fec8c99465d8fc00c8c90)，更新了 Odroid C2、Lepotato 和 Nanopik2-S905 的镜像

## v5.70 (2019-01-12)

* sunxi-next 和 sunxi64-next 从 4.14.y 移到 4.19.y（重做所有 AW 镜像）
* H3/H5/A64 上更好的 DVFS，启用更高的 cpu 速度
* 为 Tinkerboard/rockchip next 添加 overlay 支持，内核升级到 4.19.y
* 将 Odroid XU4 的 next 内核更新到 4.19.y
* 将 Odroid C2、Lepotato 和 Nanopik2-S905 的 next 内核更新到 4.19.y 并支持 overlay
* 修复 H5 上的关机
* H5/A64 失去实验状态，
* 升级 Rock64、Renegade 的镜像和上游/Bug 修复内核升级，
* u-boot 更新从自动化改为手动（armbian-config），以最小化启动相关问题
* 添加两个仓库镜像：中国和法国（armbian-config -> Personal -> Mirror）
* 更改从 armbian-config 切换备用内核的方式。现在可以选择直接版本，且只替换内核（更安全）
* Olimex Teres 的首个官方构建
* Pine64、Pine64so、Olinuxino A64、OrangepiWin 的主线内核构建
* 为 Rock64、Renegade、Tritium H3&H5 添加更多下载变体
* 更新 Z28PRO、Bananapi PRO、Espressobin、Olimex Micro、Lime、Udoo、Bananapi M2、Bananapi M2U 的镜像，

## v5.68 (2018-12-30)

* 更新 Espressobin 镜像，内核更新到 4.19.y

## v5.67 (2018-11-26)

* 更新 Helios4 镜像
* 为 Pinebook 和 Pinebook 1080p 添加实验性主线内核镜像

## v5.67 (2018-11-12)

* 更新 Bananapi R2 镜像，支持 eMMC 安装

## v5.66 (2018-11-08)

* 添加 Mediatek MT7623 系列
* 添加 Bananapi R2 使用内核 4.19.y 的镜像，无官方支持

## v5.66 (2018-11-07)

* 移除 Odroid C2 官方支持，从构建引擎中移除其默认的 3.16.y 内核并与 meson64 系列合并
* 将 meson64 dev 挂接到 4.19.y
* 彻底移除 Udoo Neo，移除 Udoo Quad 的 default 和 dev 内核
* Odroid XU4：移除内核 3.10.y，默认分支升级到官方 4.14.y，next 变为 vanilla 4.19.y

## v5.65 (2018-11-06)

* Cubox-i/Hummigboard：移除内核 3.14.y 并将 4.14.y 移为默认，next 变为 4.19.y，dev 4.19.y 配主线 u-boot

## v5.64 (2018-10-09)

* 更新 Helios4 的镜像和软件包
* 添加 Nanopi Neo4 的镜像

## v5.63 (2018-10-08)

* 更新 Helios4 镜像，支持 SPI 启动
* 更新 armbian-config。添加高级 ZSH shell 安装，含最常用的插件和 tmux

## v5.62 (2018-10-01)

* 更新 armbian-config

## v5.61 (2018-09-26)

* 更新 armbian-config，
* 通过变通方案修复 Debian 构建上的 Chromium。我们用最后一个已知可用的版本覆盖该软件包。启动时会显示一些错误，可以安全忽略。此变通方案将随 Chromium 上游更新而消失

## v5.60 (2018-09-19)

变更概览：

通用：

* 除非内核太旧不宜更改，否则 Ubuntu Xenial 被 Bionic 取代，
* Debian Jessie 成为 EOL，不再维护其构建，但你仍会收到内核更新，
* 由于我们使用压缩内存（ZRAM）作为替代，默认禁用紧急 swap 文件创建，
* `vm.swappiness` 已从 0 改为 100（如果你在板子上运行数据库，可能想在 `/etc/sysctl.conf` 中还原此更改），
* RAM 日志现在也使用 ZRAM 并自动轮转日志，
* 除支持已结束的板子外，所有镜像均已重建，
* 明显更轻量的——仅浏览器——桌面镜像（< 1.5G），
* 修复 headers 安装时挂起，
* 如果不存在则安装启动脚本（BSP 软件包）。这修复了升级或内核切换问题，
* 安装到 SATA/USB 并从 SD 启动时使用正确的 bind mount 目录，
* 更新无线驱动 8812/11/14AU、8188EU 和 AUFS，
* 修复温度不存在或读数无效时的 Bug，
* 同时在 MOTD 中显示桥接 IP 地址，
* 压缩存储软件包列表——节省 50-70Mb，
* 加大自动 apt-get update 和 purge 的间隔，
* 减小 CLI 镜像的开销，
* 改进备用内核切换，
* 出于隐私原因停止将 Google 的 DNS 服务器设为默认

系列：

* sunxi 和 sunxi64，u-boot 升级到 2018.05，NEXT 分支更新到最新的 4.14.y，DEV 挂接到 4.18.y + 修复 overlay 支持，
* mvebu64，默认 BSP 内核升级到 4.14.y，NEXT 到 4.18.y，
* odroidc1，实验性 NEXT 内核分支挂接到 4.18.y，
* odroidc2 内核在源码层面与 meson64 合并，
* meson64 u-boot 推进到 2018.05，默认更新到最新的 4.14.y，NEXT 到 4.18.y，
* rk3288，u-boot 推进到 2018.05，在上游问题之后清理并修复 legacy 内核，NEXT 分支更新到最新的 4.14.y，
* rockchip64，rk3399 拆分为面向 Friendly ARM 板子的 rk3399 和面向 Rock64 与 RockPro 的 rockchip64（Ayufan 仓库）。合并推迟到未来，
* 添加 s5p6818 系列支持，NEXT 分支更新到最新的 4.14.y，
* mvebu，NEXT 分支更新到最新的 4.14.y，DEV 挂接到 4.18.y，
* 修复 imx6 系列上 X server 随机失败，

板子：

* 添加 Firefly RK3399、Lime A64、Renegade、Rockpro64、Olimex Teres 的 WIP 支持
* 添加 Bananapi M3 和 Cubietruck+ 的实验性镜像，
* 添加支持：Tinkerboard S、Rock64、Orangepi Zero Plus、Nanopi Neo Core2、Nanopi M4，
* 添加 NEO 1.1 调压器 overlay，
* 为现代内核添加带 FAN 控制的 Helios4 设备树，
* 在 Espressobin 上启用 SPI 访问，
* 更新 Espressobin 上的 SPI 启动固件（18.09.1），包含许多修复以及从 USB、SATA、eMMC 或 SD 启动的支持，
* 向 armbianmonitor 添加 Tinkerboard S DC-IN 电压，
* 修复网络接口初始化，
* 修复 Bananapi 板子上的时钟漂移，
* 在 Tinkerboard 上启用并发 AP/STA 模式，
* 改进对 NanoPi Fire 3 的支持（添加 SPU1705、DVFS、热表等），
* 修复高负载下的网络崩溃。受影响：Odroid C1/C2、Le Potato 内核 4.18.y，
* 修复（不受支持的）Z28 PRO 上的无线、eMMC 和蓝牙并更改启动顺序，
* 修复 NanoPC T3+ 上的 eMMC 安装以及 Fire3、M3、NanoPC T3+ 上的 Docker 依赖，
* 在 Espressobin主线内核上添加 eMMC 和 DVFS 支持，
* 将 Tinkerboard UMS 移植到现代 u-boot，
* 在所有 RK3328 设备上启用 1392 MHz cpufreq OPP，
* 在所有 RK3399 设备上启用 1992/1512MHz cpufreq OPP，
* 向 OlinuXino A64 内核和 u-boot 添加 eMMC，
* 添加 Sunvell R69 CSC 目标，
* OrangepiWin：修复 BT，
* 修复（不受支持的）Bananapi M64 上的以太网

构建脚本：

* 将推荐构建宿主改为 Bionic，除构建 Bionic 镜像外 Xenial 仍受支持，
* 添加构建完成后使用 Etcher CLI 直接将镜像烧写到 SD 卡的支持，
* 添加制作 LUKS 加密根镜像的支持，参数：CRYPTROOT_ENABLE=yes、CRYPTROOT_PASSPHRASE=unlockpass，
* 修复 Docker 下的构建，升级到 Bionic 宿主，
* 添加 Bionic 构建，并对内核太旧的镜像阻断构建，
* 添加多分支支持（LIB_TAG）

基础设施：

* 构建主机主 SSD 和内存升级，从裸机 Ubuntu Xenial 切换为完全优化的 Debian KVM 服务器，可免费获得构建能力用于任何 armbian 相关活动（需申请），
* 下载服务器磁盘容量和下载速度升级，IPV6，
* 仓库和下载服务器的地理负载均衡正在测试中，
* 改进仓库管理。可通过 Github 添加软件包，
* 引入新的内部参数，示例：BUILD_ALL="yes" REBUILD_IMAGES="bananapi,udoo,rock64" 用于指定需要重建的镜像，
* 主 torrent 服务器清理，移除已弃用的镜像，
* 构建所有内核时创建报告 <https://beta.armbian.com/buildlogs/report.html>。已准备纳入简单的按板子测试报告（如有）<https://github.com/armbian/testings>

已知 Bug：

* A64 板子上的现代内核支持基本处于损坏状态

## v5.59 (2018-08-18)

* 重建内核 4.18.y 的 Espressobin 镜像、Nanopc T4

## v5.58 (2018-08-13)

* 重建 Bananapi、Bananapi Pro、Bananapi+、Odroid C2、Odroid XU4 的镜像
* 更新 Odroid C2/XU4 的仓库，将 NEXT 从 4.9.y 改为 4.14.y

## v5.58 (2018-08-13)

* 重建 Bananapi、Bananapi Pro、Bananapi+ 的镜像

## v5.57 (2018-08-11)

* 为 RK3399 驱动的 Nanopc T4 添加 Bionic 桌面和 Stretch CLI 镜像

## v5.56 (2018-08-10)

* 重建 Pinebook 镜像。添加 Bionic 构建

## v5.55 (2018-08-09)

* 重建 Orangepi One+、Orangepi Lite 2 和 Pine H64 的镜像。在 4.18.y DEV 分支镜像上启用 USB3、网络、THS、DVFS、更高频率、HDMI

## v5.55 (2018-08-03)

* 为 Odroid C1 添加 Stretch 和 Bionic 主线内核镜像（测试），
* 重建 Bananapi M3 镜像（修复以太网）

## v5.54 (2018-07-25)

* 更新 Odroid C2、Nanopi M3、Nanopi Fire 3 和 NanoPC T3+、Espressobin、Cubox-i/HB 和 Le potato 的镜像
* 添加 [Bananapi M3](https://www.armbian.com/bananapi-m3/)、Cubietruck+ 和 [Bananapi M2 Berry](https://www.armbian.com/bananapi-m2u/) 无最终用户支持的预览镜像

## v5.53 (2018-07-23)

* Z28PRO 镜像更新。修复无线和蓝牙
* FriendlyARM Nanopi K2 S905 镜像更新。修复以太网问题
* FriendlyARM Nanopi K1+ 镜像更新。修复 HDMI 输出和无线

## v5.51 (2018-07-04)

* Helios4 Stretch 和 Bionic 镜像更新

## v5.50 (2018-06-28)

* Espressobin 镜像重建和仓库更新，默认 4.4.138，next 4.17.3，dev 4.18.RC，4.17.y 中的硬件加密支持，zram 和 zswap
* Odroid C2 Bug 修复更新

## v5.49 (2018-06-28)

* Amlogic Meson64 系列（Odroid C2、Lepotato 和 FriendlyARM K2 S905）已合并为一个内核。默认镜像带内核 4.14.52，next 带 4.17.3，DEV 带 4.18.RC，更新启动脚本，实现最新内核 Bug 修复
* 更新稳定仓库中的内核、桌面软件包和 armbian config（apt update & upgrade）

## v5.48 (2018-06-26)

* 添加 Odroid C2 使用 4.16.y（NEXT）和 4.18.y（DEV）的每日镜像，并希望修复了以太网驱动

## v5.47 (2018-06-22)

* Odroid C2 镜像重建。Legacy 内核升级到 3.16.57，next 到 4.14.51，u-boot 到 2018.05
* 添加 Tritium H5

## v5.46 (2018-06-20)

* 添加 Olimex Teres 每日构建
* 添加 FriendlyARM Nanopi K1 plus

## v5.46 (2018-06-06)

* 添加 Orange Pi Lite 2 和 One plus 的每日构建

## v5.45 (2018-05-23)

* Orangepi Zero+ 镜像重建

## v5.44 (2018-05-10)

* Espressobin 镜像重建并移入稳定。内核 4.14.40，Stretch、Xenial 和 Bionic。修复引导加载器、ath10 无线网卡支持
* 向主 apt 仓库添加初始 Bionic 存储
* Cubox-i / Hummingboard Bug 修复更新到 4.16.y 并重建镜像
* Odroid C2 镜像重建

## v5.41 (2018-02-10)

* 修复 Helios4 上的 LED 驱动
* sunxi/sunxi64 内核 Bug 修复更新。更新到 4.14.18
* Clearfog 和 Helios4 的 MVEBU next 内核更新（4.14.18 和默认 4.4.115）。上游修复、AUFS 和 Realtek 881yAU 驱动更新

## v5.40 (2018-02-05)

* 修复 Odroid C2 NEXT（内核 4.14.y）上的 eMMC 支持
* 更新 Helios4 上的 PWM 驱动
* MVEBU next 内核更新（Clearfog、Helios4）

## v5.38 (2018-01-29)

* 更新所有镜像
* 添加内核 4.14.y 的 H3/H5 测试镜像
* 添加 Nanopi M3/T3+/Fire 测试镜像
* 修复 Orangepi Win 上的蓝牙
* 主仓库更新，所有 NEXT 构建使用最新内核

## v5.37 (2018-01-23)

* Bug 修复版本
* armbianmonitor -u 修复
* 设置 cronjob 权限
* 替换 A20 板子上损坏的 u-boot 软件包
* 更新工具：hostapd、sunxi-tools、armbian-config
* 更新镜像：Bananapi、PRO、M2、BeelinkX2、Clearfog、Cubieboard2、Cubietruck、Cubox-i/HB、Espressobin、Helios4

## v5.36 (2017-12-03)

* [Bug 修复版本](https://forum.armbian.com/topic/5759-535-bug-questions-collection)

## v5.35 (2017-11-25)

* 主线内核更新到 4.13.y
* 主线 u-boot 更新到 v2017.09
* 添加新的 sunxi 设备树 overlays，修复并改进旧 overlays
* 在大多数基于 Allwiner 的小板子上默认启用 Micro-USB [g_serial](https://www.kernel.org/doc/Documentation/usb/gadget_serial.txt) 控制台
* Olimex Lime2 和 Micro：合并 eMMC 和普通版本
* Odroid C2：next 和 dev 分支迁移到主线 u-boot
* Odroid XU4：添加 dev 分支，next 分支迁移到主线 u-boot
* Clearfog：添加带主线 u-boot 的 dev 分支
* 为使用 legacy 内核的 Tinkerboard 添加 [7" RPi 显示屏](https://www.raspberrypi.org/products/raspberry-pi-touch-display/) 支持
* 所有主线内核：添加 Realtek 8811AU/8812AU/8814AU USB 无线驱动，支持监听模式和帧注入
* 所有板子：向仓库添加内核源码软件包（软件包名 `linux-source-${BRANCH}-${LINUXFAMILY}`，即 `linux-source-sunxi-next`）
* 新镜像默认不再安装内核 headers
* 新镜像默认不再安装额外的树外驱动和 USB Redirector
* 在新的 Ubuntu Xenial 镜像上从紧急 swap 切换到 zram
* 新硬件支持（稳定/受支持镜像）：NanoPi Duo、Orange Pi R1、Pinebook
* 新硬件支持（实验性）：Le Potato、NanoPi NEO 2、Orange Pi Zero Plus、Orange Pi Zero Plus 2 (H5)
* sunxi 主线 u-boot：重新启用 USB 键盘支持，并禁用任意按键停止启动序列——现在可用 <Ctrl-C> 中止自动启动

桌面镜像：

* xterm 被功能完整的 xfce 终端取代，
* 为 Chromium 添加内存配置文件缓存，
* 添加 OpenVPN 连接器，
* armbian-config、支持和捐赠的快捷方式移至菜单，
* 默认图标主题改为更轻量的主题（Numix），
* 修复登录 greeter 主题，
* 更改壁纸
* 更改 Allwinner legacy 内核上的 [CMA 处理](https://github.com/armbian/build/issues/744)

armbian-config：

* 从板子支持软件包中拆分出来，成为新软件包 `armbian-config`
* 管理板子硬件配置、热点、蓝牙、SSH 服务器
* 冻结/解冻内核升级
* 在稳定和 beta 构建之间切换，
* 在备用内核之间切换，
* 安装/卸载内核 headers，
* 更改时区、locale、主机名，
* 运行诊断工具，
* 启用/禁用 RDP 服务器，
* 第三方软件安装器：Samba、OMV、Pi hole、Transmission、...

构建脚本：

* 添加 Debian Stretch
* 大多数调整从内联文件移到板子支持包中的独立文件
* 固件 blobs 移到独立仓库
* 由于工具链兼容性问题，在额外软件编译过程中禁用 distcc

* [已知问题](https://forum.armbian.com/topic/5759-535-bug-questions-collection/)

* Allwinner A20/sun7i legacy 板子。更改的 CMA 设置阻止播放视频。[你需要向内核命令行添加 cma=96M](https://github.com/armbian/build/issues/744)

## v5.34 (2017-10-18)

* [由于内核 4.9.x 上 USB 安装损坏](https://forum.armbian.com/topic/5413-odroid-hc1-sata-install)重建 Odroid XU4/HC1 镜像进行 Bug 修复
* 添加 Le Potato 和 Orange Pi Zero 测试镜像（主线内核）
* 重建 Tinkerboard、MiQi 和 Pinebook 镜像

## v5.33 (2017-09-24)

* 重建 Odroid XU4/HC1 镜像

## v5.33 (2017-09-21)

* 重建 Tinkerboard 和 MiQi 镜像。Rockchip legacy 内核更新到 4.4.88，主线（NEXT）更新到 4.13.3

## v5.32 (2017-06-23)

* [由于内核 4.11.x 上加密函数损坏](https://forum.armbian.com/topic/4556-partial-bugfix-update/)的 Bug 修复版本

## v5.31 (2017-06-15)

* 由于一些 A10 / A20 板子上[网络故障](https://forum.armbian.com/topic/4498-no-boot-after-upgrade-to-530/)的 Bug 修复版本

**结束支持公告**

自本版本起，以下板子不再获得支持和更新：

* Cubieboard (Allwinner A10) - 硬件样本不足，无法维持支持
* Lamobo R1 (Allwinner A20) - 硬件设计缺陷，板载交换机的软件支持差
* Olimex Lime A10

## v5.30 (2017-06-14)

* 主线内核更新到 4.11
* 主线 u-boot 更新到 v2017.05
* Firefox 被 Chromium 取代（桌面镜像）
* sunxi 主线配置：添加设备树 overlays 支持（仅新镜像）
* sunxi 主线配置：添加 `armbian-add-overlay` 助手用于编译和激活 DT overlays（仅新镜像）
* log2ram：修复关机时保存 `/var/log` 内容
* 新硬件支持（稳定/受支持镜像）：Xunlong Orange Pi Zero Plus 2 (H3)、ASUS TinkerBoard、MiQi
* 重做软件包更新 MOTD 脚本以加快登录过程
* 添加配置文件 `/etc/default/armbian-motd` 用于禁用 MOTD 组件
* 添加基于 dialog 的配置程序 `armbian-config`（WIP）
* Banana Pi M2：修复 HDMI 视频输出
* Clearfog：调整温度读取
* i.MX6 主线：启用 HDMI 音频和 PCIe 总线支持

**结束支持公告**

自本版本起，以下板子不再获得支持和更新：

* Orange Pi (Allwinner A20) - 无硬件样本，已缺货
* Orange Pi Mini (Allwinner A20) - 无硬件样本，已缺货
* LeMaker Guitar (Actions S500)
* Roseapple Pi (Actions S500)

## v5.26, v5.27 (2017-02-24)

* 大多数内核的安全更新（仅软件包）
* 修复 hostapd 配置

## v5.25 (2017-02-02)

* armbian-install 扩展功能：你可以对目标分区并选择文件系统类型：ext2、ext3、ext4 和 BTRFS（BTRFS 需要内核 4.4+）
* 添加新板子：Clearfog Base、Lime2 eMMC、Lime A33、NanoPi M1+、OrangePi Zero、OrangePi PC2（仅主线，实验性）
* Clearfog 系列的新默认内核，将内核系列改为 "mvebu" 以避免冲突
* 默认禁用无线电源管理以提高某些驱动的性能
* 为主线内核添加无线驱动：OrangePi Zero、Neo Air
* 为所有板子实现 initrd 加载支持
* 将所有镜像移到单一 ext4 分区方案
* 更改桌面构建的默认壁纸、启动图标、窗口阴影
* Firefox 网页缓存移到内存
* 为没有网络接口的板子添加 g_serial 驱动，在各内核上均可工作（Opi Zero、Opi Lite、FA Neo Air）
* 在桌面构建中添加 "Software boutique" 应用安装器（目前在 arm64 上不能正常工作）
* 添加按板打补丁选项
* 为基于 H3 的板子添加 u-boot 视频驱动和启动 logo
* 为主线 H3 内核添加 simplefb 视频驱动（仅 HDMI）
* 更新 H3 平台上的 MALI 驱动，修复 2GB 板子上的问题
* 将 Lamobo R1 上的以太网交换驱动改为基于 DSA 的驱动（主线内核）
* 修复 H3 legacy 和 Odroid C2 的软光标（CLI）
* 根据用户请求扩展和调整多个内核配置
* 调整 sunxi 启动脚本以支持 SPI flash + USB 存储场景下启动（无 SD 卡）
* 放弃对 Debian Wheezy 和 Ubuntu Trusty 发布版本的支持
* sunxi 主线内核更新到 4.9.x，一些 dev 内核更新到 4.10
* 向默认安装添加 log2ram（Ramlog 的替代品）
* 更改首次运行逻辑，禁用强制自动重启
* 更改新用户账户创建逻辑，禁用用户创建失败时的强制重启

## v5.24

* 此版本未发布，仅用于每日镜像或用户自行构建的镜像

## v5.23 (2016-10-23)

* 修复 armbian-install 中的 Bug
* 修复 Allwinner 平台上的 u-boot 更新 Bug

已知问题：

* Lamobo R1 升级后无法启动

## v5.22 (2016-10-22)

* 修复 Odroid C2 上的 eMMC 安装
* 固件软件包拆分为最小（默认）和完整版本
* 为所有内核打补丁修复 [Dirty COW 漏洞](https://thehackernews.com/2016/10/linux-kernel-exploit.html)
* 添加 Odroid XU4 主线内核镜像
* 添加 Olimex A33 主线内核镜像
* 为 Cubox、Udoo 和 Udoo Neo 添加 Overlay FS
* 修复更多板子上的启动问题
* 更新 M2+ 上的无线驱动 (dhd)
* 更新 sun8i 默认内核上 OV5640 的驱动
* sunxi-next 内核版本更新到 4.8.4
* BananaPi M1+ 现在使用上游 DTB 文件 `sun7i-a20-bananapi-m1-plus.dtb`，现有镜像可能需要调整启动脚本

桌面镜像：

* 移除了预构建的 mpv 和 FFmpeg，改为只提供配置文件
* 修复基于 A10/A20 的板子上视频亮度的问题

构建脚本：

* DEBUG_MODE 重命名为 CREATE_PATCHES
* GLshim 移到私有目录，可通过更改 `LD_LIBRARY_PATH` 为选定应用激活

已知问题：

* eMMC 安装失败（将在 Bug 修复更新中修复）
* H3 开发内核 (4.8.4) 更新后无法启动
* C2 升级在编译 headers 时挂起 (Jessie)

## v5.20 (2016-09-16)

* 添加 FriendlyARM Neo legacy 和主线镜像（实验性）
* 添加 Orange Pi PC+ 主线内核（实验性）
* 添加带 legacy 内核的 Pine64 / Pine64+ 镜像
* 为 NAND/SATA/USB 安装器添加 UUID 支持
* 为 Cubox 系列 / Hummingboard 系列添加带主线内核的桌面镜像
* 在 H3 legacy 内核中启用 MIDI 音序器和 snd-rawmidi-seq
* 添加 H3 功耗工具以在 legacy 内核上控制板子功耗水平
* 修复并启用 Cubietruck 和 Cubox 系列 / Hummigboard 系列桌面上的蓝牙，两种内核均可
* 在蓝牙 legacy 内核上屏蔽 p2p0 wifi direct 设备
* 修复 Odroid C1/C2 升级失败
* Banana Pi PRO 上默认启用无线
* 为带 legacy 内核的 H3 板子添加新的屏幕分辨率
* H3 主线内核的 DeviceTree Overlay ConfigFS 接口
* 主线 u-boot 更新到 2016.09，应可修复带 eMMC 的 H3 板子上的启动失败
* 在主线 u-boot 中禁用 USB 键盘支持，应可修复连接 USB 设备时的启动失败

桌面镜像：

* WICD 被 NetworkManager 取代
* ALSA 被 PulseAudio 取代
* sunxi 板子：向带 Mali 支持的桌面镜像添加 [GLshim](https://github.com/ptitSeb/gl4es)（Orange Pi Plus 和 Orange Pi Plus 2e 除外）
* sunxi 板子：预构建的 mpv 现在支持 OSD 和字幕，通过设置环境变量 `VDPAU_OSD=1` 激活

构建脚本：

* 桌面构建完全重做——现在软件包从源码构建
* 添加 Lime 2 eMMC 作为构建目标（WIP）
* 添加 Pine64 / Pine64+ 主线（dev）目标（实验性）
* 添加 FriendlyArm Neo 作为构建目标
* 修复 MT7601 wifi 驱动构建
* github 下载重做
* 外部工具链重做

添加的额外软件包（默认不安装）：

* hostapd-realtek：hostapd 的替代品，支持多款 Realtek Wi-Fi 适配器
* fswebcam-gc2035：fswebcam 的替代品，支持基于 H3 的板子的 GC2035 摄像头驱动
* guvcview：原版 guvcview 的替代品，支持基于 H3 的 Orange Pi CMOS 摄像头

已知问题：

* Mali OpenGL ES 在 2GB 内存的 H3 板子上不工作（Orange Pi Plus 2、Orange Pi Plus 2e）
* 基于 A10/A20 的板子上硬件视频解码产生暗画面
* 依赖 livav 库的某些应用（如 minidlna）在 Jessie 镜像上可能不工作

## v5.17 (2016-07-07)

* 一些板子的 Bug 修复版本

## v5.16 (2016-07-05)

* Bug 修复版本。在 5.15 中我们意外覆盖了默认网络设置。如果你使用高级网络设置或固定 ip，请检查 /etc/network/interfaces
* 小改动

## v5.15 (2016-07-01)

* 为 Xunlong 廉价的 2MP GC2035 摄像头添加[改进的摄像头驱动](https://github.com/avafinger/gc2035)
* 为 3 款新的过热 H3 设备（BPi M2+、NanoPi M1、Beelink X2）改进降频/DRAM 设置
* 添加对 Beelink X2、NanoPi M1、Banana Pi M2+ 的官方支持
* 改进控制台输出（串口 + 显示）
* 终于摆脱了（有缺陷的）板子自动检测。我们不再为多个设备发布一个尝试在首次启动时检测/修复问题的镜像，而是每块板子提供专用镜像（Plus 和 Plus 2 以及两种 NanoPi M1 变体被视为同一设备，因为只有 DRAM/eMMC 容量不同）
* 尝试通过更好/统一的 led 处理改善用户体验（启动后立即亮灯，通过闪烁传达启动状态）
* 改进首次启动时的分区和文件系统调整大小，使之后克隆每个安装介质更容易
* 在所有 H3 设备上完全支持安装到 eMMC（`u-boot` 和 `armbian-install.sh` 修复）
* 改进所有 H3 板子（尤其是较新的 Orange）上的性能/散热/降频行为
* 防止 HDMI 屏幕伪影（默认禁用干扰的 TV Out）
* 为较老的 Orange 增强 8189ETV 驱动
* 添加 OPi Lite、PC Plus 和 Plus 2E 支持，包括新的 8189FTV Wi-Fi（客户端、AP 和监听模式，添加了随机 MAC 地址的修复）
* 添加内核内 corekeeper 补丁（在严重过热后热状况恢复正常时找回被杀死的 CPU 核心）
* 为 Orange Pi PC 添加 TV Out 补丁
* 由于改进了内核 headers 脚本编译，进一步改进驱动编译
* Initrd 支持
* 内核版本提高到 3.4.112
* 将整个内核源码树更换为[更新的 BSP 变体](https://github.com/friendlyarm/h3_lichee)，清理源码，重基所有 100+ 补丁（修复显示问题和 kswapd Bug，新的更高性能的 GPU 驱动，Mali400MP2 时钟提高到 600MHz）
* 向内核添加 RTL2832U 驱动（DVB-T）
* 修复 Odroid XU4 上的 Docker
* 为 Clearfog 和 Odroid XU4 添加 overlay fs
* 许多小修复

## v5.14 (2016-06-14)

* 所有镜像重建，大多数经过手动测试
* 添加 Beelink X2 镜像
* Cubox / Hummingboard 内核升级到 3.14.72 和 4.6.2
* Trusty 被 Xenial 取代

## v5.12 (2016-05-31)

* 更新 C1 镜像
* 为新 Orange 添加 wifi 驱动（modprobe 8189fs）
* 添加 Orange Pi Lite、PC Plus 和 Plus 2E 镜像

## v5.11 (2016-05-24)

* 各种 Bug 修复
* Actions Semi S500 板子的新可用镜像

## v5.10 (2016-05-01)

镜像：

* 所有 3.10+ 内核[已支持 Docker](https://forum.armbian.com/topic/490-docker-on-armbian/)
* 所有 A10/A20/H3 在桌面构建中带有硬件加速视频播放
* [修复 H3 板子上的 root 漏洞](https://github.com/armbian/build/issues/282)
* [修复 H3 板子上的 kswapd 100% Bug](https://github.com/armbian/build/issues/219)
* 修复 legacy 内核中的 SPDIF / I2S 音频驱动
* 修复 Udoo Neo 无线
* 修复慢速 SD 卡启动
* 修复 Allwinner SS 驱动
* 修复 Cubietruck 上的蓝牙，两种内核均可
* 修复 H3 板子上的无线驱动
* [修复 R1 交换驱动](https://github.com/armbian/build/commit/94194dc06529529015bfd04767865bbd04d29d9b)
* Allwinner 板子的内核升级到 3.4.112 和 4.5.2
* iMx6 板子的内核升级到 3.14.67 和 4.5.2
* Armada (Clearfog) 的内核升级到 3.10.101 和 4.5.2
* Udoo 板子的内核更新到 3.14.67 和 4.4.8
* Guitar (Lemaker) 的内核升级到 3.10.101
* H3/sun8i legacy 内核来自新的 Allwinner 更新源码（friendlyarm）
* [添加 Olimex Lime2 eMMC 支持](https://github.com/armbian/build/issues/258)
* [提高 sun8i/legacy 上的 MALI 时钟速度](https://github.com/armbian/build/issues/265)
* 添加 [Armbianmonitor](https://forum.armbian.com/topic/881-prepare-v51-v201604/?tab=comments#comment-7095)
* 添加 Odroid C1、C2(arm64)、Nanopi M1、Banana M2+、Pcduino 2 和 Pcduino 3。CLI 和桌面
* 向桌面添加 wifi radar
* 为 H3 板子添加预览主线内核镜像（4.6.RC1）
* 为所有 Allwinner 镜像添加 initrd 创建
* 添加 Hummigboard 2，带可用的 PCI 和板载无线，legacy 内核 3.14.65
* 为 H3 添加 eMMC 安装器
* 为 sun7i-legacy 添加 IFB 和网络调度支持
* 为 sun7i-legacy 添加 ax88179_178a USB 3.0 以太网驱动
* hostapd 作为独立软件包提供（armbian-hostapd）
* 更改首次启动流程并强制创建用户
* 详细 / 非详细启动几乎在所有板子上均可工作
* 在 sun8i 上启用 I2S
* 从自动构建中移除 Debian Wheezy
* 安装 headers 自动编译脚本
* 所有镜像使用 7zip 压缩

构建脚本：

* 主线和 allwinner legacy 的 GCC 5 支持
* RAW 镜像默认不压缩
* 添加 arm64 构建支持
* 添加 docker 作为宿主
* 添加 Belink X2（基于 H3 的播放器）和 Roseapple (S500) 作为 WIP 目标
* 引入按板子的 CLI_TARGET
* 准备 Xenial 目标
* 修复所有内核上的 USB redirector 构建
* Xenial 作为构建宿主的支持已完成 95%
* 实现自动工具链选择
* 代码清理，配置放入子文件夹
* extended_deboostrap 成为默认

已知 Bug：

* Udoo Neo 重启需要一段时间，1 分钟以上
* sun8i 内的 headers 需要一些修复
* 特定条件下 H3 板子自动检测失败

## v5.06 (2016-03-18)

* 内核版本提高到 3.4.111
* 安装时自动创建 headers（简化内核/驱动编译）
* 改进 SD 卡分区以帮助老旧/慢速卡的磨损均衡和垃圾回收
* 可以使用 _Ubuntu Xenial Xerus_ 作为目标
* 更改板子 led 行为（绿 == 电源，红 == 警告）
* 提升首次自动重启的速度
* 集成 OverlayFS 反向移植

## v5.05 (2016-03-08)

* Orange Pi 2 的自动检测现已可用
* Mali 加速对所有用户可用，不仅限于 root
* 首次启动和崩溃后记录详细启动日志（可使用 `sudo armbianmonitor -b` 切换详细日志）
* 由于反向移植的固件加载器补丁，支持更多 WiFi 适配器
* Orange Pi One (Lite) 上所有 3 个 USB 端口可用（[其中 2 个需要焊接](https://forum.armbian.com/topic/755-tutorial-orange-pi-one-adding-usb-analog-audio-out-tv-out-mic-and-ir-receiver/)）
* 所有 Orange Pi 上可使用 I2S（因为你需要调整 script.bin，参见[迷你教程](https://forum.armbian.com/topic/759-tutorial-i2s-on-orange-pi-h3/)）
* 默认显示分辨率设为 720p60，以修复首次启动时可能的 overscan 问题
* 硬件加速视频解码适用于大多数格式
* OPi Plus 现在可以从 eMMC 启动
* Udoo quad 镜像升级到 4.4.4

## v5.04 (2016-03-01)

* HDMI/DVI 可用（boot.cmd 设置中的 Bug）
* 修复重启问题（fex 设置中的 Bug）
* 1-Wire 可用（我们选择保持与 loboris 镜像的兼容性，因此数据引脚默认为 37。你可以在 [fex 文件](https://github.com/armbian/build/blob/6d995e31583e5361c758b401ea44634d406ac3da/config/orangepiplus.fex#L1284-L1286)中更改）
* 现在可以使用内置的 _h3disp_ 工具更改显示分辨率并在 HDMI 和 DVI 之间选择（在 loboris/Xunlong 的基于 Debian 的 OS 镜像的[独立版本](https://forum.armbian.com/topic/617-wip-orange-pi-one-support-for-the-upcoming-orange-pi-one/page/6/?tab=comments#comment-5480)中也应可用）。在终端中使用 `sudo h3disp` 即可了解
* 修复以太网问题（内核和 fex 修复的组合）
* Orange Pi Plus 上的 USB-to-SATA 桥接可用
* 修复 Orange Pi One 上的稳定性问题（由于错误 fex 设置导致的欠压）
* 修复 PC 上 2 个 USB 端口的问题（错误的内核配置）
* Mali400MP 加速（EGL/GLES）现已可用
* 挂起到 RAM 和通过电源按钮唤醒现已可用（无外设时功耗低于 0.4W）
* 在启动 GUI 前强制创建用户账户
* USB 和以太网 IRQ 妥善分布在各 CPU 核心上
* 完整 HDMI 颜色范围可通过 _h3disp_ 工具调整/访问
* 已可用作稳定的无头/服务器板子
* 用 3.4.110 和 4.4.3 重建 Cubieboard 1 和 2
* 修复 Cubietruck 上的蓝牙并用 3.4.110 和 4.4.3 重建
* 所有新镜像没有登录策略：强制用户生成

## v5.03 (2016-02-20)

* 重建 H3 镜像

## v5.02 (2016-02-18)

* 重建 H3 镜像

## v5.01 (2016-02-17)

* [Allwinner 板子](https://forum.armbian.com/topic/691-banana-pro-testers-wanted-sata-drive-not-working-on-some-boards/)的 Bug 修复更新
* [基于 H3 的板子的更新](https://github.com/armbian/build/commit/c93d7dfb3538c36739fb8841bd314d75e7d7cbe5)

## v5.00 (2016-02-12)

* 基于 Allwinner 的板子的主线内核升级到 4.4.1
* Allwinner 音频驱动在内核 4.4.1 上的播放和采集，[UAS](https://linux-sunxi.org/USB/UAS)、USB OTG、电池读数，
* 添加 Marvel Armada 内核 3.10.96、4.4.1 以及将 mPCI 改为 SATA 的补丁
* 添加 Cubox / Hummingboard 内核 4.4.1（仅串口控制台）
* firstrun 仅在需要时自动重启：wheezy 和一些 legacy 内核
* [添加 motd](https://forum.armbian.com/topic/602-new-motd-for-ubuntudebian/?tab=comments#comment-4223) 到 /etc/updated.motd……重新设计，为 Allwinner 板子添加电池信息，Bug 修复，着色
* 修复 Cubox / Hummingboard legacy 内核上的温度读取
* 修复 Allwinner 上的 FB turbo 构建
* 修复 A10 板子上的 NAND 安装（仅 Legacy 内核）
* 修复 USB 启动，在主线上添加 PWM
* 修复主线内核上 Banana PRO/+ 的板载无线——使用普通 Banana DT 运行
* 重新添加 USB 声音
* 添加 [A13 Olimex SOM](https://www.olimex.com/Products/SOM/A13/A13-SOM-512/)
* 为 legacy Allwinner 添加 [LIRC GPIO 接收和发送驱动](https://github.com/armbian/build/issues/135)
* 为主线和 Cubietruck、Cubieboard A10 的内核添加 LED MMC 活动指示
* 构建脚本：为 Allwinner 板子提供以 F2FS 根文件系统构建镜像的选项
* 构建脚本：为 Lemaker Guitar (NEXT)、Cubox (DEV) 添加备用内核

## v4.81 (2015-12-28)

* 构建脚本完全重做
* 为 Allwinner 板子添加新开发内核软件包 linux-image-dev-sunxi (4.4RC6)
* 添加 Lemaker Guitar，内核 3.10.55
* 添加 Odroid XU3/4，内核 3.10.94 和主线 4.2.8
* 基于 Allwinner 的板子的主线内核升级到 4.3.3
* Udoo 主线升级到 4.2.8，legacy 到 3.14.58
* cubox / hummingboard 升级到 3.14.58，添加主线内核 4.4
* 修复 Jessie RTC Bug，Jessie 镜像默认使用 systemd

## v4.70 (2015-11-30)

* Bug 修复更新（apt-get update && apt-get upgrade）
* 小改动和修复

## v4.6 (2015-11-24)

* 仅更新（apt-get update && apt-get upgrade）
* 基于 Allwinner 的板子的主线内核升级到 4.2.6
* 基于 Allwinner 的板子的 Legacy 内核升级到 3.4.110
* 添加新板子：Udoo Neo
* 为 Allwinner 主线内核添加 USB 打印机、CAN、CMA、ZSWAP、USB video class、CDROM 文件系统、传感器类等，…
* armbian-install 脚本重写。现在可以安装到任意分区
* 修复基于 Allwinner A10 的板子的 nand 安装：Cubieboard 1 / Lime A10
* 通用升级脚本 Bug 修复 / 重写
* legacy Allwinner 内核的 8 通道 HDMI 支持
* 修复无人值守升级
* 修复 sunxi tools
* 向构建脚本添加两个新选项：保留内核配置和 use_ccache
* 向 motd 添加内核版本

## v4.5 (2015-10-14)

* 基于 Allwinner 的板子的主线内核升级到 4.2.3
* Allwinner 的 legacy 内核从新源码（linux-sunxi）编译
* udoo 主线升级到 4.2.3
* cubox / hummingboard 升级到 3.14.54
* 更改内核命名：A10 = linux-image-sun4i，A20 = linux-image-sun7i
* 新板子：Banana M2、Orange+(A31S)、Cubieboard 1、Cubieboard 2 Dual SD、Lime A10
* 修复 Udoo legacy 无线问题
* 通过禁用 systemd 修复 Jessie 启动问题。可在启动脚本内重新启用
* 为 Jessie 添加 ramlog，因为我们不再有 systemd
* 更改 Cubietruck 和 Banana PRO 的无线驱动（现在是 ap6210）
* 为主线内核添加 ZRAM
* 修复 dvbsky 模块

以及一批小修复

## v4.4 (2015-10-01)

镜像：

* 主线内核升级到 4.2.2（Allwinner、Udoo Quad），
* legacy 内核升级到 3.4.109（Allwinner），
* 添加 I2C 支持和一批多媒体模块（DVB）（主线 Allwinner），
* Udoo quad 镜像修复 legacy 内核 3.14.28，
* Cubox 和 Hummingboard 内核升级到 3.14.53，
* 主线内核的 brcmfmac 驱动修复（Banana PRO / Cubietruck）
* 性能调整：选择最近的 Debian 镜像（Debian 镜像）
* 添加 Astrometa DVB 固件和 dvb-tools
* 添加 Nikkov 的 SPDIF / I2S 最新补丁（legacy Allwinner）
* 为 rtl8192cu 添加补丁：Add missing case in rtl92cu_get_hw_reg (Lamobo R1)
* 安装时更大的 NAND 启动分区
* 安装脚本 Bug 修复

脚本：

* 对较旧的 rootfs 缓存强制 apt-get update，
* 镜像加固操作安全性，
* 修复软件包 NAND/FAT/同版本安装失败，
* 镜像压缩功能重做，
* 更好的软件包安装检查，
* 添加 Debian 密钥以抑制 debootstrap 过程中的警告，
* 添加漂亮的进度条，
* 使用前添加 whiptail 下载（Bug 修复）

## v4.3 (2015-09-17)

* 基于 Allwinner 的板子的内核 4.2
* Udoo Quad 的内核 4.2
* 如果某些板子上因 RTC 未设置而未检测到以太网则绕行(?)
* 如果你使用 Armbian 4.2，更新是（半）自动完成的。你只需执行命令：apt-get update && apt-get upgrade。如果你从更旧的系统升级，请查看文档
* R1 上的 U-boot 现已更新到最新稳定版本（2015.07）
* 修复 AW SOM。可与最新 u-boot 配合使用，但需要你自行构建镜像
* 为 Allwinner 板子的内核 4.2 启用整个 USB net 和 HID 部分
* 修复升级脚本——仍有一些小 Bug
* 构建脚本修复，使其可在 Ubuntu 15.04 下工作
* 将 Bananapi 无线驱动（ap6210）加回 legacy 内核
* 由于麻烦太多，Udoo 官方内核（3.14.28）未更新

## v4.2 (2015-09-01)

镜像：

* 升级 NAND / SATA 安装器。可以一步安装到 SATA/NAND 启动
* 在旧的 3.4 和 4.x 之间轻松切换内核
* 自动内核更新（要禁用请注释 armbian 仓库 /etc/apt/sources.list）
* Allwinner 板子共享一个 4.x 内核和两个 3.4
* 所有板子共享相同的修订号
* 每块板子一个最小化 Ubuntu 桌面（Wicd、Firefox、Word）
* 大多数板子的 u-boot v2015.07
* Aufs 文件系统支持
* 内核 4.1.6 和 3.4.108
* 添加 Orangepi Mini、Cubieboard 1（仅 4.x）、带官方内核的 Udoo
* Wheezy、Jessie 和 Trusty 的仓库
* 在内核 4.x 中启用 USB 音频
* 修复内核 headers。更新内核时无需重建
* 修复启动脚本，使其也能从 FAT 分区加载
* 由于麻烦移除 Cubox 二进制仓库
* Docker 支持（内核 4.x）。早已存在 / 忘了提及
* nodm 更改默认登录

构建脚本：

* 更改结构：源码现在在 sources 文件夹，output 是我们产出的内容，deb 在一个文件夹
* 扩展桌面部分
* 可以一次性构建所有镜像，创建软件包仓库
* SD 卡初始大小为 4Gb，变量传入 configuration.sh
* 可用板子列表现在从文件 configuration.sh 创建
* 修复镜像压缩问题
* 打补丁部分重做
* 现在使用第一个 FAT 启动分区可修复启动脚本
* Uboot TAG 移到 configuration.sh 且某些板子不同
* 源码分支的新变量。仅为移除检出时的错误

## v4.1 (2015-08-05)

* 添加桌面镜像
* 带许多新特性的 U-Boot 2015.07
* 添加通过仓库 apt.armbian.com 自动系统更新
* 首次启动时初始化 Root 密码更改
* 3.4.108 内核修复，4.1.4 Allwinner Security System

## v4.0 (2015-07-12)

* 修复稳定性问题，4.x 中的温度显示
* 内核升级到 3.4.108 和 4.1.2

## v3.9 (2015-06-11)

* Bug 修复版本
* 内核 4.0.5 流量控制支持
* 修复内核 4.x 上的 SATA / USB 安装
* 添加 256Mb 紧急 swap 区域，在首次启动时自动创建

## v3.8 (2015-05-21)

* Bug 修复版本：Cubietruck 镜像成功在 Cubietruck 上启动。我等待自动重启然后测试了远程登录
* 内核 4.0.4 添加电源开/关按钮支持
* 两者：修复 Jessie，修复以太网初始化（uboot）
* armbian.com 亮相

## v3.7 (2015-05-14)

* 内核 4.0.3 一些新功能
* 内核 3.4.107 添加 sunxi 显示管理器以按需更改 FB
* 两者：修复 Ubuntu 和 jessie 安装错误，由于 Jessie 和 Ubuntu 中的问题移除 busybox-syslogd 并改用默认 logger，修复 apt-get upgrade，更新文档，Uboot 修复到 2015.4——不再来自 dev 分支
* 构建脚本重做——镜像大小压缩到实际大小，SD 卡上可有 fat 启动分区，多个脚本 Bug 修复

## v3.6 (2015-04-29)

* 内核 3.19.6
* 内核 3.4.107，更好的 BT 加载方案

## v3.5 (2015-04-18)

* 内核 3.19.4：修复 AP 模式，修复 USB，添加 8192CU 模块
* 通用：apt-get upgrade 就绪但尚未启用，修复串口控制台，修复 jessie 下的 hostapd，轻松切换内核，最新补丁的 hostapd 以获得最佳性能——普通版和 Realtek 适配器版，自动 IO 调度器脚本
* 构建脚本：全部内容打包为 DEB

## v3.4 (2015-03-28)

* 内核 3.19.3：docker 支持、apple hid、pmp、nfsd、sata 性能修复
* 内核 3.4.106：pmp、a20_tp - soc 温度传感器
* 通用：修复控制台设置，headers Bug 修复，nand 安装修复
* 构建脚本：仅内核构建，自定义软件包安装，硬件加速桌面构建作为选项

## v3.3 (2015-02-28)

* 内核 3.19.0：许多新特性和修复
* Bug 修复：CT 无线在所有内核中工作

## v3.2 (2015-01-24)

* 两种内核上均可编译外部模块
* 内核 3.19.0 RC5
* Bug 修复：安装脚本、headers、bashrc、spi

## v3.1 (2015-01-16)

* 内核 3.19.0 RC4
* 添加 Cubieboard 1 镜像
* 由于 u-boot 变更，放弃 CB2 和 CT 的双启动。现在是独立镜像
* 新的用户友好的 SATA + USB 安装器，主线上也有

## v3.0 (2014-12-29)

* 主线镜像的内核 3.18.1
* 添加 Ubuntu Trusty (14.04 LTS) 镜像
* Bug 修复：自动软件包更新

## v2.9 (2014-12-03)

* 内核 3.4.105，带新 MALI 驱动和其他修复
* 添加：Jessie 镜像
* 构建脚本重大重写——镜像构建快得多
* 修复：MIN/MAX 设置失败

## v2.8 (2014-10-17)

* 添加：ondemand 调频策略、fhandle、squashfs 和 btrfs
* 移除：bootsplash、lvm、issue 中的版本号
* 修复：自定义脚本、Jessie 升级
* 禁用：BT 固件加载，用以下命令重新启用：insserv brcm40183-patch
* 添加 RT 8188C、8192C 的可用驱动

## v2.7 (2014-10-01)

* 内核 3.4.104
* 自动 Debian 系统更新
* VGA 输出现为默认，但如果首次启动时连接了 HDMI，则永久切换到 HDMI。首次重启后生效！
* 修复 NAND 安装脚本。/boot 默认挂载。内核升级现在与 SD 系统相同
* Cubieboard2 - 禁用 Cubietruck 专用脚本（BT 固件、LED 禁用）
* 添加网络聚合和 "notebook" 模式配置（/etc/network/interfaces.bonding）
* IR 接收器已预配置默认驱动和 LG 遥控器（/etc/lirc/lircd.conf），高级驱动已存在但被禁用
* 添加 SPI 和 LVM 功能
* 添加 Debian logo 启动画面镜像
* 添加 build essentials 软件包

## v2.6 (2014-08-22)

* 内核 3.4.103 和 3.17.0-RC1
* 添加 GPIO 补丁（仅 3.4.103）

## v2.5 (2014-08-02)

* 内核 3.4.101 和 3.16.0-RC4
* 构建脚本重大重写

## v2.4 (2014-07-11)

* 内核 3.4.98
* 默认 root 密码 (1234) 在首次登录时过期
* 构建脚本重写，现在 100% 非交互过程，时区作为配置选项
* Bug 修复：移除 /lib/modules 中不存在的链接

## v2.3 (2014-07-02)

* 内核 3.4.96
* 添加 cpuinfo 序列号
* Bug 修复：稳定性问题——降频至出厂默认值，Jessie 中启用 root SSH 登录，eth0 专用核心修复
* disp_vsync 内核补丁

## v2.2 (2014-06-26)

* 内核 3.4.94
* 添加 Jessie 发行版镜像
* 更新 hostapd、bashrc、构建脚本
* Bug 修复：禁用首次启动时的升级和最佳镜像搜索，蓝牙启用器修复
* MD5 哈希镜像保护

## v2.1 (2014-06-13)

* 内核 3.4.93
* 板载蓝牙终于可用
* 小性能修复
* Allwinner Security System 加密加速器

## v2.0 (2014-06-02)

* 内核 3.4.91，带许多修复
* 修复 Cubieboard 2 稳定性问题
* eth0 中断使用专用核心
* 全局 bashrc /etc/bash.bashrc
* 首次运行时详细输出和软件包升级

## v1.9 (2014-04-27)

* 包含内核 headers
* 集群支持
* 带 RAW 接收和发送的高级 IR 驱动
* 蓝牙就绪（仅与受支持的 USB 设备配合工作）
* Bug 修复：VLAN、登录脚本、构建脚本
* 新软件包：lirc、bluetooth

## v1.8 (2014-03-27)

* 内核 3.4.79
* Alsa I2S 补丁 + 基础 ALSA 工具
* 性能调整：CPU 超频至 1.2Ghz，SD 用 IO 调度器 NOOP，sda 用 CFQ，启用 journal 数据回写
* 可用内存 = 2000MB
* 最小化启动时的控制台输出
* MAC 地址来自芯片 ID，可选手动
* 最新（Access point）hostapd，2.1 final 版本
* 登录脚本显示当前 CPU 温度、硬盘温度和实际可用内存
* 首次启动时自动选择最快的 Debian 镜像
* 新软件包：alsa-utils netselect-apt sysfsutils hddtemp bc

## v1.7 (2014-02-26)

* 闪存介质性能调整，减少写入，用 ramlog 应用将 tmp 和日志放入 RAM——关机时同步日志
* SATA 安装脚本
* 动态 MOTD：Cubieboard / Cubietruck
* 禁用启动时的 Debian logo
* 新软件包：figlet toilet screen hdparm libfuse2 ntfs-3g bash-completion

## v1.6 (2014-02-09)

* 添加 Cubieboard 2 支持
* 构建脚本为 VGA 和 HDMI 创建独立镜像
* NAND 安装脚本添加 Cubieboard 2 支持

## v1.52 (2014-02-07)

* 各种内核调整，启用更多模块
* 根文件系统可移到 USB 驱动器
* Bug 修复：NAND 安装脚本

## v1.5 (2014-01-22)

* 热点 Wifi 接入点 / Hostapd 2.1
* Bug 修复：MAC 创建脚本、SSH 密钥创建、移除重复软件包，…
* 图形桌面环境升级就绪

## v1.4 (2014-01-12)

* Patwood 的内核 3.4.75+，带许多特性
* 优化的 CPU 调频 480-1010Mhz，配 interactive 调频策略
* 包含 NAND 安装脚本
* Cubietruck MOTD
* USB redirector——用于通过 TCP/IP 共享 USB

## v1.3 (2014-01-03)

* CPU 调频 30-1000Mhz
* gpio 补丁

## v1.23 (2014-01-01)

* 添加 HDMI 版本
* 添加 sunxi-tools
* build.sh 转移到 Github 仓库
* 禁用 LED 闪烁

## v1.2 (2013-12-26)

* 更改内核和硬件配置仓库
* 内核 3.4.61+
* wi-fi 可用
* 更新手册指南

## v1.0 (2013-12-24)

* 总可用内存为 2G（默认禁用 GPU 内存）
* 千兆以太网完全可运行
* 启用 sata 驱动
* 根文件系统自动调整大小
* 首次启动时固定 MAC 地址
* 内核 3.4.75
* root 密码=1234
* Bug：wifi 和蓝牙不工作
