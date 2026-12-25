# 参与贡献 · Contributing to DimensionalRadio

欢迎参与 **次元电台（DimensionalRadio）** 开源生态建设！无论是反馈问题、改进文档、提交代码，还是投稿插件、动态壁纸与外观样式包，请先根据下方分流表前往对应仓库。

## 1. 仓库职责与贡献分流

| 仓库 | 适合提交的内容 |
| :--- | :--- |
| [DimensionalRadio](https://github.com/DimensionalRadio/DimensionalRadio) | 主程序源码、桌面演出、壁纸引擎、外设 RGB 灯光联动、安装器与主程序 Bug / 建议 |
| [DimensionalRadio-Plugins](https://github.com/DimensionalRadio/DimensionalRadio-Plugins) | 官方与社区扩展插件源码、`plugins.json` 清单登记、插件 SDK 文档 |
| [Dimensional-Radio-wallpaper](https://github.com/DimensionalRadio/Dimensional-Radio-wallpaper) | 在线视频 / 网页壁纸索引投稿、`window.dradio` 网页壁纸 SDK 文档 |
| [DimensionalRadio-Themes](https://github.com/DimensionalRadio/DimensionalRadio-Themes) | 外观样式包与配色主题投稿、`themes.json` 索引 |
| [DimensionalRadio-Mpv](https://github.com/DimensionalRadio/DimensionalRadio-Mpv) | 内置 LGPL-only `libmpv` 构建脚本与 CI 维护 |

> 安全漏洞请勿公开提 Issue，参阅 [SECURITY.md](SECURITY.md) 通过私密通道报告。

## 2. 技术栈约定

主程序基于 C# / .NET 与 Windows 原生桌面生态构建，没有更换核心技术栈或使用其他语言（如 Rust、Go 等）重写的计划。

- 仅建议「换语言重写」的 Issue / Discussion 以及未经事先讨论的重写类 PR 将被直接关闭。
- 性能优化建议请附上可复现场景、Profiling 数据和面向现有架构的具体改动思路。

## 3. 提交 PR 规范

1. **小步聚焦**：一个 PR 只解决一个明确问题或实现一个独立特性，避免混入无关格式化改动。
2. **通过构建与检查**：提交前确保目标项目编译通过且相关测试全部通过；主程序仓库默认要求 **0 警告 0 错误**。
3. **风格与文案**：
   - 代码注释与界面文案使用简洁自然的中文，界面文案只写客观功能与触发效果。
   - 不提交本地隐私数据、Cookie / Token 或未获授权的第三方版权素材。
4. **Commit 信息**：建议使用简洁的 Conventional Commits 前缀，例如：
   - `feat: ...`
   - `fix: ...`
   - `docs: ...`
   - `chore: ...`

## 4. 开源协议

向本组织仓库提交的代码贡献默认遵循对应仓库的开源协议（主程序仓库为 [Apache-2.0](https://github.com/DimensionalRadio/DimensionalRadio/blob/main/LICENSE)）。
