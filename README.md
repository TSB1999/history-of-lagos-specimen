# History of Lagos — Specimens

Public specimen previews for the SHITTA-BEY.com editions:

- *1914 History of Lagos*
- *History of Lagos for Children: Book I* (story 001 open; 002–006 paywalled)

**Live site (after GitHub Pages is enabled on `gh-pages`):**  
https://tsb1999.github.io/history-of-lagos-specimen/

This repository is updated automatically by GitHub Actions from [TSB1999/Shitta-Bey](https://github.com/TSB1999/Shitta-Bey) on every push to `main`.

## One-time setup

1. In **TSB1999/Shitta-Bey** → Settings → Secrets → Actions, add `SPECIMEN_DEPLOY_TOKEN`  
   (classic PAT with `repo` scope, or fine-grained token with Contents write on this repo).
2. In **this** repo → Settings → Pages → Source: Deploy from branch **`gh-pages`** / root.
3. Push to `Shitta-Bey` `main` (or run **Publish specimen** workflow) to populate the site.
