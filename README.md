<h1 align="center">Sentinel Vault</h1>
<p align="center">A native macOS app locker that gates individual applications behind on-device face recognition, Touch ID, or a password.</p>

<p align="center">
  <img src="https://img.shields.io/github/stars/enilbuho/sentinel-vault?style=social" alt="GitHub stars"/>
  <img src="https://img.shields.io/github/last-commit/enilbuho/sentinel-vault" alt="Last commit"/>
  <img src="https://img.shields.io/github/issues/enilbuho/sentinel-vault" alt="Open issues"/>
  <img src="https://img.shields.io/github/languages/top/enilbuho/sentinel-vault" alt="Top language: Swift"/>
</p>

## Introduction

Sentinel Vault is a mirror of [FaceGate](#provenance-and-credits), an open-source macOS app locker written in Swift and SwiftUI. It lets you lock sensitive applications so they cannot be opened until you authenticate with your face, Touch ID, or a password. All processing happens on your Mac, and the app does not send your data anywhere.

macOS does not natively restrict individual applications. This project adds that capability and uses on-device face embeddings, running on the Apple Neural Engine, as one of the unlock methods.

The app bundle inside this repository is named `FaceGate`, and this README describes that application.

## Table of Contents

- [Introduction](#introduction)
- [What It Does](#what-it-does)
- [Features](#features)
- [Requirements](#requirements)
- [Quick Start and Installation](#quick-start-and-installation)
- [Usage](#usage)
- [Configuration](#configuration)
- [Security and Privacy](#security-and-privacy)
- [Project Structure](#project-structure)
- [Development](#development)
- [Contributing](#contributing)
- [License](#license)
- [Provenance and Credits](#provenance-and-credits)

## What It Does

Sentinel Vault runs as a menu bar agent. When a locked application is launched, the app intercepts the launch and keeps the application inaccessible until the user passes one of the configured authentication methods:

1. **FaceUnlock** through the on-device face recognition pipeline, with a head-pose liveness challenge.
2. **Touch ID**, when the Mac supports it.
3. **Password**, stored as a hash in the macOS Keychain.

Once authenticated, an application stays unlocked for a session duration you configure per app.

## Features

- **App locking.** Lock any installed app. Launches are intercepted in real time and access is blocked until authentication succeeds.
- **On-device face recognition.** A software face-embedding pipeline runs locally via the Apple Neural Engine. No cloud service is involved.
- **Multi-face enrollment.** Enroll up to 3 different faces or alternate looks.
- **External camera support.** Use an external USB webcam instead of the built-in camera.
- **Liveness detection.** Head-pose challenges (turn left, turn right, tilt) help resist photo and video spoofing.
- **Touch ID.** Integrates with macOS Touch ID.
- **Password.** An encrypted PIN is stored in the macOS Keychain.
- **Per-app session timers.** Set an unlock duration per app. Timers can count from the last unlock or from when the app loses focus. "Keep Unlocked Indefinitely" and "Lock immediately" are also available.
- **Lock on sleep.** All apps lock when the Mac sleeps or the screen locks.
- **Uninstall protection.** The app bundle is made immutable, and uninstalling requires administrator privileges.
- **Scheduled lock and unlock.** Time-based auto-lock and auto-unlock windows.
- **FaceUnlock schedule.** Disable face recognition during set hours (for example, in dark conditions or in public) so authentication falls back to Touch ID or password.
- **Auto-optimization.** Optionally raises display brightness and triggers Center Stage to improve face detection.
- **Adjustable sensitivity.** Tune the face similarity threshold to balance convenience and security.
- **Menu bar control.** See locked and unlocked apps and lock them from the menu bar popup.
- **Protected operations.** Authentication is required to quit the app or change settings.
- **Emergency kill hotkey.** A global keyboard shortcut terminates the app immediately.
- **Menu bar agent.** Runs without a Dock icon.

## Requirements

- macOS 14.0 (Sonoma) or later
- Swift 5.9 or later (for building from source)
- A built-in or external camera (for face unlock)
- A Touch ID-capable Mac (optional, for the Touch ID fallback)

## Quick Start and Installation

### Option 1: Install script (recommended)

The `install.sh` script in this repository fetches the latest release, installs the app to `/Applications`, and removes the Gatekeeper quarantine flag.

```bash
git clone https://github.com/enilbuho/sentinel-vault.git
cd sentinel-vault
bash install.sh
```

### Option 2: Manual install from a release

> [!IMPORTANT]
> The app is not Apple-notarized, so double-clicking the downloaded app will not open it. Remove the quarantine attribute first.

1. Download the latest `.dmg` from the [Releases](https://github.com/enilbuho/sentinel-vault/releases) page.
2. Mount the DMG and drag `FaceGate.app` into `/Applications`.
3. Remove the quarantine attribute:

   ```bash
   xattr -cr /Applications/FaceGate.app
   ```

4. Launch FaceGate from `/Applications`.

## Usage

After launching, complete the setup flow (see `FaceGate/UI/SetupView.swift`) to:

1. Grant camera access and enroll one to three faces.
2. Set a password, which is stored in the Keychain.
3. Choose which installed applications to lock.

Typical day-to-day use:

```bash
# Build and run from source in Xcode, or launch the installed app
open /Applications/FaceGate.app

# Clear the quarantine flag again after an update, if macOS blocks the app
xattr -cr /Applications/FaceGate.app
```

Locked apps prompt for authentication when launched. Lock or unlock apps directly from the menu bar popup. Use the emergency kill hotkey to terminate the app immediately if needed.

## Configuration

FaceGate is configured from its Settings window; there is no separate configuration file to edit.

| Setting | Default | Notes |
| --- | --- | --- |
| Face similarity threshold | 0.65 | Raise for stricter matching, lower for more convenience. |
| Enrolled faces | Up to 3 | Enroll alternate looks from the enrollment view. |
| Session timer per app | Configurable | Count from last unlock or from focus loss. |
| FaceUnlock schedule | Off | Hours during which face recognition is disabled. |
| Camera | Built-in | An external USB webcam can be selected instead. |

## Security and Privacy

FaceGate is a convenience layer against casual physical access. It is not designed to resist targeted attacks using high-fidelity spoofing, and the built-in 2D FaceTime camera has no depth sensing.

- Face embeddings are encrypted with AES-256-GCM and stored locally.
- Encryption keys are held in the macOS Keychain.
- Passwords are hashed with SHA-256 using a random 32-byte salt, stored in the Keychain.
- Zero telemetry. The app makes no network requests except a daily Sparkle update check.
- Face unlock sensitivity is configurable (default similarity threshold: 0.65).

To report a vulnerability, see [SECURITY.md](SECURITY.md).

## Project Structure

The Swift sources are grouped by responsibility. Several directories contain their own `README.md`.

<details>
<summary>Show the directory layout</summary>

```text
.
├── FaceGate/
│   ├── App/              # App entry point and AppDelegate
│   ├── Auth/             # Authentication manager, password and Touch ID auth
│   ├── Core/             # App locking, monitoring, scheduling, sessions, hotkey
│   ├── FaceAuth/         # Camera, detection, embedding, matching, enrollment
│   ├── ML/               # FaceEmbedding.mlmodelc Core ML model
│   ├── Models/           # AuthMethod, FaceEnrollment, LockedApp
│   ├── Resources/        # Assets, Info.plist
│   ├── UI/               # SwiftUI views and components
│   └── Utilities/        # Constants, crypto, Keychain, vector math, app scanner
├── non-app-assets/       # Screenshots, banner, demo video (not part of the app)
├── releases/             # Sparkle appcast, public key, release notes
├── install.sh            # Automatic installer
├── project.yml           # XcodeGen project definition
├── Makefile
├── FaceGate.entitlements
└── LICENSE
```

</details>

## Development

Requirements: Xcode and Homebrew.

```bash
git clone https://github.com/enilbuho/sentinel-vault.git
cd sentinel-vault
brew install xcodegen
xcodegen generate
open FaceGate.xcodeproj
```

Build with `Cmd+B` and run with `Cmd+R`. You will likely need to update the signing configuration to use your own development team.

The Xcode project is generated from `project.yml`. Regenerate it with `xcodegen generate` after changing that file, and do not rely on hand edits to `FaceGate.xcodeproj`.

## Contributing

1. Fork the repository on GitHub, then clone your fork:

   ```bash
   git clone https://github.com/<your-username>/sentinel-vault.git
   cd sentinel-vault
   ```

2. Create a feature branch:

   ```bash
   git checkout -b feature/short-description
   ```

3. Make your changes, regenerate the project if you touched `project.yml`, and confirm the app builds:

   ```bash
   xcodegen generate
   xcodebuild -project FaceGate.xcodeproj -scheme FaceGate build
   ```

4. Commit and push:

   ```bash
   git add -A
   git commit -m "Describe your change"
   git push -u origin feature/short-description
   ```

5. Open a pull request against `main` on GitHub.

Please keep changes focused, and do not weaken the authentication, Keychain, or encryption paths without a clear explanation in the pull request.

## License

This project is released under the MIT License. See [LICENSE](LICENSE).

## Provenance and Credits

Sentinel Vault mirrors **FaceGate** by **Dweep Desai** (dweep-desai/FaceGate-Mac), an open-source macOS app locker. The application code, documentation, and assets in this repository originate from that upstream project and are distributed under its MIT License.

The commit history in this repository has been re-authored to the owner of this repository, enilbuho, and does not reflect the original upstream commit history. Please refer to the upstream project for its original development history and contributor credits.

<!-- opensourceads:start -->
<a href="https://opensourceads.com/go/enilbuho/sentinel-vault"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/enilbuho/sentinel-vault/card.svg?theme=light&part=stats&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/enilbuho/sentinel-vault/card.svg?theme=light&part=stats&layout=wide&strip=1" width="100%"><img align="top" width="70.93%" alt="enilbuho/sentinel-vault star, fork and clone history" src="https://opensourceads.com/api/widget/enilbuho/sentinel-vault/card.svg?theme=light&part=stats&layout=side&strip=1"></picture></a><a href="https://opensourceads.com/go/enilbuho/sentinel-vault"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/enilbuho/sentinel-vault/card.svg?theme=light&part=ad&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/enilbuho/sentinel-vault/card.svg?theme=light&part=ad&layout=wide&strip=1" width="100%"><img align="top" width="29.06%" alt="enilbuho/sentinel-vault sponsor" src="https://opensourceads.com/api/widget/enilbuho/sentinel-vault/card.svg?theme=light&part=ad&layout=side&strip=1"></picture></a><a href="https://opensourceads.com"><picture><source media="(max-width: 1011px)" srcset="https://opensourceads.com/api/widget/enilbuho/sentinel-vault/card.svg?theme=light&part=footer&layout=mobile&strip=1" width="480"><source media="(max-width: 1199px)" srcset="https://opensourceads.com/api/widget/enilbuho/sentinel-vault/card.svg?theme=light&part=footer&layout=wide&strip=1" width="100%"><img align="top" width="100%" alt="Powered by OpenSourceAds" src="https://opensourceads.com/api/widget/enilbuho/sentinel-vault/card.svg?theme=light&part=footer&layout=side&strip=1"></picture></a>
<!-- opensourceads:end -->
