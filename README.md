<p align="center">
  <img src="assets/openremote.png" width="72" height="72" alt="OpenRemote">
</p>

<h1 align="center">OpenRemote</h1>

<p align="center">Control your computers from another computer, phone, or tablet. Host your own server if you need remote access outside your LAN.</p>

<p align="center">
  <strong>English</strong> · <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <a href="https://github.com/pepedd864/open-remote-releases/releases/latest"><strong>Download Latest</strong></a>
  · <a href="https://cnb.cool/openremote-app/open-remote-release/-/releases/latest"><strong>China Mirror (CNB)</strong></a>
  · <a href="https://github.com/pepedd864/open-remote-releases/releases">Release Notes</a>
  · <a href="https://github.com/pepedd864/open-remote">Source Code</a>
  · <a href="https://github.com/pepedd864/open-remote-releases/issues">Issues</a>
</p>

<p align="center">QQ group (mainly in Chinese): <strong>1097100424</strong></p>

> [!WARNING]
> **Security notice: remote access gives the other side control of your computer. Read this before you start.**
>
> - **Download only from the official source.** Installers are published only at [open-remote-releases](https://github.com/pepedd864/open-remote-releases/releases/latest) and on our official [CNB mirror](https://cnb.cool/openremote-app/open-remote-release/-/releases). Do not install copies from chat groups, file-sharing sites or other people. They may contain a backdoor.
> - **Always use HTTPS when self-hosting.** HTTP sends passwords and sign-in tokens in plain text. Anyone on the same network may capture them and take over your devices. Use HTTP only for local testing, and do not patch out the client's restriction.
> - **Do not use a stranger's server.** Its administrator can see your account, devices and connection records. A malicious server may also impersonate your devices.
> - **Never let a stranger control your device.** Anyone claiming to be support, the police or your bank who asks you to install software, share a code or approve a pairing may be a scammer.
> - **Pair only with devices you trust.** A paired device can control the desktop, read and write files, and use the terminal. If a device is lost or given away, unpair it and remove it from your account immediately.
> - **Protect your server.** Use strong passwords and two-factor authentication, keep `.env` and secrets private, and keep the server and clients up to date.
> - **Control only devices you are authorized to use.** Accessing or monitoring someone else's device without consent may be illegal.

<details>
<summary><strong>安全提示（简体中文）</strong>：远程控制权限等于把电脑交给对方，使用前请先展开阅读</summary>
<ul>
<li><strong>只从官方渠道下载。</strong>安装包只在 <a href="https://github.com/pepedd864/open-remote-releases/releases/latest">open-remote-releases</a> 和官方国内镜像 <a href="https://cnb.cool/openremote-app/open-remote-release/-/releases">CNB</a> 发布。不要安装群文件、网盘或他人转发的安装包，它们可能被植入后门。</li>
<li><strong>自建服务必须使用 HTTPS。</strong>HTTP 会明文传输密码和登录凭证，同一网络里的人可能截获并控制你的设备。HTTP 只用于本机调试，不要为了省事改掉客户端的限制。</li>
<li><strong>不要使用陌生人提供的服务器。</strong>服务器管理员能看到账号、设备和连接记录，恶意服务器还可能冒充你的设备。</li>
<li><strong>不要让陌生人远程控制。</strong>自称客服、警察或银行人员，要求你安装软件、提供验证码或确认配对的，都可能是诈骗。</li>
<li><strong>只配对自己信任的设备。</strong>配对后对方可以直接控制桌面、读写文件和使用终端。设备丢失或转让后，请立即取消配对并移出账号。</li>
<li><strong>保管好服务器。</strong>使用强密码并开启两步验证，不要公开 <code>.env</code> 和密钥，及时更新服务端和客户端。</li>
<li><strong>只控制你有权使用的设备。</strong>未经同意控制或监视他人设备可能违法。</li>
</ul>
</details>

## What It Does

- **High-quality remote desktop**: native capture and hardware codecs (H.264 / H.265 / AV1) with True Colour 4:4:4, HDR10, experimental 5K–8K (H.265 SDR), multi-monitor support, virtual displays, system audio, 360° relative mouse mode and codec/display capability self-checks.
- **Mobile & tablet control**: native mobile rendering with high-refresh-rate display support, direct touch (including native 10-finger multi-touch on Windows hosts), trackpad pointer, custom virtual keys and game controllers for Windows hosts.
- **File transfer, terminal & tools**: peer-to-peer file transfer, persistent remote terminal sessions, port mapping, wireless second display and remote assistance.
- **LAN, overlay & self-hosting**: pair directly on a LAN or overlay network without an account; per-host **Ask before allowing remote access** toggle and optional macOS unattended LAN access.
- **Direct connection first**: encrypted WebRTC peer-to-peer whenever possible, falling back automatically to your self-hosted relay when needed.

## Download

Click a link below to download the latest version. If GitHub is slow in mainland China, use the official [CNB mirror](https://cnb.cool/openremote-app/open-remote-release/-/releases) (files and checksums are identical to GitHub).

| Your device | OS & Architecture | GitHub Download | China Mirror (CNB) | Can be controlled |
| --- | --- | --- | --- | :---: |
| Windows | Windows 10 / 11 (`x64`) | [Installer][win-setup] (Recommended) · [Portable ZIP][win-zip] | [Installer][cn-win-setup] · [Portable ZIP][cn-win-zip] | ✓ |
| macOS | macOS 12+ (Apple Silicon / `arm64`) | [DMG][mac-dmg] (Recommended) · [ZIP][mac-zip] | [DMG][cn-mac-dmg] · [ZIP][cn-mac-zip] | ✓ |
| Linux | Ubuntu 24.04+ / Debian-based (`x64`) | [deb package][linux] | [deb package][cn-linux] | ✓ (X11 only) |
| Android | Android 7.0+ (`arm64-v8a`) | [APK][android] | [APK][cn-android] | — |
| iOS / iPadOS | iOS / iPadOS 15+ (`arm64`) | [IPA][ios] (unsigned, self-sign) | [IPA][cn-ios] | — |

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

## Installation

### Windows

Run the installer and approve the administrator prompt. It installs to Program Files by default; keeping **Install System Helper (Recommended)** checked lets remote sessions view and interact with the lock screen, sign-in screen, and UAC prompts. You can uncheck it and future upgrades remember your choice. For silent installs, pass `/TASKS=""` to skip the helper. Installing per-user with `/CURRENTUSER` does not include the helper.

If upgrading from 0.3.2 or earlier, exit the app first and run the new installer to migrate your accounts and settings automatically. Launch the installer by double-clicking it from your normal desktop; manually running as administrator may skip legacy migration and auto-launch.

For the portable ZIP, **extract all files** before running `OpenRemote.exe`. You can install the system helper manually from Settings. Updating an installed build—or a portable build with the helper enabled—prompts once for elevation and verifies the release checksum online.

Keep the app and system helper on the same version; if you see a mismatch warning, update both with the same installer. If Windows SmartScreen shows "Windows protected your PC", click **More info** → **Run anyway**.

### Mac

1. Open the DMG and drag OpenRemote into **Applications**.
2. The app is not notarized by Apple, so macOS may block it on first launch. Open **System Settings → Privacy & Security** and click **Open Anyway**.
3. To let other devices control this Mac, follow the in-app guide to enable **Screen Recording** and **Accessibility**; on macOS 13+, you can also enable **Unattended LAN access** under **LAN Pairing**.

You can also install with Homebrew:

```bash
brew tap pepedd864/open-remote https://github.com/pepedd864/open-remote-releases.git
brew install --cask open-remote
```

### Linux

Run in your download folder:

```bash
sudo apt install ./open-remote-linux-x64.deb
```

To let other devices control a Linux computer, sign in to an X11 (Xorg) session; Wayland hosting is not supported yet.

### Android

Open the APK on your phone and allow installing apps from unknown sources when prompted. Install newer versions directly over the existing app. Starting with 0.4.0, OpenRemote uses its new release signing key—on Android 13+, downgrading back to older releases is not supported.

### iPhone / iPad

The IPA is unsigned. Sign and sideload it with your own Apple account using a tool such as Sideloadly or AltStore.

## Getting Started

**On the same LAN or overlay network**, no account is needed:

1. Install OpenRemote on both devices and allow local network access.
2. Choose **LAN Pairing** and select a nearby computer (or open **Local Pairing Code & Address** on the host, switch to the overlay address, and enter it or scan the QR code).
3. Verify that the six-digit code matches on both devices and confirm on each side.

**Across different networks**, sign in to a server:

1. Configure both devices with the **same server address** and sign in to the **same account** (a signed-in phone can scan the desktop QR code).
2. Click the computer in your device list to start a remote session.

Official builds come pre-filled with a signaling-only server (no relay), which works when both devices can connect directly. If you need relay support, host your own server.

To help someone once without sharing an account, enter their device ID and code under **Assist**. Valid credentials grant access by default; enable **Settings → Security → Ask before allowing remote access** on the host if per-connection approval is preferred.

## FAQ

**Connection failed or dropped unexpectedly?**
Check the error reason and suggested fix shown in the app, and update both devices to the latest release. If it reports that a direct connection failed and the server has no relay, switch networks or put both devices on the same LAN or overlay network.

**My computer is not showing up in the device list?**
Verify that both devices use the same server address and account, and that OpenRemote is running on the host computer.

**How do I report a bug?**
Export sanitized logs via **Share logs** in Settings, then open **Help & Feedback** from the app menu or mobile **Me** tab and describe your OS version and reproduction steps. GitHub Issues are public—review your logs before uploading to make sure they contain nothing private.

## Self-Hosting

Docker Compose is the recommended way to deploy with runtime relay policies, invite-only registration, optional web client and the `/admin` console. See the [Self-Hosting Guide](https://github.com/pepedd864/open-remote/blob/master/docs/SELF_HOSTING.md) in the source repository.

To run standalone server binaries directly:

1. Download and extract the server archive: [x86_64][srv-amd64] · [ARM64][srv-arm64]
2. Run `./open-remote generate-secret` twice to create distinct values for `OPENREMOTE_HOST_KEY` and `OPENREMOTE_TURN_SECRET`.
3. Set your secrets and SMTP environment variables, start `./open-remote signal` and `./open-remote relay`, place Caddy or Nginx in front with HTTPS overwriting `X-Real-IP`, and open TCP 80/443/3478 plus UDP 3478 and 49160–49259. See `./open-remote signal --help` and `./open-remote relay --help` for all flags.

[srv-amd64]: https://github.com/pepedd864/open-remote-releases/releases/latest/download/open-remote-server-linux-amd64.tar.gz
[srv-arm64]: https://github.com/pepedd864/open-remote-releases/releases/latest/download/open-remote-server-linux-arm64.tar.gz

## Corresponding Source Code

Starting from v0.3.1, select the matching version tag on the [source repository tags page](https://github.com/pepedd864/open-remote/tags) to view or download the exact application source code. Each release includes `SOURCE_COMMIT.txt` with the full source commit SHA. GitHub's auto-generated `Source code` archives here only contain packaging scripts from this release repository.

## Verify Downloads

Every release includes [SHA256SUMS.txt](https://github.com/pepedd864/open-remote-releases/releases/latest/download/SHA256SUMS.txt). On macOS or Linux, run `shasum -a 256 <filename>` in your download directory and compare the output.
