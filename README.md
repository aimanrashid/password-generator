# Password Generator

Offline-capable password and passphrase generator (PWA). Everything runs on the device; the only network request is the optional breach check, which sends just the first 5 characters of the password's SHA-1 hash to Have I Been Pwned (k-anonymity).

## Publish on GitHub Pages
1. Create a new public repository on GitHub (e.g. `password-generator`).
2. Upload all files from this folder to the repository root and commit.
3. In the repository, open Settings > Pages, set Source to "Deploy from a branch", branch `main`, folder `/ (root)`, and save.
4. After a minute the app is live at `https://<your-username>.github.io/password-generator/`.

## Install on Android
Open that link in Chrome, then tap the menu and choose "Install app" (or "Add to Home screen"). It then opens full screen and works offline.

## Updating
After changing any file, bump `CACHE` in `sw.js` (e.g. `pwgen-v2`) so installed copies pick up the new version.
