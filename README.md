# Spring Valley Dental Care — Home Page Concept

A single-page design concept for [Spring Valley Dental Care](https://www.springvalleydentalcare.com/) (Cedar Rapids, IA), built as a pitch preview. Everything is one self-contained `index.html` — no build step, no dependencies.

## Deploy to Cloudflare Pages

1. Push this repo to GitHub.
2. In the Cloudflare dashboard: **Workers & Pages → Create → Pages → Connect to Git** and select the repo.
3. Build settings:
   - **Framework preset:** None
   - **Build command:** *(leave empty)*
   - **Build output directory:** `/`
4. Deploy. You'll get a `*.pages.dev` URL to share.

## Notes

- **Search engines are blocked on purpose.** The page carries `<meta name="robots" content="noindex">` and the `_headers` file sends `X-Robots-Tag: noindex`, so this demo will never compete with the practice's live site in Google. If this design ever becomes their real site, remove both (and the "Design concept" badge in `index.html`).
- Placeholder content to confirm with the client: the "16+ services" stat, the doctors' specialty descriptions, and the two doctor photo slots.
- Logos are embedded as base64 data URIs. Ask for the original vector logo (.svg/.ai) before a production build.
