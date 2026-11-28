# fq for TerraMaster TOS

在终端运行 fq 解析二进制格式，并用 jq 风格的表达式查询字段。上游开发者为 Mattias Wadman，TOS 包由 Lu Yifei 维护。

## 安装与使用

适用于 TOS 7。下载适合设备架构的 Deb 和 SHA256SUMS，核对摘要后在应用中心手动安装。 [TOS 发布](https://github.com/LuYifei-TOS-CLI/tos-fq/releases)

```sh
fq -d png '.chunks[0] | {width, height}' ./image.png
```

示例在本地读取 PNG 并输出尺寸。将路径替换为要检查的文件。

## 来源

TOS 包使用已校验的官方 Linux 可执行文件，并随包分发上游许可证。 [上游 Release](https://github.com/wader/fq/releases/tag/v0.18.0) · [对应版本源码](https://github.com/wader/fq/tree/v0.18.0)
