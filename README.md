# Find-It Tracker (PWA + Bluetooth)

This package contains a simple Progressive Web App (PWA) that connects to Bluetooth Low Energy (BLE) trackers
and stores item data locally to help you find misplaced things.

## Files
- index.html — main app (PWA + Bluetooth + local item storage)
- manifest.json — PWA manifest
- service-worker.js — simple offline caching
- icon-192.png, icon-512.png — app icons

## How to use
1. Unzip and host the files on a local web server (or open index.html in Chrome with a local server).
   - Example: `npx http-server` in the folder, or use any static file server.
2. Open the app in Chrome (desktop or Android Chrome).
3. Click "Connect Tracker Device" and select your BLE tracker.
4. If your tracker supports battery service, it will display battery level.
5. To make your tracker beep, you must configure the write characteristic UUID in the code (see comments).
6. Save items with last-seen notes using the form — they are stored in localStorage.

## Notes and Limitations
- Web Bluetooth requires a secure context (HTTPS) or localhost. Use a local server for testing.
- iOS Safari has limited Web Bluetooth support; use Chrome on Android or Chromium desktop.
- For beep/alert functionality you need the tracker’s GATT service and characteristic UUIDs — add them in the code where indicated.
- Automatic background scanning/reconnecting is limited by Web Bluetooth and browser security — user gestures are usually required for pairing.

## Development
- To add custom commands, update the section labeled 'Example' in index.html where writeCharacteristic is requested.
- For production, host over HTTPS so PWA installability works properly.
