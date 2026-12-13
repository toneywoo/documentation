---
title: 出了问题怎么办
seo_title: "Armbian 首次启动故障排除"
description: "入门指南中某一步失败时该怎么办：用 armbian-debug 收集调试日志、故障排除与恢复指南在哪里，以及如何报告真正的 bug。"
---

> 译自 [docs/getting-started/troubleshooting.md](../../docs/getting-started/troubleshooting.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 出了问题怎么办

如果你在本节的任何步骤中遇到问题，请先看看我们的[_故障排除与恢复_](../user-guide/troubleshooting.md)指南。

## 收集调试信息

每当你寻求帮助——在[论坛](https://forum.armbian.com/)、bug 报告里或聊天中——别人都会向你要一份调试日志。Armbian 自带一个工具，一次收集维护者需要的一切：

```bash
sudo armbian-debug
```

它收集内核环形缓冲区（`dmesg`）、硬件监控日志、板子与用户空间身份信息、已安装的 Armbian/内核软件包、已加载模块、安装日志和当前系统状态，然后把结果上传到 `paste.armbian.com` 并打印一个 URL。**把那个 URL 发在**向你要它的地方。报告离开板子之前，其中的 IPv4 地址会被遮蔽。

- 以 `root` 运行（需要时它会自己用 `sudo` 重新调用自己）。
- 在终端上它会给你一个短倒计时——**按任意键改为把报告打印到屏幕而不是上传**（离线板子上很有用；自己复制到 pastebin）。如果上传失败，它也会打印报告。
- 非交互运行（例如通过管道）时，它总是打印而不上传，所以不会在你没看到的情况下发出任何内容。

!!! note "`armbian-debug: command not found`"
    早于 `armbian-debug` 的镜像用 `sudo armbianmonitor -u` 产生同样的日志。在较新的镜像上该命令仍然可用，并会移交给 `armbian-debug`。

<!--
      * community / search forum || how to get help
      * FAQ (maybe feature is not developed)
-->

## 如何报告 bug

如果你确定自己发现了 bug，请填写我们的 [bug 报告表单](https://armbian.com/bugs/)，并按其说明收集必要信息，以及根据问题类型在何处/如何提供。请理解，缺少这些基本诊断信息的报告可能会被忽略。

---

**上一篇：**[让 Armbian 保持最新](updating.md)

返回[入门指南](index.md)总览。