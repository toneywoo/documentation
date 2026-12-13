---
seo_title: "Armbian 构建输出与诊断开关"
description: "Armbian 构建的诊断：SHARE_LOG 上传完整构建日志、SHOW_LOG 实时流式输出命令、SHOW_DEBUG 详细消息。"
---

> 译自 [docs/build-framework/switches/diagnostics.md](../../../docs/build-framework/switches/diagnostics.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../../INDEX.md)

# 诊断

一次构建的日志与诊断输出。

#### DEBUG

`string` · 默认：`no`

总括性的详细度开关。`DEBUG=yes` 强制开启 `SHOW_LOG`（实时流式输出每条
命令）与 `SHOW_DEBUG`（调试级消息与额外状态转储）两者——是诊断构建时
获得最大可见度的最快途径。各开启什么见那两个开关的条目。

```sh
./compile.sh build BOARD=... BRANCH=... DEBUG=yes
```

#### SHARE_LOG

`string`

- `yes`
- `no`（默认）

构建结束时，框架把整次运行汇编成单个 ANSI 日志文件；设 `SHARE_LOG=yes`
后它把该文件上传到 Armbian 的 paste 服务器——依次尝试 `paste.armbian.com`
及其镜像直到有一个成功——并打印得到的分享 URL（在 GitHub Actions 下也作为
`logs_url` 输出暴露）。默认为 `no`，因为上传是网络动作，且日志内嵌本地
路径与环境细节；关闭时构建改为打印现成的 `curl` 命令，让你自己上传。
报告构建问题时打开它，维护者就能通过链接打开完整日志。

```sh
./compile.sh SHARE_LOG=yes
```

#### SHOW_LOG

`string` · 默认：连接到终端时为 `yes`

在构建运行时把每条命令的输出流式打到终端，与高层进度消息加前缀交错显示，
而不是悄悄捕获到 `output/logs` 下按小节分好的文件里。只要 stdout 是终端
就默认为 `yes`（在 CI 下及 `DEBUG=yes` 时也强制开启），假定交互式用户
想看着构建；关闭时你只能得到简洁的小节标记，捕获的输出只在命令失败时才
浮现。想要更干净的控制台就设 `no`——完整日志无论如何都会写盘——或者当
输出被重定向到文件或管道时设 `yes` 强制实时流式输出。

#### SHOW_DEBUG

`string` · 默认：`no`

把构建的详细度提升到调试级：放行大量 `debug` 严重度的 `display_alert`
消息，在整条管线中触发额外的状态与变量转储，取消 chroot 内 `apt` 的静默
（去掉其 `-qq` 标志，让软件包 `Conf`/`Inst` 行出现），并提升 Python
配置聚合助手的日志级别。默认为 `no`，让日志保持可读、聚焦于高层流程；
`DEBUG=yes` 时自动开启。当你在诊断构建框架本身、需要看清每一步究竟在做
什么时启用它。

#### RAW_LOG

`string` · 默认：`no`

设 `RAW_LOG=yes` 后，框架还会保留未压缩的原始日志，并把它们打包成
`output/logs` 下的 `*.raw.tar`，与常规的 ANSI / ASCII / Markdown 日志
并存。当你需要未加工的输出来做更深入分析时很有用。