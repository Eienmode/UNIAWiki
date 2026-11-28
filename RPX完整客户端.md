# RPX 完整客户端

**中文** | [English](RPX.md)

`RPXFull.exe` 是 Unia 的**单文件**客户端。它不安装 ruleset，不替换 osu! 程序集，也不会往游戏的
ruleset 列表里添加任何东西。游戏启动时，.NET 启动钩子会把 Unia 运行时加载到内存。

当前目标：**osu!lazer 2026.1117.0**，Windows 10/11 x64。

## 开始之前

- 完全关闭 osu!。
- 从数据目录的 `rulesets` 里删除所有 Unia ruleset：
  `osu.Game.Rulesets.Unia.dll` 和 `osu.Game.Rulesets.Osu.Compat.dll`。
- 你需要自己的 `UNIA1.…` 授权码。授权码按机器绑定，不包含在 exe 里。

同一时间只能使用一个客户端。如果 Unia ruleset 和完整客户端同时加载，激活窗口可能覆盖在已经打过补丁的游戏上。

## 首次启动

1. 运行 `RPXFull.exe`。
2. 如果 `osu!.exe` 不在标准位置，选择一次。启动器会优先查找正常的自动更新安装：
   `%LOCALAPPDATA%\osulazer\current\osu!.exe`。
3. 在激活窗口输入授权码。窗口会显示本机的 machine id。
4. 关闭 osu!，再次运行 `RPXFull.exe`。完整钩子会在下一次启动时生效。

选择的路径保存在：

```text
%LOCALAPPDATA%\RPX Full\current\game.txt
```

也可以手动指定：

```powershell
RPXFull.exe --game "C:\path\to\osu!.exe"
```

每次都要通过 `RPXFull.exe` 启动游戏。普通的 osu! 快捷方式启动的是没有 Unia 的原版游戏。

## 它会改动什么

启动器只会在所选游戏的 `osu!.runtimeconfig.json` 里启用一个属性：

```json
"System.StartupHookProvider.IsSupported": true
```

备份保存在 `osu!.runtimeconfig.json.rpx-backup`。这个属性本身不会在普通启动时加载 Unia；
钩子只会传给启动器所启动的那个游戏进程。

## 激活与授权

激活流程与 Commercial 客户端相同，都是离线 ECDSA 校验。授权码保存为：

```text
%LOCALAPPDATA%\RPX Full\current\unia.license
```

授权信息和到期时间显示在 **Settings → Unia**。授权到期后，客户端会在下次启动时停用；
正在进行的图允许打完。可以在激活窗口续费，或直接替换 `unia.license`。

不要把授权码分享给别人，也不要把它放进 exe。授权码是个人使用的，可能是机器绑定的。

## 更新

- **osu!lazer 更新：** 再次运行 `RPXFull.exe`。它会重新应用 runtimeconfig 属性，并为已安装的游戏加载运行时。
- **游戏内部结构变化：** 运行时是针对 2026.1117 编译的。后续 lazer 更新如果移动了被补丁的方法，
  就需要新的 RPX 构建。
- **旧的 2026.1005 副本：** 不支持。请使用正常的 2026.1117 安装。

## 保护与 SmartScreen

运行时由签名清单、调试器检查和 AES-GCM 加密载荷保护。钩子会在内存中校验运行时，并用
`Assembly.Load(byte[])` 加载；不会把运行时 DLL 写到磁盘。

AES 密钥以混淆形式嵌在钩子里，这不是秘密：本地客户端必须能自己解密。有决心的分析者仍然可以从
内存转储运行时。签名只能阻止替换载荷，它不是 DRM。

本地构建使用自签名的 **Unia RPX** 开发证书。它会签名并加时间戳，但不是受信任的 CA 身份。
其它电脑上的 SmartScreen 仍会警告，直到使用真正的 OV/EV 代码签名证书。

## 日志与排查

| 文件 | 内容 |
| --- | --- |
| `%LOCALAPPDATA%\RPX Full\current\rpx-launcher.log` | 解压、游戏路径、启动错误 |
| `%LOCALAPPDATA%\RPX Full\current\rpx-hook.log` | 解密、清单校验、运行时加载 |
| `<osu! 数据目录>\logs\*.runtime.log` | `[Unia]` 激活与钩子信息 |

常见处理：

- **“osu! is already running”** —— 关闭游戏，包括后台/托盘进程。
- **激活窗口反复出现** —— 授权码缺失或过期，或者同时安装了 Unia ruleset。
- **“An issue with ruleset …”** —— 使用完整客户端前先删除 ruleset。
- **“payload missing” / 清单错误** —— 钩子和运行时不匹配；使用新构建的 `RPXFull.exe`。
- **游戏路径不对** —— 使用 `--game`，或删除 `game.txt` 让启动器重新询问。
- **SmartScreen** —— 自签名开发证书的正常现象；分发时请使用受信任的代码签名证书。

## 卸载

1. 关闭 osu!。
2. 把 `osu!.runtimeconfig.json.rpx-backup` 复制回 `osu!.runtimeconfig.json`。
3. 删除 `%LOCALAPPDATA%\RPX Full`。
4. 删除不再使用的 ruleset 客户端。

## 下一步

→ [疑难解答](疑难解答.md) · [常见问题](常见问题.md)
