# OmniDub Studio

**Unlimited-Length AI Video Translator, Audio Dubber, Video Dubber & In-App Browser for Windows and Android (100+ Languages).**

OmniDub Studio uses a chunked streaming FFmpeg + Whisper pipeline so you can upload multi-hour videos, paste YouTube links, or browse web videos directly inside the app and dub them into **100+ languages** without hitting RAM limits or short API file-size caps.

---

## Features

- **Unlimited Video Length Engine** — Streams uploads in 1 MB chunks to disk and processes audio in 5-minute chunks (`ffmpeg` + `faster-whisper` + NumPy PCM mixing), keeping memory usage low even for multi-hour podcasts, lectures, and movies.
- **100+ Languages & 300+ Neural Voices** — Translates dialogue across 100+ languages (`deep-translator`) and synthesizes natural speech with `edge-tts` (automatic `gTTS` fallback for rare languages), `atempo` time-syncing, and automatic background audio ducking.
- **3 Video Input Sources**
  - **Upload Video:** Local MP4, MKV, WebM, MOV files of any length.
  - **YouTube URL:** Standard videos, Shorts, live VODs, and long-form videos via `yt-dlp[default]`.
  - **In-App Web Browser:** Built-in browser (`flutter_inappwebview` on Android/Windows, interactive inspector in the Web UI) that detects playable `<video>`, `<source>`, `.mp4`, `.m3u8`, and embedded streams on webpages.
- **AI Video Dubbing Options**
  - Downloadable `.srt` and `.vtt` translated subtitles.
  - Optional burned-in translated subtitles directly onto the video.
  - Modular **AI Lip-Sync** adapter supporting local **Wav2Lip** or an external Lip-Sync webhook/API.
- **Multi-Language Batch Queue & Job Persistence** — Dub one video into multiple target languages at once, monitor live translated transcripts, cancel active jobs, and resume viewing saved job history after restarts.
- **Cross-Platform** — Runs as a Web Studio UI, a native **Windows `.exe`**, and an **Android `.apk`**.

---

## Project Structure

```text
omnidub-studio/
├── .github/workflows/
│   └── build_apk.yml          # Automated Android APK build on GitHub Actions
├── backend/
│   ├── __init__.py
│   ├── lipsync.py             # Local Wav2Lip & remote Lip-Sync webhook adapter
│   ├── main.py                # FastAPI server, web inspector, batch & job persistence
│   └── pipeline.py            # Chunked FFmpeg, Whisper, translation & TTS dubbing engine
├── frontend/
│   └── index.html             # Web Studio UI
├── omnidub_app/               # Flutter app (Android + Windows)
│   ├── android/app/src/main/AndroidManifest.xml
│   ├── lib/main.dart
│   └── pubspec.yaml
├── tests/
│   └── test_e2e_real_videos.py
├── build_all.ps1              # Windows full setup, test & EXE/APK builder
├── requirements.txt
└── start_windows.bat          # Windows backend launcher
```

---

## Prerequisites (For Running the AI Backend)

1. **Python 3.10+**
2. **FFmpeg** (`ffmpeg` and `ffprobe` on your system `PATH`)
   - Windows: `winget install Gyan.FFmpeg`
   - macOS: `brew install ffmpeg`
   - Linux: `sudo apt update && sudo apt install ffmpeg`
3. **Deno 2.3+** (or Node.js 20+) on `PATH` — required by `yt-dlp` to extract YouTube videos:
   - Windows: `winget install DenoLand.Deno`
   - Linux/macOS: `curl -fsSL https://deno.land/install.sh | sh`

*(Optional for GPU acceleration: NVIDIA CUDA allows `faster-whisper` to transcribe long videos much faster.)*

---

## Quick Start (Web Studio & Backend)

```bash
# 1. Create and activate virtual environment
python -m venv venv
# Windows:
venv\Scripts\activate
# Linux/macOS:
# source venv/bin/activate

# 2. Install Python dependencies
pip install -r requirements.txt

# 3. Start the AI backend & Web UI
uvicorn backend.main:app --host 0.0.0.0 --port 8000
```

Open **`http://localhost:8000`** in your browser.  
On Windows, you can also double-click **`start_windows.bat`**.

---

## Getting the Android `.apk` (No Android Studio Required)

This repository includes a **GitHub Actions** workflow (`.github/workflows/build_apk.yml`) that builds the Android APK automatically in the cloud:

1. Push this repository to GitHub (`main` or `master` branch).
2. Go to the **Actions** tab → open the latest **Build OmniDub Android APK** run.
3. Download the **`omnidub-android-apks`** artifact and install **`app-arm64-v8a-release.apk`** on your Android device.

### Connecting Android to Your PC Backend
1. Start `start_windows.bat` (or `uvicorn backend.main:app --host 0.0.0.0 --port 8000`) on your PC.
2. Find your PC's local Wi-Fi IP (`ipconfig` on Windows, e.g. `192.168.1.25`).
3. Open **OmniDub Studio** on Android, tap the **Server Settings** icon in the top-right, and enter `http://<YOUR_PC_IP>:8000`.

---

## Building Locally (Windows `.exe` & Android `.apk`)

Requires **Flutter SDK** (plus Visual Studio C++ Desktop Tools & NuGet CLI for Windows, and Android SDK for Android):

```powershell
# Runs setup, pytest E2E checks, and builds both Windows EXE & Android APK
.\build_all.ps1
```

Outputs:
- **Windows EXE:** `omnidub_app\build\windows\x64\runner\Release\omnidub_app.exe`
- **Android APK:** `omnidub_app\build\app\outputs\flutter-apk\app-arm64-v8a-release.apk`

---

## Running Automated Tests

Verify YouTube extraction, direct web video detection, multi-language TTS synthesis, and end-to-end dubbing:

```bash
pytest -v -s tests/test_e2e_real_videos.py
```

---

## Notes & Troubleshooting

- **YouTube age-restricted / bot-checked videos:** Place a Netscape-format `cookies.txt` file at `data/cookies.txt` and restart/run a job.
- **DRM-protected platforms:** Paid streaming services using DRM (e.g., Netflix, Prime Video) cannot be downloaded or dubbed.
- **Facial Lip-Sync:** Enable **AI Video Lip-Sync** in the options and point it to a local [Wav2Lip](https://github.com/Rudrabha/Wav2Lip) folder or an external Lip-Sync webhook URL. Without an external lip-sync backend, OmniDub performs full AI audio dubbing, background audio ducking, and subtitle video dubbing.
