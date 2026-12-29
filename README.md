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
- **LAN, overlay & self-hosting**: pair directly on a LAN or overlay network without an account. Macs request unattended LAN access by default. You can still set **Ask before allowing remote access** separately on each computer.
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

<!-- openremote-performance -->

## Remote desktop performance

Mac viewer · Windows host · 2560 × 1440 · 60 FPS target · 20 seconds of motion per run

One run per product and condition on the same two computers, recorded in separate sessions on December 28–29, 2026. Bitrates, network paths and frame rate settings varied by product. Bold values identify OpenRemote. A dash indicates a value excluded from the comparison.

<details open>
<summary><strong>Heavy loss</strong> · 10% packet loss each way · 80 ms added RTT · OpenRemote 0.5.1 candidate</summary>

| Metric | OpenRemote | UU Remote | Moonlight | RustDesk |
|:---|---:|---:|---:|---:|
| Displayed FPS ↑ | **57.80** | 56.90 | 50.25 | 10.30 |
| Gaps over 100 ms ↓ | **1** | 0 | 26 | 51 |
| Longest gap (ms) ↓ | **127** | 88 | 241 | 1318 |
| Time in long gaps (s) ↓ | **0.13** | 0.00 | 3.82 | 14.23 |
| Click feedback (hits / attempts) | **20/20** | 20/20 | 20/20 | 3/15 |
| Click latency P95 (ms) ↓ | **144** | 210 | 230 | — |
| Still image SSIM ↑ | **0.9939** | 0.9955 | 0.9190 | 0.8290 |
| Receive rate (Mbps) | **10.76** | 32.49 | 49.35 | 0.55 |

<details>
<summary>More metrics · Median click latency, image quality and CPU · FPS after recovery</summary>

| Metric | OpenRemote | UU Remote | Moonlight | RustDesk |
|:---|---:|---:|---:|---:|
| Click latency P50 (ms) ↓ | **124** | 132 | 140 | — |
| Still image PSNR-Y (dB) ↑ | **46.03** | 47.31 | 32.99 | 28.16 |
| Mac viewer CPU (%) | **2.41** | 3.23 | 2.82 | 1.74 |
| Windows host CPU (%) | **1.85** | 4.29 | 2.01 | 0.51 |
| FPS after recovery ↑ | **59.45** | 56.45 | 59.75 | 28.15 |

</details>

</details>

<details>
<summary><strong>Limited bandwidth</strong> · 5 Mbps Windows uplink · OpenRemote 0.5.1 candidate</summary>

| Metric | OpenRemote | UU Remote | Moonlight | RustDesk |
|:---|---:|---:|---:|---:|
| Displayed FPS ↑ | **51.50** | — | 0.05 | 26.85 |
| Gaps over 100 ms ↓ | **4** | — | 1 | 31 |
| Longest gap (ms) ↓ | **140** | — | 19992 | 285 |
| Time in long gaps (s) ↓ | **0.48** | — | 19.99 | 5.03 |
| Click feedback (hits / attempts) | **20/20** | — | 0/20 | 7/20 |
| Click latency P95 (ms) ↓ | **160** | — | — | — |
| Still image SSIM ↑ | **0.9611** | — | — | 0.9704 |
| Receive rate (Mbps) | **4.16** | — | 4.90 | 3.15 |

UU Remote switched away from the LAN and exceeded the link cap, so its results are omitted. Only one new frame was detected for Moonlight in this run. This isolated result needs confirmation.

<details>
<summary>More metrics · Median click latency, image quality and CPU · FPS after recovery</summary>

| Metric | OpenRemote | UU Remote | Moonlight | RustDesk |
|:---|---:|---:|---:|---:|
| Click latency P50 (ms) ↓ | **75** | — | — | — |
| Still image PSNR-Y (dB) ↑ | **37.17** | — | — | 33.50 |
| Mac viewer CPU (%) | **2.16** | — | 0.61 | 3.04 |
| Windows host CPU (%) | **2.17** | — | 2.04 | 0.70 |
| FPS after recovery ↑ | **58.45** | — | 59.45 | 27.60 |

</details>

</details>

<details>
<summary><strong>Normal network</strong> · Direct LAN · no added impairment · OpenRemote 0.5.0</summary>

| Metric | OpenRemote | UU Remote | Moonlight | RustDesk |
|:---|---:|---:|---:|---:|
| Displayed FPS ↑ | **57.70** | 56.55 | 59.60 | 29.55 |
| Gaps over 100 ms ↓ | **0** | 0 | 0 | 0 |
| Longest gap (ms) ↓ | **74** | 99 | 58 | 59 |
| Time in long gaps (s) ↓ | **0.00** | 0.00 | 0.00 | 0.00 |
| Click feedback (hits / attempts) | **20/20** | 20/20 | 20/20 | 7/20 |
| Click latency P95 (ms) ↓ | **67** | 56 | 74 | — |
| Still image SSIM ↑ | **0.9949** | 0.9963 | 0.9959 | 0.9746 |
| Receive rate (Mbps) | **28.69** | 32.73 | 45.53 | 3.22 |

