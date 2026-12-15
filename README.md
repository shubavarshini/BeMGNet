# BeMGNet website

Static website for the Berlin Metagenomics Network (BeMGNet), summarizing the 2026 project report.
Plain HTML and CSS with a few lines of JavaScript for the contact form. There is no build step, so it works directly on GitHub Pages.

## Files

- `index.html`: the whole site (single page)
- `style.css`: styling
- `assets/logo.png`, `assets/emblem.png`, `assets/favicon.png`: logo and derived icons
- `assets/background.svg`: hero background
- `.nojekyll`: tells GitHub Pages to serve the files as they are

## Contact form

The form posts to [FormSubmit](https://formsubmit.co) and is delivered to bemgnet@protonmail.com.

1. After the site is live, submit the form once yourself.
2. FormSubmit emails bemgnet@protonmail.com an **activation link**. Click it (check spam). Until you do, no messages are delivered.
3. Optional but recommended: after activation, FormSubmit shows a random alias for the address. Replace `bemgnet@protonmail.com` with the alias in the two places in `index.html` (the form `action` and the `fetch` URL) so spam bots can't harvest the address from the page.

If you later move to a custom domain, update the `_next` URL in the form.

## Updating the site

```bash
git add .
git commit -m "describe your change"
git push
```

The live site refreshes within a minute or two.
