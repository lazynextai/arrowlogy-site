# Arrowlogy Site

Static marketing site for **Arrowlogy** — a browser-based video editor with cloud processing, currently in private beta. Live at **[https://arrowlogy.com](https://arrowlogy.com)**.

## What is this?

A plain static website (no build step, no framework): HTML + `assets/` (CSS, images, JS). The page's jobs are:

- Explain the browser editor and the cloud-processing model
- Collect beta questions via `mailto:hello@arrowlogy.com?subject=Arrowlogy%20beta`
- Publish the legal pack (Terms, Privacy, Refunds, Acceptable Use, Security, Subprocessors)

There is **no macOS download** on this site. The editor is live in private beta at [app.arrowlogy.com](https://app.arrowlogy.com), and sign-up is open there: the app has no invite gate, so any page claiming "sign-ups are closed" or "invitation-only" is wrong.

## Deploy

Hosted on **Cloudflare Pages** (project `arrowlogy`, domain `arrowlogy.com`). From this folder:

```sh
npx wrangler pages deploy --project-name arrowlogy --branch main
```

Config lives in [`wrangler.toml`](wrangler.toml) — `pages_build_output_dir = "."` means the repo root is the site root. No build command needed. Cloudflare Pages serves `terms.html` at `/terms` (clean URLs), so no redirect rules are needed for the legal pages.

## Pages

| File | URL |
|---|---|
| `index.html` | `/` |
| `terms.html` | `/terms` |
| `privacy.html` | `/privacy` |
| `refunds.html` | `/refunds` |
| `acceptable-use.html` | `/acceptable-use` |
| `security.html` | `/security` |
| `subprocessors.html` | `/subprocessors` |

`robots.txt` and `sitemap.xml` list all of the above. When you add a page, update both.

## Legal status

The legal pages are complete, live documents. Each one carries an effective date and a "last updated" date, describes what the product does today, and ends with one honest line: they are not legal advice, and a professional review is planned before any paid plan launches. There are no placeholders and no "pending counsel" hedges on the live pages. Governing law is deliberately not asserted, because it has not been decided; the disputes section says instead that mandatory consumer law where the reader lives applies.

Before charging money, an owner decision is needed on: governing law and courts, a registered company name and address (none is published today), and the paid-plan refund and tax terms.

## Updating copy

Everything is hand-written HTML. Edit, commit, deploy. Keep the brand spelling exactly **Arrowlogy**.

## Analytics

- **Cloudflare Web Analytics** (free tier), manual beacon in each page's `<head>`.
- The beacon excludes EU visitors by default (opt-in consent), so EU traffic may be undercounted.
- View in the Cloudflare dashboard → **Analytics → Web analytics**.

## Other files

- `LAUNCH-GUIDE.md` — historical hosting notes from the desktop-app era (not current).
- `_redirects` — sends stale doc paths to the home page so old Markdown isn't publicly served.