<details>
<summary>More metrics · Median click latency, image quality and CPU</summary>

| Metric | OpenRemote | UU Remote | Moonlight | RustDesk |
|:---|---:|---:|---:|---:|
| Click latency P50 (ms) ↓ | **53** | 44 | 57 | — |
| Still image PSNR-Y (dB) ↑ | **47.16** | 48.36 | 47.99 | 33.66 |
| Mac viewer CPU (%) | **3.48** | 2.97 | 3.14 | 3.28 |
| Windows host CPU (%) | **3.61** | 3.62 | 1.99 | 0.68 |

</details>

</details>

<details>
<summary><strong>Light loss</strong> · 3% packet loss each way · no added delay · OpenRemote 0.5.0</summary>

| Metric | OpenRemote | UU Remote | Moonlight | RustDesk |
|:---|---:|---:|---:|---:|
| Displayed FPS ↑ | **51.00** | 56.55 | 59.35 | 28.55 |
| Gaps over 100 ms ↓ | **9** | 0 | 0 | 1 |
| Longest gap (ms) ↓ | **126** | 92 | 50 | 109 |
| Time in long gaps (s) ↓ | **0.99** | 0.00 | 0.00 | 0.11 |
| Click feedback (hits / attempts) | **20/20** | 20/20 | 20/20 | 7/20 |
| Click latency P95 (ms) ↓ | **95** | 78 | 63 | — |
| Still image SSIM ↑ | **0.9944** | 0.9960 | 0.9958 | 0.9691 |
| Receive rate (Mbps) | **21.12** | 33.87 | 44.21 | 3.10 |

<details>
<summary>More metrics · Median click latency, image quality and CPU · FPS after recovery</summary>

| Metric | OpenRemote | UU Remote | Moonlight | RustDesk |
|:---|---:|---:|---:|---:|
| Click latency P50 (ms) ↓ | **46** | 45 | 53 | — |
| Still image PSNR-Y (dB) ↑ | **46.58** | 48.02 | 47.85 | 33.47 |
| Mac viewer CPU (%) | **4.12** | 3.17 | 3.08 | 3.30 |
| Windows host CPU (%) | **4.21** | 3.93 | 2.12 | 0.67 |
| FPS after recovery ↑ | **57.95** | 56.85 | 59.45 | 29.50 |

</details>

</details>

<details>
<summary>Test methodology</summary>

- **Setup** — The same motion sequence, click targets and static test chart were used throughout. Heavy loss and limited bandwidth use an OpenRemote 0.5.1 candidate. Normal and light loss use OpenRemote 0.5.0. The other products use earlier runs under the corresponding conditions.
- **Settings** — Moonlight connected to Sunshine. RustDesk used its balanced preset and delivered about 30 FPS on the normal network. Each product retained its own bitrate settings. Read the receive rate alongside frame rate and quality.
- **Smoothness** — FPS counts distinct frames displayed on the viewer. Gaps over 100 ms include the edges of the 20-second sample. Time in long gaps sums their full durations. Recovery FPS is the average for the 20 seconds after the impairment ends.
- **Responsiveness** — Up to 20 clicks per run were matched to visible changes. P50 is the median and P95 reflects slower responses. Unmatched clicks count as 750 ms when scoring latency. Percentiles at that cutoff are omitted. A missing visual response can still mean the host received the input.
- **Still image quality** — SSIM and luma PSNR compare a single aligned chart after motion stops. These scores describe that still image only.
- **Resources** — The receive rate is the average for the viewer process during motion. CPU figures are the measured processes’ share of total CPU capacity on each computer.

</details>

<!-- /openremote-performance -->

## Installation

### Windows

Run the installer and approve the administrator prompt. It installs to Program Files by default; keeping **Install System Helper (Recommended)** checked lets remote sessions view and interact with the lock screen, sign-in screen, and UAC prompts. You can uncheck it and future upgrades remember your choice. For silent installs, pass `/TASKS=""` to skip the helper. Installing per-user with `/CURRENTUSER` does not include the helper.

If upgrading from 0.3.2 or earlier, exit the app first and run the new installer to migrate your accounts and settings automatically. Launch the installer by double-clicking it from your normal desktop; manually running as administrator may skip legacy migration and auto-launch.

For the portable ZIP, **extract all files** before running `OpenRemote.exe`. You can install the system helper manually from Settings. Updating an installed build—or a portable build with the helper enabled—prompts once for elevation and verifies the release checksum online.

Keep the app and system helper on the same version; if you see a mismatch warning, update both with the same installer. If Windows SmartScreen shows "Windows protected your PC", click **More info** → **Run anyway**.

### Mac

1. Open the DMG and drag OpenRemote into **Applications**.
2. The app is not notarized by Apple, so macOS may block it on first launch. Open **System Settings → Privacy & Security** and click **Open Anyway**.
3. To let other devices control this Mac, follow the in-app guide to enable **Screen Recording** and **Accessibility**. On macOS 13+, OpenRemote automatically requests system authorization for **Unattended LAN access** after the first successful pairing or when you upgrade with existing pairings. If you cancel, choose **Authorize** under **LAN Pairing** to try again.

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
