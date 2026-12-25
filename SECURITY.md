# Security Policy · 安全政策

本政策适用于 **DimensionalRadio** 组织下的全部官方仓库（主程序、扩展插件仓、在线壁纸仓、外观主题仓与 `libmpv` 构建仓）。

## Supported Versions · 受支持的版本

当前仅对各仓库的最新正式版本提供安全更新与漏洞修复：

| 组件 | 受支持版本 |
| :--- | :--- |
| [DimensionalRadio](https://github.com/DimensionalRadio/DimensionalRadio/releases/latest)（主程序） | ✅ 最新正式版（Latest Release） |
| [DimensionalRadio-Plugins](https://github.com/DimensionalRadio/DimensionalRadio-Plugins)（官方插件） | ✅ 清单当前最新版 |
| [Dimensional-Radio-wallpaper](https://github.com/DimensionalRadio/Dimensional-Radio-wallpaper) / [DimensionalRadio-Themes](https://github.com/DimensionalRadio/DimensionalRadio-Themes) | ✅ `main` 分支当前版本 |
| 历史旧版本 | ❌ 不再维护 |

## Reporting a Vulnerability · 报告安全漏洞

如果你在主程序、更新器、插件加载/验签机制、壁纸 SDK 或官方插件中发现安全漏洞，**请勿在公开 Issue 或讨论区直接披露细节**。

请通过 GitHub Private Vulnerability Reporting 私密提交：

- `https://github.com/DimensionalRadio/DimensionalRadio/security/advisories/new`

提交时建议附上：
- 受影响的仓库、版本号与 Windows 版本
- 漏洞类型与影响范围（如任意代码执行、路径穿越、验签绕过、凭据泄露等）
- 清晰的复现步骤或最小 PoC
- 修复建议（如有）

### 响应周期
- **初步响应**：通常在收到报告后 **72 小时内** 确认受理。
- **修复与披露**：确认漏洞后会尽快发布修复版本，并与报告者协商公开致谢。

## Security Model & Scope · 安全边界说明

- **全链路 ECDSA P-256 签名验真**：更新清单 `SHA256SUMS.txt`、强制更新策略 `update-policy.json`、插件索引 `plugins.json` 与安全策略 `plugin-policy.json`、主题索引 `themes.json` 均采用 ECDSA P-256（SHA-256，IEEE P1363）签名验真，签名缺失或校验失败一律拒绝采信。
- **插件来源校验**：默认模式下，插件加载器仅加载官方清单登记且 SHA-256 校验通过的扩展程序集。
- **本地运行与隐私**：程序无自有后端账号体系；第三方登录凭据（如 B 站 Cookie）仅保存在本机。
- **不在漏洞范围内的情形**：
  - 用户主动开启「开发者模式（跳过插件来源校验）」后加载未验证或恶意 DLL；
  - 从非官方渠道获取并运行被篡改的安装包、插件、壁纸或主题包；
  - 仅存在于历史旧版本且无法在最新版复现的问题。
