# Personal website — Eran

Plain HTML/CSS/JS, no build step. Deploys directly to GitHub Pages.

## Before you publish

1. **Add your photo**: drop your headshot into `assets/profile.jpg` (portrait
   orientation works best — the layout uses a 4:5 crop).
2. **Fill the placeholders**: search the project for text in *italic amber* on
   the live page (marked `.fill` in the CSS) — these are in `index.html`:
   - your real email address (`mailto:` link in Contact)
   - LinkedIn / GitHub / Google Scholar URLs
   - specific wet-lab techniques and tools/software you use (Skills section)
   - internships, positions, or leadership roles (Experience section)
3. **Update copy** anywhere you want more specificity — the About, Research,
   and Writing sections are written from what's in your profile so far; add
   detail as your thesis and review paper progress.

## Structure

```
site/
├── index.html        # all page content and section structure
├── css/style.css      # design system: tokens at the top, then per-section styles
├── js/script.js       # mobile nav toggle + footer year
└── assets/            # put profile.jpg here
```

## Running locally

No build step needed. Just open `index.html` in a browser, or serve it:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

## Deploying to GitHub Pages

1. Create a new GitHub repo (e.g. `yourusername.github.io` for a root-domain
   site, or any name for a project site).
2. Push this folder's contents to the repo's `main` branch:
   ```bash
   git init
   git add .
   git commit -m "Initial site"
   git branch -M main
   git remote add origin https://github.com/yourusername/REPO_NAME.git
   git push -u origin main
   ```
3. In the repo on GitHub: **Settings → Pages → Source** → select `main`
   branch, `/ (root)` folder → Save.
4. Your site will be live at:
   - `https://yourusername.github.io` (if the repo is named `yourusername.github.io`)
   - `https://yourusername.github.io/REPO_NAME` (otherwise)

GitHub Pages typically takes 1–2 minutes to build after a push.

## Extending later

- Adding a real blog with frequent posts → worth migrating to a static site
  generator (Astro is the natural next step; same static HTML output, but with
  templating and Markdown content).
- Each new research project or publication → add another `.research-item`
  block in the relevant section; the CSS handles the rest.
