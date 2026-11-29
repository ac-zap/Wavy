<div align="center">

<img src="./assets/wavy-banner.png" alt="Wavy — Ta musique, en vagues." width="100%" />

# Wavy

**A fast, lightweight, translucent-glass desktop music player for Windows, macOS, and Linux.**

[![Platform](https://img.shields.io/badge/platform-Windows%20%7C%20macOS%20%7C%20Linux-0a0c0a?style=flat-square)](#download)
[![Core](https://img.shields.io/badge/core-100%25%20Rust-c8f7be?style=flat-square&labelColor=0a0c0a)](#features)
[![Releases](https://img.shields.io/github/v/release/ac-zap/Monarch-Music?style=flat-square&color=c8f7be&labelColor=0a0c0a&label=Download)](https://github.com/ac-zap/Monarch-Music/releases)

*Mint green & obsidian glass. Cover-driven ambient visuals. Zero bloat. 100% Rust core.*

<br />

<img src="./assets/hero-preview.png" alt="Wavy Desktop Interface" width="100%" />

</div>

---

## What is Wavy?

**Wavy** is a native desktop music player engineered from the ground up with a **100% Rust** audio and library core. Designed around translucent glass surfaces, a mint-green & obsidian aesthetic, and cover-driven dynamic backdrops, it delivers instant local search, studio-grade DSP, and synchronized word-level lyrics.

---

## Key Features

### Real-Time Audio Engine (Rust)
- **Bit-accurate Decoding**: Supports **MP3, FLAC, AAC/M4A, OGG/Vorbis, Opus, and WAV** via `symphonia` with a lock-free, zero-allocation real-time output thread (`cpal`).
- **Gapless Playback & Crossfade**: Seamless transitions between tracks with configurable crossfade and EBU R128 / ReplayGain loudness normalization.
- **10-Band Graphic Equalizer**: Precision biquad peaking filters (`32 Hz` – `16 kHz`) with automatic anti-clipping preamp, **24 built-in presets** (*Enhance, Genres, Accents*), and custom user presets.
- **Speed, Pitch & Reverb**: Independent `0.5x – 2.0x` tempo and semitone pitch shifting with **Key Lock**, vinyl-style **Link Speed to Pitch**, presets (*Normal, Speed Up, Slowed, Nightcore*), and a 4-channel Householder FDN stereo **Reverb**.

<div align="center">
  <img src="./assets/audio-dsp.png" alt="10-Band Equalizer and Speed/Pitch DSP" width="90%" />
</div>

### Immersive Fullscreen Player & Word-Level Lyrics
- **Cover-Driven WebGL2 Shader**: Fluid animated background driven in real time by the album artwork's color palette and a 60 fps FFT/RMS audio spectrum.
- **3 Visual Quality Modes**: Choose between **All effects**, **Balanced**, and **Lite** — automatically pauses animations when the window is hidden.
- **Canvas Synced Lyrics**: Smooth word-by-word and syllable-by-syllable scrolling lyrics supporting **LRC, Enhanced LRC, TTML, Musixmatch Richsync, embedded tags, and LRCLIB**, with blurred edge fog, instrumental indicators, and live offset adjustment.

<div align="center">
  <img src="./assets/fullscreen-lyrics.png" alt="Fullscreen Player with Synced Lyrics" width="90%" />
</div>

### Instant Library & Pluggable Sources
- **Instant Local Search**: Powered by SQLite WAL + FTS5 (`< 50 ms` across 100,000+ tracks) with parallel drag-and-drop importing anywhere in the window.
- **Offline-First & Private**: 100% usable without an account. Configurable LRU audio cache, local artwork thumbnails, and zero forced telemetry.
- **Pluggable Sources & Magic Link**: Connect **Local Files**, **Subsonic / Navidrome / Jellyfin**, **Internet Archive**, **Jamendo**, and **MusicBrainz**, or paste links from Spotify, Apple Music, Deezer, SoundCloud, and YouTube to import playlists cleanly.
- **Desktop Integrations**: Global & local keyboard shortcuts, floating mini-player overlay, Discord Rich Presence, OS media keys (SMTC / MPRIS / MediaRemote), and `wavy://` deep links.

---

## Download

Installers for **Windows (`.exe` / `.msi`)**, **macOS (`.dmg`)**, and **Linux (`.AppImage` / `.deb`)** will be published in the **[Releases](https://github.com/ac-zap/Monarch-Music/releases)** section.

> **Note**: This repository hosts the public showcase, documentation, and official release installers for **Wavy**.
