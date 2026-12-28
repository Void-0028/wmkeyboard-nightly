# WM Keyboard Nightly (arm64-v8a)

Automated daily releases of the latest usable **WM Keyboard** (`wasi-master/wmkeyboard`) English (`standard-en`) build for `arm64-v8a` Android devices.

## How it works

- Runs daily at **00:00 UTC (05:30 IST)** via GitHub Actions (and can be triggered manually from the **Actions** tab).
- Checks the latest successful `ci.yml` run on `main` in `wasi-master/wmkeyboard` for a non-expired `apk-standard-en-debug` artifact.
- Skips if a release for that commit SHA already exists (never overwrites or duplicates releases).
- Downloads the artifact (via `GH_PAT` if configured, or `nightly.link` automatically if not), extracts the `arm64-v8a` APK, and publishes a new GitHub Release tagged `nightly-YYYY.MM.DD-<short_sha>`.

## Setup

1. Create a new GitHub repository (e.g. `wmkeyboard-nightly`).
2. Push this directory to that repository:
   ```bash
   git init
   git add .
   git commit -m "feat: add daily WM Keyboard arm64 release workflow"
   git branch -M main
   git remote add origin https://github.com/<your-username>/wmkeyboard-nightly.git
   git push -u origin main
   ```
3. *(Optional, recommended)* Add a repository secret named `GH_PAT` (a GitHub Personal Access Token with `public_repo` read access) under **Settings → Secrets and variables → Actions** so downloads go directly through the GitHub API instead of `nightly.link`.
4. Go to the **Actions** tab → **Daily WM Keyboard Release** → **Run workflow** to publish your first release immediately.
