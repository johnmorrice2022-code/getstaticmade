# StaticMade storefront

A fully responsive, dependency-free static website built with plain HTML, CSS and JavaScript.

## Run locally

You can open `index.html` directly in a browser. For the most accurate preview, use a tiny local server such as VS Code Live Server or:

```bash
python3 -m http.server 8080
```

Then visit `http://localhost:8080`.

## Deploy to Cloudflare Pages

This project needs **no build command** and has **no package dependencies**.

1. Put the whole project in a GitHub repository, or upload the folder using your preferred Cloudflare Pages workflow.
2. In Cloudflare Pages, choose the repository/project.
3. Framework preset: `None`.
4. Build command: leave blank.
5. Build output directory: `/` (the project root).
6. Deploy.
7. Add your custom domain in Cloudflare when ready.

## Before publishing

Search/replace these placeholders:

- `StaticMade` — change to your final brand name.
- `hello@yourdomain.co.uk` — change to your real enquiry email.
- The template names and descriptions — replace with your actual products.
- Any copy, pricing wording or service details you want to refine.

The contact button currently uses a `mailto:` link so the site remains completely static. You can later connect a form provider, booking service, Gumroad, Lemon Squeezy or another checkout without rebuilding the core site.

## Structure

- `index.html` — all page content and structure
- `css/styles.css` — all styling and responsive rules
- `js/app.js` — mobile navigation, template filters, FAQ and reveal effects
- `assets/images/` — local stock image files
- `assets/favicon.svg` — favicon
- `CREDITS.md` — stock image sources/licensing notes

## Technology

Pure HTML5 + CSS + vanilla JavaScript. No npm, frameworks, libraries, databases or external font calls.
