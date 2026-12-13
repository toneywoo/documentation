---
title: "Shlink"
seo_title: "在 Armbian 上安装 Shlink"
description: "在 Armbian 上安装并运行 Shlink——Shlink URL 短链接生成器。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/SHL001.png
category: "WebHosting"
comments: true
---

> 译自 [docs/software/shlink.md](../../docs/software/shlink.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Shlink


<!--- section image START from tools/include/images/SHL001.png --->
![Shlink](../../docs/images/SHL001.png){ .app-logo }
<!--- section image STOP from tools/include/images/SHL001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://shlink.io/documentation/) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:8085`


<!--- header START from tools/include/markdown/SHL001-header.md --->
[Shlink](https://shlink.io) 是一个自托管的 URL 短链接生成器。它在你自己的域名上把长链接变成短链接，支持自定义 slug、标签、过期日期和二维码。
使用 REST API、`shlink` 命令行或 [Shlink Web 客户端](https://app.shlink.io)来管理链接。

<!--- header STOP from tools/include/markdown/SHL001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Web Hosting → Shlink** 安装

该应用没有独立镜像。[先安装 Armbian 系统镜像](index.md#how-to-install-an-app)，然后再安装应用。如需应用帮助，请[阅读其文档](https://shlink.io/documentation/)。

~~~ custombash title="CLI install"
armbian-config --cmd SHL001
~~~


<!--- footer START from tools/include/markdown/SHL001-footer.md --->
=== "短域名"

    安装过程会询问短链接所用的域名，例如 `go.example.com`。

    - 不带端口的域名使用 HTTPS。此时 Shlink 只监听 `127.0.0.1:8085`。请在前面放一个带证书的反向代理，例如 [SWAG](swag.md)。
    - 保留默认的 `<your.IP>:8085`，则只在局域网内使用 Shlink。
    - 如需无人值守安装，请在环境中设置域名：

    ```sh
    sudo SHLINK_DOMAIN=go.example.com armbian-config --api module_shlink install
    ```

=== "API 密钥"

    安装过程会创建一个 API 密钥。从设置文件中读取它：

    ```sh
    sudo grep INITIAL_API_KEY /armbian/shlink/shlink.env
    ```

    创建一个短链接。通过 HTTPS 使用你的短域名。`http://<your.IP>:8085` 形式仅用于局域网安装。

    ```sh
    curl -X POST https://go.example.com/rest/v3/short-urls \
      -H "X-Api-Key: <key>" -H "Content-Type: application/json" \
      -d '{"longUrl": "https://docs.armbian.com/", "customSlug": "docs"}'
    ```

=== "命令行"

    ```sh
    docker exec -it shlink shlink short-url:create https://docs.armbian.com/
    docker exec -it shlink shlink short-url:list
    ```

=== "目录"

    - 设置与 API 密钥：`/armbian/shlink/shlink.env`
    - 数据：`/armbian/shlink/data/`

=== "查看日志"

    ```sh
    docker logs -f shlink
    ```

<!--- footer STOP from tools/include/markdown/SHL001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_shlink install` |
| 移除 Shlink | `armbian-config --api module_shlink remove` |
| 清除 Shlink（含数据文件夹） | `armbian-config --api module_shlink purge` |
| 状态 | `armbian-config --api module_shlink status` |
| 帮助 | `armbian-config --api module_shlink help` |

---

_Armbian [Web 服务器、LEMP、反向代理与 Let's Encrypt SSL](web-hosting.md) 软件板块的一部分。_