# Roadmap

Planned work for the Password Generator, grouped by release. Tick items off (`- [x]`) as they ship. Have an idea? Use the ★ screen in the app or open an issue.

Versions follow [semantic versioning](https://semver.org): patch = fixes, minor = new features, major = breaking changes.

## Released

### v1.1.0
- [x] Rate this app: star rating and feedback sent as a GitHub issue
- [x] Star on GitHub and Share with friends buttons
- [x] Automatic average rating badge
- [x] Single source for the version number

### v1.0.0
- [x] Password generator with length, character types and excluded characters
- [x] Built-in and custom symbol sets (add, edit, delete, restore, backup and import)
- [x] Per-set length and type rules
- [x] Passphrase mode
- [x] Strength rating and entropy meter
- [x] Bulk generation (up to 10)
- [x] Hide/show and clipboard auto-clear
- [x] Light, dark and system themes with six accent colors
- [x] Self-test and "How it works" screen
- [x] Installable offline app (PWA) and breach check

## Next

### v1.1.1 (patch)
- [ ] Fixes from user feedback (none reported yet)

### v1.2.0 (minor)
- [ ] Larger passphrase word list (7,776 words, about 12.9 bits per word); credit the source in the README
- [ ] "Avoid look-alikes" toggle (excludes `0 O 1 l I |`)
- [ ] Passphrase options: capitalize words, add a number
- [ ] PIN mode (digits only)
- [ ] Auto-hide the password after about 30 seconds or when leaving the app
- [ ] Backup and import as a `.json` file

## Later

### v2.0.0 (major)
- [ ] Encrypted backups (keep an import path for v1 backups)
- [ ] Native Android app: screenshot blocking, sensitive-clipboard flag, biometric lock
- [ ] Additional languages

## Not planned
- Storing a history of generated passwords. This would undermine the app's privacy; a password manager is the right tool for that.
