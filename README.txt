# My Fit — Arabic & English

A small installable Progressive Web App (PWA). It stores entries locally in the browser on this device.

## Publish it (required for installation)
1. Create a free account at https://github.com and sign in.
2. Create a new public repository named `my-fit`.
3. Upload `index.html`, `manifest.webmanifest`, `sw.js`, and `icon.svg` from this folder to the repository root.
4. In the repository, open Settings → Pages.
5. Under Build and deployment, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
6. Wait for the published URL shown on the Pages screen (usually `https://YOUR-USERNAME.github.io/my-fit/`).

## Install on Android / Samsung
1. Open the published URL in Google Chrome on your phone.
2. Open Chrome's ⋮ menu.
3. Tap “Install app” or “Add to Home screen”, then confirm.
4. My Fit will appear on your home screen and open like an app.

## Notes
- The app is bilingual: tap English / العربية in the top-right.
- Entries are stored on this device/browser using localStorage. They do not sync to other devices and can be lost if browser site data is cleared.
- Do not enter sensitive medical information. This starter app does not automatically read phone steps or calculate food calories from photos/barcodes; food calories and steps are entered manually.
- For offline support, open the published site once while online; the service worker caches the app.
