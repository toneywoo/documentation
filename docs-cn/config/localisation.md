---
seo_title: "Armbian 时区、区域设置与键盘"
description: "用 armbian-config 工具在 Armbian 单板计算机上设置时区、系统区域设置、语言、键盘布局与主机名。"
comments: true
---

> 译自 [docs/config/localisation.md](../../docs/config/localisation.md)｜基线 commit `065b01c5`｜2026-12-13 译｜[索引与约定](../INDEX.md)

# 区域设置

## 更改全局时区


<!--- section image START from tools/include/images/GTZ001.png --->
![更改全局时区](../../docs/images/GTZ001.png)
<!--- section image STOP from tools/include/images/GTZ001.png --->


~~~ bash title="Change Global timezone"
armbian-config --cmd GTZ001
~~~


## 更改区域设置，重新配置语言与字符集


~~~ bash title="Change Locales reconfigure the language and character set"
armbian-config --cmd LOC001
~~~


## 更改键盘布局


~~~ bash title="Change Keyboard layout"
armbian-config --cmd KEY001
~~~


## 更改系统主机名


~~~ bash title="Change System Hostname"
armbian-config --cmd HOS001
~~~