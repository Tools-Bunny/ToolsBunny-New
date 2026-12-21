# ToolsBunny website

Static website for [toolsbunny.com](https://toolsbunny.com). No build step, no framework.

**39 pages:** home, 13 AI employees, 8 industries, 3 guides + guides hub (`/learn/`), how-it-works, human-vs-ai, pricing, security, faqs, about, contact, book-a-consultation, build-your-workforce, privacy-policy, terms-and-conditions. Plus `404.html`.

## Structure

```
index.html            home
<page>/index.html     one folder per page (clean URLs, e.g. /about/)
style.css, site.js    shared styles and scripts
site-data.js          lazy-loaded data for the live demos
img/                  logo and AI employee avatars
_headers              Cloudflare security + cache headers
sitemap.xml, robots.txt, llms.txt, llms-full.txt, 404.html, favicon.*, og-image.png
```

## Run locally

Links are root-relative, so do not open files with `file://`.

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

## Deploy: GitHub + Cloudflare Pages

1. Push this folder to a GitHub repo (the files in this folder go in the repo root).
2. Cloudflare dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git** → pick the repo.
3. Framework preset: **None**. Build command: *(leave empty)*. Build output directory: `/`.
4. Deploy, then add `toolsbunny.com` under **Custom domains**.
5. In Cloudflare **SSL/TLS** set the mode to **Full (strict)** and turn on **Always Use HTTPS**.

Cloudflare Pages serves `404.html` automatically and applies `_headers`.

## Forms

The contact form, consultation form and "Book a call" pop-up POST JSON (as `text/plain`) to a Google Apps Script web app. The URL is set in `site.js` (`TB_EP`) and in the `data-ep` attribute of `contact/index.html` and `book-a-consultation/index.html`.

Every form collects a **mobile number** (`phone`): the contact form, the consultation form and the "Book a call" pop-up. `site.js` validates it (`tbPhone`) and sends it normalised as `+91XXXXXXXXXX` (international numbers keep their country code).

The backend is one Apps Script bound to the Google Sheet, shared with the CRM. It lives outside this repo (the script URL is public by nature, so the server never trusts the browser): it rejects bots and oversized input, blocks spreadsheet formula injection, rate-limits by email, finds sheet columns by header name, and serves the CRM (`CRM_PASSWORD` is kept in Script properties, not in code). Keep a copy of `Code.gs` in your private notes or a private repo.

Deploy as **Web app**: Execute as *Me*, access *Anyone*, and use the `/exec` URL. If you change the script URL, update it in all three places above. Redeploy as a **new version** after every script edit, or the old code keeps running.

## Security checklist (outside this repo)

- GitHub: turn on 2FA, protect the `main` branch (require pull requests), enable secret scanning and Dependabot alerts, and never commit API keys. This site needs none.
- Cloudflare: SSL/TLS **Full (strict)**, Always Use HTTPS, enable DNSSEC, turn on Bot Fight Mode, and add a redirect from `www` to the apex domain.
- Email: add SPF, DKIM and a DMARC record for toolsbunny.com so nobody can spoof `hello@toolsbunny.com`.
- Google: use a dedicated Google account for the Sheet and script, with 2FA, and share the Sheet only with the people who need it.

If you add another external service (analytics, chat widget, etc.), allow its domain in the `Content-Security-Policy` line of `_headers`.

## Before launch

- Have a lawyer review `privacy-policy/` and `terms-and-conditions/`.
- Update `lastmod` in `sitemap.xml` when pages change.
- Add real `sameAs` profile URLs (LinkedIn, X, etc.) to the Organization schema once they exist.
- Keep `llms.txt` / `llms-full.txt` in sync when pricing or employees change.
