SMC / ICT Companion (Android-installable web app)

Files:
- index.html: the app
- manifest.webmanifest: install metadata
- sw.js: offline cache

To install on Android:
1. Host this folder on an HTTPS static host (for example, GitHub Pages).
2. Open the hosted URL in Chrome on Android.
3. Open Chrome menu (⋮) and choose "Install app" or "Add to Home screen".
4. Launch it from the home screen.

Important:
- This is an installable PWA, not a signed APK and not a Play Store app.
- The checklist is manual; it does not read TradingView charts or fetch live news.
- Journal records are stored locally in that browser/device. Use Export backup JSON regularly.
- Intended for educational/paper-trading practice, not real-money recommendations.
