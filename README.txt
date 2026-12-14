KIYA PEHNAY — VERSION 1.0 STARTER PROJECT
=========================================

WHAT THIS BUILD DOES
- Mobile-first fashion wardrobe interface.
- Select one or multiple clothing photos using the phone gallery.
- Review each photo, give it a name and select a category.
- Save clothing photos and metadata in browser IndexedDB on the device.
- Filter and remove wardrobe items.
- Generate basic combinations from saved shirts, pants, shoes and jackets.
- Save basic profile details locally.
- PWA manifest and service worker for installation/offline app shell.

IMPORTANT LIMITATIONS
This is a working browser-based PWA starter, not yet a native Android APK.
AI image recognition, cloud sync, accounts, server-side AI outfit ranking, and realistic virtual try-on are NOT connected yet. Outfit combinations are rule-based.
Data is stored in the browser on the device. Clearing browser site data can erase the wardrobe. Export/backup is not implemented yet.
The photo picker uses the browser's native file input. It should work in current Android Chrome when hosted over HTTPS.

HOW TO GET IT RUNNING USING ONLY YOUR ANDROID PHONE
1. Extract this ZIP using your phone's Files app.
2. Create a GitHub account if you do not already have one.
3. In Chrome, open github.com and create a new public repository named kiya-pehnay.
4. Use GitHub's Add file / Upload files option to upload the contents of this folder (index.html, styles.css, app.js, manifest.webmanifest, sw.js).
5. Commit the files to the main branch.
6. In repository Settings > Pages, choose Deploy from a branch, select main and /(root), then Save.
7. Wait for GitHub Pages to publish. Open the published HTTPS URL in Chrome on Android.
8. Use Chrome menu > Add to Home screen (or Install app if shown).

TEST UPLOAD
- Tap Choose photos.
- Select one or several image files.
- Give each item a name and choose its category.
- Tap Add to my wardrobe.
- Your saved items should appear in the grid and remain after reloading the page in the same browser.

NEXT DEVELOPMENT MILESTONES
1. Add data export/backup and image compression.
2. Add AI clothing classification and color/pattern recognition.
3. Add smarter outfit recommendations.
4. Add secure backend and user accounts if public launch is needed.
5. Add virtual try-on with consent-based photo handling.
6. Package as native Android APK (requires an Android build service or a computer-based build pipeline).

This project is provided as starter source code. No external services or API keys are included.
