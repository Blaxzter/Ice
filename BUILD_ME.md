# Building this patched Ice — step by step

This is a fork of Ice (jordanbaird/Ice) with **one fix applied**: the IceBar
("show hidden items in a separate bar") crash on macOS 26.5+
(EXC_BREAKPOINT from a force-cast in `NSScreen.displayID`). See "What was
changed" at the bottom.

No Apple Developer Program needed. No money. Just your normal Apple ID.

## 1. Install Xcode
From the App Store (free, big download). Open it once and let it finish
"installing components."

## 2. Open the project
Double-click `Ice.xcodeproj` in this folder (`/Users/fabraham/prog/Ice`),
or in Terminal:

    open /Users/fabraham/prog/Ice/Ice.xcodeproj

## 3. Set up free signing (the "scary" part — it's 4 clicks)
1. In the left sidebar, click the blue **Ice** project icon at the very top.
2. Select the **Ice** target, then the **Signing & Capabilities** tab.
3. Tick **☑ Automatically manage signing**.
4. **Team** dropdown → **Add an Account…** → sign in with your normal Apple ID
   (the iCloud/App Store one). It appears as
   **"Frederic Abraham (Personal Team)"** → pick it.

If it complains about the bundle identifier being taken, change it to
something unique, e.g. `dev.fabraham.Ice`, then pick your team again.

## 4. Build & run
Press **⌘R** (or the ▶ Run button). First build takes a few minutes.
Ice launches from the build, replacing the running copy.

## 5. Grant Accessibility (once)
Ice will ask for Accessibility permission → System Settings → Privacy &
Security → Accessibility → enable Ice. (You may need to do this again only if
you rebuild later — free personal-team signatures change between builds.)

## 6. Turn the IceBar back on
Settings → enable **"Show hidden items in a separate bar"**. It should no
longer crash.

---

## What was changed (the patch)
`git diff` from upstream `main`:

- **Ice/Utilities/Extensions.swift** — `NSScreen.displayID`: replaced the
  force-cast `as! CGDirectDisplayID` with a safe
  `(... as? NSNumber)?.uint32Value ?? 0`. This is the actual crash fix:
  macOS 26.5 changed the boxed type of `NSScreenNumber`, so the old force-cast
  trapped. (Corrected version of PR #956, whose published line had a typo.)
- **Ice/Utilities/Extensions.swift** — `NSBezierPath.drawShadow`: force-cast
  `copy() as!` → safe `guard let ... as? NSBezierPath else { return }`.
- **Ice/UI/IceBar/IceBar.swift** — added an `info.windowID != 0` guard to
  filter invalid windows.

## Notes
- This is GPL-3.0 code; your fork stays GPL-3.0. Fine for personal use.
- No XPC / Team-ID hassle: this version manipulates the menu bar via private
  bridging APIs, not an XPC helper, so personal-team signing is all you need.
- If you later want to push this as your own fork:
  `gh repo fork jordanbaird/Ice` then push the branch.
