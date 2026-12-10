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
After changing any file, bump `CACHE` in `sw.js` (e.g. `pwgen-v2`) so installed copies pick up the new version.

## License
MIT
