---
seo_title: "Armbian SSH 守护进程与 2FA 远程访问"
description: "在 Armbian 单板计算机上用 armbian-config 管理 SSH 守护进程、加固远程访问并启用双因素认证（2FA）。"
comments: true
---

> 译自 [docs/config/access.md](../../docs/config/access.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# SSH 守护进程


管理 SSH 守护进程选项、启用 2FA

## 原生


禁用 root 登录


<!--- section image START from tools/include/images/ACC001.png --->
![原生](../../docs/images/ACC001.png)
<!--- section image STOP from tools/include/images/ACC001.png --->


<!--- header START from tools/include/markdown/ACC001-header.md --->
管理原生 SSH 守护进程，让你能配置 SSH 服务器设置，例如登录安全、认证方式与连接限制。它还能设置双因素认证（2FA），基于时间的一次性验证码（TOTP）为 SSH 访问再加一层保护，比单纯用密码更安全。

<!--- header STOP from tools/include/markdown/ACC001-header.md --->


~~~ bash title="Native"
armbian-config --cmd ACC001
~~~


~~~ bash title="Enable root login"
armbian-config --cmd ACC002
~~~


~~~ bash title="Disable password login"
armbian-config --cmd ACC003
~~~


~~~ bash title="Enable password login"
armbian-config --cmd ACC004
~~~


~~~ bash title="Disable Public key authentication login"
armbian-config --cmd ACC005
~~~


~~~ bash title="Enable Public key authentication login"
armbian-config --cmd ACC006
~~~


~~~ bash title="Disable OTP authentication"
armbian-config --cmd ACC007
~~~


~~~ bash title="Enable OTP authentication"
armbian-config --cmd ACC008
~~~


~~~ bash title="Generate new OTP authentication QR code"
armbian-config --cmd ACC009
~~~


~~~ bash title="Show OTP authentication QR code"
armbian-config --cmd ACC010
~~~


~~~ bash title="Disable last login banner"
armbian-config --cmd ACC011
~~~


~~~ bash title="Enable last login banner"
armbian-config --cmd ACC012
~~~













## 容器化


沙盒化、容器化的 SSH 服务器


<!--- section image START from tools/include/images/SSH001.png --->
![容器化](../../docs/images/SSH001.png)
<!--- section image STOP from tools/include/images/SSH001.png --->


<!--- header START from tools/include/markdown/SSH001-header.md --->
沙盒化、容器化的 SSH 服务器让你能提供 ssh 访问，而不必把整个服务器的钥匙交出去。通过私钥授予 ssh 访问权往往意味着授予对服务器的完全访问权。这个容器创建了一个受限的沙盒环境供他人 ssh 进入。用户只能访问映射进容器的文件夹以及容器内运行的进程。
<!--- header STOP from tools/include/markdown/SSH001-header.md --->


~~~ bash title="Containerised"
armbian-config --cmd SSH001
~~~


<!--- footer START from tools/include/markdown/SSH001-footer.md --->
=== "访问 SSH 服务器"

    - `ssh username@<your.IP> -p 2222`

=== "目录"

    - 安装目录：`/armbian/openssh-server`
    - 配置目录：`/armbian/openssh-server/config`
    - 共享存储目录：`USER_DEFINED`

=== "查看日志"

    ```sh
    docker logs -f openssh-server
    ```

<!--- footer STOP from tools/include/markdown/SSH001-footer.md --->


~~~ bash title="Remove sandboxed SSH server"
armbian-config --cmd SSH002
~~~


~~~ bash title="Purge sandboxed SSH server with data folder"
armbian-config --cmd SSH003
~~~