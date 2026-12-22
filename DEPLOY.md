# Deployment: GitHub Pages

This folder is the complete, publish-ready repository. No build step —
plain HTML, CSS and SVG files, served as-is.

## What's in this folder

```
index.html          portfolio site (thumbnails + links to all five samples)
scripts/            3 scriptwriting samples (styled HTML)
demos/              2 video-editing briefs (styled HTML)
thumbnails/         6 self-contained SVG thumbnails
README.md           shown on the GitHub repo page
DEPLOY.md           this file
```

## Plan

1. Create a new GitHub repository named **`portfolio`** (any name works;
   the URL rule in step 4 only depends on the repo name).
2. Push this folder's contents to the repo's `main` branch.
3. In GitHub: **Settings → Pages → Build and deployment → Source:
   "Deploy from a branch"**, pick branch `main`, folder `/ (root)`, save.
4. GitHub publishes to:
   **`https://<your-github-username>.github.io/portfolio/`**
   (a project site, because the repo is not your username's user-site repo).
   Wait 1–3 minutes for the first deploy, then check the URL and the
   Settings → Pages "Your site" line.

## Git commands (from the folder's parent, matching your shell)

```bash
git init
git add .
git commit -m "Portfolio: concept-work site (thumbnails, scripts, edit briefs)"
git remote add origin https://github.com/<your-github-username>/portfolio.git
git branch -M main
git push -u origin main
```

## Repository settings

| Setting | Value |
| --- | --- |
| Visibility | **Private** until final review is approved, then Public |
| Default branch | `main` |
| Pages source | Deploy from a branch → `main`, folder `/ (root)` |
| Branch protection | None needed (single committer, personal use) |
| Language | HTML |

After publishing and approving: replace the placeholder
`{{your portfolio link}}` in the LinkedIn system's `voice.md` with the
live URL.

## Note

No credentials, cookies or browser sessions are needed for any step
above beyond normal GitHub sign-in in the browser or the git remote URL.
