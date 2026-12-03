# badr-hirchoua.github.io

Personal academic website of Badr Hirchoua (ENSAM Casablanca, Hassan II University).

## Deploy on GitHub Pages

1. Create a public repository named exactly `<your-github-username>.github.io`.
2. Upload `index.html`, this `README.md` and the `assets/` folder to the repository root.
3. In the repository, open **Settings → Pages**, set **Source** to "Deploy from a branch", branch `main`, folder `/ (root)`.
4. After a minute the site is live at `https://<your-github-username>.github.io/`.

## Personalize

- **Photo:** add a square image as `assets/profile.jpg` (about 400×400 px). The initials "BH" show until it exists.
- **CV:** add `cv.pdf` to the repository root (the "CV" link in the menu points to it).
- **Publications:** edit the `PUBS` list near the bottom of `index.html`. Each entry has
  `y` (year), `type` (`journal`, `conference`, `chapter` or `preprint`), `title`, `authors`, `venue`, `doi`,
  and optionally `pdf` and `code` links. Numbering, year grouping, filters and BibTeX are generated automatically.
- **Updates:** edit the rows in the `<table class="updates">` block (newest first).
