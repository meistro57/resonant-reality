# Deployment — GitHub Pages

## Status

See the repository's commit log and the final report reply for live status.

## How it is deployed

Static Pages from the default branch root. No build step, no Actions workflow required.

```
Settings → Pages → Source: Deploy from a branch → main → / (root)
```

## Pre-publication checks

Run these before announcing a URL. Each one is cheap and each one catches a different
failure:

1. **Sanitisation** — no credentials, tokens, emails, snowflake IDs beyond the one public
   attribution ID, internal ports, or `/home/dev` paths.
   ```bash
   grep -rniE 'token|secret|api[_-]?key|bearer|password|/home/dev|127\.0\.0\.1:[0-9]+' . --exclude-dir=.git
   ```
2. **Local serve** — `200` for `/` **and** `404` for a control path (proves the document root).
3. **Live URL** — after Pages is enabled, fetch the URL and confirm it returns `200` **and**
   that the returned content is this report (spot-check a distinctive phrase).
4. **Accessibility** — decide explicitly whether the deployment is public or restricted, and
   record which. Do not assume.

## Notes

- The report contains no private chat logs, no corpus dumps, no credentials.
- The markdown report under `report/` is the source of truth for the text; `index.html`
  renders it with editorial styling.
