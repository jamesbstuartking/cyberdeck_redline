# CYBERDECK REDLINE — PWA Build

This folder contains the installable-web-app version of CYBERDECK REDLINE.

## What is included
- `index.html` — the interface
- `manifest.webmanifest` — app name, icon and display settings
- `service-worker.js` — caches the app shell for offline reopening
- `icons/` — app icons

## First test on your Windows Surface
1. Extract this folder.
2. Open `index.html` in Edge or Chrome to check the interface.
3. The install/offline features require the site to be served from HTTPS (or localhost for desktop testing).

## Installing on iPhone 12
The iPhone needs to open the app from an HTTPS website:
1. Publish these files to a static HTTPS host (for example, GitHub Pages).
2. Open the published address in Safari on the iPhone.
3. Tap Share → Add to Home Screen.
4. Name it REDLINE and add it.

For a public static host, do not upload private notes, passwords, personal files, API keys or anything confidential. This prototype contains no secrets.

## Current limitations
This is a PWA, not a native iOS app. iOS controls background execution and access to hardware. We will add supported iPhone capabilities in later stages. The Google Fonts used by the interface need internet access unless we later bundle font files locally.
