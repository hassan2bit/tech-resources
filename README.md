# Tech Resources

Free resources for every path in tech — programming, data, AI, design, product, community and career.

From the Office of the Software Directors, NACOS KWASU Chapter.

## Stack

Plain HTML, CSS and JavaScript in a single `index.html` (about 140 KB). No framework, no build step, no dependencies to install. Fonts load from Google Fonts; everything else is self-contained, so it stays fast on low-end phones.

## Deploy on Cloudflare Pages

1. In Cloudflare, go to **Workers & Pages → Create → Pages → Connect to Git** and pick this repository.
2. Framework preset: **None**.
3. Build command: leave empty.
4. Build output directory: `/` (the repository root).
5. Deploy. Every push to `main` redeploys automatically.

## Updating resources

All 334 resources live in the data array inside `index.html`. Edit an entry, commit, push — Cloudflare Pages picks it up.

One NACOS, nobody dies.
