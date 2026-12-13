---
title: Armbian 社交媒体频道
seo_title: "Armbian 的 IRC、Discord 与社交媒体频道"
description: Armbian 项目团队维护的社交媒体频道
---

> 译自 [docs/community/chat.md](../../docs/community/chat.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 社交媒体

## Armbian 在 X 与 Mastodon 上

Armbian 的简短公告通过 𝕏（前身为 Twitter）发布：<https://twitter.com/armbian> 与 <https://fosstodon.org/@armbian>

# IRC 频道 / Discord

## 👏 概览

正如[论坛](https://forum.armbian.com/topic/12803-armbian-irc-channel/)里宣布过的，所有感兴趣的都可以用[互联网中继聊天（简称 *IRC*）](https://de.wikipedia.org/wiki/Internet_Relay_Chat)实时交流。
CLI 常用的 IRC 客户端有 [Weechat](https://weechat.org/) 或 [Irssi](https://irssi.org/)，GUI 的有 [Hexchat](https://hexchat.github.io/) 或 [Konversation](https://konversation.kde.org/)。  

除此之外，也可以用 *Discord* 交流。

## 🔌 怎么连接

### IRC

Libera 网络：

- 服务器：`irc.libera.chat`  
- 端口：`6697`（TLS，推荐）/ 不加密：`6667`
- 频道：见下面的列表

使用加密端口 `6697` —— NickServ 认证会发送你的凭据，所以避开明文的 `6667`。要进入 `#armbian` 主频道，在 Libera 上用 Nickserv 注册是强制的。更多信息见 [Libera Chat 文档](https://libera.chat/guides/registration)。

### Discord

直接点这里：[https://discord.com/invite/armbian](https://discord.com/invite/armbian)  

以 `#armbian-` 开头的频道在 Discord 与 Libera IRC 之间双向中继，所以你加入 IRC 还是 Discord 都一样，两端都能收到你的消息。更多信息看 `#welcome-and-rules`。
主频道 `#armbian` 与 `#armbian-announcements` 也在 Discord 与 Libera 之间中继。

## 🛑 规则

论坛的注册条款与规则同样适用于我们的聊天：[https://forum.armbian.com/terms](https://forum.armbian.com/terms)

## 💬 频道（依平台不同，可能只有部分可用）

- **`#armbian`** 是项目的主频道。问题追踪、用户之间的相互支持，或[即将发布的版本规划讨论](../releases/release-model.md)。
- **`#armbian-announcements`**：来自 Armbian 团队的重要消息。你肯定想挂在这里。受管理频道
- **`#armbian-devel`**：构建引擎开发话题
- **`#armbian-desktop`**：桌面环境开发
- **`#armbian-allwinner`** Allwinner 相关 SoC 话题
- **`#armbian-amlogic`** Amlogic 相关 SoC 话题
- **`#armbian-rockchip`** Rockchip 相关 SoC 话题
- **`#armbian-other`** 其他 SoC 与 SoC 家族
- **`#armbian-offtopic`** 随便聊聊，其他频道容不下的都行
- **`#armbian-commits`** 每当 [GitHub 上的仓库](https://github.com/armbian/)发生新的交互（提交等）就会在这里公告。受管理频道

## 👮 服务

除了 IRC 自带的服务（如 Nickserv 或 Chanserv），Armbian 还搭了一些自己的服务（只在 Libera 上）。  

**`ArmbianGithub`**

- 用途是填充 #armbian-commits 频道

**`DC-IRC`**

- 用途是在 IRC 与 Discord 之间中继消息。适用于所有以 `#armbian-` 开头的频道以及 `#armbian`。

## ❔ FAQ

- 为什么频道里那么多人却没人说话？  
  - 社区 IRC 频道很常见的现象：大家只是*挂着*（idle）。很多人还用所谓的 [IRC bouncer](https://en.wikipedia.org/wiki/BNC_(software))（IRC 代理）保持与频道的连接，像答录机一样。

- 我说了 'Hi' 但没人回答。在那里怎么得到支持？
  - 很可能你说话的时候没人在。要记住所有用户分布在全球，活在许多不同的时区里。  
  常见的习惯是直接陈述你的问题或 issue，然后耐心等回答。视复杂度不同，可能要等上几个小时，因为大多数 Armbian 贡献者只对特定的板子家族有深入知识。
- 聊天记录也是公开的吗？
  - 是。所有对话都会被记录。这些日志对公众开放。你可以在这里找到：[http://irc.armbian.com](http://irc.armbian.com)
- 为什么有些人有奇怪的主机名，像 `@armbian/staff/lanefu` 或 `@user/username`？
  - 这些*主机名*是所谓的项目归属 cloak（化名罩）。它们用来显示一个用户与某个特定项目的归属关系以及他在其中的角色。
- 我也能要一个吗？
  - 能。Armbian 归属 cloak 可以向 *Werner* 申请，走[论坛](https://forum.armbian.com/profile/9032-werner/)或 IRC 都行。如果你是论坛的知名成员、GitHub 贡献者，或给项目捐过款，一般都会给。前提是你事先已经向 Nickserv 验证过自己。  
- 我怎样才能保护我的昵称，让别人不能冒充我？  
  - 用 Libera 的 Nickserv 服务注册你的昵称。见 [https://libera.chat/guides/registration](https://libera.chat/guides/registration)  
    虽然这不是强制的，你还是应该注册并向服务验证身份，因为其他频道（作为反垃圾措施）可能根本不允许未注册的用户聊天或加入。
- 为什么一些用户在频道里有 voice（+v）？
  - 正如[论坛](https://forum.armbian.com/topic/12803-armbian-irc-chat/?tab=comments#comment-96828)里说的，"项目的所有贡献者，无论是论坛管理员、GitHub 贡献者还是知名且长期活跃的用户"都可以申请获得 voice。

- 我 AFK（离开键盘）时要不要在昵称后面加 **away**？比如 **Werner|away**
  - 不要。请按设计使用 `/away [原因]` 命令。解释请看 [ZNC Wiki](https://wiki.znc.in/Awaynick)。

## 👉 底线

如果你对 IRC 频道与服务有问题或意见、在这份文档里发现了错误，或觉得自己能改进它，通过[论坛](https://forum.armbian.com/profile/9032-werner/)、IRC 或 Discord 联系 *Werner*。