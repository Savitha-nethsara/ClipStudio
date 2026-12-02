# ClipStudio — Standalone Encrypted Windows Deployment

This repository/folder contains the **separate deployable package** of ClipStudio, kept cleanly isolated from the development workspace.

## Security & File Encryption
- **Encrypted Core Logic (`_internal/vaults/core.vault`)**: Application Python modules are compiled and encrypted with **AES-256-GCM** (`CSVLT001`) and decrypted only in memory at runtime. No plaintext `backend/*.py` files are included.
- **Encrypted UI & Presets (`_internal/vaults/assets.vault`)**: All `frontend/` HTML/CSS/JS assets and `presets/` definitions are encrypted with **AES-256-GCM** and served strictly from RAM.
- **Local Secret Protection**: Saved AI API keys in `settings.json` are encrypted using **Windows DPAPI** (`CryptProtectData`).
- **Clean State**: Zero personal projects, exports, logs, cookies, or API keys are included.

## Running on Another Windows Computer
1. Download **`ClipStudio-Win64-Portable.zip`** from **GitHub Releases** (or copy `ClipStudio_App/`).
2. Extract anywhere on Windows 10 or Windows 11 (64-bit).
3. Double-click **`ClipStudio.exe`** (or `Start ClipStudio.bat`).
4. Bundled `ffmpeg.exe`, `ffprobe.exe`, and `deno.exe` live inside `_internal/tools/` — no PATH setup or WinGet install required.

## Uploading to GitHub
> Why GitHub Releases for the ZIP? `_internal/torch/lib/torch_cpu.dll` (~295 MB), `ffmpeg.exe` (~160 MB), and `ffprobe.exe` (~160 MB) exceed GitHub's 100 MB per-file Git commit limit.

1. Create a new GitHub repository and upload the root files (`README.md`, `.gitignore`, `.gitattributes`, `GitHub_Release/SHA256SUMS.txt`).
2. Go to **Releases -> Draft a new release** on GitHub.
3. Drag & drop **`GitHub_Release/ClipStudio-Win64-Portable.zip`** into the release assets and publish.
