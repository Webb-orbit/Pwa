# V — PWA Package

Target URL: https://vercel.com

## How to Install on Phone
1. Deploy all files to any HTTPS host (Netlify, GitHub Pages, Vercel).
2. Open the hosted URL on your phone in Chrome (Android) or Safari (iOS).
3. Android: An "Install App" button will appear on the page.
4. iOS Safari: Tap Share ⎙ → "Add to Home Screen" → Add.

## Files
- index.html         App shell with install prompt
- manifest.json      Web App Manifest
- service-worker.js  Offline caching
- icon-192.png       App icon
- icon-512.png       App icon (large)

## Requirements
- Must be served over HTTPS (not file://)
- Chrome on Android shows native install prompt automatically
- Safari on iOS requires manual "Add to Home Screen"
