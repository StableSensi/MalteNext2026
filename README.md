# NEXT Malta 2026 Field Dashboard

Mobile-optimised prospect dashboard for Rae at NEXT Malta, 27 to 28 May 2026. Lists all 60 Track A prospects with prepared messages, status tracking, and auto-saving notes.

Internal Aryze sales tool. Repository should be **private**.

## What this is

A single static HTML file plus a manifest and PWA icons. No backend, no database. All notes and status are stored in the browser's `localStorage`, so they live on whichever device Rae opens the page on.

## What's in here

| File | Purpose |
|---|---|
| `index.html` | The dashboard. Mobile-first, Safari-tested. Embeds the prospect data and the JS for status, notes, and Web Share export. |
| `manifest.json` | PWA manifest so the dashboard installs to the iPhone home screen as an app. |
| `icon-180.png` / `icon-512.png` | Apple touch icon (180px) and PWA install icon (512px). |
| `vercel.json` | Vercel config: clean URLs, no-cache on `index.html`, security headers. |
| `.gitignore` | Standard ignores. |

## Deploy to Vercel

### Option 1: One-click from GitHub (easiest)

1. **Create a new private repo** on GitHub. Example name: `next-malta-dashboard`.
2. **Push this folder** to that repo:
   ```bash
   cd /path/to/this/folder
   git init
   git add .
   git commit -m "Initial dashboard"
   git branch -M main
   git remote add origin git@github.com:<your-org>/next-malta-dashboard.git
   git push -u origin main
   ```
3. **Go to** [vercel.com/new](https://vercel.com/new), import the GitHub repo. Vercel auto-detects it as a static site. Click **Deploy**.
4. **First deploy takes ~30 seconds.** You'll get a URL like `next-malta-dashboard.vercel.app`.

### Option 2: Vercel CLI (skip GitHub)

If you just want it live in 60 seconds and don't need GitHub:

```bash
cd /path/to/this/folder
npx vercel
```

Follow the prompts. Pick your scope, accept the defaults. Vercel will deploy and give you a URL.

For production:
```bash
npx vercel --prod
```

## Use on iPhone

1. Open the Vercel URL in **Safari** on iPhone.
2. Tap the **Share** button (square with up arrow).
3. Scroll down, tap **Add to Home Screen**.
4. The dashboard installs as an app icon. Tap it to open in standalone mode (no browser chrome).

Notes you write on the phone stay on the phone. They do not sync. Export at end of each day via the **Share / save notes** button at the bottom of the dashboard.

## Privacy and access control

This deployment is **public by URL**. Anyone with the link can see all prospect data, including messages.

If that's a problem:

- **Cheapest fix:** treat the Vercel URL as a secret. Don't share it. Save it to your phone's Notes app or password manager only. Vercel URLs are not enumerable.
- **Vercel Pro:** enables password protection per deployment. About $20/month per user.
- **Custom basic auth:** can be added via a Vercel Edge Function. Tell me if you want this; it adds one file and one config block.

## Updating the dashboard

The dashboard data (prospects, messages) lives inline in `index.html`. To update:

1. Edit the source in `Sales/Pay by Bank/Prospect-Lists/NEXT-Malta-2026-Dashboard.html`.
2. Run the iOS meta-tag copy step (or just copy the file over and re-add the manifest link).
3. Commit and push. Vercel auto-deploys on push to `main`.

A small build script could automate the copy. Tell me if you want one.

## Tech notes

- No external dependencies. No CDN scripts. No tracking. No analytics. The HTML is self-contained.
- Web Share API is used for the **Share / save notes** button. Works on iOS Safari and Android Chrome. Falls back to file download on desktop.
- `localStorage` keys: `next-malta-2026-dashboard-v2` (notes/status), `backup-reminder-shown` (suppresses the 5-Met reminder after first dismissal).
- `vercel.json` sets `no-cache` on `index.html` so updates land immediately on next refresh.

## Files that change after deploy

None. Everything is static. Vercel serves the files exactly as they are.

---

Built by Claude under StableSensei direction for Aryze Sales. Last updated 24 May 2026.
