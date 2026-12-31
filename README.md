# PocketNT 0.5.3

在 Android 手机上**免 Root、免虚拟机**运行 Windows 程序的兼容层。

- 官方仓库：https://github.com/everettjf/PocketNT
- 官网：https://pocketnt.com
- 本仓库文件：`PocketNT-0.5.3.apk`（约 7.8 MB，来自官方 Release）
- 许可证：GPL-3.0

## 运行要求

- ARM64 架构手机（近几年主流安卓机基本都是）
- Android 12 或更高版本
- 约 13 GB 空闲存储
- 需要 Windows 11 授权
- 首次启动会从微软服务器下载约 6.4 GB 的 Windows 11 ARM 文件

## 安装步骤

1. 下载本仓库的 `PocketNT-0.5.3.apk`，在手机上点击安装（允许「未知来源」安装）。
2. 打开应用，选择 Windows 语言（English / 简体中文），接受微软条款。
3. 点击 Download and install，等待下载并校验约 6.4 GB 的系统文件。
4. 安装完成后即可在桌面启动 Windows 程序；每个程序也可以单独变成安卓窗口。

## 说明

- ARM64 程序直接在手机 CPU 上运行；x64 / x86 程序通过 Windows 11 ARM 自带的 Prism 转换层运行。
- 图形通过 Vulkan 实现 Direct3D 11 支持。
- 这不是完整的 Windows，而是用户态 NT 内核 + Windows 系统 DLL 的兼容层。
- 目前仍属早期版本，兼容性和性能因机型而异；Windows 商店应用与部分系统设置不可用。
- 小米 11 Lite（ARM64 / Android 13）理论满足条件，流畅度取决于内存与 GPU 驱动。
