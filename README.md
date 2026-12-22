# herculez — Offline-Capable Gym Tracker PWA

## Files included
- `index.html` — The main app
- `manifest.json` — Home-screen app metadata & icons
- `sw.js` — Service worker for full offline caching
- `icon-192.png` / `icon-512.png` — herculez app icons

## How to publish on GitHub Pages
1. **Unzip** this folder first (GitHub Pages will not serve files inside a `.zip`).
2. Create a public GitHub repository (e.g. `herculez`).
3. Click **Add file → Upload files** and upload the **unpacked files** (`index.html`, `manifest.json`, `sw.js`, `icon-192.png`, `icon-512.png`) directly to the root of the repo.
4. Go to **Settings → Pages**, select branch `main` and folder `/ (root)`, then click **Save**.
5. Visit `https://<your-username>.github.io/herculez/` on Android Chrome, tap the **⋮** menu, and choose **Install app** (or **Add to Home screen**).

Open the app once while connected to the internet so the service worker caches everything for offline gym use.
