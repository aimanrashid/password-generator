# Password Generator

A secure, offline password and passphrase generator that installs on Android like a native app.

**Open the app:** https://aimanrashid.github.io/password-generator/

## Features
- Passwords with any mix of lowercase, uppercase, digits and symbols
- Passphrase mode with a choice of word separator
- Built-in symbol sets for common Italian services (pakID, PEC, Trenitalia, BPER Card, Europass, PosteID), plus your own sets with optional length and type rules
- Exclude specific characters, such as look-alikes like 0/O and 1/l
- Strength rating and entropy meter
- Generate up to 10 passwords at once
- Hidden by default, clipboard cleared 45 seconds after copying
- Backup and restore of your symbol sets
- Light, dark and system themes with six accent colors
- Built-in self-test and a "How it works" explanation
- Works fully offline once installed

## Privacy
Everything is generated on your device using the browser's cryptographically secure random source. Nothing is stored online or sent anywhere. The only network request is the optional breach check: it sends just the first 5 characters of the password's SHA-1 hash to Have I Been Pwned, which never sees the password itself.

## Install on Android
Open the app link in Chrome, tap the ⋮ menu, and choose **Install app** (or **Add to Home screen**).

## Updating
1. Make your changes.
2. Bump the version number (see below) in both places, keeping them identical:
   - `CACHE` in `sw.js`, e.g. `pwgen-v1.0.1`
   - the "Version" line at the end of the How it works panel in `index.html`
3. Commit, then publish a GitHub Release with a matching tag, e.g. `v1.0.1`.

Version numbers follow semantic versioning: patch (1.0.1) for fixes,
minor (1.1.0) for new features, major (2.0.0) for breaking changes.
Installed copies update automatically on their next launch.

## License
MIT
