# CLAUDE.md — context for this Ice fork

Personal fork of [jordanbaird/Ice](https://github.com/jordanbaird/Ice) (menu bar
manager, GPL-3.0, Swift) maintained by **Frederic Abraham** (`FAbrahamDev`).
The only reason this fork exists is **one crash fix** — see below. Treat
upstream as the source of truth for everything else.

## Why this fork exists
On **macOS 26.5+ (Tahoe)**, enabling the IceBar ("show hidden items in a
separate bar") crashed Ice immediately with **EXC_BREAKPOINT / SIGTRAP** — a
Swift fatal error, not a random crash.

Root cause: `NSScreen.displayID` force-cast the `NSScreenNumber` device
description value with `as! CGDirectDisplayID`. macOS 26.5 changed the boxed
type of that value, so the force-cast traps. The IceBar code path reads
`displayID` to place the second bar, so it only blew up after the IceBar was
enabled.

Upstream has an equivalent PR — **#956** (fixes #947) — but as published its
`displayID` replacement line has a syntax typo (unbalanced parens) and won't
compile. This fork uses the corrected version. The maintainer has been largely
inactive since mid-2025 (last stable release 0.11.12, Oct 2024), so PRs are
piling up unmerged — hence building it ourselves.

## The patch (branch `fix/icebar-crash-macos26`)
Three small edits, all hardening force-casts that Tahoe broke:

- `Ice/Utilities/Extensions.swift` — `NSScreen.displayID`: **the actual fix**
  ```swift
  (deviceDescription[NSDeviceDescriptionKey("NSScreenNumber")] as? NSNumber)?.uint32Value ?? 0
  ```
- `Ice/Utilities/Extensions.swift` — `NSBezierPath.drawShadow`:
  `copy() as!` → `guard let path = copy() as? NSBezierPath else { return }`
- `Ice/UI/IceBar/IceBar.swift` — added an `info.windowID != 0` guard to drop
  invalid windows.

## Build & install (this is how the running /Applications copy was made)
Requires full **Xcode** (not just Command Line Tools). Signing uses Frederic's
free **Apple ID Personal Team** — `DEVELOPMENT_TEAM = 4PK5288A2J`, identity
`Apple Development: mail@fabraham.dev`. This is already saved in the project, so
the command-line build signs without extra setup. No paid Apple Developer
Program needed.

```bash
cd /Users/fabraham/prog/Ice
xcodebuild -project Ice.xcodeproj -scheme Ice -configuration Release \
  -derivedDataPath /tmp/ice-release -destination 'platform=macOS' build
cp -R /tmp/ice-release/Build/Products/Release/Ice.app /Applications/Ice.app
open /Applications/Ice.app
```

The GUI equivalent (and the free-signing walkthrough) is in `BUILD_ME.md`.

## Important operational notes
- **Do NOT reinstall the brew cask** (`jordanbaird-ice`). It was deliberately
  removed (`brew uninstall --cask jordanbaird-ice`) because `brew upgrade` would
  overwrite `/Applications/Ice.app` with upstream 0.11.12 and reintroduce the
  crash. This fork's build is now the installed copy.
- **Sparkle auto-updates are disabled on purpose** — for the same reason. If
  Ice auto-updated it would download upstream and overwrite the patched build.
  Disabled via:
  ```bash
  defaults write com.jordanbaird.Ice SUEnableAutomaticChecks -bool false
  defaults write com.jordanbaird.Ice SUAutomaticallyUpdate -bool false
  ```
  Do not run "Check for Updates" from the Ice menu either.
- **TCC permissions gotcha:** the bundle id `com.jordanbaird.Ice` was signed by
  three different identities over time (brew's Developer ID, then this fork's
  Debug build, then its Release build), which left stale/duplicate Accessibility
  + Screen Recording entries that made Ice report "no permission" while System
  Settings showed the toggle on. Fix is to reset and re-grant to the current
  binary:
  ```bash
  tccutil reset Accessibility com.jordanbaird.Ice
  tccutil reset ScreenCapture com.jordanbaird.Ice
  tccutil reset ListenEvent com.jordanbaird.Ice
  ```
  Then relaunch and grant fresh. Only needed if the signing identity changes.
- **The DerivedData/Debug build is disposable.** When you press ⌘R in Xcode it
  builds into `~/Library/Developer/Xcode/DerivedData/Ice-*/Build/Products/Debug/`
  and launches from there — that copy gets wiped on Clean/rebuild. The real
  installed app is the Release copy in `/Applications` produced by the commands
  above.
- **Permissions persist across rebuilds.** Because the app is signed with a
  stable Personal Team identity, the Accessibility + Screen Recording grants for
  `/Applications/Ice.app` survive as long as you copy new Release builds over the
  same path (same signing identity). You only re-grant if the signing identity
  changes.
- **macOS / context when this was set up:** macOS 26.5.1 (25F80), Xcode 26.6,
  Ice source version string 0.11.12 (0.11.13-dev on `main`).

## Updating later
Pull upstream into the branch (or rebase the 3-line patch onto it), then re-run
the Build & install block above. If upstream eventually merges #956 (or its
equivalent) into a release, this fork can be retired and you can switch back to
the brew cask.

## What the IceBar is for
It's Ice's free/open-source answer to Bartender's spillover bar — it puts hidden
menu bar items in a separate bar so nothing ends up stuck behind the notch.
That's the whole reason Frederic needs it: Stats.app sensor/fan readouts were
disappearing behind the MacBook notch.
