# Rules for this website

Personal website of Farhad Farahmand. The owner is a beginner: explain every change in simple words.

This repository is public. Never write private details in any file here, including this one, or in commit messages.

## How the site is built

- Plain HTML and CSS only. No JavaScript, frameworks or build step.
- Site files live in `public/`. Everything in that folder is published.
- `wrangler.jsonc` tells Cloudflare Workers to publish `public/` as static assets.
- The project name is `farhadfarahmand-site`.
- Pages: Home (`index.html`), About (`about.html`), Writing (`writing.html`), Contact (`contact.html`).
- The header and footer are repeated in each page. Change them in all four files.

## Style

- Professional and calm.
- Serif headings.
- Easy to read on a phone. Check every change at phone width.

## Content

Approved facts, the only ones that may be stated without asking:

- Name: Farhad Farahmand
- Internationally trained lawyer
- LL.M. candidate at Osgoode Hall Law School in Toronto
- Interested in private law
- The writing listed on the Writing page
- The email address and the LinkedIn, X and Threads links on the Contact page. Keep the email address in number codes, and do not write it anywhere else in this repository.

Rules:

- Do not invent facts about the owner. If text, a link or a photo is missing, use a clear placeholder: `[Placeholder: what goes here]` with `class="placeholder"`.
- Do not mention country or place of origin.
- Do not mention past work or volunteer history of any kind, including the fields or groups it involved, unless the owner supplies the exact text.
- Do not mention a phone number, an address or career plans.
- If other sources (memory, a CV, connected apps) hold more about the owner, do not use them here.

## Footer

Every page must have a footer saying:

> This site is general information, not legal advice. I am not licensed to practise law in Ontario.
