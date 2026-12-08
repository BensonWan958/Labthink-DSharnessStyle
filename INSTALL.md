# Labthink-DSharnessStyle 安装指引 / Install Guide

主题需要 DeepSeek Harness `>= 0.2.2-rc.3`。同一时刻只启用一个主题；安装后重启宿主。
The theme requires DeepSeek Harness `>= 0.2.2-rc.3`. Enable one theme at a time and restart the host after installation.

如果已经安装旧版主题，请先在插件管理中卸载它。
If an earlier version of the theme is installed, remove it from the plugin manager first.

## GitHub 发布分支 / GitHub release branch

```bash
dsh plugin --profile web add BensonWan958/Labthink-DSharnessStyle#dist
```

## npm 包 / npm package

```bash
dsh plugin --profile web add labthink-dsharnessstyle
```

## 本地源码 / Local checkout

```bash
cd D:\AiTools\dsh-claude-style-master
npm install
npm run build
dsh plugin --profile web add .
```

## 重启 / Restart

```bash
dsh --profile web
```

桌面端安装时把 `--profile web` 换成 `--profile desktop`，并在安装前完全退出桌面应用。
For the desktop app, replace `--profile web` with `--profile desktop` and exit the desktop application before installing.

字体默认使用微软雅黑，代码区保留原有等宽字体。
Microsoft YaHei is the default interface font; the code font stays unchanged.
