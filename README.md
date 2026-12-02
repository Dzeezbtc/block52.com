# block52.com

The Block52 landing page: plain HTML and CSS, no build step.

- `index.html`: the home page (page styles inline; Google Fonts: Unbounded, Inter, Geist Mono)
- `protocol.html`: the Protocol page (chain spec, tests, card count, running a node)
- `site.css`: styles both pages share (the flagship look: colours, type, table, chips, footer)
- `b52-mark.svg`: the B52 mark drawn on the chips
- `avatars/nft/`: NFT avatars for the seats at the table in the opening section
- `404.html`: not-found page
- `logo-wordmark.png` (from `block52/ui/public/logo1080.png`, the app header's wordmark) and `favicon.svg` (`ui/public/b52favicon.svg`): brand assets
- `apple-touch-icon.png`: the favicon on the page background, 180×180
- `og-image.png`: 1200×630 social share card
- `robots.txt`, `sitemap.xml`: crawl hints (bump `lastmod` when the page changes)
- `.do/app.yaml`: DigitalOcean App Platform spec (a static site that deploys on every push to `main`)

## Preview locally

```bash
python3 -m http.server 8080
# open http://localhost:8080
```

## Deploy

The site is a DigitalOcean App Platform static site in the **b52** project. Every push to `main` redeploys it.

The first time only:

```bash
doctl projects list                       # find the b52 project id
doctl apps create --spec .do/app.yaml --project-id <b52-project-id>
```

The site is served at `block52.xyz` and `www.block52.xyz`, declared in the spec with `zone: block52.xyz`. That zone's DNS is in DigitalOcean, so App Platform creates the records and the TLS certificate itself. Any old apex or `www` records must be removed first; they pointed at Vercel.

`block52.com` can be added the same way once it's redeemed and its nameservers point at DigitalOcean.

Play links point to the app at `https://app.block52.xyz`. Start a Circle opens the Circle console's sign-up (`/login?create=1`).
