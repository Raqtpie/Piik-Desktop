# Piik Desktop

[English](README.md) · 简体中文

> [!IMPORTANT]
> **Piik Desktop 已归档，请[下载官方 Piik App](https://github.com/TNTcraftHIM/Piik/releases)。**
>
> 这款社区客户端已停止维护，今后不再提供功能更新或安全修复。

Piik Desktop 曾通过 Electron 将 Piik 房间和原生屏幕共享整合到 Windows 和 macOS 的独立窗口中。如今，官方 Windows 版已支持独立启动页、窗口与屏幕预览以及系统托盘。官方 macOS 版在默认浏览器中打开界面，由 App 提供原生采集。

## 切换到官方 Piik App

1. 如果只是加入房间，可以直接用浏览器打开最新的邀请链接。需要托管频道或使用原生采集时，请选择与频道主版本一致的 App。
2. 下载适合自己系统的 `piik-app` 压缩包，完整解压后，Windows 用户打开 `piik-app.exe`，macOS 用户打开 `Piik App.app`。
3. 加入已有频道时，在启动页打开频道地址或邀请链接。若只想在局域网内开房，请在启动前选择「修改设置 → 局域网访问」。

[官方入门指南](https://github.com/TNTcraftHIM/Piik/blob/main/docs/guide/getting-started.zh-CN.md) · [Piik 官方项目](https://github.com/TNTcraftHIM/Piik)

**如果你托管着 2.x 频道**，请注意 Piik Desktop 0.2.0 内置 Piik 2.1.0，无法加入 3.x 频道。请先备份原程序、配置和数据，再用新配置和空数据目录单独部署 3.x。确认房间运行正常后，再发送新邀请。详见[官方 3.0 升级说明](https://github.com/TNTcraftHIM/Piik/releases/tag/v3.0.0)。

## 历史版本

本仓库保留源码、标签和[社区版发布文件](https://github.com/Raqtpie/Piik-Desktop/releases)，供查阅和复现旧版本使用。历史安装包未经签名，已停止维护。

- [Piik Desktop v0.2.0](https://github.com/Raqtpie/Piik-Desktop/releases/tag/v0.2.0) · Piik 2.1.0 · [原版构建与使用说明](https://github.com/Raqtpie/Piik-Desktop/blob/v0.2.0/README.zh-CN.md)
- [Piik Desktop v0.1.0](https://github.com/Raqtpie/Piik-Desktop/releases/tag/v0.1.0) · Piik 1.9.2

## 许可证与致谢

桌面端采用 [MIT 许可证](LICENSE)，版权声明为 Copyright (c) 2026 Piik community contributors。Piik 与内置原生助手源码使用上游作者的 MIT 许可证，见 [上游声明](LICENSE-UPSTREAM.md) 和 [Piik 许可证](licenses/piik-license.txt)。感谢 [TNTcraftHIM/Piik](https://github.com/TNTcraftHIM/Piik) 与贡献者。
