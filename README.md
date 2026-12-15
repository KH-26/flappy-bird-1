# Paper Plane Dash

A hand-drawn arcade game inspired by Flappy Bird. Hold to lift a paper plane, let go to glide, and slip between crayon buildings and hanging steel girders on brown kraft paper. Birds show up after 4 points and wind gusts after 6, and the game speeds up and the gaps narrow as your score climbs.

- **Controls:** press and hold anywhere (touch or mouse), or hold Space / Up arrow / W.
- **Installable:** it's a progressive web app with a manifest, app icons and a service worker, so it can be added to the home screen and played offline.
- **No build step:** plain static files. No frameworks and no dependencies.

## Files

| Path | What it is |
| --- | --- |
| `index.html` | The whole game: markup, styles and script |
| `manifest.webmanifest` | App name, colors, orientation and icons for installing |
| `sw.js` | Service worker that caches the game for offline play |
| `icons/`, `apple-touch-icon.png`, `favicon.ico` | App icons (regular, maskable for Android, iOS) |
| `fonts/` | Self-hosted Cabin Sketch and Patrick Hand (SIL Open Font License) |
| `vercel.json` | Cache and content-type headers for Vercel |

## Run locally

Service workers need `http://`, not `file://`. From the repo folder:

```sh
npx serve .
# or
python3 -m http.server 8000
```

Then open the address it prints.

## Deploy to Vercel

1. In Vercel, choose **Add New → Project** and import this GitHub repo.
2. Leave **Framework Preset** as **Other**, with no build command and the output directory as the root.
3. Click **Deploy**. Every push to `main` will redeploy.

Or from the command line: `npx vercel --prod`.

## Installing the app

- **Android / Chrome / Edge:** an **Install app** button appears on the start card (or use the browser's install option).
- **iPhone / iPad (Safari):** tap Share, then **Add to Home Screen**. The start card shows this hint on iOS.

## Shipping updates

When you change `index.html` or any cached file, bump `VERSION` in `sw.js` (for example `v1` → `v2`). Installed copies then pick up the new version the next time they're opened online.
