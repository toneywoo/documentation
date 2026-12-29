---
seo_title: "Armbian ccache-remote 扩展：更快的构建"
description: "Armbian ccache-remote 扩展：用 Redis 或 HTTP WebDAV 在多台构建宿主机之间共享远程 ccache，加速重复的内核与 U-Boot 编译。"
---

> 译自 [docs/build-framework/extensions/ccache-remote.md](../../../docs/build-framework/extensions/ccache-remote.md)｜基线 commit `b37ba3dd`（2026-12-30 随上游 main 重译）｜2026-12-13 译｜[索引与约定](../../INDEX.md)

# 扩展：ccache-remote

[ccache](https://ccache.dev/) 通过缓存编译对象显著加速重复的内核与
U-Boot 构建。默认每台构建宿主机各有自己的本地缓存。这个扩展增加了一个
**共享的远程缓存**，使多台构建设备（或一台 CI 服务器与一台开发者工作站）
都能受益于他人已经编译好的对象。

典型场景：

- 家庭实验室里有几台用作构建宿主机的 SBC——首次构建填充缓存，其他机器
  上的后续构建命中它。
- 一台 CI 服务器与开发者笔记本共享一个缓存服务器，使 CI 跑过之后开发者
  很少需要从头编译。
- 单台机器上本地缓存丢了（磁盘被清），但远程缓存还是热的。

扩展支持两种后端：

- **Redis**——延迟更低，推荐用于快速的本地网络。缓存完全住在服务器的
  内存里，因此容量受可用内存限制。
- **HTTP/WebDAV**（nginx）——稍慢，但把缓存存在磁盘上。容量可以比
  RAM 支撑的 Redis 实例大几个数量级，当缓存大小比速度更重要时它是更好
  的选择。

### 自动发现与显式配置

最简单的部署使用 **Avahi（DNS-SD）**。一旦缓存服务器设置好并发布其服务，
且所有构建宿主机都装了 Avahi，启用扩展就够了——无需配置 URL。

如果 Avahi 不可用或不打算用，就必须通过 `CCACHE_REMOTE_STORAGE` 显式提供
服务器 URL；对远程服务器则通过 `CCACHE_REMOTE_DOMAIN`（DNS SRV）。见
下文[参数](#参数)。

扩展会自动启用
[`ccache`](../switches/performance.md#ccache) 扩展，设置
`PRIVATE_CCACHE=yes`，并处理包括 Docker 透传在内的所有 ccache 配置。

## 快速开始

如果本地网络上已有缓存服务器在运行，并通过 DNS-SD（Avahi）广播自己，
则无需任何配置：

```bash
./compile.sh BOARD=<board> BRANCH=<branch> ENABLE_EXTENSIONS="ccache-remote"
```

使用显式的 Redis 服务器：

```bash
./compile.sh BOARD=<board> BRANCH=<branch> \
  ENABLE_EXTENSIONS="ccache-remote" \
  CCACHE_REMOTE_STORAGE="redis://192.168.1.65:6379"
```

使用显式的 HTTP/WebDAV 服务器：

```bash
./compile.sh BOARD=<board> BRANCH=<branch> \
  ENABLE_EXTENSIONS="ccache-remote" \
  CCACHE_REMOTE_STORAGE="http://192.168.1.65:8088/ccache/"
```

要从用户配置文件永久启用：

```bash
enable_extension "ccache-remote"
# optionally:
# CCACHE_REMOTE_STORAGE="redis://192.168.1.65:6379"
```

## 要求

- **ccache**：4.4 或更新版本（用于远程存储支持）。
- **Redis 后端**：构建宿主机可访问的 Redis 服务器。
- **HTTP 后端**：带 WebDAV 模块的 nginx（`nginx-extras`）。
- **自动发现**：构建宿主机上的 `avahi-browse`（软件包 `avahi-utils`）。

## 参数

| 变量 | 默认 | 说明 |
|---|---|---|
| **`CCACHE_REMOTE_STORAGE`** | *（空）* | 远程存储 URL。未设置时尝试自动发现。 |
| **`CCACHE_REMOTE_DOMAIN`** | *（空）* | 用于 DNS SRV 发现的域（例如 `example.com`）。 |
| **`CCACHE_REMOTE_ONLY`** | `no` | 设为 `yes` 可禁用本地缓存、只用远程存储（节省本地磁盘空间）。 |
| **`CCACHE_REDIS_CONNECT_TIMEOUT`** | `500` | Redis 连接超时，单位毫秒。 |
| **`CCACHE_READONLY`** | *（空）* | 设为任何值即以只读方式使用缓存（不写入新条目）。 |
| **`CCACHE_RECACHE`** | *（空）* | 重新编译一切并更新缓存（绕过现有条目）。 |
| **`CCACHE_RESHARE`** | *（空）* | 把现有本地缓存条目推送到远程存储。 |
| **`CCACHE_MAXSIZE`** | *（空）* | 本地缓存最大大小（例如 `10G`）。 |
| **`CCACHE_NAMESPACE`** | *（空）* | 项目或分支之间缓存隔离的命名空间。 |
| **`CCACHE_DISABLE`** | *（空）* | 设为任何值即完全禁用 ccache。 |

受支持变量的完整列表见扩展源码中的 `CCACHE_PASSTHROUGH_VARS` 数组，或
[ccache 配置参考](https://ccache.dev/manual/latest.html#config_remote_storage)。

### CCACHE_REMOTE_STORAGE URL 格式

```text
Redis:  redis://[[USER:]PASSWORD@]HOST[:PORT][|attribute=value...]
HTTP:   http://HOST[:PORT]/PATH/[|attribute=value...]
```

常用属性：

| 属性 | 默认 | 说明 |
|---|---|---|
| `connect-timeout` | `100` 毫秒 | 连接超时。慢网络上可增大。 |
| `operation-timeout` | `10000` 毫秒 | 单操作超时。 |

示例：

```text
redis://192.168.1.65:6379|connect-timeout=500
redis://default:secretpass@192.168.1.65:6379|connect-timeout=500
http://192.168.1.65:8088/ccache/
```

!!! warning
    Redis 密码不得包含 `/`、`+`、`=` 或空格——这些会破坏 URL 解析。
    用以下命令生成安全密码：
    ```bash
    openssl rand -hex 24
    ```

## 服务器发现

当 `CCACHE_REMOTE_STORAGE` 未设置时，扩展按以下顺序尝试自动发现缓存
服务器：

1. **DNS-SD**（mDNS / Avahi）：在本地网络上浏览 `_ccache._tcp`。
   需要构建宿主机上有 `avahi-browse`，且缓存服务器发布了 DNS-SD 服务。
   两者都能找到时优先选 Redis 而非 HTTP。

2. **DNS SRV**：设置了 `CCACHE_REMOTE_DOMAIN` 时查询
   `_ccache._tcp.DOMAIN`。对远程或云端托管的构建服务器有用。

3. **传统 mDNS**：解析主机名 `ccache.local`（回退到 6379 端口上的 Redis）。
   为向后兼容而保留。

如果这些都不成功，扩展会静默地回退为仅使用本地缓存。

## 缓存共享要求

要让缓存在多台构建宿主机之间共享，**Armbian 源码树在所有机器上必须位于
同一路径**（例如 `/home/build/armbian`）。ccache 把工作目录纳入缓存键，
因此不同路径会产生不同的键，缓存无法共享。

Docker 构建不受影响——它们始终使用一致的内部路径。

## 服务器设置

### Redis（推荐）

1. 安装：

    ```bash
    apt install redis-server avahi-daemon avahi-utils
    ```

2. 配置 Redis——从扩展目录拷贝 `misc/redis/redis-ccache.conf`，并把它
   引入 `/etc/redis/redis.conf`：

    ```bash
    echo "include /etc/redis/redis-ccache.conf" >> /etc/redis/redis.conf
    systemctl restart redis-server
    ```

3. 设置密码（任何非隔离网络都推荐）：

    ```bash
    openssl rand -hex 24   # use output as password
    # set requirepass <password> in redis-ccache.conf
    ```

4. 发布 DNS-SD 服务，让客户端自动发现它：

    ```bash
    # Static (always advertise):
    cp misc/avahi/ccache-redis.service /etc/avahi/services/

    # Or tied to redis-server lifecycle:
    cp misc/systemd/ccache-avahi-redis.service /etc/systemd/system/
    systemctl enable --now ccache-avahi-redis
    ```

### HTTP/WebDAV（nginx）

1. 安装：

    ```bash
    apt install nginx-extras avahi-daemon avahi-utils
    ```

2. 启用 WebDAV 站点：

    ```bash
    cp misc/nginx/ccache-webdav.conf /etc/nginx/sites-available/ccache-webdav
    ln -s /etc/nginx/sites-available/ccache-webdav /etc/nginx/sites-enabled/
    mkdir -p /var/cache/ccache-webdav/ccache
    chown -R www-data:www-data /var/cache/ccache-webdav
    systemctl reload nginx
    ```

3. 验证：

    ```bash
    curl -X PUT -d "test" http://localhost:8088/ccache/test.txt
    curl http://localhost:8088/ccache/test.txt
    ```

    !!! warning
        所提供的 nginx 配置没有身份验证。只在受信任的私有网络上使用。

4. 发布 DNS-SD 服务：

    ```bash
    cp misc/avahi/ccache-webdav.service /etc/avahi/services/
    ```

### DNS SRV 记录（远程服务器）

对于无法通过 mDNS 到达缓存服务器的构建宿主机，设置 `CCACHE_REMOTE_DOMAIN`
并创建 DNS 记录：

Redis 后端：
```text
_ccache._tcp.example.com.  SRV  0 0 6379 ccache.example.com.
_ccache._tcp.example.com.  TXT  "type=redis"
```

HTTP/WebDAV 后端：
```text
_ccache._tcp.example.com.  SRV  0 0 8088 ccache.example.com.
_ccache._tcp.example.com.  TXT  "type=http" "path=/ccache/"
```

### mDNS 客户端要求

要让 `.local` 主机名解析在构建宿主机上工作：

```bash
# Option A: systemd-resolved
apt install libnss-resolve

# Option B: standalone
apt install libnss-mdns
```

## 参考

- [ccache 远程存储文档](https://ccache.dev/manual/latest.html#config_remote_storage)
- [ccache Redis 指南](https://ccache.dev/howto/redis-storage.html)
- [ccache HTTP 指南](https://ccache.dev/howto/http-storage.html)