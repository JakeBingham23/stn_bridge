# STN Bridge — Bingham Lab

> Intercepts Fire TV's YouTube button and redirects to SmartTubeNext.

Built for the Toshiba C350 (Fire OS 7) in the Bingham household.  
Works on any Fire TV or Android TV device running SmartTubeNext.

---

## What it does

When someone presses the blue microphone button and says "YouTube",  
or any app tries to open a YouTube link, this silently redirects to SmartTubeNext.

```
Blue button → "YouTube" → STN Bridge → SmartTubeNext ✅
YouTube link in any app  → STN Bridge → SmartTubeNext ✅
youtu.be short link      → STN Bridge → SmartTubeNext ✅
```

---

## Install

### Option 1 — Download pre-built APK (easiest)

1. Go to [Releases](https://github.com/JakeBingham23/stn-bridge/releases/latest)
2. Download `stn-bridge-debug.apk`
3. Sideload via Downloader app on Fire TV using the direct GitHub release URL

### Option 2 — Build from source

```bash
git clone https://github.com/JakeBingham23/stn-bridge
cd stn-bridge
./gradlew assembleDebug
# APK at: app/build/outputs/apk/debug/app-debug.apk
```

---

## Requirements

- SmartTubeNext must be installed first
- Fire TV with developer mode + unknown sources enabled
- Android 5.1+ (Fire OS 5+)

---

## How it works

A zero-UI Android app that registers as a handler for:
- `https://youtube.com` URLs
- `https://youtu.be` URLs  
- `vnd.youtube://` deep links
- YouTube voice search intents

Android's intent system routes all of these through this app,  
which immediately forwards them to SmartTubeNext with the original URI intact.  
The app has no launcher icon and no UI — it's invisible.

---

## Part of the Bingham Homelab

- [homelab-stack](https://github.com/JakeBingham23/homelab-stack) — Docker services
- [homelab-agents](https://github.com/JakeBingham23/homelab-agents) — AI agent tiers
- **stn-bridge** — Fire TV YouTube redirect ← you are here

---

*Built because kutt.it went to auction for €720. 😄*
