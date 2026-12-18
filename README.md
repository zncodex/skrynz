<p align="center">
  <img src="assets/skrynz.png" alt="Skrynz logo">
</p>


<p align="center">
  Mirror and control Android phones from Windows over USB or Wi-Fi.
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-blue.svg" alt="License"></a>
  <img src="https://img.shields.io/badge/Windows-10%20%2F%2011%20x64-0078d4" alt="Windows">
  <img src="https://img.shields.io/badge/Android-11%2B-3DDC84" alt="Android">
  <img src="https://img.shields.io/badge/single%20.exe-9.2%20MB-success" alt="Single file">
  <img src="https://img.shields.io/badge/built%20with-Rust-dea584" alt="Built with Rust">
  <img src="https://img.shields.io/badge/decode-D3D11VA%20zero--copy-76b900" alt="Hardware decode">
  <img src="https://img.shields.io/badge/telemetry-none-black" alt="Telemetry">
</p>


<p align="center">
  <a href="https://github.com/zncodex/skrynz/releases">Releases</a> ·
  <a href="#quick-start">Quick start</a> ·
  <a href="#shortcuts">Shortcuts</a> ·
  <a href="#troubleshooting">Troubleshooting</a>
</p>

Skrynz is a portable Windows application. Use your mouse and keyboard to control the entire phone or open a single Android app in its own window. You can also browse files, capture screenshots and save up to 30 seconds of recent video.

The Windows executable includes the video decoder and the Android component. USB mirroring requires no root access, Android SDK or app installation on the phone.

## Quick start

You'll need **Windows 10 or 11 (x64)**, a phone running **Android 11 or later** and a USB cable that supports data transfer. For hardware decoding, use a GPU with Direct3D 11 video support for H.264 or H.265.

