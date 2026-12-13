---
title: "Immich"
seo_title: "在 Armbian 上安装 Immich"
description: "在 Armbian 上安装并运行 Immich——高性能自托管照片与视频备份方案。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/IMM001.png
category: "Media"
comments: true
---

> 译自 [docs/software/immich.md](../../docs/software/immich.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Immich


<!--- section image START from tools/include/images/IMM001.png --->
![Immich](../../docs/images/IMM001.png){ .app-logo }
<!--- section image STOP from tools/include/images/IMM001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://immich.app/docs) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:8077`


<!--- header START from tools/include/markdown/IMM001-header.md --->
[**Immich**](https://immich.app/) 是一套自托管的照片与视频备份方案，为以下需求的个人和家庭而设计：

- 作为 Google Photos 或 iCloud 等云服务的替代  
- 一个私有、安全的存储、浏览和分享回忆的地方  
- 自动手机上传、人脸识别和搜索等强大功能  
- 现代、响应式的 Web 与移动界面，便于访问

得益于 Immich 采用 NestJS、TypeScript 和机器学习集成等现代技术构建，用户能获得流畅、智能的媒体体验。无论你是备份手机照片的普通用户，还是在多台设备上管理媒体的技术达人，Immich 都能在你自己的服务器上提供云方案般的灵活与掌控。

**小结**

- 如果你想要完全的隐私、开源的灵活性以及对数据的掌控，**Immich** 是理想选择。
- **Google Photos** 方便、精致，但在隐私和规模化成本上有代价。
- **Synology Photos** 很适合已在使用 Synology NAS 的家庭或小型办公室，性能良好且功能集成。

<!--- header STOP from tools/include/markdown/IMM001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Media → Immich** 安装

该应用没有独立镜像。请先[安装 Armbian 系统镜像](index.md#how-to-install-an-app)，再安装应用。如需应用方面的帮助，请[阅读其文档](https://immich.app/docs)。

~~~ custombash title="CLI install"
armbian-config --cmd IMM001
~~~


<!--- footer START from tools/include/markdown/IMM001-footer.md --->
=== "默认凭据"

    - 邮箱：*（在初始设置期间设定）*
    - 密码：*（在初始设置期间设定）*

=== "目录"

    - 上传：`/armbian/immich/photos/upload/`
    - 缩略图：`/armbian/immich/photos/thumbs/`
    - 头像图片：`/armbian/immich/photos/profile/`
    - 媒体库：`/armbian/immich/photos/library/`
    - 编码视频：`/armbian/immich/photos/encoded-video/`
    - 备份：`/armbian/immich/photos/backups/`

=== "查看日志"

    ```sh
    docker logs -f immich
    ```

=== "Immich vs Google Photos vs Synology Photos"

    | 功能 / 方面               | **Immich**                                | **Google Photos**                           | **Synology Photos**                         |
    |-------------------------------|-------------------------------------------|---------------------------------------------|---------------------------------------------|
    | **托管方式**                   | 自托管                               | 云端（Google 基础设施）               | 自托管（在 Synology NAS 上）               |
    | **隐私与掌控**         | 完全掌控，私有数据存储        | 数据由 Google 存储和分析          | 在你的 NAS 环境内完全掌控    |
    | **自动上传**         | 支持（通过移动应用）                      | 支持（通过移动应用）                        | 支持（通过移动应用或 Synology Drive）      |
    | **人脸识别**        | 支持（设备端）                           | 支持（基于云端）                           | 支持（设备端）                             |
    | **物体与场景检测**  | 支持（有限但在改进中）               | 支持（先进 AI）                           | 支持（基础）                                 |
    | **Web 界面**             | 支持（现代且响应式）               | 支持                                         | 支持                                         |
    | **移动应用**               | 支持（iOS 与 Android）                       | 支持（iOS 与 Android）                         | 支持（iOS 与 Android）                         |
    | **相册与分享**          | 支持（含公开与私密分享）     | 支持（高级分享选项）              | 支持                                         |
    | **多用户支持**        | 支持                                       | 有限（基本为单用户）                | 支持（多用户，与 NAS 用户绑定）         |
    | **原始画质备份**   | 支持（无压缩）                      | 仅付费存储                      | 支持（取决于 NAS）                         |
    | **离线访问**            | 有限（取决于应用配置）            | 支持（配合同步）                             | 支持                                         |
    | **开源**               | 是                                       | 否                                          | 否                                          |
    | **硬件要求**      | 任何能跑 Docker 的服务器或 NAS          | 不适用（运行在 Google 云上）                | 需要 Synology NAS                       |
    | **价格**                     | 免费（自托管，硬件费用自理）  | 免费（有限制）/ 存储付费  | 随 NAS 附带，需硬件成本   |

<!--- footer STOP from tools/include/markdown/IMM001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_immich install` |
| 移除 Immich | `armbian-config --api module_immich remove` |
| 清除 Immich（含数据文件夹） | `armbian-config --api module_immich purge` |
| 状态 | `armbian-config --api module_immich status` |
| 帮助 | `armbian-config --api module_immich help` |

---

_Armbian [媒体服务器、整理器与编辑器](media.md) 软件的一部分。_