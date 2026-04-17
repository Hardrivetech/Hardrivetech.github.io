# GitHub Pages portfolio — deploy instructions

This folder contains a minimal static portfolio site you can deploy to GitHub Pages.

1. Create a repository named exactly `hardrivetech.github.io`.
2. Copy the contents of this `pages/` folder into the repo root (or clone and push).

Quick deploy using GitHub CLI (Linux/macOS / WSL):

```bash
cd pages
git init
git branch -m main
git add .
git commit -m "Initial portfolio"
# create remote repo and push (requires `gh` CLI and auth)
gh repo create Hardrivetech/hardrivetech.github.io --public --source=. --remote=origin --push
```

Manual deploy (create repo on github.com):

```bash
cd pages
git init
git branch -m main
git add .
git commit -m "Initial portfolio"
git remote add origin https://github.com/Hardrivetech/hardrivetech.github.io.git
git push -u origin main
```

Notes
- After pushing, GitHub Pages will serve the site from the repository root automatically if it contains an `index.html` on the default branch.
- If you prefer a different static site generator (Jekyll, Eleventy), replace `index.html` with your generated output.