1. Download `skrynz.exe` from [Releases](https://github.com/zncodex/skrynz/releases).
2. On the phone, open **Settings → About phone** and tap **Build number** seven times. On Samsung phones, look under **Software information**.
3. Enable **USB debugging** in **Developer options**.
4. Connect the unlocked phone, launch `skrynz.exe` and approve the USB debugging prompt on the phone. Only authorize a computer you trust.
5. Select your phone if prompted. Once the screen appears, click to tap and drag to swipe.

Press **Ctrl+K** to open **Quick actions**. Move the pointer to the bottom edge of the mirror to reveal the floating toolbar.

## Connect over Wi-Fi

Keep the phone and PC on the same trusted local network. Choose a method based on whether you have a USB cable available.

### Switch an active USB session

Press **Ctrl+P** and choose **Switch USB to Wi-Fi**. Wait for the wireless session to connect before unplugging the cable. This restarts Android Debug Bridge (ADB) on TCP port `5555`. You may need to repeat the switch after restarting the phone.

### Pair without a cable

QR pairing requires `adb.exe` from Android SDK Platform Tools. Skrynz looks for the SDK under `ANDROID_SDK_ROOT`, `ANDROID_HOME` and `%LOCALAPPDATA%\Android\Sdk`.

1. In Skrynz, press **Ctrl+P** and select **Pair with QR code**.
2. On Android, open **Developer options → Wireless debugging → Pair device with QR code**.
3. Scan the code shown on the PC within 90 seconds.

Skrynz remembers the last wireless address. If the address or port changes, select the phone again in **Connections**. **Forget saved address** clears the local preference. To revoke pairing, also forget the PC in Android's **Wireless debugging** settings.

## Everyday controls

| Task | How to do it |
| --- | --- |
| Open one app | Press **Ctrl+A**, search by name and select the app. Click the star to pin a favorite. |
| Copy a file to Windows | Press **Ctrl+B** and click a file to prepare a local copy. Drag the highlighted filename into File Explorer or choose **Save**. |
| Send a file to Android | Drop it onto the mirror to send it to **Downloads**. Dropping an APK requests installation on the phone. |
| Take a screenshot | Click the camera icon. From the preview, copy the image, save it or open it in Paint. |
| Record a video | Click the record button once to start recording from that moment. Click again to stop. |
| Save an instant replay | Press **Ctrl+R** to save up to 30 seconds of video from before the keypress, including phone audio when available. |

MP4 recording and replay support H.264 and H.265. Replay starts at an available keyframe and uses up to 128 MiB of memory, so shorter clips are possible. Enable **Quick save** in **Settings** to save captures to `%USERPROFILE%\Videos\skrynz`.

## Stream settings

Press **Ctrl+S** to choose a profile. The frame rate and resolution are targets. Actual performance depends on the phone, PC and connection.

| Profile | Best for | Frame rate | Long edge | Target bitrate |
| --- | --- | ---: | ---: | ---: |
| Balanced | Everyday use | 60 fps | 1600 px | 10 Mbps |
| Gaming | Fast motion | 120 fps | 1280 px | 12 Mbps |
| Quality | Fine text and detail | 60 fps | 2160 px | 24 Mbps |

Bitrate changes take effect during the session. **Adaptive bitrate** adjusts the stream as conditions change. Reconnect the phone to apply changes to frame rate, resolution, codec or phone audio.

## Shortcuts

| Input | Action |
| --- | --- |
| **Ctrl+K** | Open Quick actions |
| **Ctrl+A** / **Ctrl+B** | Open the app launcher / file browser |
| **Ctrl+P** / **Ctrl+S** | Open Connections / Settings |
| **Ctrl+D** / **Ctrl+I** | Open Performance / About & shortcuts |
| **Ctrl+R** | Save an instant replay |
| **Ctrl+C** | Copy the phone clipboard to Windows |
| **Ctrl+V** | Paste from Windows to the phone |
| **Right click** / **Middle click** | Go back / go home |
| **Ctrl+drag** | Pinch or rotate |
| **F11** | Toggle fullscreen |
| **Ctrl+Shift+T** | Keep the window on top or unpin it |
| **Ctrl+O** | Turn the physical phone screen off or on |
| **Ctrl+H** | Toggle HDR10 to SDR tone mapping |
| **Ctrl+M** | Toggle input broadcasting to all connected phones |
| **Esc** | Dismiss the open panel |

When **ALL** appears in the title bar, input goes to every connected phone. Press **Ctrl+M** again to return to controlling one phone.

## Troubleshooting

| Symptom | What to check |
| --- | --- |
| The phone does not appear | Unlock it, confirm USB debugging is enabled and check for an authorization prompt. Try a different data cable or USB port. |
| Wireless reconnection fails | Confirm both devices are on the same network. Open **Connections** and select the current address. For USB switching, reconnect the cable and repeat the switch. |
| Video lags or clicks feel delayed | Try USB and the **Balanced** profile. Lower the bitrate while connected or reduce the resolution and reconnect. Press **Ctrl+D** to check the latency metrics in **Performance**. |
| Phone audio is missing | Enable **Phone audio & MP4 sound** and reconnect. Some Android apps restrict audio capture. |
| MP4 capture is unavailable | Select H.264 or H.265 in Settings and reconnect. AV1 streams cannot be saved as MP4 in Skrynz. |

### Reading latency metrics

*PC control queue · peak* shows the longest wait to send a control event during the session. *Receive to screen* measures the time from packet arrival on the PC to frame submission for display. Both cover only part of the delay between a click and the visible response.

## Command line

Run these examples in PowerShell from the folder containing `skrynz.exe`. Replace the sample serial number, network address and package names with your own.

```powershell
.\skrynz.exe                                    # Connect to the attached phone
.\skrynz.exe 5FDEC918                           # Select a USB device by serial
.\skrynz.exe 192.168.1.42:5555                  # Connect after switching to Wi-Fi
.\skrynz.exe --app com.whatsapp                 # Open one installed Android app
.\skrynz.exe 5FDEC918 --app com.spotify.music   # Select both a device and an app
```

For a desktop shortcut, use the full path to `skrynz.exe` followed by `--app` and the Android package name.

### Local automation

Each running session exposes a Windows named pipe with a name such as `\\.\pipe\skrynz-<device>-<hash>`. Send one UTF-8 command per message and read the reply before sending the next command. Start with `status` to check the selected session or `help` to list commands.

| Operation | Example commands |
| --- | --- |
| Navigate | `home`, `back`, `tap 0.5 0.5` (center of the screen) |
| Capture | `capture`, `record start`, `record stop` |
| Record and replay input | `input record demo.txt`, `input stop`, `input replay demo.txt` |
| Restore display settings | `rotate auto`, `resize reset` |

The command handler in `crates/skrynz-app/src/ipc.rs` defines the protocol and response formats.

## How it works

Skrynz sends its bundled Android component to `/data/local/tmp/skrynz-server.jar` and starts it through ADB. Android's MediaCodec encodes the screen. On Windows, FFmpeg decodes the video using Direct3D 11 hardware acceleration when available. DirectComposition presents the frames, and a separate control channel carries mouse and keyboard input back to the phone.

Skrynz stores preferences, favorite apps and the last wireless address in `%APPDATA%\skrynz`. File transfers and captures can create temporary local copies. Skrynz requires no account and sends no usage telemetry.

## License

Copyright © 2026 zncodex.

Skrynz is licensed under the [Apache License 2.0](LICENSE).

See [NOTICE](NOTICE) for attribution, third-party components and guidelines on using the Skrynz name and logo.
