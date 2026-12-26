# My Money — Personal Expense Tracker

A private, offline-first Progressive Web App (PWA) for Android. It has no account, analytics service, cloud backend, or subscription. Transactions are stored in the browser's IndexedDB on the device. Budgets are stored in localStorage.

## Features
- Add, edit, and delete income and expense transactions
- Categories, date, description, and payment method
- Monthly income, expense, net cash flow, and savings-rate summary
- Category spending bars and monthly category budgets
- Search and filter transaction history
- Export CSV for spreadsheets
- Export/import JSON backups
- Offline app shell after the first successful load

## Run locally on a computer
PWAs and service workers require HTTPS or localhost. Do not open `index.html` directly as a `file://` URL if you want install/offline support.

With Python installed, open a terminal in this folder and run:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` in Chrome.

## Put it on your Android phone
The easiest reliable option is to host this folder on a private HTTPS static host (for example, a private GitHub repository deployed through GitHub Pages, or another HTTPS static hosting service). The app does not send expense data to that host; only the static app files are served. Your records remain in the phone browser's local storage.

1. Upload the contents of this folder to an HTTPS static host.
2. Open the resulting HTTPS website in Chrome on Android.
3. Use Chrome menu (⋮) → **Add to Home screen** or **Install app**.
4. Open the installed app and add a test transaction.
5. Turn on airplane mode and reopen it to verify the cached app shell works.
6. Export a JSON backup regularly using **Backup data**.

You can also run it on your computer's localhost for testing. A phone cannot normally access a computer's `localhost`; use the computer's LAN IP on the same Wi-Fi for a quick test, but service worker installation may require HTTPS. For daily use, HTTPS hosting is recommended.

## Privacy and important limitations
- Transaction records are stored locally in the browser profile on the device. The app contains no network API calls and does not upload transactions.
- The app's optional Google Fonts import may contact Google when online. For fully offline/no-third-party requests, remove the `@import` line at the top of `styles.css`; system fonts will be used.
- Browser storage can be cleared by Android/Chrome cleanup, uninstalling, or resetting the browser. Export JSON backups regularly and store them somewhere safe.
- If you clear site data or use a different browser/profile, your records may not be available.
- This first version does not encrypt the database. Use a device screen lock and avoid sharing the device/browser profile.
- Budgets are saved separately from transactions in localStorage and are included in JSON backups.
- Import adds backup transactions to existing records; it does not replace them. Importing the same backup twice can create duplicates.
- This is a personal-use starter app, not a regulated accounting or banking product.

## Project files
- `index.html` — app layout
- `styles.css` — responsive visual design
- `app.js` — IndexedDB storage, transaction logic, budgets, exports/import
- `manifest.webmanifest` — PWA metadata
- `sw.js` — offline app-shell cache
- `icon.svg` — app icon
