# Security Policy

## Supported versions

| Version | Supported |
|---|---|
| 1.x (latest) | ✅ |
| < 1.0 | ❌ |

## Reporting a vulnerability

Please **do not** open a public issue for security problems.
Use [GitHub private vulnerability reporting](https://github.com/quakeraikagearm/clipvault-video-downloader-video-downloader/security/advisories/new) instead.

We aim to acknowledge reports within **72 hours** and ship a fix for confirmed issues as quickly as possible. We're happy to credit reporters in the release notes.

## Verifying downloads

Every release is built by GitHub Actions from this repository. Each release page lists SHA-256 checksums (`SHA256SUMS.txt`):

```bash
# Windows (PowerShell)
Get-FileHash .\ClipVault-Setup-1.0.0-x64.exe -Algorithm SHA256
# macOS / Linux
shasum -a 256 ClipVault-1.0.0-universal.dmg
```

Only download ClipVault from the [official releases page](https://github.com/quakeraikagearm/clipvault-video-downloader-video-downloader/releases) or the package managers listed in the README. Third-party "ClipVault" download sites are not affiliated with this project.
