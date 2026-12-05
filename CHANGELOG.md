# Changelog

All notable changes to ClipVault are documented here.
The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and this project adheres to [Semantic Versioning](https://semver.org/).

## [Unreleased]

## 1.1.0 — 05 December 2026

A maintenance release.

### Fixes

- Playlist queue keeps manual reorder after a resume
- MP3 cover art fetches for private videos with your login

## [1.0.0] — 2026-11-25

First public release of ClipVault — the free, open-source video downloader.

### Added
- **Paste-and-go** download screen with clipboard link detection.
- Support for **1000+ sites** through the bundled yt-dlp-based engine (YouTube, TikTok, Instagram, X, Twitch, VK, Reddit, Vimeo, SoundCloud, Facebook, Bilibili…).
- Video up to **8K / HDR / 60 fps** with AV1, VP9, H.264 and HEVC; MP4, MKV and WEBM containers.
- **TikTok downloads without watermark**.
- **Audio extraction** to MP3 320, FLAC, M4A, OPUS and WAV with cover art, ID3 tags and chapter splitting.
- **Playlists & channels** in bulk with "skip already downloaded".
- **Subscriptions** — automatic background download of new uploads.
- **Smart Trim** — download only a section of a video, with on-device AI chapter and highlight detection.
- **Subtitles** — download, auto-translate and burn-in.
- **Turbo engine** — 16 parallel connections per file, queue, pause/resume, auto-retry and speed limiter.
- **Browser extension** for Chrome, Firefox, Edge, Brave and Opera.
- Built-in **converter**.
- Installers for Windows (exe, portable, winget, Scoop, Chocolatey), macOS (dmg, Homebrew) and Linux (AppImage, deb, rpm, Flatpak, AUR).

[Unreleased]: https://github.com/quakeraikagearm/clipvault-video-downloader/compare/v1.0.0...HEAD
[1.0.0]: https://github.com/quakeraikagearm/clipvault-video-downloader/releases/tag/v1.0.0
