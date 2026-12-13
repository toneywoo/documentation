---
seo_title: "Armbian 构建扩展框架与钩子"
description: "Armbian 构建框架扩展：用 Bash 钩子与扩展方法扩展构建，而不给核心增加负担，另含术语与示例。"
---

> 译自 [docs/build-framework/extensions/index.md](../../../docs/build-framework/extensions/index.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../../INDEX.md)

# 扩展

> "I'm gonna create a `prepare_bootloader` hook [in core] so we can refactor `u-boot` [into an extension]"

扩展框架让板卡/家族开发者、扩展作者与用户能够扩展 Armbian 构建系统，
而不把特定功能塞进核心。

这是一个用 Bash 编写的简单框架，**基于函数命名约定工作**。它为核心与
扩展提供追踪与调试、错误控制、行内文档以及非常简单的依赖解析。

### 术语
- "核心（core）"指 `lib/` 目录下的一切，加上 `compile.sh` 及其他一些文件。
  它是构建系统的脊柱。
- "扩展（extension）"是一个只包含函数的独立 Bash 源文件。扩展住在
  `extensions/` 或 `userpatches/extensions/` 目录中，但将来也可能住在
  单独的仓库里。
- "扩展方法（extension method）"（又称"钩子（hook）"）由核心通过
  `call_extension_method()` 用来调用扩展。它会发现所有已启用的扩展方法
  实现、排序并逐一调用。
    - Armbian 核心已在若干战略位置设置了这类方法。
    - 随着点位不断被确认，还会陆续增加。
- "扩展方法实现（extension method implementation）"是当它的扩展方法被
  调用时会被调用的函数。它可以在扩展中定义，也可以在板卡配置、家族配置、
  用户配置等中定义。

#### 示例

##### 核心调用扩展

Armbian 核心构建系统有一个名为 `run_after_build` 的扩展方法，也称
"`run_after_build` 钩子"。可以在 `lib/functions/main/start-end.sh` 中
找到它。

```bash
# in lib/functions/main/start-end.sh
call_extension_method "run_after_build" [...]
```


##### 扩展方法实现

考虑以下函数：

```bash
function run_after_build__say_congratulations() { 
  echo "Congrats, the build is finished!"
}
```

这样一个函数就是扩展方法 `run_after_build` 的一个名为
`say_congratulations` 的"扩展方法实现"。

##### 扩展文件

包含上述函数的文件 `userpatches/extensions/be-festive.sh` 就是一个名为
`be-festive` 的"扩展"。

##### 使用它

构建系统的用户可以在自己的配置文件里添加对
`enable_extension "be-festive"` 的调用来启用该扩展，或者向构建传递
`ENABLE_EXTENSIONS=be-festive` 参数。


### 命名约定与排序

扩展方法实现只是一个遵循 `run_after_build__say_congratulations` 模式的
Bash 函数，其中

- `run_after_build` 是扩展方法的名称。
- `__` 是标记/分隔符——非常重要——是两个下划线，不是一个，也不是三个。
- `say_congratulations` 是扩展方法实现的名称，应当唯一。

系统会基于所有以 `run_after_build__` 开头的钩子函数，"神奇地"组合出单个
`run_after_build()` 函数。

钩子函数将按其数值排序；不以数字开头的钩子函数会自动获得 `500_` 前缀。

因此例子 `run_after_build__do_this` 与 `run_after_build__500_do_this` 是
等价的，它们会

- 早于 `run_after_build__900_do_smth_else` 运行
- 晚于 `run_after_build__300_do_even_another_thing` 运行



### 什么是_扩展_？

一个扩展是**只包含**以下内容的 Bash 源文件：

- 函数定义：
    - 扩展方法实现定义（带 `__` 分隔符）
    - 其他内部函数（如有需要，用于结构与清晰）
- 文件顶部的对 `enable_extension "another-extension"` 的调用。
    - 这是一个非常简单的依赖系统，一个扩展可以启用另一个。

具体而言，**扩展文件不应包含函数之外的任何代码**——它们在被 source 时
应当什么也不做。

扩展可以是官方的 Armbian 片段、住在 `/extensions`，也可以是用户特定的、
住在 `/userpatches/extensions`。

扩展可以用以下任一文件/目录结构实现：

- `/extensions/our-ext.sh`——官方的单文件扩展。
- `/userpatches/extensions/my-ext.sh`——用户特定的单文件扩展。
- `/extensions/our-dir-ext/our-dir-ext.sh`——官方的基于目录的扩展。
- `/userpatches/extensions/my-dir-ext/my-dir-ext.sh`——用户特定的
  基于目录的扩展。

官方扩展可以被板子、家族 include 等使用，而用户特定的扩展只能被
userpatches 代码使用，或通过 `ENABLE_EXTENSIONS=my-ext,my-dir-ext` 构建
参数使用。

#### 单文件与基于目录之别

它们相同，除了：

- 基于目录的扩展会收到一个 `${EXTENSION_DIR}` 环境变量。
- 如果存在与该扩展配套的其他文件/资产，这很有用。例子包括模板文件、
  某些配置文件，或与扩展直接相关的其他静态资产。
- 使用基于目录的扩展与 `${EXTENSION_DIR}` 便于移动用户扩展以及为用户
  扩展提 PR。

### FAQ

#### 能给我一些 Armbian 自带的扩展例子吗？

- [image-output-qcow2](https://github.com/armbian/build/blob/main/extensions/image-output-qcow2.sh)：
  创建 qcow2 格式的镜像，适合在虚拟机中试跑。
- [uboot-btrfs](https://github.com/armbian/build/blob/main/extensions/uboot-btrfs.sh)：
  为 u-boot 添加 btrfs 支持
- [watchdog](https://github.com/armbian/build/blob/main/extensions/watchdog.sh)：
  添加 watchdog 告警支持

#### 我可以实现哪些钩子点位？

参考列表是[扩展钩子](hooks.md)。要获取你所构建的确切树（包括
userpatches）的列表，运行
[`./compile.sh show-extensions`](../commands/advanced.md#show-extensions)；
加上 `SHOW_EXTENSIONS=docs` 可得到每个钩子的文档，而不只是它的名字。

#### 如何退出某个特定的钩子函数？

任何使用扩展框架的函数[一般形如 `hook_name__individual_function`]都
可以在板卡或家族配置中通过以下方式跳过

```bash
extension_hook_opt_out "hook_name__individual_function"
```

这样做由板卡/家族维护者自担风险，官方不支持。考虑把函数拆分成若干块，
这样只跳过板卡/家族无法容忍的那部分。
你也可以先退出（opt out），然后把原本无法容忍的函数拷贝到你自己的配置里
并按需修改。仍然强烈建议拆分那个无法容忍的函数。