# JEE 2028 Study Tracker

A phone-friendly installable web app based on the supplied JEE Daily Performance Log.

## Install it as a separate Android app
This is a Progressive Web App (PWA), not an APK. To install it, the files must first be hosted on an HTTPS website.

### Easiest route: GitHub Pages
1. On a computer, sign in to GitHub and create a new public repository (for example `jee-2028-tracker`).
2. Upload **all five files** from this folder: `index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`.
3. In the repository, open Settings → Pages.
4. Under Build and deployment, choose Deploy from a branch, select `main` and `/ (root)`, then Save.
5. Wait for the Pages URL to appear.
6. Open that URL in Chrome on your Android phone.
7. Tap Chrome's ⋮ menu → Install app (or Add to Home screen) → Install.

You can also host the folder on any HTTPS static host such as Netlify.

## Features
- Morning plan and daily targets
- Narayana class record
- Multiple self-study sessions
- Subject-wise question analysis and accuracy
- End-of-day reflection and score
- Dashboard, 7-day activity and daily history
- CSV export and JSON backup/restore
- Offline shell caching after first successful visit

## Data and privacy
Logs are stored in local browser storage on the device. They are not cloud-synced. Use Settings → Download backup regularly. Clearing browser site data may remove locally stored logs.
