# Rules for this website

Personal website of Farhad Farahmand. The owner is a beginner: explain every change in simple words.

This repository is public. Never write private details in any file here, including this one, or in commit messages.

## How the site is built

- Plain HTML and CSS only. No JavaScript, frameworks or build step. (The Home page has a small fact sheet for search engines inside a `<script>` tag. It is data, not a program.) Cloudflare adds one small script of its own to the live pages, to count visits (Web Analytics). The owner wants it. It is not in these files.
- Site files live in `public/`. Everything in that folder is published.
- `public/_headers` holds the safety rules Cloudflare sends with every page. It allows files from this website only, plus the Cloudflare Web Analytics script, so any other script, font, photo or video from another website will not load. Keep the analytics script allowed, or visits stop being counted. Do not loosen it without asking the owner.
- `wrangler.jsonc` tells Cloudflare Workers to publish `public/` as static assets.
- The project name is `farhadfarahmand-site`.
- Fonts are in `public/fonts/` and photos in `public/images/`, so nothing loads from other websites. The portrait is `public/photo.jpg`.
- Link to pages without `.html` (`/journey`, and `/` for Home). The longer form works but makes visitors wait for an extra step.
- Pages: Home (`index.html`), Journey (`journey.html`), About (`about.html`), Writing (`writing.html`), Contact (`contact.html`), and `404.html` for addresses that do not exist. When you add a page, add it to `sitemap.xml` too.
- The header and footer are repeated in each page. Change them in all six files.

## Style

- Professional and calm.
- Serif headings.
- Lapis blue is the main colour. Saffron is only for the small dots, lines and focus outlines, never for text, because it is too pale to read.
- One vertical line (the "thread") runs down every page. Keep it as the only decoration.
- Easy to read on a phone. Check every change at phone width.

## Content

Approved facts, the only ones that may be stated without asking:

- Name: Farhad Farahmand
- Internationally trained law graduate
- LL.M. candidate at Osgoode Hall Law School in Toronto
- Interested in private law
- The writing listed on the Writing page
- The milestones, places and wording on the Journey, About and Home pages, as written there
- The email address and the LinkedIn, X and Threads links on the Contact page. Keep the email address in number codes, and do not write it anywhere else in this repository.

Rules:

- Do not invent facts about the owner. If text, a link or a photo is missing, use a clear placeholder: `[Placeholder: what goes here]` with `class="placeholder"`.
- Keep it a brief showcase: one to three sentences for each Journey entry, and no extra personal detail.
- Do not name a country or city of origin. The Journey page says "Hometown".
- Do not add past work or volunteer history beyond what the pages already say, unless the owner approves the exact text.
- Photos show the owner only, except the 2019 award photo with the judge, which the owner approved. Crop out anyone else.
- Do not describe the submitted book chapter as published until the owner confirms it.
- Do not mention a phone number, an address or career plans. The line on the Home and Contact pages about being open to opportunities in legal practice is approved.
- If other sources (memory, a CV, connected apps) hold more about the owner, do not use them here without the owner's approval.

## Footer

Every page must have a footer saying:

> This site is general information, not legal advice. I am not licensed to practise law in Ontario.
