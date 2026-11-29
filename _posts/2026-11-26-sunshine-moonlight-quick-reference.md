---
title: Sunshine + Moonlight 速查
description: A quick reference for sunshine-moonlight remote desktop
lang: zh-CN
permalink: /blog/sunshine-moonlight-quick-reference
---

# Sunshine + Moonlight 速查

**连接方式**：MacBook Pro（Moonlight）→ Tailscale → Ubuntu（Sunshine）  
**实测配置**：`1080p / 60 FPS` · `Windowed` · 桌面鼠标模式  
**被控端**：Ubuntu 22.04.5 LTS `amd64` · X11 · RTX 4060 Laptop GPU  
**当前状态**：已验证连接到已登录的桌面。关屏、重启后未登录仍待测试。

## Ubuntu 安装 Sunshine

在 Ubuntu SSH 终端执行：

```
cd ~/Downloads
pkg='sunshine_2026.1123.40502-1+ubuntu22.04_amd64.deb'

curl -fL -o "$pkg" \
  "https://github.com/SunshineStream/Sunshine/releases/download/v2026.1123.40502/$pkg" &&
printf '%s  %s\n' \
  '2a35d1948d86c6fe7f9c0675efc81691a91088d9d48582e7f692f8c38904faa9' \
  "$pkg" | sha256sum -c - &&
sudo apt install "./$pkg"
```

[官方发布资产与 SHA-256](https://github.com/SunshineStream/Sunshine/releases/expanded_assets/v2026.1123.40502)

## 启动与查看日志

用登录 Ubuntu 桌面的用户执行。先查安装包里的服务名，再把 `unit` 设为查到的文件名。

```
dpkg -L sunshine | grep -E '/systemd/user/.*\.service$'
systemctl --user daemon-reload

unit='app-dev.lizardbyte.app.Sunshine.service'
systemctl --user enable --now "$unit"
systemctl --user --no-pager status "$unit"
journalctl --user -u "$unit" -n 60 --no-pager
```

## Mac 配对

1. 在 Mac 本地终端运行 `ssh -N -L 47990:127.0.0.1:47990 noe@100.x.x.x`，把 IP 换成 Ubuntu 上 `tailscale ip -4` 的输出。
2. 保持隧道打开，浏览器访问 `https://localhost:47990`，首次进入时创建管理账号。
3. Moonlight 手动添加 Ubuntu 的 Tailscale IP，点击主机获取 PIN。
4. 在 Sunshine 管理页提交 PIN，回到 Moonlight 打开 **Desktop**。

SSH 隧道用于访问管理页，串流通过 Tailscale IP 连接。串流时用 `tailscale status` 查看对端是否显示 `direct`。

## Moonlight 设置与快捷键

|设置|取值|
|---|---|
|分辨率 / 帧率|**1080p / 60 FPS**，实测提高分辨率后会卡|
|Display mode|**Windowed**，避免全屏触发 macOS 游戏模式|
|Optimize mouse for remote desktop instead of games|**开启**，改善桌面点击和拖动手感|

以下快捷键都以 `Control + Option + Shift` 开头。

|再按|功能|
|---|---|
|`X`|全屏 / 窗口切换|
|`M`|桌面鼠标 / 相对鼠标切换。点面板用桌面模式，旋转 3D 视口手感异常时可试相对模式|
|`C`|桌面鼠标模式下切换 Mac 本地光标。出现双光标时隐藏本地光标|
|`S`|显示串流性能统计|

[Moonlight 官方快捷键与配对指南](https://github.com/moonlight-stream/moonlight-docs/wiki/Setup-Guide)

## 常见故障

|现象|处理|
|---|---|
|Sunshine 下载 404|到对应版本的 **Assets** 核对文件名。旧的 `sunshine-ubuntu-22.04-amd64.deb` 链接本次已失效|
|APT 下载 `libpcre2-16-0` 返回 404|`sudo apt update` 后重新安装 `.deb`，本次已解决|
|APT 提示 `_apt` 无法读取 `Downloads` 里的包|查看后续是否有 `E:` 错误。本次安装成功时也出现了这条 `N:` 提示|
|`sunshine.service` 找不到|用 `dpkg -L sunshine` 查实际单元名，再执行 `systemctl --user daemon-reload`|
|SSH 能连，但 Moonlight 黑屏|用 `loginctl list-sessions` 找 `seat0` 的本地会话，再用 `loginctl show-session <ID> -p Type -p Active` 检查图形会话，同时查看 Sunshine 日志|