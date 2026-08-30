# Contributing to ClipVault

Thanks for helping make ClipVault the best free video downloader! 💙

## Ways to help

- ⭐ **Star the repo** and share it — it's the easiest way to help others find ClipVault.
- 🐛 **Report bugs** with the [bug report form](https://github.com/quakeraikagearm/clipvault-video-downloader-video-downloader/issues/new?template=bug_report.yml). Include the link that fails (if it's public), your OS and the log from *Settings → Diagnostics → Copy log*.
- 💡 **Suggest features** with the [feature request form](https://github.com/quakeraikagearm/clipvault-video-downloader-video-downloader/issues/new?template=feature_request.yml).
- 🌍 **Translate** the app — strings live in `src/locales/*.json`.
- 🧑‍💻 **Send a pull request** — look for [`good first issue`](https://github.com/quakeraikagearm/clipvault-video-downloader-video-downloader/labels/good%20first%20issue).

## Development setup

```bash
# prerequisites: Node.js 20+, pnpm 9+, Rust stable, platform build tools for Tauri 2
git clone https://github.com/quakeraikagearm/clipvault-video-downloader-video-downloader.git
cd clipvault
pnpm install
pnpm tauri dev
```

Useful scripts:

| Command | What it does |
|---|---|
| `pnpm tauri dev` | Run the app with hot reload |
| `pnpm lint` / `pnpm format` | ESLint + Prettier |
| `cargo test` | Rust core tests |
| `pnpm test` | UI unit tests |
| `pnpm tauri build` | Production build for your OS |

## Design

UI designs, the design system and all README assets live in [``](). See [`design notes`](design notes).
Regenerate screenshots and GIFs with:

```bash
pip install playwright && python -m playwright install chromium   # once; ffmpeg must be on PATH
python render.py .
```

## Pull request checklist

- One logical change per PR; link the issue it closes.
- Follow [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `docs:` …).
- Add or update tests where it makes sense.
- Update `CHANGELOG.md` under **Unreleased**.
- UI changes: attach a before/after screenshot.

## Legal note

ClipVault must stay a neutral tool. We don't accept contributions whose primary purpose is bypassing DRM or paywalls.

By contributing you agree that your contributions are licensed under the [MIT License](LICENSE).
