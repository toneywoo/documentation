---
seo_title: "Armbian 成员存储：通过 SFTP 分享镜像"
description: "面向 Armbian GitHub 组织成员的公共文件存储：通过 SFTP 上传测试镜像、软件包与定制构建，并用一个简单的下载链接分享。"
---

> 译自 [docs/contribute/storage.md](../../docs/contribute/storage.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 成员存储

GitHub 上 [Armbian 组织](https://github.com/armbian)的成员可以在
[storage.armbian.com](https://storage.armbian.com/) 获得公共存储空间。它是为轻松分享
而生的——测试镜像、软件包、定制构建——不用借助来路不明的云盘或下载服务。只需要 SFTP。

## 要求

- 你是 GitHub 上 [Armbian 组织](https://github.com/armbian)的成员。还不是成员？见
  [角色及其解锁的权限](index.md#角色及其解锁的权限)。
- 你有一个[添加到 GitHub 账号的 SSH 密钥](https://github.com/settings/keys)。
  不接受 DSA 密钥。
- 你有一个会说
  [SFTP](https://en.wikipedia.org/wiki/SSH_File_Transfer_Protocol) 的工具，比如
  `sftp`、`scp` 或图形客户端。

## 如何连接

| 设置 | 值 |
| :------ | :---- |
| 主机 | `storage.armbian.com` |
| 端口 | `23` |
| 协议 | SFTP |
| 用户 | 你的 GitHub 用户名（**区分大小写**） |

认证使用你 GitHub 账号里的 SSH 密钥，所以请用对应的私钥连接：

```bash
sftp -i <path-to-private-key> -P 23 <GitHubUser>@storage.armbian.com
```

!!! warning "用 23 端口，不要用 22"
    反复连接 22 端口失败很可能会触发 fail2ban，把你锁在外面。

一次真实的会话长这样：

```console
$ sftp -i keys/evilolaf_github.key -P 23 EvilOlaf@storage.armbian.com
Enter passphrase for key 'keys/evilolaf_github.key':
Connected to storage.armbian.com.
sftp> cd EvilOlaf/
sftp> dir
10M   asdf
sftp>
```

为了避免每次都敲那一堆选项，往 `~/.ssh/config` 里加一个主机条目：

```text
Host armbian-storage
    HostName storage.armbian.com
    Port 23
    User <GitHubUser>
    IdentityFile <path-to-private-key>
```

之后 `sftp armbian-storage` 就够了。

## 分享文件

上传的内容会进入以你的 GitHub 用户名命名的目录。里面的所有东西都可以在下面地址公开浏览与下载：

```text
https://storage.armbian.com/<GitHubUser>/
```

例如，上面那个会话的文件就从
<https://storage.armbian.com/EvilOlaf/> 提供。把那个链接、或者某个单个文件的链接发出去，就完事了。

!!! warning "你上传的一切都是公开的"
    没有私有空间。不要上传秘密、密钥、凭据，或任何你不愿公开张贴的东西。

## 值得知道的事

- 所有用户的总配额目前为 5T。
- 在你获得组织成员身份之后，账号创建最多可能需要 24 小时。
- 如果你的组织成员身份被撤销，你的账号会被自动锁定。