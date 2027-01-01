# luminous-drift.com

Static website for Luminous Drift LLC. Plain HTML and CSS: no build step, no JavaScript, no cookies, no trackers. Fonts are hosted here (no Google Fonts requests).

- `index.html`: home page
- `privacy/index.html`: app privacy policy (https://luminous-drift.com/privacy/)
- `support/index.html`: app support page (https://luminous-drift.com/support/)
- `vercel.json`: sends the old /health-inspection-scores-tx/privacy/ address to /privacy/
- `404.html`: page-not-found
- `styles.css`, `favicon.svg`, `fonts/`

Fonts: Inter Tight, under the SIL Open Font License.

To preview on a Mac: open `index.html` in a browser for a rough look, or run `python3 -m http.server 8000` in this folder and visit http://localhost:8000 for the real thing.
