# SmartStock Pro — PWA package

This package turns the supplied SmartStock website into an installable Progressive Web App (PWA) for **Windows computers and Android phones**. It also supports iPhone/iPad home-screen installation through Safari.

## Open directly from disk

Extract the whole folder and double-click `index.html` in a desktop browser. The app works on first launch without internet or a local server. Keep the vendor folder beside the HTML file for camera scanning. Barcodes match products in your own catalogue. Use the image upload field to store a photo with a product.

Use the same browser profile and file location to return to your inventory. Before moving the folder or switching profiles, export your products as JSON in Settings and export movement history separately as CSV.

## Files

- `index.html` — SmartStock application
- `manifest.webmanifest` — app name, launch mode and icons
- `sw.js` — service worker for app-shell caching and offline launch
- `vendor/` — bundled barcode decoder and its licenses
- `icon.svg`, `icon-192.png`, `icon-512.png` — app icons

## Barcode purchase / sale workflow

- On the Products page, choose **Scan / Buy / Sell**.
- Choose **Start camera scanner**, allow camera access, and point a built-in or connected webcam at the barcode. Camera availability depends on the browser, camera and permissions.
- If camera scanning is unavailable, enter the barcode manually or use a USB/Bluetooth barcode scanner. Most keyboard-wedge scanners type the barcode into the barcode field; press Enter or choose Find product.
- When a matching product is found, choose Purchase to add quantity or Sale to remove quantity, enter the amount, and confirm. Sales that exceed available stock are blocked.
- Unknown barcodes can be added as new products. Stock movements are saved in this browser and can be exported from Settings → Stock movement history.
- The scanner uses the native Barcode Detection API when available and a bundled ZXing decoder otherwise. Manual entry and compatible USB/Bluetooth barcode scanners also work.

## Optional hosted PWA installation

A PWA must be served from `https://` to be installable on other devices. Opening `index.html` directly as a `file://` page is not enough. `http://localhost` is useful for testing on the computer only.

### Easiest publishing route: Netlify Drop

1. Extract `smartstock-pwa.zip` on your computer.
2. Open <https://app.netlify.com/drop> in a browser and sign in/create an account if asked.
3. Drag the **extracted folder containing `index.html`** onto the drop area. Do not upload the ZIP itself.
4. Netlify publishes it and gives you an HTTPS website address ending in `netlify.app`.
5. Open that same HTTPS address on your Windows computer and Android phone. Keep the address private if your inventory data is sensitive; the current app does not have user login or server-side access control.

You can use another static HTTPS host if you prefer. Upload all files while preserving the same folder structure.

## Install on Windows 10/11 (Chrome or Edge)

1. Open the published HTTPS address in Chrome or Edge.
2. Click the **Install app** button if the browser displays it, or use the browser menu and choose **Install SmartStock** / **Apps → Install this site as an app** (menu wording varies).
3. Confirm Install. SmartStock will open in its own app window and appear in the Start menu. You can pin it to the taskbar or create a desktop shortcut from Windows Start.

## Install on Android

1. Open the same HTTPS address in Chrome.
2. Tap **Install app** if shown, or open Chrome's ⋮ menu and choose **Install app** / **Add to Home screen**.
3. Confirm. SmartStock appears on the home screen and opens like an app.

## Install on iPhone/iPad

1. Open the HTTPS address in Safari.
2. Tap Share → **Add to Home Screen** → Add.

## Run locally for testing (Windows + Git Bash)

1. Open Git Bash in the extracted folder (the folder containing `index.html`).
2. Run:

   ```bash
   python -m http.server 8000
   ```

3. On that same computer, open `http://localhost:8000` in Chrome.

This local address is for testing on the computer. For installation on a phone, publish the app to an HTTPS host and open the published URL on the phone.

## Data and synchronization — please read

- Product data is stored in browser storage on the device where it is entered.
- The hosted PWA can launch offline once its service worker has cached the app.
- **Installing the PWA on both devices does not automatically synchronize inventory.** Each device has its own local browser storage. Use Settings → Export JSON on one device and Settings → Import backup on the other for a manual transfer.
- Automatic multi-device synchronization, shared employee accounts, roles and cloud backups require a secure backend/database. This package does not include those services and does not claim to provide them.
- Export regular backups. Clearing browser data or uninstalling/resetting a browser can remove locally stored inventory.

## First-use checklist

- Open SmartStock and check the sample products.
- Add your real products and set purchase/selling prices and minimum stock levels.
- Export a JSON backup before moving to another device.
- For direct-file use, you can launch offline from the first session.
