# Password Generator

[![Release](https://img.shields.io/github/v/release/aimanrashid/password-generator)](https://github.com/aimanrashid/password-generator/releases)
[![Live site](https://img.shields.io/github/deployments/aimanrashid/password-generator/github-pages?label=live%20site)](https://aimanrashid.github.io/password-generator/)
[![Stars](https://img.shields.io/github/stars/aimanrashid/password-generator?style=flat)](https://github.com/aimanrashid/password-generator/stargazers)
[![Downloads](https://img.shields.io/github/downloads/aimanrashid/password-generator/total)](https://github.com/aimanrashid/password-generator/releases)
[![License](https://img.shields.io/github/license/aimanrashid/password-generator)](LICENSE)
[![Last commit](https://img.shields.io/github/last-commit/aimanrashid/password-generator)](https://github.com/aimanrashid/password-generator/commits/main)
[![Rating](https://img.shields.io/endpoint?url=https%3A%2F%2Fraw.githubusercontent.com%2Faimanrashid%2Fpassword-generator%2Fmain%2Frating.json)](https://github.com/aimanrashid/password-generator/issues?q=label%3Afeedback)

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
- Rate the app and send feedback straight from the app (opens a pre-filled GitHub issue)

See the [roadmap](ROADMAP.md) for planned features.

## Feedback and roadmap
Tap ★ in the app to rate it and share ideas, or open an issue. See the [roadmap](ROADMAP.md) for planned features and the [milestones](https://github.com/aimanrashid/password-generator/milestones) for progress. To report a security problem privately, see the [security policy](SECURITY.md).

## Privacy
Everything is generated on your device using the browser's cryptographically secure random source. Nothing is stored online or sent anywhere. The only network request is the optional breach check: it sends just the first 5 characters of the password's SHA-1 hash to Have I Been Pwned, which never sees the password itself.

## Install on Android
Open the app link in Chrome, tap the ⋮ menu, and choose **Install app** (or **Add to Home screen**).
 
## Offline copy
Download the zip from [Releases](https://github.com/aimanrashid/password-generator/releases), unzip it and open `index.html` in a browser (Chrome works best). Passwords generate fully offline. "Install app", the breach check, the feedback screen and the custom fonts need the web version: https://aimanrashid.github.io/password-generator/.

## Updating
The installed app updates itself. When a new version is released, close the app completely and open it again (once or twice) while you're online, and the new version loads. To check which version you have, tap ⓘ in the app and look at the bottom of the How it works panel.

The latest version and its changes are listed under [Releases](https://github.com/aimanrashid/password-generator/releases).

Your saved symbol sets stay on your device when the app updates. To be safe, use **Manage → Copy backup** now and then.

## Releasing a new version (for developers)
1. Make your changes.
2. Bump the version number in both places, keeping them identical:
   - `VERSION` in `index.html`, e.g. `const VERSION="1.0.1";`
   - `CACHE` in `sw.js`, e.g. `pwgen-v1.0.1`
3. Tick the finished items in ROADMAP.md, commit, then publish a GitHub Release with a matching tag, e.g. v1.0.1, and attach a zip of the app files.

Version numbers follow semantic versioning: patch (1.0.1) for fixes, minor (1.1.0) for new features, major (2.0.0) for breaking changes.

## License
MIT
