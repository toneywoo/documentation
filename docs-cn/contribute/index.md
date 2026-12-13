---
seo_title: "Armbian 贡献：fork 与 PR（合并请求）"
description: "在 GitHub 上为 Armbian 做贡献：fork 构建框架、configng 或文档仓库，提交 issue 与 PR（合并请求），参与这个 ARM Linux 项目。"
---

> 译自 [docs/contribute/index.md](../../docs/contribute/index.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 参与进来

## 贡献方式

- **修正或改进代码与文档**——见下文[提交更改](#提交更改)。
- [**为 armbian-config 添加软件**](armbian-config.md)——编写一个安装模块及其菜单条目。
- [**向构建框架添加新板子或板子家族**](../build-framework/adding-a-board.md)。
- [**成为板子维护者**](board-maintainer.md)——保持一块板子得到支持，测试发布候选版本并帮助它的用户。[板卡支持规则](board-support-rules.md)定义了每个支持等级要求什么。
- [**运营一个镜像源**](run-a-mirror.md)——为下载网络托管镜像与软件包。

## 提交更改

1. [Fork](https://docs.github.com/en/free-pro-team@latest/github/getting-started-with-github/fork-a-repo) 这个项目。
1. 向仓库提交一个或多个注释清晰、干净的 commit。
1. 在 GitHub 的 Web 界面发起一个 [PR（合并请求）](https://docs.github.com/en/free-pro-team@latest/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request)。

如果是新特性请求，不要一上来就写代码。记得先[开一个 issue](https://docs.github.com/en/issues/tracking-your-work-with-issues/about-issues) 讨论这个新特性。你也可以[往别人的 PR 里添加代码](https://tighten.co/blog/adding-commits-to-a-pull-request/)。另外可以看看 [git 技巧合集](https://github.com/git-tips/tips)，会让你的日子好过一些。

如果遇到困难，可以看看关于贡献的 [WEB](https://www.exchangecore.com/blog/contributing-concrete5-github) 或 [CLI](https://www.digitalocean.com/community/tutorials/how-to-create-a-pull-request-on-github) 分步指南。

## 源代码

- Armbian 构建框架：<https://github.com/armbian/build>
- Armbian 配置工具：<https://github.com/armbian/configng>
- Armbian 文档：<https://github.com/armbian/documentation>

[GitHub](../community/github.md) 页面列出了其他项目仓库。

## 角色及其解锁的权限

贡献只需要一个 GitHub 账号。部分项目资源与角色绑定：

| 角色 | 解锁什么 |
| :--- | :-------------- |
| [组织成员](#组织成员) | [成员存储](storage.md)——用于分享镜像与软件包的公共 SFTP 空间 |
| [板子维护者](#板子维护者) | [数据中心访问权限](datacenter.md)——远程访问硬件实验室里的真实板子 |
| [发布版本管理员](#发布版本管理员) | 运行[发布工作流](automation.md)，为发布准备镜像 |

### 组织成员

每位贡献者都会被自动邀请成为 GitHub 上
[Armbian 组织](https://github.com/armbian)的成员。做出一点贡献——
比如一个被合并的 PR——然后接受随之而来的邀请即可。

### 板子维护者

板子维护者是
[board-maintainers](https://github.com/orgs/armbian/teams/board-maintainers)
GitHub 团队的成员。如何申请、有什么要求、对你有什么期待，见[成为板子维护者](board-maintainer.md)。

### 发布版本管理员

这个角色拥有额外的权限，可以准备用于发布的镜像。

发布版本管理员：
<https://github.com/orgs/armbian/teams/release-manager>