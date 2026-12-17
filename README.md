# Skill Kids

Kid-safe structured learning hub. Parents assign step-by-step skill paths; children earn stars, badges, avatar items and family rewards.

Phase 1: installable web app that works offline. Data is saved on each phone (download a backup from Children & settings).

Sample parent PIN: 0000 (change it in Children & settings).

## Files

- index.html: the whole app
- manifest.webmanifest: name, colours and icons for installing
- sw.js: makes the app work offline
- icon-192.png, icon-512.png, icon-maskable-512.png, apple-touch-icon.png: app icons

## Publishing an update

1. Upload the changed files to this repository.
2. In sw.js, change VERSION (for example skillkids-v1.0.0 to skillkids-v1.0.1) and upload sw.js too.
3. Phones pick up the new version the next time the app is opened with internet (sometimes it takes a second open).
