SMART KIDS – Play & Learn

Files:
- index.html: game app
- manifest.webmanifest: installable app metadata
- sw.js: offline cache support

How to test:
1. Open index.html in a modern browser to play.
2. Voice uses the device/browser text-to-speech engine.
3. Stars are saved on that device/browser.

Install as an app:
- Host these files on an HTTPS website.
- Android: open the website in Chrome, then choose "Install app" / "Add to Home screen".
- iPhone: open the HTTPS website in Safari, tap Share, then "Add to Home Screen".

Note: This is a free, installable web app (PWA), not yet a signed Play Store APK or Apple App Store build.
{
  "name": "SMART KIDS - Play & Learn",
  "short_name": "SMART KIDS",
  "start_url": "./index.html",
  "display": "standalone",
  "background_color": "#0d1b2a",
  "theme_color": "#00b4d8",
  "icons": [
    {
      "src": "launchericon-192x192.png",
      "sizes": "192x192",
      "type": "image/png",
      "purpose": "any maskable"
    },
    {
      "src": "launchericon-512x512.png",
      "sizes": "512x512",
      "type": "image/png",
      "purpose": "any maskable"
    }
  ]
}
