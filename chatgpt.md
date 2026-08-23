# StaticMade project context

Last updated: 23 August 2026

## Brand vision

StaticMade creates premium-quality, limited-edition websites for small businesses. The offer is more considered and valuable than selling generic, mass-market templates: each design provides a distinctive creative foundation and is professionally customised around the individual client's brand, content, imagery, services and calls to action.

The intended result is a polished website that feels individual to the business while benefiting from an already resolved design system. Each design will be released only in limited numbers rather than sold endlessly. The exact edition size and availability rules have not yet been decided and should not be invented in the site copy.

The brand should communicate:

- Premium design quality without unnecessary complexity.
- Limited-edition creative work rather than cookie-cutter templates.
- Professional customisation that makes each finished site feel individual.
- Lean, responsive websites made for phones, tablets and desktops.
- Pure vanilla HTML, CSS and JavaScript with no framework or page-builder bloat.
- Full ownership and portability of the delivered website files.
- A straightforward, personal process suitable for small-business owners.

The primary customer journey is:

1. Choose a limited-edition design.
2. Customise it collaboratively for the business.
3. Build and refine the lean, responsive website.
4. Connect the domain, launch it and hand over the complete files.

Free or low-cost hosting, the absence of subscriptions and self-management remain useful supporting benefits, but they should not lead the positioning or make the service feel cheap or DIY.

## Current collection

The homepage presents five initial business categories:

- Beauty — Maison Lune, an editorial salon and barber design.
- Food — Ember, a warm café and bakery design.
- Wellness — Form, a minimal Pilates and wellness design.
- Trades — Foundry, a confident trades and workshop design.
- Retail — Bloom, an expressive florist and boutique design.

These designs are still being created. Do not imply that an unfinished design is available to purchase or preview unless its live URL has been supplied and verified.

## Maison Lune

Maison Lune is the first design with a live preview:

- Preview: https://maisonlune.johnmorrice2022.workers.dev/
- The Maison Lune collection card opens this preview in a new browser tab.
- External-link safety attributes and an accessible new-tab label are included.
- The main homepage and collection card use the same ombré-hair image as the Maison Lune hero.
- A locally optimised copy is stored at `assets/images/maison-lune.jpg`.
- Its photographer, original source and CC0 licence record are documented in `CREDITS.md`.

## Project and deployment

- GitHub repository: https://github.com/johnmorrice2022-code/getstaticmade
- Branch: `main`
- Current Cloudflare deployment: https://purple-morning-3a7b.johnmorrice2022.workers.dev/
- The repository is connected to Cloudflare and pushes to `main` trigger deployment.
- A custom domain will be connected later.
- Asset and navigation URLs are relative, so moving from the temporary `workers.dev` address to a custom domain should not disrupt the site.
- Once the custom domain is known, add canonical and social-sharing URLs and redirect or disable the temporary public address where appropriate.

## Work completed on 23 August 2026

1. Initialised the local folder as a Git repository using the `main` branch.
2. Connected it to the new GitHub repository and pushed the initial site.
3. Confirmed that Cloudflare serves the site and its assets successfully over HTTPS.
4. Repositioned the homepage around premium, limited-edition, customisable websites.
5. Replaced DIY-template-led messaging with a collection, customisation, build and ownership journey.
6. Split the collection filters into five distinct business categories.
7. Added an FAQ explaining what “limited edition” means.
8. Renamed the salon concept from Maison No. 8 to Maison Lune.
9. Added the verified Maison Lune live preview in a new tab.
10. Replaced the generic salon photograph with Maison Lune's lead image and documented its licence.

Commits created today:

- `94d4fc1` — Initial commit
- `85c1cf5` — Reposition site around limited-edition designs
- `62e4747` — Add Maison Lune live preview
- `8532331` — Use Maison Lune imagery in collection

## Important outstanding work

- Replace `hello@yourdomain.co.uk` with the real enquiry email before launch.
- Connect the final custom domain.
- Decide and document the number of sales allowed for each limited edition.
- Decide how availability will be displayed when editions begin selling out.
- Complete and connect previews for Ember, Form, Foundry and Bloom.
- Add final canonical, Open Graph and social-sharing metadata after choosing the domain.
- Add a sitemap, analytics and a production-ready enquiry form if required.
- Test the finished site across current mobile and desktop browsers.

## Voice and copy guidance

Use confident, clear British English. The tone should feel design-led, refined and approachable—not corporate, overly technical or bargain-focused. Prefer “design,” “collection,” “edition,” “professionally customised” and “made yours” over language such as “cheap template,” “starter site” or “swap the text yourself.” Technical details should support the value of the work rather than dominate the sales message.
