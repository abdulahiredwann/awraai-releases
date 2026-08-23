# AwraAI — desktop releases

Public download host for the AwraAI desktop app. **No installers are
committed to this repository** — they are attached to each GitHub Release,
so git history stays small and the 100 MB file limit never applies.

## Download links used by awraai.com

These always point at the newest release, so the website never needs
editing when a new version ships:

| Platform | URL |
| --- | --- |
| macOS (Apple Silicon) | `https://github.com/abdulahiredwann/awraai-releases/releases/latest/download/AwraAI-mac-arm64.dmg` |
| Windows | `https://github.com/abdulahiredwann/awraai-releases/releases/latest/download/AwraAI-win-x64.exe` |
| Linux (AppImage) | `https://github.com/abdulahiredwann/awraai-releases/releases/latest/download/AwraAI-linux-x64.AppImage` |
| Linux (Debian/Ubuntu) | `https://github.com/abdulahiredwann/awraai-releases/releases/latest/download/AwraAI-linux-x64.deb` |

A specific version stays reachable too:
`.../releases/download/v0.1.0/AwraAI-mac-arm64.dmg`

## Publishing a new version

1. Build the installers in the main repo (`saas/frontend` → `release/`).
2. Rename them to the **exact fixed names** in the table above — the
   `latest` links only work if filenames never change between releases.
3. Create a release: tag `v<version>`, then upload the files as assets.
4. Nothing to commit. The website picks up the new build automatically.

## Install notes

The macOS and Windows builds are currently **unsigned**, so both systems
show a security warning on first open. See the release notes for the
steps users need to follow.
