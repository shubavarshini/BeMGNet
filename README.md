# BeMGNet website

Static website for the Berlin Metagenomics Network (BeMGNet), summarizing the 2026 project report.
Plain HTML and CSS, with no build step, so it works directly on GitHub Pages.

## Files

- `index.html`: the whole site (single page)
- `style.css`: styling
- `assets/BeMGNet_Final_Report_2026.docx`: the full report, linked from the hero button
- `.nojekyll`: tells GitHub Pages to serve the files as they are

## Publish on GitHub Pages

1. Create a new repository on GitHub (e.g. `bemgnet`, or `<org>.github.io` for a root URL).
2. Upload all files in this folder to the repository's `main` branch (or run the git commands below).
3. In the repository go to **Settings → Pages → Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, and save.
4. After a minute the site is live at `https://<user-or-org>.github.io/<repo>/`.

```bash
git init -b main
git add .
git commit -m "Initial BeMGNet website"
git remote add origin https://github.com/<user-or-org>/<repo>.git
git push -u origin main
```

## Things to fill in

- Contact email, mailing-list sign-up and LinkedIn links: see the `TODO` comment near the end of `index.html`.
- Optional: replace the `.docx` with a PDF export of the report and update the link in `index.html`.
- Optional: add institution logos (BUA, FU, Charité, RKI, MDC) in `assets/` and reference them in the footer. Check each organization's logo-use rules first.
- Optional custom domain: add it under Settings → Pages.
