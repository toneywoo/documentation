---
seo_title: "Armbian 登录 shell 与 MOTD 设置"
description: "用 armbian-config 工具在 Armbian 单板计算机上更改默认登录 shell 并自定义 MOTD 登录横幅。"
comments: true
---

> 译自 [docs/config/user.md](../../docs/config/user.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# Shell 与 MOTD


更改 shell、调整 MOTD

## 更改 shell


将整个系统的 shell 改为 ZSH


<!--- section image START from tools/include/images/SHELL1.png --->
![更改 shell](../../docs/images/SHELL1.png)
<!--- section image STOP from tools/include/images/SHELL1.png --->


<!--- header START from tools/include/markdown/SHELL1-header.md --->
ZSH 是一个强大且可自定义的 shell，旨在作为 BASH 的增强替代品。与 `armbian-zsh` 集成的 Oh My Zsh 搭配后，它提供丰富的插件系统、漂亮的主题，以及自动建议、语法高亮、更便捷的导航等提效特性。

<!--- header STOP from tools/include/markdown/SHELL1-header.md --->


~~~ bash title="Change shell"
armbian-config --cmd SHELL1
~~~


~~~ bash title="Change shell system wide to BASH"
armbian-config --cmd SHELL2
~~~



## 调整 MOTD


调整欢迎界面（motd）


<!--- section image START from tools/include/images/MOTD01.png --->
![调整 MOTD](../../docs/images/MOTD01.png)
<!--- section image STOP from tools/include/images/MOTD01.png --->


~~~ bash title="Adjust MOTD"
armbian-config --cmd MOTD01
~~~