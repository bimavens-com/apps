# BIMavens Apps Portal

Static landing page for `https://apps.bimavens.com`, hosted with GitHub Pages.

It lists BIMavens applications as tiles:
- **Photo Effects Library** — opens `https://photos.apps.bimavens.com` (Creative Operations app).
- **Windsor Municipal Elections Analytics** — coming soon.
- **RoomLedger** — coming soon.

## Files
- `index.html` — portal markup and tile content.
- `styles.css` — BIMavens-branded responsive styles.
- `bimavens-logo.png` — logo copied from `bimavens-com/bimavens.com`.
- `CNAME` — GitHub Pages custom domain (`apps.bimavens.com`).

## Updating a tile
When a coming-soon app is ready, replace its `<article class="tile tile-coming-soon">` block in `index.html` with an anchor like the Photo Effects tile:

```html
<a class="tile tile-link" href="https://example.apps.bimavens.com">
  ...
  <span class="badge badge-live">Live</span>
  ...
</a>
```

Commit and push to `main`; GitHub Pages deploys automatically.

## Hosting and DNS

### GitHub Pages
1. Repository **Settings → Pages**.
2. Source: **Deploy from a branch** → `main` / `/ (root)`.
3. Custom domain: `apps.bimavens.com` (the `CNAME` file in the repo also sets this).
4. Enable **Enforce HTTPS**.

### IONOS DNS (bimavens.com)
| Purpose | Type | Host | Value |
| --- | --- | --- | --- |
| Apps portal | CNAME | `apps` | `bimavens-com.github.io` |
| Photo Effects app | CNAME | `photos.apps` | Railway custom-domain CNAME target |
| Railway verification (if requested) | TXT | value from Railway | value from Railway |

Add `photos.apps.bimavens.com` in the Photo Effects Railway service under **Settings → Networking → Custom Domain**, then create the matching CNAME/TXT records at IONOS. Railway issues the HTTPS certificate automatically.
