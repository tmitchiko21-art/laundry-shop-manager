LAUNDRY SHOP MANAGER - ANDROID INSTALLABLE PWA

FILES
- index.html: app
- manifest.webmanifest: installable app metadata
- sw.js: offline app shell cache
- icon-192.png and icon-512.png: app icons

IMPORTANT
This is a local-first starter app. Records are saved in the browser on the device.
It does NOT yet provide Google sign-in, cloud database sync, or shared multi-device access.
Product photos are stored locally in browser storage. Export a JSON backup regularly.

HOW TO INSTALL ON ANDROID
1. Upload the contents of this folder to a static web host that serves HTTPS (for example, your own hosting).
   Keep all five files in the same folder. The index.html must be the folder's home page.
2. Open the HTTPS website in Chrome on your Android phone.
3. Tap the browser menu (three dots) and choose "Install app" or "Add to Home screen".
4. Confirm. The Laundry Shop Manager icon will appear with your other apps.

You cannot install a PWA directly from a ZIP file. It must be served from an HTTPS website.
The app can be used locally in the browser for testing by opening index.html, but install/offline
features require HTTPS hosting.
