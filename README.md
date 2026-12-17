# Skill Kids

Kid-safe structured learning hub. Parents assign step-by-step skill paths; children earn stars, badges, avatar items and family rewards.

Phase 2: installable offline web app with Google sign-in for parents and family sync between phones (Firebase free Spark plan).

Sample parent PIN: 0000 (change it in Children & settings).

## Files

- index.html: the whole app
- firebase-config.js: your Firebase project settings (fill in once)
- firestore.rules: security rules to paste into Firebase (kept here for your records)
- manifest.webmanifest: name, colours and icons for installing
- sw.js: makes the app work offline
- icon-192.png, icon-512.png, icon-maskable-512.png, apple-touch-icon.png: app icons

## Publishing an update

1. Upload the changed files to this repository.
2. In sw.js, change VERSION (for example skillkids-v1.1.0 to skillkids-v1.1.1) and upload sw.js too.
3. Phones pick up the new version the next time the app is opened with internet (sometimes it takes a second open).
