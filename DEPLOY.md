# Publishing the Cairn Africa homepage

The site builds to one self-contained HTML file: styles, scripts and fonts are
inlined. It needs no server, database, build step or third-party asset at
runtime, so GitHub Pages can serve it exactly as it is.

## The drop-in release

`release/` is ready to upload. Its contents belong at the **root** of your
published branch:

| File | What it is | What to do |
| --- | --- | --- |
| `index.html` | The complete new homepage | **Replace** the existing root `index.html` |
| `CNAME` | Custom domain, `cairn-africa.org` | Your repository already has the same file — keep it, or replace it; nothing changes |
| `.nojekyll` | Tells GitHub Pages to serve files as-is | Optional but recommended; can be skipped |

Only the homepage changes. Everything else on the site keeps working.

Starting point: the published branch currently has `site/index.html`. That
particular file is **not** your live homepage — the live site is served from
the branch root, which is where `release/index.html` goes.

## What your repository looks like right now

- Repository: `github.com/aegisreal/aegisreal.github.io`
- Published branch: `Basic-Python` (the default branch), GitHub Pages from the
  repository root. The live homepage currently matches that branch's
  `index.html`.
- Files on that branch that must stay: `CNAME`, `404.html`, `cv/`, `cv.html`,
  `publications.html`, `institutional-coordination.html`,
  `ai-recruitment-governance-portfolio/`, `academic-cv.pdf` and the other PDFs,
  notebooks and `README.md`.
- Project sites under the same domain (for example `/Africa_frontierAI_gapanalysis/`
  and `/Compute_Africa/`) live in their own repositories and are not touched by
  this upload.

**Do not upload this project's root `index.html` or its `src/` folder as the
homepage.** The project root is the development setup; its `index.html` loads
`/src/main.tsx` and will not work as a static page. Only the built file inside
`release/` is the new homepage. (The `dist/` folder is just the build output
the script copies into `release/`; you never need to upload it by hand.)

## Option A — upload in the GitHub website (no tools needed)

1. Open https://github.com/aegisreal/aegisreal.github.io and check the branch
   selector says **Basic-Python**.
2. Choose **Add file → Upload files**.
3. Drag in `index.html` from `release/` (plus `CNAME` and `.nojekyll` if you
   want to upload the full set).
   - `.nojekyll` is a hidden file; on macOS press `Cmd+Shift+.` to reveal it in
     Finder. You can also skip it — the page does not depend on it.
4. Click **Commit changes**. When GitHub warns that `index.html` already
   exists, confirm the replacement.
5. If you skipped `.nojekyll` and want it: **Add file → Create new file**, name
   it `.nojekyll`, leave it empty, commit.

## Option B — with git on your computer

```bash
git clone --branch Basic-Python https://github.com/aegisreal/aegisreal.github.io.git cairn-live
cd cairn-live

# Copy from this project's release/ folder (adjust the path to where you keep it)
cp /path/to/cairn-africa/release/index.html ./index.html
cp /path/to/cairn-africa/release/CNAME ./CNAME
cp /path/to/cairn-africa/release/.nojekyll ./.nojekyll

git status          # index.html modified; CNAME/.nojekyll only if new
git add index.html CNAME .nojekyll
git commit -m "Launch new Cairn Africa homepage"
git push origin Basic-Python
```

GitHub Pages rebuilds within a minute or two. The previous homepage stays in
git history; to roll back, `git revert` the commit and push.

## Check GitHub Pages settings once

In the repository: **Settings → Pages**. It should say:

- **Source:** Deploy from a branch
- **Branch:** `Basic-Python`, folder `/ (root)`
- **Custom domain:** `cairn-africa.org`, with **Enforce HTTPS** ticked

Your existing `CNAME` file keeps the custom domain in place. If the settings
already look like this, nothing needs changing.

## After publishing — quick checks

- https://cairn-africa.org/ opens on "Two frontiers. One way of working." with
  the question ticker under the header.
- https://cairn-africa.org/cv/ and https://cairn-africa.org/publications.html
  still load.
- On a phone: the menu opens and closes, the "Who it's for" tabs switch, and
  "Copy my brief" in the contact form works.
- The old "See the full portfolio" link has been replaced by links to
  Publications & research and the academic CV, because the old portfolio page
  was this same root address.

If the old page is still showing, wait a couple of minutes and hard-refresh
(Ctrl/Cmd + Shift + R). GitHub Pages caches for a short while.

## Before you publish: one content item to approve

The three quotes in the "Voices" section are sample copy and are labelled as
such on the page. Replace them with approved quotes in `src/data/content.ts`
(`TESTIMONIALS`) — role and context only, no invented names — then rebuild, or
remove that section. Don't just remove the sample label.

## Updating the page later

Requires Node 20 or later.

```bash
npm install                        # once
bash scripts/prepare-release.sh    # build, refresh release/, sanity-check it
```

Then upload the refreshed files from `release/` again (Option A or B). The
script refuses to finish if the bundle unexpectedly references
development-only files, and it keeps an existing `CNAME` and `.nojekyll`.

## Hosting somewhere else later

`release/` can be dropped into any static host (GitHub Pages project repo,
Cloudflare Pages, Netlify, an nginx folder). There is no server-side code and
no root-relative asset path, so it works at a domain root or in a subfolder.
If you switch to a separate repository, copy the contents of `release/` to
that repository's publishing root. Your project sites (the gap analysis, the
compute hub) keep their own repositories and URLs either way.
