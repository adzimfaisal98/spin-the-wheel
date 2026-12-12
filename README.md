# Spin & Sing (offline PWA)

Files: index.html, manifest.webmanifest, sw.js, icons/. Everything is bundled locally – no CDNs, fonts or APIs.

## Host on GitHub Pages
1. Create a repository and upload ALL files in this folder (keep the icons/ folder) to the repo root.
2. Settings -> Pages -> Deploy from a branch -> main / (root) -> Save.
3. Open https://YOUR-NAME.github.io/REPO/ (HTTPS is required for the service worker).

## Install on iPhone / iPad
1. Open the URL in Safari (online, once).
2. Tap Share -> Add to Home Screen -> Add.
3. Launch from the Home Screen icon: it runs full-screen and works offline.

Student names are typed in the app and stored only in this device's LocalStorage.
When you change files, bump CACHE ("spin-sing-v1") in sw.js so devices update.
