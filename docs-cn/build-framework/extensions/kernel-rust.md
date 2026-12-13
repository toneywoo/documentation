---
seo_title: "Armbian kernel-rust 扩展：构建 Rust 模块"
description: "Armbian kernel-rust 扩展：启用 CONFIG_RUST 并通过 rustup 安装钉住版本的工具链，使 Rust 内核模块能与 C 一起编译进 Armbian ARM 内核。"
---

> 译自 [docs/build-framework/extensions/kernel-rust.md](../../../docs/build-framework/extensions/kernel-rust.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../../INDEX.md)

# 扩展：kernel-rust

Linux 内核自 6.1 版本起不断获得 Rust 支持，越来越多的子系统与驱动用 Rust
编写，与传统 C 代码并存。在可预见的将来，对 Armbian 用户有实际用途的驱动
与子系统预计会要求 Rust 内核支持或从中受益。在内核构建中启用
`CONFIG_RUST` 即可解锁这一能力。

没有这个扩展时，Armbian 内核的构建不带 Rust 支持——工具链不会被安装，
menuconfig 中也不会出现 `CONFIG_RUST`。这个扩展通过 `rustup` 安装一个
钉住版本的 Rust 工具链，自动启用 `CONFIG_RUST`，并配置所有必需的构建
参数，使 Rust 内核模块能与 C 代码一起编译。工具链版本与构建的其他方面
可以通过传给构建系统的[参数](#参数)调整。

## 为什么用 rustup 而不是发行版软件包

发行版提供的 Rust 软件包目前无法完全满足在较新内核中启用 Rust 的所有要求。
把发行版的一些组件与外部来源的其他组件混搭既脆弱又不值得。因此这个扩展
独立于宿主发行版，通过 `rustup` 下载一套完整的、钉住版本的工具链。

当 Armbian 构建系统所用的基础发行版提供的软件包足以完全从发行版源码为
最新内核构建 Rust 环境时，Armbian 很可能会改用它们。

## 快速开始

```bash
./compile.sh BOARD=<board> BRANCH=<branch> ENABLE_EXTENSIONS="kernel-rust"
```

打开带 Rust 选项的 menuconfig：

```bash
./compile.sh kernel-config BOARD=<board> BRANCH=<branch> ENABLE_EXTENSIONS="kernel-rust"
```

要从用户配置文件永久启用：

```bash
enable_extension "kernel-rust"
```

## 要求

- **内核版本**：6.12 或更新。所需的最低 rustc 版本取决于内核发布版本；
  见 [Rust-for-Linux 版本策略](https://rust-for-linux.com/rust-version-policy)。
- **宿主机软件包**：`libclang-dev`——由扩展自动安装。
- **构建宿主机架构**：x86_64、aarch64 或 riscv64。
- 首次使用需要互联网访问（下载 rustup-init 与工具链组件）。

## 参数

| 变量 | 默认 | 说明 |
|---|---|---|
| **`RUST_VERSION`** | `1.85.0` | 通过 rustup 安装的 rustc 版本。 |
| **`BINDGEN_VERSION`** | `0.71.1` | 通过 cargo 安装的 `bindgen-cli` 版本。 |
| **`RUST_KERNEL_SAMPLES`** | `no` | 设为 `yes` 可把示例 Rust 内核模块（`rust_minimal`、`rust_print`、`rust_driver_faux`）构建为可加载模块。便于对工具链做冒烟测试。 |
| **`RUST_EXTRA_COMPONENTS`** | *（空数组）* | 额外安装的 rustup 组件（例如 `clippy`、`llvm-tools`）。 |
| **`RUST_EXTRA_CARGO_CRATES`** | *（空数组）* | 额外安装的 cargo crates。支持 `name` 或 `name@version` 语法。 |

## 工具链缓存

工具链只安装一次到 `${SRC}/cache/tools/rustup/`，并在多次构建之间复用。
缓存按以下内容的哈希做内容寻址：

- `RUST_VERSION`
- `BINDGEN_VERSION`
- 构建宿主机架构
- `RUST_EXTRA_COMPONENTS`
- `RUST_EXTRA_CARGO_CRATES`

更改其中任何一个值都会使缓存失效，并在下次构建时触发完整重装。
标记文件是缓存目录内的 `.marker-<hash>`。

## 可扩展性

其他扩展可以在工具链安装之前请求额外的工具链组件或 crates：

```bash
# In your extension file:
RUST_EXTRA_COMPONENTS+=("clippy" "llvm-tools")
RUST_EXTRA_CARGO_CRATES+=("mdbook" "cargo-deb@2.11.0")
```

## 内核构件版本化

扩展把 `RUST_VERSION|BINDGEN_VERSION` 的短哈希加入内核构件的版本字符串
（键 `_R`，例如 `rust1a2b`）。这确保即使内核源码未变，工具链版本变化
也会触发内核重建。

## 实现说明

### env -i 隔离

内核构建在 `env -i` 下运行，它会清空整个环境。扩展把 Rust 工具路径作为
make 参数直接传递（`RUSTC=`、`RUSTFMT=`、`BINDGEN=`），并通过 make 环境
数组设置 `RUST_LIB_SRC`。这里使用指向工具链 sysroot 的直接路径，而不是
rustup 代理二进制，因此 `RUSTUP_HOME` 无需出现在被清空的环境里。

### ccache 与 Rust

ccache 不支持 rustc（上游自 2019 年起 won't-fix）。内核构建系统没有
`RUSTC_WRAPPER` 机制，因此 Rust 编译不会被 ccache 缓存。启用此扩展时，
只有 C/汇编编译受益于 ccache。

## 参考

- [Linux 内核中的 Rust——快速开始](https://docs.kernel.org/rust/quick-start.html)
- [Rust for Linux——版本策略](https://rust-for-linux.com/rust-version-policy)
- [rustup 安装](https://rust-lang.github.io/rustup/installation/index.html)