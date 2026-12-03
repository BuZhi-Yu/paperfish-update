# 纸鱼隐私说明

纸鱼是一个本地优先的小应用。

## 不收集数据

纸鱼没有账号系统、分析 SDK、广告 SDK 或崩溃上报服务。好感度、心情和互动次数只保存在你手机的本地 `SharedPreferences` 中，卸载 App 会删除。

## 联网范围

只有当你主动点击「检查更新」时，纸鱼会访问：

```text
https://api.github.com/repos/BuZhi-Yu/paperfish-update/releases/latest
```

请求只包含 GitHub API 所需的常规 HTTP 头（包括 `User-Agent`），不包含设备标识、账号信息或互动数据。GitHub 会按照它自己的隐私政策处理请求。

## 权限用途

| 权限 | 用途 |
| --- | --- |
| 显示在其他应用上层 | 显示桌宠悬浮窗，不读取其他应用内容 |
| 前台服务 | 让桌宠在其他应用打开时保持显示 |
| 通知 | 显示桌宠状态和「收回」入口 |
| 网络 | 仅用于检查更新 |

## 第三方

纸鱼没有集成第三方 SDK。GitHub Releases 页面和 GitHub API 受 GitHub 自身的服务条款与隐私政策约束。
