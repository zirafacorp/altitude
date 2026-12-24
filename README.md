# Altitude

**Altitude** is an Android app that shows your live altitude, location name, and coordinates—and lets you capture photos stamped with that location info on Android phones and Android Auto.

---

## Download Latest APK

- **[Download altitude-latest.apk](https://github.com/zirafacorp/altitude/releases/latest/download/altitude-latest.apk)** — always points to the newest signed release
- **Current version:** `2026.12241522` (~3.5 MB, Phone + Android Auto, Android 7.0+ / API 24+)

> Targets Android API 37 · Package ID: `com.zirafa.altitude`

---

## Core Features (Phone)

- **Live altitude tracking**
  - Displays your current altitude with tabular numerals for steady, easy reading.
  - Shows your resolved place name (city/region/country) and formatted latitude/longitude coordinates.
  - Automatically defaults to **meters (`m`)** or **feet (`ft`)** based on your Android device's measurement/region settings.
- **Floating overlay ("Show over other apps")**
  - Keeps live altitude, location name, and coordinates visible on top of other apps.
  - Runs with a persistent notification that lets you stop the overlay at any time.
  - Syncs automatically with your chosen unit (`m` / `ft`).
- **Camera with altitude stamp ("Take a photo with altitude stamp")**
  - Built-in multi-camera support: switch between **front**, **ultrawide**, **wide**, **telephoto**, and **external** cameras available on your phone.
  - Includes fallback **`4× Tele`** zoom support on multi-camera phones (such as Samsung Galaxy S20 Ultra) that restrict direct third-party access to the periscope lens.
  - Opens the **front camera** by default (you can switch lenses at any time).
  - **Uncropped native lens ratio:** both the live preview and the saved photo match each lens's original sensor aspect ratio with no cropping.
  - **Top-right adaptive watermark:** stamps altitude, full wrapped location name, coordinates, and the circular app icon on the photo.
  - Watermark text automatically picks **white text with dark drop shadow** on dark backgrounds or **dark text with light drop shadow** on bright backgrounds (no background pill).
  - Live watermark preview sits inside the top-right corner of the actual uncropped preview frame.
  - Quick **Retake / Save / Share** review screen after each shot; saved photos go to `Pictures/Altitude`.
  - Front-camera selfies are mirrored naturally while keeping the watermark upright and readable.
  - Shows a **warning-only** popup when tilted sideways while Android Auto-rotate is off.
  - Supports **left- or right-handed** shutter button placement in landscape mode.
  - Built-in flash toggle (`Off` / `Auto` / `On`) when the active lens has a flash unit.
- **Automatic in-app updates**
  - Checks GitHub Releases on startup for a newer phone version.
  - Prompts before downloading; shows live download progress and triggers the Android update installer automatically.
  - Attempts to relaunch the app automatically once the update finishes (with a tap-to-open notification fallback).
- **Settings menu & About**
  - Top-right overflow menu (`⋮`) with aligned segmented choice pills:
    - **Unit:** `m` | `ft` (persisted across main screen, camera watermark, and floating overlay).
    - **Shutter button side:** `L` | `R` (persisted; right-aligned by default in landscape).
  - **About** popup displaying the app logo, name, and version number (`YYYY.MMDDHHMM` build timestamp format).

---

## Android Auto (Bundled)

- Included inside `altitude-latest.apk`:
  - Shows current location info (altitude, location name, coordinates).
  - Discovers **nearby high-altitude places** (mountain passes, viewpoints, and peaks) with elevation, distance, and category.
  - One-tap **Navigate** launch to your preferred navigation app.

---

## Installation

- Download **`altitude-latest.apk`** (or grab the latest build from **Releases**) to your Android phone.
- Tap the downloaded APK and allow **"Install unknown apps"** if prompted.
- Grant **Location** permission on first launch.
- Grant **Camera** permission when you tap **Take a photo with altitude stamp**.
- Grant **Display over other apps** permission if you use **Show over other apps**.

---

## Permissions Used

- **Location (`FINE` / `COARSE`)** — measure current altitude and coordinates.
- **Internet** — look up location names, nearby places on Android Auto, and check for app updates.
- **Camera** — capture photos inside the app with the altitude stamp.
- **Display over other apps (`SYSTEM_ALERT_WINDOW`)** — show the optional floating altitude window.
- **Foreground service (location) & notifications** — keep the optional overlay active and notify when updates finish.
- **Install unknown apps (`REQUEST_INSTALL_PACKAGES`)** — allow user-approved in-app updates from GitHub Releases.
- **Storage (`WRITE_EXTERNAL_STORAGE`, Android 9 and older only)** — save stamped photos to `Pictures/Altitude` on legacy Android versions.

---

## Requirements

- **OS:** Android 7.0 (API 24) or newer
- **Target SDK:** Android API 37
- **Hardware:** Camera is optional