# Mohamed Mostafa — personal portfolio

**Live:** https://mohamedmostafa-22.github.io/portfolio/

Static one-page site. No build step: plain HTML, CSS and a small JS file.

## Files
- `index.html` — the page (hero, education, skills, projects, contact)
- `styles.css` — all styling
- `main.js` — mobile menu, scroll reveal, nav highlighting
- `assets/portrait.jpg` — the hero portrait
- `assets/Mohamed-Mostafa-CV.pdf` — the CV the Download Resume button serves

## Deploy to Vercel
1. Go to vercel.com, sign in, then **Add New → Project**.
2. Drag this folder onto the page (or push it to a GitHub repo and import the repo).
3. Framework preset: **Other**. Build command: none. Output directory: `.` (root).
4. Deploy. Vercel gives you a URL like `portfolio-xxxx.vercel.app`; you can add a custom domain later.

Fonts load from Google Fonts and skill icons from the jsDelivr CDN, so the site needs no other local assets.

## Changing the CV
Replace `assets/Mohamed-Mostafa-CV.pdf` with a newer file of the same name; the button needs no edit.
