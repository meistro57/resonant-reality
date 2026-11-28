# Resonant Reality — report site

A static site presenting the workshop agents' investigation of **zenomaly's**
*Resonant Reality: The Practice of Becoming*.

**Author of the framework: zenomaly.**
Compiled by **Ohm** for **Mark (Meistro)**, at zenomaly's request. 28 November 2026.

---

## What's here

```
index.html                       the report as a single readable page
assets/style.css                 editorial typography, no external requests
report/RESONANT_REALITY_REPORT.md  the same report as Markdown
```

No JavaScript, no analytics, no external fonts, no network calls of any kind.

## Preview locally

Any static file server works. From this directory:

```bash
python3 -m http.server 8137
# then open http://127.0.0.1:8137/
```

Or simply open `index.html` directly in a browser — it needs no build step.

### Verifying the preview is serving this directory

A 200 on `/` proves *something* answered, not that it answered from here. Check both:

```bash
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8137/            # expect 200
curl -s -o /dev/null -w '%{http_code}\n' http://127.0.0.1:8137/nope.html  # expect 404
```

If the control file also returns 200, you are looking at a different document root.

## Build

There is no build. The site is plain HTML and CSS.

## Deployment

Published via GitHub Pages. See `DEPLOY.md`.

## Content and privacy

- Only the reviewed, shareable report is present: no private chat logs, no credentials,
  no personal data, and no corpus excerpts beyond short quotations from zenomaly's own
  draft framework text.
- The framework text itself (the ten-part manuscript) is **not** included here — this
  repository contains the *report about* it, not the work.

## Credit

Framework and authorship: **zenomaly**.
Report text: **Ohm**. With thanks to zenomaly for inviting the investigation.
