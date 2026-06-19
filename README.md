# OneHome by LineHaul Station — Driver Microsite

A single-page static site for **OneHome by LineHaul Station**. It opens with the LHS
first-load animation (badge sweep → progress line → hub dots lighting up), then the panel
wipes up to reveal the full OneHome landing page.

This is a **plain static site** — just HTML with inline CSS, fonts, and images. There is
**no build step**, no framework, and nothing to install. That keeps GitHub, Vercel, and
Cursor about as simple as it gets.

## What's in here

```
onehome-site/
├── index.html        ← the live site (this is what Vercel serves)
├── vercel.json       ← minor Vercel settings (clean URLs)
├── .gitignore        ← files git should ignore
├── README.md         ← this file
└── reference/        ← the two original source files, kept for reference
    ├── hero-loader.html      (the loading animation, on its own)
    └── drivers-onehome.html  (the full landing page, before the loader was added)
```

> Vercel automatically serves `index.html` at your site's root. The `reference/` folder
> is just for your records — it won't appear as part of the public site unless you link to it.

---

## Step 1 — Put it on GitHub

You only need to do the one-time setup once. **Replace `YOUR-USERNAME` with your GitHub username.**

1. Create an empty repo on GitHub: go to <https://github.com/new>, name it
   `onehome-site`, leave it **empty** (no README, no .gitignore — you already have them), click **Create repository**.

2. In your terminal, go into this folder and push it up:

   ```bash
   cd "onehome-site"
   git init
   git add .
   git commit -m "Initial commit: OneHome microsite with first-load loader"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/onehome-site.git
   git push -u origin main
   ```

That's it — your code now lives on GitHub.

### Making changes later

```bash
git add .
git commit -m "Describe what you changed"
git push
```

Every push to `main` will auto-redeploy on Vercel (after Step 2).

---

## Step 2 — Deploy to Vercel

The easiest path (no command line):

1. Go to <https://vercel.com> and sign in **with your GitHub account**.
2. Click **Add New… → Project**.
3. Find `onehome-site` in the list and click **Import**.
4. Leave every setting at its default — Vercel will detect a static site, **Framework Preset: Other**, no build command needed.
5. Click **Deploy**.

After ~20 seconds you'll get a live URL like `https://onehome-site.vercel.app`.
From now on, every `git push` to GitHub redeploys automatically.

> **Custom domain** (e.g. a LineHaul Station subdomain): in the Vercel project, go to
> **Settings → Domains** and add it there.

---

## Step 3 — Edit in Cursor

1. Open Cursor → **File → Open Folder** → choose this `onehome-site` folder.
2. Open `index.html`. To preview as you edit, the **Live Preview** or **Live Server**
   extension is the simplest option, or just double-click `index.html` to open it in a browser.
3. Ask Cursor's AI to make changes (e.g. *"change the hero headline"* or
   *"swap the amenity background image"*). When you're happy, commit and push (Step 1, "Making changes later").

### A note on editing this file with AI
`index.html` is large because the **images are embedded directly in the file** as long
`data:image/...;base64,...` strings. That's normal and it works, but those blocks are huge
and not meant to be read or edited by hand. If an AI tool struggles with the file size, tell
it: *"ignore the base64 image data — only edit the HTML structure, text, and CSS."*

---

## How the loader works (quick reference)

- The animation is driven by CSS in the `<style>` block (search for `PRELOADER`) plus a
  small script at the bottom of `<body>` (search for `FIRST-LOAD PRELOADER`).
- It's **load-gated**: it waits for the page to finish loading, shows for a minimum of
  ~1.6s so the animation always plays, and is capped at ~2.6s so a slow connection never
  traps a visitor.
- It respects **reduced-motion** accessibility settings — those users skip straight to the page.
