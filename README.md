# JCS Local Authority — Homepage Section Artifact

The Local Authority System homepage section for Juan Castro Studio, built from the locked
Grill-Me v0 spec (CTA: Apply For A Local Authority System; Los Angeles first; no prices;
audit-led entry; no guarantee v1).

- Proof strip uses REAL audit numbers from the 2026-W24 TWT + PPF return packets
  (process proof only — no revenue claims; booked-revenue truth still gated).
- Visual proof slots are honest placeholders awaiting Chimuelo's TWT/PPF assets.
- Preview locally through ChimuelOS: http://127.0.0.1:4177/preview/local-authority
- Deploy path (closed decision): Vercel. Deployment requires Chimuelo's explicit go.

## Portfolio signal route - 2026-06-13

Added a separate Art Boss driven portfolio prototype route without replacing the current Local Authority homepage.

- Local Authority page: `index.html`
- Portfolio signal page: `portfolio.html`
- Styles: `portfolio.css`
- Motion/reveal JS: `portfolio.js`

Design read: JP Castro / Juan Castro Studio portfolio for clients and collaborators, using dark cinematic identity, symbolic geometry, controlled signal gradients, specimen proof, and Art Boss anti-slop logic.

Boundary: this preserves the existing local-authority page and does not touch PPF/TWT systems.

## Homepage IA switch - 2026-06-13

Chimuelo chose option B.

- `index.html` is now the JP Castro Studio portfolio signal homepage.
- `local-authority.html` preserves the automotive Local Authority page.
- `portfolio.html` remains as a compatibility mirror that redirects to `index.html`.

Reason: the personal/studio brand should own the front door. Local Authority becomes a specialized offer page, not the whole identity.

## Public GitHub Pages deployment - 2026-06-13

Live preview:

- Studio homepage: https://yeypicastro.github.io/jcs-local-authority/
- Local Authority offer page: https://yeypicastro.github.io/jcs-local-authority/local-authority.html

GitHub Pages is serving `main` from `/` with HTTPS enforced.
