NTPC 120-Day PWA

Files:
- index.html: tracker app
- manifest.webmanifest: installable app metadata
- sw.js: offline cache
- icon-192.png and icon-512.png: app icons

IMPORTANT:
A PWA can be installed only when served from HTTPS (or localhost). Opening index.html directly from the Files app will run the tracker, but will not enable PWA installation/offline service-worker setup.

Easy hosting:
1. Upload all files in this folder to the root of a GitHub repository.
2. In GitHub, open Settings -> Pages.
3. Set deployment source to Deploy from a branch, choose main and /(root), then Save.
4. Open the published HTTPS URL in Chrome on Android.
5. Use Chrome menu -> Install app (or Add to Home screen).

Data is stored in browser localStorage on that device. Use Export backup regularly. Browser storage can be cleared by Android/browser cleanup.
