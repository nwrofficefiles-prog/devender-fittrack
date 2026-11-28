FITTRACK PRO — DEVENDER PERSONAL EDITION

This is an Android-ready Progressive Web App (PWA) project, NOT a compiled APK.

Included:
- index.html: complete mobile-first app
- manifest.webmanifest: install metadata
- sw.js: offline caching
- icon-192.png / icon-512.png: app icons

To install as a home-screen app:
1. Host these files on an HTTPS static host (for example GitHub Pages or Netlify).
2. Open the HTTPS URL in Chrome on Android.
3. Use Chrome menu > Install app / Add to Home screen.
4. Open from the home screen.

To produce a native APK, wrap the hosted PWA using a Trusted Web Activity (Bubblewrap) or Android Studio and sign the generated APK. This project itself is not an APK.

Data is stored locally in browser localStorage. Export regular backups from the app before clearing browser data or switching phones. Photos are stored locally and can use substantial device storage.
