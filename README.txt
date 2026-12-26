MARSH SHOTGUN — PWA PACKAGE

Files:
- index.html: your original game with PWA registration added
- manifest.webmanifest: app name, icon, display and orientation
- sw.js: offline cache / service worker
- icons/: Android app icons

NEXT:
1. Upload the contents of this folder to a GitHub repository.
2. Enable GitHub Pages (Deploy from a branch, main, /root).
3. Open the HTTPS GitHub Pages URL in Chrome on Android.
4. Use Chrome menu > Install app (or Add to Home screen).

Notes:
- The game uses WebGL and Three.js. Keep an internet connection for the first launch
  so the external 3D library and fonts can be cached.
- Offline launch is best-effort and depends on successful caching and device support.
- The manifest requests landscape orientation; Android/browser support may vary.
