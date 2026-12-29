## Installation

### Option 1: Download Pre-Built Apps (Recommended)
1. Open the [**Actions**](https://github.com/krnxx/omniview-cctv/actions) tab in this repository.
2. Click the latest green **Build Android & Windows** workflow run.
3. Scroll down to **Artifacts** and download the version you need:
   - **Android (`omniview-android-apk`)**
     1. Unzip the downloaded file on your phone.
     2. Tap `app-release.apk` to install.
     3. If prompted, allow **Install unknown apps** for your file manager/browser.
   - **Windows (`omniview-windows-x64`)**
     1. Unzip the downloaded folder to a permanent location (e.g. `C:\OmniView\`).
     2. Double-click `omniview_cctv.exe` to launch the app.
     3. *(Optional)* Right-click the `.exe` → **Send to** → **Desktop (create shortcut)**.

### Option 2: Build From Source (Developers)
Requires **Flutter 3.22+**.
```bash
git clone [https://github.com/krnxx/omniview-cctv.git](https://github.com/krnxx/omniview-cctv.git)
cd omniview-cctv/app
flutter create --platforms=android,windows .
flutter pub get
flutter build apk --release        # Android APK
flutter build windows --release    # Windows app
```

## How to Use

### 1. Add a DVR, NVR, or IP Camera
1. Open **OmniView CCTV** and tap **+ Add Camera**.
2. Enter a **Camera Name** (e.g., `Front Gate`, `Shop Counter`).
3. Choose the **Device Type** (`IP Camera`, `DVR`, `NVR`, or `Cloud / Relay Stream`).
4. Pick your **Brand Preset** (`Hikvision`, `Dahua`, `CP Plus`, `TP-Link Tapo`, `Reolink`, `Uniview`, `Ezviz`, or `Imou`).
5. Fill in:
   - **IP Address** of the camera/DVR/NVR (e.g., `192.168.1.100`)
   - **Port** (default `554` for RTSP)
   - **Username & Password** for the camera/recorder
   - **Channel** number (for multi-camera DVRs/NVRs)
6. Keep **Sub-stream** turned **ON** for smoother multi-camera grids (`2×2`, `3×3`, `4×4`).
7. Tap **Save Camera**.

> **TP-Link Tapo users:** Open the Tapo app → Camera Settings → **Advanced Settings** → **Camera Account** and create a local username/password first.

### 2. Add a Cloud or Custom Stream
1. Tap **+ Add Camera**.
2. Turn ON **Paste Direct Stream URL** (or pick **Custom URL**).
3. Paste your full `rtsp://`, `rtmp://`, `http://`, or `.m3u8` (HLS) stream link.
4. Tap **Save Camera**.

### 3. Control Your View
- **Switch Grid Layout:** Use the `1×1`, `2×2`, `3×3`, or `4×4` buttons in the top bar.
- **Fullscreen Mode:** Tap any camera tile to expand it and toggle mute/reload.
- **Edit / Remove / Reload:** Tap the `⋮` menu on any camera tile.

### 4. View Your Cameras From Anywhere (Safely)
- **On Home Wi-Fi:** Connect directly using your camera's local IP (`192.168.x.x`).
- **Outside Home:** Do **not** port-forward port `554` to the public internet. Instead, install a free private VPN like **Tailscale** or **WireGuard** on a PC/Raspberry Pi at home and on your phone, then connect using the private VPN IP.

### 5. Troubleshooting
- **Black screen / Stream unavailable:** Verify your phone/PC is on the same Wi-Fi network as the DVR/NVR, double-check the username/password, and confirm **RTSP** is enabled in the recorder's network settings.
- **Laggy grid view:** Edit the camera and switch to **Sub-stream** (SD).
- **Special characters in password:** OmniView automatically URL-encodes characters like `@`, `#`, and `!` when using brand presets.
