# Ikhwezi AI (web app)

Say what you want done. Ikhwezi shows the plan, asks before anything that matters, and keeps a receipt you can undo.
Single-file PWA: `index.html` + `sw.js` + `manifest.webmanifest`. No build step.

## Deploy: GitHub -> Cloudflare Pages

1. Put these files at the root of a GitHub repo (commands below).
2. Cloudflare dashboard -> Workers & Pages -> Create -> Pages -> Connect to Git -> pick the repo.
3. Build settings: Framework preset **None**, Build command **(empty)**, Build output directory **/** .
4. Save and deploy. Every push to the main branch redeploys.

    cd ~/Downloads/ikhwezi-pwa
    git init -b main && git add . && git commit -m "Ikhwezi AI PWA build 1"
    git remote add origin https://github.com/<you>/ikhwezi-ai.git
    git push -u origin main

## Install on iPhone
Open the Pages link in **Safari** -> Share -> Add to Home Screen -> open the star.
Notifications only work for the installed app (iOS 16.4+).

## What is real, what is simulated
Real: routing to lenses, jurisdiction asking, plans, consent, receipts, undo, memory (stored on this phone),
letters/briefs you can share, offline use.
Simulated: phone settings (battery saver, background data) and the load-shedding / data signals.
Standing intents react while the app is open; true background reaction needs a push server (next).
No cloud database is connected yet: nothing leaves your phone except what you choose to share.

## Next: Cloudflare D1
Add sync only with sign-in, because memory is personal data. Plan: D1 database bound as `DB` to Pages Functions
(`functions/api/*.js`), a per-device secret (hashed in D1) first, real accounts later.

## Updating after a change
Bump `CACHE` in `sw.js` (e.g. `ikhwezi-pwa-b2`) so phones pick up the new files.
