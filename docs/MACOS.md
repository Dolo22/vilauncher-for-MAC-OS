# VILauncher on macOS

VILauncher builds and runs the same way on Windows and macOS. This page covers what differs: Gatekeeper, signatures, the updater's install rules and the folders.

## Requirements

- macOS 13 (Ventura) or later, Apple silicon or Intel. Release builds are one universal app.
- Xcode Command Line Tools for building projects: `xcode-select --install`. The launcher detects them and can start Apple's installer for you.
- Rust (rustup) and Git, found on the login shell's `PATH`. A GUI app started from Finder inherits only `/usr/bin:/bin:/usr/sbin:/sbin`; VILauncher resolves your shell's `PATH` first and adds `~/.cargo/bin`, `/opt/homebrew/bin` and `/usr/local/bin`, so installs from rustup and Homebrew are found.

## Gatekeeper

macOS stops an unsigned or unnotarized app that was downloaded. There are three cases.

**A notarized release** (built with the Apple secrets set in CI) opens normally: `spctl --assess --type execute --verbose=4 VILauncher.app` reports `source=Notarized Developer ID`.

**An unsigned release, first start.** macOS says the developer cannot be verified:

1. System Settings → Privacy & Security → scroll down → **Open Anyway**, then confirm.
2. Or, in Terminal: `xattr -dr com.apple.quarantine /Applications/VILauncher.app`

Check `codesign --verify --deep --strict /Applications/VILauncher.app` returns without output and `codesign -dv` names an ad-hoc or Developer ID signature.

**A build of a game project.** The launcher clears the quarantine flag on binaries it extracts and offers **Fix and verify** when one is blocked. `Bad CPU type in executable` means the build is for the other processor, not a quarantine problem.

## Verifying a download

Releases publish a SHA-256 for the `.dmg` and for the updater's `.app.tar.gz`. Compare before opening:

```sh
shasum -a 256 ~/Downloads/VILauncher_1.0.1_universal.dmg
```

The digest must equal the one on the release page. The launcher's own updater also checks the SHA-256 GitHub records for the asset before it touches the installed bundle.

A signed release can be checked with `codesign -dv --verbose=4 VILauncher.app` (the Team ID is the signer's) and `spctl --assess --type execute VILauncher.app`.

## The updater on macOS

- The release asset is `VILauncher-macos.app.tar.gz` (a universal app). Its SHA-256 is verified twice: when downloaded and again before the swap.
- The archive is unpacked into a staging folder next to the running app, its program is checked, and only then is the old bundle moved aside and the new one renamed in. A failure puts the old bundle back.
- Installed in a writable folder, the swap needs no prompt. In a read-only place (a mounted `.dmg`, `/Applications` owned by another user) macOS asks for an administrator through `osascript`; if that is refused, the new bundle stays where it was staged and the launcher names the path to move yourself.
- Saves live in `data` under the Application Support folder and are never touched by an update.

## Folders

| Path | Holds |
| --- | --- |
| `~/Library/Application Support/VILauncher` | Repos, builds, shader caches, saves and profiles (`data`), previous builds, patches, logs |
| `~/Library/Application Support/VILauncher/settings.json` | Settings |

The install folder can be changed in Settings. Saves are never cleared by an update, a rollback or a cache clear.

## Entitlements

`src-tauri/Entitlements.plist` is used for the hardened runtime:

- `com.apple.security.cs.disable-library-validation` — the launcher starts programs it did not build (game builds, a Homebrew `git`), which carry no matching Team ID.
- `com.apple.security.cs.allow-jit` and `...allow-unsigned-executable-memory` — game builds and JIT-based tooling map executable pages.
- `com.apple.security.network.client` — cloning projects and checking for updates.

## Signing and notarizing in CI

Set these repository secrets to produce a signed, notarized release:

| Secret | Value |
| --- | --- |
| `APPLE_CERTIFICATE` | base64 of a Developer ID Application `.p12` |
| `APPLE_CERTIFICATE_PASSWORD` | its password |
| `APPLE_SIGNING_IDENTITY` | e.g. `Developer ID Application: Name (TEAMID)` |
| `APPLE_ID` | the Apple ID for notarization |
| `APPLE_PASSWORD` | an app-specific password for it |
| `APPLE_TEAM_ID` | the Team ID |

Without them the build still runs and produces an ad-hoc signed, unnotarized app; forks and pull requests therefore keep working.

## If something is blocked

[docs/FALSE-POSITIVES.md](FALSE-POSITIVES.md) covers engines that flag the launcher itself. A blocked game build is handled by Fix and verify, or by `xattr -dr com.apple.quarantine <path>` on the build's program.
