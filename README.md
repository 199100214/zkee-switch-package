# Zkee Switch Moon

Windows 桌面端测试版，用于配置 Codex、Claude 和 WorkBuddy 国内版。此版本连接 [Moon 测试站](https://moon.zkee.ai/)。

## 下载 0.3.2

WorkBuddy 国内版的 GPT 和 Codex 系列模型现在使用 `/v1/responses`，DeepSeek、Qwen 等模型继续使用 `/v1/chat/completions`。同一分组中的模型会分别使用相应协议。

| 文件 | 用途 |
| --- | --- |
| [Windows x64 安装程序（EXE）](https://github.com/199100214/zkee-switch-package/releases/download/v0.3.2/Zkee-Switch-Moon-0.3.2-win-x64.exe) | 下载后直接运行 |
| [Windows x64 压缩包（ZIP）](https://github.com/199100214/zkee-switch-package/releases/download/v0.3.2/Zkee-Switch-Moon-0.3.2-win-x64.zip) | 解压后运行其中的 EXE |
| [SHA-256 校验文件](https://github.com/199100214/zkee-switch-package/releases/download/v0.3.2/SHA256SUMS.txt) | 核对 EXE 或 ZIP 的文件完整性 |

任选一种格式即可。GitHub 自动生成的 Source code 压缩包仅包含本仓库的说明文件。此版本尚未发布 macOS 安装包。

## 安装或升级

1. 退出正在运行的 Zkee Switch Moon。下载上表中的 EXE 或 ZIP。
2. 运行安装程序。升级时选择原来的安装目录。
3. 打开 Zkee Switch Moon，登录测试站并按提示完成设备授权。配置前请先退出目标应用。
4. 使用 WorkBuddy 的用户请在应用卡片点击「一键配置」或在应用详情中点击「重新配置」，再重启 WorkBuddy 并选择 Zkee 模型。仅安装新版不会改写原有模型配置。

这是未签名的测试版本。请核对下载来源和文件校验值。配置会改变目标应用当前使用的模型和服务地址，原配置会备份到本机。真实模型请求会使用测试账号的额度。如需退出测试，请先恢复接入前的配置，再撤销设备授权。

[查看所有版本](https://github.com/199100214/zkee-switch-package/releases)
