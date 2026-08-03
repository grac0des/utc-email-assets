# Unicorn TC — Email Assets

Public image hosting for Unicorn TC email campaigns. Served over the
[jsDelivr](https://www.jsdelivr.com/) CDN so images load fast in Gmail, Outlook
and Apple Mail.

> **This repo is public by necessity.** Email clients fetch images with no
> credentials, so a private repo would return 404 and every image in the email
> would break. Only publish assets that are safe to be seen by anyone.

---

## ⚠️ Before you add anything

**Redact client PII first.** These files are public, permanently indexable, and
**git keeps them in history even after you delete them**. Deleting a file in a
later commit does *not* remove it from the repo.

Check every screenshot for:

- Client or agent names, phone numbers, email addresses
- Headshots and profile photos
- Property addresses
- Commission figures and payment amounts

Blur or replace anything real before committing. If you commit PII by mistake,
tell Claude — the fix is rewriting history and force-pushing, not a delete commit.

---

## Folder layout

```
2026-08/          ← one folder per send, named YYYY-MM
  refer-and-earn.png
  track-your-commission.png
  offer-and-compare.png
  marketing-hub.png
  ai-agent.png
logo/
  unicorn-logo-192.png
```

## Image specs

Every feature image renders **508 px wide** inside the email's 520 px content
column. Export at **2× that size** so it stays sharp on retina screens. Each
screenshot keeps its own native aspect ratio — they are deliberately not uniform.

| File | Shipped at (2×) | Renders at |
|---|---|---|
| `refer-and-earn.png` | 1400 × 932 | 508 × 338 |
| `track-your-commission.png` | 1094 × 790 | 508 × 367 |
| `offer-and-compare.png` | 1986 × 1228 | 508 × 314 |
| `marketing-hub.png` | 2294 × 1382 | 508 × 306 |
| `ai-agent.png` | 1454 × 368 | 508 × 129 |
| `logo/unicorn-logo-192.png` | 192 × 192 | 96 × 96 |

Each `*-1x-reference.png` alongside is the exact source-canvas size, kept for
reference only — the email does not link to them.

All five feature images were rebuilt from HTML and rendered in headless Chrome,
so the text is vector-sharp rather than resampled. Source markup lives outside
this repo; ask Claude to regenerate if the data needs to change.

Two of these need a tighter crop before export or the text will be unreadable at
508 px:

- **`offer-and-compare.png`** — the full net-to-seller table has ~11 rows. Crop to
  the header, the top 4 line items, and the bold **Net to seller** total row.
- **`marketing-hub.png`** — the source is ~1147 px wide with a two-column grid.
  Crop to the banner, the heading, and the two listing cards only.

Keep any GIF under **1 MB** so Gmail doesn't clip the message.

---

## Publishing a new send

1. Drop the redacted images into a new `YYYY-MM/` folder.
2. Commit and push:
   ```bash
   git add . && git commit -m "Add 2026-08 roundup images" && git push
   ```
3. Tag the release — this is what makes the URLs immutable:
   ```bash
   git tag v2026.08 && git push origin v2026.08
   ```
4. Use the tagged jsDelivr URL in the email:
   ```
   https://cdn.jsdelivr.net/gh/grac0des/utc-email-assets@v2026.08/2026-08/refer-and-earn.png
   ```

### Always pin to a tag, never a branch

`@v2026.08` is immutable and cached permanently by the CDN. `@main` is cached for
only 12 hours and its contents can change under you.

This also avoids a real trap: **Gmail caches images by URL through its proxy.** If
you overwrite a file at a URL you've already sent, Gmail keeps serving the old
image to everyone who already opened the email. A new tag per send means a new
URL every time, so a corrected image always appears.

---

## Naming rules

Lowercase, hyphens, no spaces, no underscores. Spaces become `%20` and break in
some email clients.
