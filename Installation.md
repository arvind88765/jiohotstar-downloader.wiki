# Installation

This page walks you through getting every dependency in place before you run the app for the first time.

---

## 1. Python

You need Python 3.8 or newer.

```bash
python --version
```

Download from [[python.org](https://www.python.org/downloads/)](https://www.python.org/downloads/) if needed. On Windows, check **Add to PATH** during install.

---

## 2. Clone and Install Python Dependencies

```bash
git clone https://github.com/arvind88765/jiohotstar-downloader
cd jiohotstar-downloader
pip install -r requirements.txt
```

The app also auto-installs `requests` on first run if it is missing.

---

## 3. ffmpeg

ffmpeg is required for muxing audio and video into a single file.

**Windows**
1. Download from [[ffmpeg.org/download.html](https://ffmpeg.org/download.html)](https://ffmpeg.org/download.html) (get the full build)
2. Extract it anywhere, for example `C:\ffmpeg`
3. Add `C:\ffmpeg\bin` to your system PATH, or set the path in Settings inside the app

**Linux / macOS**
```bash
# Ubuntu / Debian
sudo apt install ffmpeg

# macOS with Homebrew
brew install ffmpeg
```

Verify:
```bash
ffmpeg -version
```

---

## 4. N_m3u8DL-RE (Recommended)

The fastest download engine. Handles DASH, HLS, and inline DRM decryption.

1. Download the latest release from [[github.com/nilaoda/N_m3u8DL-RE/releases](https://github.com/nilaoda/N_m3u8DL-RE/releases)](https://github.com/nilaoda/N_m3u8DL-RE/releases)
2. Get the binary for your OS (`N_m3u8DL-RE_Beta_win-x64.exe` on Windows)
3. Put it anywhere and set the full path in the app Settings tab

---

## 5. yt-dlp (Optional Fallback)

```bash
pip install yt-dlp
```

Or download the binary from [[github.com/yt-dlp/yt-dlp/releases](https://github.com/yt-dlp/yt-dlp/releases)](https://github.com/yt-dlp/yt-dlp/releases).

---

## 6. Widevine L3 WVD File (Only for DRM Content)

If you want to download DRM-protected content you need a Widevine L3 device file (`.wvd`).

- This is a device credential file extracted from an Android device or emulator
- The app uses [[pywidevine](https://github.com/devine-dl/pywidevine)](https://github.com/devine-dl/pywidevine) to handle the license challenge
- Set the path to your `.wvd` file in the Settings tab under **CDM Path**

> If you only want non-DRM content (free episodes, some sports), skip this step entirely.

---

## 7. Run the App

```bash
python hotstar_gui_drm.py
```

The GUI opens. Go to the **Settings** tab first and fill in all the paths before downloading anything.

---

## Folder Structure After Setup

```
jiohotstar-downloader/
├── hotstar_gui_drm.py       # main app
├── requirements.txt
├── hotstar_cfg.json         # auto-created on first save of settings
├── hotstar_token.json       # auto-created after first login
├── .hotstar_did             # auto-created device ID file
└── your_device.wvd          # you place this here (optional)
```