# Windows 10 Enterprise LTSC 2021 · 中文版构建

面向希望继续使用 Windows 10 LTSC 的用户，提供两个固定版本的 **Windows 10 Enterprise LTSC 2021 x64 简体中文**安装镜像。

本项目根据远景论坛中关于 Windows 10 长期使用版本的讨论与推荐，整理并自动化构建这两个特定版本。项目与远景论坛、微软均无隶属或官方合作关系。

> **重要提示**：这两个镜像是固定版本构建，不是当前最新安全更新镜像。Windows 10 Enterprise LTSC 2021 的服务终止日期为 **2027-01-12**。请在部署前了解产品生命周期，并自行评估后续安全更新与迁移安排。

---

## 下载

| 版本 | OS Build | 集成更新 | 固定补丁脚本 | 下载 |
|---|---:|---|---|---|
| LTSC 2021 | **19044.2728** | KB5023696 | `v5.2.6` | [GitHub Release](https://github.com/LucentDNS/Windows_ISO_Builder/releases/tag/LTSC2021-19044.2728) |
| LTSC 2021 | **19044.3208** | KB5028166 | `v2023.7b` | [GitHub Release](https://github.com/LucentDNS/Windows_ISO_Builder/releases/tag/LTSC2021-19044.3208) |

每个 Release 均提供三个 ZIP 分卷和一个 `SHA256SUMS.txt` 校验清单。请下载同一版本的**全部分卷**，不要混用不同版本的文件。

### 如何还原 ISO

1. 将同一 Release 的 `.iso.zip.001`、`.002`、`.003` 全部下载到同一个文件夹。
2. 使用最新版 [7-Zip](https://www.7-zip.org/) 打开 `.iso.zip.001`，解压得到 ISO 文件。
3. 按照该 Release 中的 `SHA256SUMS.txt` 校验下载的每个分卷，以及解压后 ISO 的 SHA-256。
4. 使用 Rufus 等工具将 ISO 写入 USB 安装介质，或在虚拟机中挂载安装。

PowerShell 校验示例：

```powershell
Get-FileHash .\Windows_10_Enterprise_LTSC_2021_x64_zh-CN_19044.2728.iso.zip.001 -Algorithm SHA256
```

将命令中的文件名替换为实际下载的文件，并与对应 Release 的 `SHA256SUMS.txt` 比对。

---

## 构建内容

| 项目 | 说明 |
|---|---|
| 系统版本 | Windows 10 Enterprise LTSC 2021，x64，zh-CN |
| 原始镜像 | 19044.1288，微软原始安装介质 |
| .NET Framework 3.5 | 集成 |
| .NET Framework 4.8.1 | 集成 |
| WinRE | 纳入更新处理 |
| LTSC 组件修复 | 启用补丁脚本提供的 LTSC fix |
| 组件清理 | 启用 Cleanup / ResetBase |
| 安装映像格式 | 保留 `install.wim`，不转换为 ESD |

本项目尽量保留上游补丁脚本的默认配置，仅将 `wim2esd` 设置为 `0`，以保留 `install.wim`。每次构建均固定补丁脚本 tag，不跟随上游浮动版本。

### 构建与验证

GitHub Actions 自动完成以下工作：

- 下载原始分卷镜像，并验证原始 ISO 的 SHA-256。
- 下载指定 tag 的补丁脚本，并检查目标更新清单。
- 集成更新并生成 ISO。
- 检查输出 `install.wim` 中**所有映像索引**的系统版本。
- 检查 `boot.wim` 是否可读取。
- 创建小于 2 GiB 的 ZIP 分卷，并使用 7-Zip 测试归档完整性。
- 生成分卷及还原后 ISO 的 SHA-256 清单。
- 保存构建附件并发布 GitHub Release。

构建工作流可在仓库 **Actions → Build Windows 10 LTSC 2021 ISO → Run workflow** 手动触发，也可以选择只构建其中一个版本。

---

## 来源与致谢

- 原始安装介质分卷：[`adavak/win_iso_zip`](https://github.com/adavak/win_iso_zip)
- 19044.2728 补丁脚本：[`adavak/Win_ISO_Patching_Scripts` · `v5.2.6`](https://github.com/adavak/Win_ISO_Patching_Scripts/tree/v5.2.6)
- 19044.3208 补丁脚本：[`adavak/Win_ISO_Patching_Scripts` · `v2023.7b`](https://github.com/adavak/Win_ISO_Patching_Scripts/tree/v2023.7b)

感谢原始镜像分卷与补丁脚本的维护者。本仓库主要负责固定版本配置、自动化构建、结果验证与发布，不将上游脚本或微软系统文件声明为本项目原创。

---

## 生命周期与使用须知

- **版本身份**：本项目构建的是 Windows 10 **Enterprise LTSC 2021**，不是 Windows 10 IoT Enterprise LTSC 2021。两者生命周期不同。
- **支持期限**：微软列出的 Windows 10 Enterprise LTSC 2021 服务终止日期为 **2027-01-12**。不要将 IoT Enterprise LTSC 2021 的支持期限套用于本版本。
- **更新状态**：19044.2728 与 19044.3208 对应固定历史更新，不包含此后发布的全部安全更新。安装后应根据设备用途和组织要求评估更新方案。
- **授权**：Windows 是微软的专有软件。本仓库不提供 Windows 产品密钥，也不授予 Windows 使用许可。请使用者自行确保拥有合法授权，并遵守微软适用的许可条款。
- **完整性**：下载后请务必核对 SHA-256。校验值不匹配时不要使用该文件。

本项目按现有构建配置提供镜像与自动化脚本，不对特定硬件上的兼容性、适用性或持续安全性作保证。

## 许可

本仓库未对微软 Windows 文件或上游补丁脚本重新授权。各上游项目及其文件仍受各自适用的许可和条款约束；如需复用，请先查看对应上游仓库说明。
