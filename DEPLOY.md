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

## Step 1 — Confirm your GitHub username

The public URL is built from **your GitHub account's username**, not the
display name on your profile. It must be the username that owns the new
repository.

How to check: sign in to github.com, click your avatar (top right), and
the first line of the menu shows your username (also visible in your
profile URL: `github.com/<username>`).

The published site will be:

**`https://<username>.github.io/portfolio/`**

## Step 2 — Create the repository (in the browser)

1. `github.com/new`
2. **Repository name:** `portfolio`
3. **Description:** `Concept-work portfolio — thumbnails, scripts, edit briefs`
4. **Visibility: Private**
5. Keep "Add a README" **unchecked** — this folder already contains one,
   and the repo must stay empty so the local push is the first commit
6. Click **Create repository**. GitHub shows the exact remote URLs.

## Step 3 — Verify the remote URL

After creating it, confirm the two remote URLs GitHub displays match your
username exactly:

- Web: `https://github.com/<username>/portfolio`
- Clone/HTTPS: `https://github.com/<username>/portfolio.git`

The remote is then added to this folder locally (one command, shown in
step 5).

## Step 4 — Push process (only after explicit approval)

The local folder is already a git repository: branch `main`, one commit
with all 14 files, no remote yet. Pushing happens only after you say so.

```bash
cd portfolio-repo
git remote add origin https://github.com/<username>/portfolio.git
git push -u origin main
```

- `git remote add` — points the local repo at the empty GitHub repo; no
  data leaves the machine
- `git push -u origin main` — uploads the one commit and sets `origin`
  as the default for future pushes. Your browser's saved GitHub sign-in
  handles authentication; no password, token or cookie is entered or
  handled here.

## Step 5 — Enable Pages (after the push succeeds)

1. **Settings → Pages → Build and deployment → Source: "Deploy from a
   branch"**, branch `main`, folder `/ (root)`, save
2. The site goes live at `https://<username>.github.io/portfolio/`
   within 1–3 minutes — confirm via the "Your site" line under
   Settings → Pages

## Step 6 — Make the repository public (only after final approval)

**Settings → General → Repository visibility → Change repository
visibility → Public → confirm.** Until this step, the repo (and Pages
preview) stay private; nothing is publicly reachable before your
approval.

After publishing: replace the placeholder `{{your portfolio link}}` in
the LinkedIn system's `voice.md` with the live URL.

## Repository settings

| Setting | Value |
| --- | --- |
| Visibility | **Private** until step 6 approval, then Public |
| Default branch | `main` |
| Pages source | Deploy from a branch → `main`, folder `/ (root)` |
| Branch protection | None needed (single committer, personal use) |
| Language | HTML |

## Content audit (checked 2026-12-22)

- No OS account names, email addresses, phone numbers, social-media
  handles, credentials, tokens, paths or other personal data in any of
  the 14 files — only the professional name "Saad Ansari" and the
  concept-work disclaimers
- No build artifacts, no `.env`, no secrets; the repo contains exactly
  the 12 portfolio files plus `README.md` and this `DEPLOY.md`

## Note

No credentials, cookies or browser sessions are handled by any step
above beyond normal GitHub sign-in in your own browser.
