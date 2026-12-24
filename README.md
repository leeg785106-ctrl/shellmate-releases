# Shellmate for Android

在手机上通过 SSH 接入自己的 Linux 主机，继续 Claude Code、Codex 和 agy 对话，查看执行进度、审批命令、收发文件，也可以让多个 AI 在群里协作。

**[下载最新版本](https://github.com/leeg785106-ctrl/shellmate-releases/releases/latest)** · [所有发布记录](https://github.com/leeg785106-ctrl/shellmate-releases/releases) · [备用下载页](https://astratrade.ai/shellmate/)

## 安装和升级

1. 使用 Android 8.0 或更高版本，在最新版本页面的 Assets 中选择以 `.apk` 结尾的文件。首次安装时，按系统提示允许当前浏览器或文件管理器安装应用。
2. 添加可通过 SSH 访问的主机，核对主机指纹后连接。请先在主机上安装并登录需要的命令行工具。要接入现有 tmux 会话，主机还需安装 tmux。
3. 已安装用户可从「设置 → 检查新版本」升级，也可以直接用新版 APK 覆盖安装。请保留旧版应用和数据。

## 验证下载

每个版本都提供 `SHA256SUMS.txt`。可在下载目录中运行 `sha256sum -c SHA256SUMS.txt` 比对安装包。

本仓库仅用于发布 Android 安装包及说明。GitHub 自动生成的 Source code 压缩包只包含本页文档。应用源码未公开。
