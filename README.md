# Zkee Switch Moon

Windows 桌面端测试版，用于配置 Codex、Claude 和 WorkBuddy 国内版。此版本连接 [Moon 测试站](https://moon.zkee.ai/)。

## 下载 0.3.1

此版本修复了 WorkBuddy 初始化为空列表时无法一键配置的问题。升级后请退出 WorkBuddy，直接点击「一键配置」，无需手动删除或编辑 models.json。

| 文件 | 用途 |
| --- | --- |
| [Windows x64 安装程序（EXE）](https://github.com/199100214/zkee-switch-package/releases/download/v0.3.1/Zkee-Switch-Moon-0.3.1-win-x64.exe) | 下载后直接运行 |
| [Windows x64 压缩包（ZIP）](https://github.com/199100214/zkee-switch-package/releases/download/v0.3.1/Zkee-Switch-Moon-0.3.1-win-x64.zip) | 解压后运行其中的 EXE |
| [SHA-256 校验文件](https://github.com/199100214/zkee-switch-package/releases/download/v0.3.1/SHA256SUMS.txt) | 核对 EXE 或 ZIP 的文件完整性 |

任选一种格式即可。GitHub 自动生成的 Source code 压缩包仅包含本仓库的说明文件。此版本尚未发布 macOS 安装包。

## 安装或升级

1. 退出正在运行的 Zkee Switch Moon。下载上表中的 EXE 或 ZIP。
2. 运行安装程序。升级时选择原来的安装目录。
3. 打开 Zkee Switch Moon，登录测试站并按提示完成设备授权。配置前请先退出目标应用。

这是未签名的测试版本。请核对下载来源和文件校验值。配置会改变目标应用当前使用的模型和服务地址，原配置会备份到本机。真实模型请求会使用测试账号的额度。如需退出测试，请先恢复接入前的配置，再撤销设备授权。

[查看所有版本](https://github.com/199100214/zkee-switch-package/releases)
