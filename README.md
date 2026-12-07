# Food & Routine Tracker — PWA

A private, offline-capable tracker. It stores records in IndexedDB on the device/browser that you use. There is no account, server database, or automatic sync.

## Files

- `index.html` — complete tracker application (food log, daily routine, sleep after midnight, insights, JSON backup/restore)
- `manifest.webmanifest` — install name, display mode, theme and app icons
- `sw.js` — service worker for offline app-shell caching
- `icons/` — 192px and 512px install icons

## Publish with GitHub Pages

1. Create a GitHub repository, for example `food-routine-tracker`.
2. Upload the contents of this folder to the repository root. `index.html` must be at the root, not inside another nested folder.
3. In GitHub, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**; select `main` and `/ (root)`, then Save.
5. Wait for GitHub Pages to publish. Open the HTTPS URL shown in the Pages settings.
6. On Android Chrome, open the URL menu and choose **Install app** or **Add to Home screen**.
7. Open the installed app once while online. It will then cache the app shell for offline use.

## Data and backups

- All tracker data remains in IndexedDB on that browser/device.
- GitHub Pages hosts only the app files; it does not receive your tracker entries.
- Different devices and different site origins have separate local databases. There is no automatic synchronization.
- Use **Insights & backup → Download backup** regularly. Keep the JSON file somewhere safe.
- To move to another device, open the app there and use **Restore from backup**.
- Avoid changing the repository name or Pages URL after you start recording. A different URL/origin is treated as a different local app and will not see the old IndexedDB data.

## Updating the app

Replace the relevant files in the repository and commit. The service worker cache is versioned; increment `CACHE_NAME` in `sw.js` for future releases if you need to force a clean cache refresh. After publishing, reopen the app online to receive the update.
