# BIMavens Apps Portal

Static landing page for **https://apps.bimavens.com**, hosted with GitHub Pages from this repository (`bimavens-com/apps`).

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

### GitHub Pages (configured)
- Source: **Deploy from a branch** → `main` / `/ (root)`.
- Custom domain: `apps.bimavens.com` (also stored in `CNAME`).
- **Enforce HTTPS** is enabled; the GitHub Pages certificate is approved and active.

### DNS at IONOS (bimavens.com)
| Purpose | Type | Host | Value | Status |
| --- | --- | --- | --- | --- |
| Apps portal | `CNAME` | `apps` | `bimavens-com.github.io` | Active |
| Photo Effects app | `CNAME` | `photos.apps` | `wecj18yr.up.railway.app` | Active |
| Railway verification | `TXT` | `_railway-verify.photos.apps` | Railway-provided verification value | Active |

The Photo Effects app runs on Railway with `photos.apps.bimavens.com` attached as a custom domain on port `8080`. Railway issues and renews its HTTPS certificate automatically.

### Live URLs
- Portal: https://apps.bimavens.com
- Photo Effects Library: https://photos.apps.bimavens.com
