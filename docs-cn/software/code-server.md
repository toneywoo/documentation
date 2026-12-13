---
title: "Code-server"
seo_title: "在 Armbian 上安装 Code-server"
description: "在 Armbian 上安装并运行 Code-server——浏览器中的 Code-server VS Code。可在 ARM64 与 x86 单板计算机上运行。"
image: /images/COD001.png
category: "DevTools"
comments: true
---

> 译自 [docs/software/code-server.md](../../docs/software/code-server.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Code-server


<!--- section image START from tools/include/images/COD001.png --->
![Code-server](../../docs/images/COD001.png){ .app-logo }
<!--- section image STOP from tools/include/images/COD001.png --->


:material-cpu-64-bit:{ title="Architecture" } <span style="background-color:#e0e0e0; color:#333333; padding:3px 6px; border-radius:4px; font-size:90%;">x86-64</span> <span style="background-color:#d3f9d8; color:#1b5e20; padding:3px 6px; border-radius:4px; font-size:90%;">arm64</span> · <span style="background-color:#ffffff; color:#039BE5; padding:3px 6px; border-radius:4px; font-size:90%;">🐳 Docker</span> · :material-book-open-variant:{ title="Documentation" } [Documentation](https://github.com/linuxserver/docker-code-server) · :material-lan-connect:{ title="Access port" } `http://<your.IP>:8443`


<!--- header START from tools/include/markdown/COD001-header.md --->
Code-server 是在远程服务器上运行的 VS Code，可通过浏览器访问。这把 Visual Studio Code 的完整能力带到了任何有 Web 浏览器的设备上，无需本地安装，同时在你所有设备上保持一致的开发环境。

code-server 构建于 [VS Code](https://code.visualstudio.com/) 开源基础之上，以熟悉的 VS Code 界面提供企业级的远程开发能力。它由 [LinuxServer.io](https://www.linuxserver.io/) 维护，并针对容器化部署做过优化，非常适合 ARM 设备、云服务器或家庭实验室（homelab）环境上的开发。

*主要功能*

- **完整的 VS Code 体验**：完全访问 VS Code 扩展市场、主题和设置
- **基于浏览器的访问**：开发环境可通过 Chrome、Firefox、Safari 或 Edge 使用
- **资源高效**：把编译和开发任务卸载到性能更强的服务器上
- **持久工作区**：所有设置、扩展和文件跨会话保存
- **多用户支持**：每个容器提供一个隔离的开发环境
- **SSH 集成**：内置终端，可直接访问服务器并执行命令行操作
- **扩展市场**：为任意语言或框架安装数千个 VS Code 扩展
- **跨平台**：可从 Windows、Mac、Linux、iOS 或 Android 设备进行开发

---

非常适合在**基于 ARM 的 SBC**、**云实例**或**家庭实验室服务器**上工作的开发者——他们需要一种随时随地可用、一致而强大的开发环境。

<!--- header STOP from tools/include/markdown/COD001-header.md --->


从 **[armbian-config](../../config/index.md) → Software → Dev Tools → Code-server** 安装

该应用没有独立镜像。请先[安装 Armbian 系统镜像](index.md#how-to-install-an-app)，再安装应用。如需应用方面的帮助，请[阅读其文档](https://github.com/linuxserver/docker-code-server)。

~~~ custombash title="CLI install"
armbian-config --cmd COD001
~~~


<!--- footer START from tools/include/markdown/COD001-footer.md --->
=== "访问 Web 界面"

    - 默认登录：默认无需密码（见下方可选变量）

    **注意**：Code-server 默认使用带自签名证书的 HTTPS。你的浏览器可能会显示安全警告——这对自签名证书来说属于正常现象。

=== "目录"

    - 安装目录：`/armbian/code-server`
    - 配置目录：`/armbian/code-server/config`

=== "可选环境变量"

    你可以通过传入额外的环境变量来定制 code-server：

    - **PASSWORD** - 为 Web 界面访问设置简单密码（不建议用于生产环境）
    - **HASHED_PASSWORD** - 设置哈希密码以增强安全性（推荐）
    - **SUDO_PASSWORD** - 为 code-server 终端内的 sudo 访问设置密码
    - **PROXY_DOMAIN** - 为反向代理配置配置代理域名
    - **DEFAULT_WORKSPACE** - 设置默认工作区目录
    - **PWA_APPNAME** - 自定义 PWA（渐进式 Web 应用）名称

    要添加这些变量，请编辑容器并重启：

    ```sh
    docker stop code-server
    docker rm code-server
    # Then reinstall with modified environment variables
    ```

=== "查看日志"

    ```sh
    docker logs -f code-server
    ```

=== "密码哈希"

    为 HASHED_PASSWORD 变量生成哈希密码：

    ```sh
    docker run -it --rm lscr.io/linuxserver/code-server:latest hash_password
    ```

=== "故障排查"

    - **浏览器显示证书警告**：接受安全警告以继续（自签名证书）
    - **无法访问 Web 界面**：检查防火墙是否开放了 8443 端口
    - **扩展无法安装**：检查容器的互联网连接
    - **性能缓慢**：考虑提高 Docker 资源限制

<!--- footer STOP from tools/include/markdown/COD001-footer.md --->


**所有 `armbian-config` 命令**

| 操作 | 命令 |
| --- | --- |
| 安装 | `armbian-config --api module_code-server install` |
| 移除 Code-server | `armbian-config --api module_code-server remove` |
| 清除 Code-server（含数据文件夹） | `armbian-config --api module_code-server purge` |
| 状态 | `armbian-config --api module_code-server status` |
| 帮助 | `armbian-config --api module_code-server help` |

---

_Armbian [开发应用与工具](dev-tools.md) 软件的一部分。_