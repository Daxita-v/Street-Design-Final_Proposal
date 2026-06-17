# HF Falaknuma Road — Complete Street Study

This is a static presentation site (HTML/CSS/JS) for the HF Falaknuma Road Complete Street Study.

How to publish to GitHub Pages (recommended)

1. Create a public repo on GitHub or use the GitHub CLI:

   ```bash
   gh repo create YOUR-USER/REPO-NAME --public --source=. --remote=origin --push --confirm
   ```

2. Or using git manually:

   ```bash
   git init
   git add .
   git commit -m "Initial site commit"
   git branch -M main
   git remote add origin https://github.com/YOUR-USER/REPO-NAME.git
   git push -u origin main
   ```

3. Enable GitHub Pages for the repository (serve from `main` branch, root).

4. Visit: `https://YOUR-USER.github.io/REPO-NAME/`

Notes
- This project is static — no build step required.
- If you want me to create the repo remotely, provide confirmation that an SSH key for this machine is added to your GitHub account (or provide an alternate authenticated method).

Files of interest
- `index.html` — main presentation
- `style.css` — styles
- `app.js` — interactions and slide rendering
- `assets/` — images used in slides

If you'd like, I can also add a small `CNAME` or prepare a GitHub Actions workflow for automated export.
