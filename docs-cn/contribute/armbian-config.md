---
seo_title: "为 armbian-config 添加软件：安装模块"
description: "为 armbian-config 添加新软件条目：手动测试安装、clone configng、设计 JSON 菜单，并编写安装与卸载模块。"
---

> 译自 [docs/contribute/armbian-config.md](../../docs/contribute/armbian-config.md)｜基线 commit `b37ba3dd`（2026-12-30 随上游 main 重译）｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 为 Armbian config 添加软件条目

## 摆弄一番

### 手动安装

先试着手动安装这个应用。如果它在 Debian 或 Ubuntu 上能装好，就继续。这个例子里我们用 `test`。

### Clone 仓库

~~~bash
git clone https://github.com/armbian/configng
~~~

### 设计菜单

预想一下菜单里需要哪些命令。安装一个应用通常需要两个：`install` 和 `uninstall`。Armbian-config 把菜单存在 JSON 文件里，所以你需要选一个合适的文件。
这个我们放在 `Software -> Management` 下面。

``` yaml title="File location: tools/json/config.software.json"
{
    "id": "MAN005",
    "description": "Webmin web-based management tool",
    "short": "Webmin",
    "module": "module_webmin",
    "command": [
        "see_menu module_webmin"
    ],
    "status": "Stable",
    "author": "@Tearran",
    "condition": ""
}
```

| 字段名 | 功能 | 备注 |
| :---------------------- | :-------------- | :----------- |
| `id` |  `唯一标识符` | 选一个更大的编号。如果选了已存在的，应用会运行失败 |
| `description` |  `菜单描述` | 会显示在菜单里 |
| `short` |  `文档菜单描述` | 渲染文档时会覆盖 description |
| `module` |  `把 json 条目与模块关联` | 用于文档生成——从 `module_options` 读取信息 |
| `prompt` |  `确认文本` | 某些功能在执行前需要确认 |
| `command` |  `执行的功能` | 选中并同意后应该运行什么（可选） |
| `status` |  `Stable\|Disabled` | 控制该功能是否在菜单中向用户显示 |
| `author` |  `GitHub 用户名` | 此功能的开发者或维护者 |
| `condition` |  `控制显示` | 在什么条件下显示这个菜单项 |


!!! note

    注意 JSON 结构。PR 时的 JSON 校验器会在空格或逗号放错位置时报错。

### 模块代码

把模块函数按文件命名规范各放进一个文件，放到以下文件夹之一：

``` bash title="Folder location: tools/modules"
docs
functions
network
runtime
software
system
```

``` bash title="File location: tools/template/module_software_template.sh"

declare -A module_options
module_options+=(
	["module_template,author"]="@armbian"
	["module_template,feature"]="module_template"
	["module_template,example"]="install remove help"
	["module_template,desc"]="Example module unattended interface."
	["module_template,status"]="review"
)

function module_template() {
	local title="test"
	local condition=$(which "$title" 2>/dev/null)

	# Convert the example string to an array
	local commands
	IFS=' ' read -r -a commands <<< "${module_options["module_template,example"]}"

	case "$1" in
		"${commands[0]}")
		echo "Installing $title..."
		# Installation logic here
		;;
		"${commands[1]}")
		echo "Removing $title..."
		# Removal logic here
		;;
		"${commands[2]}")
			echo -e "\nUsage: ${module_options["module_template,feature"]} <command>"
			echo -e "Commands:  ${module_options["module_template,example"]}"
			echo "Available commands:"
			echo -e "\tinstall\t- Install $title."
			echo -e "\tremove\t- Remove $title."
			echo
		;;
		*)
		${module_options["module_template,feature"]} ${commands[2]}
		;;
	esac
	}

# uncomment to test the module
#module_template "$1"

```

!!! note

    注意[代码风格结构](https://github.com/armbian/configng/blob/main/.editorconfig)。如果你用现代 IDE，这些会自动完成。 

### 手动测试

每当你改动 JSON 或模块结构，务必把 JSON 片段合并进主 JSON 文件。运行以下命令：

~~~ python
tools/config-assemble.sh -p
~~~

运行这个工具需要 Python。

~~~ bash
sudo bin/armbian-config --cmd
~~~

### 单元测试

这部分可选，但对安装功能而言强烈推荐。我们的 CI 基础设施会在 PR 时、常规代码改动时（推送到 main 分支）以及每天测试这个特性。它会在最新的 Debian 与 Ubuntu 镜像上测试。
单元测试设计很简单：

配置文件名就是功能 id（唯一标识符）`CON004.conf`

``` bash title="File location: tests/CON004.conf"
ENABLED=true
RELEASE="bookworm:jammy:noble"
CONDITION="test=\$(docker container ls -a |  grep portainer )"
```
务必添加一个有意义的测试条件。测试成功时它必须返回 0，失败时返回 1。

| 变量 | 功能 | 说明 |
| :---------------------- | :-------------- | :-------------- |
| ENABLED | false / true | 测试是否启用 |
| PREINSTALL | 要运行的命令 | 特定的测试依赖 |
| CONDITION | 主要测试验证 | 测试成功必须返回 0 |
| RELEASE  | bookworm:jammy:noble" | 在特定版本上运行，留空则在所有版本上运行 |

### Pull request

当你的方案在本地跑通、单元测试也准备好了，就可以提交 PR 了。修代码、修单元测试，直到 PR 的所有检查全绿。

示例：

- <https://github.com/armbian/configng/pull/210>
- <https://github.com/armbian/configng/pull/230>
- <https://github.com/armbian/configng/pull/240>

## 文档

你的 PR 合并后文档会自动生成。但自动生成的文档可能不够满意，你可以添加封面图、header 与 footer。可以使用 markdown 元素并结合 https://squidfunk.github.io/mkdocs-material/ 的增强功能。

### 封面图

代码跑通之后，找一张封面图。可以是 .png 或 .webp。把图片放到 `tools/include/images/CON004.webp`

### Header

``` text title="Header: tools/include/markdown/CON004-header.md"
Portainer simplifies your Docker container management via Portainer web interface. It enables faster deploy of the applications and it gives real time visibility.
```

### Footer

``` text title="Footer: tools/include/markdown/CON004-footer.md"

=== "Access to the web interface"

    The web interface is accessible via port **9002**:

    - URL = `http://<your.IP>:9002`
```