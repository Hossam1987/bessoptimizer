# BESS · PCS · MV Skid Intelligence

Single-file app. React, ReactDOM, the 101-OEM dataset, curated references, CSS, and all UI logic are inlined inside `index.html` — no build step, no bundler, no dependencies to install.

## Run locally

Any static server works. Options:

```bash
# Option 1 — npm (uses npx serve under the hood)
npm run dev

# Option 2 — Python
python3 -m http.server 3000

# Option 3 — just open the file
open index.html
```

Then visit http://localhost:3000.

## Deploy to Vercel

Push this folder to GitHub and import it into Vercel. The included `vercel.json` sets `outputDirectory: "."` so Vercel serves the repo root directly instead of looking for a `public/` folder.

If you'd rather not use `vercel.json`, set it in the dashboard:
**Project Settings → Build & Development Settings → Output Directory → `.`**

## Deploy elsewhere

Netlify, GitHub Pages, S3, Cloudflare Pages — just upload `index.html`. The other files are only there for Vercel and local dev.
