# Axion · 艾序工作台

面向软件开发与工程文档的 Windows x64 桌面工作台。

**[下载最新正式版](https://github.com/GitXueP/Axion-Releases/releases/latest)**

在发布页的 Assets 中选择以 `_windows_x64_setup.exe` 结尾的安装程序。首次安装请运行向导。升级前请保存工作并等待任务结束。

## V0.4.3 · 在回答里看图、试参数，随时切回工程

[查看本版说明与下载文件](https://github.com/GitXueP/Axion-Releases/releases/tag/v0.4.3) · [上一版 V0.4.2](https://github.com/GitXueP/Axion-Releases/releases/tag/v0.4.2)

- **12 月 28 日**　交互图支持多组输入检查，长回答回看更稳。新的启动页可展开查看各阶段进度。
- **12 月 24 日**　在对话里点选架构图、筛选清单、调节参数。输入框下方可查看本轮 API 费用估算。
- **12 月 21 日**　新建 Chat 使用独立目录，原有对话和文件留在原处。可为单个模型服务商选择直连。

### 从 V0.4.2 升级

在「设置 → 更新 → Axion 应用」中检查并下载。保存编辑，等待任务结束后再退出安装。打开旧会话仍沿用原工作目录，如需独立目录请新建 Chat。更早版本可从公开发布页手动安装。

### 校验安装包

下载同一版本的安装程序及同名 `.sha256` 文件，可用 PowerShell 运行 `Get-FileHash -Algorithm SHA256 .\Axion_V0.4.3_windows_x64_setup.exe` 比对摘要。应用内更新会另行验证 `axion-update.json` 的签名。应用更新签名与 Windows 发布者签名用途不同。

## 常见问题

**需要 GitHub 账号吗？**

下载安装包和 V0.4.2 起的应用更新均无需登录，也无需安装 Git 或 GitHub CLI。联网模型服务仍需按所选服务商配置。

**如何更新？**

打开「设置 → 更新 → Axion 应用」。首次从更早的版本升级，可以直接下载并运行最新安装包。无法访问 GitHub 时，请检查网络或代理设置。

**如何卸载？**

在 Windows「设置 → 应用 → 已安装的应用」中找到 Axion，选择卸载。要保留会话和设置，请不要勾选删除应用数据。

此处仅分发正式版本和更新校验文件。GitHub 自动生成的 Source code 压缩包只包含本页说明。
