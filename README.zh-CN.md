<p align="center">
  <img src="assets/openremote.png" width="72" height="72" alt="OpenRemote">
</p>

<h1 align="center">开源远控 · OpenRemote</h1>

<p align="center">用电脑、手机或平板，远程控制你的另一台电脑。服务器可以自己搭。</p>

<p align="center">
  <a href="README.md">English</a> · <strong>简体中文</strong>
</p>

<p align="center">
  <a href="https://github.com/pepedd864/open-remote-releases/releases/latest"><strong>下载最新版</strong></a>
  · <a href="https://cnb.cool/openremote-app/open-remote-release/-/releases/latest"><strong>国内下载（CNB）</strong></a>
  · <a href="https://github.com/pepedd864/open-remote-releases/releases">更新记录</a>
  · <a href="https://github.com/pepedd864/open-remote">源代码</a>
  · <a href="https://github.com/pepedd864/open-remote-releases/issues">反馈问题</a>
</p>

<p align="center">QQ 交流群：<strong>1097100424</strong></p>

> [!WARNING]
> **安全提示：远程控制权限等于把电脑交给对方，请先读完再使用。**
>
> - **只从官方渠道下载。** 安装包只在 [open-remote-releases](https://github.com/pepedd864/open-remote-releases/releases/latest) 和官方国内镜像 [CNB](https://cnb.cool/openremote-app/open-remote-release/-/releases) 发布。不要安装群文件、网盘或他人转发的安装包，它们可能被植入后门。
> - **自建服务必须使用 HTTPS。** HTTP 会明文传输密码和登录凭证，同一网络里的人可能截获并控制你的设备。HTTP 只用于本机调试，不要为了省事改掉客户端的限制。
> - **不要使用陌生人提供的服务器。** 服务器管理员能看到账号、设备和连接记录，恶意服务器还可能冒充你的设备。
> - **不要让陌生人远程控制。** 自称客服、警察或银行人员，要求你安装软件、提供验证码或确认配对的，都可能是诈骗。
> - **只配对自己信任的设备。** 配对后对方可以直接控制桌面、读写文件和使用终端。设备丢失或转让后，请立即取消配对并移出账号。
> - **保管好服务器。** 使用强密码并开启两步验证，不要公开 `.env` 和密钥，及时更新服务端和客户端。
> - **只控制你有权使用的设备。** 未经同意控制或监视他人设备可能违法。

## 能做什么

- **高画质远程桌面**：原生采集与硬件编解码（H.264 / H.265 / AV1），支持真彩 4:4:4、HDR10、实验性 5K–8K（H.265 SDR）、多显示器、虚拟屏、声音、360° 相对鼠标模式与编解码能力自检。
- **手机与平板操控**：移动端默认原生渲染，支持高刷新率屏幕、屏幕触控（含 Windows 被控端原生十指触控）、触控板指针、自定义虚拟按键和游戏手柄控制 Windows 电脑。
- **文件传输、终端与工具**：点对点文件传输、断线不断会话的远程终端、端口映射、无线副屏和远程协助。
- **局域网、组网与自建服务**：同一局域网或组网内无需账号直接配对；支持按电脑配置「被控前需要本机确认」与 Mac 局域网无人值守。
- **优先直连**：设备间优先 WebRTC 加密直连，无法直连时自动改走自建中继。

## 下载

点链接直接下载最新版。国内访问 GitHub 较慢时，请用「国内下载」，文件来自官方 [CNB 镜像](https://cnb.cool/openremote-app/open-remote-release/-/releases)，内容和 GitHub 相同。

| 你的设备 | 系统与架构 | GitHub 下载 | 国内下载（CNB） | 可以被控制 |
| --- | --- | --- | --- | :---: |
| Windows | Windows 10 / 11（`x64`） | [安装程序][win-setup]（推荐） · [免安装压缩包][win-zip] | [安装程序][cn-win-setup] · [免安装压缩包][cn-win-zip] | ✓ |
| macOS | macOS 12+（Apple Silicon / `arm64`） | [DMG][mac-dmg]（推荐） · [压缩包][mac-zip] | [DMG][cn-mac-dmg] · [压缩包][cn-mac-zip] | ✓ |
| Linux | Ubuntu 24.04+ / Debian 系（`x64`） | [deb 安装包][linux] | [deb 安装包][cn-linux] | ✓（仅 X11） |
| Android | Android 7.0+（`arm64-v8a`） | [APK][android] | [APK][cn-android] | — |
| iOS / iPadOS | iOS / iPadOS 15+（`arm64`） | [IPA][ios]，需自己签名 | [IPA][cn-ios] | — |

[win-setup]: https://github.com/pepedd864/open-remote-releases/releases/latest/download/open-remote-windows-x64-setup.exe
[win-zip]: https://github.com/pepedd864/open-remote-releases/releases/latest/download/open-remote-windows-x64.zip
[mac-dmg]: https://github.com/pepedd864/open-remote-releases/releases/latest/download/open-remote-macos-arm64.dmg
[mac-zip]: https://github.com/pepedd864/open-remote-releases/releases/latest/download/open-remote-macos-arm64.zip
[linux]: https://github.com/pepedd864/open-remote-releases/releases/latest/download/open-remote-linux-x64.deb
[android]: https://github.com/pepedd864/open-remote-releases/releases/latest/download/open-remote-android.apk
[ios]: https://github.com/pepedd864/open-remote-releases/releases/latest/download/open-remote-ios.ipa
[cn-win-setup]: https://cnb.cool/openremote-app/open-remote-release/-/releases/latest/download/open-remote-windows-x64-setup.exe
[cn-win-zip]: https://cnb.cool/openremote-app/open-remote-release/-/releases/latest/download/open-remote-windows-x64.zip
[cn-mac-dmg]: https://cnb.cool/openremote-app/open-remote-release/-/releases/latest/download/open-remote-macos-arm64.dmg
[cn-mac-zip]: https://cnb.cool/openremote-app/open-remote-release/-/releases/latest/download/open-remote-macos-arm64.zip
[cn-linux]: https://cnb.cool/openremote-app/open-remote-release/-/releases/latest/download/open-remote-linux-x64.deb
[cn-android]: https://cnb.cool/openremote-app/open-remote-release/-/releases/latest/download/open-remote-android.apk
[cn-ios]: https://cnb.cool/openremote-app/open-remote-release/-/releases/latest/download/open-remote-ios.ipa

## 安装

### Windows

运行安装程序并允许管理员授权。默认安装到 Program Files，勾选「安装系统助手（推荐）」后，可以远程操作锁屏、登录界面和管理员权限弹窗。可取消勾选，升级会记住选择。静默安装可传 `/TASKS=""` 关闭助手。使用 `/CURRENTUSER` 仅为当前用户安装时，不提供此选项。

0.3.2 及更早版本请先退出应用，运行新版安装程序迁移，保留账号和设置。请从普通桌面双击启动安装程序；手动以管理员身份运行可能跳过旧版迁移和自动启动。

免安装版请先**完整解压**，再运行 `OpenRemote.exe`。可在设置里手动安装系统助手。应用内更新安装版或已启用助手的免安装版时，需要确认一次 Windows 授权并联网核对发布校验值。

系统助手与应用需配套使用。看到版本不匹配提示时，请使用同一版安装程序更新两者。如果系统提示“Windows 已保护你的电脑”，点「更多信息」→「仍要运行」。

### Mac

1. 打开 DMG，把 OpenRemote 拖到「应用程序」。
2. 安装包未经过苹果公证，首次打开如被拦截，到「系统设置 → 隐私与安全性」点「仍要打开」。
3. 要被其他设备控制，按应用提示开启「屏幕录制」和「辅助功能」权限；macOS 13 及以上还可在「局域网配对」开启「局域网无人值守」。

也可以用 Homebrew 安装：

```bash
brew tap pepedd864/open-remote https://github.com/pepedd864/open-remote-releases.git
brew install --cask open-remote
```

### Linux

在下载目录运行：

```bash
sudo apt install ./open-remote-linux-x64.deb
```

要让别人控制这台 Linux 电脑，登录时请选 X11（Xorg）桌面，暂不支持 Wayland。

### Android

在手机上打开 APK，按提示允许安装未知来源的应用。升级时直接覆盖安装。0.4.0 起改用正式签名，Android 13 及以上升级后不能直接降回旧版。

### iPhone / iPad

IPA 未签名，需使用 Sideloadly、AltStore 等工具以自己的 Apple 账号签名后安装。

## 开始使用

**在同一个局域网或组网里**，不需要账号：

1. 两台设备都装好 OpenRemote，允许访问本地网络。
2. 选择「局域网配对」，选中附近电脑（或打开被控端「本机配对码与地址」切到组网地址后手动输入/扫码）。
3. 核对两端的六位数字，一致后分别确认。

**不在同一个网络时**，需要登录：

1. 两台设备使用**同一个服务器地址**并登录**同一个账号**（已登录手机可直接扫电脑二维码登录）。
2. 在设备列表点要控制的电脑发起远控。

安装包已预填一个仅提供登录和信令（不提供中继）的服务器，两台设备能直连时即可使用。需要中继时请自建服务器。

临时帮别人一次可在「协助」中输入对方的设备 ID 与验证码；默认有效凭据直接放行，如需每次本机审批，可在被控电脑「设置 → 安全」开启「被控前需要本机确认」。

## 常见问题

**连接失败或突然断开怎么办？**
先看界面上显示的原因和处理办法，并把两端更新到最新版。如果提示无法直连且服务器未开启中转，请换网络或使用同一局域网/组网。

**设备列表里看不到电脑？**
检查两台设备的服务器地址和账号是否一致，以及被控电脑上的 OpenRemote 是否运行中。

**怎么反馈问题？**
在应用设置中点击「分享日志」导出脱敏日志，再从应用菜单或手机「我的」页打开「帮助与反馈」，写明系统版本与复现步骤。Issues 为公开页面，上传前请确认日志中不含私人信息。

## 自己搭服务器

推荐使用 Docker Compose 一键部署，支持中继黑白名单、关闭注册与邀请建号、网页客户端及 `/admin` 管理后台，详见源码仓的[自建服务器指南](https://github.com/pepedd864/open-remote/blob/master/docs/SELF_HOSTING.zh-CN.md)。

如需直接使用独立二进制文件部署：

1. 下载并解压服务端：[x86_64][srv-amd64] · [ARM64][srv-arm64]
2. 运行两次 `./open-remote generate-secret`，生成两个不同的密钥（分别用于 `OPENREMOTE_HOST_KEY` 和 `OPENREMOTE_TURN_SECRET`）。
3. 配置密钥与 SMTP 环境变量后分别启动 `./open-remote signal` 与 `./open-remote relay`，前端用 Caddy 或 Nginx 配置 HTTPS 并覆盖 `X-Real-IP` 请求头，防火墙放行 TCP 80/443/3478 及 UDP 3478、49160–49259。完整参数见 `./open-remote signal --help` 与 `./open-remote relay --help`。

[srv-amd64]: https://github.com/pepedd864/open-remote-releases/releases/latest/download/open-remote-server-linux-amd64.tar.gz
[srv-arm64]: https://github.com/pepedd864/open-remote-releases/releases/latest/download/open-remote-server-linux-arm64.tar.gz

## 查找对应源码

从 v0.3.1 起，在[源码仓库标签页](https://github.com/pepedd864/open-remote/tags)选择相同版本号即可查看或下载对应源码，发布附件中的 `SOURCE_COMMIT.txt` 记录完整提交号。本仓库 Release 底部自动生成的 `Source code` 仅含发布脚本。

## 校验下载文件

每个版本附带 [SHA256SUMS.txt](https://github.com/pepedd864/open-remote-releases/releases/latest/download/SHA256SUMS.txt)。在下载目录运行 `shasum -a 256 文件名` 对比即可。
