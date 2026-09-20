<html>
<body>
<!--StartFragment--><html><head></head><body><h1>JioHotstar Downloader</h1>
<blockquote>
<p>A self-contained Python GUI for downloading JioHotstar VOD streams with full DRM support, multi-language audio, subtitle extraction, and smart episode naming.</p>
</blockquote>
<hr>
<h2>What This Does</h2>
<p>You paste a JioHotstar URL. The app logs you in with OTP, fetches the stream manifest, picks the quality you want, grabs all audio tracks and subtitles, then muxes everything into a clean MKV or MP4 on your drive.</p>
<p>DRM content (Widevine-protected) is handled transparently if you provide a Widevine L3 <code>.wvd</code> device file. Non-DRM content downloads with no extra setup.</p>
<hr>
<h2>Pages</h2>

Page | What is covered
-- | --
Home | You are here
Installation | Python, ffmpeg, N_m3u8DL-RE, yt-dlp setup
Login and Token | OTP login, token storage, expiry
Downloading | URL formats, quality selection, audio tracks, subtitles
DRM and Widevine | WVD file, L3 CDM, decrypt tools
Download Engines | N_m3u8DL-RE vs yt-dlp vs ffmpeg, when to use which
Settings Reference | Every config option explained
File Naming | How output filenames are built
Troubleshooting | Common errors and fixes
How It Works | API internals, HMAC signing, DRM key flow


<hr>
<blockquote>
<p>For educational and personal use only.</p>
</blockquote></body></html><!--EndFragment-->
</body>
</html># JioHotstar Downloader

> A self-contained Python GUI for downloading JioHotstar VOD streams with full DRM support, multi-language audio, subtitle extraction, and smart episode naming.

---

## What This Does

You paste a JioHotstar URL. The app logs you in with OTP, fetches the stream manifest, picks the quality you want, grabs all audio tracks and subtitles, then muxes everything into a clean MKV or MP4 on your drive.

DRM content (Widevine-protected) is handled transparently if you provide a Widevine L3 `.wvd` device file. Non-DRM content downloads with no extra setup.

---

## Pages

| Page | What is covered |
|---|---|
| [[Home](https://claude.ai/chat/Home)](Home) | You are here |
| [[Installation](https://claude.ai/chat/Installation)](Installation) | Python, ffmpeg, N_m3u8DL-RE, yt-dlp setup |
| [[Login and Token](https://claude.ai/chat/Login-and-Token)](Login-and-Token) | OTP login, token storage, expiry |
| [[Downloading](https://claude.ai/chat/Downloading)](Downloading) | URL formats, quality selection, audio tracks, subtitles |
| [[DRM and Widevine](https://claude.ai/chat/DRM-and-Widevine)](DRM-and-Widevine) | WVD file, L3 CDM, decrypt tools |
| [[Download Engines](https://claude.ai/chat/Download-Engines)](Download-Engines) | N_m3u8DL-RE vs yt-dlp vs ffmpeg, when to use which |
| [[Settings Reference](https://claude.ai/chat/Settings-Reference)](Settings-Reference) | Every config option explained |
| [[File Naming](https://claude.ai/chat/File-Naming)](File-Naming) | How output filenames are built |
| [[Troubleshooting](https://claude.ai/chat/Troubleshooting)](Troubleshooting) | Common errors and fixes |
| [[How It Works](https://claude.ai/chat/How-It-Works)](How-It-Works) | API internals, HMAC signing, DRM key flow |

---

## Quick Start

```bash
git clone https://github.com/arvind88765/jiohotstar-downloader
cd jiohotstar-downloader
pip install -r requirements.txt
python hotstar_gui_drm.py
```

Then:
1. Go to the **Login** tab, enter your phone number, enter the OTP
2. Paste a JioHotstar URL in the **Download** tab
3. Pick quality and audio tracks
4. Hit **Download**

---

## Requirements at a Glance

| Tool | Required | Purpose |
|---|---|---|
| Python 3.8+ | Yes | Runtime |
| ffmpeg | Yes | Muxing audio and video |
| N_m3u8DL-RE | Recommended | Fastest download engine |
| yt-dlp | Optional | Fallback download engine |
| `.wvd` file | Only for DRM | Widevine L3 decryption |

---

> For educational and personal use only.