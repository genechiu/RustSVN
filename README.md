# RustSVN 0.3.0 · Windows x64

[下载本版](https://github.com/genechiu/RustSVN/releases/tag/v0.3.0) · [查看所有版本](https://github.com/genechiu/RustSVN/releases)

## 首次运行

1. 下载 `RustSVN-0.3.0-windows-x64.zip` 和 `SHA256SUMS.txt`。在 PowerShell 中运行 `Get-FileHash .\RustSVN-0.3.0-windows-x64.zip -Algorithm SHA256`，核对结果与清单一致。请完整解压到一个新目录，保留子目录、许可文件和内部清单。
2. 准备 [TortoiseSVN](https://tortoisesvn.net/downloads.html) **1.15.0 x64** 的标准安装。首次使用时，进入解压后的 `RustSVN` 目录，在管理员终端运行 `.\rustsvn-cli.exe install-runtime`。这一步从本机的 `Program Files\TortoiseSVN\bin` 校验并导入指定的 12 个 DLL，保存到 `Program Files\RustSVN\svn115\runtime`。已装好相同运行库的电脑可跳过。安装不改 PATH，不改 TortoiseSVN，也不复制命令行工具。组件缺失、版本不同或校验失败时请保留原文件并核对安装。
3. 在普通终端运行 `.\rustsvn-cli.exe engine`。正常结果包含 `"libraryOnly": true` 和 `"version": "1.15.0"`。若曾设置过用于对照的 `RUSTSVN_BIN`，请先检查该设置。不要把密码写入命令行或仓库地址。
4. 双击 `RustSVN.exe`。管理窗口使用 Microsoft Edge WebView2 Runtime，提交、更新和检出窗口使用 Win32。本地历史、远程覆盖、远程合并和操作记录使用随包提供的 GPUI 客户端 `rustsvn-next.exe`。

## 常用操作

- 新用户可先在空目录检出，已有工作副本可按 Ctrl+O 打开。检出时可选稀疏范围以及按需获取原始副本。
- 右键菜单可在「设置 → 资源管理器右键菜单」预览并启用。普通目录可检出，工作副本可提交和更新。应用菜单设置后重新右键查看。解压不会自动安装扩展。
- 本地提交只记录到本机。在指定工作副本启用本地历史后，可比较检查点和预览恢复范围。
- 远程覆盖请先核对来源、目标、修订和路径。远程合并需要独立的目标工作副本。先看预演结果，再决定是否提交。提交结果不确定时先查「操作记录」与仓库日志，避免重复发送。

## 检查更新

从主窗口左下角点击版本号，或在「操作记录」右上角打开版本信息。选择「检查更新」后可查看新版摘要。只有点击「前往发布页」才会打开浏览器。客户端不会自行下载和安装。

升级前等待正在进行的操作结束。把新包解压到单独目录，保留设置、本地历史和工作副本。打开新程序核对版本。使用解压版菜单时请从新目录重新应用菜单设置。另行安装的 Windows 11 本机测试菜单需要单独更新，公开 ZIP 不含未签名的 MSIX。

## 随附文件

`SHA256SUMS.txt` 用于核对解压后的文件。第三方组件说明见 `THIRD_PARTY.txt`。Scintilla 5.7.0 的版权和许可见 `License.txt`，请与 DLL 一起保留。
