# Windows Baseline Checker

Windows 本机安全基线检查工具的可执行版本发布仓库。

> 本仓库仅用于发布已经构建的 Windows 可执行程序，不包含 C# 源代码、Visual Studio 解决方案、测试代码或构建工程。

## 功能

- Windows 本机安全基线扫描；
- 注册表、服务、防火墙、安全策略检查；
- Defender、BitLocker、Windows Update 状态检查；
- 本地账户、管理员组、事件日志和高级审核检查；
- 显示期望值、实际值、风险说明、整改建议和原始证据；
- 导出 JSON 和 HTML 报告；
- 解析 Microsoft SCT 基线 ZIP 中的 `.PolicyRules`；
- 对明确支持的注册表规则提供备份、加固、验证和回滚；
- 使用 DPAPI 和 HMAC 验证备份完整性；
- 识别域加入和 MDM 管理状态，避免修改可能受集中策略管理的配置。

当前版本包含 43 条内置检查规则。

## 下载

请从本仓库的 **Releases** 页面下载最新 ZIP，解压后运行：

```text
BaselineChecker.App.exe
```

不要删除压缩包中的 `rules` 目录，否则程序无法加载内置检查规则。

程序为 Windows x64 自包含版本，不需要单独安装 .NET Runtime。需要读取 HKLM 或使用受控加固功能时，建议以管理员身份运行。

## 安全说明

- 扫描操作保持只读；
- 加固项目默认不选择，执行前需要人工确认；
- 修改前会自动保存原值；
- 写入和回滚后会重新读取验证；
- 程序不会执行规则中的任意 PowerShell、BAT、EXE、REG 或脚本；
- 服务、防火墙、账户、BitLocker 和可能中断远程连接的配置暂不提供自动加固；
- 使用加固功能前，建议先在测试机或虚拟机验证业务兼容性。

## 当前版本

`v0.7.0-beta`

ZIP SHA-256：

```text
48841D35F03CC0F7B9C5F11929383421DC91110F682C836F7C40BCF975E64D7D
```

EXE SHA-256：

```text
1C4D8FC5EB83F45A2345829B5F3464A22E4495D8B93CDE93298BD67A3879346A
```

## 已知限制

- 当前属于 Beta 版本；
- 自动加固仅支持部分注册表规则；
- 策略来源识别不能替代域控制器或 Intune 的最终溯源；
- 软件未使用商业代码签名证书，Windows SmartScreen 可能显示未知发布者提示；
- 不建议未经测试直接在重要生产服务器上批量加固。

## 免责声明

本工具用于本机安全配置检查和授权环境中的防御性加固。使用者应自行评估配置变更对业务系统的影响，并准备独立恢复方案。

本项目不是 Microsoft 官方产品，也不包含或分发 Microsoft Security Compliance Toolkit 官方基线包。Microsoft、Windows、Defender、Intune 等名称和商标归其各自权利人所有。

## License

[MIT License](LICENSE)
