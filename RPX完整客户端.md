# RPX 完整客户端

**中文** | [English](RPX.md)

`RPXFull.exe` 是 Unia RPX 的单文件客户端。它和 osu!lazer 一起运行，不会给游戏添加额外的客户端条目。

当前目标：**osu!lazer 2026.1117.0**，Windows 10/11 x64。

## 开始之前

- 完全关闭 osu!。
- 关闭另一个 Unia 客户端。
- 你需要自己的 `UNIA1.…` 授权码。授权码按机器绑定，不包含在 exe 里。

## 首次启动

1. 运行 `RPXFull.exe`。
2. 如果 `osu!.exe` 不在标准位置，选择一次。启动器会优先查找正常的自动更新安装：
   `%LOCALAPPDATA%\osulazer\current\osu!.exe`。
3. 在激活窗口输入授权码。窗口会显示本机的 machine id；需要发给卖家时点 **Copy machine id**。
4. 关闭 osu!，再次运行 `RPXFull.exe`。

![RPX 激活窗口](images/rpx-activation.png)

完整流程见[激活教程](教程)。

选择的路径保存在：

```text
%LOCALAPPDATA%\RPX Full\current\game.txt
```

也可以手动指定：

```powershell
RPXFull.exe --game "C:\path\to\osu!.exe"
```

每次都要通过 `RPXFull.exe` 启动游戏。普通的 osu! 快捷方式启动的是没有 Unia 的游戏。

## 激活与授权

激活流程与 RPX 安装器相同，都是离线校验。授权码保存在 RPX Full 客户端旁边，授权信息和到期时间显示在 **Settings → Unia**。

授权到期后，客户端会在下次启动时停用；正在进行的图允许打完。可以在激活窗口续费。

不要把授权码分享给别人。授权码是个人使用的，可能是机器绑定的。

## 更新

- **osu!lazer 更新：** 再次运行 `RPXFull.exe`。
- **RPX 更新：** 用新的 `RPXFull.exe` 替换旧文件。设置和授权会保留。
- **旧版本：** 不支持。请使用正常的 2026.1117 安装。

## SmartScreen

构建没有受信任的证书，所以 Windows 首次启动时可能警告。选择 **更多信息 → 仍要运行**。受信任的证书可以消除该提示。

## 排查

- **“osu! is already running”** —— 关闭游戏，包括后台/托盘进程。
- **激活反复出现** —— 确认没有其它 Unia 客户端在运行，并检查授权码是否有效。
- **游戏路径不对** —— 使用 `--game`，或删除 `game.txt` 让启动器重新询问。
- **客户端无法启动** —— 再运行一次；如果仍然失败，重新安装当前构建，并把 RPX Full 文件夹里的日志发给卖家。

## 卸载

1. 关闭 osu! 和 RPX Full。
2. 运行 RPX Full 文件夹里的 `RPXUninstaller.exe`。
3. 卸载器会列出在这台电脑上检测到的旧 Unia/RPX 文件。
4. 选择：
   - **仅删除程序文件** —— 删除 `RPXFull.exe`、解压出的运行文件，以及检测到的旧 Unia/RPX
     程序文件。设置和授权会保留。
   - **完全卸载** —— 同时删除 RPX Full 的设置、授权、日志，以及检测到的旧客户端设置和授权。
     此操作无法撤销。
5. 如果没有卸载器，删除 `RPXFull.exe` 和 `%LOCALAPPDATA%\RPX Full`。

卸载器不会修改 osu! 本身。

## 下一步

→ [激活教程](教程.md) · [疑难解答](疑难解答.md) · [常见问题](常见问题.md)
