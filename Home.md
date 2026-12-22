# Orexin 使用手册

让 Mac 在工作时保持唤醒，在任务结束后安心休息。

[下载 Preview](https://github.com/Orxooo/Orexin/releases/tag/v0.1.0-preview) · [中文 README](https://github.com/Orxooo/Orexin/blob/main/docs/i18n/README.zh-Hans.md) · [English](https://github.com/Orxooo/Orexin/blob/main/README.md) · [问答区](https://github.com/Orxooo/Orexin/discussions/categories/q-a)

## 从这里开始

1. **安装。** 下载 Apple Silicon 安装包，解压并移入「应用程序」。当前支持 macOS 15+。预览包使用 Apple Development 签名，尚未完成 Developer ID 公证；请按发布页说明核验文件并处理系统提示。
2. **选预设。** 桌面工作防止闲置休眠，合盖后允许休眠；后台工作在完成相关授权后允许合盖继续运行。
3. **选结束条件。** 手动结束、持续时长、指定时间、应用／进程退出或所选下载完成。
4. **选择屏幕行为。** 亮度 0%、正常亮度、按系统时间熄屏，或一次性立即熄屏。两个工作预设分别记住你的选择。

## 常见问题

### 为什么每次开始工作都可能要求授权？

「工作时保持未锁定」会临时改变唤醒密码策略，因此需要你亲自在原生窗口授权本次工作。Orexin 不保存密码，也不会自动解锁已锁定的 Mac。工作结束、退出或辅助服务恢复时恢复即时密码保护。密码不要发到 Issue、讨论区或聊天中。

### 亮度 0% 就是真正熄屏吗？

不是。最低亮度保留显示器会话；立即熄屏会真正请求关闭显示器，可能影响依赖显示器的截图和界面自动化。

### 切到正常休眠后为什么没有立刻睡着？

Orexin 会释放自己的保活效果，并恢复正常策略。其他应用的防休眠请求、系统闲置时间和设备状态仍可能影响休眠时机。

### Wi-Fi 或 VPN 条件为什么显示未知？

Wi-Fi 名称依赖 macOS 定位权限。Cisco VPN 条件只使用系统公开的连接状态；没有足够信息时显示未知，避免误触发工作模式。

### 更新会丢失设置吗？

同一 Orexin 应用身份下替换安装包会保留现有偏好和本地数据。升级前先结束工作并退出。旧 WakeMac 数据不会自动迁移或删除。

## 继续了解

- [完整功能、适用条件和限制](https://github.com/Orxooo/Orexin/blob/main/docs/FEATURES.md)
- [构建与贡献指南](https://github.com/Orxooo/Orexin/blob/main/.github/CONTRIBUTING.md)
- [安全说明](https://github.com/Orxooo/Orexin/blob/main/SECURITY.md)
- [问题报告](https://github.com/Orxooo/Orexin/issues/new/choose)
- [想法交流](https://github.com/Orxooo/Orexin/discussions/categories/ideas)
- [私密漏洞报告](https://github.com/Orxooo/Orexin/security/advisories/new)

GPL-3.0-only · © 2026 Orxooo
