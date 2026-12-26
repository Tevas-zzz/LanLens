<p align="center">
  <img src="./lanlens.svg" width="100%" alt="LanLens 澄镜 · 把 Android 手机变成 Windows 电脑的无线摄像头">
</p>

<p align="center">
  <a href="https://github.com/Tevas-zzz/LanLens/releases/latest"><img alt="最新版本" src="https://img.shields.io/github/v/release/Tevas-zzz/LanLens?label=Release&amp;color=0969da"></a>
  <img alt="Windows 11 x64" src="https://img.shields.io/badge/Windows-11%20x64-1464bd">
  <img alt="Android 10+" src="https://img.shields.io/badge/Android-10%2B-087f66">
  <img alt="累计下载量" src="https://img.shields.io/github/downloads/Tevas-zzz/LanLens/total?label=Downloads&amp;color=6557cd">
</p>

<p align="center">
  <strong>用手机镜头开视频会议，或把手机屏幕投到电脑上。</strong><br>
  Use your Android phone as a wireless webcam or mirror its screen on Windows.
</p>

<p align="center">
  <a href="https://github.com/Tevas-zzz/LanLens/releases/download/v2.1.1/LanLens-2.1.1-Android-Windows.zip"><img height="42" alt="下载双端安装包 · Download v2.1.1" src="https://img.shields.io/badge/下载双端安装包-v2.1.1%20%20%E2%86%93-0868da?style=for-the-badge&amp;labelColor=103973"></a>
</p>
<p align="center">
  <a href="https://github.com/Tevas-zzz/LanLens/releases/latest">最新版本</a>　·　<a href="#setup">快速开始</a>　·　<a href="#english">English</a>　·　<a href="https://github.com/Tevas-zzz/LanLens/issues">问题反馈</a>
</p>

## 选择你想用的画面

| 使用场景 | 手机上选什么 | 电脑上怎么用 |
| --- | --- | --- |
| 微信视频、线上会议 | 前置或后置镜头 | 在通话软件中选择 **LanLens Camera** |
| 竖屏出镜 | 选择镜头，竖放手机 | 通话前点 **原生竖屏**，画面倒置时点 **翻转 180°** |
| 演示手机操作 | **手机屏幕**，授权并保持亮屏 | 点 **独立预览**，无需注册摄像头 |

连接后可切换镜头、调整分辨率和码率。支持的设备可选 **1080p** 和最高 **60 FPS**，可用组合取决于手机和镜头。

<a id="setup"></a>

## 第一次连接

1. **安装双端**　[下载 ZIP 包（2.11 MB）](https://github.com/Tevas-zzz/LanLens/releases/download/v2.1.1/LanLens-2.1.1-Android-Windows.zip)，在电脑上完整解压。把 `Android/LanLens-Android-2.0.apk` 传到手机安装，在电脑运行 `Windows/LanLens.exe`。请将 `LanLens.Camera.dll` 保留在同一目录。
2. **连接网络**　让两台设备接入同一个 Wi-Fi，或让电脑连接手机热点。
3. **完成配对**　手机端在「输入画面」选好来源，点「开始配对」。在电脑端输入手机显示的地址和四位配对码，**两分钟内**点「连接手机」。
4. **开始使用**　只看画面可直接打开「独立预览」。首次视频通话先点「注册摄像头」，再从系统托盘完全退出并重新打开微信或会议软件，选择 **LanLens Camera**。

> **声音与隐私**　澄镜只传视频，通话请另选电脑麦克风。投屏前建议隐藏私人通知，结束后在手机应用或通知栏点「停止」。

## 常见问题

<details>
<summary><b>为什么 v2.1.1 里是 Android 2.0？</b></summary>

本次修复 Windows 端微信视频通话开启「原生竖屏」后可能黑屏的问题。Android 2.0 无需重装。

升级时先结束通话，从系统托盘退出微信，再退出旧版澄镜。将完整安装包解压到新文件夹，运行 `LanLens.exe`，点「更新摄像头」或「注册摄像头」。若显示「移除摄像头」，说明已注册，无需再点。

</details>

<details>
<summary><b>为什么电脑预览清晰，通话画面却有黑边或变模糊？</b></summary>

微信使用横屏兼容输出，优先采用 1280 × 720 或更低的源尺寸，保留完整竖向画面，左右可能留边。预览下方的「应用取流」显示最近一个应用协商的尺寸。通话软件还可能压缩画面，或只接受横屏输入。竖屏通话时先打开「原生竖屏」，再重新选择摄像头。若应用只接受横屏，澄镜会保留黑边以显示完整画面。

</details>

<details>
<summary><b>校园网下连接失败怎么办？</b></summary>

部分校园网会隔离设备。可以让电脑直接连接手机热点，重新生成配对码，再用手机当前显示的地址连接。

</details>

<a id="english"></a>

## English · Quick start

[Download the Windows 2.1.1 + Android 2.0 bundle](https://github.com/Tevas-zzz/LanLens/releases/download/v2.1.1/LanLens-2.1.1-Android-Windows.zip) for **Windows 11 x64** and **Android 10 or later**.

**Upgrading to 2.1.1?** Quit WeChat from the system tray and close LanLens. Extract to a new folder and update the virtual camera before reopening WeChat. This release fixes black screens in WeChat by centering the portrait image in a landscape frame. Android 2.0 is unchanged.

1. Extract the ZIP on your PC. Install the APK on your phone and run `LanLens.exe` beside `LanLens.Camera.dll`.
2. Join the same Wi-Fi network or connect your PC to your phone’s hotspot.
3. Choose a camera or screen capture on your phone. Start pairing and enter the address and four-digit code on your PC within two minutes.
4. For screen mirroring, open the standalone preview. For calls, register the virtual camera once, fully restart your calling app and select **LanLens Camera**. Select a separate microphone for audio.

---

[报告问题 · Report an issue](https://github.com/Tevas-zzz/LanLens/issues/new)　请附上手机型号、系统版本和复现步骤，截图时遮住配对码和设备地址。


